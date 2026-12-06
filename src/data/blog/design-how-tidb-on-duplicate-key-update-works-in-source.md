---
author: JZ
pubDatetime: 2026-12-06T19:30:21Z
modDatetime: 2026-12-06T19:30:21Z
title: "System Design - How TiDB Executes INSERT ... ON DUPLICATE KEY UPDATE"
tags:
  - design-system
  - design-database
  - design-tidb
description: "Trace TiDB's duplicate-key insert path from InsertExec through conflict lookup and expression evaluation to the shared row-and-index update code."
---

## Table of contents

## When an insert finds a row that is already there

A service may ingest the same counter or account more than once. It wants a new row on the first delivery, then an update when the primary or a unique key already exists:

```sql
CREATE TABLE counter (
  id BIGINT PRIMARY KEY,
  hits BIGINT NOT NULL
);

INSERT INTO counter (id, hits) VALUES (7, 2)
ON DUPLICATE KEY UPDATE hits = hits + VALUES(hits);
```

On the first run, TiDB inserts `(7, 2)`. On the next run, the primary key conflicts, so the assignment adds the incoming value to the existing row. If the old value was 2, the result is 4. TiDB also supports the statement with unique secondary indexes; the conflict need not come from the primary key.

This article follows the duplicate branch in TiDB's executor. The earlier [INSERT executor walkthrough](/posts/design-how-tidb-insert-values-executor-writes-rows/) covers the ordinary insert path. Here, the focus is how a duplicate is found and updated. Source links are pinned to upstream TiDB commit [86e528b330bf0df5a8f9fcc2f7099b992f5ee022](https://github.com/pingcap/tidb/commit/86e528b330bf0df5a8f9fcc2f7099b992f5ee022).

## Four pieces pass the work along

| Piece                                     | Responsibility                                                                                      |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `executorBuilder.buildInsert`             | Builds an `InsertExec` and attaches the duplicate-update assignments from the physical plan.        |
| `InsertExec`                              | Starts the transaction and routes rows into the duplicate-key path when assignments exist.          |
| `batchUpdateDupRows` and `doDupRowUpdate` | Find the existing handle, prepare old and candidate row values, then evaluate the assignments.      |
| `updateRecord`                            | Applies the new row, checks changes, and updates indexes or replaces the row if its handle changes. |

The work follows this path:

```text
SQL INSERT ... ON DUPLICATE KEY UPDATE
                  |
                  v
       executorBuilder.buildInsert
       keeps update assignments
                  |
                  v
            InsertExec.exec
                  |
                  v
       batchUpdateDupRows
       build candidate record and unique keys
          /                    \
 duplicate found             no conflict
      |                           |
      v                           v
 fetch old row                addRecord
      |
      v
 doDupRowUpdate
 evaluate assignment with old row + candidate row
      |
      v
 updateRecord
 compare values, maintain row and indexes
```

The important handoff is the assignment list. In `pkg/executor/builder.go`, `buildInsert` creates `InsertExec{OnDuplicate: ...}`. At execution time, `InsertExec.exec` sees that list and calls `batchUpdateDupRows` instead of treating the statement as a plain insert.

## Find which key collided

`batchUpdateDupRows` first calls `getKeysNeedCheck` to prepare the candidate record key and its unique-index keys. It opens the current transaction and may use `BatchGet` to warm TiDB's data cache. The source comments call this prefetch an optimization: removing it should not change correctness.

For each candidate row, the executor checks its record handle first. If there is no existing row at that key, it checks unique-index keys and looks up the conflicting row's handle. If a unique-index key points to a row that cannot be loaded, TiDB returns an error rather than treating the key as unused.

When no conflict exists, the candidate goes through `addRecord`. The transaction is shared across the statement, so later rows in a multi-row insert can encounter writes made by earlier rows in that same insert.

When a conflict is found, TiDB fetches the old row and calls `doDupRowUpdate`. The executor checks the primary handle before secondary unique keys. In the secondary-key loop it updates the first matching row and stops. A statement that can collide with different rows through different unique indexes deserves careful schema design; do not assume the clause updates every conflicting row.

## Evaluate the update against both rows

For `hits = hits + VALUES(hits)`, the expression needs two values: the current stored `hits` and the incoming candidate's `hits`. `doDupRowUpdate` builds an evaluation row with the old row first and the new insert values after it. It also sets `SessionVars.CurrInsertValues`, which lets expressions such as `VALUES(hits)` refer to the candidate row.

TiDB evaluates and casts ordinary assignments, then passes the generated-column assignments and evaluation buffer to `updateRecord`. That helper is shared with ordinary UPDATE statements. This reuse keeps column rules in one place: generated columns, `ON UPDATE` timestamp fields, null checks, foreign-key checks, and changed-column detection are handled as part of the update.

An unchanged result is still a touched row, but it does not write a new row value. If the update changes a regular column, `updateRecord` calls the table's `UpdateRecord` method so the row and affected indexes are updated in the transaction. If the update changes the row handle itself, it stages a remove of the old row and an add of the replacement; the staging buffer is released only if both steps succeed. If an assignment creates a different unique-key conflict or violates a constraint, the update path returns that error.

The duplicate path is therefore not “ignore the insert error and run a second SQL statement.” It is one executor path that detects the conflict, evaluates assignments against both rows, and asks the table layer to apply a transactional update.

## Settings that affect duplicate handling

| Setting or option                            | Effect                                                                                                                                                                                                                                                                                                   |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tidb_constraint_check_in_place`             | Controls when a normal insert checks unique constraints. For a conflicting row, `batchUpdateDupRows` selects the update-specific duplicate-check mode; the source explicitly notes that this branch does not use this variable. A non-conflicting row in the same statement uses the normal insert mode. |
| `tidb_constraint_check_in_place_pessimistic` | In a user-managed pessimistic transaction, setting this to `OFF` can defer some duplicate-key checks until prewrite. That can change when a conflict is reported.                                                                                                                                        |
| MySQL `CLIENT_FOUND_ROWS` capability         | Affects the reported affected-row count when an update leaves the row unchanged. TiDB records it as touched, and reports one affected row for that no-op when this capability is enabled.                                                                                                                |

These options affect conflict-check timing or the response count. They do not change the central rule: a matching primary or unique key selects a row for the `ON DUPLICATE KEY UPDATE` assignments.

## Source code and references

1. [TiDB INSERT statement reference](https://docs.pingcap.com/tidb/stable/sql-statement-insert)
2. [TiDB system variables](https://docs.pingcap.com/tidb/stable/system-variables)
3. [executorBuilder.buildInsert in pkg/executor/builder.go](https://github.com/pingcap/tidb/blob/86e528b330bf0df5a8f9fcc2f7099b992f5ee022/pkg/executor/builder.go#L1321-L1328)
4. [InsertExec.exec and batchUpdateDupRows in pkg/executor/insert.go](https://github.com/pingcap/tidb/blob/86e528b330bf0df5a8f9fcc2f7099b992f5ee022/pkg/executor/insert.go#L59-L105)
5. [Conflict lookup in pkg/executor/insert.go](https://github.com/pingcap/tidb/blob/86e528b330bf0df5a8f9fcc2f7099b992f5ee022/pkg/executor/insert.go#L227-L324)
6. [Assignment evaluation in pkg/executor/insert.go](https://github.com/pingcap/tidb/blob/86e528b330bf0df5a8f9fcc2f7099b992f5ee022/pkg/executor/insert.go#L455-L561)
7. [Shared updateRecord change detection in pkg/executor/write.go](https://github.com/pingcap/tidb/blob/86e528b330bf0df5a8f9fcc2f7099b992f5ee022/pkg/executor/write.go#L159-L186)
8. [Shared row and index writes in pkg/executor/write.go](https://github.com/pingcap/tidb/blob/86e528b330bf0df5a8f9fcc2f7099b992f5ee022/pkg/executor/write.go#L282-L322)
9. [TiDB's INSERT executor source walkthrough](/posts/design-how-tidb-insert-values-executor-writes-rows/)
