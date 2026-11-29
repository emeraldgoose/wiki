---
title: "Genie ZeroOps, now in public beta: An autonomous agent that fixes data pipelines, with lessons from 80,000 customer issues"
description: "An autonomous agent that detects, investigates, verifies, and resolves data pipeline issues, now in public beta"
tags: [source, databricks, data-engineering, ai-agents, data-quality, pipelines, en]
locale: en
source_url: "https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer"
blog: databricks
published_date: "2026-11-29"
---

# Genie ZeroOps, now in public beta: An autonomous agent that fixes data pipelines, with lessons from 80,000 customer issues

**Source**: [databricks](https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer) · **Published**: 2026-11-19

## Overview

In June Databricks introduced Genie ZeroOps, an autonomous agent that detects, investigates, and resolves data pipeline issues, such as upstream schema changes or data quality anomalies. Based on extensive private preview testing with hundreds of customers, new features help data teams triage issues faster — including inbox sharing, notifications, one-click PR creation, and the ability to add custom business instructions to follow specific company workflows. Genie ZeroOps is now available in Public Beta, and a workspace admin can turn it on from the workspace Previews page.

Data engineering teams are underwater, managing many thousands of pipelines a day. Some pipeline failures are easy to find and fix — a job fails, a pipeline update errors out, and someone gets paged. Others are silent: data keeps flowing but is wrong, stale, or incomplete.

## Built from 80,000 Issues

- Genie ZeroOps is built and refined from observations across over 80,000 customer pipeline issues.
- Direct access to Unity Catalog, metadata, and pipeline lineage powers its autonomous resolution engine.
- New team collaboration and one-click PR capabilities are now live for any workspace to enable in open beta.

## How ZeroOps Triages a Pipeline Issue

- **Detect**: Continuously monitor jobs, pipelines, and tables for failures. Detect both hard job failures with jobs monitoring and silent data freshness and completeness issues with data quality monitoring.
- **Investigate**: Gather context across logs, source code, table metadata, and lineage. Run SQL queries to pinpoint root causes, recommend fixes, and prioritize insights by downstream impact.
- **Verify**: Test proposed fixes using unit tests and dry runs in a sandbox to safely validate hypotheses before applying changes.

## FAQ Highlights

The article addresses common questions:

- **Can Genie ZeroOps make direct changes to my pipeline?**
- **How does ZeroOps detect silent data quality issues?**
- **How is ZeroOps different from asking a coding agent like Claude Code to debug a failure?**
- **What data does ZeroOps read, and where is it processed?**
- **Can I stop ZeroOps from alerting me about expected failures?**

## Why This Matters

- **Silent failures are the hard class**: Freshness and completeness monitoring catches what paging misses
- **Sandbox verification first**: Fixes are validated with tests and dry runs before touching production
- **Organizational knowledge as instructions**: Custom business instructions encode company workflows into the agent
- **Lineage-powered root cause**: Unity Catalog metadata and lineage make autonomous investigation tractable

## Source

- **Original Article**: [https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer](https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer)