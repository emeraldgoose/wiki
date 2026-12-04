---
title: "How OpenAlex went from week-long batches to daily releases on Databricks"
description: "OpenAlex rebuilt its entire catalog pipeline on Databricks, turning five-to-seven-day batch fixes into a nightly job that ships a dozen changes a day and serves a billion API lookups a month."
tags: [source, databricks, data-engineering, lakebase, postgres, en]
locale: en
source_url: "https://www.databricks.com/blog/how-openalex-went-week-long-batches-daily-releases-databricks"
blog: databricks
published_date: 2026-12-05
---

# How OpenAlex went from week-long batches to daily releases on Databricks

**Source**: [databricks](https://www.databricks.com/blog/how-openalex-went-week-long-batches-daily-releases-databricks)
**Published**: 2026-12-03

## Overview

OpenAlex is a nonprofit that maintains a free, open catalog of scholarly work. Its dataset covers 445 million research works — journal articles, books, datasets and other outputs — linked to 98 million authors, 151,000 institutions and 277,000 journals and sources, with roughly 3.7 billion citation links between them. Because the API is free and the full dataset is downloadable from Amazon S3 every quarter, OpenAlex has become everyday research infrastructure: universities, research agencies, ranking organizations and enterprise users build on it, and some institutions have dropped paid citation databases in favor of it. API traffic grew from 115 million calls a month in March 2024 to more than a billion.

That scale made timeliness the hard problem. The old pipeline ran on a Python application backed by two Postgres databases holding about 9 TB; worker processes pulled records from queues and pushed them into Elasticsearch in batches. It kept up with daily inflow, but any improvement touching a large slice of the catalog — re-matching author affiliations or correcting a source's metadata — could take five to seven days to run through the pipeline. User-reported fixes took two weeks or more, and reader-submitted curations could take months.

Databricks rebuilt the backend in a project called Walden, launched in November 2025. The new design treats the catalog as a whole: one nightly job ingests and matches incoming records, rebuilds tables from source where that is practical, runs a set of safety checks, and publishes the results the next morning. The gains are measured in days versus minutes and in how routine large corrections have become.

## Key points

- The entire pipeline moved from Postgres and Python scripts to Databricks, built on Apache Spark Declarative Pipelines and Lakeflow Jobs managed as a single Declarative Automation Bundle; every table is Delta and governed by Unity Catalog.
- One nightly job now processes all 445 million works in under eight hours, replacing batches that once took five to seven days. What is published is held back until the nightly validation checks pass.
- The team ships roughly a dozen code changes a day: about 1,256 commits in 90 days, deployed to production around eight times a day.
- Lakebase Postgres now serves single-record lookups — 58% of more than a billion requests a month — at about 2 milliseconds each, freeing Elasticsearch for search and filtering.
- Model-based matching improved substantially: choosing the work a record describes is right 99.1% of the time, against 76.9% for a title-matching rule, and the improved matcher found 17.3 million duplicates that are now merged.
- A dozen safety checks, such as lost abstracts, institutions or citations, abort publication when anything moves unexpectedly; one run republished 65 million works in 9.3 hours.

## Details

Walden was launched in November 2025 and added more than 190 million works on its first day. Pipelines are defined in one Declarative Automation Bundle: large daily sources (Crossref, DataCite, PubMed and more than 12,000 repositories) are ingested incrementally, reading only new and changed records, while whole tables are rebuilt from those inputs wherever the cost is reasonable. The team chose full rebuilds over a fully incremental pipeline because incremental bookkeeping adds complexity that can hide stale data; rebuilding from source means a rule change reaches the whole catalog by morning. After matching, only about 9 million works — roughly 2% of the catalog — are pushed to Elasticsearch and Lakebase each night.

The safety layer is what makes continuous shipping possible. About a dozen checks verify that research works did not lose abstracts, institutions or citations; a planned change is sized and cleared in advance by the engineer who owns it, so the checks catch bugs without blocking routine work. Over 90 days the team deployed roughly eight times per day, and since 26 October it has shipped 61 data-bug fixes, each measured on a fixed sample before and after.

AI now runs on nearly every stage. Embeddings from a Qwen3 model, computed in SQL via ai_query, support both search and entity resolution. A nightly GPU job links 165 million affiliation lines to the institutions they name; the matcher names the correct institution for 89% of lines, up from 73%. Since 3 November, models also choose which existing work a new record belongs to when no DOI settles it, and Claude models act as judges over pipeline output through ai_query (about 125,000 requests in the last month). Engineering capacity is concentrated on design: a team of five makes nearly all of these changes with AI coding agents, while engineers set the contracts, matching rules and release safeguards.

The serving split protects the hardest part of the system. Nearly 58% of API requests are simple lookups by OpenAlex ID, DOI or PubMed ID; in July 2026 all of them moved to Lakebase, leaving Elasticsearch free for search. Lookups stayed at about 2 ms, stay free even without an API key, and keep working if the search cluster has trouble, because both paths are fed from the same nightly records.

Resolutest: OpenAlex's own summary

## References

- Original article: [https://www.databricks.com/blog/how-openalex-went-week-long-batches-daily-releases-databricks](https://www.databricks.com/blog/how-openalex-went-week-long-batches-daily-releases-databricks)
