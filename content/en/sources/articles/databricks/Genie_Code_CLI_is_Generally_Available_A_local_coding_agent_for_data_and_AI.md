---
title: "Genie Code CLI is Generally Available: A local coding agent for data and AI"
description: "Databricks announces general availability of Genie Code CLI, a local coding agent that edits files, runs commands, builds Databricks resources, and grounds every action in Genie Ontology and Unity Catalog governance."
tags: [source, databricks, data-engineering, ai-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai"
blog: databricks
published_date: 2026-12-11
---

# Genie Code CLI is Generally Available: A local coding agent for data and AI

**Source**: [databricks](https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai)
**Date**: 2026-12-10

## Overview

Databricks has made Genie Code CLI generally available. It is a coding agent that runs in the developer's terminal rather than only inside the workspace UI, and it is aimed at data and AI work: editing local files, running commands, querying data, and deploying Databricks resources such as apps, pipelines, and models. The promise is zero setup on the user's side, because Genie Code CLI arrives preconfigured with Databricks-authored skills and the business context of the workspace instead of requiring users to assemble a third-party agent stack.

A single prompt can carry a task end to end. In the post's example, Genie Code CLI cleaned local files, uploaded the data as a table in Unity Catalog, and built a dashboard for end users. The agent followed Databricks-authored skills that encode how the company expects data, dashboards, and Unity Catalog objects to be built, which lowers the chance that generated code is syntactically correct but built on the wrong tables or the wrong definitions of metrics such as revenue or an active customer.

## Key points

- **No separate model subscription.** Genie Code CLI uses frontier models through Unity Gateway and is billed to the same account and budgets as Genie Code in the workspace, including the free monthly Genie quota. There are no seats to buy for individual developers.
- **Business context by default.** The agent reads Genie Ontology, so natural-language questions return answers tied to certified tables, metric definitions, and business rules, with citations to the underlying data sources.
- **Governed by the user's identity.** All workspace operations run under the calling user's Databricks permissions, and Unity Catalog permissions continue to apply. Operations performed on the local machine, such as editing files or running shell commands, are outside the scope of Databricks governance.
- **A ready-made skills layer.** Databricks fine-tuning and configuration ground the agent in upstream best practices, and the skills can be reused with other coding agents. Data discovery, SQL generation, and documentation stay consistent across tools.
- **Workspace-wide cost controls.** Usage is tracked through Unity Gateway and appears in `system.billing.usage` with `usage_metadata.genie.surface = GENIE_CODE_CLI`, so admins can attribute spend to the same budget view they already use.

## Details

Before this release, local development with AI assistance meant stitching together separate pieces: choosing an agent provider and managing another enterprise subscription, defining an access and budget policy, installing skills and Model Context Protocol servers on every machine, and keeping all of that current as models change. Genie Code CLI removes that assembly work by shipping the instructions and connectors itself.

The agent is built to be useful across both local and workspace environments. On the local side it edits files and runs commands; against the workspace it builds resources, runs queries, and deploys apps, pipelines, and monitoring. Because it looks up the same ontology-backed context before building, it can answer "which table should this join to?" and "how do we define an active customer?" before generating code, which is where most agent-assisted data work tends to fail in practice.

Two operational details matter for platform teams. First, the Windows story is handled through Microsoft Execution Containers (MXC) by default on supported Windows 11 devices; if MXC is unavailable or blocked by policy, the CLI falls back to the configured Windows sandbox or read-only permissions. Second, availability follows the workspace's region and the "Enforce data processing within workspace Geography for Designated Services" setting, since Genie Code CLI is delivered as a Designated Service. Support covers macOS, Linux, and Windows.

The post also foreshadows two additions: the ability to switch between models and effort levels (including an auto effort level already present in the workspace UI), and integration with Omnigent, a meta-harness for running and sharing agent sessions across devices. For teams adopting it now, the practical guidance is to start from existing Genie budgets and Unity Catalog permissions rather than creating parallel identities: the cost record already lands in the billing tables that finance and platform teams report from.

## References

- Product announcement: [Genie Code CLI documentation](https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai)
