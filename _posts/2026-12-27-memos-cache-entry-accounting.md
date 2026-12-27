---
layout: post
title: "The cache that outgrew its own cap"
permalink: /notes/memos-cache-entry-accounting/
categories: [concurrency, go]
excerpt: "A Go cache whose entry count was updated in a separate step from its map. Concurrent expiry could drive the count negative and suppress size-based eviction."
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

Two goroutines reading the same expired key both run that block. Two deletes, two decrements, one entry. The same shape appears when a reader races the background sweeper. `Size()` drifts negative, and while the count sits artificially low, the `MaxItems` check in `SetWithTTL` can fail to trip even when the map exceeds the limit. `cleanupOldest` is skipped, and the cache can exceed its configured threshold.

The same stale `Get` has a second failure mode: it deletes whatever is currently stored under the key, including a fresher entry a concurrent `Set` stored a microsecond earlier. The fresh write just vanishes.

`SetWithTTL` had the mirror-image bug. Load, then Store. Two writers on the same key can both take the "doesn't exist" branch and both increment. And `Close` could `close(stopChan)` twice if two callers raced the select, which panics.

The fix stores `*item` pointers instead of `item` values and leans on pointer identity. Expiry and oldest-entry removal now decrement the counter only when the goroutine actually removes the exact entry it observed:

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

`cleanupOldest` needed different treatment. The atomic counter can transiently over-count while other writers hold reservations for keys they haven't published yet, so the eviction decision now counts the entries actually in the map during the same scan that picks the eviction candidates. If the scan sees at most the configured limit, nothing gets evicted merely because of an in-flight reservation. `sync.Map.Range` is not a consistent snapshot under concurrent mutation, so this is an eviction guard, not a linearizable hard size limit.

The part I keep coming back to is that the read path needs no new cache-wide mutex. `sync.Map` already shipped the compare-and-swap primitives; the original code just wasn't using them. The individual map operations now establish which caller owns the corresponding accounting change. The map and counter still are not one atomic object, so `Size()` can over-count transiently while a reservation is in flight.

The regression tests are built one per failure mode. Fifty rounds of 32 readers racing to read the same just-expired key, asserting `Size()` returns to zero each round and the eviction callback fires exactly once. A fresh set survives a stale expiry removal. Overwrite accounting settles at the true key count. Concurrent `Close` calls no longer close the channel twice. The PR reports that the regressions fail on the old code and pass on the new, with `go test -race ./store/cache` clean. The racing-reader and overwrite tests exercise repeated concurrent schedules rather than forcing every possible interleaving.

What does this mean in memos specifically? The [store configuration](https://github.com/usememos/memos/blob/26.11.0/store/store.go) creates separate caches for instance settings, users, and user settings, each with a 1,000-item eviction threshold and a ten-minute default TTL. Persistent undercounting can suppress size-based eviction and increase memory use while expiration cleanup continues. The vanished fresh write is a different cost: a cache miss that can force a database refetch. These are code-level risks, not evidence of a measured production memory leak or an out-of-memory incident.

My [memos PR #6513](https://github.com/usememos/memos/pull/6513) merged on November 1, 2026. The same day's stable [Memos 26.11.0 release notes](https://github.com/usememos/memos/releases/tag/26.11.0) explicitly list the cache-accounting and fresh-write fix, and the [tagged source](https://github.com/usememos/memos/blob/26.11.0/store/cache/cache.go) includes the new reservation and conditional-deletion logic. [Implementation and tests](https://github.com/usememos/memos/pull/6513/files).

The [Umbrel deployment manifest](https://github.com/getumbrel/umbrel-apps/blob/master/memos/docker-compose.yml) pins the upstream `neosmemo/memos:26.11.3` image by digest, and the [26.11.3 cache source](https://github.com/usememos/memos/blob/26.11.3/store/cache/cache.go) retains this entry-accounting fix. That is downstream packaging evidence, not evidence that anyone has reproduced the cache race on an Umbrel deployment. Two separate follow-ups in that version also make every `Close` caller wait for cleanup ([#6554](https://github.com/usememos/memos/pull/6554)) and report the actual removed value from `Clear` ([#6593](https://github.com/usememos/memos/pull/6593)).
