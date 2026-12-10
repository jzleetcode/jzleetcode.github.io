---
author: JZ
pubDatetime: 2026-12-10T19:29:44Z
modDatetime: 2026-12-10T19:29:44Z
title: System Design - How TiDB Executes REPLACE INTO
tags:
  - design-system
  - design-database
  - design-tidb
description: "Follow TiDB's ReplaceExec as it checks primary and unique keys, removes conflicting rows, and inserts a replacement, with notes on batching and transaction boundaries."
---

## Table of contents

- [A command that can remove more than one row](#a-command-that-can-remove-more-than-one-row)
- [The executor pieces](#the-executor-pieces)
- [One row through the code](#one-row-through-the-code)
- [Batching changes transaction boundaries](#batching-changes-transaction-boundaries)
- [When REPLACE is a good fit](#when-replace-is-a-good-fit)

This walkthrough follows `pingcap/tidb` at commit [`77d801c`](https://github.com/pingcap/tidb/tree/77d801c00b0d2bf96f42a9cfd06da4e2e64f32b6), the upstream `master` snapshot checked for this post. The focus is the executor path for `REPLACE ... VALUES` and `REPLACE ... SELECT`. Parsing, planning, and TiKV's internal write path are outside this scope.

## A command that can remove more than one row

`REPLACE INTO` looks like an insert that tolerates duplicates, but its behavior is different from an update. If the new row conflicts with an existing primary key or unique index, TiDB deletes the conflicting row and inserts the new one.

Consider a table with two unique columns:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    handle VARCHAR(64) UNIQUE
);

INSERT INTO users VALUES
    (1, 'ada@example.com', 'ada'),
    (2, 'grace@example.com', 'hopper');

REPLACE INTO users VALUES (3, 'ada@example.com', 'hopper');
```

The candidate row conflicts with the first stored row on `email` and the second on `handle`. TiDB must remove both old rows before it can add `(3, 'ada@example.com', 'hopper')`. So `REPLACE` can delete multiple rows for one input row. It is not a shortcut spelling for `UPDATE` or `INSERT ... ON DUPLICATE KEY UPDATE`.

## The executor pieces

The path centers on two structs and a shared row-writing pipeline:

1. **`ReplaceExec`** in [`pkg/executor/replace.go`](https://github.com/pingcap/tidb/blob/77d801c00b0d2bf96f42a9cfd06da4e2e64f32b6/pkg/executor/replace.go) chooses the source of rows and implements replacement behavior.
2. **`InsertValues`** in [`pkg/executor/insert_common.go`](https://github.com/pingcap/tidb/blob/77d801c00b0d2bf96f42a9cfd06da4e2e64f32b6/pkg/executor/insert_common.go) supplies shared insert helpers such as `removeRow` and `addRecord`.
3. **`insertRows` / `insertRowsFromSelect`** in that same file evaluate input rows and call the executor's `exec` method in batches.

The `ReplaceExec` embeds `InsertValues`, so it can reuse row evaluation and table-writing methods. Its `Next` method routes either `VALUES` input to `insertRows` or child executor output from `SELECT` to `insertRowsFromSelect`.

```text
SQL input
   |
   v
ReplaceExec.Next
   |-- VALUES --> insertRows ------------------+
   `-- SELECT --> insertRowsFromSelect --------+--> ReplaceExec.exec
                                                   |
                                  get candidate primary/unique keys
                                                   |
                                        for each candidate row
                                                   v
                                            replaceRow
                                         /      |       \
                                primary key   unique keys   addRecord
                                  conflict     conflicts   if clear
                                      \          |          /
                                       removeRow +----------
                                                   |
                                                   v
                                           transaction writes
```

`prefetchDataCache` in `ReplaceExec.exec` batches reads into the transaction's cache. The source comments describe it as a performance optimization; correctness does not depend on it.

## One row through the code

When `ReplaceExec.exec` receives a group of evaluated rows, it asks `getKeysNeedCheck` to prepare the row handles and unique index keys that could collide. It opens or reuses the statement transaction, optionally prefetches key data, and calls `replaceRow` for each candidate.

For each candidate, `replaceRow` follows this sequence:

1. **Check the row handle.** If the candidate has a handle key, it reads that key in the transaction. If a row is already there, the executor passes its handle to `removeRow`.
2. **Check unique indexes until clear.** `removeIndexRow` walks the candidate's unique keys and looks for a duplicate handle. If it finds one, `removeRow` deletes that conflicting row. `replaceRow` repeats the scan because that deletion may reveal another conflicting row under a different unique index.
3. **Insert the candidate.** Once no more conflicts remain, `addRecord` writes the row through the table layer. The executor then calls `txn.MayFlush()` after processing the group.

`removeRow` is shared with insert execution, but replacement enables its `inReplace` path. It reads the existing row and compares it with the candidate. If the values are identical, it skips delete and insert work. Otherwise it removes the old table record (including its index entries) and runs the row-removal foreign-key handling. For `REPLACE`, the executor counts each removed row and the inserted row as affected rows; replacing one row therefore commonly reports two affected rows.

That loop is the key to understanding the multi-conflict example: one candidate can first remove the row found through the `email` index, loop, then remove the row found through the `handle` unique index, and only then be inserted.

## Batching changes transaction boundaries

`ReplaceExec.Next` reuses the common insert pipeline, so the insert batching conditions also matter for `REPLACE`:

- `tidb_batch_insert` must be enabled for the session.
- `tidb_dml_batch_size` must be greater than zero.
- Batch DML must be enabled on the server, and the session must not already be in a transaction.

When those gates are satisfied, `insertRows` evaluates rows up to the configured batch size, executes that group, and calls `doBatchInsert`. That helper commits the current transaction and starts another one before the next batch. For a large statement this bounds transaction size, but each batch has its own transaction boundary. If a later batch fails, earlier committed batches are not rolled back with it.

For a single atomic transaction, keep the statement in an explicit transaction or leave automatic batch insert disabled. Check the exact variable scope and defaults for your TiDB release in the [system variable reference](https://docs.pingcap.com/tidb/stable/system-variables#tidb_batch_insert); source behavior can change between releases.

## When REPLACE is a good fit

`REPLACE` is useful when the intended rule really is “remove any conflicting row, then store this new row.” Be careful when a row has several unique constraints: a candidate can evict multiple records, and the operation may have delete-plus-insert effects on keys and foreign-key handling. If the desired behavior is to preserve the existing row and update selected columns, use an upsert form instead.

## References

1. TiDB source: [`ReplaceExec`](https://github.com/pingcap/tidb/blob/77d801c00b0d2bf96f42a9cfd06da4e2e64f32b6/pkg/executor/replace.go)
2. TiDB source: [`InsertValues`, `insertRows`, and row helpers](https://github.com/pingcap/tidb/blob/77d801c00b0d2bf96f42a9cfd06da4e2e64f32b6/pkg/executor/insert_common.go)
3. TiDB SQL reference: [`REPLACE`](https://docs.pingcap.com/tidb/stable/sql-statement-replace/)
4. TiDB system variables: [`tidb_batch_insert`](https://docs.pingcap.com/tidb/stable/system-variables#tidb_batch_insert), [`tidb_dml_batch_size`](https://docs.pingcap.com/tidb/stable/system-variables#tidb_dml_batch_size), and [`tidb_enable_batch_dml`](https://docs.pingcap.com/tidb/stable/system-variables#tidb_enable_batch_dml)
5. MySQL 8.4 Reference Manual: [`REPLACE` Statement](https://dev.mysql.com/doc/refman/8.4/en/replace.html)
