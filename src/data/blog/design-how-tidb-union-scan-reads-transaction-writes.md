---
author: JZ
pubDatetime: 2026-12-17T19:00:00Z
modDatetime: 2026-12-17T19:00:00Z
title: System Design - How TiDB UnionScan Reads a Transaction's Own Writes
tags:
  - design-system
  - design-database
  - design-tidb
description: "Trace TiDB's UnionScan executor as it merges a TiKV snapshot scan with buffered inserts, updates, and deletes from the current SQL transaction."
---

## Table of contents

## One scan, two sources of rows

An application changes three orders inside a transaction, then reads the same range before committing. It expects to see the newly inserted order and the updated status. It also expects the deleted order to disappear.

~~~sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY CLUSTERED,
    status VARCHAR(16) NOT NULL
);

INSERT INTO orders VALUES (10, 'pending'), (20, 'pending'), (30, 'pending');

BEGIN;
UPDATE orders SET status = 'paid' WHERE id = 10;
DELETE FROM orders WHERE id = 20;
INSERT INTO orders VALUES (15, 'pending');

EXPLAIN FORMAT = 'brief'
SELECT id, status FROM orders WHERE id BETWEEN 10 AND 30 ORDER BY id;

SELECT id, status FROM orders WHERE id BETWEEN 10 AND 30 ORDER BY id;
ROLLBACK;
~~~

Run this in a single session with autocommit enabled before `BEGIN`. The range query sees `(10, paid), (15, pending), (30, pending)` inside the transaction. For a TiKV-backed table range read with pending writes, look for `UnionScan` above `TableReader` in the plan. The reader obtains the snapshot rows. `UnionScan` overlays writes already buffered by this transaction in the TiDB process. The SQL `ORDER BY` requests ordered output. [TiDB transactions](https://docs.pingcap.com/tidb/v8.5/transaction-isolation-levels/) · [TiDB test with a UnionScan plan](https://github.com/pingcap/tidb/blob/v8.5.0/tests/integrationtest/r/explain_union_scan.result)

## The source code for the table-reader path

This walkthrough follows TiDB v8.5.0 and an ordinary, non-partitioned table with an integer clustered primary key. That key serves as the **row handle**, the identifier TiDB uses in the stored record key.

| Go type | Role |
| --- | --- |
| `executorBuilder` | Builds the child reader, then wraps it in a `UnionScanExec` using the physical plan's handle columns and conditions. |
| `TableReaderExecutor` | Reads the snapshot stream through the distributed SQL path and supplies its KV ranges to UnionScan. |
| `UnionScanExec` | Suppresses snapshot rows with locally changed keys and merges the surviving rows with the local stream. |
| `memTableReader` | Uses the table metadata and scan ranges to prepare the row decoder and local iterator. |
| `memRowsIterForTable` | Walks buffered records, skips delete markers, decodes values, and applies conditions. |

[Builder and table-reader wiring](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/builder.go#L1249-L1316) · [UnionScan state and open path](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L37-L135) · [TableReader walkthrough](/posts/design-how-tidb-table-reader-executor-streams-chunks/)

~~~text
                             SQL parent
                                 ^
                                 | output chunk
                                 |
                            UnionScanExec
                           /             \
       snapshot chunks   /               \   buffered rows
                         /                 \
                TableReaderExecutor     memRowsIterForTable
                        |                       |
                        v                       v
                   TiKV snapshot          TiDB txn buffer
                        |                       |
                     10 old                  10 new
                     20 old                  15 new
                     30 old                  20 delete marker
~~~

## 1. Open the snapshot and local readers

`UnionScanExec.Open` opens the child reader. Its internal `open` obtains the current transaction's `MemBuffer`. It takes a `SnapshotGetter` of that buffer for point checks and gives the table reader's KV ranges to `buildMemTableReader`. The range iterator uses the buffer's `SnapshotIter` or `SnapshotIterReverse` depending on scan direction. Both local views are of the transaction buffer. The table reader's storage snapshot is a separate input. [Open and reader selection](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L74-L135) · [Range iteration and local row reader](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/mem_reader.go#L343-L430)

## 2. Hide old records by key

`getSnapshotRow` pulls a chunk from the child. For each candidate row, it constructs the handle and encodes the table's record key. If the in-memory getter finds that key, the executor skips the snapshot row. Both a replacement value and a delete marker count as a local entry. If an entire chunk gets skipped, the executor keeps pulling chunks until it finds a surviving row or reaches the end. [Snapshot row filtering](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L242-L281)

The old row for order 10 is hidden because its key has a new value in the buffer. Order 20 is hidden because its key has a delete marker. That key check also handles a predicate such as `status = 'pending'`. If the old row matches in the child reader but the new `paid` row fails the local predicate, the old row still stays hidden.

## 3. Decode the buffered rows and merge the streams

`memRowsIterForTable.Next` skips zero-length values, the delete markers. It decodes each remaining record key and value into SQL columns and checks the scan conditions against the new row. In the example without a status filter, the local side supplies orders 10 and 15. The snapshot side supplies order 30. [Local row decoding and filtering](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/mem_reader.go#L907-L971)

`getOneRow` looks at the next row from each side. In this primary-key scan, it compares the row handles and advances only the stream that supplied the selected row. The child’s direction is carried into the comparison. If one side runs out, the other side supplies the remaining rows. `Next` fills a result chunk by repeating this process. It also evaluates any virtual generated columns and checks predicates that depend on those columns before appending the row. [Merge and comparison](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L200-L240) · [Handle comparison](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L294-L325) · [Output loop](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L138-L186)

| Handle | Snapshot input | Buffer input | Result |
| --- | --- | --- | --- |
| 10 | `pending` | `paid` | Emit buffered `paid`. |
| 15 | Absent | `pending` | Emit buffered `pending`. |
| 20 | `pending` | Delete marker | Suppress the snapshot row and skip the marker. |
| 30 | `pending` | Absent | Emit snapshot `pending`. |

## Settings you can see in a session

- `transaction_isolation` governs the committed data the statement can see. In TiDB's default `REPEATABLE-READ` mode, ordinary consistent reads use the transaction's snapshot. In `READ-COMMITTED`, an ordinary consistent read can see data committed before that statement. The overlay provides the current transaction's own writes in both cases. [Isolation levels](https://docs.pingcap.com/tidb/v8.5/transaction-isolation-levels/)
- `tidb_max_chunk_size` defaults to 1024 rows in v8.5. `UnionScanExec.Next` passes the executor's maximum chunk size to `GrowAndReset`, then fills the request up to its resulting capacity. The chunk setting governs batching while the key lookup governs which snapshot rows survive. [Chunk size setting](https://docs.pingcap.com/tidb/v8.5/system-variables/#tidb_max_chunk_size) · [Output loop](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go#L138-L186)

## References

- [TiDB v8.5.0 UnionScan executor](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/union_scan.go)
- [TiDB v8.5.0 transaction-buffer readers](https://github.com/pingcap/tidb/blob/v8.5.0/pkg/executor/mem_reader.go)
- [TiDB v8.5.0 integration tests for dirty transactions](https://github.com/pingcap/tidb/blob/v8.5.0/tests/integrationtest/t/executor/union_scan.test)
- [How TiKV selects a committed row version for a snapshot scan](/posts/design-how-tidb-mvcc-snapshot-scan-works-in-source/)
