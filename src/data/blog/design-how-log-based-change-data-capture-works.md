---
author: JZ
pubDatetime: 2026-12-12T19:28:56Z
modDatetime: 2026-12-12T19:28:56Z
title: System Design - How Log-Based Change Data Capture Works
tags:
  - design-system
  - design-database
  - design-data-engineering
description: "A beginner-friendly walkthrough of log-based change data capture: how a connector snapshots a database, follows its transaction log, tracks offsets, and delivers changes to downstream systems."
---

## Table of contents

- [The problem with copying tables](#the-problem-with-copying-tables)
- [Follow one row change](#follow-one-row-change)
- [Start with a snapshot, then follow the log](#start-with-a-snapshot-then-follow-the-log)
- [Offsets make recovery possible](#offsets-make-recovery-possible)
- [Ordering, duplicates, and schema changes](#ordering-duplicates-and-schema-changes)
- [What operators need to watch](#what-operators-need-to-watch)
- [References](#references)

## The problem with copying tables

Imagine an orders database that serves an online store. A search index needs recent order status, a warehouse needs a complete history, and a fraud service wants to react quickly when an order changes. Each downstream system could query the database every few seconds, but polling creates awkward questions: how do we notice a deleted row, avoid missing a change between polls, and tell which update happened first?

**Change data capture (CDC)** answers a different question: instead of repeatedly asking what the tables look like now, can we read the database's own record of what changed? Most databases keep a transaction log so they can recover after a crash. CDC connectors read that log and turn committed changes into events for other systems.

The log is not automatically a ready-made message queue. It is written for the database's own recovery and replication needs. A connector understands the database's log format, tracks its position, and converts changes into records that downstream applications can use.

## Follow one row change

Suppose a customer submits an order and its status changes from `pending` to `paid`. The application commits the update to the database. The database records enough information in its transaction log to recover or reproduce that change. A connector reads the log, identifies the table and row, and publishes an event. A consumer can then update a search document or copy the change into an analytics table.

```text
Application       Source database        CDC connector         Event stream       Consumer
     |                   |                     |                     |                 |
     |-- UPDATE order -->|                     |                     |                 |
     |                   |-- commit + log ---->|                     |                 |
     |                   |                     |-- order event ---->|                 |
     |                   |                     |                     |-- deliver ----->|
     |                   |                     |                     |                 |-- update index
```

The event often includes the table name, a primary-key value, the operation (`insert`, `update`, or `delete`), and the changed column values. Some connectors can also include the previous row values, transaction identifiers, or source positions. A delete needs special representation: because the row is gone from the table, a later query of the current table cannot reconstruct that it was deleted.

The database log can record changes at different levels. For example, MySQL's row-based binary log records row changes, while PostgreSQL's logical decoding exposes a logical stream of database changes through a replication slot. CDC works when a connector can map the source's log records to meaningful row-level events.

## Start with a snapshot, then follow the log

A new consumer usually needs existing rows as well as future changes. The connector therefore begins with a **snapshot** of the tables and then switches to streaming the transaction log. The handoff is the tricky part.

Assume the connector reads an order while another transaction changes it. If the connector takes the snapshot first and starts reading the log from too late a position, the update can be lost. If it starts the log earlier and also includes the new value in its snapshot, the update can appear twice. A correct connector coordinates a consistent snapshot boundary with a log position, so that changes are covered by the snapshot, the log, or both. The exact procedure depends on the database and connector.

```text
Database time ------------------------------------------------------------>

      snapshot boundary
             |
             v
Snapshot:   [read existing rows ----------------]
Log:        [position saved] [change A] [change B] [change C] ...
                                      ^
                                      connector streams from here

The boundary connects the initial table copy to the continuing log stream.
```

After the snapshot is complete, the connector follows the log from the saved boundary. This turns a one-time copy into a continuous feed. If the snapshot is large, log records may accumulate while rows are being read; the source database must retain those records long enough for the connector to catch up.

## Offsets make recovery possible

The connector tracks an **offset**: a bookmark describing which log position it has processed. For MySQL, the position refers to a binary log file and location. For PostgreSQL, it can refer to a log sequence number (LSN). The offset is source-specific; it is not necessarily the same as an event's application timestamp.

The connector needs to coordinate two actions: publishing an event and saving the offset. If it saves the offset first and crashes before publishing, the event is skipped after restart. If it publishes first and crashes before saving the offset, it reads that event again. Many CDC pipelines choose the second failure mode because duplicate delivery can be handled safely, while a missing change may be much harder to repair.

That is why a stream of events is often **at least once**: an event should arrive, but a retry can deliver it again. A consumer can make updates repeatable by using the row's primary key and applying each event as an upsert, or by storing the last processed source position. Some systems can coordinate the output write and offset update in one transaction, but this guarantee depends on the connector, message broker, and sink working together. The phrase “exactly once” should name the whole path it covers.

## Ordering, duplicates, and schema changes

Logs preserve an order, but a distributed event stream may split records across partitions. If events for one order use its order ID as the message key, they can be routed to the same partition and retain their order there. Events for different orders may be processed in parallel. A consumer should not assume that every event from every table has one globally synchronized order unless the system explicitly provides that guarantee.

Transactions can also change several rows. A connector may publish those row changes as separate records, along with metadata that identifies their source transaction. If a consumer needs to expose all rows from a transaction together, it must use the connector's transaction metadata and define how that atomicity should appear downstream.

Schema changes need attention too. If a source adds a column, the connector must describe the new shape to consumers. A schema-aware message format can carry versions of the record shape, but consumers still need a policy for fields they do not recognize or that have changed type. CDC transports changes; it does not decide how every downstream application should adapt to a new schema.

## What operators need to watch

CDC avoids constant table scans, but it adds a continuous dependency on the source log. Monitor connector lag: a stalled connector may fall behind the log-retention window. MySQL may purge binary log files, and a PostgreSQL logical replication slot can prevent WAL from being reclaimed while the slot is behind. Either can turn a slow consumer into a storage problem or require a fresh snapshot to recover.

Also watch for duplicate delivery, schema evolution, and the cost of large initial snapshots. A practical design chooses stable row keys, keeps enough source-log retention for expected outages, and makes consumers safe to replay. CDC is most useful when many systems need fresh changes without each one repeatedly querying the production tables.

The core path is simple: **take a consistent starting snapshot, follow the database log from its boundary, publish row changes, and save enough offset state to resume**. The details around that boundary and recovery behavior are what make a CDC pipeline reliable.

## References

1. [Debezium MySQL connector documentation](https://debezium.io/documentation/reference/stable/connectors/mysql.html)
2. [MySQL 8.4 Reference Manual: The Binary Log](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
3. [PostgreSQL documentation: Logical Decoding Concepts](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)
4. [Apache Kafka documentation: Kafka Connect](https://kafka.apache.org/documentation/#connect)
