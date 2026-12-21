---
layout: post
title: "The table name that turned into SQL"
permalink: /notes/the-table-name-that-turned-into-sql/
categories: [go, security, sql]
excerpt: "CloudQuery's PostgreSQL destination built DDL by string concatenation, so a hostile table name from a source plugin ran as SQL with the destination's credentials. Fixing it meant quoting every identifier that could reach a DDL statement — and finding one more path nobody had spotted."
---

Someone filed an issue against CloudQuery's PostgreSQL destination pointing at two spots in `migrate.go` where table names got interpolated straight into SQL strings. It was a fair hit. The surrounding code had already been through an identifier-quoting pass — most of the file builds statements with `pgx.Identifier{...}.Sanitize()` — but `dropTable` and `addColumn` still did the old thing:

```go
sql := "drop table " + tableName
sql := "alter table " + tableName + " add column " + columnName + " " + columnType
```

It's easy to read those lines and see a bug that only matters if you have a weird table name. But CloudQuery's whole job is syncing data out of source systems — AWS accounts, databases, community plugins — into a warehouse, and table names come from those sources, not from the operator's own hand. A schema name that a source system happens to produce becomes SQL that runs with the destination's write credentials. Not a corruption risk. A credential-level one.

## What quoting actually buys you

The fix is small to write and worth reading once. `pgx.Identifier{tableName}.Sanitize()` wraps the name in double quotes and doubles any embedded quotes. So a hostile name like

```
evil"; drop table users; --
```

stops being a statement separator and becomes a single literal identifier that happens to look absurd. The concatenation above ran it as two statements; the quoted version hands Postgres one name and nothing else.

I swept the rest of the plugin for the same pattern instead of stopping at the two lines from the issue, and it paid off. The CrateDB upsert in `insert.go` builds its `on conflict (...)` clause from raw primary key column names:

```go
sb.WriteString(fmt.Sprintf(" on conflict (%s) ", strings.Join(pks, ",")))
```

The plain Postgres path right above it used the sanitized constraint name, so this branch was a straggler rather than a new bug. Column names are the same class of input as table names — anything a source can name, an attacker can choose. All three spots went through `Sanitize()`, and the new tests assert the exact SQL that comes out for hostile table, column, and constraint names by running the statements through a recording pool mock.

## The panic hiding behind the injection

While I was in that file I also fixed the second half of the report, which was a different kind of footgun. In `migrateToCQID`, the CockroachDB path calls `BeginTx` a second time mid-function, and if that begin fails, `tx` is nil when the deferred rollback runs. Rolling back a nil interface panics, so the operator sees a panic instead of the begin error — the actual failure was being overwritten, twice over.

I pulled the commit-or-rollback logic into a small `finalizeTx` helper shared by the deferred call and the CockroachDB mid-block, since they were byte-for-byte identical. When `tx` is nil it just hands back the original error. When the commit itself fails it doesn't attempt a rollback, because pgx closes the transaction inside `Commit` even on failure — a rollback there would only return `ErrTxClosed` and log noise. The table-driven tests cover nil tx, clean commit, commit failure, and prior-error rollback.

## What I left alone

There's a limit I didn't try to cross. Identifier quoting makes a name safe to put in a statement; it doesn't validate that the name makes sense as a schema. A source that emits a thousand-column table or a name that collides with a Postgres reserved word is still going to produce a failure — just a clean DDL error instead of whatever the string happened to concatenate into. That's the right boundary. The destination can't adjudicate schemas it doesn't own.

I also couldn't run the integration tests locally; they need a live Postgres, so CI had to vouch for those. The unit tests cover the SQL generation paths, which is where the logic actually lives.

[The PR](https://github.com/cloudquery/cloudquery/pull/23640) landed the same week. If you run CloudQuery against a destination Postgres with anything less than fully trusted sources — and most people do, because the point of the tool is to pull from a lot of systems at once — this is the difference between a sync that errors and a sync that executes whatever a source happened to name.
