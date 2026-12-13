---
layout: post
title: "The error that described the database"
permalink: /notes/the-error-that-described-the-database/
categories: [security, python]
excerpt: "Superset's SQL Lab tab-state endpoints answered every unexpected failure with the raw driver exception, host, port, and all. Nine handlers, one helper, and a fixed string."
---

Last month someone filed [a CWE-209 report against Superset](https://github.com/apache/superset/issues/45473) — that's the weakness class for error messages that carry sensitive information to whoever triggered them. The themes API portion got fixed first, and I picked up the other big leftover: the SQL Lab tab state views. These are the endpoints that autosave your query editor tabs — which tabs are open, which one is active, how far you scrolled, whether a table's column list is expanded. Pure bookkeeping traffic that fires constantly while you work.

The problem was uniform across all nine handlers in `TabStateView` and `TableSchemaView`. Every one of them wrapped its database work in a broad `except Exception` and then did this:

```python
except Exception as ex:  # pylint: disable=broad-except
    db.session.rollback()
    return json_error_response(error_msg_from_exception(ex), 400)
```

`error_msg_from_exception` is a helper that tries a few niceties and then falls back to `str(ex)`. And `str(ex)` on a SQLAlchemy/DBAPI error is the driver's full complaint: the host it couldn't reach, the port, the database name, the user it authenticated as, and frequently a fragment of the SQL it was executing. All of that went straight into the JSON response body of any authenticated user who happened to trigger a failure. You didn't need to be an admin. You just needed a session and a way to make one of these writes fail — which, given that the endpoints accept arbitrary JSON payloads to persist, is not a high bar.

## Why this leak is worse than it looks

Connection details are the kind of thing that's easy to wave away — "so the attacker learns the database hostname, big deal." But host, port, dbname, and SQL fragments are exactly the reconnaissance output an attacker wants before attempting lateral movement, and the whole point of CWE-209 is that the application does the reconnaissance for them. The kicker here is that the information was useless to the legitimate caller too. These endpoints autosave editor state; the UI can't do anything with a driver traceback except display it. The detail had negative value on the wire.

It also didn't need to be lost. It only needed to change destinations.

## The fix

The handlers now log the traceback server-side, tagged with the endpoint name, and return one fixed string:

```python
UNEXPECTED_ERROR_MESSAGE = "An error occurred while processing the request."

except Exception:  # pylint: disable=broad-except
    db.session.rollback()
    logger.exception("Unexpected error in %s", request.endpoint)
    return json_error_response(UNEXPECTED_ERROR_MESSAGE, 400)
```

`logger.exception` captures the full traceback into the server log, where operators already look when a 400 spikes. The client gets a message that is true, actionable in the only way it can be (retry, then complain to your admin), and reveals nothing. Debugging loses nothing; the attacker loses everything.

A few handlers needed a small structural nudge. `get`, `put`, and `delete_query` did their ownership checks — fetch the tab's owner, 404 if missing, 403 if not yours — *outside* the `try` block, so a database hiccup during the ownership lookup itself would have bypassed the sanitized path entirely. Moving those checks inside the `try` doesn't change the success path at all: 404 and 403 are still returned explicitly, but now any unexpected failure anywhere in the handler funnels through the same generic response.

## What I deliberately didn't touch

The datasets and databases APIs have the same pattern in places, but I left them out for two reasons. First, a reviewer on the earlier PR had asked for one file per PR, and these refactors are much easier to review in focused chunks. Second, and more interesting: not every endpoint *should* get this treatment. The database connection test endpoint exists precisely to tell you why your connection failed — "wrong password" vs "no such host" vs "TLS handshake error" is the entire product. Gutting driver messages there would make the feature useless. The skill in a CWE-209 sweep is telling apart the endpoints where error detail is the feature from the ones where it's just debris.

The test drives all nine endpoints parametrized against an in-memory session with a mocked commit that raises a driver-style error carrying host and database details, then asserts three things: the response is a 400 with the generic message, none of the exception text appears anywhere in it, and `logger.exception` was called so the detail landed in the logs. I ran it against the old code first and watched the raw driver text sail through in the response body — always worth confirming the test actually fails before the fix, otherwise you've written a ceremony, not a test.

The merged change is [apache/superset#47214](https://github.com/apache/superset/pull/47214). If you run a multi-tenant Superset — which is most production Supersets, since the tool's whole job is giving many people query access — every authenticated user had a low-effort path to infrastructure details until this lands in a release. The datasets and databases APIs still need their own pass, and the connection-test exception is the interesting conversation to have there.
