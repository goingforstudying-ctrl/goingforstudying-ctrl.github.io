---
layout: post
title: "The close that raced the send"
permalink: /notes/the-close-that-raced-the-send/
categories: [concurrency, go, mqtt]
excerpt: "Stop closed a channel that serf's forwarder goroutines were still sending on. The race detector caught it in a test; the same interleaving can panic instead of shutting down cleanly."
---

The race detector pointed at two stacks that each made sense on their own:

```
WARNING: DATA RACE
Write at 0x00c000220c50 by goroutine 11:
  runtime.closechan()
  serf.(*Membership).Stop()        membership.go:141
Previous read at 0x00c000220c50 by goroutine 28:
  runtime.chansend()
  serf.(*serfQueries).stream()     internal_query.go:101
```

`closechan` in our `Stop()`, `chansend` inside hashicorp serf's own `stream()` forwarder. One channel, two different goroutines, and the dangerous half of the pair was ours.

This fell out of comqtt's cluster tests under `-race`, specifically `TestSendToOthers`. Shutdown-adjacent race warnings are common enough that I almost filed it as test noise, but the stacks said otherwise. `Membership.Stop()` did `Leave`, `Shutdown`, and then `close(m.serfCh)`. Serf's `Shutdown()` closes its internal `shutdownCh` and starts winding down, but it never waits for the `serfQueries.stream()` goroutine that forwards events into the channel we handed it. If an event is still queued when we close, that forwarder's `select` can pick the event case over the shutdown case and send on the channel we just closed.

A rolling restart can put shutdown and gossip traffic on the same timeline. If the send happens after the close, Go panics with `send on closed channel`.

## The receiver was closing the sender's channel

The deeper problem was ownership. Serf is the only sender on `serfCh`; comqtt only receives. Go's channel idiom puts the close in the sender's hands, precisely so the sender can promise it's done before anyone releases the channel. Here the receiver was closing a channel the sender was still using, and the old code carried a comment admitting a second `Stop()` call would panic on the double close. Two panics for the price of one.

The fix moves the stop signal to a channel we actually own:

```go
func (m *Membership) Stop() {
	m.stopOnce.Do(func() {
		if err := m.serf.Leave(); err != nil {
			log.Error("serf leave", "error", err)
		}
		if err := m.serf.Shutdown(); err != nil {
			log.Error("serf shutdown", "error", err)
		}
		// serfCh stays open on purpose: serf's forwarder goroutines
		// can outlive Shutdown, so closing it here races with (or
		// panics) a send still in flight.
		close(m.doneCh)
	})
}
```

The event loop stops ranging over `serfCh` — a range that would now block forever, since nothing closes it — and selects instead:

```go
func (m *Membership) eventLoop() {
	for {
		select {
		case <-m.doneCh:
			return
		case e := <-m.serfCh:
			m.handleEvent(e)
		}
	}
}
```

`serfCh` is simply never closed. Once serf's goroutines wind down there are no senders left, the channel is unreachable, and the garbage collector takes it like any other dead value. `sync.Once` makes the double-`Stop()` panic structurally impossible, which is a nicer guarantee than a comment hoping nobody calls it twice.

I went through the alternatives before settling on this. Waiting for serf's forwarder goroutines to finish before closing would be the textbook answer, but serf doesn't expose a way to wait on them — that's an upstream API change, and a much bigger one. Draining `serfCh` after shutdown doesn't fix the ownership problem; there's always another event behind the drain. Signaling our own loop and leaving the sender's channel alone was the smallest change that made the ownership honest. That's the version in [the PR](https://github.com/wind-c/comqtt/pull/201).

`doneCh` tells the loop to stop; it does not impose a strict cutoff on event delivery. When the stop case and an event are both ready, Go's `select` can pick the event. Once the loop returns it stops consuming events. This fix does not promise to drain all queued events either.

## Testing shutdown under concurrent sends

`TestStopRacingEventSend` keeps a goroutine sending to `serfCh`, waits briefly, then calls `Stop()` twice before stopping the sender. That stresses the send-versus-close path and checks repeated shutdown, without forcing a specific interleaving. The [upstream PR](https://github.com/wind-c/comqtt/pull/201) reports an earlier race in `TestSendToOthers` and a passing `./cluster/...` run with `-race -count=2 -shuffle=on` after the fix.

Who hits this: anyone running comqtt as a clustered MQTT broker with serf discovery, during any shutdown that happens under gossip load — rolling deploys, node replacement, autoscaling down. The failure mode is a panic in the middle of the broker's exit path, which turns a graceful leave into a crash and whatever session churn comes with it. Shutdown bugs are easy to dismiss because they happen when the process is ending anyway; a panic that loses in-flight messages and masks the exit code is a worse ending than the one you planned.
