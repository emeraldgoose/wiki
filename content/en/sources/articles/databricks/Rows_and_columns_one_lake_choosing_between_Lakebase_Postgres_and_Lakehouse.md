---
title: "Rows and columns: one lake, choosing between Lakebase Postgres and Lakehouse"
description: "A decision guide for choosing between Lakebase Postgres for row-level transactions and Lakehouse for analytical scans, on a shared governed copy of data."
tags: [source, databricks, data-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/rows-and-columns-one-lake-choosing-between-lakebase-postgres-and-lakehouse"
blog: databricks
published_date: 2026-12-11
---

# Rows and columns: one lake, choosing between Lakebase Postgres and Lakehouse

**Source**: [databricks](https://www.databricks.com/blog/rows-and-columns-one-lake-choosing-between-lakebase-postgres-and-lakehouse)
**Date**: 2026-12-10

## Overview

The post starts from an architecture pattern that is more common than it should be: an operational database, a real-time dashboard engine, and a cloud warehouse, each holding its own copy of the same business data. In the e-commerce example, orders flow from the product and order system into a warehouse for weekly revenue reporting and into a separate analytics engine for live operational dashboards. A change-data-capture pipeline keeps the warehouse current, another feeds fraud detection, and each copy carries its own governance model and its own staleness window. When one of the intermediate pipelines fails, fraud models score against stale data, finance and product teams disagree, and nobody notices a schema drift until someone debugs it in the morning.

Databricks' argument is not that one engine should do everything. The problem is the copies. The company builds two purpose-specific engines instead: Lakebase Postgres, a fully managed, serverless Postgres database for transactional workloads, and Lakehouse, its serverless data lakehouse for analytical workloads. Both sit on the same governed copy of data in Unity Catalog, and the LTAP (Lake Transactional/Analytical Processing) architecture lets the two read and write one underlying Parquet-backed representation.

## Key points

- **Row-oriented versus column-oriented work.** OLTP workloads — inserting an order, decrementing inventory, looking up an address — need per-row storage that keeps a record's columns together on disk. Analytical workloads — revenue by region for a quarter, aggregating millions of rows — scan a subset of columns and do better with columnar storage that skips the rest. Neither layout is wrong; the two workload shapes are different.
- **Choose by the shape of the workload, not by the label.** If the workload performs single-row reads and writes by primary key, Lakebase fits: application backends, systems of record, AI agent state (conversation history, context retrieval, resolution summaries), feature serving, and session or configuration management.
- **Analytics belongs on Lakehouse.** Full ANSI SQL on Delta and Iceberg, powered by Photon, covers enterprise BI, ad hoc exploration, ETL and data modeling, and ML feature engineering. When queries require sub-second latency or thousands of concurrent users — embedded customer dashboards, operational monitoring, log search — the Lakehouse//RT mode is the relevant option.
- **Common usage is a mix, not a choice.** Most organizations run both engines: applications write transactions to Lakebase while an operations team analyzes the same events in Lakehouse. Because both engines share one governed copy, running both does not add another pipeline, another copy, or another security model.

## Details

Lakebase is a fully managed, serverless Postgres implementation inside Databricks. It handles transactional reads and writes at single-digit-millisecond latency, which keeps it suitable for application code paths where latency is part of the user experience. The storage design matters for the analytics story: Lakebase separates compute from storage, placing storage on the lake, and transcodes transactions as they happen into the columnar Parquet layout that open table formats such as Delta and Iceberg read. That is the mechanism behind the LTAP (Lake Transactional/Analytical Processing) architecture described in the post — data and metadata live in Unity Catalog, while transactions and snapshots are written directly in Parquet.

On the other side, Lakehouse is serverless and runs full ANSI SQL over Delta and Iceberg tables with Photon. Beyond general reporting, the Lakehouse//RT variant is built specifically for real-time analytical reads: it reads the same live storage and can join it against historical lakehouse data in a single query, governed by the same Unity Catalog permissions, lineage, and audit. The advertised consistency guarantee is a snapshot equivalent to what Postgres would return, taken at the moment of the read.

The performance claims are concrete. In a TPC-H-derived benchmark, Lakehouse//RT queries over Lakebase data ran more than 18 times faster on average than the same queries in Postgres, and the post reports roughly a 60% lower total cost of ownership compared with an equivalent medallion-style pipeline. The trade-off — one must provision analytical compute separately — is presented as preferable to maintaining a synchronization pipeline.

## Choosing in practice

The post gives a short decision procedure. Start from what the application does, not from the engine name. If the workload performs point reads and writes with consistency guarantees, pick Lakebase. If it scans and aggregates many rows, pick Lakehouse; add Lakehouse//RT when latency requirements demand it, and keep Lakehouse//RT and Lakebase separate as devices rather than alternatives. The FAQ also corrects a recurring misconception: "serving data fast" means different things for transactional and analytical workloads, so speed of serving alone does not imply a particular engine.

## References

- [Rows and columns: one lake, choosing between Lakebase Postgres and Lakehouse](https://www.databricks.com/blog/rows-and-columns-one-lake-choosing-between-lakebase-postgres-and-lakehouse)
