---
title: "Understanding and optimizing materialized views in Amazon Redshift"
description: "How Amazon Redshift materialized views trade storage and refresh compute for fast reads, and how to optimize them"
tags: [source, aws-big-data, data-engineering, aws, redshift, performance, analytics, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift"
blog: aws-big-data
published_date: "2026-11-29"
---

# Understanding and optimizing materialized views in Amazon Redshift

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift) · **Published**: 2026-11-19

## Overview

Analytical queries often repeat the same expensive joins and aggregations, and materialized views (MVs) in Amazon Redshift optimize that pattern. An MV pre-computes and stores a query's result, so the expensive work happens at refresh time instead of on every read. A query that would otherwise scan and aggregate large tables becomes a fast lookup of the stored result.

That speed has a running cost. Every MV consumes storage, and every refresh consumes compute, whether or not a query ever reads the result. A well-used MV repays that cost many times over. An MV that refreshes constantly but is not read costs more than it saves. So does one that fully recomputes a hundred million rows to serve a handful of queries.

## Prerequisites

- An Amazon Redshift provisioned cluster or an Amazon Redshift Serverless workgroup with one or more MVs.
- **sys:superuser role**, or the **sys:monitor role**, so the view can read activity in the cluster or workgroup. Without it, the refresh and query activity the view reports covers only your own sessions. Grant it with GRANT ROLE.
- For a non-superuser (such as a sys:monitor user), **USAGE on each schema that contains MVs**, because SVV_MV_INFO only returns MVs in schemas the user can access. Grant it with GRANT USAGE ON SCHEMA.

## The Monitoring Views

The article teaches a set of system views for MV observability:

- **State and staleness**: SVV_MV_INFO (current state, staleness, autorefresh setting, and interval).
- **Dependencies**: SVV_MV_DEPENDENCY (MV-on-MV relationships).
- **Refresh history**: SYS_MV_REFRESH_HISTORY (refresh activity, method, duration).

## Refreshing Materialized Views on External Tables

The article also covers how MV refresh behaves when the MV is built on external tables, where refresh cost and staleness behave differently from native tables.

## Why This Matters

- **The MV tradeoff is explicit**: Storage + refresh compute versus read speed — both sides need monitoring
- **Unused MVs are pure cost**: Staleness and refresh history reveal MVs that nobody reads
- **Dependency awareness**: MV-on-MV chains multiply refresh costs; SVV_MV_DEPENDENCY exposes them
- **Right-sized refresh**: Refresh method and duration history show whether incremental refreshes are working as intended

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift](https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift)