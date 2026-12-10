---
title: "Running real-time analytics directly on Postgres storage"
description: "Lakehouse//RT reads Lakebase PostgreSQL storage directly, removing CDC pipelines and their replication lag while returning the same consistent snapshot Postgres would."
tags: [source, databricks, data-engineering, real-time, en]
locale: en
source_url: "https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage"
blog: databricks
published_date: 2026-12-11
---

# Running real-time analytics directly on Postgres storage

**Source**: [databricks](https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage)
**Date**: 2026-12-10

## Overview

Lakebase users who want analytics on operational data have historically had two options, and both have a cost. Running analytical queries inside Postgres is the simplest arrangement because the data is already there, but wide scans and joins compete with the application's transactions for CPU, memory, and I/O, and the row-based executor is not designed for aggregating millions of rows. Copying the data into an analytical system solves the performance problem and creates an operational one: two copies gradually drift apart unless a synchronization pipeline is maintained.

Databricks' answer is to remove the copy rather than the engine. Lakehouse//RT now reads Lakebase's Postgres storage directly, so analytical queries run against the same committed data the application is writing, without routing traffic through the transactional database and without waiting for a replication interval. The post explains the storage architecture that makes this possible, then quantifies the result with a TPC-H-derived benchmark.

## Key points

- **Direct reads, no pipeline.** Lakehouse//RT queries Lakebase's storage directly, so there is no CDC job, no out-of-band copy, and no added load on the database the application depends on. Analysts see committed data at the moment it is written.
- **Versioned storage instead of replication.** The Lakebase architecture keeps no durable state in the Postgres compute tier; storage is versioned by LSN (log sequence number), and two storage tiers — object storage for scan bandwidth and pageservers for recent commits — serve different read patterns.
- **Measured speedups over a full benchmark suite.** On a TPC-H-derived workload, Lakehouse//RT was 18.5x faster than Postgres across the full suite and up to 144x faster on complex joins and aggregations, while returning the same consistent snapshot.

## Details

The traditional replication path has well-known failure modes, and the post uses them to motivate the design. Postgres records every change in its write-ahead log. A CDC pipeline creates a logical replication slot, decodes the WAL into row-level changes, ships them to an analytical system, and applies them to a second copy of each table. The slot tracks how far the pipeline has consumed; every unconfirmed WAL segment must be retained, so a stalled or slow pipeline accumulates data on the primary. Storage fills, and eventually the production database can stop accepting writes to protect itself. Configuring a cap such as `max_slot_wal_keep_size` trades one failure for another: the slot becomes invalid, and the copy must be rebuilt from scratch.

The copy also brings its own governance overhead. Logical replication does not carry DDL statements, so schema changes in the source must be propagated by the pipeline or handled manually. Tables without a primary key need explicit configuration (for example `REPLICA IDENTITY`) before inserts, updates, and deletes can be replicated, and tables are typically opted in one at a time. Because the replica sits outside the access controls applied to the source system, permissions have to be rebuilt on the analytical side.

Architecturally, Lakebase decouples compute from storage. The Postgres compute layer holds no durable state of its own; storage is versioned using LSNs, which means an analytical engine can read a consistent point-in-time view without inserting a read against the same operating tier that serves transactions. Recent commits live in pageservers, while the bulk of historical data sits in object storage, giving the analytical engine both freshness and scan throughput. Lakehouse//RT combines both tiers when it executes a query, so the snapshot it returns matches what Postgres would return for the equivalent statement — a correctness property that matters more than the headline speedup for workloads where the numbers have to be reconciled.

## References

- [Running real-time analytics directly on Postgres storage](https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage)
