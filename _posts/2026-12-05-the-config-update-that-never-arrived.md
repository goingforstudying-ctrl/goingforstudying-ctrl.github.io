---
layout: post
title: "The config update that never arrived"
permalink: /notes/the-config-update-that-never-arrived/
categories: [concurrency, databases]
excerpt: "One Milvus config handler re-registered itself from inside its own callback. That was enough to stop every config update in the process, permanently."
---

I ran into this while wiring a config-change handler that re-registers itself under a new key: when the old key fires, the handler subscribes to the follow-up key from inside its own callback. The dispatcher locked up on the first event, and every config update in the process stopped with it. No error, no log line. The process kept serving traffic while its configuration quietly froze in place.

## The three-way wait

Milvus's `EventDispatcher` in `pkg/config` is the hub that fans every configuration change out to its watchers. The dispatch path looked reasonable at a glance:

```go
func (ed *EventDispatcher) Dispatch(event *Event) {
	ed.mut.RLock()
	defer ed.mut.RUnlock()
	hs := append([]EventHandler(nil), ed.registry[realKey]...)
	// ...prefix handlers...
	for _, h := range hs {
		h.OnEvent(event) // still holding RLock
	}
}
```

The matching handlers are copied into a local slice first, which is the right instinct. But the invocation loop runs while the read lock is still held, and `sync.RWMutex` is not re-entrant. `Register`, `RegisterForKeyPrefix`, `Unregister`, and `Clean` all take the write lock. A handler that calls any of them from `OnEvent` asks for `Lock()` while its own caller holds `RLock()`.

Go's `RWMutex` makes a writer wait for existing readers to drain, and blocks new readers behind a pending writer. So the handler's `Lock()` waits on the dispatch's `RLock()`, the dispatch's `RLock()` waits on `OnEvent` returning, and `OnEvent` waits on `Lock()`. Three parties, each holding exactly what another one needs. Because the config manager routes every key through this one dispatcher, one self-registering handler is enough to stall config updates for the whole process, not just for its own key.

{% include dispatch-snapshot-rule.html %}

## Snapshot, release, then invoke

The fix is small because the snapshot was already there. The corrected `Dispatch` collects the matching handlers under the read lock, releases it, and only then calls them:

```go
realKey := formatKey(event.Key)
ed.mut.RLock()
hs := append([]EventHandler(nil), ed.registry[realKey]...)
// ...prefix handlers...
ed.mut.RUnlock()
for _, h := range hs {
	h.OnEvent(event)
}
```

A re-entrant `Register` now lands on the next snapshot instead of wedging the current one. The regression test dispatches to a handler that calls `Register` from inside `OnEvent` and fails if the dispatch doesn't complete within ten seconds; before the patch it never completes.

## The guarantee the fix quietly removed

Moving the invocation past `RUnlock` changed a subtle contract. Under the old code, `Unregister` blocked behind any in-flight dispatch, so once it returned you knew the handler would never fire again. With snapshot-and-release, a dispatch that already copied the handler is free to invoke it after `Unregister` returns. The PR says this out loud in a new doc comment rather than leaving it implicit: `Unregister` removes the handler from future dispatch snapshots; a dispatch that already copied it may still invoke it.

Two call sites had quietly relied on the old guarantee, and both needed their own guard.

The collection-usage manager in the query coordinator unwatches its config keys in `close()` and flips itself off. A stale snapshot could still deliver one last event after `close()` and re-enable a closed manager. It now carries a `closed` flag, checked under the manager's own mutex at the top of the refresh callback, so a delayed event becomes a no-op.

The balancer's config watcher had the same shape. Its stop function now sets a `stopped` flag under the refresh mutex before unwatching. Taking that mutex first also waits out any refresh already in flight, so "stopped" really means nothing more will publish. The test for this one is my favorite in the PR: it parks a blocking handler between the dispatcher's snapshot and the watcher's turn to run, calls stop, and asserts the parked refresh never reaches the balance cache. That's exactly the window the old guarantee used to close.

I think this is the part worth remembering. The headline bug was a deadlock, but the honest fix weakened a happens-after guarantee two components were leaning on. Fixing a lock is never just moving the lock.

## The quieter race in Get

`Get` had a second, independent problem. It returned the registry slice directly, while `Register` grows a group with `append` — which writes in place whenever the slice has spare capacity. A caller appending to, or even just reslicing, a slice it got from `Get` shares that backing array with the registry, and a concurrent registration writes into it without synchronization. `go test -race` flags it immediately once you construct the capacity window.

The fix is one call: `return slices.Clone(ed.registry[formatKey(key)])`. The regression test seeds a group with one spare slot of capacity, then races a `Register` against a caller appending to its `Get` result. Small test, but it pins down the exact sharing the old code allowed.

## Who feels this

Any Milvus component that watches `paramtable` keys goes through this dispatcher: the query coordinator's auto-release and auto-load toggles, balance parameters, and every other hot-reloadable knob. Before the patch, a single handler that re-registered itself didn't just break its own subscription — it froze configuration for the process, silently, until a restart. The failure mode I care about most is the absence of one: everything looks healthy, and the operator's change simply never takes effect.

My [Milvus PR #56162](https://github.com/milvus-io/milvus/pull/56162) merged on December 5, 2026. [Implementation and tests](https://github.com/milvus-io/milvus/pull/56162/files).
