---
title: "How Traackr built AI-native creator marketing on Databricks"
description: "Traackr rebuilt its intelligence layer on Databricks in ~7 months — one medallion model behind Abigail, the API, and an MCP server; Unity Gateway routes every workload to the right model with daily AI judges; Lakebase serves customer APIs."
tags: [source, databricks, agentic-ai, unity-gateway, lakebase, genie, case-study, en]
locale: en
source_url: "https://www.databricks.com/blog/how-traackr-built-ai-native-creator-marketing-databricks"
blog: databricks
published_date: 2026-12-14
---

# How Traackr built AI-native creator marketing on Databricks

**Source**: [databricks](https://www.databricks.com/blog/how-traackr-built-ai-native-creator-marketing-databricks) · **Published**: 2026-12-10

## Overview

Creator marketing is among the most data-intensive channels a brand runs, and Traackr helps global brands like Danone and Coty plan, measure, and benchmark it across markets. In 2026 the company set out to evolve from a system of record into a decision engine — which meant building AI into the platform's foundation rather than bolting on features. Over about seven months, the engineering team rebuilt Traackr's intelligence layer on Databricks.

The problem being solved was intelligence locked inside the application. After years of growth, the rules for combining and interpreting data lived in siloed repositories. Data duplication created conflicting versions of truth; reusing a metric in an API, an export, or an AI feature meant reimplementing it each time; and reports, exports, APIs, and AI assistants each computed the same metric differently. On top of that, Traackr wanted to adopt agentic AI deliberately — with eval guardrails, access controls, and a measurable view of the value delivered.

## Key points

- One set of definitions: customers see the same data and insights in Abigail (the AI Creator Marketing Strategist, launched September 2026), the API, and the MCP server; internal agents work from the same definitions. Metrics stop drifting between surfaces.
- Layered pipelines: a medallion model cleans, connects (creators, content, brands, campaigns), and AI-enriches data from products, social platforms, and third parties — running on 50+ data pipelines and 140+ automated workflows.
- Every model under one roof: Databricks Unity Gateway routes each task to the model best suited for it — fast low-cost text models for millions of posts, vision models for post images/video frames, long-context models for whole campaigns, tiered models for agent steps, and separate AI judges that score output quality daily. Each workload is a named service with quality/speed/cost reporting.
- Gateway benefits: model changes without code changes (switch a model in one place), visibility and governance per workload through Unity Catalog, and resilience via automatic fallback to a second model provider.
- Lakebase for customer APIs: the new API is built entirely on Lakebase, unifying transactional and analytical data — the API serves the same governed data analysts use, updated throughout the day, replacing a reverse-ETL copy refreshed overnight.

## Details

The architecture's organizing principle is single-sourcing of definitions, applied twice. Once for data (the medallion model where creators, content, brands, and campaigns become one connected model), and once for intelligence (every AI feature reads models through Unity Gateway rather than embedding provider calls). The first kills number drift; the second kills model drift — when a better or cheaper model appears, one switch updates every feature. The named-service pattern (each workload has its own service name, model class, and quality/cost reporting) is the operational mechanism that makes the switch safe: quality judges score output daily, so a model swap that degrades a workload is detected rather than hoped against.

The Genie agent design is a study in bounded expertise: each Genie agent is an expert in one domain of Traackr's data, evaluated against its own benchmark and a golden set of question-answer pairs. That verification serves two purposes — it checks the accuracy of data surfaced to agents and the API, and it localizes performance diagnosis when quality slips. Abigail, the customer-facing strategist, is then traceable through Databricks: evaluations flag thin creator coverage in a market, and data-ops teams use that signal to source more data. The AI product and the data acquisition loop are one system.

For teams planning their own AI-native rebuilds, the transferable lessons are the sequencing (one governed data model first, agentic features second), the gateway pattern (one place where model routing, cost, and quality live), and the evaluation discipline (per-domain golden sets, daily judge scoring, and using evaluation shortfalls as data-sourcing signals rather than just bug reports).

## References

- Original article: [databricks](https://www.databricks.com/blog/how-traackr-built-ai-native-creator-marketing-databricks)
