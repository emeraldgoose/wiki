---
title: "Amazon S3 Tables as a cold tier for Amazon OpenSearch Service"
description: "Catalog publishing lets OpenSearch Service copy aged log indices into Apache Iceberg tables in S3 Tables — one day of 417M records publishes in about a minute, DuckDB answers structured questions over 30 days of logs (12.5B records, 737 GB Parquet) in roughly 10 seconds, and strict_mapping guardrails keep the shared schema safe."
tags: [source, aws-big-data, opensearch, s3-tables, iceberg, log-analytics, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/amazon-s3-tables-as-a-cold-tier-for-amazon-opensearch-service"
blog: aws-big-data
published_date: 2027-01-02
---

# Amazon S3 Tables as a cold tier for Amazon OpenSearch Service

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/amazon-s3-tables-as-a-cold-tier-for-amazon-opensearch-service)
**Published**: 2026-12-30

## Overview

Log data has a short hot life and a long cold one. Teams search the last few days constantly; the months after that are rarely touched but must be kept for audits, long-range trends, and the incident that reaches back further than expected. Keeping those months on a search cluster means paying for mostly idle compute, and exporting them means building a pipeline that re-reads every document. With catalog publishing, Amazon OpenSearch Service now publishes indices from optimized-engine domains directly into Apache Iceberg tables in Amazon S3 Tables, in your account.

The mechanism is cheap because the work is already done: the optimized engine stores each index as Apache Parquet, so a publish copies files rather than re-encoding data. An existing ISM policy can move each backing index of a data stream into an S3 table once it ages and remove it when retention ends. The domain keeps recent data searchable; the aged data is queried with your own engines — DuckDB, Spark on EMR Serverless, or any Iceberg v3-compatible engine — and the S3 table is the cold tier. The optimized engine itself is a log-analytics engine mode that stores everything in Parquet and additionally writes search-configured fields to a Lucene inverted index, running analytics on the vectorized Apache DataFusion engine and handing search predicates to Lucene within the same query.

## Key points

- Two independent paths: the write path ingests logs into a data stream and ISM publishes each aged backing index into an Iceberg table (then deletes it from the domain, only after the table commit succeeds); the read path attaches query engines directly to the S3 Tables catalog over Iceberg REST with their own IAM roles — no OpenSearch component involved.
- The first catalog-publishing enablement in a Region creates an `opensearch` table bucket in your account, and each domain publishes into its own namespace there.
- OpenSearch mappings map to Iceberg schemas per type (keyword/text to string, date_nanos to timestamp_ns, objects to structs, flat_object to map of string to string, and so on), with object fields keeping their dotted names in SQL and reserved provenance columns added by the catalog (index_name, _index_uuid, _shard_id, _start_time, _end_time).
- Schema evolution merges by field name: new fields add columns, widenings are accepted, conflicting type changes are refused. index.catalog.strict_mapping moves that check to mapping-update time (explicit PUT _mapping and dynamic bulk updates), failing with a 400 that names the field; bound indices must be append-only and share one recorded time field.
- A publish records per-file and per-column statistics from the Parquet footer without rescanning, lifting Iceberg's default 100-column statistics limit so any mapped field can prune; index.catalog.timestamp_epoch narrows time ranges.
- In the post's two-tier ISM policy, each generation stays hot for 10 days, is published and deleted from the domain at day 10, and is removed from the table at day 30.

## Details

- Measured publish performance: one day of logs (one index, 3 primary shards, about 53 GB of primary store, 417 million records) published in 55-62 seconds; row counts, file counts, and bytes matched the source exactly.
- The 30-day stress test accumulated 12.5 billion records — 737 GB of Parquet in 1,438 data files — queried with DuckDB 2.0 on one c7gn.16xlarge (64 vCPU, 128 GiB, 200 Gbit/s) through an interface VPC endpoint, with cold-cache timings including S3 downloads.
- A 10-minute window query read 3 files and 8 of 93 row groups — about 8 million of 12.5 billion records — returning in 0.42 s, thanks to three levels of pruning (manifest-list partition ranges, manifest-entry column statistics, Parquet row-group statistics). Logs written in time order keep row groups to ~10-minute slices; a backfill with scattered timestamps made every row group span the whole day and forced full reads.
- Representative query latencies on 30 days of data: latest 100 rare-term events 1.0 s, days with most checkout errors 9.7 s, events by severity 10.7 s, all events for one trace 19.8 s, regex word-prefix match by severity 77.3 s.
- The same regex count in Spark on EMR Serverless (2,400,995 ERROR events over 10 days, identical to DuckDB) took 73.8 s on 10 pre-initialized 16-vCPU executors.
- Cleanup note: the tables belong to you and outlive the domain — remove indices from the table, drop the empty table, then delete the domain.
- To get started: enable catalog publishing on an optimized-engine domain running OpenSearch 3.9, add index.catalog.table to the data stream's index template, and add publish_to_catalog to its ISM policy.
