---
title: "How to read Unity Catalog Iceberg tables on GCP"
description: "A walkthrough of reading/writing Unity Catalog managed Iceberg tables from plain open-source Spark on Dataproc: via the Iceberg REST API (Unity Catalog's implementation of the Iceberg REST Catalog spec at /api/2.1/unity-catalog/iceberg-rest, with open credential vending) and via Hive-metastore register_table for portability — three open layers (format, catalog API, credential vending), no Databricks libraries, governance in one place."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp"
blog: databricks
published_date: 2026-12-06
---

# How to read Unity Catalog Iceberg tables on GCP

**Source**: [databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp) · **Published**: 2026-12-04

## Overview

Unity Catalog managed Iceberg tables are standard Apache Iceberg metadata and Parquet files stored in your own Google Cloud Storage bucket on GCP. Open-source Apache Spark on Dataproc reads and writes them through the Iceberg REST API with no Databricks libraries, and the same files can be registered into any other Iceberg catalog (such as a Hive metastore) for portable read-only access — the walkthrough demonstrates both paths end to end with runnable scripts on a plain Dataproc cluster.

Three layers make this work, none proprietary. **Open format**: managed Iceberg tables (USING ICEBERG) are Apache Iceberg metadata (metadata.json, manifest lists, manifests) plus Parquet data files in a GCS bucket under the catalog/schema's managed storage location — nothing in the files requires Databricks to read them. **Open catalog API**: Unity Catalog implements the Iceberg REST Catalog spec at /api/2.1/unity-catalog/iceberg-rest; any spec client (Spark, Trino, Flink, PyIceberg, Snowflake, Dremio) uses the same type=rest, uri, warehouse, and token settings — the Spark configuration contains no Databricks jar and no Databricks-specific property (change uri/warehouse and the same job targets a different Iceberg REST catalog). **Open credential vending**: when Spark loads a table, Unity Catalog checks the caller's privileges and returns a short-lived GCS credential scoped to that table's location (standard Iceberg REST access-delegation flow) — the Dataproc cluster needs no keys for the bucket and the service account needs no access to it; governance stays in one place.

Setup: enable external data access on the metastore; create a credential for Dataproc's identity (personal access token for the walkthrough; service principal with OAuth for production); grant EXTERNAL USE SCHEMA (what permits Unity Catalog to vend storage credentials to an external engine) plus MODIFY/CREATE TABLE for writing. A single-node Dataproc image-2.3 cluster (Spark 3.5/Scala 2.12 as of November 2026 → Iceberg runtime artifact match) with Cloud NAT egress for Maven Central; iceberg-spark-runtime + iceberg-gcp-bundle (both 1.10.0, matching versions — without the GCP bundle Spark reaches the catalog but can't open GCS files, with a class-not-found rather than permission error). Reading/writing via REST is one job submission each; tables created from Dataproc appear as ordinary Unity Catalog managed Iceberg tables (Catalog Explorer, SQL-warehouse queryable, privileges/lineage/audit apply — the commit went through the REST API so both engines agree on table state). The Hive path (register_table with the metadata.json in the Dataproc Hive metastore) demonstrates portability only — in production keep each table owned by a single catalog (registering the same metadata.json in multiple catalogs risks missing updates, data loss, table corruption per Iceberg's documentation).

## Key points

- **The three open layers.** Open format (standard Iceberg metadata + Parquet in your bucket), open catalog API (Iceberg REST spec at /api/2.1/unity-catalog/iceberg-rest), open credential vending (short-lived, privilege-checked, table-scoped GCS credentials).
- **The no-Databricks claim.** No Databricks jars or properties in the Spark config; pointing elsewhere is a one-line uri/warehouse change.
- **Governance stays central.** Dataproc needs no keys for the Unity Catalog bucket; every access goes through Unity Catalog's privilege check + credential vending.
- **The two paths.** REST (read + write, full integration: Catalog Explorer, lineage, audit) vs. Hive register_table (read-only portability demo — never dual-own a table in production).
- **The gotcha.** Missing iceberg-gcp-bundle fails with class-not-found (not a permission error) — GCSFileIO is required to open files.

## Details

### Why credential vending is the governance-critical layer

The portable format and open API alone would let any client read the bucket — if the bucket credentials were shared. Credential vending keeps access decisions in Unity Catalog: every external engine (Spark, Trino, Snowflake) gets a short-lived, table-scoped credential only after a privilege check, so EXTERNAL USE SCHEMA is the single permission that opens the door and every read is auditable in one place. This is what makes "your data in your bucket" compatible with "governance in the catalog" — the same single-governance-point argument as the composable-metrics post.

### Why the Hive path is demoed but not recommended

The register_table demonstration proves the files are standard Iceberg (any Iceberg catalog can adopt them) — but dual catalog ownership breaks Iceberg's single-writer consistency assumptions (missing updates, data loss, corruption per the spec's own warning). The blog's honesty about this is the point: portability means you *can* move a table to another catalog, not that you should point two at it simultaneously.

## References

- Source: [databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp)