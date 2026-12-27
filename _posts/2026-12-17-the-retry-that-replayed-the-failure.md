---
layout: post
title: "The retry that replayed the failure"
permalink: /notes/the-retry-that-replayed-the-failure/
categories: [airflow, dbt]
excerpt: "A Cosmos WATCHER consumer burned every retry re-raising the producer's cached error while the producer sat in up_for_retry. The release had to distinguish models known to have failed from models whose status was still missing."
---

The [bug report #3001](https://github.com/astronomer/astronomer-cosmos/issues/3001) that led to [PR #3003](https://github.com/astronomer/astronomer-cosmos/pull/3003) came with beautiful logs. A user's hourly dbt build on Airflow 3.3 had 104 models, three of which died on a Trino `ICEBERG_COMMIT_ERROR`. The producer task failed, Airflow queued its retry for five minutes later, and the per-model consumer sensor for one of the failed models then did something remarkable: it retried four times, and every single attempt re-raised the exact same cached database error, down to the Trino query id. Not one of those retries actually ran dbt. The task burned out and went permanently FAILED without a single real re-attempt.

## How WATCHER mode splits the work

Cosmos's `ExecutionMode.WATCHER` runs `dbt build` once, in a single producer task, and then gives each model its own lightweight consumer sensor that polls the producer's XCom for that model's status. The point is you get per-model Airflow tasks — with their own retries, queues, and SLAs — without paying for 104 separate dbt invocations.

The producer has a deliberate quirk: on any retry it refuses to build again. Its `execute()` short-circuits with `AirflowSkipException` when `try_number > 1`, after restoring the first attempt's XCom from its backup (an Airflow Variable in the original path). Re-running `dbt build` would redo the whole graph, so the design trades that away: the retry exists only to re-publish the cached results and let the consumers recover from there.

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

## The wait Cosmos 1.16.0 did not remove

[Pankaj Koti's earlier fix (#3011)](https://github.com/astronomer/astronomer-cosmos/pull/3011) shipped in 1.16.0 and addressed the outright retry exhaustion in the original report. There was still a delay before eligible consumers could recover. The producer's next attempt was scheduled but would skip the build, while a consumer whose model had already failed had enough information to act.

I worked on that remaining wait in #3003. It was tempting to treat `up_for_retry` like a terminated producer everywhere, but review showed that doing so indiscriminately would break consumers without a recorded status and newer Airflow versions.

## The distinction that survived review

Tatiana Al-Chueyr built the compatibility follow-up in [#3267](https://github.com/astronomer/astronomer-cosmos/pull/3267). The two changes shipped together, with different behavior depending on what the consumer knows:

- On Airflow versions before 3.4, a node that failed or dbt skipped because of an upstream failure can follow its eligible recovery path without waiting for the producer's scheduled retry.
- A node with no recorded status still waits for the producer's retry. It can then build on the consumer's first attempt, including when that consumer has zero retries.
- A consumer whose node already succeeded keeps that result while the producer is waiting for its retry. Airflow 3.4 and later keep failed-attempt XComs scoped to that attempt, so consumers on those versions still wait for the producer's retry.

There is a separate rule that determines *whether* an upstream-skipped node can build on its first attempt. In the same release, [m1racoli's #3207](https://github.com/astronomer/astronomer-cosmos/pull/3207) extended first-attempt fallback to consumers with zero retries, including downstream tasks manually cleared with a failed upstream. If a consumer is assigned to a different queue and has a retry left on `watcher_dbt_retry_queue`, it can still defer the build to that retry; without a retry left, it runs on its own queue. Tatiana's [#3266 integration test](https://github.com/astronomer/astronomer-cosmos/pull/3266) covers that clearing behavior, not the producer-retry timing change in #3003/#3267. The [official WATCHER retry history](https://astronomer.github.io/astronomer-cosmos/guides/run_dbt/airflow-worker/watcher-retry-history.html) distinguishes these two decisions by Cosmos and Airflow version.

The final trigger carries the producer state with the node-failed event, rather than adding a general producer-up-for-retry event. This keeps the decision in the consumer consistent with the observation that woke it.

## Measuring the remaining wait

Tatiana measured the combined changes over five runs on Airflow 3.3 with a 120-second producer retry delay. Deferrable consumers rebuilt a failed model in 31 seconds instead of 159; non-deferrable consumers took 25 instead of 148 seconds. A model with no recorded status remained effectively unchanged, 74 versus 75 seconds. Those are controlled test timings from [her follow-up PR](https://github.com/astronomer/astronomer-cosmos/pull/3267#issuecomment-7805502437), rather than a benchmark of #3003 alone or a production workload.

[Pankaj independently tested the published release-candidate wheel](https://github.com/astronomer/astronomer-cosmos/pull/3252#issuecomment-7808416375) on Astro Runtime with Airflow 3.2.1 and observed eligible consumers recover before the producer retried.

The repair shipped in stable [Cosmos 1.16.1](https://github.com/astronomer/astronomer-cosmos/releases/tag/astronomer-cosmos-v1.16.1), with both contributions credited in the [tagged changelog](https://github.com/astronomer/astronomer-cosmos/blob/astronomer-cosmos-v1.16.1/CHANGELOG.rst). The stable wheel is [available on PyPI](https://pypi.org/project/astronomer-cosmos/1.16.1/). The wheel validation above was on the release candidate, not a test of the stable package in production.

The lesson was that a retry is a new opportunity to do work only when the system has enough information to act. A terminal-looking state on its own is not that information.
