---
title: "How Spokeo built real-time Apache Spark observability on Amazon EMR on EC2"
description: "An AWS customer story reconstructing Spark's built-in metrics pipeline on Amazon EMR on EC2 and shipping it to a self-hosted Prometheus buffer with Amazon Managed Grafana, replacing the Ganglia dashboards that EMR 7 dropped."
tags: [source, aws-big-data, emr, spark, observability, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/how-spokeo-built-real-time-apache-spark-observability-on-amazon-emr-on-ec2"
blog: aws-big-data
published_date: 2026-12-09
---

# How Spokeo built real-time Apache Spark observability on Amazon EMR on EC2

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/how-spokeo-built-real-time-apache-spark-observability-on-amazon-emr-on-ec2) · **Published**: 2026-12-08

## Overview

Spokeo runs people-search and background-check workloads at a scale that makes cluster visibility essential: its data pipeline processes billions of records across both ephemeral and long-running Amazon EMR clusters on EC2, producing reports on more than 300 million people. When jobs stall or nodes degrade, engineers need to distinguish a healthy job from a failing one quickly, and they need metric history that survives the cluster's lifetime.

The blocker was structural. Spokeo was upgrading to Amazon EMR 7 because Python 3.7 was reaching end of support, and that upgrade removed the Ganglia-based dashboards many teams relied on. Without Ganglia, no Apache Spark application metrics were available for post-mortem analysis once the cluster terminated. The AWS Data Blog describes how Spokeo rebuilt that observability using Spark's built-in metrics system, forwarding application-level measurements to a Prometheus instance and rendering them in Amazon Managed Grafana.

## Key points

- **Reuse Spark's metrics system instead of instrumenting the jobs.** The design exports Spark's native counters — executor memory, task durations, stage progress — through Spark's GraphiteSink, which avoids adding application-side instrumentation.
- **Bridge Graphite to a Prometheus-native store.** Telegraf agents on each EMR node scrape the Graphite metrics and remote-write them to Prometheus, with additional JMX metrics for EC2 and YARN collected through the same agent.
- **A single pane of glass across four layers.** Amazon Managed Grafana dashboards combine OS, JVM, YARN, and Spark application metrics, so an `applicationId` lookup opens the full lifecycle of a job.
- **History outlives cluster termination.** Metrics persist in Prometheus beyond the cluster's lifetime, which directly addresses the loss of Spark UI history under log rolling on long-running applications.

## Details

The design assumes an Amazon EC2–hosted EMR cluster and a self-managed Prometheus (or Amazon Managed Service for Prometheus) plus Grafana. A bootstrap action installs Prometheus and Telegraf on every node, so monitoring scales automatically as task nodes join. A second bootstrap installs the metrics emitter wiring.

Spark is configured to emit metrics by setting `spark-metrics-properties` in the EMR cluster configuration. The reference configuration points GraphiteSink at `localhost:2003`, sets an emission period of 10 seconds, prefixes metrics with `spark`, and selects JVM sources for driver and executor. Telegraf then scrapes the local Graphite endpoint and forwards the data to Prometheus; the same agent also gathers JMX metrics covering EC2 instance and YARN cluster health.

The remaining work is mostly plumbing: create a Grafana workspace with IAM Identity Center authentication, add Prometheus as a data source (securing it with SigV4 API key or IAM credentials), and import four dashboard views — the EMR cluster overview, per-instance detail for disk and network drill-down, Spark application metrics filterable by `applicationId`, and YARN queue metrics for container allocation and pending applications. Validation is scripted end to end: SSH to the primary node, confirm Telegraf is receiving Spark's Graphite stream (seeking `spark_` samples on port 9273), query Prometheus's `/api/v1/targets` endpoint for agent health, submit a smoke-test Spark job, then verify metrics such as `spark_executor_memoryUsed_MB` and the Grafana application view.

Two operational properties make this repeatable: no proprietary agents (everything rides on open-source Prometheus tooling) and no application changes — the instrumentation difference is entirely a cluster configuration and bootstrap script. Long-running jobs also stop losing history: because metrics go to Prometheus rather than only the Spark UI, historical comparison stays available after the cluster is terminated.
