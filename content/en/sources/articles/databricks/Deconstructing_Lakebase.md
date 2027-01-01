---
title: "Deconstructing Lakebase"
description: "Adapted from a PGConf.EU 2026 talk: Lakebase disaggregates Postgres compute from multi-AZ lake-backed storage (Safekeepers quorum + Pageservers with get_page_at_lsn), makes shared_buffers resizable online via mmap/madvise/mprotect and the DynaTable hash table (23% faster lookups), and uses LTAP so Spark builds Postgres pages in minutes and Lakehouse//RT reads live pages with full MVCC."
tags: [source, databricks, postgres, lakebase, storage, ltap, performance, en]
locale: en
source_url: "https://www.databricks.com/blog/deconstructing-lakebase"
blog: databricks
published_date: 2027-01-02
---

# Deconstructing Lakebase

**Source**: [databricks](https://www.databricks.com/blog/deconstructing-lakebase)
**Published**: 2026-12-28

## Overview

Databricks Lakebase is a fully managed, serverless PostgreSQL database built on disaggregated storage that lives in the data lake — adapted from a PGConf.EU 2026 talk. Separating compute from storage yields sub-second database provisioning, instant zero-copy branching, read replicas without data copies, and compute that autoscales down to zero. It also creates new systems-engineering problems inside Postgres and unlocks new architectures for moving data between Postgres and the lakehouse. The post examines three parts: the Lakebase architecture (built on the Neon architecture now part of Databricks), dynamic shared buffers, and LTAP (Lake Transactional/Analytical Processing).

## Key points

- Disaggregated storage: Postgres compute streams WAL to Safekeepers distributed across three AZs (quorum-durable at two AZ acknowledgments), Pageservers continuously replay WAL to reconstruct base Postgres pages and persist them to object storage as immutable layer files. Transactions become durable at the Safekeeper layer; materialized pages become durable in object storage.
- Read replicas attach to the primary's shared storage: a new reader adds only compute, not storage. Safekeepers stream WAL to both Pageservers and attached read nodes, whose replay only advances the LSN and updates cached pages. Replicas are asynchronous with a consistent point-in-time snapshot.
- Pageservers implement get_page_at_lsn — every read is addressed by page key (x-axis) and LSN (y-axis), structured as an LSM tree whose compaction bounds read-reconstruction cost. Branching is copy-on-write over shared layers from a chosen LSN.
- Compute runs Postgres in isolated microVMs with configurable min/max bounds, autoscaling rapidly and scaling to zero when idle.
- Dynamic shared buffers: stock Postgres sizes shared_buffers once at boot. The community effort (foundational primitives committed for PostgreSQL 19) plus two Databricks patches — shared buffer resizing and the shrinkable DynaTable hash table — let a running instance grow and shrink buffers via mmap/madvise/mprotect behind a static max_shared_buffers ceiling, with zero measured regression (pgbench throughput dipped to 0.94 of baseline only during growth windows).
- DynaTable replaces DynaHash for the buffer lookup: hash elements align 1-to-1 with buffer array slots, using integer indexes instead of C pointers. Lookups drop from 20 ns to 16 ns (23% faster, saving 11 CPU cycles); DynaHash would eat ~50% of memory at 64 GB max_shared_buffers scaled down to 1 GB active.
- LTAP (Lake Transactional/Analytical Processing): because pages live in object storage, Spark executors run a sandboxed Postgres engine to build native heap pages and primary-key indexes offline, then Lakebase atomically swaps them in via ATTACH/DETACH PARTITION — a 1 TB internal benchmark load drops from 8 hours (COPY) to 4 minutes, and a production ~1B-row customer pipeline from >8 hours (JDBC) to 10 minutes with zero impact on live Postgres.
- In the other direction, Lakehouse//RT reads live Postgres pages directly (metadata-only handshake for catalog, statistics, read LSN, and MVCC snapshot) and applies full Postgres MVCC filtering: TPC-H SF10 total time is 3.3x Delta-native execution versus 33x on PostgreSQL itself — 10x faster than querying Postgres directly.

## Details

- Durability comparison caveat: local NVMe writes are fast but single-node; matching Lakebase's multi-AZ durability requires synchronous cross-AZ replication, which reintroduces the same network latency into the commit path — compare systems at equivalent durability levels.
- AZ-failure behavior: Lakebase fails over to a warm Pageserver in a surviving AZ while two Safekeepers maintain write quorum; page layers in object storage are inherently multi-AZ.
- The five-step commit path: client COMMIT, WAL generation, parallel staging to three Safekeepers, quorum persistence (2-of-3 AZ acks return committed), third Safekeeper catches up asynchronously.
- Shrinking shared buffers proceeds in four stages: halt new allocations into the retiring range, drain unpinned buffers, wait for pinned buffers to release naturally, then mprotect-block and madvise(MADV_REMOVE) the physical memory.
- Lossless transcoding of Postgres rows into open columnar formats in object storage is on the roadmap; lossless transcoding into open columnar formats would let analytical engines query Postgres data without ETL.
- Both Databricks patches are developed in the open on pgsql-hackers, targeting PostgreSQL 20 in collaboration with Ashutosh Bapat and Heikki Linnakangas.
