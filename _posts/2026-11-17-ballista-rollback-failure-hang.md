---
layout: post
title: "When one failed rollback stalled other Ballista jobs"
permalink: /notes/ballista-rollback-failure-hang/
categories: [distributed-systems, schedulers]
excerpt: "One failed stage rollback could cut Ballista's executor-loss recovery short, leaving other jobs that needed the same executor recovery waiting."
---

An executor dies. The scheduler walks its active jobs, rolls back the stages that touched the dead machine, and life goes on. That's the recovery loop Ballista runs on every executor loss, and on the surface it looks straightforward.

The line that caught my attention was one character long:

```rust
let reset = graph.reset_stages_on_lost_executor(executor_id)?;
```

That `?` is the whole bug. When a rollback fails, the error propagates out of `executor_lost` entirely. The job that was being rolled back is left half-reset, with tasks still `Running` against a machine that no longer exists. The caller, `on_executor_lost`, logs the error. Jobs later in that recovery pass never get their rollback attempt, so other jobs that needed work from the same lost executor can stop making progress too.

I found this while reading the executor-loss path for a related report: TPC-H queries hanging indefinitely after Kubernetes OOM-killed some executors. The schedulers' logs for those runs were never captured, so the original cause stayed unconfirmed. But reading the code with that hang shape in mind made this path visible.

## Rollback is a rewrite, and rewrites can fail

A stage rollback in Ballista isn't bookkeeping. When an executor is lost, the scheduler has to mark its completed shuffle outputs as failed, then roll any running stages back to an unresolved state so they can be re-planned against the remaining executors. That second step can reject the rewrite. The graph tests already treat that as a real case — there's an existing test that builds a plan whose nodes refuse child rewrites and asserts the error propagates.

So the scheduler's recovery path has a failure mode it wasn't handling. Not a hypothetical one: a plan shape the codebase already acknowledges, hit at exactly the wrong moment.

The consequences stack in a specific order. First, the failing job ends up in a state the rest of the system doesn't know how to drive forward. `reset_stages_internal` has already marked some of its tasks failed, but no failure event is posted, so the job isn't recorded as failed either. Its remaining tasks sit in `Running` forever. Second, the `?` short-circuits the loop. Later jobs in that pass miss their own rollback attempt even if their plans could have been rewritten successfully.

## Fail the one job, recover the rest

When this patch landed, the scheduler already had an explicit failure path for jobs it could not recover, including pipelined jobs and jobs that had lost cached input. The patch routes a rollback error through that same path.

A rollback failure is the same kind of outcome. The graph is half-reset; it can never make progress again. The only thing left to do is name the failure and keep going.

```rust
match graph.reset_stages_on_lost_executor(executor_id) {
    Ok(reset) => {
        if !reset.0.is_empty() {
            outcome.tasks_to_cancel.extend(reset.1);
        }
        continue;
    }
    Err(e) => Some(format!(
        "Job {job_id} failed to roll back after the loss of \
         executor {executor_id}: {e}"
    )),
}
```

The `Ok` arm keeps the existing recovery behavior. The `Err` arm reports why this job could not recover. The shared failure path posts the event, releases the job's resources, and lets the loop move on to the next job.

The shape of the change matters more than the size. I'm not adding a new recovery mechanism or changing the semantics of rollback. I'm routing a third failure mode into machinery that was already there for two others. That makes it easy to review: if the existing "cannot survive" path is correct, this one is too.

## Test the loop, not just the single job

The single-job regression test builds a two-stage aggregation graph, completes the first stage on a mock executor, pops a task from the second stage so it's running there, then rewrites the second stage's plan into something that refuses rewrites. Losing the executor now triggers the rollback failure. The assertion is that the job appears in the outcome's `failed_jobs` list with "failed to roll back" in the reason — not that it's left running.

That test alone would have caught the original bug. But the more interesting regression is the second one, because it covers the part of the bug that made it dangerous. The cache loop doesn't stop at the first job; the bug was that it *did* stop, silently. So the test puts two jobs on the same dead executor: one whose rollback will fail, one whose won't. It asserts the doomed job is failed and the survivor is not, and that the survivor's running stage actually rolled back to unresolved.

Building that graph state needed a small test-only accessor on `StaticExecutionGraph`. The production code never constructs a stage whose rewrite is doomed from the start — that's the point — so the tests needed a way to reach in and break a plan on purpose. `stages_mut` is `#[cfg(test)]`, returns the underlying map, and exists precisely so the regression can build a state the scheduling paths can't reach on their own.

## What this looks like in production

The hang shape in the original report was a job that stopped progressing after its executors OOM-killed and restarted. The runner kept polling; nothing happened; eventually someone cancelled the sweep. Whether the rollback-failure path is exactly what fired there, I can't say — the scheduler logs weren't captured. But the failure mode this patch removes is the same shape: silent, indefinite, and invisible to anything watching job state from the outside.

If you run Ballista against spot instances, autoscaled node pools, or anything with a non-trivial executor-churn rate, this is the path that decides whether a lost machine is a blip or a stuck query. The default response to "this job can't be recovered" should be a failure event, not a hang.

## What shipped

[Ballista PR #2860](https://github.com/apache/datafusion-ballista/pull/2860) shipped in [Apache DataFusion Ballista 56.0.0](https://datafusion.apache.org/blog/2026/11/29/datafusion-ballista-56.0.0/) and is credited in the [release changelog](https://datafusion.apache.org/ballista/changelog/56.0.0.html). When stage rollback fails after executor loss, the scheduler now reports the affected job as failed and continues recovering other jobs. The [two regression tests](https://github.com/apache/datafusion-ballista/pull/2860/files) check the failure outcome and that another job's stage rolls back. They do not establish what caused the original Kubernetes hang.

The same release separately shipped [cache rebuild and resume for eligible queries](https://github.com/apache/datafusion-ballista/pull/2730), so losing cached data is no longer always fatal. Apache also publishes a [matching 56.0.0 scheduler container](https://github.com/apache/datafusion-ballista/pkgs/container/datafusion-ballista-scheduler/1659327188?tag=56.0.0).

The separate [Ballista 56.0.0 Python release](https://pypi.org/project/ballista/56.0.0/) is also available. Its [release manifest](https://github.com/apache/datafusion-ballista/blob/python-56.0.0/python/Cargo.toml) pins the scheduler and executor crates to exactly 56.0.0, and the [Python quickstart](https://datafusion.apache.org/ballista/user-guide/python/quickstart.html) shows how to start both in-process for local testing. Upgrading only the Python client does not upgrade a remote cluster.
