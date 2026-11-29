---
title: "Why PostgreSQL 19 shipped late"
description: "The story behind PostgreSQL 19's delayed release — AI-made bug discovery stretched maintainer capacity"
tags: [source, databricks, postgres, open-source, ai, en]
locale: en
source_url: "https://www.databricks.com/blog/why-postgresql-19-shipped-late"
blog: databricks
published_date: "2026-11-29"
---

# Why PostgreSQL 19 shipped late

**Source**: [databricks](https://www.databricks.com/blog/why-postgresql-19-shipped-late) · **Published**: 2026-11-19

## Overview

PostgreSQL 19 is now generally available, and there are some really cool things in it. A companion post walks through what's new in PostgreSQL 19. This post takes a step back: as PostgreSQL contributors, the authors share some backstory on how a major release comes together, and some reflections on PostgreSQL 19 and what made this release different.

## Why the Delay

- **PostgreSQL 19 shipped about a month after the usual September to October window** for major PostgreSQL releases. The delay came from the project's focus on quality.
- **AI made bugs and security issues far easier to find**: Starting around February 2026, CVEs fixed per quarterly update release went from one to four up to 28 by August 2026, and commits back-patched to the release branch rose accordingly.
- **Contributors spent time fixing those bugs that would have gone into reviewing new features.** The project is adapting, and AI scrutiny is a chance to make PostgreSQL better than it's ever been.

## Highlights in PostgreSQL 19

- **REPACK** rebuilds bloated tables while normal reads and writes continue.
- **Query plan advice** lets you stabilize the plan for a critical query without changing application SQL.
- **WAIT FOR LSN** gives you read-your-writes on replicas without polling or arbitrary sleeps.

## PostgreSQL Developers Are Stretched Thin

The release delay is a symptom of maintainer capacity, not neglect: the same volunteer contributors now triage an AI-amplified bug and CVE pipeline alongside feature review. The article frames this as an adaptation period, with AI scrutiny ultimately strengthening the codebase.

## Why This Matters

- **AI changes open-source maintenance economics**: Bug discovery now scales with compute, but review capacity does not
- **Quality over schedule**: The project delayed rather than ship under-analyzed fixes
- **Real user-facing wins**: REPACK, plan advice, and WAIT FOR LSN address long-standing operational pain
- **A signal for every maintainer**: Expect more AI-found bugs in your project and plan review capacity accordingly

## Source

- **Original Article**: [https://www.databricks.com/blog/why-postgresql-19-shipped-late](https://www.databricks.com/blog/why-postgresql-19-shipped-late)