---
title: "Amazon’s central data team lowers Redshift costs and improves SLAs with RG"
description: "Amazon's BDT-Content team migrated 14 production Redshift clusters (370+ RA3 nodes) to Graviton-based RG via Elastic Resize with zero query changes — 30% fewer nodes ran transform jobs ~33% faster, Spectrum scan charges disappeared, and savings reached $1.3M."
tags: [source, article, huggingface, aws, data-engineering, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/amazons-central-data-team-lowers-redshift-costs-improves-slas-with-rg"
blog: aws-big-data
published_date: 2026-12-07
---

# Amazon’s central data team lowers Redshift costs and improves SLAs with RG

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/amazons-central-data-team-lowers-redshift-costs-improves-slas-with-rg)

## Overview

The Business Data Technologies (BDT) Content team at Amazon runs one of the largest Amazon Redshift deployments at Amazon: 14 production clusters with more than 370 nodes, running thousands of transform, load, and extract jobs daily for downstream teams. Between August and September 2026, the team upgraded all 14 production clusters from RA3 to the new Graviton-based RG instances. Because RG has full feature parity with RA3, no query changes were needed, and using Elastic Resize kept every cluster endpoint the same.

The measured outcomes: in a 30-day test, an RG cluster with 30% fewer nodes ran most data transformation jobs about 33% faster than the same setup on RA3. Because RG runs data lake queries on the cluster's own compute, the team also eliminated its separate Amazon Redshift Spectrum scan charges. Based on the team's specific configuration and usage patterns, the savings reached $1.3M on Redshift costs.

The fleet's scale explains why the upgrade mattered: before the move, the data warehouse ran on 374 nodes of ra3.16xlarge across 14 clusters, spanning thousands of tables and several petabytes of Redshift Managed Storage, feeding thousands of internal consumers (QuickSight, SQL workbench, other teams' clusters via data sharing and Spectrum, Athena and EMR, SageMaker AI) through a cataloged data lake with dependency-aware job scheduling.

## Key points

- **The fleet.** 14 production clusters, 374 ra3.16xlarge nodes, thousands of tables, several PB of managed storage; thousands of consumers via QuickSight, data sharing, Spectrum, Athena/EMR, SageMaker.
- **The upgrade.** All 14 clusters RA3→RG via Elastic Resize — full feature parity, no query changes, endpoints unchanged.
- **Pilot design.** Two production clusters with identical workload; one moved to RG, one kept on RA3; 50 ra3.16xlarge → 35 rg.12xlarge (−30% nodes and vCPUs); 30 days, 354 recurring transform jobs, ~30,000 queries/day compared run by run.
- **Results.** 30% fewer nodes ran most transform jobs ~33% faster; Spectrum per-terabyte scan charges eliminated (data lake queries run on cluster compute); $1.3M savings.
- **Why RG.** Same 48 vCPUs per node at ~30% lower cost (us-east-1: ~$9.13/hr rg.12xlarge vs ~$13.04/hr ra3.16xlarge); no separate Spectrum fee.

## Details

### The two goals and how RG met them

The team's constraints framed the choice: growing workloads and SLAs required more performance headroom without adding nodes and cost, and data lake costs (billed per terabyte scanned by Spectrum on RA3, on top of node costs) had to become predictable. RG answered both: Graviton nodes deliver better performance per node (the pilot showed +33% job speed with 30% fewer nodes), and running external S3 queries on the cluster's own compute removed the variable Spectrum charge entirely — converting the lake-query bill into node cost.

### The side-by-side pilot as evidence design

Rather than trusting benchmarks, the team ran a controlled comparison on production: two clusters with the same data, the same queries, the same traffic, differing only in node type. The pilot's workload profile makes the result robust — 354 distinct recurring jobs covering every statement type (COPY, INSERT, UPDATE, DELETE, CTAS, UNLOAD, SELECT, VACUUM, ANALYZE), runtimes from ~1 minute to nearly 3 hours, 500+ queries/day reading the lake via data sharing and Spectrum, 600–700 billion rows written daily, ~11 TB/day read from the lake, ~2 PB across ~2,000 tables. A +33% speedup on this mix, at 30% fewer nodes, is a fleet-level finding rather than a benchmark artifact.

### Upgrade mechanics

The cutover used Elastic Resize, which preserves cluster endpoints — so downstream consumers needed no reconfiguration, and the full-RA3-feature-parity claim (Concurrency Scaling, data sharing, external schemas, snapshots, encryption) meant the pipeline needed no changes from ingestion to reporting. The operational lesson the post emphasizes: the one-for-one node mapping (48 vCPUs on both ra3.16xlarge and rg.12xlarge) makes capacity planning for the migration a vCPU-count exercise.

## References

- Original post: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/amazons-central-data-team-lowers-redshift-costs-improves-slas-with-rg)
