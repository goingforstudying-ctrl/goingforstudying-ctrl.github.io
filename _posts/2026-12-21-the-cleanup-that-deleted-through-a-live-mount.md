---
layout: post
title: "The cleanup that deleted through a live mount"
permalink: /notes/the-cleanup-that-deleted-through-a-live-mount/
categories: [go, containers, linux]
excerpt: "When Dagger's executor failed to unmount a rootfs, its cleanup then recursively deleted the temp directory anyway — through the still-live mount, taking the mounted filesystem's contents with it. The fix is a one-syscall change with a big asymmetry: safe when it succeeds, loud when it can't."
---

A report landed on the Dagger tracker describing a production incident on the v1.0.0 betas: client calls finished their work, but executor cleanup failed with `device or resource busy`, and four mounts from completed sessions were still sitting there long after their sessions were gone. No engine restart, no OOM. The reporter built a deterministic repro: a disposable tmpfs holding a sentinel file, a child process with its working directory on that mount, a non-lazy unmount that comes back EBUSY — and then an `os.RemoveAll` that walks straight through the still-live mount and deletes the sentinel.

I went and looked at the code, and the repro matched it exactly.

## The ordering bug

`setupRootfs` registers two cleanups in this order: remove the rootfs temp dir, then unmount the rootfs. And `Cleanups.Run` executes them in reverse registration order while accumulating errors without stopping. Unmount first, remove second. That ordering is correct — the mount has to come down before the directory goes away — but only if the unmount actually succeeds. When it loses to EBUSY, the recursive remove runs anyway, through a mount that is still very much alive. Whatever the mount held is now the temp dir's contents, and `RemoveAll` deletes them. The meta mount temp dir had the identical hazard.

The fix is deliberately small. Both removals now use a plain `os.Remove`:

```go
func removeMountTempDir(path string) error {
    return os.Remove(path)
}
```

The asymmetry is the whole point. After a successful unmount, those temp dirs are empty — the stubs are cleaned out of the mounted filesystem first — so a plain remove succeeds exactly like before. After a failed unmount, the directory is non-empty, `os.Remove` comes back with ENOTEMPTY, and whatever the mount holds stays put. The cleanup error still surfaces through the normal joined-error path, so the operator sees the same failure text, just without the deletion behind it. The cost of getting it wrong flipped direction: the failure mode is now a leaked temp directory with a visible error, never a silent recursive delete.

## Checking the rest of the neighborhood

Once I'd found the pattern I went looking for it in the other temp-dir removals in the engine, because a bug this shape tends to travel in pairs. The runc pidfile directory and the resolv.conf/hosts temp files aren't mount targets, so `RemoveAll` on them reduces to `Remove` anyway. The rro probe mounts inside a private namespace on a locked thread, and those mounts never exist in the namespace that runs its removal. The overlay volatile check only ever endangers its own throwaway probe directories. None of them had the ordering hazard; none of them needed changing.

The tests pin both directions down. `TestRemoveMountTempDir` covers the empty-dir case — removed — and the non-empty case — ENOTEMPTY, contents survive. And `TestRootfsCleanupAfterFailedUnmount` drives the real `Cleanups` ordering with an unmount that returns EBUSY and asserts the sentinel file is still there. That test fails against the old `RemoveAll`, which is how a regression test should behave.

## What's left unhandled

There's a trade-off I accepted and want to be honest about. If something drops a stray file into the temp dir after a successful unmount, cleanup now fails with ENOTEMPTY and the directory leaks until host-level cleanup gets it, where the old code would have silently wiped it. Given the alternative — deleting through a live mount when the unmount failed — a leaked empty-ish directory is the error I'd rather live with every time. Deleting things is cheap to get wrong and expensive to undo; failing to delete is cheap to fix.

The report was filed against beta.18 and still reproduced on beta.19, so this was out in the wild for real deployments, and the incident logs showed the mount leak as the visible symptom while the recursive delete was the quiet part. [The fix](https://github.com/dagger/dagger/pull/14811) went in with the changeset noting the behavior explicitly. The lesson I keep from it: when a cleanup pipeline runs steps in reverse and accumulates errors, every step has to be safe to run after the step before it failed. Ordering encodes assumptions about success.
