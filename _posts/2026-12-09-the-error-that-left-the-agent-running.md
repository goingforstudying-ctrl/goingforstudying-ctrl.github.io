---
layout: post
title: "The error that left the agent running"
permalink: /notes/the-error-that-left-the-agent-running/
categories: [ai-engineering, rust, agents]
excerpt: "A transient failure from a remote history backend wedged the agent permanently. The run loop had three error exits, and only one of them remembered to stop the agent."
---

The second `query()` call failed with `AlreadyRunning`. The first call had already returned an error, so as far as I was concerned the run was over. The agent disagreed.

I ran into this while wiring a Swiftide agent to a remote message-history backend. One hiccup from that backend — a single failed `history()` read out of three — and the agent was wedged for good. Every later attempt to run it failed with `AlreadyRunning`, and the only way out was rebuilding the agent from scratch. For something produced by a retryable network error, that's a remarkably permanent outcome.

The code told a lopsided story. Inside `run_agent`, the loop used to look roughly like this:

```rust
self.state = state::State::Running;

let mut loop_counter = 0;
while let Some(messages) = self.next_completion(...).await? {
    // ...
    let result = self.step(&messages, loop_counter).await;

    if let Err(err) = result {
        self.stop_with_error(&err).await;
        return Err(err);
    }
    // ...
}
```

The `step` error path does the right thing: stop the agent, mark it failed, return. But look at the `?` on the `while let` line. If `next_completion` itself errors — the history backend briefly unreachable, exactly my situation — the function returns early, straight past every stop transition. The deferred tool-call invocation inside the loop had the same problem. Two of the loop's three error exits left the state as `Running`.

`Running` is sticky by design. The agent refuses to start a new run on top of one that claims to be in progress, which is a reasonable guard against concurrent mutation. Here it meant the agent's own state machine was lying about it, and the lie was permanent.

## One exit for every error

The fix I landed on is mostly structural: pull the loop body into its own `run_loop`, and give `run_agent` a single place that handles failure:

```rust
self.state = state::State::Running;

if let Err(err) = self.run_loop(just_once).await {
    self.stop_with_error(&err).await;
    tracing::error!(error = ?err, "Agent stopped with error {err}");
    return Err(err);
}

self.stop(StopReason::NoNewMessages).await;
Ok(())
```

Inside `run_loop`, the `step` call now propagates with `?` like everyone else, instead of carrying its own inlined copy of the stop-and-return logic. Every error, regardless of which call site produced it, funnels through the one `stop_with_error` path. I opened [the PR](https://github.com/bosun-ai/swiftide/pull/1272) with this shape because the alternative — duplicating the stop logic at the other two exits — works today and drifts tomorrow. The next person to add a fourth error exit would have to remember to copy the incantation again, and the whole bug class would be one careless refactor away from returning.

Two alternatives I considered and set aside. A guard type that stops the agent when it drops: elegant, but it touches every path through the agent and I didn't want to smuggle a state transition into destructors in a library other people build on. Resetting the state lazily on the next `query`: that hides the failure entirely, and `AlreadyRunning` is a genuinely useful guard — the bug was never the guard, it was that the agent never stopped being "running".

One edge case was worth keeping: `stop` returns early if the agent is already stopped, so a run that dies on tool-calls-over-limit keeps its original stop reason instead of having it overwritten by `NoNewMessages` on the way out. Small detail, but stop reasons are the only thing you have when you're debugging why an agent halted at 2am.

## Proving the wedge, then proving the recovery

The regression test builds a `FlakyHistory` — a `MessageHistory` impl backed by a mutex Vec that fails exactly one chosen `history()` call — and fails the third read of the run, which is the `next_completion` inside the loop. Then it asserts the three things the old code got wrong: the run errors, `is_running()` is false, and the state is `Stopped(StopReason::Error)`. The assertion I care most about is the last one in the test: after the backend "recovers," the same agent runs again cleanly. Before the fix, the test fails exactly as production did — the agent stays `Running` forever.

Who hits this: anyone running Swiftide agents against a remote context backend, which is increasingly the normal deployment shape. A long-lived agent process that handles many queries can be permanently wedged by one transient failure, and no retry at the call site helps because the next call errors immediately. The failure mode is quiet, too — the original error is returned once, and every symptom after that points at the wrong culprit.
