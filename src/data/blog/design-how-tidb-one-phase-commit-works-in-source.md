---
author: JZ
pubDatetime: 2026-12-12T19:28:56Z
modDatetime: 2026-12-12T19:28:56Z
title: System Design - How TiDB One-Phase Commit Works in Source Code
tags:
  - design-system
  - design-database
  - design-tidb
  - design-concurrency
description: "Follow TiDB's one-phase commit setting from SQL session state through tikv/client-go to TiKV, and see when a single-region transaction can commit during prewrite or fall back to two-phase commit."
---

## Table of contents

- [Why remove a round trip?](#why-remove-a-round-trip)
- [Follow the option from TiDB to TiKV](#follow-the-option-from-tidb-to-tikv)
- [What makes a transaction eligible?](#what-makes-a-transaction-eligible)
- [How TiKV commits during prewrite](#how-tikv-commits-during-prewrite)
- [Fallback and configuration](#fallback-and-configuration)
- [References](#references)

## Why remove a round trip?

TiDB stores table data in TiKV, where a table's keys can live in different **Regions**. A common way to commit a transaction that touches multiple Regions is two-phase commit (2PC): TiDB's transaction client first asks each Region to prewrite its changes, then sends a commit request after the participants are ready.

If all of a transaction's changes belong to one Region, coordinating a separate commit phase can be unnecessary. **One-phase commit (1PC)** lets TiKV check and commit those changes as part of one prewrite request. This can remove a network round trip from the commit path.

This is a narrow source walkthrough of four pieces: TiDB's `tidb_enable_1pc` system variable, the code that passes the option to the transaction driver, `tikv/client-go`'s `twoPhaseCommitter`, and TiKV's prewrite command. The important repository boundary is that the 1PC coordinator lives in the separate `tikv/client-go` repository. TiDB sets the option; TiKV receives the request and performs the storage operation.

This optimization is related to but distinct from [TiDB Async Commit](/posts/design-how-tidb-async-commit-works-in-source/). Async Commit can let the client return after the participants record enough information to determine a safe commit timestamp, while lock cleanup continues. With 1PC, a single TiKV Region commits the transaction while handling prewrite and returns the commit timestamp in that response.

## Follow the option from TiDB to TiKV

The path starts with a system variable. TiDB declares `tidb_enable_1pc` as a global and session boolean. Its session setter stores the value in `SessionVars.Enable1PC` ([system-variable definition](https://github.com/pingcap/tidb/blob/master/pkg/sessionctx/variable/sysvar.go#L3103-L3106)). The transaction setup code copies that field into the KV transaction's options ([transaction setup](https://github.com/pingcap/tidb/blob/master/pkg/sessiontxn/isolation/base.go#L532-L535)). The TiDB transaction driver maps the option to the client's `SetEnable1PC` method ([driver option mapping](https://github.com/pingcap/tidb/blob/master/pkg/store/driver/txn/txn_driver.go#L260-L265)).

```text
SQL session variable
  tidb_enable_1pc
        |
        v
TiDB SessionVars.Enable1PC
        |
        v
TiDB sessiontxn passes kv.Enable1PC
        |
        v
TiDB transaction driver calls KVTxn.SetEnable1PC
        |
        v
tikv/client-go twoPhaseCommitter
        |
        | eligible and one request batch
        v
PrewriteRequest.TryOnePc = true
        |
        v
TiKV Region checks and commits atomically
        |
        v
PrewriteResponse.OnePcCommitTs
```

This chain is useful when reading the code because the SQL layer does not directly construct a special “commit now” command. It carries a choice down to the KV transaction client, where the protocol is selected.

## What makes a transaction eligible?

In `tikv/client-go`, `twoPhaseCommitter.checkOnePC` verifies that 1PC is enabled and excludes unsupported situations, including local-scope transactions and shared locks. A transaction that needs to write a binlog also cannot use this path ([eligibility check](https://github.com/tikv/client-go/blob/master/txnkv/transaction/2pc.go#L1607-L1621)).

The mutations must also fit in a single request to one Region. During prewrite, the client groups mutations by Region and may split a large group into multiple request batches. `checkOnePCFallBack` turns off 1PC when the prewrite action has more than one batch ([batch fallback](https://github.com/tikv/client-go/blob/master/txnkv/transaction/2pc.go#L1652-L1656)). The client then sends the ordinary prewrite requests and completes with the regular 2PC protocol.

When the transaction is still eligible, `buildPrewriteRequest` sets `TryOnePc` on the request ([request construction](https://github.com/tikv/client-go/blob/master/txnkv/transaction/prewrite.go#L198-L203)). This flag means “try 1PC.” It does not require TiKV to accept it; TiKV still checks whether the transaction can safely finish this way.

```text
                  +-------------------------------+
                  | 1PC enabled and supported?    |
                  +---------------+---------------+
                                  |
                   no             | yes
             +--------------------+-------------------+
             |                                        |
             v                                        v
         ordinary 2PC                     mutations fit one Region
                                                       |
                                      +----------------+----------------+
                                      |                                 |
                                     no                                yes
                                      |                                 |
                                      v                                 v
                                  ordinary 2PC              send TryOnePc prewrite
```

## How TiKV commits during prewrite

TiKV's prewrite command defines `try_one_pc` as an option for a transaction that involves only one Region ([prewrite request type](https://github.com/tikv/tikv/blob/master/src/storage/txn/commands/prewrite.rs#L71-L74)). The command checks the mutations and commit-timestamp constraints, then calls `one_pc_commit` while constructing the prewrite result. When 1PC succeeds, the returned timestamp is included in the response ([prewrite result path](https://github.com/tikv/tikv/blob/master/src/storage/txn/commands/prewrite.rs#L737-L750), [`one_pc_commit`](https://github.com/tikv/tikv/blob/master/src/storage/txn/commands/prewrite.rs#L953-L967)).

The result is important: TiKV does not leave a successful 1PC transaction waiting for a second client request. It commits the writes in the same Region operation and returns `OnePcCommitTs`. The client checks that field. A nonzero timestamp means the optimization succeeded. A zero timestamp means TiKV did not finish with 1PC, so the client disables the option and continues through the standard commit path ([response and fallback handling](https://github.com/tikv/client-go/blob/master/txnkv/transaction/prewrite.go#L621-L645)).

```text
TiDB/client-go                         TiKV Region
      |                                     |
      |-- Prewrite(TryOnePc=true) --------->|
      |                                     | check conflicts and constraints
      |                                     | choose a safe commit timestamp
      |                                     | atomically commit this Region's keys
      |<-- response with OnePcCommitTs -----|
      |                                     |
      +-- finish SQL COMMIT                  |

If TiKV cannot use 1PC, it responds without a 1PC commit timestamp and the
client follows the regular 2PC commit route.
```

An RPC timeout needs separate care. If TiKV may have committed but the response was lost, the client cannot treat the timeout as proof that nothing happened. The `twoPhaseCommitter` tracks this as an undetermined result instead of blindly replaying the write as though 1PC definitely failed. That is a general distributed-systems rule: when an acknowledgement is lost, the operation's outcome may be unknown.

## Fallback and configuration

The `tidb_enable_1pc` system variable is available at session and global scope. For a session-level experiment, set it before starting the transaction:

```sql
SET SESSION tidb_enable_1pc = ON;
SELECT @@tidb_enable_1pc;
```

The [TiDB system-variable documentation](https://docs.pingcap.com/tidb/stable/system-variables/#tidb_enable_1pc) describes 1PC as optional and limited to transactions that affect one Region. It also notes that new clusters default to `ON`, while upgraded clusters can retain `OFF`. Turning the setting on only permits the client to attempt 1PC; it does not guarantee every transaction will use it. Multi-Region writes and other unsupported cases still use the normal protocol.

To understand the performance difference, compare the network work. A one-Region transaction can finish after one prewrite request and response. A multi-Region transaction still needs the coordination required by 2PC. The optimization is valuable for short transactions whose writes naturally stay together, but it does not remove cross-Region coordination from distributed transactions.

## References

1. [TiDB transaction overview](https://docs.pingcap.com/tidb/stable/transaction-overview/)
2. [TiDB `tidb_enable_1pc` system variable](https://docs.pingcap.com/tidb/stable/system-variables/#tidb_enable_1pc)
3. [PingCAP: How Distributed ACID Transactions Work in TiDB](https://www.pingcap.com/blog/distributed-transactions-tidb/)
4. [TiDB system-variable definition](https://github.com/pingcap/tidb/blob/master/pkg/sessionctx/variable/sysvar.go#L3103-L3106)
5. [TiDB transaction option propagation](https://github.com/pingcap/tidb/blob/master/pkg/sessiontxn/isolation/base.go#L532-L535)
6. [TiDB transaction driver option mapping](https://github.com/pingcap/tidb/blob/master/pkg/store/driver/txn/txn_driver.go#L260-L265)
7. [`tikv/client-go` 1PC eligibility and fallback](https://github.com/tikv/client-go/blob/master/txnkv/transaction/2pc.go#L1607-L1621)
8. [`tikv/client-go` prewrite request and response handling](https://github.com/tikv/client-go/blob/master/txnkv/transaction/prewrite.go#L198-L203)
9. [TiKV prewrite command and 1PC result](https://github.com/tikv/tikv/blob/master/src/storage/txn/commands/prewrite.rs#L71-L74)
10. [TiKV prewrite commit result](https://github.com/tikv/tikv/blob/master/src/storage/txn/commands/prewrite.rs#L737-L750)
