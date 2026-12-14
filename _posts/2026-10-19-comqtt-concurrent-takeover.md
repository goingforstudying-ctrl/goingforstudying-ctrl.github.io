---
layout: post
title: "The reconnect that connected and then went dark"
permalink: /notes/comqtt-concurrent-takeover/
categories: [concurrency, distributed-systems]
excerpt: "A device reconnected to comqtt but stopped receiving messages. The fix made same-ID takeover atomic and stopped stale cleanup from removing the replacement connection."
---

A device in my setup reconnected to comqtt and looked connected, but it stopped receiving messages. The socket being open told me the connection was alive. It didn’t tell me the broker still knew where to deliver its messages.

## A handoff needs one owner

[MQTT 5.0 §3.1.4](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html) requires a broker to disconnect an existing connection when a new one takes over the same client ID. That’s about the connection; whether the stored session resumes depends on the session settings.

In comqtt, session takeover and registration were separate operations. Two overlapping reconnects could each proceed before the other was visible in the registry. One connection would then be left open but no longer registered. Cleanup had the opposite problem: it removed entries by client ID alone, so an old connection could remove the newer registration.

The fix serializes takeover and registration for the same ID with a striped lock, released before the connection acknowledgment. IDs on different stripes don’t contend for that lock; IDs sharing a stripe still can. The number of locks stays fixed without keeping a lock per client.

Cleanup now removes an entry only if it still points to the exact connection being cleaned up. The expiry sweep uses the same check so that an old snapshot can’t remove a replacement. This patch addresses the broker’s local registry, not how peers order session changes across nodes.

## What shipped

The regression test checks that only one connection remains registered after overlapping takeovers and that closing it clears the registry. [Maintainer wind-c](https://github.com/wind-c/comqtt/pull/185#pullrequestreview-5568105137) ran it independently with the race detector: it failed in all five runs against the old code and passed on the fix branch. [PR #185](https://github.com/wind-c/comqtt/pull/185) shipped in [comqtt v2.6.7](https://github.com/wind-c/comqtt/releases/tag/v2.6.7).

The lesson I’d reuse: serialize the handoff, and make cleanup prove it still owns the entry it’s about to remove. Fixing only one side leaves the other free to undo it.
