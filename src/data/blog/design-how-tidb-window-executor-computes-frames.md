---
author: JZ
pubDatetime: 2026-12-07T19:40:00Z
modDatetime: 2026-12-07T19:40:00Z
title: System Design - How TiDB's Window Executor Computes Frames
tags:
  - design-system
  - design-database
  - design-tidb
description: "Trace a SQL window function through TiDB's PhysicalWindow, windows.Build, PipelinedWindowExec, and SlidingWindowAggFunc, including partitions, ROWS/RANGE frames, sliding aggregates, and key session variables."
---

## Table of contents

## The query

You run a classic analytics query: a 3-row moving average of sales per store.

```sql
SELECT store_id, day, amount,
       AVG(amount) OVER (PARTITION BY store_id ORDER BY day
                         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS ma3
FROM sales;
```

Unlike `GROUP BY`, a window function keeps every input row and *adds* a column. For each row, TiDB must find its **frame** (here: itself plus the two previous rows of the same store) and aggregate over it. This post follows that work through the TiDB source, focusing on a small set of types in [`pkg/executor/windows`](https://github.com/pingcap/tidb/tree/master/pkg/executor/windows):

- `physicalop.PhysicalWindow`: the plan node
- `windows.Build`: turns the plan into an executor
- `PipelinedWindowExec`: the default, streaming executor
- `WindowExec` + `windowProcessor`: the older, partition-at-a-time executor
- `aggfuncs.SlidingWindowAggFunc`: the trick that makes moving frames cheap

## Step 1: the planner sorts for us

The window executor never sorts. The planner puts a `Sort` (or uses an index) below it so rows arrive ordered by `PARTITION BY` columns then `ORDER BY` columns:

```
EXPLAIN shape (simplified)

Projection
 └─Window   avg(amount) over(partition by store_id order by day rows between 2 preceding and current row)
    └─Sort  store_id, day
       └─TableReader
          └─TableFullScan  table:sales
```

Because input is sorted, "a new partition starts" just means "the `store_id` value changed from the previous row." That check is done by `vecgroupchecker.VecGroupChecker`, the same helper used by stream aggregation.

## Step 2: building the executor

`executorBuilder.buildWindow` in [`pkg/executor/builder.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/builder.go) builds the child and delegates to `windows.Build` in [`pkg/executor/windows/builder.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/windows/builder.go):

```go
for _, desc := range v.WindowFuncDescs {
    aggDesc, err := aggregation.NewAggFuncDescForWindowFunc(exprCtx, desc, false)
    agg := aggfuncs.BuildWindowFunctions(exprCtx, aggDesc, resultColIdx, orderByCols)
    windowFuncs = append(windowFuncs, agg)
    partialResult, memDelta := agg.AllocPartialResult()
    ...
}
if forcePipelined || sctx.GetSessionVars().EnablePipelinedWindowExec {
    exec := &PipelinedWindowExec{ ... groupChecker: vecgroupchecker.NewVecGroupChecker(...) }
    // remember which funcs can slide
    if slidingWindowAggFunc, ok := windowFunc.(aggfuncs.SlidingWindowAggFunc); ok { ... }
    if v.Frame == nil { start = UNBOUNDED PRECEDING; end = UNBOUNDED FOLLOWING }
    ...
    return exec, nil
}
// otherwise: WindowExec with aggWindowProcessor / rowFrameWindowProcessor / rangeFrameWindowProcessor
```

Two ideas to notice:

1. **Window functions reuse aggregate functions.** `AVG`, `SUM`, `COUNT` are the same `aggfuncs.AggFunc` implementations used by `GROUP BY`; ranking functions like `ROW_NUMBER`, `RANK`, `LEAD` are extra `AggFunc`s built by `BuildWindowFunctions`. Each keeps state in a `PartialResult`.
2. **Results go at the end of the schema.** `resultColIdx := v.Schema().Len() - len(v.WindowFuncDescs)`: the output row is the input row plus one column per window function.

```
                    +------------------------+
                    |  executorBuilder        |
                    |  buildWindow()          |
                    +-----------+------------+
                                | windows.Build(sctx, plan, child, false)
                                v
        tidb_enable_pipelined_window_function = ON (default)?
               | yes                                  | no
               v                                      v
   +------------------------+            +-------------------------+
   | PipelinedWindowExec    |            | WindowExec              |
   |  groupChecker          |            |  groupChecker           |
   |  windowFuncs []AggFunc |            |  processor:             |
   |  slidingWindowFuncs    |            |   aggWindowProcessor    |
   |  start/end FrameBound  |            |   rowFrameWindowProc.   |
   +-----------+------------+            |   rangeFrameWindowProc. |
               |                         +-------------------------+
               v
   +------------------------+
   | aggfuncs.AggFunc       |  UpdatePartialResult / AppendFinalResult2Chunk
   | SlidingWindowAggFunc   |  Slide(lastStart, lastEnd, shiftStart, shiftEnd)
   +------------------------+
```

## Step 3: the old way, one whole partition at a time

`WindowExec` in [`window.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/windows/window.go) is easy to understand. `consumeOneGroup` keeps calling `fetchChild` and `SplitIntoGroups` until the partition ends (a partition can span many chunks), collects all its rows into `groupRows`, then asks the `windowProcessor` to compute results:

```
store 1 rows: [r1 r2 r3 ... r100000]   <- all buffered in memory
                       |
                       v
           processor.appendResult2Chunk
```

It is correct, but for a huge partition it holds every row before emitting anything. `rowFrameWindowProcessor` also recomputes each frame from scratch.

## Step 4: the pipelined way, row by row

`PipelinedWindowExec` in [`pipelined_window.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/windows/pipelined_window.go) has been the default since `tidb_enable_pipelined_window_function` was introduced (TiDB 5.x). Its idea: **emit a row as soon as its frame is fully known.** For `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`, row 5's frame is rows 3..5, so once row 5 is read, row 5 can be produced.

Key state fields:

```
rows          []chunk.Row   rows kept in memory, starting at rowStart
rowCnt        rows of current partition seen so far
curRowIdx     next row we need to produce output for
lastStartRow  frame [start, end) used for the previous output row
lastEndRow
data          []dataInfo    input chunks waiting for their result columns
```

`Next` is a loop: "do I have enough rows to produce?" If not, read more.

```
Next(chk)
  loop while first result chunk not ready:
     enoughToProduce()?  -- is frame end of curRowIdx < rowCnt?
       no  -> getRowsInPartition()   pull next group slice from groupChecker
              if partition ended or child drained:
                 finish()  (mark whole=true, partition is complete)
                 if still nothing to produce -> reset() for next partition
       yes -> produce(resultChk, remaining)
  swap columns of data[0].chk into chk and return
```

`enoughToProduce` is the heart of the streaming rule:

```go
if e.curRowIdx >= e.rowCnt { return false, nil }
if e.whole { return true, nil }        // partition finished: everything is known
start, _ := e.getStart(ctx)
end, _ := e.getEnd(ctx)
return end < e.rowCnt && start < e.rowCnt, nil
```

Notice the consequence: with `UNBOUNDED FOLLOWING` (or no frame at all, which `Build` turns into `UNBOUNDED PRECEDING..UNBOUNDED FOLLOWING`), `end` is never `< rowCnt` until `whole` is set. So those queries still wait for the whole partition. Streaming only helps when the frame end is bounded.

## Step 5: computing frame bounds

For `ROWS` frames, `getStart` is plain arithmetic:

```go
case ast.Preceding:
    if e.curRowIdx > e.start.Num { return e.curRowIdx - e.start.Num, nil }
    return 0, nil
case ast.Following:
    return e.curRowIdx + e.start.Num, nil
default: // CurrentRow
    return e.curRowIdx, nil
```

For `RANGE` frames (`RANGE BETWEEN INTERVAL 1 DAY PRECEDING AND CURRENT ROW`), the bound depends on values, not positions. `getStart` scans forward from `max(lastStartRow, stagedStartRow)` comparing order-by values with `CmpFuncs`, and stops when the comparison no longer equals `expectedCmpResult` (`-1` for ASC, `1` for DESC). Since `curRowIdx` only increases, the start only moves forward, so the scan is amortized O(1) per row.

## Step 6: sliding instead of recomputing

Here is what happens for the moving average of store 1:

```
row idx : 0    1    2    3    4
amount  : 10   20   30   40   50

row 0 frame [0,1)  sum=10           avg=10
row 1 frame [0,2)  +20      sum=30  avg=15
row 2 frame [0,3)  +30      sum=60  avg=20
row 3 frame [1,4)  -10 +40  sum=90  avg=30
row 4 frame [2,5)  -20 +50  sum=120 avg=40
```

In `produce`, when the frame moved and the function implements `SlidingWindowAggFunc`, TiDB calls:

```go
slidingWindowAggFunc.Slide(evalCtx, e.getRow,
    e.lastStartRow, e.lastEndRow,
    start-e.lastStartRow,   // rows leaving
    end-e.lastEndRow,       // rows entering
    e.partialResults[i])
```

The interface in [`aggfuncs.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/aggfuncs/aggfuncs.go) says exactly that: given the old interval and the shift, update the partial result. `SUM`/`AVG`/`COUNT` subtract leaving rows and add entering ones. `MAX`/`MIN` cannot subtract, so they implement `MaxMinSlidingWindowAggFunc` with a monotonic deque and need `SetWindowStart` to evict stale entries.

Functions that cannot slide fall back to `resetPartialResultAndReleaseMemory` + `updatePartialResultAndTrackMemory(getRows(start, end))`, i.e. recompute the frame. An empty frame (`start >= end`) resets the state and appends the default result (e.g. `NULL` for `SUM`).

After producing, rows that no future frame can touch are dropped:

```go
extend := min(e.curRowIdx, e.lastEndRow, e.lastStartRow)
if extend > e.rowStart {
    e.rows = e.rows[extend-e.rowStart:]
    e.rowStart = extend
}
```

That is why memory stays small for bounded frames: only about frame-size rows live in `e.rows`.

## Step 7: why `data` and `dropped` exist

Output rows are the input rows plus new columns, so TiDB writes window results into the *input chunk's* extra columns (`data[i].chk`) and later `SwapColumns` into the caller's chunk. A long comment on `childResult` explains the trap: the parent may `Reset()` a returned chunk, but `e.rows` might still reference rows in it. The `accumulated`/`dropped` counters make sure a chunk is handed upward only once no stored row points into it.

```
child chunks ----> data[0] data[1] data[2]
                     |  results filled in place by produce()
                     v
              remaining == 0 ?  --> SwapColumns(chk) --> parent
```

## Step 8: parallelism with Shuffle

A single window executor is single-threaded. With `tidb_window_concurrency` > 1, the planner can wrap it in `PhysicalShuffle`: `buildShuffle` hash-partitions input on the `PARTITION BY` columns, and each worker runs its own window executor (see `buildShuffle` in `builder.go`). Different partitions are independent, so this is safe.

```
                 TableReader
                     |
             ShuffleExec (hash on store_id)
           /         |          \
   Sort+Window  Sort+Window  Sort+Window     <- tidb_window_concurrency workers
           \         |          /
                 merged output
```

## Important configs

| Variable | Default | Effect |
| --- | --- | --- |
| `tidb_enable_window_function` | `ON` | Treat `OVER` as window function syntax |
| `tidb_enable_pipelined_window_function` | `ON` | Use `PipelinedWindowExec` instead of `WindowExec` |
| `tidb_window_concurrency` | `-1` (use `tidb_executor_concurrency`) | Shuffle workers for window |
| `tidb_mem_quota_query` | 1 GiB | `windowMemoryTracker` charges buffered rows and partial results to it |

Also: window functions can be pushed to TiFlash in MPP mode; this post covers only the TiDB-side executor.

## Summary

```
PhysicalWindow (input sorted by partition, order)
   -> windows.Build : AggFuncs + PartialResults + frame bounds
   -> PipelinedWindowExec
        groupChecker     finds partition boundaries
        enoughToProduce  emits a row once its frame end is read
        getStart/getEnd  ROWS = arithmetic, RANGE = forward scan
        Slide            O(1) update for SUM/AVG/COUNT, deque for MAX/MIN
        drop old rows    memory ~ frame size
```

## References

- TiDB source: [`pkg/executor/windows/builder.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/windows/builder.go), [`pipelined_window.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/windows/pipelined_window.go), [`window.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/windows/window.go), [`aggfuncs/aggfuncs.go`](https://github.com/pingcap/tidb/blob/master/pkg/executor/aggfuncs/aggfuncs.go)
- TiDB design doc: [Pipelined Window Functions](https://github.com/pingcap/tidb/blob/master/docs/design/2021-03-01-pipelined-window-functions.md)
- TiDB docs: [Window Functions](https://docs.pingcap.com/tidb/stable/window-functions), [System Variables](https://docs.pingcap.com/tidb/stable/system-variables)
- MySQL docs: [Window Function Frame Specification](https://dev.mysql.com/doc/refman/8.0/en/window-functions-frames.html)
