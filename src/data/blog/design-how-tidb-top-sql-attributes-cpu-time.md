---
author: JZ
pubDatetime: 2026-12-19T19:27:25Z
modDatetime: 2026-12-19T19:27:25Z
title: System Design - How TiDB Top SQL Attributes CPU Time to Queries
tags:
  - design-system
  - design-database
  - design-tidb
description: "Trace a query through TiDB's pprof labels, sampled CPU aggregation, per-round ranking, and reporting to Top SQL subscribers."
---

## Table of contents

## Which query made the CPU spike?

A TiDB server's CPU graph jumps to 90 percent. One suspect is a query that repeatedly aggregates orders. Another takes several seconds but spends most of that time waiting for I/O. Elapsed time alone cannot tell you which query kept the CPU busy. Top SQL uses CPU profile samples tagged with a statement and, when available, a plan to answer that question.

This walkthrough follows the TiDB server's CPU path in [TiDB 8.5.0](https://github.com/pingcap/tidb/tree/d13e52ed6e22cc5789bed7c64c861578cd2ed55b). The four Go types to follow are `ExecStmt`, `SQLCPUCollector`, `RemoteTopSQLReporter`, and `DefaultDataSinkRegisterer`.

```text
Session / ExecStmt        Go CPU profiler       SQLCPUCollector       RemoteTopSQLReporter
        |                       |                      |                        |
        | label goroutine       |                      |                        |
        | with SQL/plan digests  |                      |                        |
        |---------------------->|                      |                        |
        |                       | sampled CPU profile  |                        |
        |                       |--------------------->|                        |
        |                       |                      | CPU ms by digest pair  |
        |                       |                      |----------------------->|
        |                       |                      |         keep top N,    |
        |                       |                      |         sum Others     |
        |                       |                      |                        |
        |                       |                      |       send report to   |
        |                       |                      |       registered sinks |
```

## Label the goroutine before sampling it

Take `SELECT SUM(total) FROM orders WHERE customer_id = 42`. A similar query for customer 99 has the same normalized SQL shape, with a placeholder for the literal. The **SQL digest** identifies that shape. The **plan digest** identifies a normalized execution plan, so repeated runs of the same SQL shape can be distinguished if they use different plans.

With Top SQL enabled, the session gets the SQL digest before compiling the statement. `AttachAndRegisterSQLInfo` saves the mapping from digest to normalized SQL and attaches a `sql_digest` label using Go's `pprof.SetGoroutineLabels`. After planning, `ExecStmt.observeStmtBeginForTopSQL` obtains the plan digest, registers the normalized plan when available, and calls `AttachSQLAndPlanInfo` to set both labels. Registration gives the receiver the text or plan that corresponds to a digest. The labels give the profiler small identifiers to attach to samples. [Session entry point](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/session/session.go#L2033-L2038) · [Executor hook](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/executor/adapter.go#L2112-L2154) · [Label helpers](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/topsql/topsql.go#L99-L147)

## Convert samples into CPU milliseconds

`SQLCPUCollector` subscribes to the shared CPU profiler while Top SQL is enabled. The profiler's default window is one second. The collector reads each profile's samples, skips samples without a SQL digest for this aggregation, and sums their CPU weights by digest. It then emits `SQLCPUTimeRecord` values containing the digest pair and CPU milliseconds. This is sampled CPU time. A short execution may never be sampled, and time spent asleep or waiting for I/O contributes little CPU time. [Shared profiler](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/cpuprofile/cpuprofile.go#L30-L36) · [Collector and aggregation](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/topsql/collector/cpu.go#L117-L282)

Some samples arrive before the plan label exists. Suppose the collector sees 100 ms for the SQL digest alone, 200 ms for a table-scan plan, and 300 ms for an index-scan plan. With two plan buckets, `sqlStats.tune` keeps 100 ms in an empty-plan bucket. With exactly one plan bucket in that profile, it assigns all the SQL's sampled CPU time to that bucket. With no plan bucket, the empty-plan bucket gets the total. A plan's reported CPU can therefore include CPU sampled before planning finished.

## Rank each round and ship the results

`RemoteTopSQLReporter` receives each batch of CPU records and assigns it a timestamp when its collection worker receives it. It takes the top N digest pairs by CPU time for that round. If N is two and the three records are 300, 200, and 100 ms, the first two keep their identities and the last 100 ms goes into `Others`. Different pairs can place in the top N in different rounds.

The reporter also accepts statement statistics through a separate channel. On its reporting tick, it merges those statistics and prepares a payload with the time-series records, normalized SQL metadata, and plan metadata. A worker sends the payload to registered sinks. The CPU collector can drop a batch if its channel to the reporter is full, so missing samples can reflect collection pressure as well as low CPU usage. [Reporter workers](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/topsql/reporter/reporter.go#L118-L228) · [Report assembly](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/topsql/reporter/reporter.go#L231-L322)

## Settings that change what you see

| Setting in TiDB 8.5.0 | Default | Effect |
| --- | --- | --- |
| `tidb_enable_top_sql` | `OFF` | The global setting requests Top SQL through the cluster configuration. In the TiDB process, `DefaultDataSinkRegisterer` enables collection when a sink registers and disables it when the last one leaves. |
| `tidb_top_sql_max_time_series_count` | `100` | Caps the individually ranked CPU records kept per collection round. CPU from the remaining records contributes to `Others`. |
| `tidb_top_sql_max_meta_count` | `5000` | Bounds metadata registration in each of the reporter's SQL and plan maps. A CPU record and its display metadata travel separately. |

The reporter's internal default sending interval is 60 seconds in this version. One payload can contain multiple timestamps from one-second profiles. The configuration switch and the local sink lifecycle are distinct in the code. [System variable definitions](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/sessionctx/variable/sysvar.go#L1020-L1044) · [Default state](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/topsql/state/state.go#L19-L36) · [Sink lifecycle](https://github.com/pingcap/tidb/blob/d13e52ed6e22cc5789bed7c64c861578cd2ed55b/pkg/util/topsql/reporter/datasink.go#L74-L106)

When a digest rises during a spike, use the recorded plan to see which access path was associated with that CPU. The [TiDB EXPLAIN executor walkthrough](/posts/design-how-tidb-explain-executor-produces-plan-rows/) shows how to inspect a plan and collect runtime details for a specific execution.

## References

- [PingCAP documentation on Top SQL](https://docs.pingcap.com/tidb/v8.5/top-sql/)
- [Jaana Dogan on Go profiler labels](https://rakyll.org/profiler-labels/)
