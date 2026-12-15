---
layout: post
title: "The unsubscribe that counted the wrong crowd"
permalink: /notes/comqtt-shared-group-count/
categories: [mqtt, distributed-systems, go]
excerpt: "Two shared MQTT groups on one filter, one node. When the last member of a group left, the cluster never found out, and publishers kept forwarding messages into a void. The bug was a count that answered a different question than the one being asked."
---

I was running a three-node [comqtt](https://github.com/wind-c/comqtt) cluster with two shared subscription groups, `$share/g1/a/b` and `$share/g2/a/b`, both subscribed on the same node. Shared subscriptions are the MQTT pattern where a group of clients splits a topic's messages between them, and comqtt tracks which node holds members of which group in a raft-backed registry so publishers can forward messages to the right place.

I unsubscribed the last client in g1. Then I published to `a/b` and watched g1's message disappear. Not delayed, not redelivered — forwarded to my node, which no longer had anyone in g1, and dropped on the floor. A raft `Lookup("$share/g1/a/b")` kept returning my node forever. Nothing ever repaired it. Disconnecting the client instead of unsubscribing cleanly produced the same corpse of a registration.

## One count for subscribe, a different count for unsubscribe

The broker's topic index tracks shared subscriptions per filter, and the cluster event hook uses the count returned by `Unsubscribe` to decide when a group has emptied out on this node — zero means "tell raft to remove the registration." Here's the old code in `mqtt/topics.go`:

```go
if shareSub {
    group, _ := isolateParticle(filter, 1)
    particle.shared.Delete(group, client)
    count = particle.shared.Len()
}
```

`particle.shared.Len()` is the total number of shared subscribers on that filter across *every* group. With g1 and g2 both on `a/b`, removing g1's last member leaves the count at 1, so the hook never fires the raft unsubscribe. The kicker is that `Subscribe` reports its count per group, using `SubsInGroupLen(group)`. So the subscribe path and the unsubscribe path were answering different questions: "how many members does *this group* have here" versus "how many members does *anyone* have here." As long as any other group held the filter, a group could empty out completely and the cluster would never hear about it.

The fix mirrors the subscribe side:

```go
// per group, mirroring Subscribe, so the hook sees zero when the
// group empties even if other groups still hold the filter
count = particle.shared.SubsInGroupLen(group)
```

Disconnects take the same road through `UnsubscribeClient`, so one line fixed both the polite-leave and the dropped-connection case. This is the kind of bug I find genuinely uncomfortable: the system worked perfectly for the one-group-per-filter case, which is probably what most test setups look like. You only see it when two groups share a filter on one node, and then you see it as *messages vanishing*, the worst failure mode a broker has.

## "Local priority" that hadn't actually sent

While I was in the forwarding path I found a second way shared-group traffic died quietly. `pickNodes` in `cluster/agent.go` had a "local priority" rule: if the local node appeared in the raft lookup for the group, the forward was suppressed, because — as the old comment put it — local priority means "it has been sent."

Except it hadn't, necessarily. The `sharedFilters` map already records the outcome of the local delivery attempt, and `false` means the selected local member's write queue was full and the message went nowhere. The old code suppressed the forward anyway:

```go
for _, n := range tmpNs {
    // The shared subscription is local priority, indicating that it has been sent
    if n == a.GetLocalName() {
        return ns
    }
}
```

The fix treats the local node as ineligible at this point rather than as proof of delivery — it either holds no member of the group, or its member's delivery already failed:

```go
candidates := make([]string, 0, len(tmpNs))
for _, n := range tmpNs {
    if n != a.GetLocalName() {
        candidates = append(candidates, n)
    }
}
if len(candidates) == 0 {
    return ns
}
n := candidates[rand.Intn(len(candidates))]
```

Now the message lands on a remote member of the group instead of being dropped. There might be a cleverer way to handle the stale-lookup corner, but forwarding to another member is strictly better than a silent drop.

## The slice that raft rewrote under its readers

The third bug was a data race in the raft key-value store itself. `KV.Get` handed callers the backing array of the stored slice:

```go
func (k *KV) Get(key string) []string {
    k.RLock()
    defer k.RUnlock()
    vs := k.data[key]
    return vs
}
```

`pickNodes` iterates exactly that slice while raft applies are rewriting it through `Add` and `Del`. The read lock is no help — the lock is released before the caller ever touches the slice, and appends can reallocate or overwrite the array mid-iteration. `GetAll` already returned a copy; `Get` now does the same:

```go
// hand out a copy, not the backing array: callers iterate it while
// Add/Del may be rewriting it under the write lock
return append([]string(nil), k.data[key]...)
```

One more while I was in there: `OnWillSent` re-submitted last-will packets to the cluster even though the publish path had already forwarded them, so shared groups whose local member got the will received a second copy from a remote holder. The hook now stays out of the way for normal topics and only still forwards `$SYS` messages, which the publish path never sends to the cluster.

## Proving each one

Every new test fails on the old code. `TestUnsubscribeSharedCountIsPerGroup` puts two groups on one filter and asserts the per-group count hits zero. `TestPickNodesSharedSkipsLocalAfterFailedDelivery` covers the failed-delivery case, and `TestPickNodesSharedNeverPicksLocal` hammers the random pick a hundred times to make sure the local node is never selected. `TestKV_Get` tampers with the returned slice and asserts the store is untouched, and `TestOnWillSentDoesNotResubmitWill` records cluster sends behind a stub membership. The full mqtt and cluster suites pass, including `-race` on the three-node raft cluster test.

All of this landed in [comqtt #203](https://github.com/wind-c/comqtt/pull/203). If you run clustered comqtt with more than one shared group per filter — a pretty normal shape for horizontally scaled consumers — the first bug alone is worth the upgrade: every group that ever emptied out on a node left a permanent ghost registration steering messages into the void, and the only cleanup was a restart.

What stuck with me is how the counting bug hid. Two counters, both named like they measure the same thing, differing only in scope. The system wasn't wrong often — it was wrong exactly once per group per filter, at the moment the group emptied, which is also the moment nobody is watching that group anymore.
