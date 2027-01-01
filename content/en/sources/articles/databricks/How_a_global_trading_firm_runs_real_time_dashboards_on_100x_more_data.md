---
title: "How a global trading firm runs real-time dashboards on 100x more data"
description: "A proprietary trading firm replaced a Postgres dashboard and a pre-aggregated Spark cube with Lakehouse//RT on-demand queries over Delta rollup tables, covering 100x more data per click with the same latency and one copy of data for traders and quants."
tags: [source, databricks, real-time, analytics, lakehouse-rt, delta, bi, en]
locale: en
source_url: "https://www.databricks.com/blog/how-global-trading-firm-runs-real-time-dashboards-100x-more-data"
blog: databricks
published_date: 2027-01-02
---

# How a global trading firm runs real-time dashboards on 100x more data

**Source**: [databricks](https://www.databricks.com/blog/how-global-trading-firm-runs-real-time-dashboards-100x-more-data)
**Published**: 2026-12-29

## Overview

For a proprietary trading firm, dashboards are the main way to see, minute by minute, whether its algorithms are performing. This firm trades tens of thousands of products across many markets and venues, and its traders need to go from a high-level view down to a single product within minutes of an event. The dashboards also serve a second audience: quantitative researchers, who want year-long historical aggregations that the original system was never designed for.

The firm first ran a single dashboard on Postgres. It was fast enough, but every new customization added work, and it was hard to scale. After adopting Databricks, the team rebuilt the dashboard as a classic pre-aggregated cube, calculating every metric across every dimension ahead of time for preset time periods. Keeping that cube fresh took a large Spark cluster running almost nonstop, and it still was not fast enough — activity varies widely from product to product, so some instruments trade constantly while others sit idle for weeks yet still need a monthly view. Precomputing every combination could not scale.

## Key Findings

- The team stopped precomputing and switched to calculating results on demand with Lakehouse//RT. Each dashboard click now generates its queries and typically gets answers in under a second.
- A standard warehouse was a poor fit: rendering one dashboard takes several queries for metrics, dimensions, pivots, and drill-downs, and with dozens of users at once those requests backed up behind concurrency limits, while planning overhead added seconds per view.
- ClickHouse was the first alternative the team considered, but as a data engineer put it, it would be a separate tool on top of the data — they would have to move data out of the lake to use it efficiently. Lakehouse//RT runs directly on the data already in Databricks, avoiding the movement and synchronization a separate real-time serving layer would require.
- Most of the engineering effort went into the data layout, not the engine: a pipeline joins and enriches raw data and builds rollups at one-minute, five-minute, and hourly levels into Delta tables, with liquid clustering and file organization managed so scans stay efficient and deletion vectors do not pile up. Lakehouse//RT itself needed no tuning — default settings were enough.
- Traders and quants now share the same summary tables, each group with its own warehouse but only one copy of the data. Because data never leaves the lake for a separate real-time store, there is no intermediate layer that can break.
- Query latency stayed the same while the amount of data processed per click went up 100-fold. Response times are in line with Postgres and an order of magnitude faster than a standard warehouse, and most dashboards stay under a second regardless of data volume.

## Details

- The concurrency economics changed as well. Business intelligence workloads send many small queries at once — all the filters and group-bys that make the UI convenient. On a normal warehouse the firm would have to scale up purely because of the query count; with Lakehouse//RT one warehouse serves all dashboards and concurrent users without bottlenecking the flow.
- Maintenance dropped significantly because the team no longer engineers around latency. Dashboards read the summary tables directly, so data shows up as soon as it lands and traders act on fresher numbers.
- Debugging also got simpler: with no extra pipeline between the raw data and the dashboards, when something looks off the team checks the raw data first and reacts to issues faster.
- Removing the precomputed cube saved the compute that built it, and freed traders and quants from fixed time periods — they can pick any range and add custom metrics without waiting on engineering.
