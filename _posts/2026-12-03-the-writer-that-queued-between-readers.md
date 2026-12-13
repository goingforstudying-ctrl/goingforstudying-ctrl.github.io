---
layout: post
title: "The writer that queued between two read locks"
permalink: /notes/the-writer-that-queued-between-readers/
categories: [concurrency, go]
excerpt: "A recursive read lock, a queued writer, and an MQTT resend loop that never ran again. Plus a quota counter that climbed past its own maximum."
---

I was load-testing comqtt, an MQTT broker written in Go, with a pack of QoS 1 publishers hammering one slow subscriber, when the subscriber's read loop wedged solid. Not slow — wedged. A goroutine dump showed two goroutines parked on each other: the client loop stuck inside `Inflight.NextImmediate`, and a publisher stuck inside `Inflight.Set`. Neither was ever going to move again.

The dump made more sense once I read the locking:

```go
func (i *Inflight) NextImmediate() (packets.Packet, bool) {
	i.RLock()
	defer i.RUnlock()

	m := i.GetAll(true) // GetAll also takes RLock
	...
}
```

`NextImmediate` takes a read lock, then calls `GetAll`, which takes the same read lock again. Recursive read locking feels harmless — readers don't exclude each other, right? But Go's `sync.RWMutex` has a rule that bites exactly here: once a writer is queued, new readers block behind it. That rule exists to keep writers from starving, and it turns recursive read locking into a deadlock machine.

The interleaving writes itself. The subscriber's goroutine acquires the first `RLock`. A publisher's `Set` — a writer — queues up waiting for it. The subscriber's goroutine reaches the second `RLock` inside `GetAll`, and now it counts as a new reader, so it blocks behind the queued writer. The writer waits on the first read lock; the holder of the first read lock waits on the writer. Nobody moves. And because `NextImmediate` sits in the per-client packet loop — `processPacket` reaches the resend block whenever inflight is non-empty and send quota is free — the whole client hangs, not just one redelivery.

The fix was to stop taking the lock twice. I split `GetAll` into a locking wrapper and a `getAllNoLock` that assumes the caller already holds it:

```go
func (i *Inflight) GetAll(immediate bool) []packets.Packet {
	i.RLock()
	defer i.RUnlock()
	return i.getAllNoLock(immediate)
}

func (i *Inflight) NextImmediate() (packets.Packet, bool) {
	i.RLock()
	defer i.RUnlock()

	m := i.getAllNoLock(true)
	...
}
```

One lock per call path, no recursion, no window for a writer to slip between two acquisitions.

## Two more bugs in the same forty lines

While I was staring at `inflight.go`, two more things looked wrong, and both turned out to be real.

The quota counters were doing load-then-add:

```go
if atomic.LoadInt32(&i.sendQuota) > 0 {
	atomic.AddInt32(&i.sendQuota, -1)
}
```

That check and that add are two separate atomic operations, which makes them one non-atomic operation. Publishers targeting the same subscriber each run on their own goroutine, so two of them can both observe quota above zero and both decrement, or both observe below max and both increment. I wrote a stress test with 32 goroutines slamming the counter and watched it climb to 65 against a maximum of 64. A quota that can exceed its own maximum stops being a quota.

The fix is a CAS loop that folds the bound into the atomic operation:

```go
for {
	q := atomic.LoadInt32(&i.sendQuota)
	if q <= 0 || atomic.CompareAndSwapInt32(&i.sendQuota, q, q-1) {
		return
	}
}
```

The comparison and the decrement now succeed or fail together, so the invariant holds no matter how many goroutines are pushing.

The third bug was quieter. `GetAll` sorts packets for resend-on-reconnect, and it sorted like this:

```go
sort.Slice(m, func(i, j int) bool {
	return uint16(m[i].Created) < uint16(m[j].Created)
})
```

`Created` is an int64 unix timestamp. Casting it to uint16 keeps only the low 16 bits, so the sort key wraps every 65,536 seconds — roughly every 18 hours. Packets created across the wrap boundary order wrong: my test case with timestamps 65534 through 65537 came back as 65536, 65537, 65534, 65535. On a broker that stays up for days, any reconnecting client's resend queue scrambles twice a day. Comparing the int64s directly is the whole fix.

## Proving each one

I added a regression test per bug in [the PR](https://github.com/wind-c/comqtt/pull/174). The deadlock repro seeds one inflight packet, hammers `Set` from a background goroutine, and calls `NextImmediate` 500 times — on the old code it hits the 10-second timeout every run, and with the split lock it finishes in about 0.2 seconds. The quota storm runs 32 goroutines through 2,000 decrements and then 2,000 increments, asserting the counter lands exactly on 0 and exactly on 64. The sort test straddles the uint16 wrap. The full package passes under `go test ./mqtt/ -race`.

One question I left open in the PR: whether CAS loops are the right call for the quota counters versus just taking the existing mutex. CAS keeps that hot path lock-free, which felt worth it on a broker's send path — but a maintainer could reasonably prefer the simpler version.

Who hits this: anyone running comqtt with QoS 1 traffic and slow consumers. QoS 1 is the level you pick specifically because you want redelivery guarantees, and the deadlock lives exactly on the resend path those guarantees depend on.
