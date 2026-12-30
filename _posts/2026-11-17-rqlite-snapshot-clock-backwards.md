---
layout: post
title: "The clock went backwards and the snapshots lied about their order"
permalink: /notes/rqlite-snapshot-clock-backwards/
categories: [distributed-systems, consensus]
excerpt: "rqlite snapshot IDs embed a wall-clock timestamp. If the clock steps backwards between two snapshots at the same term and index, the newer one sorts as older."
---

Snapshot IDs in rqlite embed three things: the Raft term, the Raft index, and a wall-clock millisecond timestamp. The sort order that decides which snapshot is "newest" uses all three. When two snapshots share a term and an index, the timestamp breaks the tie.

That design is fine as long as the wall clock is honest. The bug shows up when it isn't.

The trigger is any event that steps the clock backwards: an NTP slew that ends up as a step, a VM migration, a manual `date` adjustment, a host resuming from a long pause with a skewed RTC. Between the step and the next snapshot, rqlite can produce a snapshot whose timestamp is *earlier* than the snapshot it's replacing — same term, same index, smaller msec field. From the sort order's point of view, the newer state looks older.

## Where the wrong order actually bites

The snapshot store keeps a set of on-disk snapshots and answers questions like "give me the newest one" or "give me the newest full snapshot." Those queries feed real decisions: which snapshot to restore from on startup, which one to send to a follower that's fallen behind, which ones are safe to reap.

If the order is wrong, a stale snapshot can win "newest," despite a newer representation at the same Raft position. This can change which snapshot is selected or where the set is partitioned. That is the store-level ordering failure; the regression tests do not establish that a follower actually received stale data or a production restart rolled back state.

Rohan Padhye's [original report #2746](https://github.com/rqlite/rqlite/issues/2746) came from Antithesis testing. Maintainer Philip O'Toole isolated the clock-ordering problem in [#2809](https://github.com/rqlite/rqlite/issues/2809): a reap creates a new full snapshot at the same Raft position; if the clock steps backwards, a newly named snapshot can sort before the one it replaces or is compared with.

I find this shape of bug uncomfortable in a particular way. Everything downstream of the sort order trusts it completely. The order is the invariant. If you break it, the failures show up one or two layers removed from the actual mistake, in code that has every reason to assume the sort was correct.

## The fix is a floor, not a clock correction

The natural first instinct is "make the clock monotonic." That's not really a thing rqlite can do — it gets its time from the operating system, and the operating system is allowed to step backwards. Trying to detect and compensate for every possible clock behavior inside the namer turns a simple component into a time-keeping subsystem.

O'Toole [proposed a local timestamp floor](https://github.com/rqlite/rqlite/issues/2809#issuecomment-5750915131) and added [the typed term/index filter in #2810](https://github.com/rqlite/rqlite/pull/2810). In my AI-assisted [implementation #2812](https://github.com/rqlite/rqlite/pull/2812), we wired that filter into the namer and revised its API during review. When naming a new snapshot, look at existing snapshots at the same term and index, if the newest matching snapshot's ID parses, set the floor to its timestamp plus one, and choose the larger of the floor and the current time. The code below shows the final API shipped in v10.3.6:

```go
func (sn *SnapshotNamer) MakeName(set SnapshotSet, term, index uint64) string {
    minMsec := int64(0)
    if newest, ok := set.WithTermIndex(term, index).Newest(); ok {
        if _, _, msec, err := ParseSnapshotName(newest.id); err == nil {
            minMsec = msec + 1
        }
    }
    return sn.makeName(term, index, minMsec)
}
```

The floor lands in a private helper, `makeName`, which raises the clock reading to `minMsec` if it is below the floor. The result is a local ordering guarantee relative to the valid same-term/index snapshots in the set provided to the namer, even when the wall clock moves backwards. The released version also clamps pre-epoch readings to zero.

When there is no matching snapshot, the positive-clock name is unchanged. The lookup is not free: `Create` now scans the store to obtain the set, while reap reuses its existing scan. No performance benchmark was reported here.

## Placing the read is the tricky part

The namer needs to see a set of snapshots that is safe to scan while the store is mutable. `Create` and reap both use the set for name generation, but their locking scopes are different.

`Store.Create` scans the directory under the read lock, so the scan itself cannot race with a concurrent write-locked reap. It releases the read lock before generating the name and opening the sink; this is not a lock held across the entire snapshot creation. `reapInternal` runs under the caller's write lock and reuses the set it already scanned rather than asking for a fresh one.

`Clone` was left outside the change; it reports an ID collision directly. The timestamp-floor guarantee described here applies to the set-aware naming used by `Create` and reap, not every snapshot operation.

The intermediate merged #2812 still had a generation-bump collision loop, but O'Toole removed the generation field, argument and retry loop in [#2819](https://github.com/rqlite/rqlite/pull/2819) before the release. The timestamp floor handles the same-millisecond case as well as a backwards step relative to the supplied set, so the shipped filename could stay at its original three fields. It does not promise globally unique names for simultaneous calls with identical inputs and an unchanged set.

## The tests pin the clock and step it backwards

The namer takes a `nowFn` — a function that returns the current time — so tests can drive it with a fixed clock. That's been there since before this patch. What's new is using it to set up the failure case directly: create a snapshot at time T, step the clock backwards to T−Δ, create another snapshot at the same term and index, and assert the second one sorts after the first.

Two regression tests do that against the real `Store`. One drives `Create` with a stepped-back clock and checks the resulting ID has the floor-applied timestamp. The other drives `Reap` the same way — reap produces a new snapshot internally, so the same path has to hold. The PR reports that `go test -race ./snapshot/` passed with the change. These are targeted clock and store tests, not a reproduction of a production deployment or follower recovery.

The unit tests around the floor itself cover the edge cases that the integration tests don't reach cleanly: what happens when the clock is ahead of every existing snapshot (the floor is ignored), when the set is empty (no floor), when the newest existing ID doesn't parse (fall back to no floor rather than crash), and, in the released version, when the clock is exactly the existing timestamp (the new timestamp advances by one).

## Who runs into this

Anyone running rqlite on infrastructure where the clock isn't a guarantee. VMs that migrate between hosts. Containers on hosts with aggressive NTP corrections. Anything that suspends and resumes. The window is narrow: it involves snapshots at the same term and index. The concrete demonstrated risk is a wrong store ordering; that matters because consumers use the ordering to choose files and snapshots.

The patch doesn't try to detect bad clocks. It just removes the assumption that the wall clock is part of the correctness story.

My [rqlite PR #2812](https://github.com/rqlite/rqlite/pull/2812) merged on September 22, 2026. The timestamp-floor implementation and O'Toole's follow-up both shipped in [v10.3.6](https://github.com/rqlite/rqlite/releases/tag/v10.3.6); the [release changelog](https://github.com/rqlite/rqlite/blob/v10.3.6/CHANGELOG.md) credits my handle and Rohan for the ordering fix. [Namer change and clock-stepping tests](https://github.com/rqlite/rqlite/pull/2812/files).

A downstream example is Open Pryv: its [2.0.0-rc.88 build recipe](https://github.com/pryv/open-pryv.io/blob/2.0.0-rc.88/Dockerfile#L31-L53) pins official rqlite 10.6.0 Linux archives, and a [later exact source recipe](https://github.com/pryv/open-pryv.io/blob/156711c688ce4e68bc94044aa547da98a4116aa0/Dockerfile#L35-L56) pins 10.11.1. Both rqlite tags contain the #2812 merge ([10.6.0 ancestry](https://github.com/rqlite/rqlite/compare/0b3efe2dd589898d66aa1517ed2e0b8e40291e0d...v10.6.0), [10.11.1 ancestry](https://github.com/rqlite/rqlite/compare/0b3efe2dd589898d66aa1517ed2e0b8e40291e0d...v10.11.1)). This is downstream package-selection evidence, not proof that either image ran in production or that Open Pryv independently reproduced the backwards-clock case.
