---
layout: post
title: "The health check that only ever sent"
permalink: /notes/kombu-half-open-pubsub/
categories: [networking, task-queues]
excerpt: "Celery workers on managed Redis can go catatonic while every health check passes. The ping was being sent; nobody was reading the pong."
---

The worker is alive, the broker is reachable, and nothing is being consumed. That was the shape of [celery/celery#10502](https://github.com/celery/celery/issues/10502): workers on managed Redis — ElastiCache, Valkey over TLS — silently stop consuming fanout messages and stop answering `inspect ping` after running for a while. No traceback, no error log. Restarting the process fixes it, until it doesn't again.

Someone in that thread had already found the important part. Celery delivers fanout over Redis pub/sub, and a subscribed connection issues no commands while it's idle. It just waits to become readable. If the TCP path dies silently — a managed failover, a NAT table entry expiring — nothing on that connection ever times out, because no request is ever in flight to time out.

kombu has a timer for exactly this situation. `maybe_check_subclient_health` fires every 25 seconds and calls redis-py's `check_health()` on the pub/sub client. The problem is what `check_health()` actually does:

```python
if conn.health_check_interval and time.monotonic() > conn.next_health_check:
    conn.send_command("PING", self.HEALTH_CHECK_MESSAGE, check_health=False)
    self.health_check_response_counter += 1
```

It sends the PING. It never waits for the PONG. On a half-open socket the write lands in the kernel's send buffer and succeeds, so no exception is ever raised and kombu never finds out. The timer keeps firing every interval, the counter keeps ticking up, and the worker stays catatonic until someone restarts it. A health check that only ever speaks can't hear a dead connection.

The fix watches the other side of the exchange. redis-py decrements `health_check_response_counter` when a PONG gets parsed, so on a healthy connection the counter hovers at zero or one. If it reaches two — two full health-check intervals with no response — the connection is treated as half-open and dropped:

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

Two details in there cost me the most thought. The threshold of two, not one: a single unanswered PING has to be tolerated, because a stalled event loop or a slow network can leave one PONG in flight on a perfectly healthy connection. Two full intervals of silence is not a slow event loop; it's a dead path.

The counter reset is just as load-bearing. redis-py's `clean_health_check_responses()` only drains responses that actually arrive, so a counter inflated by the dead connection would otherwise sit at the threshold forever. Every reconnect would immediately be dropped again — a reconnect loop, the same catatonia wearing a different face. Resetting the counter when we do the drop means the fresh connection starts from a clean count.

There's also a compatibility edge: older redis-py versions don't carry the counter attribute at all, so the code checks for it and falls back to the old send-only ping. And if the subclient has no connection object, the counter still gets reset but nothing else is touched.

The tests cover both layers. Unit tests use a mocked subclient to prove the drop happens exactly at the threshold, that one outstanding PONG still results in a normal ping, and that the counter resets. An integration test subscribes a real fanout consumer against Redis, inflates the counter to the threshold, and verifies the socket gets torn down and messages flow again after the next poll resubscribes.

This is the quiet failure mode I find scariest: every monitoring signal says healthy while the system is doing nothing. A Celery worker that stops consuming fanout stops receiving broadcast traffic — revokes and control commands included. On a managed broker, the failover that kills the connection happens somewhere the operator never looks. My [kombu PR #2590](https://github.com/celery/kombu/pull/2590) merged on August 31, 2026. [Implementation and tests](https://github.com/celery/kombu/pull/2590/files).
