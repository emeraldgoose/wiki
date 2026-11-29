---
title: "Introducing Amazon EMR Serverless Flex: Run non-urgent Spark jobs at a discount"
description: "Amazon EMR Serverless Flex runs non-urgent Spark workloads on discounted spare capacity"
tags: [source, aws-big-data, data-engineering, aws, spark, emr, big-data, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount"
blog: aws-big-data
published_date: "2026-11-29"
---

# Introducing Amazon EMR Serverless Flex: Run non-urgent Spark jobs at a discount

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount) · **Published**: 2026-11-19

## Overview

With Amazon EMR Serverless, you can run Apache Spark applications without provisioning or managing clusters. You submit jobs, EMR Serverless allocates the compute, scales it during execution, and releases it when the job finishes. There are no clusters to tune and no idle capacity to pay for. Since launch, customers have used EMR Serverless to run production extract, transform, and load (ETL) pipelines, machine learning (ML) feature engineering, and large-scale data transformations, replacing Spark clusters that required dedicated engineering effort to operate.

Customers also have workloads that aren't time-sensitive. On EMR on EC2 or self-managed Spark clusters on EC2, teams use Amazon Elastic Compute Cloud (Amazon EC2) Spot Instances to run these workloads on spare compute capacity at a discount. EMR Serverless Flex brings that same spare-capacity economics to the serverless model: non-urgent Spark jobs run at a discount, trading some latency for cost.

## Running Spark on Spare Capacity Today (the manual way)

Before Flex, teams achieved discounted Spark by manually engineering resilience into Spot-based clusters:

- **Instance fleets with Spot allocation strategies** (capacity-optimized) that spread capacity requests across instance types and Availability Zones.
- **Graceful decommissioning** that gives Spark time to migrate shuffle data and finish running tasks when a Spot Instance receives a 2-minute termination notice.
- **Spark resilience enhancements** (decommission-aware task scheduling, exclusion of decommissioning nodes, and shuffle block tracking) that help Spark recover from node loss without getting stuck on fetch failures.
- **Instance fleet diversification**: Select the right mix of instance types across instance variants (m5, m5a, m5d, r5, r5a, r5d) that meet vCPU and memory requirements. Use the Spot Instance Advisor to target types with low interruption rates.
- **Multi-AZ placement**: Launch clusters targeting multiple Availability Zones to tap into the capacity in the entire AWS Region.
- **Driver protection with YARN node labels**: Configure YARN node labels to pin the Spark driver to On-Demand core nodes, keeping it off Spot task nodes. If the driver lands on a Spot Instance and that instance is reclaimed, the job dies.

## Why Flex Matters for Your Spark Platform

EMR Serverless Flex absorbs the operational engineering above into the managed service:

- **Discounted execution for non-urgent jobs**: Nightly aggregations, backfills, and large batch transformations can tolerate variable latency and pay less
- **No cluster engineering**: The Spot-resilience machinery (allocation strategies, graceful decommissioning, shuffle recovery) is handled by the service
- **Same serverless ergonomics**: Jobs are still submitted to EMR Serverless; Flex changes the cost profile, not the workflow

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount](https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount)