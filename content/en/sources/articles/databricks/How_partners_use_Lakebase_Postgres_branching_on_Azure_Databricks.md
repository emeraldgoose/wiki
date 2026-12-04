---
title: "How partners use Lakebase Postgres branching on Azure Databricks"
description: "Partners are using copy-on-write branches of production Lakebase databases so AI coding agents can debug on real customer data without production access, while fixes still flow through Git and existing compliance workflows."
tags: [source, databricks, data-engineering, lakebase, postgres, en]
locale: en
source_url: "https://www.databricks.com/blog/how-partners-use-lakebase-postgres-branching-azure-databricks"
blog: databricks
published_date: 2026-12-05
---

# How partners use Lakebase Postgres branching on Azure Databricks

**Source**: [databricks](https://www.databricks.com/blog/how-partners-use-lakebase-postgres-branching-azure-databricks)
**Published**: 2026-12-04

## Overview

AI coding agents make the code half of a fix fast: a developer, or an agent such as GitHub Copilot, Genie Code, Claude Code or Codex, can propose a correction in minutes, and every change still moves through a branch, a review and a Git merge. The database underneath that code has no equivalent of those controls. It was designed for people who provision it once, size it for the busiest day and keep it for years, so copying one for a test turns into a project. That gap stalls agent-driven work right at the point where real customer data matters most, adding risk for systems integrators and consultancies delivering AI into customer environments.

The usual workarounds each carry a cost. Debugging on synthetic data is quick but often cannot reproduce the production problem. Waiting for a staging copy means provisioning, masking and loading, and the copy is frequently already stale when it arrives. Asking for production access is not an option security teams will accept — and should not have to. All three trace back to the same design choice: the data lives inside a single database server, so every copy is slow, expensive or off limits.

Lakebase branching removes that trade-off. A lakebase is a transactional Postgres database that keeps its data in object storage, in an open format rather than on one server's disks. Because a branch points at data that already exists instead of duplicating it, a copy of production — with all its real data — is ready in seconds, and new data is written only where something actually changes.

## Key points

- A branch copies production's data, not just its schema, and shares the underlying storage; branches are created instantly regardless of database size and do not slow down production.
- Changes made on a child branch never affect its parent, so teams can keep separate development and staging branches or give each developer or agent its own workspace.
- Idle branches scale to zero — no compute charges — and resume automatically in seconds.
- Lakebase is standard Postgres, fully managed and serverless: existing drivers, ORMs and AI coding tools work without modification, and governance runs through Unity Catalog.
- Azure Databricks Lakebase Postgres reached Public Preview with GitHub Copilot agent mode at Microsoft Build 2026; Databricks' own agent, Genie Code, works with the same branching workflow.
- Documented partners include Thoughtworks (machine configuration changes tested on a branch), DXC Technology (a GenAI competency agent for 130,000 consultants in 70 countries) and Quest (Lakebase Modeler, a marketplace tool for schema design and governance).

## Details

The branching workflow runs entirely across GitHub, Azure Databricks and Lakebase, with no third-party tools or custom infrastructure. It starts when an agent fails in production on some edge case in real data. The developer or the agent branches production; the copy-on-write branch appears in seconds, with no data copying and no changes to production records. The agent connects to the branch, reproduces the issue, finds the root cause and proposes a fix. Everything that happens on the branch stays there. The fix then ships through Git using the deployment and compliance workflows the team already has, after which the branch is deleted. Because the agent debugs against real data but never against the production database, debug cycles can shrink from hours to minutes.

Choosing an agent does not change the workflow. Many enterprise accounts standardize on GitHub Copilot, and branching works natively with it; Genie Code, Databricks' data-focused agent, is free within the standard monthly allowance for every Azure Databricks user and is tuned for pipelines, asset bundles, performance fixes and Unity Catalog-grounded context. Partners can use both — Genie Code for Databricks-side data engineering and another agent for the broader application stack — without rewriting the branching steps.

The qualities that matter operationally are isolation and speed of the branch itself. A branch carries real rows rather than an empty schema, shares storage with its parent, and writes only deltas, so creation cost does not grow with database size. Full isolation means a child's changes never leak upward; scale-to-zero keeps idle branches free of compute charges while keeping restore times in seconds. On the production side, Lakebase keeps native full-text, vector and hybrid search for AI retrieval, offers a 99.99% uptime SLA for zone-redundant high-availability endpoints, and is governed through Unity Catalog.

For partners, the value proposition is both technical and commercial. Systems integrators gain a concrete answer to the biggest objection on AI agent projects: developers get real data, production stays locked down, and every fix still passes the controls the customer already trusts. Independent software vendors get safe test and release cycles built into the product. In practice, the shared pattern across engagements is the same — move agent work onto a branch of real data, keep production untouched, and let the existing Git and compliance process own the merge.

## References

- Original article: [https://www.databricks.com/blog/how-partners-use-lakebase-postgres-branching-azure-databricks](https://www.databricks.com/blog/how-partners-use-lakebase-postgres-branching-azure-databricks)
