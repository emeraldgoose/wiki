---
title: "How to implement data retention policies with Auto-TTL"
description: "Auto-TTL turns data retention into one line of SQL on Unity Catalog managed tables: declare DELETE ROWS N DAYS AFTER a date column and Predictive Optimization runs DELETE, PURGE and VACUUM in the background — with a concrete timing model for hard deletion deadlines."
tags: [source, databricks, unity-catalog, governance, data-lifecycle, en]
locale: en
source_url: "https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl"
blog: databricks
published_date: 2026-12-15
---

# How to implement data retention policies with Auto-TTL

**Source**: [databricks](https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl) · **Published**: 2026-12-14

## Overview

Every table eventually needs a retention rule. Regulations such as the EU's General Data Protection Regulation limit how long personal data may be kept, storage costs grow with every row kept past its useful life, and stale records add noise for the analysts and AI agents that query them. Deciding how long to keep data is the easy part; enforcing it is what hurts. The usual pattern is a scheduled DELETE job per table, a VACUUM schedule behind it so the files actually leave storage, and someone who notices when either one fails. Across thousands of tables with different rules, that becomes a second set of pipelines to build and maintain.

Auto-TTL, generally available since June 2026, replaces those jobs with a declared policy: rows in Unity Catalog managed tables are deleted a set number of days after the value in a chosen DATE or TIMESTAMP column. Predictive Optimization then runs the deletion machinery in the background — no cleanup pipeline to write or schedule. Since its release, hundreds of customers have used it to clean up petabytes of data; Yottaa's CTO reports hundreds of terabytes cleaned and a clearer, more reliable way to define and enforce record-retention policies.

The capability covers Unity Catalog managed Delta Lake tables, managed Apache Iceberg tables, and streaming tables in Spark Declarative Pipelines. It is not supported on materialized views or external tables — though an external table can be converted in place with `ALTER TABLE ... SET MANAGED`, keeping its name, permissions and history, with catalog commits letting external engines keep writing safely after conversion.

## Key points

- One line of SQL: `ALTER TABLE ... DELETE ROWS 30 DAYS AFTER created_at` (or the same clause at `CREATE STREAMING TABLE` time) sets the whole policy; `SHOW TBLPROPERTIES` confirms it via the `autottl.expireInDays` and `autottl.timestampColumn` properties, and `ALTER TABLE ... DROP ROW DELETION` removes it.
- Requirements are short: a Unity Catalog managed table, Predictive Optimization enabled (on by default — turning it off for a table stops Auto-TTL there), MODIFY permission, and Databricks Runtime 17.3 or above to set a policy (earlier runtimes can still read and write such tables).
- Both halves of deletion are automated: after a row expires, Predictive Optimization runs DELETE, then VACUUM; on tables with deletion vectors it runs PURGE in between to rewrite files without the deleted rows.
- Timing is asynchronous by design: DELETE and VACUUM can each lag up to three days, and the deleted-file retention duration (seven days by default) keeps deleted rows reachable through time travel in between — so a 30-day policy does not mean the data is gone on day 30.
- For a hard deletion deadline, work backwards: `expiration_days = target_days − 6 − deleted_file_retention_days`. To clear storage within 30 days at default retention, set the policy to 17 days.
- Everything is observable: the `system.storage.predictive_optimization_operations_history` system table records every DELETE, PURGE and VACUUM operation including failures and estimated DBU consumption, and DESCRIBE HISTORY lists the same operations per table.

## Details

The operational model matters more than the syntax, and the post is precise about it. A row with time-column value t passes through four phases before its files are gone: expiry, DELETE, the deleted-file retention window, and VACUUM. Because DELETE and VACUUM each run asynchronously with up to three days of lag, and the seven-day retention window sits between them, data is physically removed up to six days plus the deleted-file retention duration after expiration — up to 13 days after expiry under defaults. The formula for compliance-minded readers follows directly: subtract that worst-case window from the target deadline when choosing the expiration period, and confirm actual deletions with the monitoring query rather than trusting the nominal number.

The monitoring story is the other half of the design. The system table covers not just successes: failures and estimated DBU consumption are recorded per operation, and the recommended pattern is to create an alert on a query that checks for failed operations, so a stalled cleanup is noticed rather than assumed. The post includes a ready-to-run query that joins the operations history against the distinct set of tables with recent DELETEs, returning the full DELETE/PURGE/VACUUM trail for the past seven days ordered by start time.

Streaming interplay gets a specific call-out. Auto-TTL deletes appear as data changes to a streaming read, so a stream reading a TTL-managed table must set `skipChangeCommits` or it will fail when rows are deleted. That is the kind of detail that only surfaces in production, and the FAQ puts it next to the permanence-timing question.

The roadmap frames Auto-TTL as the first step toward Predictive Optimization managing the full data lifecycle: tag-based policies that set retention across many tables at once, more expressive expiration rules, automated policy recommendations, archival and tiering for data that must be kept but is rarely read, and Auto-TTL observability in Governance Hub. The suggested way to start is deliberately small — pick one table with a clear retention rule, add the policy with `ALTER TABLE ... DELETE ROWS`, and watch the system table over the following days.

## References

- Original article: [databricks](https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl)
