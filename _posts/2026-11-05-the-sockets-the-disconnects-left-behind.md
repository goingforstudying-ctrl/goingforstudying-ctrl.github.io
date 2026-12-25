---
layout: post
title: "The sockets the disconnects left behind"
permalink: /notes/the-sockets-the-disconnects-left-behind/
categories: [python, asyncio, streaming]
excerpt: "My first test said the OGX socket leak was fixed. A maintainer’s review showed I was measuring too early."
---

An [OGX user](https://github.com/ogx-ai/ogx/issues/6437) reported upstream connections lingering in `CLOSE_WAIT` until the inference gateway restarted. That state means the peer has closed its side of the connection and the local application still needs to close its own. In a streaming proxy, a downstream client can be long gone while an upstream response still needs cleanup.

## The test passed too soon

My first patch made the provider wrappers close their source streams explicitly. The first measurement came back with zero sockets in `CLOSE_WAIT`, which looked like a fix. Matthew Farrellee checked it against the real OGX route and still saw sockets left behind. I had measured before the mock upstream finished closing its side, so the test was looking for a state the sockets hadn't reached yet.

Once the comparison waited for upstream completion, the baseline and my wrappers-only patch each left three sockets in `CLOSE_WAIT`. Matthew's patch and the combined repair at `85674ef8` each left zero. Those counts are from one controlled Linux comparison, not a count of what happens on every disconnect.

## Put stream ownership where the stream lives

The wrappers still needed to close what they owned. But cleanup crossed another boundary: the server was preserving request context by creating a separate task for each chunk. The merged change removes that extra task layer and incorporates Matthew's fix to preserve the provider context around the iterator itself. The stream helpers also gained explicit cleanup when an outer generator closes before its source is exhausted.

The final PR head had 181 passing focused tests and a green unit-test job. That was separate from the Linux socket comparison above; I didn't repeat that comparison on the final head.

The fix shipped in [OGX v1.4.0](https://github.com/ogx-ai/ogx/releases/tag/v1.4.0) as PR #6506, and the maintainer closed the original report as resolved. I haven't seen a deployment confirmation from the original reporter. The [v2.0.0 source](https://github.com/ogx-ai/ogx/blob/v2.0.0/tests/unit/server/test_sse_stream_utils.py#L83-L126) still includes the inference-disconnect cleanup regression. Both the wheel and source archive have [PyPI publication attestations](https://pypi.org/project/ogx/2.0.0/#files) identifying the v2.0.0 publishing commit. That links the release artifacts to the source revision; it is not a repeat of the socket experiment against the released package.

The check I’d keep for the next streaming bug: make sure the baseline visibly fails before trusting a green result from the patch.
