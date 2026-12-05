---
title: "How to read Unity Catalog Iceberg tables on GCP"
description: "A hands-on walkthrough showing that Unity Catalog-managed Iceberg tables are portable: open source Spark on Dataproc can read and write them through the Iceberg REST API, with no Databricks libraries."
tags: [source, databricks, data-engineering, iceberg, gcp, en]
locale: en
source_url: "https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp"
blog: databricks
published_date: 2026-12-06
---

# How to read Unity Catalog Iceberg tables on GCP

**Source**: [How to read Unity Catalog Iceberg tables on GCP](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp) — Databricks Data + AI Foundations · **Published**: 2026-12-04

## Overview

A Unity Catalog-managed Iceberg table looks like an ordinary Apache Iceberg table from the outside. They are standard Iceberg metadata — `metadata.json`, manifest lists, manifests — plus Parquet data files, stored in a Google Cloud Storage bucket inside a customer's own Google Cloud project. Nothing in those files requires a Databricks runtime or a Databricks-authored client to read them; what Databricks adds is the layer that governs who can use the table and where the data lives. This article walks through two concrete ways to reach such a table from plain open source Spark running on GCP Dataproc: through the Iceberg REST API, and by registering the table's existing metadata into a Hive metastore.

The REST path is the practical one. Unity Catalog implements the open Apache Iceberg REST Catalog specification, so Spark on Dataproc connects to it the same way it would connect to any other compatible catalog. A returned table from that client is the same table Databricks sees: it shows up in Catalog Explorer, is queryable from a SQL warehouse, and inherits Unity Catalog privileges, lineage and audit. The second path — registering the same `metadata.json` into a second catalog with Iceberg's `register_table` procedure — is deliberately presented as a portability demonstration rather than a production pattern; the article is explicit that a table should have exactly one owning catalog.

## Key points

- **The files are open.** A managed Iceberg table uses no proprietary format: metadata in standard Iceberg JSON structures and data in Parquet, physically located in the customer's GCS bucket under the schema's managed storage location.
- **The catalog API is standard.** Unity Catalog exposes an implementation of the Iceberg REST Catalog spec; any client built on that spec can connect, and the Spark configuration contains no Databricks jar or Databricks-specific property.
- **Credentials are vended per table.** Unity Catalog issues short-lived, table-scoped GCS credentials through the standard ICE REST access delegation flow, so the external engine does not need standing access to the bucket.
- **Hive registration is read-only by design.** Registering the same metadata.json in a second catalog demonstrates portability; it does not move the table's ownership and does not keep a Hive entry in sync with later Databricks writes.

## Details

### Why the format is open

The walkthrough starts from a managed table created with `USING ICEBERG`. Physically, the table consists of Iceberg metadata files and Parquet data files in the project's GCS bucket, under the catalog or schema's managed storage location. The claim is not that Databricks adds nothing; it is that nothing in that layout is proprietary to the platform. Readers can point a standard Iceberg client at the storage location or at the REST endpoint and use the same bytes.

### Connecting through the Iceberg REST API

The endpoint lives at `/api/2.1/unity-catalog/iceberg-rest`, and a client configures it with the usual `type=rest`, `uri`, `warehouse` and token properties. The article deliberately keeps the configuration minimal: the client jars are stock Apache Iceberg artifacts — `iceberg-spark-runtime-3.5_2.12` and the `iceberg-gcp-bundle` from Maven Central — and at the time of writing (November 2026) version 1.10.0 was the stable release. The runtime artifact must match the Spark and Scala versions on the Dataproc image; a mismatch tends to present itself as connectivity or permission trouble rather than a clean class error. The GCP bundle supplies `GCSFileIO`, without which Spark could reach the catalog but fail to open the actual files.

Because the REST path uses Unity Catalog's normal authorization, no GCS credentials are needed on the Dataproc side. Unity Catalog vends a short-lived, table-scoped credential at each table load, granted when the caller has `EXTERNAL USE SCHEMA` on the schema. Dataproc itself never holds bucket-level credentials; the external engine's access to storage stays inside the platform's authorization model. Reads and writes work the same way: reading an existing table is a single job submission, and creating and populating a new table is equally straightforward.

Writes are the interesting part. The commit flows through the same REST endpoint, so Unity Catalog's pointer to the current `metadata.json` moves, and both platforms see identical table state. The table that appears in Databricks is not marked as externally created; it is simply a managed Iceberg table with catalog governance, lineage and audit intact. The article's narrative then turns to what a single catalog pointer implies.

### Registering the table in a Hive metastore

The portability demonstration uses Dataproc's bundled Hive metastore. The idea is to take the table's current `metadata.json` — retrievable from the `metadata-location` field of the REST `loadTable` response in one curl call — and register it with `register_table`, then query it through Spark's Hive catalog. The point is demonstration: the counts match Databricks, so the same bytes in GCS are readable by two independent catalogs, one of which has never heard of Databricks.

The article is unusually explicit about the risks. Registration is not a migration and does not transfer ownership; the table remains managed by Unity Catalog. Iceberg's `register_table` documentation warns that registering the same metadata file in more than one catalog can lead to missing updates, data loss and table corruption. The author therefore frames the Hive entry as a temporary read-only view and warns against writing through it. To move a table genuinely, the correct path is to unregister from Unity Catalog first and then register in the destination catalog; `UNREGISTER` was in private preview as of November 2026.

The stale-table problem follows from the same design. Each Databricks write — an `INSERT`, `MERGE`, `UPDATE`, `DELETE` or maintenance such as `OPTIMIZE` — commits a new metadata file while moving Unity Catalog's pointer forward. The Hive entry keeps pointing at the old file, so the two catalogs disagree about the table state. Nothing in the Hive side updates automatically. The remedy described is to fetch the latest `metadata-location` from the REST `loadTable` endpoint, drop the registered table without `PURGE`, and call `register_table` again with the new file. Drop without purge only removes the Hive metastore entry; the GCS files are untouched, and the table can be registered again at any time. Dropping with purge would delete the data files that belong to the Databricks table, so it must never be used against a registered Unity Catalog table.

Writing through the Hive-registered table exposes the divergence directly. An `INSERT` through the Hive catalog succeeds and the Hive side returns the new row; Databricks does not see it. The Hive commit advances a metadata file and moves only the Hive pointer, leaving the Unity Catalog pointer untouched — the equivalent of a split-brain situation in which two systems hold different histories of the same table. The article's conclusion is that the two paths have different jobs: the REST API is a shared catalog where every commit moves the same pointer, and the Hive registration is a point-in-time, read-only view that must be refreshed deliberately.

### What it costs, and where the boundaries are

Hive registration can be made to behave acceptably in a few setups, but the article is candid about the trade-offs: stale reads between refreshes with no warning to Dataproc users, a refresh step that must run after every Databricks load and fails silently if skipped, and fragility whenever a write leaks through the registration. The last point is structural: because Unity Catalog's pointer is only updated through the REST API, a write through a Hive-registered table forks the table history and leaves Databricks on the old branch. For anything that writes, the REST path eliminates the problem because Spark's query asks Unity Catalog for the current metadata each time.

There are limitations on the REST side as well. At the time of writing, external clients cannot run table maintenance such as snapshot expiration or orphan-file removal, and on Iceberg v3 tables, row-level changes from external engines must use copy-on-write or deletion vectors. These constraints matter for teams conducting backfills or partitioned updates from outside Databricks.

### Operational notes

The walkthrough's concrete setup is modest: a single-node Dataproc cluster on image 2.3 (which ships Spark 3.5 on Scala 2.12 as of November 2026), an egress path such as Cloud NAT to reach Maven Central and the workspace URL, and a one-hour idle timeout. The one-time prerequisites are enabling external data access on the metastore, choosing an identity for Dataproc, and granting privileges — `EXTERNAL USE SCHEMA` for credential vending, plus `MODIFY` and `CREATE TABLE` where writes or table creation are needed.

For a personal access token, the article's guidance is blunt: PATs are convenient for a walkthrough but are legacy for production. Scheduled workloads should use a service principal with OAuth client credentials, which the Iceberg REST client supports by replacing the token with `rest.auth.type=oauth2` plus the OAuth server URI, credential and scope settings.

## References

- Article: [How to read Unity Catalog Iceberg tables on GCP](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp) (Databricks Data + AI Foundations, published 2026-12-04; authors Harika Mariyala and Saurav Bhowmick)
- Companion repository: the runnable walkthrough scripts referenced throughout the article
- Related documentation: accessing Unity Catalog tables from Iceberg clients; the Apache Iceberg overview in Databricks; Iceberg v3 features (deletion vectors, row lineage)
