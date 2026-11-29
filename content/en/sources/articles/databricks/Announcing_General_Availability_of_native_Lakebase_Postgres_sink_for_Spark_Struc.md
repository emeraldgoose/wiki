---
title: "Announcing General Availability of native Lakebase Postgres sink for Spark Structured Streaming"
description: "A native Spark Structured Streaming sink that writes computed results directly into Lakebase Postgres"
tags: [source, databricks, data-engineering, spark, streaming, postgres, lakebase, en]
locale: en
source_url: "https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming"
blog: databricks
published_date: "2026-11-29"
---

# Announcing General Availability of native Lakebase Postgres sink for Spark Structured Streaming

**Source**: [databricks](https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-for-spark-structured-streaming) · **Published**: 2026-11-23

## Overview

Low-latency use cases like fraud detection, live personalization, and real-time feature computation need computed results in a serving-ready OLTP store. Lakebase Postgres is Databricks' fully managed, serverless PostgreSQL database offering, with autoscaling, branching, native Unity Catalog integration, and sub 10ms reads. But writing to it from a streaming pipeline has meant building a custom foreach writer and handling batching, retries, and upserts yourself, which is complex to get right and hard to keep performant under load.

The native Lakebase sink for Apache Spark Structured Streaming is now generally available — a connector that writes computed results directly to Lakebase and handles all of that for you. The same connector works in both micro-batch and Real-Time Mode.

## Key Capabilities

- **Single writeStream call**: Stream computed results directly into Lakebase, replacing custom foreach writers.
- **Real-Time Mode integration**: Real-Time Mode and the native Lakebase sink together enable real-time feature computation and ingestion into Lakebase in one streaming pipeline.
- **Proven at scale**: A real-time feature pipeline upserting ~20K EPS for 5 million users into Lakebase at p99 under 500 ms, end-to-end.
- **Ease of use**: No custom sink code; batching, connection reuse, and error handling are built in.
- **Upserts**: Declare an upsertkey and the sink maintains one row per key.
- **Merge strategies for upserts**: Declarative custom merge logic for how non-key columns update on conflict.

## Example: A Real-Time Feature Pipeline for Recommendation Systems

The article walks through a real-time feature pipeline that computes per-user features and continuously upserts them into a Lakebase table, keeping the serving store current for recommendation serving.

## Why This Matters

- **Serving-ready OLTP from streams**: Fraud detection, personalization, and feature computation land directly in a low-latency Postgres store
- **Less glue code**: Batching, retries, connection reuse, and upsert logic move from user code into the connector
- **Declarative merge strategies**: Conflict behavior for non-key columns is configuration, not code
- **One pipeline, both modes**: The same sink serves micro-batch and Real-Time Mode workloads

## Source

- **Original Article**: [https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming](https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming)