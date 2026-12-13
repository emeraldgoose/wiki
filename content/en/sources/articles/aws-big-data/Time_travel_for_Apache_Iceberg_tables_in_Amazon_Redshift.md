---
title: "Time travel for Apache Iceberg tables in Amazon Redshift"
description: "Redshift now queries historical Iceberg snapshots with AS OF TIMESTAMP — one SQL clause replaces versioned rows, scheduled table copies, and split-engine workloads for trend analysis, audit, and reproducibility."
tags: [source, aws-big-data, redshift, iceberg, time-travel, sql, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/time-travel-for-apache-iceberg-tables-in-amazon-redshift"
blog: aws-big-data
published_date: 2026-12-14
---

# Time travel for Apache Iceberg tables in Amazon Redshift

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/time-travel-for-apache-iceberg-tables-in-amazon-redshift) · **Published**: 2026-12-11

## Overview

A warehouse table answers only one question well: what is true now. The moment a team needs what was true last Monday — pending orders at week's end, a metric's trend, the input that produced a model — the table's overwriting updates have already erased it. Amazon Redshift now closes that gap for Apache Iceberg tables with the AS OF TIMESTAMP clause: add it to a table reference and Redshift reads the Iceberg snapshot current at that time.

Iceberg already records every table change as a snapshot, retained until it expires; the new clause lets Redshift read those snapshots directly. The post frames the alternatives teams have been paying for, because each is a workaround with real costs. Versioned rows (valid_from/valid_to columns) preserve history but grow the table and force every pipeline and query to handle the columns correctly. Scheduled copies limit look-back granularity to the copy schedule and store the full table each time. Splitting workloads across engines (Redshift for now, Athena for history) avoids duplication but maintains two query paths whose logic drifts. All three require setup before you know you will need the history — a hard sell for financial reporting, ML reproducibility, and audit trails, the workloads where reconstruction is exactly the point.

## Key points

- Syntax: AS OF TIMESTAMP after an Iceberg table reference, accepting a timestamp literal (session time zone if none given) or a parenthesized expression limited to literals, casts, operators, and IMMUTABLE/STABLE built-ins.
- Snapshot selection: Redshift locates the snapshot current at the specified time and reads it; snapshots are available until they expire per the table's retention.
- Trend queries in plain SQL: a UNION ALL chain of the same aggregate, each branch with its own AS OF TIMESTAMP (DATE_TRUNC('week', SYSDATE) - INTERVAL 'n weeks'), yields week-over-week counts from one query with no extra columns or copies.
- Replaced workarounds: versioned rows, scheduled table copies, and split-engine historical queries — each with storage, engineering, or operational complexity that must be set up before the need is known.
- Use cases: financial reporting, ML reproducibility, audit trails — anywhere "what did this look like on date X" is the question.

## Details

The design decision worth noticing is where the history lives: nowhere new. Iceberg's snapshot mechanism already persists every commit; Redshift's contribution is read-side integration, so historical analysis inherits the table's existing retention and access model. That is why the trend example needs no schema change — the same query shape as a current-state aggregate, with a timestamp clause per branch. DATE_TRUNC('week', SYSDATE) computes each cutoff in the session time zone, and each branch reads only data committed before its cutoff, which is what makes the week-over-week comparison well-defined even for tables updated continuously.

The time-zone semantics matter operationally: a literal without a zone is read in the session time zone, and expressions must be immutable or stable so the engine can evaluate them consistently. Teams porting ad-hoc "reconstruct by date" logic should mind both, since silent zone drift is the classic time-travel bug.

For platform teams, the clause changes the build-vs-buy calculus for three patterns that previously required engineering: bounded look-back windows (no more scheduled Monday copies to answer daily questions), cross-engine consistency (no Athena/Redshift logic split that drifts), and audit reconstruction (no per-table version columns designed in advance). The retention knob moves to Iceberg snapshot expiration — history depth becomes a storage-cost decision per table rather than an architectural commitment.

## References

- Original article: [aws-big-data](https://aws.amazon.com/blogs/big-data/time-travel-for-apache-iceberg-tables-in-amazon-redshift)
