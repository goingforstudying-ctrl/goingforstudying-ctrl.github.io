---
layout: post
title: "The connection the pool forgot to retire"
permalink: /notes/the-connection-the-pool-forgot-to-retire/
categories: [rust, distributed-systems]
excerpt: "Ballista’s executors reuse gRPC connections for pipelined shuffles. The pool now retires quiet shared connections without interrupting a shuffle already in progress."
---

I came across apache/datafusion-ballista#2673 while reading the pipelined reader's pool code. It had been raised in a review thread and never got a follow-up, which usually means the bug is real but annoying to fix. It was both.

Ballista is a distributed SQL engine: a scheduler hands query stages to executors, and during a pipelined shuffle those executors stream record batches from each other over Arrow Flight. Opening a fresh gRPC connection per stream would be wasteful, so the executor's client pool keeps one *shared* connection per `(host, port, config)` tuple. Any number of readers multiplex their streams over it.

The checked-out side of the pool had an idle timeout. The shared side had nothing.

## What the eviction sweep missed

The old sweep already removed discarded or empty slots when no connect was underway. What it missed was a healthy shared connection that never received another request. A peer the executor talked to once could stay in the pool even after the checked-out side would have aged out an idle client.

There was also a race in the connect path. `shared()` cloned the slot from the map and connected outside the shard lock. If eviction detached the slot before the connect took ownership, the caller could still get a working connection, but the next caller might not find it in the map.

## Stamp every handout

Each shared slot now records `last_handout`, the last time the pool handed out its connection. A healthy slot becomes eligible for removal on the next eviction sweep once that time exceeds the executor's existing `client_ttl`. The TTL measures reuse by the pool, not stream activity or an exact transport shutdown deadline:

```rust
fn survives_eviction(&self, now: Instant, idle_timeout: Duration) -> bool {
    let state = self.state.lock().unwrap();
    match state.as_ref() {
        Some(state) if !state.connection.is_discarded() => {
            now.duration_since(state.last_handout) < idle_timeout
        }
        _ => self.connecting.try_lock().is_err(),
    }
}
```

The `_` arm is doing quiet work: an empty slot survives eviction only while a connect is in flight on it. A slot left empty by a failed connect gets collected instead of lingering.

The issue had proposed `Arc::strong_count == 1` as the "nobody holds this" signal, and I tried that first. It doesn't work: the pipelined reader drops its `Arc<SharedClient>` the moment the stream is open (`open_remote_once` returns the stream, not the handle), so the count sits at one while the connection is actively streaming. Strong count measures handles, not usage. Last-handout time measures the thing we actually care about — whether the pool is still routing new work to this connection.

## Re-attaching after the race

Before `shared()` returns a connection, `reattach_shared_slot` makes it available for reuse if eviction detached the slot. If the map already has a live slot for that key, the caller receives the connection from that slot instead. Future handouts converge on the live slot in the map. Streams already using a detached transport can keep using it, so two transports may briefly overlap.

Retiring a connection doesn't kill its streams, which is what makes the whole thing safe. Tonic multiplexes streams over one channel, and the stream holds its own handle to the transport. Eviction only changes when the *pool* lets go. The timeout measures handouts, not stream activity, so a stream running longer than `client_ttl` can briefly overlap with a brand-new connection to the same peer. That's fine — bounding retention is the goal, not minimizing connection count to exactly one at every instant.

## The batch that arrives after eviction

The [tagged Flight regression test](https://github.com/apache/datafusion-ballista/blob/56.0.0/ballista/executor/src/client_pool.rs) opens a pipelined shuffle stream against a loopback gRPC server and evicts the shared connection from the pool. Only then does the producer send the final batch. The already-open stream still delivers it. A separate test checks that a burst of retries on the same discarded slot opens one replacement connection.

[Andy Grove approved the change](https://github.com/apache/datafusion-ballista/pull/2779#pullrequestreview-5818419644) after two review rounds and highlighted both tests. [Ballista PR #2779](https://github.com/apache/datafusion-ballista/pull/2779) merged on November 8, 2026, and is credited in the [Apache DataFusion Ballista 56.0.0 changelog](https://datafusion.apache.org/ballista/changelog/56.0.0.html).
