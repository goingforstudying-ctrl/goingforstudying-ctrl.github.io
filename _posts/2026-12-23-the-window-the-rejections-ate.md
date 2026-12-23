---
layout: post
title: "The receive window the rejections ate"
permalink: /notes/the-window-the-rejections-ate/
categories: [mqtt, go]
excerpt: "In comqtt, a client that rejected one QoS 2 publish lost its whole delivery window: some error exits leaked a flow-control slot. The fix restores only quota held by the removed inflight entry."
---

I was poking at session takeover handling in [comqtt](https://github.com/wind-c/comqtt), the Go MQTT broker, with Receive Maximum set to 1 on the client, when delivery just stopped. One publish went out, the client answered with a PUBREC carrying "not authorized", and then nothing. No more QoS 1 or QoS 2 messages reached that session, including ones the client could accept. The broker was sitting there healthy, with a session whose delivery window had quietly shrunk to zero.

## Receive Maximum is a promise

MQTT 5 lets a client advertise a Receive Maximum in CONNECT: the most QoS 1 and QoS 2 PUBLISH packets the server may have in flight toward it without acknowledgement. Constrained devices love setting it to 1. The server promises to never exceed it, and the client counts on that promise to size its buffers.

comqtt implements this with two atomic counters per session: `sendQuota` for the server-to-client direction and `receiveQuota` for client-to-server. Sent QoS 1 and QoS 2 publishes reserve window capacity, and the normal QoS handshakes release it. Outbound publishes queued for lack of capacity have not yet acquired a send slot. The QoS 2 dance is the interesting one: PUBLISH, PUBREC, PUBREL, PUBCOMP. Look at `processPubcomp`:

```go
// regardless of whether the pubcomp is a success or failure, we end the
// qos flow, delete inflight, and restore the quotas.
if ok := cl.State.Inflight.deleteOutbound(pk.PacketID); ok {
    cl.State.Inflight.IncreaseReceiveQuota() // +1 RECV QUOTA
    cl.State.Inflight.IncreaseSendQuota()    // +1 SENT QUOTA
```

The intent is right there in the comment: the flow ends, the quota comes back, success or failure. The problem is PUBCOMP is only one way a QoS 2 flow can end.

## The early exits nobody paid back

[MQTT 5's QoS 2 protocol](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html) has an early exit: a PUBREC reason code of 0x80 or greater acknowledges the corresponding PUBLISH as rejected, and the normal PUBREL/PUBCOMP handshake does not continue (sections 4.3.3 and 4.4). In comqtt, before [my fix](https://github.com/wind-c/comqtt/pull/228), there was no quota restoration on that error path. In terms of the final PR's directional inflight API, the old behavior was equivalent to:

```go
if pk.ReasonCode >= packets.ErrUnspecifiedError.Code || !pk.ReasonCodeValid() {
    if ok := cl.State.Inflight.deleteOutbound(pk.PacketID); ok {
        atomic.AddInt64(&s.Info.Inflight, -1)
    }
    cl.ops.hooks.OnQosDropped(cl, pk)
    return nil // as per MQTT5 Section 4.13.2 paragraph 2
}
```

The inflight entry gets deleted, the info counter drops, the hook fires. The send slot the original PUBLISH consumed never comes back. With Receive Maximum = 1, that's the entire window: one rejected message stalls every QoS delivery to that session until it reconnects. That was exactly my test setup, which is why it was so easy to see.

The mirror image leaks too. A client publishes QoS 2 to the broker, the broker sends PUBREC, and the client ends the flow with an error PUBREL instead of continuing. `processPubrel`'s error branch deleted the inbound entry without restoring the receive slot. Leak enough of those and the broker starts disconnecting perfectly conforming clients with "receive maximum exceeded" — a violation they never committed, in a direction the broker polices.

There's a third site that's slower but meaner: `clearExpiredInflights` runs on connected clients, and it removes expired inflight publishes and stuck PUBREL/PUBREC acks without restoring quota held by those entries. Long-lived sessions can lose window capacity a slot at a time.

## The fix

The reason the error sites never got quota logic is probably that restoring a slot isn't as simple as incrementing a counter — what a removed entry holds depends on its type. A sent PUBLISH holds one send slot; a quota-queued PUBLISH holds none. A PUBREL ack holds one send slot (the original outbound publish) plus one receive slot in comqtt's bookkeeping. A PUBREC ack holds one receive slot. I centralized that mapping in `Inflight.ReleaseQuota`:

```go
func (i *Inflight) ReleaseQuota(m packets.Packet) {
    switch m.FixedHeader.Type {
    case packets.Publish:
        if m.Expiry >= 0 {
            i.IncreaseSendQuota()
        }
    case packets.Pubrel:
        i.IncreaseSendQuota()
        i.IncreaseReceiveQuota()
    case packets.Pubrec:
        i.IncreaseReceiveQuota()
    }
}
```

The merged change calls it from the PUBREC and PUBREL error paths and the expiry sweep, only after an inflight entry is actually deleted. I could have sprinkled `IncreaseSendQuota`/`IncreaseReceiveQuota` at each site instead, but each site would have had to reproduce the type-to-slot mapping, and getting it wrong in one direction is what started this whole mess. One function keyed on packet type keeps the call sites honest.

The `Expiry >= 0` guard on PUBLISH came from [maintainer wind-c's review](https://github.com/wind-c/comqtt/pull/228#pullrequestreview-6455115810). When the send window is exhausted, an outbound publish may be queued with `Expiry` set to -1 without acquiring a slot. Restoring quota when that queued entry expires would inflate the window past Receive Maximum while the first PUBLISH is still unacknowledged. wind-c [added the guard and its regression test in the final integration](https://github.com/wind-c/comqtt/pull/228#issuecomment-7984906108), adapted the fix to the separate inbound and outbound inflight maps from #231, and removed the now-obsolete packet-ID reuse case.

## Proof

The merged release contains five focused tests, including the maintainer's regression for queued publishes that must not restore a slot they never took. The one I care about most runs the Receive Maximum = 1 scenario end to end: publish "one", have the client reject it with a PUBREC error, assert the quota is back to 1, publish "two", and require that it actually reaches the wire within two seconds. The original reproduction times out on the unfixed code. The receive-quota mirror test checks a follow-up QoS 2 publish after an error PUBREL is accepted rather than killing the connection, and the expiry test verifies a sweep over a mixed set of expired entries restores exactly the slots they held. The PR reports mqtt tests and race checks passing for the initial proposal. The maintainer verified the integrated final head with a full build, mqtt and packet/storage tests, race tests, vet, the #223 reproducer and a QoS 0/1/2 end-to-end matrix.

## Who hits this

A broker session that encounters QoS 2 rejections or expires inflight entries can gradually lose usable window capacity. With Receive Maximum set to 1, a single leaked send slot can block further QoS 1 or QoS 2 sends until the session reconnects. My [PR #228](https://github.com/wind-c/comqtt/pull/228) merged with wind-c's integration and correction on December 23, 2026, and shipped the same day in [comqtt v2.6.8](https://github.com/wind-c/comqtt/releases/tag/v2.6.8). The release credits the original quota-restoration change and the maintainer's merge. The [tagged regression suite](https://github.com/wind-c/comqtt/blob/v2.6.8/mqtt/qos_quota_release_test.go) includes the queued-PUBLISH guard test; this is release and test evidence, not a verified production rollout.

The takeaway I keep coming back to: flow-control accounting has to live at the same layer as the flow's *exit conditions*, not its happy path. Every way a flow can end has to repay what the flow borrowed.
