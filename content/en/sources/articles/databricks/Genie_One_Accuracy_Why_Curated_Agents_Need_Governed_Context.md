---
title: "Genie One Accuracy: Why Curated Agents Need Governed Context"
description: "How curated Genie agents plus governed business context in Unity Catalog improve text-to-SQL accuracy"
tags: [source, databricks, data-engineering, ai-agents, text-to-sql, governance, en]
locale: en
source_url: "https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context"
blog: databricks
published_date: "2026-11-29"
---

# Genie One Accuracy: Why Curated Agents Need Governed Context

**Source**: [databricks](https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context) · **Published**: 2026-11-19

## Overview

Ask Finance and Underwriting whether the loss ratio improved from 2024 to 2025, and you will get two contradictory answers that are both correct. In a fictional commercial auto insurer built for this test, Finance reported an 8.2 percentage-point deterioration, and Underwriting reported a 1.5 percentage-point improvement. Neither was wrong. Finance tracks the calendar year net of reinsurance, so an adverse reserve development on an older claim shows up in today's numbers. Underwriting looks strictly at the policy year, gross of reinsurance and excluding catastrophes, because that's the base for pricing decisions.

The SQL can be perfectly correct and still produce an answer that doesn't make sense for the person asking. The challenge is knowing which business definition to apply when the same term has several meanings.

## The Test Setup

Across 125 questions about the fictional insurer, four configurations were compared:

- **Tables only**: No agents and no governed context in Unity Catalog.
- **Curated agents**: Each agent had its team's definitions, business rules, and documents.
- **Governed layer, no agents**: Metric Views, certification, Domains, Subdomains, and Pages in Unity Catalog, with no Genie Agents.

## Findings

- Databricks Genie One is most accurate when it uses curated Genie Agents together with modeled knowledge — the governed business context defined in Unity Catalog.
- Agents and the governed layer fix different problems. Metric Views, Domains, Subdomains, and Pages help Genie One answer definition questions that would otherwise rely on tribal knowledge, while agents are needed for questions beyond what static definitions cover.
- Define each business measure once, in a certified Metric View, and use a Page to explain when it applies. In a separate change test, updating one Metric View and its Page moved all 12 related Genie One answers to the new definition — a one-place fix.

## Why This Matters

- **Definition correctness beats SQL correctness**: The right business definition is the hard part of text-to-SQL accuracy
- **Governed context scales**: A definition fixed once in a Metric View propagates to every answer
- **Agents and governed layers are complementary**: Static definitions answer definition questions; agents handle the rest
- **Tribal knowledge becomes modeled knowledge**: Pages and certification capture what used to live in analysts' heads

## Source

- **Original Article**: [https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context](https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context)