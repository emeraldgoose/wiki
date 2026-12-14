---
title: "Placer.ai goes real-time with Databricks"
description: "Placer.ai replaced Spark jobs, a cloud data warehouse and DuckDB with one governed serving layer on Lakehouse//RT and Unity Catalog — cutting p50 latency 5–6× while weekly serving cost fell 8%."
tags: [source, databricks, lakehouse, sql, data-warehouse, en]
locale: en
source_url: "https://www.databricks.com/blog/placerai-goes-real-time-databricks"
blog: databricks
published_date: 2026-12-15
---

# Placer.ai goes real-time with Databricks

**Source**: [databricks](https://www.databricks.com/blog/placerai-goes-real-time-databricks) · **Published**: 2026-12-13

## Overview

Placer.ai builds location intelligence for retailers, commercial real estate firms and local governments, and its product answers questions about how people move and spend. For years that intelligence was served from several systems sitting beside the lakehouse: an embedded Spark cluster, a cloud data warehouse, a managed key-value store, and tools such as ClickHouse and DuckDB. Each one held its own copy of the data, its own copy of the same business logic, and its own protection model — every consumer received the same metrics through a different implementation, and every change had to be kept in sync by hand.

The team consolidated those serving layers on Lakehouse//RT, the real-time data warehouse powered by Databricks' Reyden engine, reading directly from governed Unity Catalog tables. Because the engine speaks the same Spark SQL and reads the same catalog, there was no data migration and no new query language to learn. Each Spark job was rewritten as a single SQL statement, checked against the old Spark code on the same data, and then switched over; Spark stayed available as an automatic fallback, which in a two-week window carried about 0.7% of requests. The first workload reached production ten days after the first test, and roughly thirteen workloads had moved within five weeks.

The measured effect is the first thing to note. Median latency for foot-traffic audience metrics fell from 18.3 seconds to 3.2 seconds, visitor demographics from 14.7 to 2.4 seconds, and spend queries from 8.7 to 1.9 seconds. Under a stress test, the warehouse handled 500 concurrent queries with a median under 500 ms and up to 1,500 concurrent queries at a 1.5-second median. On the cost side, Spark compute per week dropped 42%, total weekly serving compute — Lakehouse//RT included — fell 8% while request volume grew about 7%, and the heaviest single request type took a benchmark from 40 seconds to 4.9 seconds with roughly 260× less compute.

## Key points

- One governed copy replaces four serving stacks: online analytics from the data platform team, embedded customer dashboards, the natural-language data agent, and the customer-facing tooling around it now all read Unity Catalog tables.
- The migration was a rewrite of accessing logic, not a move of data: Spark jobs became SQL statements validated against the previous engine, with Spark retained as a safety net.
- The managed key-value store dropped out of the data agent's main request path, removing nightly copy jobs and the backend-service logic that had impersonated a database.
- Pre-computed wide tables gave way to on-the-fly computation; a new metric is now a list of SQL rather than a rebuild pipeline.
- Replacing the prior cloud data warehouse, classic SQL warehouses and a DuckDB fleet removed a second copy of the data, export-style ETL, index maintenance, and a set of hand-built runtime services.
- Practical guidance from the team: benchmark with the production query shapes, let another team independently reproduce results, compare against the old engine before each cutover, and consolidate ownership of platform and data model together.

## Details

Use case 1 shows the shape of the migration. The product previously served its analytics from Spark jobs that materialized the intermediate results the serving layer needed. Rewriting those jobs as SQL on Lakehouse//RT let the engine compute the same intermediate results on demand, while a comparison harness validated each statement against the legacy Spark implementation on identical data. Spark remained registered as a fallback, so the team could switch over progressively instead of accepting a risky cutover.

Use cases 2 and 3 moved the remaining copies out of the request path. Hot reads that the data agent had served through precomputed copies in a managed key-value store now bind to the catalog tables directly; the key-value store remains in the estate for other workloads, but nightly refresh jobs no longer sit between the question and its answer. In the same way, pre-built wide tables — which forced a rebuild whenever a metric changed — were replaced by SQL logic published in Unity Catalog and evaluated live, so "a new metric is just new SQL" rather than a new synchronization job.

Use case 4 is the consolidation argument. Embedded customer dashboards and production analytics had each been assigned their own large SQL warehouse; they were merged onto one Lakehouse//RT warehouse that now carries the full mixed load. Dashboard and search lookups return below a 0.3-second median while the data agent's heavier analytical queries run on the same cluster, which is why concurrency is the headline number: the engine, not backend services, now handles skew, parallelism and concurrency.

Use case 5 retires the external warehouse layer. Online analytics previously read an exported, re-modelled copy in a major cloud data warehouse, alongside classic SQL warehouses and a fleet of DuckDB instances reading one pre-joined wide table with manually built indexes. Those access paths now query Unity Catalog tables on Lakehouse//RT, which removes the second copy, the export ETL, the index-maintenance work, and the DuckDB fleet, while consolidating permissions, lineage and auditing in the same catalog.

The operational lessons the authors single out are as much organizational as technical: independent replication of results was what turned one engineer's proof into a decision several teams could act on, and validating each statement against the old engine before switching kept the migration fast without lowering trust. The closing argument is about governance as much as speed: one platform, one owning team and one set of SLAs counted as much as the engine itself.

## References

- Original article: [databricks](https://www.databricks.com/blog/placerai-goes-real-time-databricks)
