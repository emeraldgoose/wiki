---
title: "Introducing the Apache Spark optimization agent for Amazon EMR Serverless and AWS Glue ETL"
description: "A general-availability agent that analyzes Spark job runs and delivers cost and performance optimizations"
tags: [source, aws-big-data, data-engineering, aws, spark, emr, glue, ai-agents, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl"
blog: aws-big-data
published_date: "2026-11-29"
---

# Introducing the Apache Spark optimization agent for Amazon EMR Serverless and AWS Glue ETL

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl) · **Published**: 2026-11-18

## Overview

With Amazon EMR Serverless and AWS Glue ETL, you can run Apache Spark applications without provisioning or managing clusters. You submit jobs, the service allocates the compute, scales it during execution, and releases it when the job finishes. Both services deliver a balanced performance profile by default. However, because of different datasets and transformations, customers who want to push further on cost or performance still need to tune Spark settings. Investigating why a specific job is slow or expensive often requires deep Spark expertise: analyzing Spark History Server timelines, shuffle behavior, and memory profiles.

The Apache Spark optimization agent for Amazon EMR Serverless and AWS Glue ETL is now generally available. The agent analyzes completed Spark job runs and delivers optimizations, replacing manual Spark forensics with an automated analysis workflow.

## What the Agent Does

- **Single job-run analysis**: The agent examines one completed run and identifies common sources of inefficiency: data skew, memory pressure, excessive shuffle and disk spill, undersized or oversized workers, suboptimal join strategies, and more.
- **Baseline comparison**: When a job that used to meet its targets starts running longer or costing more, compare it against a run that performed well. Provide the current run and the earlier baseline, and the agent compares them to isolate the regression.

## How the Agent Works

- **Plain-language intent**: State your intent — performance or cost — for a completed job run.
- **MCP transport**: Your MCP client or the AWS console sends the job run to the remote MCP server.
- **Telemetry collection**: The agent reads the run's Spark History Server telemetry, configuration, logs, and cost through existing APIs, over TLS-encrypted connections, and uses them for feature extraction and context building.
- **Recommendation engine**: A recommendation engine combines rule-based investigations, intent-based deterministic models, and a knowledge base to find the bottleneck and determine the fix.

## Why This Matters

- **Spark expertise on tap**: Skew, spill, and shuffle diagnostics no longer require a Spark specialist
- **Regression hunting**: Baseline comparison turns "why is this slower now?" into a systematic check
- **Serverless-native tooling**: Works with EMR Serverless and AWS Glue ETL job runs through MCP
- **Structured recommendations**: Rule-based checks, deterministic models, and a knowledge base produce actionable fixes

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl](https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl)