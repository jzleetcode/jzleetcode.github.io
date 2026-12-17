---
author: JZ
pubDatetime: 2026-12-17T19:00:00Z
modDatetime: 2026-12-17T19:00:00Z
title: System Design - How PostgreSQL GIN Indexes Search JSONB
tags:
  - design-system
  - design-database
description: "Follow a PostgreSQL JSONB containment query from GIN key extraction to heap rechecks, and see how operator classes and the pending list affect the work."
---

## Table of contents

## Find one kind of event in a pile of documents

Suppose an events table stores webhook payloads as `jsonb`. An on-call engineer wants every event whose top-level `kind` is `shipment` and whose `meta` object contains `"region": "us"`. The containment operator `@>` expresses that shape directly. Other fields can be present on the left-hand side. [PostgreSQL JSONB containment and indexing](https://www.postgresql.org/docs/18/datatype-json.html#JSON-INDEXING)

~~~sql
CREATE TABLE webhook_events (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload jsonb NOT NULL
);

INSERT INTO webhook_events (payload) VALUES
    ('{"kind":"shipment","meta":{"region":"us"}}'),
    ('{"kind":"shipment","meta":{"region":"eu"},"region":"us"}'),
    ('{"kind":"refund","meta":{"region":"us"}}');

CREATE INDEX webhook_events_payload_gin
    ON webhook_events USING gin (payload);

SELECT id
FROM webhook_events
WHERE payload @> '{"kind":"shipment","meta":{"region":"us"}}'::jsonb;
~~~

The query returns row 1. Row 2 contains all the same keys and scalar values somewhere, but its `us` is under the wrong object. That difference explains why a GIN lookup needs a final check.

## Turn one document into several index entries

GIN stands for Generalized Inverted Index. An **inverted index** answers “which rows contain this key?” by storing the key once with pointers to the matching row versions. Here, an index key is a token extracted from a JSON document, such as the field name `region` or the string value `us`. Each row can contribute several keys. Each key can point to several rows. [GIN introduction and implementation](https://www.postgresql.org/docs/18/gin.html#GIN-INTRO)

~~~text
Simplified index with the default jsonb_ops operator class

Index key          Posting list       Required by the query?
-----------------  -----------------  ----------------------
field:kind         row 1, row 2, row 3          yes
field:meta         row 1, row 2, row 3          yes
field:region       row 1, row 2, row 3          yes
string:shipment    row 1, row 2                 yes
string:us          row 1, row 2, row 3          yes
string:eu          row 2                        no
string:refund      row 3                        no
~~~

The real posting entries are tuple identifiers, which locate row versions by heap block and item offset. The diagram uses application IDs to make the example readable. GIN organizes its keys in a B-tree. A leaf entry stores a small posting list inline. If the list grows too large for an index tuple, the entry points to a separate **posting tree** for that key's tuple identifiers. A common value such as `shipment` can therefore have a much larger posting structure than a rare value. [GIN implementation](https://www.postgresql.org/docs/18/gin.html#GIN-IMPLEMENTATION)

## Intersect the candidates and check the document

An **operator class** tells GIN how to extract keys from a value or from a query, and how to combine the results. For `@>` with the default `jsonb_ops` class, `gin_extract_jsonb_query` extracts the keys from the right-hand JSON using the same extraction function used at index time. Every query key must occur for a row to qualify. Row 3 drops out of the candidate set because it has no `shipment` entry. Rows 1 and 2 survive that test. [Query extraction and consistency checks in PostgreSQL 18.0](https://github.com/postgres/postgres/blob/REL_18_0/src/backend/utils/adt/jsonb_gin.c#L847-L966)

~~~text
JSONB containment predicate
            |
            v
Bitmap Index Scan on GIN
  required keys occur in rows {1, 2}
            |
            v
Bitmap Heap Scan
  fetch visible tuples and recheck @>
            |
            +-- row 1: meta.region is us -> return
            +-- row 2: meta.region is eu -> discard
~~~

The heap is the table's row storage. PostgreSQL visits the candidate heap pages, applies its visibility rules, and evaluates the original containment predicate on the candidate documents that require recheck. For this operator class and predicate, the index cannot establish which value belongs to which field in the document. The consistency callback asks for a recheck even when every required key occurred. This is separate from [MVCC visibility](/posts/design-how-mvcc-works/), which determines which version of a row the statement can read. [GIN consistency callback](https://github.com/postgres/postgres/blob/REL_18_0/src/backend/utils/adt/jsonb_gin.c#L928-L966)

To inspect that path, prefix the query with `EXPLAIN (ANALYZE, BUFFERS)`. Look for `Bitmap Index Scan`, `Bitmap Heap Scan`, `Recheck Cond`, and, when candidates fail the recheck, `Rows Removed by Index Recheck`. PostgreSQL will often choose a sequential scan for a three-row table. To inspect the indexed path on the toy data, run the explain inside a transaction with `SET LOCAL enable_seqscan = off`, then roll back to restore the setting. For a workload comparison, leave the planner settings at their normal values and use representative data. [Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)

## Choose what a key should remember

The alternative `jsonb_path_ops` class hashes each indexed scalar together with the object keys along its path. Conceptually, row 1 has an entry for `hash(meta, region, "us")`. Row 2 has separate entries for `hash(meta, region, "eu")` and `hash(region, "us")`. That gives GIN a more selective lookup in this example. PostgreSQL still rechecks containment because hashes can collide and the entries omit some JSON structure. [PostgreSQL JSONB operator classes](https://www.postgresql.org/docs/18/datatype-json.html#JSON-INDEXING) · [Path consistency callback](https://github.com/postgres/postgres/blob/REL_18_0/src/backend/utils/adt/jsonb_gin.c#L1219-L1252)

~~~sql
-- Alternative index definition for a containment-heavy workload.
CREATE INDEX webhook_events_payload_path_gin
    ON webhook_events USING gin (payload jsonb_path_ops);
~~~

| Operator class | Supported operators | What it means for this workload |
| --- | --- | --- |
| `jsonb_ops` | `@>`, `?`, `?\|`, `?&`, `@?`, `@@` | Supports top-level key existence, such as `payload ? 'meta'`, and general containment. |
| `jsonb_path_ops` | `@>`, `@?`, `@@` | Often gives a smaller index and more selective containment lookups. A containment search for an empty structure such as `{"meta": {}}` has no scalar entry to use and requires a full index scan if it uses this GIN index. |

A query that tests a field expression, such as `payload -> 'tags' ? 'delayed'`, can use an expression index on `(payload -> 'tags')`. The indexed expression and the expression the operator acts on need to line up. That one expression index only stores keys extracted from `tags`. [Expression index example](https://www.postgresql.org/docs/18/datatype-json.html#JSON-INDEXING)

## Follow an insert through the pending list

A single webhook can have dozens of keys. With `fastupdate` enabled by default, inserts can append entries to a **pending list** for bulk insertion into the main index later. Queries search that list as well as the main index, so waiting for a cleanup does not delay visibility of committed events. Vacuum, autoanalyze, or an explicit `gin_clean_pending_list` can move entries into the main index. An insert that takes the list past `gin_pending_list_limit` can trigger cleanup in the foreground, which can make that write slower. [GIN fast update](https://www.postgresql.org/docs/18/gin.html#GIN-FAST-UPDATE)

A larger pending list limit lets more writes accumulate before a threshold-triggered cleanup, which can make a foreground cleanup larger. A long list also adds work to reads. The limit can be set per index in kilobytes. Turning `fastupdate` off sends future entries directly to the main structure. Existing pending entries still need cleanup. [GIN storage parameters](https://www.postgresql.org/docs/18/sql-createindex.html)

## References

- [PostgreSQL 18 GIN internals, operator classes, and tuning](https://www.postgresql.org/docs/18/gin.html)
- [PostgreSQL 18 JSONB containment and indexing](https://www.postgresql.org/docs/18/datatype-json.html#JSON-INDEXING)
- [PostgreSQL 18.0 JSONB GIN support functions](https://github.com/postgres/postgres/blob/REL_18_0/src/backend/utils/adt/jsonb_gin.c)
