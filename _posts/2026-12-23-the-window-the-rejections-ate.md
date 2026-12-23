---
layout: post
title: "The receive window the rejections ate"
permalink: /notes/the-window-the-rejections-ate/
categories: [mqtt, go]
excerpt: "In comqtt, a client that rejected one QoS 2 publish lost its whole delivery window: every error-ended QoS 2 flow leaked a flow-control slot. The fix restores quota by packet type."
---

I was poking at session takeover handling in [comqtt](https://github.com/wind-c/comqtt), the Go MQTT broker, with Receive Maximum set to 1 on the client, when delivery just stopped. One publish went out, the client answered with a PUBREC carrying "not authorized", and then nothing. No more messages reached that session at all, not even ones the client had every right to receive. The broker was sitting there healthy, with a session whose delivery window had quietly shrunk to zero.

## Receive Maximum is a promise

MQTT 5 lets a client advertise a Receive Maximum in CONNECT: the most QoS 1 and QoS 2 PUBLISH packets the server may have in flight toward it without acknowledgement. Constrained devices love setting it to 1. The server promises to never exceed it, and the client counts on that promise to size its buffers.

comqtt implements this with two atomic counters per session: `sendQuota` for the server-to-client direction and `receiveQuota` for client-to-server. Every outbound publish takes a send slot, every inbound publish takes a receive slot, and the normal QoS handshakes give them back. The QoS 2 dance is the interesting one: PUBLISH, PUBREC, PUBREL, PUBCOMP. Look at `processPubcomp`:

```go
// regardless of whether the pubcomp is a success or failure, we end the
// qos flow, delete inflight, and restore the quotas.
if ok := cl.State.Inflight.deleteOutbound(pk.PacketID); ok {
    cl.State.Inflight.IncreaseReceiveQuota() // +1 RECV QUOTA
    cl.State.Inflight.IncreaseSendQuota()    // +1 SENT QUOTA
```

The intent is right there in the comment: the flow ends, the quota comes back, success or failure. The problem is PUBCOMP is only one way a QoS 2 flow can end.

## The early exits nobody paid back

MQTT 5 section 4.13.2 has an escape hatch. If the receiver of a QoS 2 publish can't or won't take it, it answers PUBREC with a reason code of 0x80 or above, the sender replies PUBREL with the same reason, and the flow just ends. No PUBCOMP. No completion path. And in comqtt, before [my fix](https://github.com/wind-c/comqtt/pull/228), no quota restoration either. The error branch in `processPubrec` looked like this:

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

There's a third site that's slower but meaner: `clearExpiredInflights` runs on connected clients, and it deletes expired unsent publishes and stuck PUBREL/PUBREC acks with no quota restore. Long-lived sessions just lose their window a slot at a time.

## The fix

The reason the error sites never got quota logic is probably that restoring a slot isn't as simple as incrementing a counter — what a removed entry holds depends on its type. A PUBLISH holds one send slot. A PUBREL ack holds one send slot (the original outbound publish) plus one receive slot (the PUBREL itself is tracked like an inbound ack). A PUBREC ack holds one receive slot. I centralized that mapping in `Inflight.ReleaseQuota`:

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

and called it from the three removal sites. I could have sprinkled `IncreaseSendQuota`/`IncreaseReceiveQuota` at each site instead, but each site would have had to reproduce the type-to-slot mapping, and getting it wrong in one direction is what started this whole mess. One function keyed on packet type keeps the call sites honest.

The `Expiry >= 0` guard on PUBLISH deserves a mention. When the send window is exhausted, incoming publishes get queued with `Expiry` set to -1 and never take a slot. If the expiry sweep later removed such a queued publish and blindly restored a slot, it would inflate the window past the client's Receive Maximum — a new bug in the opposite direction. The guard means we only pay back what was actually taken. There's a dedicated test pinning that down.

## Proof

Five tests went in with the fix, all failing on main. The one I care about most runs the Receive Maximum = 1 scenario end to end: publish "one", have the client reject it with a PUBREC error, assert the quota is back to 1, publish "two", and require that it actually reaches the wire within two seconds. On main it times out every time. The receive-quota mirror test checks a follow-up QoS 2 publish after an error PUBREL is accepted rather than killing the connection, and the expiry test verifies a sweep over a mixed set of expired entries restores exactly the slots they held. `go test ./mqtt/...` and `go test -race ./mqtt/...` both pass.

## Who hits this

Any broker deployment that combines QoS 2 with authorization: "not authorized" PUBRECs are precisely the kind of rejection that turns a transient permission hiccup into a permanently stalled session. Small Receive Maximum values make it instantly fatal, and the expiry sweep means even sessions that never see a rejection slowly bleed their window. The fix went in as comqtt [PR #228](https://github.com/wind-c/comqtt/pull/228).

The takeaway I keep coming back to: flow-control accounting has to live at the same layer as the flow's *exit conditions*, not its happy path. Every way a flow can end has to repay what the flow borrowed.
