---
title: "Orchestrate DuckDB analytics pipelines with Amazon MWAA"
description: "Running in-process DuckDB analytics pipelines orchestrated by Apache Airflow on Amazon MWAA"
tags: [source, aws-big-data, data-engineering, aws, airflow, duckdb, orchestration, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa"
blog: aws-big-data
published_date: "2026-11-29"
---

# Orchestrate DuckDB analytics pipelines with Amazon MWAA

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa) · **Published**: 2026-11-18

## Overview

Apache Airflow orchestrates data pipelines ranging from data ingestion and machine learning to SQL-based analytics. Some analytical workloads, such as daily rollups and usage reports, process bounded datasets and can run within the resources of a single worker. For these workloads, deploying a distributed query cluster can add unnecessary infrastructure and operational complexity.

DuckDB is an open source in-process analytical database that runs within an application without requiring a separate database server. Its columnar, vectorized execution engine supports analytical SQL operations, including scans, joins, and aggregations. Combining DuckDB with Amazon MWAA gives bounded analytical workloads real orchestration without a distributed query engine.

## How DuckDB and Amazon MWAA Work Together

The example pipeline — a showback computation for AI inference events — has five stages:

- **Stage 1: Store the source data**: An Amazon S3 bucket stores the Parquet files for inference events, model rates, and application ownership records.
- **Stage 2: Trigger the DAG**: A manual action starts this example DAG. Amazon MWAA orchestrates both tasks, tracks their status, and sends task logs to Amazon CloudWatch Logs. You can configure a schedule for recurring runs.
- **Stage 3: Read, clean, and combine the records**: The transform_and_publish_showback task uses DuckDB to read the Parquet files directly from Amazon S3, deduplicate events, and apply the model rate and ownership record effects.
- **Stage 4: Publish the result**: In the same transform_and_publish_showback task, DuckDB merges the processed records into the costed_invocations Iceberg table in Amazon S3 Tables and commits the update. The task also creates reporting artifacts.
- **Stage 5: Validate published tables**: After publication, the second Airflow task, validate_showback, uses DuckDB to check the row count, confirm that event IDs are unique, and verify the expected allocation states.

## The Apache Airflow DuckDB Provider

The article introduces the Apache Airflow DuckDB provider:

- **Use the built-in DuckDB providers and connection**: Standard Airflow connection management for DuckDB
- **Read Parquet files and remove duplicates**: DuckDB SQL directly against S3-stored Parquet
- **Apply rates and ownership at the event time**: Joins and aggregations in-process

## Requirements

- An Amazon MWAA Provisioned environment running Apache Airflow 3.3.1 with Python 3.12. See Apache Airflow versions on Amazon MWAA for the currently supported versions.

## Why This Matters

- **Right-sized analytics**: Bounded workloads avoid distributed query cluster overhead
- **No separate database server**: DuckDB runs in-process within Airflow workers
- **S3-native SQL**: DuckDB reads Parquet straight from Amazon S3
- **Iceberg write path**: Results merge into S3 Tables Iceberg tables with validation tasks

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa](https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa)