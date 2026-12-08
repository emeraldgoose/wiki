---
title: "Compare data sharing consumer configurations with Amazon Redshift Test Drive"
description: "The new datashare mode in Amazon Redshift Test Drive's NodeConfigCompare extends workload replay to data sharing consumers — automatic datashare setup per target, provisioned+serverless mixing, database routing, datashare-aware filtering, external schema support — validating sizing choices against real audit-log queries."
tags: [source, article, huggingface, aws, data-engineering, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/compare-data-sharing-consumer-configurations-with-amazon-redshift-test-drive"
blog: aws-big-data
published_date: 2026-12-07
---

# Compare data sharing consumer configurations with Amazon Redshift Test Drive

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/compare-data-sharing-consumer-configurations-with-amazon-redshift-test-drive)

## Overview

When you use Amazon Redshift data sharing to isolate a workload onto its own consumer warehouse, a natural question follows: did you size the consumer properly to handle the isolated workload? The paper's recommended answer: test against your real workload rather than estimate. Amazon Redshift Test Drive is an open-source tool that replays a warehouse's actual queries against candidate configurations, validating a change (resizing, instance switch) before you commit. Until now, Test Drive replayed only queries against local tables — leaving data sharing queries out of the benchmark. The new datashare mode in NodeConfigCompare closes that gap: it extends replay coverage to data sharing consumers, re-establishing the datashare connection on each candidate before replay, so data sharing queries run as part of the test. Replay is limited to read-only data sharing workloads, validating the consumer configuration without disrupting production.

The tool's operating loop, when DATASHARE_CONFIG.ENABLED is true: extract queries from the consumer's audit logs for a time window; restore the consumer snapshot to multiple target configurations in parallel (provisioned clusters and serverless workgroups); set up the datashare on each target (grant from producer, drop stale references, create a fresh datashare database); replay the consumer's datashare queries against each target; collect performance metrics into comparison views queryable from any target.

## Key points

- **The question.** Is a data sharing consumer sized for its isolated workload? Test with the real workload, don't estimate.
- **The gap closed.** Test Drive replayed only local-table queries; datashare mode extends coverage to data sharing consumers (read-only), with datashare connections re-established per target.
- **The five capabilities.** Automatic datashare setup per target (grant, drop stale references, fresh datashare database, grant to replay user); provisioned + serverless targets in one comparison (e.g., ra3.xlplus two nodes vs 128-RPU workgroup); configurable database routing; datashare-aware query filtering (custom_replay_datashare.yaml); external schema support.
- **Database routing.** Replay queries run on the datashare database; management operations (DDL, statistics, result population) on the management database (MANAGEMENT_DATABASE, default dev) — datashare databases don't support DDL; the producer grant resolves the datashare by name.
- **External schemas.** Preserved in the consumer snapshot, they resolve automatically when the datashare database is recreated with the same name; audit logs record such queries as running on dev, so filter on dev.
- **Walkthrough.** Export consumer parameter group → fresh consumer snapshot → customize config → deploy CloudFormation → run → analyze side-by-side results.

## Details

### Why data sharing replay needed special handling

Two structural differences between data sharing and local-table workloads drove the design. Data lives on the producer: the consumer accesses it through a datashare connection, not local storage — so restoring a consumer snapshot gives schema and local objects but no data path. And the datashare connection doesn't survive snapshot restore: each target must be reconnected, which the tool automates (the four-step setup per target). These are the reasons a naive replay would either fail or silently benchmark the wrong thing.

### The database-routing subtlety

The routing design reflects a Redshift constraint: datashare databases don't support DDL. So the tool separates concerns by connection — replay queries (which need only reads) go to the datashare database where the workload actually runs, while management operations (DDL, statistics collection, result population) go to the management database. The producer-side grant resolves the datashare by name so it works regardless of which database owns it — a robustness detail for teams whose datashares don't live in dev.

### The example decision

The post's worked example frames the tool's purpose concretely: a provisioned producer shares a dataset with a BI-serving consumer, and the question is whether a two-node ra3.xlplus provisioned cluster or a 128-RPU serverless workgroup is the better fit. The same audit-log-derived workload is replayed against both in parallel, and the side-by-side metrics answer the sizing question with evidence instead of estimation.

## References

- Original post: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/compare-data-sharing-consumer-configurations-with-amazon-redshift-test-drive)
