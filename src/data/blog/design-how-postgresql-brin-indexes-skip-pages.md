---
author: JZ
pubDatetime: 2026-12-19T19:27:25Z
modDatetime: 2026-12-19T19:27:25Z
title: System Design - How PostgreSQL BRIN Indexes Skip Pages
tags:
  - design-system
  - design-database
description: "Follow a time-range query through PostgreSQL's BRIN summaries and bitmap heap rechecks, and see how row order, range size, and summarization affect the work."
---

## Table of contents

## A query for the last ten minutes

Suppose an events table receives new rows in roughly timestamp order. A dashboard asks for a ten-minute slice, but the table contains months of data. Most of the table lives in pages whose newest event is already too old. If PostgreSQL can identify those pages cheaply, it can skip reading their rows.

A **Block Range Index (BRIN)** stores a summary for each fixed range of consecutive heap pages. The heap is where PostgreSQL stores the table's rows, and a page is a unit of table storage. For the default minmax operator class on a timestamp column, a summary records bounds on the values found in its range.

## From summaries to rows

Imagine a query for `10:05 <= occurred_at < 10:15`. These ranges are illustrative. A real range may contain many more rows.

```text
Heap blocks   Smallest timestamp   Largest timestamp   Read?
-----------   ------------------   -----------------   ----------------
  0 - 127            09:30               09:59         Skip
128 - 255            10:00               10:09         Visit and recheck
256 - 383            10:10               10:19         Visit and recheck
384 - 511            10:20               10:29         Skip
512 - 639            (no summary yet)                  Visit and recheck
```

A summary can rule out a range when its maximum is earlier than `10:05` or its minimum is at or after `10:15`. A range that passes this test may contain zero matching rows. For instance, a range with just `10:00` and `10:19` overlaps the filter as a summary, even though both values fail the row-level predicate.

In PostgreSQL 17.0, `bringetbitmap` looks up each range's summary through the BRIN reverse map, which locates the summary tuple for that range. When the operator class says a summary is consistent with the scan keys, the index adds the range's heap pages to a bitmap with `tbm_add_page`. A missing or in-progress summary also adds its pages to the bitmap because the index lacks bounds it can use to skip them. [PostgreSQL 17.0 source for `bringetbitmap`](https://github.com/postgres/postgres/blob/d7ec59a63d745ba74fba0e280bbf85dc6d1caa3e/src/backend/access/brin/brin.c#L556-L936)

The bitmap heap scan visits the selected pages, applies MVCC visibility rules, and rechecks the filter on candidate rows. This is a **lossy** bitmap because it identifies pages that could match. In an execution plan, look for `Bitmap Index Scan`, `Bitmap Heap Scan`, and `Recheck Cond`. With `EXPLAIN ANALYZE`, `Heap Blocks: lossy=...` counts lossy heap blocks visited, and `Rows Removed by Index Recheck` counts rows that fail the recheck. The [visibility map walkthrough](/posts/design-how-postgresql-index-only-scans-use-visibility-map/) follows a different reason PostgreSQL may need to visit a heap page.

## Try it with an ordered table

Run this example in a scratch database. The insert places one million events in timestamp order, with one second between events. The half-open query interval spans ten minutes and contains 600 events.

```sql
CREATE TABLE brin_events (
    occurred_at timestamp NOT NULL,
    payload text NOT NULL
);

INSERT INTO brin_events
SELECT timestamp '2026-01-01 00:00:00' + n * interval '1 second',
       repeat('x', 80)
FROM generate_series(0, 999999) AS series(n)
ORDER BY n;

CREATE INDEX brin_events_occurred_at_idx
    ON brin_events USING brin (occurred_at)
    WITH (pages_per_range = 32);

ANALYZE brin_events;

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*)
FROM brin_events
WHERE occurred_at >= timestamp '2026-01-04 12:00:00'
  AND occurred_at <  timestamp '2026-01-04 12:10:00';
```

In a PostgreSQL 17.5 run using PGlite, the bitmap heap scan visited 32 lossy heap blocks. The recheck discarded 1,480 rows and kept the expected 600.

Compare the heap blocks visited with the number of pages in the table, which you can estimate as `pg_relation_size('brin_events') / current_setting('block_size')::bigint`. PostgreSQL can still choose a sequential scan when its cost estimate favors reading the table directly. Widening the time filter to cover most of the table gives the planner fewer ranges it can expect BRIN to skip.

## What happens as events arrive

- **Rows enter an already summarized range.** PostgreSQL updates the summary when the new values extend its bounds. One late event can widen the bounds of an otherwise tightly ordered range and make that range a candidate for more queries.
- **Rows enter a new, unsummarized range.** Queries conservatively visit it. Regular vacuum or `brin_summarize_new_values('brin_events_occurred_at_idx')` can fill in the missing summary.
- **The row that set an extreme value disappears.** Deleting it does not immediately tighten the summary. If the stale bounds materially hurt scans, `brin_desummarize_range` followed by `brin_summarize_range` can rebuild the summary for the range containing a given heap block. [BRIN index maintenance](https://www.postgresql.org/docs/17/brin.html#BRIN-OPERATION)

`pages_per_range` defaults to 128 in PostgreSQL 17. Smaller ranges usually give tighter bounds at the cost of more summaries. The `autosummarize` option defaults to off. Turning it on lets insertion into the next range queue work for autovacuum to summarize the preceding range. A queued request can be dropped if the queue is full, so a fresh range can still be unsummarized. [CREATE INDEX storage parameters](https://www.postgresql.org/docs/17/sql-createindex.html#SQL-CREATEINDEX-STORAGE-PARAMETERS)

BRIN pays off when a compact summary can exclude a large part of the heap. Timestamp-ordered appends give neighboring pages similar values, so a time filter usually touches a small span of pages. If timestamps are scattered throughout the table, each range can span much of the time axis, and the same filter can leave the heap scan with nearly the whole table to read.

## References

- [PostgreSQL 17 documentation on BRIN](https://www.postgresql.org/docs/17/brin.html)
- [PostgreSQL 17 documentation on using EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)
