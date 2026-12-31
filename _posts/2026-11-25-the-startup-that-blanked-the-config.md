---
layout: post
title: "The startup that blanked the config"
permalink: /notes/backintime-config-wipe-race/
categories: [concurrency, desktop-linux]
excerpt: "Back In Time’s startup repair rewrote the config even when nothing changed. Skipping that write, and replacing the file atomically when a repair is needed, closed the race in that path."
---

[Kz-8 reported](https://github.com/bit-team/backintime/issues/2638) that backup profiles disappeared on Back In Time 1.6.2 when scheduled jobs overlapped. They traced the problem to a startup repair for old configuration files: it rewrote the config even if there was nothing to repair. The old write truncated the file first, so another process could briefly read an empty config and treat it as real state.

## Skip the write when nothing changed

Kz-8 proposed skipping unnecessary writes and replacing the file atomically when a repair was needed. I implemented that approach for the startup repair in [PR #2653](https://github.com/bit-team/backintime/pull/2653). If no legacy enum values need conversion, the file stays untouched. If values do change, the code writes the repaired contents to a temporary file in the same directory and then replaces the original in one step. A concurrent reader opening the config during that replacement sees the old or new file, without the truncation window in between.

That guarantee is about what readers see during normal operation. It doesn't make the rename durable across a power cut, coordinate competing writers, or change how the separate `Konfig.save()` path works.

## What the tests and release establish

The merged tests cover three cases: leave a missing config alone, convert legacy enum values, and leave a clean config untouched. Christian Buhtz refined the tests during review. They check the startup repair’s behavior; they aren't a stress test of overlapping backup jobs.

A [second report from Maziar123](https://github.com/bit-team/backintime/issues/2638#issuecomment-7061581661) described the same zero-byte config on 1.6.2, with three profiles scheduled for the same minute. They restored the config from a snapshot and reported that applying the same change as #2653 fixed the problem. That is independent confirmation of the failure and an equivalent local repair, not a test of the released package or automatic recovery of a lost config.

The fix shipped in the upstream [Back In Time 1.7.0 source release](https://github.com/bit-team/backintime/releases/tag/v1.7.0). A [Fedora 44 regular updates mirror](https://eu.edge.kernel.org/fedora/updates/44/Everything/x86_64/Packages/b/) now lists the common, Qt, and plugin packages at `1.7.1-1.fc44`. The [Arch User Repository recipe](https://github.com/archlinux/aur/blob/backintime/PKGBUILD) and [package metadata](https://github.com/archlinux/aur/blob/backintime/.SRCINFO) now package both the GUI and CLI as `1.7.1-1` from upstream v1.7.1; the [1.7.1 tag contains the merged fix](https://github.com/bit-team/backintime/compare/edeb3a768efda96a122672cc223363368e79cb94...v1.7.1). That gives the original reporter’s Arch-family environment a community source-packaging route, not an official Arch binary. Neither package listing proves installation or runtime validation.

The part I'd carry into another startup repair: decide whether a file needs to change before opening it for a write. Even a rewrite that produces identical bytes can change what another process sees.
