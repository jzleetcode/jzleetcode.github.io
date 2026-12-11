---
author: JZ
pubDatetime: 2026-12-11T19:30:00Z
modDatetime: 2026-12-11T19:30:00Z
title: System Design - How TiDB Reads an MVCC Snapshot Through TiKV
tags:
  - design-system
  - design-database
  - design-tidb
  - design-tikv
description: "Trace a TiDB snapshot iterator into TiKV's MVCC scanner to see how a read timestamp, locks, committed versions, and delete records produce visible rows."
---

## Table of contents

## A query needs one consistent view

Suppose a transaction starts and then reads a row while another transaction updates that row. The first transaction should keep seeing the version allowed by its snapshot, even if a newer version is committed before its scan finishes.

TiDB gives the read a timestamp and sends a key range to TiKV. TiKV uses Multi-Version Concurrency Control (MVCC) to find the latest committed version of each key that is visible at that timestamp. This post follows that path from TiDB's storage adapter to TiKV's scanner. The source links are pinned to TiDB commit [`e35b09ee675208b1297cd18f9857e5d3f0b49035`](https://github.com/pingcap/tidb/tree/e35b09ee675208b1297cd18f9857e5d3f0b49035) and TiKV commit [`f259d419080a9982b96abfb49472dee9914144e2`](https://github.com/tikv/tikv/tree/f259d419080a9982b96abfb49472dee9914144e2).

```text
TiDB executor
    |
    | asks for a key iterator
    v
 tikvSnapshot.Iter()                 TiDB driver adapter
    |
    | delegates to txnsnapshot.KVSnapshot
    v
 tikv-client-go                      client / RPC boundary
    |
    | scan request: key range + read timestamp + isolation level
    v
TiKV SnapshotStore::scanner()
    |
    v
ScannerBuilder -> ForwardScanner -> LatestKvPolicy
                         |                 |
             +-----------+--------+--------+
             |                    |        |
          CF_LOCK              CF_WRITE  CF_DEFAULT
          in-flight            commit    long values
          locks                records
```

TiDB's [transaction overview](https://docs.pingcap.com/tidb/stable/transaction-overview/) describes when a transaction takes its snapshot. TiDB and TiKV do not pass SQL rows between these components; the storage request works with encoded keys, a range, and a timestamp.

## TiDB's adapter forwards the snapshot request

In TiDB, `tikvSnapshot` wraps a `txnsnapshot.KVSnapshot`. Its `Iter` method delegates the requested key bounds to that snapshot and wraps the returned scanner as a TiDB iterator. The same adapter forwards options such as `SnapshotTS`, isolation level, and `NotFillCache` to the TiKV client snapshot. See the [TiDB adapter implementation](https://github.com/pingcap/tidb/blob/e35b09ee675208b1297cd18f9857e5d3f0b49035/pkg/store/driver/txn/snapshot.go#L33-L111).

The adapter is a boundary, not the place where MVCC versions are chosen. The request continues through `tikv-client-go`; the focus here resumes in TiKV's transaction store, after the request has a snapshot timestamp and key range.

## TiKV builds a scanner with the read timestamp

TiKV's `SnapshotStore::scanner` verifies the requested range, then calls `ScannerBuilder::new` with its engine snapshot and `start_ts`. It also passes the direction, bounds, isolation level, lock options, and cache behavior. The builder creates a write cursor and, when required by the isolation level, a lock cursor. A forward scan uses `ForwardScanner` with `LatestKvPolicy` to return the latest visible key-value pair.

A simplified version of that setup is:

```rust
let scanner = ScannerBuilder::new(self.snapshot.clone(), self.start_ts)
    .range(lower_bound, upper_bound)
    .fill_cache(self.fill_cache)
    .isolation_level(self.isolation_level)
    .build()?;
```

The real builder also receives options for lock handling, key-only reads, and timestamp checks. See [`SnapshotStore::scanner`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/txn/store.rs#L327-L343) and its call into [`ScannerBuilder`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/txn/store.rs#L431-L455). The [builder](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/mod.rs#L31-L70) and its [`build` method](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/mod.rs#L161-L180) select the forward scanner and latest-key policy.

There are two things called a snapshot in this layer. The engine snapshot is a stable view of the underlying key-value engine. The MVCC timestamp is a logical time used to select which committed version of a key the transaction can see. TiKV's [`SnapshotReader` comment](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/reader.rs#L24-L52) calls out this distinction.

## The scanner merges locks and committed writes

For each user key, TiKV keeps different pieces of transaction state in column families:

- **Lock CF** holds locks for in-flight transactions.
- **Write CF** holds committed transaction records, including their commit timestamps and write types.
- **Default CF** holds larger values referenced by a write record. Small values can be stored directly in Write CF.

`ForwardScanner::read_next` walks the lock and write cursors together. It compares their user keys, chooses the next key in order, and then considers the lock and committed history for that key. This lets the scan discover a key that has a lock but no committed write yet, as well as a key with a committed value and no current lock. The merge is visible in [`read_next`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/forward.rs#L172-L275).

For committed history, `move_write_cursor_to_ts` advances versions until it reaches a commit timestamp at or before the requested `start_ts`. Newer commits are skipped; under a special read-committed timestamp-check mode, the scanner can instead report a conflict. See [the timestamp seek](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/forward.rs#L306-L374).

For example, imagine the history for one key looks like this:

```text
commit timestamp:    10          35          50
value:              "red"       "blue"      "green"
                                      ^
                                  read at 40
```

A read at timestamp 40 skips the version at 50 and selects `"blue"` at 35. A read at 20 would select `"red"`. A newer committed value does not change an older transaction's view.

## The policy decides whether a version is a row

`LatestKvPolicy` handles the write record selected for the key:

- A `Put` is a visible value. If it is stored inline, the policy returns it directly; otherwise it reads the matching value from Default CF using the write's start timestamp.
- A `Delete` means the key is absent at this read timestamp. The scanner moves on to the next user key instead of reviving an older value.
- `Lock` and `Rollback` records are not row values. The scanner follows their version metadata or continues to an earlier committed record.

That is why a delete is a tombstone in MVCC: if the history is `"red"` at 10 and a delete at 35, a read at 40 sees no row. It must not fall back to `"red"`. The `Put`, `Delete`, and other write cases are handled in [`LatestKvPolicy::handle_write`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/forward.rs#L433-L503).

Locks take a separate path. Under snapshot isolation, `LatestKvPolicy::handle_lock` checks whether an in-flight lock conflicts with the read timestamp and can return a lock error. Under read committed, it skips that snapshot-isolation lock check. TiDB maps its isolation option to the corresponding TiKV level in the [driver adapter](https://github.com/pingcap/tidb/blob/e35b09ee675208b1297cd18f9857e5d3f0b49035/pkg/store/driver/txn/snapshot.go#L88-L105), and its [isolation documentation](https://docs.pingcap.com/tidb/stable/transaction-isolation-levels/) explains that TiDB's `REPEATABLE-READ` implements Snapshot Isolation.

## The inputs that affect what the scan returns

| Input                                       | Effect                                                                                                             |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Transaction `start_ts` / snapshot timestamp | Selects the newest committed version each key may expose.                                                          |
| Isolation level                             | Controls lock handling and conflict checks. TiDB's default `REPEATABLE-READ` maps to Snapshot Isolation.           |
| Lower and upper key bounds                  | Limit which encoded keys the scanner visits.                                                                       |
| `NotFillCache` / `fill_cache`               | Controls whether these reads populate the storage cache; it does not change MVCC visibility.                       |
| GC safe point                               | Limits how far back TiDB can promise historical reads. Versions older than the safe point may have been collected. |

The last boundary matters for `AS OF TIMESTAMP` and other historical reads. The [TiDB GC safe-point guide](https://docs.pingcap.com/tidb/stable/garbage-collection-overview/) explains how the safe point protects the history that remains readable.

## One timestamp ties the pieces together

The SQL executor asks TiDB for an iterator. TiDB's adapter forwards the request to the TiKV client, and TiKV creates a scanner over the requested key range at the transaction's timestamp. The scanner merges locks with committed writes, chooses the newest version that is not newer than that timestamp, then returns a value, no row, or a lock error.

Keeping the timestamp fixed is what makes multiple key reads belong to the same logical view. The storage engine snapshot gives the scanner a stable physical base; the MVCC timestamp gives it the transaction's logical view.

## References

1. [TiDB transaction overview](https://docs.pingcap.com/tidb/stable/transaction-overview/).
2. [TiDB transaction isolation levels](https://docs.pingcap.com/tidb/stable/transaction-isolation-levels/).
3. [TiDB GC safe points and history retention](https://docs.pingcap.com/tidb/stable/garbage-collection-overview/).
4. TiDB source: [`tikvSnapshot` adapter](https://github.com/pingcap/tidb/blob/e35b09ee675208b1297cd18f9857e5d3f0b49035/pkg/store/driver/txn/snapshot.go).
5. TiKV source: [`SnapshotStore::scanner`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/txn/store.rs), [`ScannerBuilder`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/mod.rs), and [`ForwardScanner` / `LatestKvPolicy`](https://github.com/tikv/tikv/blob/f259d419080a9982b96abfb49472dee9914144e2/src/storage/mvcc/reader/scanner/forward.rs).
