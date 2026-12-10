---
title: "Transform data lakes in place with Amazon Redshift and Apache Iceberg v3"
description: "Amazon Redshift's Iceberg v3 support lets you add columns with defaults, track which rows changed, and handle frequent deletes without a full rewrite of lake data."
tags: [source, aws-big-data, data-engineering, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/transform-data-lakes-in-place-with-amazon-redshift-and-apache-iceberg-v3"
blog: aws-big-data
published_date: 2026-12-11
---

# Transform data lakes in place with Amazon Redshift and Apache Iceberg v3

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/transform-data-lakes-in-place-with-amazon-redshift-and-apache-iceberg-v3)
**Date**: 2026-12-10

## Overview

Teams that keep analytical data in an open lake format usually run into a familiar set of problems: adding a column means rewriting existing files, incremental pipelines cannot tell which rows changed since the last run, and frequent updates or deletes accumulate delete files that slow every scan. Apache Iceberg already solves part of the storage problem by letting one copy of the data be queried by many engines, but keeping that copy current has often required extra tooling or moving data out of the lake.

This post describes the more convenient path: use Amazon Redshift SQL to evolve, track, and update open data where it lives. Redshift reads and writes Iceberg tables of both v2 and v3 in Amazon S3 using standard SQL — joins, aggregations, window functions, schema evolution, and hidden partitioning — and Iceberg v3 adds three capabilities on top: default column values, row lineage, and deletion vectors. Because Redshift writes standard Iceberg v3 tables, the results are immediately readable by other engines that understand v3, such as Apache Spark on Amazon EMR.

## Key points

- **Default column values remove backfills.** With v2, adding a meaningful column meant rewriting all existing data files. With v3, a default value is defined as part of the schema change; old data files stay untouched, and reads of rows written before the column was added return that default. New writes that omit the column, or write `DEFAULT`, also receive the default value.
- **Row lineage narrows incremental processing.** Every row gets a unique `_row_id` plus a `_last_updated_sequence_number` that records the sequence of the last write that inserted or updated it. Pipelines can filter on the sequence number instead of re-scanning whole tables, while still handling deletes separately.
- **Deletion vectors keep frequent updates cheap.** Instead of accumulating positional delete files, Redshift records deleted rows in a compressed bitmap stored in a Puffin file. Each data file carries at most one vector, and later deletes merge into it, so the number of delete files stays bounded. The rows remain logically deleted — snapshots still reference the original data — and compaction can drop them later if retention requires it.

## Details

All three features are designed to work with existing SQL workflows rather than a new API. In one worked example from the post, an e-commerce platform adds a `loyalty_tier` column with a default of `standard` to a billion-row orders table; the `ALTER TABLE` completes in seconds and downstream consumers see the new column right away, with no backfill job.

The lineage mechanism targets incremental pipelines. A financial services team running nightly aggregations can filter on `_last_updated_sequence_number > <last_processed_sequence_number>` to pick up the inserted and updated rows since the previous run. The design does not track deleted rows; deleting pipelines need their own handling, typically a soft-delete column.

Deletion vectors are aimed at workloads with frequent `UPDATE`, `DELETE`, and `MERGE` statements — daily corrections, record-removal requests, and similar batch activity. Under v2 each operation added position-based delete files that accumulated until compaction ran. Under v3 the delete information is a compressed bitmap rather than a separate file per operation, so read performance stays consistent as changes accumulate. Compaction via Apache Spark or Amazon S3 Tables managed maintenance is still the way to physically remove data for retention; until then, older snapshots legitimately reference the original rows.

The write and read paths share one catalog. Redshift keeps table metadata in the AWS Glue Data Catalog and stores the underlying files in Amazon S3 and Amazon S3 Tables, so a second engine such as Spark on Amazon EMR can open the same tables without copying data. That is the practical payoff of keeping the format open: a single copy serves both warehouse-native analytics and lakehouse tooling.

## References

- Documentation: [Amazon Redshift and Apache Iceberg v3](https://aws.amazon.com/blogs/big-data/transform-data-lakes-in-place-with-amazon-redshift-and-apache-iceberg-v3)
