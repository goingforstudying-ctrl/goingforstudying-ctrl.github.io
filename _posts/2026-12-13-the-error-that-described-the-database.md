---
layout: post
title: "The error that described the database"
permalink: /notes/the-error-that-described-the-database/
categories: [security, python]
excerpt: "Superset’s SQL Lab tab-state views now give clients a generic unexpected-error response and keep the diagnostic detail in server logs."
---

Superset’s SQL Lab saves editor state separately from running a query. When one of those bookkeeping operations fails unexpectedly, the editor needs to know the save failed. It doesn't need the database driver's explanation. The old handlers could pass exception text into the response, even though that text was meant for someone diagnosing the server.

## Keep the detail where it helps

In [Superset PR #47214](https://github.com/apache/superset/pull/47214), I changed nine handlers across the tab-state and table-schema views. Their unexpected-error paths still roll back the session and return HTTP 400. They now send a fixed message to the client and log the exception server-side with the endpoint name. Expected responses, including explicit 403s and 404s, keep their meaning.

Review caught a gap in that rule: some ownership lookups ran outside the code that handled unexpected errors. A failed lookup could therefore bypass the new response even if the write itself was covered. The final patch covers the lookup in the affected handlers as well as the later database work. Thanks to Naman Katiyar for checking the two remaining paths in review.

The regression tests inject unexpected failures across all nine handlers and check both sides of the boundary: the response contains the fixed message and no injected diagnostic detail, and the server logger is called. They cover failed ownership lookups as well as later failures. The logger assertion checks that the code hands the exception off for logging, not that a particular deployment stores or routes it correctly.

The PR merged on December 12. I haven't verified which release first includes it. This change is scoped to SQL Lab editor-state views; it doesn't claim to change error handling across Superset. Four days after the merge, Jazib cited the SQL Lab change as a precedent for both the generic error response and the regression-test pattern in [a separate datasets API PR](https://github.com/apache/superset/pull/47747), which merged on December 30. That is Jazib's separate contribution, not a deployment report.

The useful question I took from review is one I can apply to any API: which facts help the caller decide what to do next, and which are only useful to the operator?
