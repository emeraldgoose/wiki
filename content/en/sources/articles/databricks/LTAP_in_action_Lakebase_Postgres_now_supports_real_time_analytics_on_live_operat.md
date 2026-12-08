---
title: "LTAP in action: Lakebase Postgres now supports real-time analytics on live operational data"
description: "Databricks' Lake Transactional/Analytical Processing (LTAP) architecture: Lakehouse//RT queries Lakebase Postgres storage directly — 18x average, 100x+ complex-query speedups over in-Postgres analytics on TPC-H SF=10, zero pipeline, MVCC-consistent live reads, and 60% TCO reduction."
tags: [source, article, huggingface, databricks, data-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data"
blog: databricks
published_date: 2026-12-07
---

# LTAP in action: Lakebase Postgres now supports real-time analytics on live operational data

**Source**: [Databricks Blog](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)

## Overview

Organizations want real-time analytics on live transactional data without sacrificing consistency, freshness, or application performance. Historically, this required overly complex, expensive systems. The Lake Transactional/Analytical Processing (LTAP) architecture, powered by Lakebase Postgres and Lakehouse//RT, delivers analytical queries on live operational data over 18x faster on average and over 100x faster for complex queries — without impacting OLTP performance, while reducing TCO by 60%.

The previous pattern had known costs: engineering teams offloaded analytical queries to OLAP systems by copying and transferring data through pipelines — increasing compute costs, adding operational overhead, delaying data availability (~5 minutes or more), and potentially bypassing data governance. The new requirement: subsecond analytical queries on operational data as soon as it's available — for real-time reporting, fraud detection, ad hoc investigation, and agentic AI — with consistent governance so agents operate within guardrails.

The post is explicit about what LTAP is not: this is not HTAP. HTAP promised real-time analytics on live data, but each database attempted to unify transactions and analytics inside a single new engine — those engines lagged mature database features and ecosystems and often ran both workloads on the same hardware, so analytics competed directly against transactions. LTAP builds on the lakehouse instead: operational and analytical data unified on disaggregated storage in the lake, different engines working on one copy, each the best fit for its job and fully isolated.

The released feature: Lakehouse//RT can run analytical queries directly on Lakebase Postgres storage, with fresh, consistent results and no impact on operational workloads — no pipeline to maintain, no second copy to reconcile, no federation layer in the middle.

## Key points

- **The numbers.** 18x average, 100x+ complex-query speedups; 60% TCO reduction.
- **The old pattern's costs.** Pipeline copies raise compute costs and operational overhead, delay data availability ~5 minutes, and can bypass governance.
- **Not HTAP.** LTAP doesn't fuse workloads in one engine; it uses disaggregated lake storage so separate, interchangeable engines each do what they're best at, fully isolated.
- **The feature.** Lakehouse//RT reads Lakebase Postgres storage directly: Postgres provides the metadata for a strongly consistent read (snapshot + cutoff), Lakehouse//RT does the heavy reading from storage — no pipeline, no second copy, no federation layer.
- **The benchmark.** TPC-H-derived, 22 queries at SF=10 (~10 GB): 5.2s on Lakehouse//RT (X-Large, reading Lakebase directly) vs 96.4s inside Postgres (112 CU, its own executor); complex multi-way joins with heavy aggregation over 100x faster in some cases.
- **Freshness and safety.** Reads follow Postgres MVCC — committed data queryable instantly and transactionally consistent; pipelines' failure mode (stalled tailers forcing the primary to hold log data until storage fills) disappears.

## Details

### The mechanism that makes both workloads win

The design point is deliberate compute asymmetry: the benchmark's Lakehouse//RT cluster is larger than the Postgres instance — which is part of the point. LTAP lets massive-parallel-processing analytical compute be applied to operational data, on its own compute that never competes with Postgres. Consistency is preserved through a division of labor: Postgres supplies the metadata (snapshot and cutoff) for a strongly consistent read, and Lakehouse//RT performs the heavy reading from the shared storage — fresh, MVCC-following, transactionally consistent queries on live data without slowing the operational database.

### Why pipelines were the weak link

The post's pipeline critique is operational as well as performance-oriented: a pipeline tails the database log and copies changes into a second system, and if it stalls or falls behind, the primary must hold log data it can't release — pressure builds, storage fills, and in the worst case the production database goes down because of an analytics-side problem. Even a healthy pipeline leaves a second database that can drift from the source and sits outside the governance applied to the source. Direct reads eliminate the entire failure class and put analytical access under the same Unity Catalog permissions, lineage, and audit as the rest of the lakehouse.

### The HTAP contrast as positioning

The explicit not-HTAP framing is the post's strategic argument: HTAP's single-engine fusion lagged mature features and ecosystems and co-located the workloads on shared hardware (analytics competing with transactions). LTAP's disaggregated architecture keeps each engine's maturity and interchangeability — Postgres for transactions, Lakehouse//RT for analytics — with isolation that makes per-workload compute adjustment possible.

## References

- Original post: [Databricks Blog](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)
