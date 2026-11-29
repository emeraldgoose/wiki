---
title: "Sharing catalog metadata across data platforms, engines, and agents"
description: "Catalog labels in the Apache Iceberg REST Catalog API enable metadata exchange across platforms, engines, and agents"
tags: [source, databricks, data-engineering, iceberg, unity-catalog, metadata, ai-agents, en]
locale: en
source_url: "https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents"
blog: databricks
published_date: "2026-11-29"
---

# Sharing catalog metadata across data platforms, engines, and agents

**Source**: [databricks](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents) · **Published**: 2026-11-24

## Overview

Databricks announces support for catalog labels — a new capability in the Apache Iceberg REST Catalog API that enables platforms, engines, and agents to access context such as business purpose, ownership, and data classifications maintained in Iceberg REST-compatible catalogs. This shared context supports discovery, governance, and agentic workflows across the data and AI ecosystem.

Catalog metadata should be as open and portable as the data it describes. As enterprises bring more tools into their open lakehouse architectures, they need a common way to share the context that makes their data understandable, useful, and secure for all teams, regardless of what tools they use.

## Key Points

- Catalog labels provide a standard way to share table- and column-level context through the Apache Iceberg REST Catalog API.
- Unity Catalog is implementing the standard to make its tags consumable by any tool and platform.
- Databricks, Google Cloud, Salesforce, ClickHouse, Atlan, Collibra, DataHub, Immuta, Trust3 AI, PhoenixAI, and Datastrato are aligned with the vision of catalog metadata exchange across the data and AI ecosystem.

## What Catalog Labels Enable

- **Improve discovery**: A catalog can surface the business domain and intended purpose in search results, helping users identify relevant data without asking stewards to recreate that context.
- **Give agents better context**: An agent investigating support issues could use domain=customer_support and system.certification_status=certified to identify a relevant dataset, then use the column label to locate case summaries.
- **Connect classifications to policies**: A governance platform could map a sensitivity label to a locally defined masking rule, with the receiving platform responsible for configuring and enforcing that rule.

## Tag Exchange Advances Open Metadata Exchange

The article situates catalog labels as part of the Tag Exchange effort to advance open metadata exchange, and describes how Databricks supports catalog labels.

## Why This Matters

- **Metadata portability**: Context travels with the data across tools, engines, and platforms
- **Agents read governance**: Certification status and domains become agent-queryable context
- **Federated enforcement**: Labels carry classifications; each platform maps them to local policy enforcement
- **Ecosystem alignment**: Vendors across the stack are implementing the same exchange standard

## Source

- **Original Article**: [https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents)