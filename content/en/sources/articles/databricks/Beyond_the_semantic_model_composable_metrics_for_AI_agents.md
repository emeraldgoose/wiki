---
title: "Beyond the semantic model: composable metrics for AI agents"
description: "Databricks introduces query-time joins and relationship constraints in Unity Catalog Semantics, letting agents compose independently governed metric views in SQL without duplicating measures."
tags: [source, databricks, analytics, semantic-layer, en]
locale: en
source_url: "https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents"
blog: databricks
published_date: 2026-12-06
---

# Beyond the semantic model: composable metrics for AI agents

**Source**: [Beyond the semantic model: composable metrics for AI agents](https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents) — Databricks Data + AI Foundations · **Published**: 2026-12-03

## Overview

AI agents increasingly need to answer questions that span several business domains at once, but the metrics behind those answers are usually owned and governed by different teams. A sales total may live in one metric definition, support-ticket counts in another, and customer attributes in a third. If the semantic layer has to anticipate every combination in advance, the result is either a single unwieldy model or a tangle of overlapping ones; an agent that cannot compose them has to fall back to hand-written joins and, worse, to guesses about aggregation semantics.

Databricks' answer is to move the composition step from the modeler's YAML down to query time and keep all governing logic inside the SQL engine. The two capabilities announced here — query-time joins and relationship constraints — extend the Unity Catalog metric views released in April. Query-time joins let metric views be joined with other metric views, tables or views in ordinary SQL while the engine protects measures from join-induced duplication. Relationship constraints let data modelers describe how metric views may be related, so agents and BI tools can discover valid join paths instead of hard-coding them. Both are in Beta.

The distinction from traditional semantic models is deliberate. A conventional model changes the underlying row set depending on which measures and dimensions are requested, so results can depend on the tool interpreting the model. A metric view instead behaves like a relational SQL view: its fields appear in normal SQL, adding a measure does not change row membership, and filters act on a measure exactly as they would on its defining aggregate. That keeps metrics portable across Genie, BI dashboards and agent-generated SQL while a single governed definition remains authoritative.

## Key points

- **Query-time joins close the chasm trap.** Metric views can now be joined in ordinary SQL, and the engine guarantees that each source row contributes at most once per group even in one-to-many, many-to-one and many-to-many joins, so measures such as `MEASURE(s.total_sales)` are not inflated by fan-out.
- **Relationship constraints make join paths discoverable.** Modelers declare relationships with SQL informational constraints in Unity Catalog; agents and BI tools can then find valid paths between independently governed metric views instead of relying on undocumented table knowledge.
- **Semantic modeling stays in SQL, not in a proprietary interface.** Fields behave as ordinary SQL columns, measures evaluate inside the query wherever an aggregate is allowed, and a metric view remains a composable building block — so BI tools only need to emit SQL, not learn a separate model API.

## Details

### Why ordinary joins break aggregates

The motivating problem is the classic chasm trap. Even a simple query that joins sales transactions and support tickets on the region column can double-count both facts whenever a region contains multiple rows on each side. Averaging the wrong granularity is not a cosmetic issue: the resulting report silently overstates revenue, which is exactly the kind of error users stop trusting in a shared semantic layer. Traditional semantic models prevent this by forcing queries through model-specific interfaces, so that measures are evaluated under rules the tool itself controls.

Unity Catalog Semantics takes a different route: it makes the protection a property of the SQL engine. Measures are defined by an aggregate expression together with the identity of the rows the expression aggregates over, and the engine tracks that identity through joins. A query that joins the sales and support tables on region still multiplies rows, but the measure `total_sales` contributes each sale once per group. In the article's worked example, East has two sales (100 and 200) and three tickets; a naive `SUM(s.amount)` over the six joined rows returns 900, while `MEASURE(s.total_sales)` correctly returns 300 and `MEASURE(t.ticket_count)` returns 3. The same guarantee holds for one-to-many, many-to-one and many-to-many relationships, whichever side of the join fans out. Inner joins still exclude non-matching rows — North and South drop out of the example — so the engine protects aggregation without changing the join's own semantics.

The protection composes with filtering: fields from one metric view can filter measures in another, and the same semantics extend to outer joins, `HAVING` clauses on evaluated measures, and `EXISTS`/`IN` subqueries spanning metric views. A manual workaround exists — dedupe the matching dimension rows before joining, or rewrite the query as a semi-join — but each query would then require its author to reason about cardinality by hand. The feature is aimed at exactly the multi-step questions agents generate.

### Composable building blocks

Metric views are modelled like SQL views, with two column kinds. Fields are ordinary columns: they can be filtered, grouped and joined, and typically serve as dimensions or facts. Measures carry both the aggregate calculation and the identity of the source rows it aggregates, which is what lets the engine detect duplication. Measures can be as expressive as the business requires — sums, ratios of measures, running totals, semi-additive balances — and are invoked with `MEASURE()`, an aggregate function that works in the SELECT list, `HAVING`, `ORDER BY`, subqueries and CTEs. The design keeps the relational behavior users expect: adding a measure to a query does not change the underlying row set, and `MEASURE()` responds to `WHERE` and `GROUP BY` like a standard aggregate over its own definition. Because a metric view behaves like a composable SQL object, one metric view can serve as a source for another, which is also the basis for the query-time composition described below.

### Relationship constraints and discovery

Joining metrics safely solves only half of the problem; an agent also needs to know which joins are legal. Relationship constraints fill that gap. Modelers record them using familiar SQL informational constraints in Unity Catalog, and Genie Ontology can then discover how metric views relate to one another and generate joins automatically. In the sales-and-support example, Genie reads the shared customer dimension to decide that sales and tickets can be analyzed jointly by customer segment; the query-time join engine afterwards preserves each measure's aggregation count.

The article draws a careful line between relationships and definition-time joins. A join declared inside the metric view's YAML fixes the path at definition time, which suits star and snowflake schemas where exactly one join path makes sense. A relationship instead records that a join is possible and leaves the choice to the agent or user at query time — useful for role-playing dimensions (for example, shipping city versus billing city), self-joins such as employees reporting to managers, and cyclic structures where several valid paths exist. Relationship constraints are planned to gain richer instructions later, covering cases such as role-playing dimensions and genuine path ambiguity.

The practical payoff is that new questions do not force new semantic models. Because the metrics and their relationships are published in Unity Catalog, Genie One, Genie Agents and Genie Code can query across them, and AI/BI dashboards can import the relationships instead of redefining them per dashboard; relationships authored inside a dashboard can even be published back to Unity Catalog for reuse. Relationship definitions thus accumulate as a shared, query-ready asset rather than as a one-off modeling artifact.

### SQL as the integration surface

The most consequential design choice is that all of this stays inside SQL. Generating a query is only the easy part for BI tools; real analytics needs Top N filters, nested aggregations, cross-filtering and similar operations. With a traditional semantic layer those operations often have to be translated into a model-specific query protocol or disabled because the interface cannot express them. With query-time joins, a BI tool can keep emitting SQL and delegate only the evaluation of governed measures to Databricks, so subqueries, pre-aggregation and nested aggregation continue to behave normally. The article shows a query where a subquery selects the top two regions by sales count while the outer query reports revenue by channel, and notes that the Databricks engine preserves measure semantics in both levels. It separately describes existing integrations: Tableau can wrap `MEASURE()` in a pass-through aggregate (`RAWSQLAGG_REAL`) and let Databricks evaluate it, while Power BI consumes published metric views as mirrored tables with DAX measures.

### Roadmap and availability

Both features are in Beta on Databricks Runtime 19 and above and on SQL warehouses. The post points to documentation for joining metric views, declaring relationships and querying metric views, plus a TPC-H tutorial that builds a complete metric view. Planned work includes window measures for running totals and period-over-period comparisons, explicit support for multi-fact metric views, semi-additive and level-of-detail measures, parameters that make a metric view callable like a table-valued function, and materialization with query rewriting for performance and cost. Longer-horizon items mentioned are declaring ad hoc measures directly in SQL and richer SQL extensions for controlling a measure's evaluation context.

In July, Databricks open-sourced the core metric view and measure reference implementation (Apache Spark and Unity Catalog) with the aim of building a portable foundation; the company also describes itself as a contributor to Apache Ossie (incubating), whose goal is portable query semantics rather than an implementation-specific model.

## References

- Article: [Beyond the semantic model: composable metrics for AI agents](https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents) (Databricks Data + AI Foundations, published 2026-12-03)
- Product documentation referenced in the article: metric view joins, relationship constraints, and querying metric views in Unity Catalog
- Tutorial: TPC-H metric view walkthrough
