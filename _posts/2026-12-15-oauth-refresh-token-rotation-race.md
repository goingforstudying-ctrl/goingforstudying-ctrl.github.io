---
layout: post
title: "One refresh token, two valid pairs"
permalink: /notes/oauth-refresh-token-rotation-race/
categories: [security, oauth, python]
excerpt: "AutoGPT's refresh-token grant checked that a token was unrevoked and then revoked it, as two separate database writes. Two concurrent requests could both pass the check — and rotation, the mechanism that's supposed to expose a leaked token, quietly produced two independent token pairs."
---

Refresh-token rotation exists for one reason: detection. When a refresh token is used, the authorization server revokes it and issues a new one, so if the token ever leaks, the attacker's copy and the legitimate client's copy can't both keep working — one of them gets rejected, and the server knows something is wrong. The whole scheme collapses if a single refresh can legitimately produce two live token pairs, and that's what the AutoGPT platform's grant was doing under concurrency. It was [reported as #15288](https://github.com/Significant-Gravitas/AutoGPT/issues/15288): fire the same refresh token at `POST /api/oauth/token` twice at the same time, get back two independent pairs of access and refresh tokens.

## The check-then-act gap

The grant in `backend/data/auth/oauth.py` followed the shape you'd write if you weren't thinking about races. Look the token up, check `revokedAt` is null, run the remaining validations — right application, not expired, owner not banned — then revoke:

```python
# Revoke old refresh token
await PrismaOAuthRefreshToken.prisma().update(
    where={"token": token_hash},
    data={"revokedAt": now},
)
```

The `update` is unconditional. Two requests carrying the same token can both read the row, both see `revokedAt: null`, both pass every check, and then both revoke — the second revoke is a harmless no-op write of a new timestamp. Each request then happily mints its own access token and refresh token. A retry racing the original request, or a stolen token used alongside the real client, doubles the token family instead of shrinking it. It's the same check-then-act shape as the authorization-code race we'd fixed earlier in [#15326](https://github.com/Significant-Gravitas/AutoGPT/pull/15326), just one grant type over.

## Making the revoke do the deciding

The fix in [#15632](https://github.com/Significant-Gravitas/AutoGPT/pull/15632) moves the decision into the database. Instead of revoking unconditionally, the revoke becomes a conditional write that only succeeds if the token is still unrevoked:

```python
# Revoke the old token atomically: the checks above read a snapshot, so two
# concurrent refreshes can both pass them. Only the request whose
# conditional write flips revokedAt from NULL may mint new tokens.
revoked = await PrismaOAuthRefreshToken.prisma().update_many(
    where={"token": token_hash, "revokedAt": None},
    data={"revokedAt": now},
)
if revoked != 1:
    raise InvalidGrantError("refresh token has been revoked")
```

Prisma compiles that to a single `UPDATE … WHERE token = $1 AND "revokedAt" IS NULL` — I confirmed it in the Postgres statement log. The reason this works is how Postgres handles concurrent updates: when two transactions try to update the same row, the second one blocks, and once the first commits, Postgres *re-evaluates the `WHERE` clause against the newly committed row*. The second update finds `revokedAt` already set, matches zero rows, and returns a count of 0. Exactly one request flips the column; everybody else gets `invalid_grant`. No advisory locks, no serialization games — the row itself is the mutex.

One design question worth answering: why does only `revokedAt` need to be in the condition? Because it's the only column another request can change between the read and the write. A token's application, scopes, and expiry are fixed at creation, so the read-side checks on those stay valid. All of them still run first — a request from the wrong client can't burn someone else's token, and a banned owner's token survives until the ban lifts. The conditional write only arbitrates the one thing that's actually contested.

## Forcing the race to happen every run

Concurrency tests that "sleep a bit and hope" are how flaky suites are born, so the tests pin the interleaving instead. The last check before the revoke is the ban check, and the tests stub it with an `asyncio.Barrier`:

```python
def _hold_refreshes_after_their_checks(mocker, parties):
    """Hold each refresh at its ban check, the last check before it revokes
    the old token, until `parties` refreshes have reached it."""
    checks_passed = asyncio.Barrier(parties)

    async def not_banned(user_id):
        await asyncio.wait_for(checks_passed.wait(), timeout=10)
        return False

    mocker.patch("backend.data.auth.oauth.is_user_banned", new=not_banned)
```

Every request completes all its validations and parks at the barrier; when the last one arrives, they all claim the token at once. Deterministic, every run. Against that, one test fires two concurrent `refresh_tokens` calls with the same token and asserts exactly one pair comes back alongside exactly one `InvalidGrantError`. The other goes through the real HTTP endpoint with three concurrent requests and asserts the statuses are one 200 and two 400s — and, the part that actually matters, that the database ends up holding exactly one live refresh token and one live access token for the application. On the old code, both tests produce multiple pairs; on the fix, one survivor.

## What this doesn't do

Two things deliberately stayed out. Reuse detection — the RFC 6749 §10.4 behavior where replaying an already-rotated token revokes the whole token family — needs a token-family link in the schema, which is a bigger change than this fix. And the revoke plus the two inserts that follow still aren't one transaction, so an insert that fails after a successful revoke leaves the client without a refresh token; that's pre-existing and unchanged. I'd rather name those limits in the open than smuggle in half of either.

If you run an OAuth server, the general lesson travels well: rotation's security value lives entirely in the atomicity of "revoke the old, issue the new." Any implementation that checks revocation and revokes as separate steps has a window where one token becomes two — and the wider the window, the less rotation is worth. The check has to be part of the write.
