---
layout: post
title: "The purge that skipped an unacknowledged JetStream message"
permalink: /notes/the-ack-floor-that-jumped/
categories: [distributed-systems, messaging]
excerpt: "After a filtered purge, JetStream advanced an AckAll consumer’s ack floor over a surviving unacknowledged message, causing a later redelivery to skip it."
---

Message 2 was never acked, but a later redelivery skipped it.

In [issue #8648](https://github.com/nats-io/nats-server/issues/8648), JustDimus-Veeam described a durable pull consumer with `AckPolicy: All`. After acknowledging message 1, the consumer fetches 2–5 without acknowledging them. An operator purges 3 and 4 by subject. The consumer NAKs the batch and fetches again: both survivors, 2 and 5, return, but the stream ack floor has jumped from 1 to 4. After another NAK, the subsequent fetch returns only message 5. Message 2 is skipped by this consumer even though it was never acknowledged. The reporter supplied a single-file .NET reproducer and reported the same behavior on v2.12.8 and v2.15.0.

## Two operations, one code path

Under `AckPolicy: All`, acking a message acknowledges every message below it. Batch consumers lean on that: fetch fifty, ack the last one, done. The implementation tracks two floors — `asflr` for the stream sequence, `adflr` for the delivery sequence — plus a `pending` map of everything delivered but not yet acked. A regular AckAll ack moves both floors to the acked sequence and deletes every pending entry at or below it. Correct, when a client asks for exactly that.

Termination is a different animal. When a pending message disappears from the stream — filtered purge, retention limits, max age — the consumer terminates its delivery so it isn't redelivered forever. The bug is where that termination landed: `processTermLocked` fed the terminated sequence into the same `processAckMsgLocked` AckAll branch as a client ack. Terminating stream message 4 advanced the cumulative acknowledgment state past earlier pending entries as a side effect. Nobody had acknowledged 2. The floor said otherwise.

Two paths fed deleted messages into that funnel. `decStreamPending`, the store's deletion notification, terminated the message directly. And `consumer.purge` on a filtered purge only walked the pending map when the purge moved the stream's first sequence past the consumer's ack floor:

```go
if o.asflr < sseq {
    o.asflr = sseq - 1
    // remove those no longer relevant from pending...
}
```

Purge messages 3 and 4 with the floor at 1 and the guard fails, so the pending entries survive — until a redelivery attempt fails to load them from the store and they fall into the term funnel anyway. And on the runs where the walk did execute, it pushed `adflr` forward across entries that were still pending.

## Scoping the removal to the message

The fix threads an `explicit` marker through every layer. Server-side removals — `decStreamPending`, the failed-redelivery path in `getNextMsg`, the deleted-entry cleanup in `consumer.purge` — mark their termination explicit. Under AckAll (and AckFlowControl, which behaves like it) an explicit ack is scoped to its own sequence:

```go
case AckAll, AckFlowControl:
    if explicit {
        // Server-side removal of a deleted message: only this sequence,
        // never the ones below it.
        if p, ok := o.pending[sseq]; ok {
            delete(o.pending, sseq)
            dseq = p.Sequence
            o.moveAckFloor(dseq, sseq)
        }
        ...
        break
    }
```

`moveAckFloor` still advances the floors across sequences that are already clear — it just never crosses a live pending entry. The tempting shortcut would be "termination never moves the floor," but then a terminated sequence at the bottom of the range would pin the floor forever and the consumer state would never compact. The scoped version gets both: the survivor keeps its pending entry, and the bookkeeping still tightens where it legitimately can.

The same flag flows into `updateAcks`, onto the `ConsumerStore.UpdateAcks` interface, and through both the file and memory stores, each of which falls through to its per-message path when the flag is set. The purge walk also moved outside its `o.asflr < sseq` guard, so it can clean up missing pending entries even when a filtered purge does not advance the floor.

## A flag that has to survive Raft

The clustered case is the part I found most interesting. Consumer state operations replicate through Raft as byte-encoded commands, and `updateAcksOp` was two varints: delivery sequence, stream sequence. Marking an ack explicit means adding a third piece of data to a command that older replicas have to keep decoding. The change appends an optional trailing `1` byte, and the updated decoder recognizes it when present:

```go
if bi < len(buf) && buf[bi] == 1 {
    explicit = true
}
```

The older decoder reads the two varints and ignores trailing data, so an older replica may still apply the previous cumulative semantics. The encoding is backward-compatible; the scoped-removal behavior should not be assumed across a mixed-version cluster until the relevant servers are upgraded.

One behavior deliberately stayed put: a client-sent `+TERM` under AckAll still works like a regular ack and acknowledges everything below it. `TestJetStreamAckAllClientTermAcksBelow` preserves that existing implementation behavior so that the scoped semantics stay reserved for these server-side removals.

The primary regression recreates the key state from the report against both memory and file stores: floor at 1, pending 2 through 5, purge the shared subject of 3 and 4, then assert 2 and 5 stay pending, the floor doesn't move, and both return after `AckWait`. Unlike the reporter's client program, this test uses the acknowledgment timer rather than replaying the two NAK batches. The new regression failed on the old code and passed with the fix. A second test drives a single-message delete through `decStreamPending`; a third removes a message while it sits queued for redelivery — simulating a deletion signal missed during a leader change — and lets the next pull walk into the gap.

## Who this bites

AckAll consumers on streams with pending-message deletions are exposed to this failure mode, including the reported filtered purge. The termination advisory identifies the deleted message, not the surviving message incorrectly removed from the consumer's pending state. If processing fails and depends on redelivery, the affected consumer can skip that surviving record without an error. This is missing redelivery for that consumer, not evidence that the survivor was deleted from the stream.

My [nats-server PR #8659](https://github.com/nats-io/nats-server/pull/8659) merged on November 23, 2026. Both stable releases [v2.14.11](https://github.com/nats-io/nats-server/releases/tag/v2.14.11) and [v2.15.4](https://github.com/nats-io/nats-server/releases/tag/v2.15.4) on December 15 credit the fix. The [official NATS Helm chart 2.15.4](https://github.com/nats-io/k8s/releases/tag/nats-2.15.4), released December 21, [defaults to the `nats:2.15.4-alpine` server image](https://github.com/nats-io/k8s/blob/nats-2.15.4/helm/charts/nats/values.yaml). The [FreeBSD ports main branch](https://github.com/freebsd/freebsd-ports/commit/ca09499fb10c860f422f667583ae462c6b62efa9) also moved its build recipe to 2.15.4 on December 21, while the 2026Q4 recipe still lists 2.15.0. Separately, [Alpine Linux Edge community](https://pkgs.alpinelinux.org/package/edge/community/x86_64/nats-server) lists a native `nats-server 2.15.4-r0` x86_64 package; its [pinned build recipe](https://github.com/alpinelinux/aports/blob/c1671eaa0175488bd14cefee65693701cbc70d3b/community/nats-server/APKBUILD) builds the same upstream release, distinct from the container image. [Kix's experimental JetStream package guide](https://kix.run/docs/how-to/package-task-guides/deploy-nats-jetstream/) documents the same 2.15.4 Alpine image. These are distribution and integration references, not evidence of an Alpine stable or FreeBSD quarterly package, a production deployment, or a JetStream regression retest. In particular, the Alpine recipe excludes the server and integration test packages from its checks.

A different kind of downstream evidence comes from [Uberware's SQI v0.6.0](https://github.com/uberware/sqi/releases/tag/v0.6.0), an open-source render-farm manager released on December 22. Its [tagged Go module](https://github.com/uberware/sqi/blob/v0.6.0/go.mod) pins NATS Server v2.15.4, and its [operations guide](https://github.com/uberware/sqi/blob/v0.6.0/docs/operations.md) identifies that version as its embedded broker. This establishes a released application's dependency choice, not confirmation that its binaries or deployments exercised the AckAll regression.

[Implementation and tests](https://github.com/nats-io/nats-server/pull/8659/files).
