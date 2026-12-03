---
layout: post
title: "The meta that outlived its subscription"
permalink: /notes/the-meta-that-outlived-its-subscription/
categories: [task-queues, python]
excerpt: "The first fix for Celery's Redis result leak was merged and then reverted. The second one leaves the protocol alone and just takes out the trash."
---

Some bugs you fix twice. Celery's Redis result backend had a memory leak — issue #8166 — where result metadata piled up in a buffer nobody would ever drain. My first fix was merged and then reverted after it broke callbacks and hung the integration suite. This is the second fix: smaller, duller, and the one that survived.

The leak lives at the intersection of two mechanisms in the Redis backend. When you ask an `AsyncResult` to wait, the consumer polls the result's metadata. When task states change, `on_state_change` buffers the meta into `_pending_messages` — a map keyed by task id — so other waiters sharing the same subscription can pick it up. The catch: if the result was already resolved and removed from `_pending_results`, `on_state_change` can still buffer the meta, but by then the subscription is being torn down. No consumer will ever come back for that entry. It just sits in the map, leaking one task's worth of metadata at a time.

My first attempt went at the root: skip `on_state_change` entirely for single `AsyncResult` objects that were already READY. No buffering, no leak. Clean in theory. In practice `on_state_change` doesn't only buffer — it also fires callbacks, populates the result cache, and delivers to buckets. Skipping it meant task callbacks silently never ran, and the integration tests hung waiting for side effects that were never coming. The fix was worse than the leak, so out it went.

The revert taught me the actual constraint: the state-change path is load-bearing in about four directions at once, and anything that changes what it *does* will break someone. So the second fix doesn't touch it. `on_state_change` runs exactly as before — callbacks, cache, buckets, buffering and all. Then, immediately afterwards, `on_wait_for_pending` takes out the trash:

```python
def on_wait_for_pending(self, result, **kwargs):
    for meta in result._iter_meta(**kwargs):
        if meta is not None:
            self.on_state_change(meta, None)
            if meta['status'] in (states.SUCCESS, states.FAILURE):
                pending_messages = self.backend._pending_messages
                task_id = meta['task_id']
                try:
                    buf = pending_messages.pop(task_id)
                except KeyError:
                    pass
                else:
                    pending_messages.total -= len(buf)
```

The timing is what makes this safe. By this point the meta has been fully processed — every side effect that was supposed to happen has happened — and the subscription for the READY task has already been cancelled. If a copy of that meta is sitting in `_pending_messages`, it is definitionally orphaned, and popping it changes nothing observable. One detail worth knowing about the buffer: it tracks a running `total` of buffered items separately from the map itself, so after popping the list you have to decrement the counter by hand. Otherwise you've fixed the map and leaked the count.

There's one deliberate exclusion: REVOKED. A revoked task's meta may still be needed by other waiters — the revoke-by-headers integration tests rely on exactly that — so cleanup only touches SUCCESS and FAILURE, the states where the task is genuinely finished and nothing downstream is waiting on the buffer.

I also used `try/except KeyError` around the pop instead of a membership check. The buffer is shared, and between "is it there?" and "pop it" another thread can drain it. Asking forgiveness keeps that race out of the picture; one of the regression tests simulates it by swapping `pop` for a version that always raises, and asserts the wait path doesn't crash.

The tests cover the five cases that matter: SUCCESS gets cleaned, FAILURE gets cleaned, REVOKED stays put, a missing entry is a no-op, and the KeyError race is swallowed. [The PR](https://github.com/celery/celery/pull/10366) is +186/-1, and nearly all of it is tests — the production change is eleven lines, which feels about right for a fix whose first draft had to be rolled back.

The broader lesson from the revert: when a code path is both a bug site and a behavior contract, prefer cleaning up after it to changing it. The first fix tried to make the leak impossible. The second one just makes it cheap. Only the second one shipped.

Who feels this: anyone on Celery's Redis backend polling lots of short-lived results — high task throughput, `result.get()` in a loop, that shape of workload. Each leaked entry is small, but leaks don't need to be big when the task count is in the millions.
