---
title: "A decade of Amazon Redshift at Flutter UKI"
description: "Flutter UKI's ten-year migration from DC1 to Graviton-based RG nodes, benchmarked with replayed production workloads and reversed where results did not hold."
tags: [source, aws-big-data, data-engineering, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/a-decade-of-amazon-redshift-at-flutter-uki"
blog: aws-big-data
published_date: 2026-12-11
---

# A decade of Amazon Redshift at Flutter UKI

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/a-decade-of-amazon-redshift-at-flutter-uki)
**Date**: 2026-12-10

## Overview

Flutter UKI, the United Kingdom and ireland betting and gaming business within Flutter Entertainment, has run production analytics on Amazon Redshift for more than ten years. The interesting part of the story is not the sequence of instance types but the method behind each change. Before moving workloads, the team replayed production queries against the candidate configuration and compared price-performance; when an always-on Serverless workload looked attractive on paper, the replay showed that provisioned RG nodes delivered the same throughput for the spend at four to five times the speed, so the team moved in the other direction.

Two Graviton migrations in 2026 followed the same discipline. On the producer cluster — the busiest in the environment — moving from RA3 to RG reduced total query time by 77 percent and queueing time by 87 percent in production. This post walks through the decisions that produced those numbers, from the initial move to the cloud through the target lakehouse architecture.

## Key points

- **Measured migrations, not defaults.** Each step — DC1, then DC2, then RA3, then RG — was validated with replayed production workloads. The team was explicitly prepared to reverse a decision when the data changed, which is rare in warehouse migrations where instance-family choices are usually treated as irreversible.
- **Two parallel Graviton moves in 2026.** Replayed benchmarks showed an always-on Serverless workload would run 4–5x faster on provisioned RG nodes for the same spend, so Flutter UKI moved it onto RG. On the producer cluster, the RA3-to-RG change cut total query time by 77% and queueing time by 87%.
- **Data sharing instead of ETL.** The estate now connects clusters and Serverless workgroups through projects and data sharing, so consumer teams query federated data rather than receiving nightly extracts.
- **Open table format for the future.** Iceberg, combined with Amazon S3 Tables, became the chosen format for the lakehouse layer, which lets Redshift write tables that other engines can read without a copy step.

## Details

The migration begins around 2014, when the team moved from on-premises Oracle systems. Redshift was selected partly because it was one of the few cloud warehouses that could absorb that workload immediately. The first cluster ran on DC1 nodes. Growth was rapid: the cluster was upsized from 10 to 14 DC1 nodes in the second half of 2016, then to 20 and 28 nodes as datasets were onboarded, reaching 30 TB, 293 active users, roughly 19,000 queries a day, and about 197 daily connections by mid-2017. By the end of 2017 the footprint had grown to 62 TB, 439 users, about 30,000 queries a day, and 312 connections. When AWS introduced the DC2 node family in late 2017, the team moved from DC1 to DC2 for the performance gain.

The workload also pushed the team toward adjacent services. In 2018 they began working with the Amazon Redshift product team on advanced features and adopted Redshift Spectrum to query data in Amazon S3 for extra capacity. A second concern became architecture governance rather than raw speed: decisions needed validation against alternatives, and the team's DataOps practice required technical proof before changing a production cluster. The cluster had grown to 32 DC2 nodes when the 2019-era evaluation of other options began, which is where the RA3 generation enters the timeline.

By 2026 the team had consolidated on two engines: provisioned RG nodes for always-on, latency-sensitive workloads, and Serverless workgroups for spikier analytical demand. The redesign also added an agentic access layer. AI agents now reach Redshift through the Data API and existing drivers under the same IAM and Redshift permissions that govern human users; the Redshift MCP server lets assistants discover clusters, explore schemas, and run read-only SQL, with a human approval step required before any write. Companion guidance in the Agent Toolkit for AWS provides curated Redshift skills for common operational tasks.

The final section of the post describes the target state of the architecture: a lakehouse layer built on Apache Iceberg and Amazon S3 Tables, with Redshift at the center. Data sharing keeps the arrangement simple — teams consume the same tables instead of receiving copies. The post closes with three operating principles that the team says generalize beyond Flutter UKI's situation: benchmark with your own production workloads rather than synthetic ones; separate workloads early so growth in one use case does not degrade another; and treat architecture choices as reversible, revisiting them when pricing, instance generations, or query patterns change the economics.

## References

- [Case study: Flutter UKI's decade on Amazon Redshift](https://aws.amazon.com/blogs/big-data/a-decade-of-amazon-redshift-at-flutter-uki)
