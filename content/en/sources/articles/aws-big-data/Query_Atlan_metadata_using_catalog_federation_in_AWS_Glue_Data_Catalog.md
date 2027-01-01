---
title: "Query Atlan metadata using catalog federation in AWS Glue Data Catalog"
description: "Federating Atlan Lakehouse into the AWS Glue Data Catalog makes governance metadata queryable as Iceberg tables: an AI-readiness query over ~568,000 assets finishes in about 3 seconds, a text-to-SQL agent narrows 26,077 tables to 12 trusted candidates, and a lineage-walking PR reviewer traces column impact in about 11 seconds."
tags: [source, aws-big-data, glue, lake-formation, athena, metadata, agents, atlan, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/query-atlan-metadata-using-catalog-federation-in-aws-glue-data-catalog"
blog: aws-big-data
published_date: 2027-01-02
---

# Query Atlan metadata using catalog federation in AWS Glue Data Catalog

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/query-atlan-metadata-using-catalog-federation-in-aws-glue-data-catalog)
**Published**: 2026-12-30

## Overview

Organizations are putting AI agents and text-to-SQL assistants in front of their data, and those agents are only as accurate as the context they have. An agent that does not know which tables are certified, what a business term means, or who owns a dataset must guess — and often picks the wrong table or misreads the metric. The context is hard to find because data lives in warehouses, lakes, and BI tools that each keep their own catalog. Atlan brings that context together and, with Atlan Lakehouse, publishes it as Apache Iceberg tables through an Iceberg REST catalog endpoint.

AWS Glue Data Catalog supports catalog federation for remote Iceberg tables, so after federating Atlan Lakehouse, Atlan's metadata appears as tables in the Data Catalog. Analysts, data teams, and AI agents query it with SQL in Amazon Athena, and AWS Lake Formation controls which tables, columns, and rows each can see — with no data movement and no export pipelines. Atlan vends short-lived, read-only S3 credentials per table, and the integration uses the open Iceberg REST standard, supporting Athena, Redshift, EMR, and Glue (the authors tested Athena).

## Key points

- The gold namespace of a demo tenant holds the building blocks: assets (one row per asset with owners, descriptions, certification, tags), lineage_adjacency_list (upstream/downstream links), glossary_details (business terms and linked assets), data_quality_details (checks and results), relational_asset_details and bi_asset_details (column/table/dashboard/report detail), and data_mesh_details (data products and domains).
- An agent reads Atlan context with SQL like any other table, via an Athena tool (StartQueryExecution/GetQueryResults) or an MCP server wrapping the same calls in Lambda functions registered as Bedrock AgentCore gateway targets.
- Access control is split: Atlan decides what is shared (short-lived vended credentials; your account never touches Atlan's bucket), while Lake Formation decides who in AWS can query it — and Lake Formation can narrow what a role sees but cannot expose a table Atlan does not share.
- Architecture in three parts: a Glue connection authenticating to Atlan with OAuth2 (client secret in Secrets Manager, scope PRINCIPAL_ROLE:lake_readers, vended-credential delegation), access control in Atlan plus Lake Formation, and direct queries from AWS analytics services. Atlan refreshes published context typically every 15 minutes.
- Grants must be placed on tables (DESCRIBE and SELECT), not just the catalog.
- Seven patterns are laid out, from analytics to agentic workflows; the first three were run in the test tenant.

## Details

- Pattern 1, measure AI readiness: one Athena query returns per-connector counts of undocumented, unowned, VERIFIED-certified, and lineage-tracked tables. In a test tenant of about 568,000 assets it finished in about 3 seconds. Its example finding: almost all 23,498 tables of the largest source have a description, but none has an owner or a certificate — so an agent has no trusted tables to choose from there.
- Pattern 2, ground a text-to-SQL agent: look up the business term in glossary_details, pick only certified, documented tables from assets, and write SQL against those. For "active customer" the query narrowed 26,077 active tables and views to 12 trusted candidates, letting the agent apply the agreed 90-day definition instead of guessing.
- Pattern 3, review pipeline changes before merge: a pull-request webhook starts a Lambda that walks lineage_adjacency_list recursively (Athena allows 10 levels; each transformation adds two hops because Atlan records processes between input and output). Renaming TOTAL_AMOUNT_USD in STG_ORDERS affected three downstream columns (two Redshift, one Quick Sight dataset) and, via table-level lineage, a Verified dashboard; the agent comments on the PR and recommends a hold. The query finished in about 11 seconds.
- Reference patterns 4-7: GDPR readiness (EventBridge Scheduler weekly gap report with fixes assigned to owners), context joined to operational data (Athena cross-catalog joins with Data Exports and CloudTrail), and data incident triage from failed quality checks.
