---
title: "Beyond the semantic model: composable metrics for AI agents"
description: "Databricks announces query-time joins and relationship constraints for Unity Catalog metric views: metric views join tables, views and other metric views in ordinary SQL with join-induced duplication protected at the engine level (chasm/fan-trap prevention), and SQL informational constraints let agents and BI tools discover relationships across independently governed metric views — separating metric governance from query-time composition."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents"
blog: databricks
published_date: 2026-12-06
---

# Beyond the semantic model: composable metrics for AI agents

**Source**: [databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents](https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents) · **Published**: 2026-12-03

## Overview

Traditional semantic models bring together the tables, relationships, and metrics needed to answer a set of business questions — an approach that works for BI, where the scope of analysis is often known when the model is built. With AI agents, the scope of analysis is increasingly determined at query time: users ask questions spanning sales, support tickets, and product usage even when the corresponding metrics are defined and governed independently by different teams. Anticipating every combination of metrics and dimensions at modeling time would require either unwieldy semantic models or a proliferation of redundant ones.

Databricks takes a different approach: since April, Unity Catalog metric views (a SQL-first way to define and govern business metrics) have been the foundation of customers' semantic layers. Today's two new features in Unity Catalog Semantics let agents compose independently governed metrics directly in SQL at query time. **Query-time joins**: metric views join with other metric views, tables, and views in ordinary SQL, with the SQL engine protecting measures from join-induced duplication even across many-to-many joins — metrics and dimensions from multiple sources combined on the fly. **Relationship constraints**: using familiar SQL informational constraints, data modelers define relationships between metric views directly in Unity Catalog, and agents and BI tools can discover these relationships and use them to generate joins across independently governed metric views. Together, these separate the governance of business metrics and relationships from the scope of individual analyses — modelers govern the definitions in Unity Catalog while AI agents (including Genie-powered ones) combine them at query time.

The motivating failure is the chasm trap: joining a sales table and a tickets table on region and summing duplicates rows when a region has multiple of both (six joined rows from two sales + three tickets → SUM returns 900 rather than 300). Traditional semantic models control query construction through model-specific interfaces or drag-and-drop UIs; Unity Catalog Semantics builds the protection into the SQL engine itself — each source row contributes at most once per group regardless of how many joined rows it produces. The examples: enriching a metric view at query time (joining a geography table to roll up region → country without changing the governed view) and combining independently governed metric views (sales_metric_view ⋈ tickets_metric_view → regional sales and ticket counts with MEASURE() returning 300 and 3, not 900 and 6).

## Key points

- **The problem.** Agents determine analysis scope at query time across independently governed metrics; anticipating combinations at modeling time is unwieldy.
- **Query-time joins.** Metric views join tables/views/other metric views in ordinary SQL; the engine prevents join-induced measure duplication (chasm/fan traps) — each source row contributes at most once per group.
- **Relationship constraints.** SQL informational constraints in Unity Catalog let modelers declare metric-view relationships; agents and BI tools discover and use them to generate joins.
- **The examples.** Query-time enrichment (region → country via a geography table) and cross-source composition (sales + tickets by region with correct 300/3, not 900/6).
- **The design split.** Governance (definitions, relationships) in Unity Catalog; composition (analysis scope) at query time by agents and BI tools.

## Details

### Why the engine-level protection matters for agents

A traditional semantic layer protects measure semantics by constraining *how queries are built* (through its own interface). An agent composing SQL directly bypasses that control surface. By moving the anti-duplication logic into the SQL engine (MEASURE() carries the aggregate's source-row identity), any SQL — human-written or agent-generated — gets correct aggregation semantics without a special query interface. This is what makes the governance/composition split workable for Genie-style agents: they can write ordinary joins and rely on the engine for the traps they'd otherwise fall into.

### Why relationship constraints complete the loop

Query-time joins make metric views composable; relationship constraints make them *discoverable* — the agent needs to know that sales and tickets relate on region to generate the right join. Defining the relationships as SQL informational constraints in Unity Catalog puts them in the same governed catalog as the metrics themselves, so discovery is a metadata query rather than prompt knowledge.

## References

- Source: [databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents](https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)