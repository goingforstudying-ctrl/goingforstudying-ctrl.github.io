---
layout: post
title: "The unmount that lost to EBUSY"
permalink: /notes/the-unmount-that-lost-to-ebusy/
categories: [linux, containers, go]
excerpt: "Dagger's executor cleanup responded to a failed unmount by recursively deleting through the mount that was still alive. The fix kept directory removal non-recursive."
---

The issue report read like a ghost story. Four Dagger engine sessions had finished their work, their cleanup had failed with `device or resource busy`, and their rootfs mounts were still sitting there long after. That's the visible part. The invisible part is what the cleanup did next: it kept going, and it deleted the contents of those still-mounted filesystems on its way down.

The [original report](https://github.com/dagger/dagger/issues/14744) showed that cleanup could delete mounted contents after unmount had already failed. I traced the cleanup path on main and put together [the fix](https://github.com/dagger/dagger/pull/14811).

## Two cleanups, one wrong assumption

`setupRootfs` builds a container rootfs by creating a temp dir, mounting into it, and registering cleanup callbacks as it goes. The registration order looks innocent:

```go
state.cleanups.Add("remove rootfs temp dir", func() error {
    return os.RemoveAll(state.rootfsPath)
})
// ... mount into rootfsPath ...
state.cleanups.Add("unmount rootfs", func() error {
    return mount.Unmount(state.rootfsPath, 0)
})
```

`Cleanups.Run` walks the list in reverse — unmount first, then remove — which is the right order. The subtle part is the second half of its contract: it accumulates errors and keeps going. That's usually what you want from a cleanup stack; one failure shouldn't skip the remaining teardown. But combined with `RemoveAll`, it means an EBUSY from the unmount doesn't even slow the removal down. The remove walks straight into a mount that's still alive.

`os.RemoveAll` is a recursive Go library operation. It can delete entries inside a filesystem that remains mounted and still fail to remove the mount point itself. So cleanup could leave the mount behind while destroying data it was never supposed to touch.

## Let the filesystem say no

The fix makes directory removal non-recursive. Both mount targets now go through a helper that asks the OS to remove only the target:

```go
// removeMountTempDir removes a temporary directory that served as a mount
// target without traversing any filesystem still mounted there.
func removeMountTempDir(path string) error {
	return os.Remove(path)
}
```

After a successful unmount, cleanup can remove the empty temporary directory. On Linux, direct removal of a live mount point fails with `EBUSY` without walking its contents. Cleanup still reports the failure through the existing joined-error path; it no longer deletes through the mount.

I considered two alternatives and rejected both. Reordering the registrations doesn't help: the remove has to happen after the unmount, and the problem was never the order — it was running a recursive delete whose precondition (the mount is gone) had just demonstrably failed. The other option was making `Cleanups.Run` stop at the first error. That changes semantics for every caller of a shared utility, and a fail-fast cleanup stack trades data loss for resource leaks — the remaining cleanups would never run. Using non-recursive removal confines the change to the two mount cleanup paths.

While I was in there, I audited the other temp-dir removals for the same hazard. The runc pidfile dir and the resolv.conf/hosts temp files aren't mount targets, so `RemoveAll` on them reduces to `Remove` anyway. The rro probe mounts inside a private namespace on a locked thread, and those mounts never exist in the namespace that runs its `RemoveAll`. The overlay volatile check only ever endangers its own throwaway probe dirs. The rootfs and meta mount paths were the only two with a live-mount descendant.

## Proving the ordering, not just the helper

`TestRemoveMountTempDir` covers the helper's two cases directly — empty dir goes away, non-empty dir survives with its sentinel. The more valuable test drives the real `Cleanups` machinery in the real registration order, with an unmount stubbed to return EBUSY:

```go
c.Add("remove rootfs temp dir", func() error { return removeMountTempDir(rootfsPath) })
c.Add("unmount rootfs", func() error { return unix.EBUSY })

err := c.Run()
require.ErrorIs(t, err, unix.EBUSY)
require.FileExists(t, sentinel)
```

This is a cleanup-order test, not a live-mount errno test: `EBUSY` comes from the unmount stub. The sentinel sits in an ordinary nonempty directory. The assertions check that the failure is reported and that the file survives the remaining cleanup.

## What happened upstream

[Erik Sipsma's follow-up #14952](https://github.com/dagger/dagger/pull/14952) corrected the original errno comment and applied the same non-recursive cleanup rule to two Linux snapshot mount implementations. Both the safeguard and the corrected comment are in the [v1.0.0-beta.22 executor code](https://github.com/dagger/dagger/blob/v1.0.0-beta.22/engine/engineutil/executor_spec.go).

The safeguard protects mounted contents when unmount fails. It does not detach the busy mount itself. That was addressed separately in [Sipsma's #15041](https://github.com/dagger/dagger/pull/15041).

The original non-recursive cleanup is now present in [Dagger v1.0.0](https://github.com/dagger/dagger/releases/tag/v1.0.0), released December 21. The stable tag retains both the [executor safeguard](https://github.com/dagger/dagger/blob/v1.0.0/engine/engineutil/executor_spec.go) and the [stubbed-unmount regression test](https://github.com/dagger/dagger/blob/v1.0.0/engine/engineutil/executor_spec_test.go).

The same failure pattern also turned up in a different project. In [BuildKit issue #7566](https://github.com/moby/buildkit/issues/7566), the reporter cited #14811 and Sipsma's #14952 as precedent for a similar cleanup bug. That is a cross-project reference, not evidence that BuildKit has shipped the fix.
