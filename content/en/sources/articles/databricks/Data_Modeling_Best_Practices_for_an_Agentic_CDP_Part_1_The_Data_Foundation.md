---
title: "Data Modeling Best Practices for an Agentic CDP, Part 1: The Data Foundation"
description: "Data foundation design for agent-powered customer data platforms on the Databricks lakehouse"
tags: [source, databricks, data-engineering, cdp, agents, lakehouse, identity-resolution, en]
locale: en
source_url: "https://www.databricks.com/blog/agentic-cdp-data-modeling-data-foundation"
blog: databricks
published_date: "2026-11-29"
---

# Data Modeling Best Practices for an Agentic CDP, Part 1: The Data Foundation

**Source**: [databricks](https://www.databricks.com/blog/agentic-cdp-data-modeling-data-foundation) · **Published**: 2026-11-24

## Overview

A customer saved a jacket to their wishlist on your site 9 days ago. This morning its price dropped 30%. Should you let them know? That depends on your goal. If you want first-time buyers to come back for a second purchase, the alert could help. If you're growing lifetime value and this customer usually pays full price, the discount may cost more than it earns. Whatever the goal, an agent needs six answers about this one person before it makes the call.

## What Stays the Same, and What Changes

An Agentic CDP needs the same data foundation as any CDP. That means the right sources, clean data, one identity per customer, and trusted profiles. What changes is speed: agents decide for one person in seconds, so a gap in freshness or identity shows up immediately in agent decisions.

## The Architecture: Six Steps from Raw Data to Every Channel

1. **Land raw data in bronze**: Agree with your marketing team on the sources each use case needs, then connect them — apps and databases with Lakeflow Connect, event streams with Zerobus Ingest, and partner tables read in place.
2. **Clean in silver**: Normalize emails, phones, and addresses, put timestamps in UTC, put events on one schema, and remove duplicates. Leave identity matching for the next step.
3. **Resolve identity after silver**: Resolve identity once, after silver, then build gold on one canonical ID. Identity resolution creates a persistent canonical_id, and a crosswalk from every source ID. Agents can do the matching, and people review.
4. **Build gold on one canonical ID**: Everything downstream keys on the canonical identity.
5. **Model the gold layer as an entity, attribute tables, and behavior tables**: Separate stable facts from behavioral history.
6. **Omnichannel activation and the feedback loop**: Flag every gold table as batch or event, and land responses back as data. Event tables built as streaming tables, plus engagement and outcomes stored with holdouts, mean you can add trigger-based campaigns and closed-loop measurement.

## Why This Matters

- **Agents amplify data debt**: A per-person, per-second decision surface makes every modeling shortcut visible
- **Identity resolution as a stage, not a guess**: One canonical_id after silver keeps gold consistent
- **Batch vs event labeling**: Explicit flags let agents and pipelines route each table to the right activation
- **Closed loop by design**: Outcomes with holdouts stored as data make measurement a query, not a project

## Source

- **Original Article**: [https://www.databricks.com/blog/agentic-cdp-data-modeling-data-foundation](https://www.databricks.com/blog/agentic-cdp-data-modeling-data-foundation)