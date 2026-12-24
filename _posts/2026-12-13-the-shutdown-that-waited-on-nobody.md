---
layout: post
title: "The shutdown that waited on nobody"
permalink: /notes/the-shutdown-that-waited-on-nobody/
categories: [go, concurrency]
excerpt: "A shutdown bug in comqtt’s memberlist delegate came down to three questions: who owns the signal, who owns the queue, and who owns the state?"
---

I found the first problem while reading the shutdown path for comqtt's memberlist delegate. Its background worker had a stop channel, but the constructor never initialized it. In Go, a send on a nil channel waits forever. That was enough to explain why calling the old delegate's `Stop()` could hang. It didn't tell me how often users ran into it in production.

## Signal stop without waiting for a receiver

Initializing the channel would fix the nil send, but an unbuffered send would still require a receiver to meet it. Closing the channel makes the signal persistent: a worker can observe it now or later. The fix initializes the stop channel and uses `sync.Once` to make closing it safe on repeated calls. `Stop()` signals the worker; it doesn't wait for the worker to finish.

The delegate also used to close the inbound message queue. That queue belongs to the agent. Leaving it open removes a collision between the delegate’s shutdown and normal notification delivery. The test verifies that calling `Stop()` doesn't close the queue or prevent a later notification from being handed to it. It doesn't promise that a shutting-down agent will process that message.

## Return a snapshot, not a live map

The state callbacks shared a map, but only some accesses used the lock. The change makes local state updates and encoding use the same lock as remote updates, reads the client counter atomically, and makes `Stat()` return a snapshot. Callers can inspect or edit their copy without touching the delegate's map.

The focused tests cover a returning and repeatable `Stop()`, notification delivery after `Stop()`, concurrent access to state, and isolation of the returned snapshot. Maintainer wind-c [independently verified all three defects on main](https://github.com/wind-c/comqtt/pull/193#pullrequestreview-5824057619) with negative controls and reported ten race-enabled test runs, vet, and build passing on the fix. The original full-suite run still had two failures that were also present on unchanged main.

[PR #193](https://github.com/wind-c/comqtt/pull/193) merged on November 9 and is included in [comqtt v2.6.8](https://github.com/wind-c/comqtt/releases/tag/v2.6.8). The preceding [v2.6.7 source](https://github.com/wind-c/comqtt/blob/v2.6.7/cluster/discovery/mlist/delegate.go) still uses the old shutdown path; the [v2.6.8 source](https://github.com/wind-c/comqtt/blob/v2.6.8/cluster/discovery/mlist/delegate.go) contains the fix and [all five delegate regression tests](https://github.com/wind-c/comqtt/blob/v2.6.8/cluster/discovery/mlist/delegate_test.go). This establishes the tagged release, not a production rollout.

The distinction I'd keep from this patch: handing a component a channel doesn't give it the right to close it, and handing a caller a map doesn't have to give it the live state.
