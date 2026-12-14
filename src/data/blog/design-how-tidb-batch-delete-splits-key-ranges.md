---
author: JZ
pubDatetime: 2026-12-14T19:00:00Z
modDatetime: 2026-12-14T19:00:00Z
title: System Design - How TiDB BATCH DELETE Splits a Delete into Key Ranges
tags:
  - design-system
  - design-database
  - design-tidb
description: "Trace a single-table TiDB BATCH DELETE from its ordered boundary scan to independently committed deletes, including dry runs and partial failures."
---

## Table of contents

## One cleanup request becomes several transactions

Suppose `audit_log` has an indexed integer `id` and a `created_at` column. You want to remove old events. A regular `DELETE` in autocommit mode does the work in one transaction. TiDB's explicit `BATCH` syntax splits it into a sequence of ordinary autocommit statements. Each can commit before the next one starts, so the cleanup can make partial progress if a later batch fails. [TiDB non-transactional DML](https://docs.pingcap.com/tidb/stable/non-transactional-dml/)

```sql
BATCH ON id LIMIT 2
DELETE FROM audit_log WHERE created_at < '2026-01-01';
```

The example uses a tiny batch size so we can follow the boundaries by hand. The source walkthrough follows single-table `DELETE` at the linked TiDB revision. [Pinned TiDB source](https://github.com/pingcap/tidb/tree/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae)

## The types that carry the work

| Go type | Role |
| --- | --- |
| `ast.NonTransactionalDMLStmt` | Holds the shard column, batch size, dry-run mode, and inner DML syntax tree. |
| `server.TiDBContext` | Routes the outer statement to the session package's batch handler. |
| `session.job` | Holds one inclusive range, its estimated size, and any execution error. |
| `session.statementBuildInfo` | Carries column type information and the original predicate into each rewrite. |

[AST wrapper](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/parser/ast/dml.go#L2864-L2889) · [Server dispatch](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/server/driver_tidb.go#L346-L365) · [Session structs](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L55-L71)

```text
Client        TiDBContext       Batch handler         SQL session
  | BATCH DELETE  |                   |                    |
  |-------------->|                   |                    |
  |               | handle wrapper    |                    |
  |               |------------------>|                    |
  |               |                   | ordered SELECT     |
  |               |                   |------------------->|
  |               |                   |<-------------------|
  |               |                   | shard keys         |
  |               |                   |                    |
  |               |                   | DELETE range 1     |
  |               |                   |------------------->|
  |               |                   |<-------------------|
  |               |                   | committed          |
  |               |                   | DELETE range 2     |
  |               |                   |------------------->|
  |               |                   |<-------------------|
  |               |                   | committed          |
  |<--------------|<------------------|                    |
  |   job summary |                   |                    |
```

## 1. Read the shard keys in order

`HandleNonTransactionalDML` preprocesses the statement and checks that the session is in autocommit mode and outside an explicit transaction. `buildSelectSQL` resolves the shard column and constructs a query that selects its values using the original filter. In `BATCH ON id`, shard column means the column used to divide this work into ranges. It can be an integer primary key that serves as the row handle or the leading column of a visible, public index. [Session entry and validation](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L77-L138) · [Autocommit check](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L194-L218) · [Shard-column index check](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L727-L759)

The discovery query looks like this, with schema qualification omitted. Its sort puts `NULL` first and orders the remaining values by `id`. [`buildSelectSQL`](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L582-L605)

```sql
SELECT id
FROM audit_log
WHERE created_at < '2026-01-01'
ORDER BY IF(ISNULL(id), 0, 1), id;
```

## 2. Turn the sorted stream into ranges

Say the discovery query returns `10, 12, 15, 19`. `buildShardJobs` reads these values in chunks and records the ranges `[10, 12]` and `[15, 19]`. It keeps the endpoints and an estimated count per job. It finishes discovering all jobs before the first delete starts. [`buildShardJobs`](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L449-L559)

For a non-unique index, consider a sorted stream of `10, 12, 12, 12, 15` with the same limit of two. The splitter reaches two rows at the first `12` but keeps the entire run of equal values together. The first range still ends at `12`, with four candidate rows, and the second starts at `15`. Splitting through the equal values would make inclusive ranges overlap. This is one reason the batch size is a target for the scan and the affected-row count can differ. [Boundary comparison and row counting](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L518-L538)

## 3. Execute each range with the original filter

`runJobs` processes the range list sequentially. For each job, `doOneJob` adds a range predicate to the inner syntax tree and calls `ExecuteStmt` on that modified statement. It combines the range with the saved original filter using `AND`, so each job uses the original filter and its own bounds. For nullable shard columns it uses `IS NULL` for an all-null job, or `id <= end OR id IS NULL` for a job that starts with nulls and ends with a non-null value. [Job loop](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L270-L345) · [Rewrite and execution](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L347-L428)

```sql
DELETE FROM audit_log
WHERE id BETWEEN 10 AND 12 AND created_at < '2026-01-01';

DELETE FROM audit_log
WHERE id BETWEEN 15 AND 19 AND created_at < '2026-01-01';
```

Each statement evaluates its filter during its own execution. If a concurrent writer inserts an old event with `id = 11` after discovery and commits before the first delete reads, that row can be deleted. An old event inserted at `id = 13` falls between both ranges and can be missed. The boundaries describe ranges of values, so concurrent writes can change which rows the jobs actually affect. For what happens after a batch reaches the delete executor, see [How TiDB's DELETE executor removes rows](/posts/design-how-tidb-delete-executor-removes-rows/). [Concurrency prerequisites](https://docs.pingcap.com/tidb/stable/non-transactional-dml/#prerequisites)

## Preview modes and failure handling

| Control | Behavior |
| --- | --- |
| `DRY RUN QUERY` | Returns the discovery query text before TiDB executes the discovery scan. |
| `DRY RUN` | Runs discovery and returns example SQL for the first and last jobs. It returns one example when there is only one job. |
| `autocommit` | Must be enabled, with the session outside an active transaction. |
| `tidb_nontransactional_ignore_error` | Defaults to `OFF`. After a successful first job, `ON` allows the loop to keep going after a later job fails. TiDB reports failures at the end. |

Place either preview mode after `LIMIT 2` and before `DELETE` in the example. The first job failing always ends execution in this source revision. With the default error setting, a later failure also stops the loop, and earlier successful jobs stay committed. The preview shows the SQL shape. Once execution begins, the useful unit for reasoning about progress is the individual range transaction. [BATCH syntax and examples](https://docs.pingcap.com/tidb/stable/sql-statement-batch/) · [System variable](https://docs.pingcap.com/tidb/stable/system-variables/#tidb_nontransactional_ignore_error-span-classversion-marknew-in-v610span) · [Failure handling](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L326-L344) · [Result construction](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go#L829-L875)

## References

- PingCAP, [Non-Transactional DML Statements](https://docs.pingcap.com/tidb/stable/non-transactional-dml/) and [BATCH syntax](https://docs.pingcap.com/tidb/stable/sql-statement-batch/).
- TiDB source, [`pkg/session/nontransactional.go`](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/nontransactional.go) and [non-transactional DML tests](https://github.com/pingcap/tidb/blob/7a158c6afbea79d5f8da9cddb6e594bb1c7bfdae/pkg/session/test/nontransactionaltest/nontransactional_test.go).
