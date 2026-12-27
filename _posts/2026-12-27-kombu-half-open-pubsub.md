---
layout: post
title: "The health check that only ever sent"
permalink: /notes/kombu-half-open-pubsub/
categories: [networking, task-queues]
excerpt: "A send-only Redis pub/sub health check can miss a dead connection. Counting unanswered pings detects it, but reconnect recovery needs its own guarantees."
---

The worker is alive, the broker is reachable, and nothing is being consumed. That was the shape of [celery/celery#10502](https://github.com/celery/celery/issues/10502): workers on managed Redis — ElastiCache, Valkey over TLS — silently stop consuming tasks and stop answering `inspect ping` after running for a while. No traceback, no error log. Restarting the process fixes it, until it doesn't again.

[kokhlo](https://github.com/celery/celery/issues/10502#issuecomment-5396472711) identified the pub/sub connection as a plausible culprit in that thread; the original report did not conclusively establish a single root cause. Celery delivers fanout over Redis pub/sub, and a subscribed connection issues no commands while it's idle. It just waits to become readable. If the TCP path dies silently — a managed failover, a NAT table entry expiring — the idle event loop may never attempt a read that would surface the error.

kombu has a timer for exactly this situation. `maybe_check_subclient_health` fires at the configured health-check interval (25 seconds by default) and calls redis-py's `check_health()` on the pub/sub client. The problem is what `check_health()` actually does:

```python
if conn.health_check_interval and time.monotonic() > conn.next_health_check:
    conn.send_command("PING", self.HEALTH_CHECK_MESSAGE, check_health=False)
    self.health_check_response_counter += 1
```

It sends the PING. It never waits for the PONG. On a half-open socket the write can land in the kernel's send buffer and succeed even when the peer never receives it. Until a socket error surfaces, the timer can keep sending pings without establishing that the peer is alive. A health check that only ever speaks can't hear a dead connection.

The fix watches the other side of the exchange. redis-py decrements `health_check_response_counter` when a PONG gets parsed, so on a healthy connection the counter hovers at zero or one. If it reaches two outstanding responses at the next health check, the connection is treated as stale and dropped:

```python
missed = getattr(client, 'health_check_response_counter', None)
if isinstance(missed, int) and missed >= SUBCLIENT_MAX_MISSED_HEALTH_CHECKS:
    warning('Redis pub/sub connection missed %d health check responses; '
            'dropping stale connection', missed)
    client.health_check_response_counter = 0
    connection = client.connection
    if connection is not None:
        connection.disconnect()
    continue
client.check_health()
```

Two details in there cost me the most thought. The threshold of two, not one: a single unanswered PING has to be tolerated, because a stalled event loop or a slow network can leave one PONG in flight on a perfectly healthy connection. Two unanswered pings are a heuristic, not proof of a dead path: prolonged event-loop stalls or network delays can also trip the threshold. Detection time depends on scheduling, ping eligibility, and the configured interval.

The counter reset is just as load-bearing. redis-py's `clean_health_check_responses()` only drains responses that actually arrive, so a counter inflated by the dead connection would otherwise sit at the threshold forever. Every reconnect would immediately be dropped again — a reconnect loop, the same catatonia wearing a different face. Resetting the counter when we do the drop means the fresh connection starts from a clean count.

There's also a compatibility edge: older redis-py versions don't carry the counter attribute at all, so the code checks for it and falls back to the old send-only ping. And if the subclient has no connection object, the counter still gets reset but nothing else is touched.

The tests cover both layers. Unit tests use a mocked subclient to prove the drop happens exactly at the threshold, that one outstanding PONG still results in a normal ping, and that the counter resets. The merged integration test subscribes a real fanout consumer against Redis, sets the counter to the threshold, and asserts that the socket gets torn down and messages flow again after the next poll resubscribes. That exercises the forced-drop path in a single consumer, not every prefork or network-failure scenario.

My [kombu PR #2590](https://github.com/celery/kombu/pull/2590) merged on August 31, 2026. The change is present in the [tagged kombu 5.7.0 Redis transport](https://github.com/celery/kombu/blob/v5.7.0/kombu/transport/redis.py) and listed in its [changelog](https://github.com/celery/kombu/blob/v5.7.0/Changelog.rst). [Implementation and tests](https://github.com/celery/kombu/pull/2590/files).

## Follow-up: detecting a dead socket is not the same as recovering

The December [regression report #2957](https://github.com/celery/kombu/issues/2957) is an important qualification. michielwillekens reported a production prefork worker that stopped consuming after the stale-connection warning in kombu 5.7.0. Their controlled local reproduction with child recycling completed 20 of 20 subsequent tasks without a forced pub/sub drop, but 0 of 20 when the drop was triggered. The worker's main thread was blocked in `PubSub.parse_response()`; even the ordinary BRPOP consumer could not make progress. This is a reported reproduction, not a reproduction I have independently run.

[esauser separately reported](https://github.com/celery/kombu/issues/2957#issuecomment-7855948187) a similar hang after network loss without child recycling: a redis-py retry opened a new socket without resubscribing, then a blocking read waited for a message that could never arrive. The proposed follow-up [#2959](https://github.com/celery/kombu/pull/2959), by p1162808122-debug, changes the read to non-blocking and registers the pub/sub reconnect callback. It remains open as of December 27, 2026; it is not a released fix.

The distinction matters. Detecting a missing PONG is useful, but a disconnect must also leave the event loop responsive and restore the subscription. Until the follow-up lands and the reported failure paths are verified, the original change should not be presented as a complete recovery guarantee.
