---
layout: post
title: "The retry that replayed the failure"
permalink: /notes/the-retry-that-replayed-the-failure/
categories: [airflow, dbt]
excerpt: "A Cosmos WATCHER consumer burned every retry re-raising the producer's cached error while the producer sat in up_for_retry. The fix was teaching one state check what a self-skip means."
---

The bug report that became [astronomer-cosmos#3003](https://github.com/astronomer/astronomer-cosmos/pull/3003) came with beautiful logs. A user's hourly dbt build on Airflow 3.3 had 104 models, three of which died on a Trino `ICEBERG_COMMIT_ERROR`. The producer task failed, Airflow queued its retry for five minutes later, and the per-model consumer sensor for one of the failed models then did something remarkable: it retried four times, and every single attempt re-raised the exact same cached database error, down to the Trino query id. Not one of those retries actually ran dbt. The task burned out and went permanently FAILED without a single real re-attempt.

## How WATCHER mode splits the work

Cosmos's `ExecutionMode.WATCHER` runs `dbt build` once, in a single producer task, and then gives each model its own lightweight consumer sensor that polls the producer's XCom for that model's status. The point is you get per-model Airflow tasks — with their own retries, queues, and SLAs — without paying for 104 separate dbt invocations.

The producer has a deliberate quirk: on any retry it refuses to build again. Its `execute()` short-circuits with `AirflowSkipException` when `try_number > 1`, after restoring the first attempt's XCom from an Airflow Variable backup. Re-running `dbt build` would redo the whole graph, so the design trades that away: the retry exists only to re-publish the cached results and let the consumers recover from there.

That design is sound. The consumers just didn't know about it.

## A state nobody checked

When a consumer's node failed and the consumer got retried, its `_handle_retry()` decided between falling back to a standalone `dbt run --select <model>` or continuing to poll, based on the producer's state:

```python
def _handle_retry(self, try_number, producer_task_state, context):
    if is_producer_task_terminated(producer_task_state):
        return self._fallback_to_non_watcher_run(try_number, context)
    logger.info("Try #%s but producer '%s' is still %s — continuing to poll instead of fallback.", ...)
    return None
```

`up_for_retry` is not a terminal state. So for the whole length of the producer's `retry_delay` — five minutes in the report — the producer sat in a state where it was alive, but its next attempt was guaranteed to self-skip without running dbt. Any consumer retry firing in that window re-polled the stale XCom from the failed attempt, found the same failure status, and re-raised it. The sensor wasn't retrying the work; it was replaying the autopsy.

What makes this vicious is the timing asymmetry: the consumer's own retry delay was shorter than the producer's, so the consumer could easily exhaust all of its attempts inside one producer `retry_delay`. The producer's skip then landed, consumers that were still alive fell back and recovered, and the dead ones stayed dead — marked failed by four no-op retries.

## The fix: up_for_retry means "can't deliver anymore"

The change is conceptually one line: a producer waiting on a retry it will skip can never publish a new node result, so treat it like a terminated producer everywhere the consumer makes that judgement. `state.py` gained the state and the predicate:

```python
def is_producer_task_awaiting_retry(state: str | None) -> bool:
    """Return True when the producer is waiting on its own retry attempt."""
    return state == ProducerTaskState.UP_FOR_RETRY
```

and `is_producer_task_still_running` now excludes it. That one predicate change flows into the deferrable `WatcherTrigger`, which already used "still running" to decide whether to surface a node failure or keep sleeping.

The paths that previously required `is_producer_task_terminated` — the retry fallback, the no-status fallback, the upstream-failure-skip rebuild — now accept `terminated or awaiting_retry`. The trigger also got a new `producer_up_for_retry` event so a deferrable consumer whose node has no status at all stops waiting out the skip.

The subtle part is the two-step shape on a consumer's first attempt. When the node has no status, or failed while the producer is already awaiting retry, try 1 raises instead of running dbt immediately, and the consumer's own retry does the fallback run. That preserves two invariants I didn't want to break: a consumer with `retries=0` should surface the failure rather than silently re-run a failed model on its first attempt, and the fallback belongs on the retry because the cluster policy routes retries to `watcher_dbt_retry_queue`.

## What I deliberately left alone

Consumers keep polling a producer that is `running`, `queued`, `scheduled`, or `deferred` — all of those can still deliver. A node that succeeded before the producer failed still succeeds on the consumer's first try. And the earlier symptom from the same report, where retries were exhausted even after the skip landed, had already been fixed separately in 1.16.0, so this PR only removes the remaining dead wait. There's also a known follow-up: on Airflow 3.4+ the producer's failed-attempt status can't always be read until its retry runs, so the old waiting behavior stays in place there until a later change handles it.

The tests cover each path: the new predicate in `test_state.py`, the trigger's new event in `test_triggerer.py`, and the two-step raise-then-fallback in `test_watcher_base.py` and `test_watcher.py`, including the `retries=0` case and the retry-queue guard.

## Who hits this

Anyone running Cosmos WATCHER mode with `retries > 0` on the producer and consumers, on any warehouse — the original report was Trino, but the mechanism is pure Airflow state machine. The window is exactly the producer's `retry_delay`, and inside it every consumer retry is a no-op that still counts. If your consumer retries were shorter or more frequent than the producer's delay, you lost tasks to it and probably blamed the warehouse.
