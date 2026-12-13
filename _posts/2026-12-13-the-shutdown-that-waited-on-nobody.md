---
layout: post
title: "The shutdown that waited on nobody"
permalink: /notes/the-shutdown-that-waited-on-nobody/
categories: [go, concurrency]
excerpt: "comqtt's memberlist discovery hung every SIGTERM because Stop sent on a channel nobody ever made. Pulling that thread unraveled a map race and a channel the delegate didn't own."
---

I was reading through [comqtt](https://github.com/wind-c/comqtt)'s memberlist-based cluster discovery after an earlier fix in the same area, and the delegate's `Stop()` method jumped out at me:

```go
func (d *Delegate) Stop() {
	d.stop <- struct{}{}
	close(d.msgCh)
}
```

The `stop` channel is declared on the struct. It is never initialized in `NewDelegate`. A send on a nil channel blocks forever — not returns an error, not panics, just parks the goroutine permanently. So a broker running with `discovery-way: memberlist` did this on every shutdown: SIGTERM arrives, the agent calls `Stop()`, `Stop()` sends on a channel that doesn't exist, and the process sits there until the orchestrator loses patience and SIGKILLs it. Graceful shutdown was impossible, and had been for a while. My guess is most clustered deployments use the serf discovery backend instead, so nobody's watchdog ever filed the bug.

## Why close and not send

The obvious one-character-adjacent fix is `make(chan struct{})` in the constructor and keep the send. That stops the nil deadlock, but it's still the wrong primitive. The stop channel exists to tell a background pruner goroutine to exit, and a send on an unbuffered channel is a handshake: it blocks until a receiver is actively waiting on the other side. Call `Stop()` before the pruner reaches its `select`, or after it already exited, and you're blocked again — on a channel that now exists, which makes it far more annoying to debug.

`close` is a latch. It's a persistent broadcast that needs no receiver, works no matter when the pruner checks, and wakes every current and future waiter. Paired with `sync.Once` it's also idempotent, which matters because shutdown paths in a broker tend to get called from more than one place as cleanup code accretes:

```go
func (d *Delegate) Stop() {
	d.stopOnce.Do(func() {
		close(d.stop)
	})
}
```

## The channel Stop had no business closing

The old `Stop()` also closed `d.msgCh`. That channel is the agent's inbound message queue — the delegate is handed a send-only reference to it, it doesn't own it. Meanwhile memberlist calls `NotifyMsg` from its own handler goroutines whenever a gossip message arrives. Those two things are on a collision course by construction: `Stop()` closes the channel while a memberlist handler is mid-`NotifyMsg`, and that's a send-on-closed-channel panic. Not an error you can handle — a runtime panic, during shutdown, which is precisely when you're least equipped to deal with one. The fix is to simply not close it. The agent owns the channel, the agent decides when it dies, and a late message landing in a buffer nobody reads anymore is harmless.

## The map that gossip raced

While I was in there, `LocalState()` turned out to have the mirror-image bug. memberlist's documentation is blunt about delegate methods: they "can and generally will be called concurrently." `MergeRemoteState()` took the delegate's lock before merging remote state into `d.State`. `LocalState()` wrote to and marshaled that same map without touching the lock at all:

```go
func (d *Delegate) LocalState(join bool) []byte {
	if d.server != nil {
		d.State[d.LocalNode.Name] = d.server.Info.ClientsConnected
	}
	bs, _ := json.Marshal(d.State)
	return bs
}
```

Two overlapping push/pulls, or a push/pull during a join, and you get Go's fatal `concurrent map writes` — the runtime detects it and kills the process, no recover, no defer. Even `Membership.Stat()` was complicit: it returned `m.delegate.State` directly, handing every caller a live reference into the map gossip was actively mutating. And `ClientsConnected` itself is written elsewhere with `atomic.AddInt64`, so reading it plain here was a data race on top of the map race.

`LocalState` now takes the write lock and reads the counter atomically, and there's a new `Stats()` that returns a copy under the read lock; `Stat()` uses that. Callers get a snapshot they can sort, format, and mutate without holding anything or corrupting anything.

## Proving it with the race detector

The new `delegate_test.go` covers the shapes of all three failures: `Stop` returning at all, `Stop` twice, `NotifyMsg` after `Stop` not panicking, a stress test that hammers `LocalState`, `MergeRemoteState`, and `Stats` from a dozen goroutines for a few hundred rounds, and a snapshot-isolation check that mutating a `Stats()` result can't reach back into the delegate. `go test -race ./cluster/discovery/mlist/` passes on the fix. Running the same file against main was the satisfying part: the Stop test deadlocks immediately and the stress test lights up the race detector like a pinball machine. Tests that fail this loudly on the old code are the ones worth keeping.

The full change is [wind-c/comqtt#193](https://github.com/wind-c/comqtt/pull/193). The blast radius in production is anyone running a clustered comqtt broker on the memberlist backend: every rolling restart was a hung process until the kill timeout, and every busy gossip period was a coin flip against a fatal map panic. Both failure modes had been quiet for a long time — not because they were rare, but because the symptoms (a stuck pod, a crashed node) look like infrastructure noise until you go read the delegate.
