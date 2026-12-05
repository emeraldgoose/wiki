---
title: "Faster column updates: adding and backfilling a column 10x faster"
description: "Databricks' Efficient Column Updates writes only the values of a new column into sidecar files instead of rewriting every data file, cutting a 50 GB, 1,000-column backfill from 15 minutes to 88 seconds."
tags: [source, databricks, data-engineering, delta-lake, en]
locale: en
source_url: "https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster"
blog: databricks
published_date: 2026-12-06
---

# Faster column updates: adding and backfilling a column 10x faster

**Source**: [Efficient column updates: add and update columns 10x faster](https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster) — Databricks Data + AI Foundations · **Published**: 2026-12-03

## Overview

Feature engineering teams face a structural slowdown that has nothing to do with model quality: every new feature, label or embedding has to be populated or backfilled across a table, and that backfill costs compute proportional to table size. The cost is especially punishing for exploratory work, where an agent or a researcher may propose a column, populate it, train a model, check the result and then discard the idea — each attempt repeating the same expensive rewrite. On wide tables the situation becomes dramatic: adding a column to a table with a thousand columns takes about as long as rewriting all thousand.

The mechanism behind that behavior is copy-on-write. In table formats that store all columns together inside each data file, adding values for a new column means writing every affected file again, including images, text columns and pre-existing embeddings that did not change. Databricks labels this the core problem and is now releasing Efficient Column Updates in Beta as a narrower alternative: when a column is filled in, the new values are written to sidecar files that sit alongside the existing data files, and the existing files remain untouched. Query results are unchanged because the engine stitches the sidecar contents together with the base files at read time.

## Key points

- **Only the new values are written.** A backfill no longer rewrites columns that already existed; the engine keeps the original files intact and stores the newly computed values separately, so a one-column change stays a small job regardless of table width.
- **The benchmark is concrete.** On a 50 GB table with 6 million rows and 1,000 columns, a standard update took 15 minutes; with Efficient Column Updates it took 88 seconds — a 10x improvement.
- **The SQL surface does not need to change.** Columns are still added with `ALTER TABLE ... ADD COLUMN` and filled in with `UPDATE`. If the engine cannot take the fast path for a particular statement, it falls back to a standard update and returns the same result, so existing queries and pipelines keep working.
- **It is designed around governed tables.** The feature targets Unity Catalog-managed Delta tables, so experiments happen on the same governed table the rest of the organization reads — a single copy of data rather than side tables that drift out of sync.

## Details

### Why new columns are expensive today

Traditional table layouts keep the values for all columns inside the same file. Backfilling a new column therefore requires rewriting each existing file from its beginning, including the columns whose values are unchanged. The amount of work is driven by the number of files and the total data volume, not by the number of new values; on a wide table the unchanged payload dominates the job. The article frames this as three separate costs: unnecessary data rewriting, an experiment loop that grows more expensive with every attempt, and brittle workarounds in which teams keep new columns in side tables or copy data into another system — and then maintain yet another synchronization and security surface.

The automation angle sharpens the concern. A researcher might reasonably test a handful of feature ideas per week; an agent that proposes a feature, adds it, trains and evaluates the outcome could cycle through that many in an hour. If every iteration triggers a full table rewrite, the agent spends its compute budget on rewriting rather than on experiments. With Efficient Column Updates, the marginal cost of a column stays roughly constant as the table grows, which changes the economics of automated feature search.

### How the sidecar approach works

When the engine fills a new column, it writes the computed values into small sidecar files placed next to each affected data file and leaves the original files alone. At query time, the engine merges the sidecar values back with the base files, producing exactly the same logical table as before. That design buys three things: a small write for every update, familiar SQL syntax, and a single governed copy of the data.

The example in the article uses a click-through-rate feature table with hundreds of user and item features. A researcher wants one more feature — each user's click rate over the last 30 days — and adds `user_ctr_30d` without re-deriving the hundreds of existing columns. The column then behaves like any other: it can be queried, inspected and added directly to a model's feature list. If the feature turns out not to help, the next idea can be tried without paying for a full rewrite.

### Requirements and operational caveats

The feature is in Beta for Unity Catalog-managed Delta tables on Databricks Runtime 19 and above. Members of the team need specific table properties in place: catalog commits, row tracking, deletion vectors, and column mapping in id mode, all of which must be set when the table is created rather than retrofitted afterwards. Iceberg support is planned but is not part of the initial release; Databricks says it is working with the open-source community to add the capability to the Apache Iceberg specification.

Operationally, the feature can be disabled by setting the table property to `false`; to bring the sidecar files back into the main data files, run `REORG TABLE ... APPLY (PURGE)`. That process preserves the values. The table still requires Runtime 19 and later afterwards, and `DROP FEATURE` is not supported in the Beta, so the article recommends trying the feature first on tables that are not business-critical. Read together, these constraints make the feature easy to adopt for experimentation while keeping the rollback path explicit and limited.

## References

- Article: [Efficient column updates: add and update columns 10x faster](https://www.databricks.com/blog/efficient-column-updates-add-and-update-columns-10x-faster) (Databricks Data + AI Foundations, published 2026-12-03)
- Product documentation referenced in the article: the efficient column updates documentation and the workspace previews page for enabling the Beta
