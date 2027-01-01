---
title: "Confidently plan your migration to the Databricks Lakehouse with Genie Migrate Assessment, now generally available"
description: "Genie Migrate Assessment catalogs legacy SQL estates and maps dependencies: a 250-file SQL Server sample becomes a report over 251 scripts, 791 objects, and 8,317 lines of code, a prompt organizes 251 files into 7 dependency-ordered phases, and agents convert 95% of Phase 1 cleanly on the first run."
tags: [source, databricks, migration, agents, lakehouse, sql, en]
locale: en
source_url: "https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally"
blog: databricks
published_date: 2027-01-02
---

# Confidently plan your migration to the Databricks Lakehouse with Genie Migrate Assessment, now generally available

**Source**: [databricks](https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally)
**Published**: 2026-12-29

## Overview

Migrating a legacy data warehouse means navigating years of accumulated tables, views, stored procedures, and scripts. The engineers who wrote the original code may be gone, and tangled dependencies make it hard to know which objects can safely move together. Without a clear inventory and dependency map, teams cannot decide what to migrate first or in what order. Migration assessment and planning in Genie Migrate is now generally available: it catalogs legacy code in an analysis report, maps every dependency in a lineage graph, and packages the findings into an editable, phased migration plan — after which Genie Migrate launches agents to migrate each workload in parallel with one click.

Assessment and planning support Microsoft SQL Server, Azure Synapse Analytics, Teradata, Oracle, Snowflake, Amazon Redshift, and Google BigQuery. The walkthrough uses a sample 250-file SQL Server warehouse migration.

## Key points

- Inventory first: uploading the files and clicking Analyze all lists all 250 scripts with the tables each reads and writes, flagging missing dependencies before conversion (5 missing tables in the example, resolved by adding a DDL script).
- The report tab delivers the estate: Genie Migrate analyzed 100% of 1,130 statements across 251 scripts, 791 objects, and 8,317 lines of code, breaking objects down by type and ranking how often each is used.
- The lineage tab is an interactive graph of which tables each file reads and writes, with zoom and upstream/downstream focus — e.g., tracing every table the customer lifetime value report depends on before recreating it.
- Planning is prompt-driven: "Organize this migration into phases. Customer reporting goes first." produces 7 dependency-ordered phases, pulling customer reporting's prerequisites into Phase 1; every phase can be visually inspected in the lineage tab before any code moves.
- A phase is a unit of work agents execute in parallel; converting Phase 1's 76 files to ANSI SQL cleaned 95% on the first run, with action items in the remaining 4 stored procedures (e.g., whether DATEPART weekday numbering starts on Sunday).
- Action items become reusable knowledge: Genie Migrate explains each cause, recommends fixes, and saves them as custom skills that also apply when converting Phases 2-7.

## Details

- Moving in phases lets teams deliver one business outcome on Databricks at a time instead of waiting for the whole warehouse to migrate before realizing value.
- The dependency-ordered plan removes the guesswork about what is safe to move first: data engineering leads and business owners see exactly what migrates and when before any code moves.
- After Phase 1, the remaining phases can kick off in parallel because each is self-contained.
- Teams can run Genie Migrate on their own or with a Databricks partner; migration planning support is available.
