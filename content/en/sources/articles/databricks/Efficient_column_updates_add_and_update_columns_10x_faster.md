---
title: "Efficient column updates: add and update columns 10x faster"
description: "Databricks' Efficient Column Updates (Beta): filling in a new column writes only the new values to sidecar files next to each data file (stitched at read-time), leaving existing files alone — on a 50 GB / 6M-row / 1,000-column table, adding and filling a column takes 88 seconds vs 15 minutes (10x), with unchanged SQL (ALTER TABLE + UPDATE) and one governed copy of the data; Iceberg spec support in progress."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster"
blog: databricks
published_date: 2026-12-06
---

# Efficient column updates: add and update columns 10x faster

**Source**: [databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster](https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster) · **Published**: 2026-12-03

## Overview

Every new feature, label, or embedding requires populating or backfilling tables — slowing teams and costing money. Automated research scales the problem by orders of magnitude: a researcher might try a few new features a week; an agent that proposes a feature, adds it, trains, and checks the result can try that many in an hour, and every attempt triggers another full rewrite. Efficient Column Updates (Beta) is the release solving this: when you add a column and fill it in, Databricks writes only the new values — on a 50 GB table with 1,000 columns, adding and filling a column took 88 seconds instead of 15 minutes (10x faster).

The problem is copy-on-write: open table formats required data files to store all columns together, so filling the new column rewrites every file in full (images, text, old embeddings and all). Three implications: rewriting data that didn't change (adding one column to a thousand-column table costs about as much as rewriting all thousand), automated research becoming impractical/expensive (every try rewrites the whole table — the agent spends its time and compute on rewrites instead of experiments), and brittle workarounds (side tables or separate systems, each another thing to keep in sync and secure).

The mechanism: filling in a column saves the new values in a sidecar file next to each existing data file and leaves the existing files alone — query results unchanged because the engine stitches the two files together at read-time. Benefits: fast updates (only the new values written — a small change stays a small job regardless of table size), familiar SQL (ALTER TABLE + UPDATE, with a standard-update fallback when the fast path can't apply), one copy of the data (experiments on the same Unity Catalog managed table the rest of the work reads — unified governance and consistent guardrails). The example: a CTR-model team's researcher testing a user's 30-day click rate — enable the preview, set one table property, ALTER TABLE ... ADD COLUMN, UPDATE to fill, train with it. Requirements: Unity Catalog managed Delta tables on DBR 19+ with catalog commits, row tracking, deletion vectors, and column mapping in id mode set at creation; Iceberg support coming soon (working with the open-source community to add it to the Apache Iceberg spec); off-switch via table property + REORG TABLE ... APPLY (PURGE).

## Key points

- **The problem.** Copy-on-write makes every column backfill a full-table rewrite — impractical for automated research where agents try many features per hour.
- **The mechanism.** New values in per-file sidecar files, stitched at read-time — existing files untouched, query results unchanged, standard-update fallback.
- **The benchmark.** 50 GB / 6M rows / 1,000 columns: 15 minutes → 88 seconds (10x).
- **The governance claim.** Experiments happen on the same Unity Catalog managed table — one copy, unified governance, no side-table sync.
- **The availability.** Beta on DBR 19+ managed Delta (requires catalog commits, row tracking, deletion vectors, id-mode column mapping at creation); Iceberg spec contribution in progress.

## Details

### Why the agent-driven research framing is the cost argument

The 10x benchmark is the headline, but the structural claim is that experiment cost becomes *constant in table size* — which changes what's affordable for agentic iteration: an agent proposing-adding-training-checking features no longer pays a full-table rewrite per idea, so the number of ideas tried per hour stops being bounded by the table's width. The same reasoning as the OpenAlex/Lakebase posts about agentic data workloads: the workload pattern changed (many small writes from agents), and the storage format needs to match it.

### Why sidecar files instead of schema-on-read tricks

The design keeps one physical table with unchanged query semantics (the engine stitches sidecars at read-time) rather than pushing users to side tables or separate feature stores — the "one copy of your data" benefit being the governance argument: Unity Catalog permissions, lineage, and audit apply to the experimental columns exactly as to the base table, which the workarounds (side tables, separate systems) each break in their own way.

## References

- Source: [databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster](https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster)