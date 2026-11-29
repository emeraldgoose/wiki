---
title: "How Moonfrog scales analytics and lowers query cost with Amazon Redshift RG instances"
description: "How Moonfrog Labs scaled its Redshift analytics warehouse and reduced query costs with Redshift-optimized instances"
tags: [source, aws-big-data, data-engineering, aws, redshift, analytics, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances"
blog: aws-big-data
published_date: "2026-11-29"
---

# How Moonfrog scales analytics and lowers query cost with Amazon Redshift RG instances

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances) · **Published**: 2026-11-19

## Overview

Moonfrog Labs uses Amazon Redshift to analyze mobile game telemetry. Each session, purchase, and player drop-off generates events that product and analytics teams use to understand game performance. Faster loading and querying help those teams work with fresher data.

Moonfrog runs a single production analytics cluster with roughly 148 TB in Amazon Redshift Managed Storage (RMS) and about 4,000 warehouse tables. It also queries roughly 1,000 external data lake tables. The warehouse supports telemetry ingestion, revenue reporting, marketing attribution, and self-service dashboards for product, data science, analytics, and support teams.

## The Growth Problem

Workload growth was outpacing capacity:

- SELECT queries per day increased 31% from January to July.
- Mean workload management (WLM) queue wait for highest-priority queries rose from 505 milliseconds in May to 940.7 milliseconds in July.
- Concurrency scaling usage nearly doubled over the same period, from 4,453 to 8,516 seconds per day.

## The AWS Stack

- **Amazon Redshift**: The analytics warehouse and integrated data lake engine.
- **Amazon S3**: Stores event files, load staging data, and external data lake tables.
- **AWS Glue Data Catalog**: Stores metadata for external schemas and tables.

## Migration Walkthrough

The article walks through a staged migration to Redshift RG (Redshift-optimized General purpose) instances:

- **Step 2: Validate the target configuration and use elastic resize** — confirm the target configuration fits the workload, then resize
- **Step 3: Verify warehouse and data lake access** — check both warehouse tables and external lake tables after the move
- **Step 4: Review workload management rules** — adjust WLM queues and priority rules
- **Stage 2: Sustain performance as workloads grow** — ongoing tuning as usage continues to rise

## Why This Matters

- **Instance choice matters for cost**: RG instances lowered query cost while sustaining performance
- **Measure before migrating**: The queue-wait and concurrency-scaling metrics justified the change and validated the result
- **Elastic resize as the migration tool**: In-place resizing avoided a parallel-cluster cutover
- **Warehouse plus lake in one engine**: ~4,000 warehouse tables alongside ~1,000 external lake tables in one query surface

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances](https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances)