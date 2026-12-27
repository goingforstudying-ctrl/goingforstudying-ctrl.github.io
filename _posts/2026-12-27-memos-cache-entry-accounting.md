---
layout: post
title: "The cache that outgrew its own cap"
permalink: /notes/memos-cache-entry-accounting/
categories: [concurrency, go]
excerpt: "A Go cache whose entry count was updated in a separate step from its map. Under race-detector load, the count went negative and the cap quietly stopped working."
---

I was reading through the cache package in memos' store while looking at something else when I noticed that the entry count and the map contents were mutated in separate steps. `itemCount` is an atomic counter, `data` is a `sync.Map`, and every operation touched both — but nothing held the two together. Under concurrent load the count and the contents drift apart, and the drift compounds.

The original `Get` on an expired entry did this:

```go
if time.Now().After(itm.expiration) {
    c.data.Delete(key)
    (&c.itemCount).Add(-1)
    ...
}
```

Two goroutines reading the same expired key both run that block. Two deletes, two decrements, one entry. The same shape appears when a reader races the background sweeper. `Size()` drifts negative, and once the count sits artificially low, the `MaxItems` check in `SetWithTTL` never trips. `cleanupOldest` silently stops running, and a cache configured with a cap grows without one.

The same stale `Get` has a second failure mode: it deletes whatever is currently stored under the key, including a fresher entry a concurrent `Set` stored a microsecond earlier. The fresh write just vanishes.

`SetWithTTL` had the mirror-image bug. Load, then Store. Two writers on the same key can both take the "doesn't exist" branch and both increment. And `Close` could `close(stopChan)` twice if two callers raced the select, which panics.

The fix stores `*item` pointers instead of `item` values and leans on pointer identity. Every removal now only counts when the goroutine actually removed the exact entry it observed:

```go
if c.data.CompareAndDelete(key, value) {
    (&c.itemCount).Add(-1)
    if c.config.OnEviction != nil {
        c.config.OnEviction(key, itm.value)
    }
    return nil, false
}
// The expired entry was replaced while we looked at it; read the fresher one.
```

Writes go through `LoadOrStore` plus `CompareAndSwap` in a retry loop, with the count incremented before the entry is published so a concurrent removal can't decrement a count that was never incremented. If another writer wins the publish race, we undo the reservation and retry. `Close` gets an `atomic.Bool` guard.

`cleanupOldest` needed different treatment. The atomic counter can transiently over-count while other writers hold reservations for keys they haven't published yet, so the eviction decision now counts the entries actually in the map during the same scan that picks the eviction candidates. If the map itself isn't over the limit, nothing gets evicted — the counter was lying.

The part I keep coming back to is that the read path stays lock-free. `sync.Map` already shipped the compare-and-swap primitives; the original code just wasn't using them. Every fix here is swapping a compound operation (check-then-act) for an atomic one (act-then-verify). The concurrency was always available; the accounting just hadn't been made part of the map operations themselves.

The regression tests are built one per failure mode. Fifty rounds of 32 readers racing to read the same just-expired key, asserting `Size()` returns to zero each round and the eviction callback fires exactly once. A fresh set survives a stale expiry removal. Overwrite accounting settles at the true key count. Concurrent `Close` is safe. All of them fail on the old code and pass on the new, and `go test -race` over the package is clean.

What does this mean in memos specifically? The store keeps its instance settings, users, and user settings behind this cache with a 1000-item cap and a ten-minute TTL. The count drift is a slow memory leak — invisible for months on a long-running self-hosted instance, until the box runs out of RAM and the cache has long since stopped enforcing its own limit. The vanished fresh write is a cheaper failure: a cache miss that forces a refetch from the database. Annoying, but the growth is the one that takes the server down. My [memos PR #6513](https://github.com/usememos/memos/pull/6513) merged on November 1, 2026. [Implementation and tests](https://github.com/usememos/memos/pull/6513/files).
