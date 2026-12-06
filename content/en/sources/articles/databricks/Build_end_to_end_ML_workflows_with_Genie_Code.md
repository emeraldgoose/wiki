---
title: "Build end-to-end ML workflows with Genie Code"
description: "A walkthrough of Genie Code across the ML lifecycle in crawl/walk/run: from raw Lending Club data to a working classifier (label engineering excluding 'Current' loans as unlabeled, leakage removal of post-origination columns), through reusable Feature Views and Model Serving deployment, to scheduled retraining and monitoring — Genie Code as a design partner powered by Genie Ontology (Unity Catalog + workspace context)."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code"
blog: databricks
published_date: 2026-12-06
---

# Build end-to-end ML workflows with Genie Code

**Source**: [databricks.com/blog/build-end-end-ml-workflows-genie-code](https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code) · **Published**: 2026-12-03

## Overview

Building a machine learning model is only one part of putting ML into production: data scientists also need to engineer features, track experiments, deploy models, automate pipelines, and monitor performance over time — managing these interconnected workflows often across multiple tools. Genie Code helps data scientists work across the ML lifecycle using natural language: with access to Databricks tools and workspace context it can explore data, build models, identify potential issues, and set up the infrastructure to deploy and operate them — with developers guiding the workflow, reviewing decisions, and iterating.

The walkthrough uses a loan default prediction model on raw Lending Club data (samples/databricks/datasets/lending-club-loan-stats, 145 columns) in three stages: **Crawl** — get from raw data to a working model (explore the dataset, identify leakage, engineer features, train models, track experiments with MLflow); **Walk** — turn an experiment into a deployable ML solution (reusable Feature Views, performance tuning, generated explanations, Model Serving deployment); **Run** — automate and monitor (scheduled retraining, deployment workflows, monitoring for production MLOps).

Why Genie Code for ML: powered by Genie Ontology, it can use context from Unity Catalog and the workspace to understand what data means, how assets relate, and what's already been built — informed recommendations rather than code generated in isolation; and it works across Databricks ML capabilities (MLflow, Feature Store, Model Serving) so developers build continuously from experimentation to deployment and monitoring rather than treating each stage as a separate project. Before building, scout what exists: a prompt asking for existing features, pipelines, models, or notebooks for the problem can surface reusable Feature Views, augmentation pipelines, and comparable models — saving days at larger scale.

The label-engineering finding is the post's diagnostic example: of the six loan statuses, "Current" (122,469 rows) is unresolved outcome and "In Grace Period" is ambiguous — a classifier trained on all 130k rows trains on unlabeled data; Genie Code caught this immediately and excluded both, then mapped the rest. Similarly, of the 145 original columns it removed post-origination payment data (total_pymnt, recoveries, last_pymnt_d — they exist because payments were made), identifiers/unrelated text, hardship and settlement columns (populated only after a loan goes bad), and joint-application fields (mostly null for individual applications) — domain reasoning that distinguishes a usable model from a misleading one, surfacing the temporal-split caveat (single quarter of originations, so random split).

## Key points

- **The three-stage framing.** Crawl (working model) → Walk (deployable solution) → Run (automation + monitoring) — the ML lifecycle as an agentic workflow rather than separate projects.
- **The context advantage.** Genie Ontology (Unity Catalog + workspace graph) grounds recommendations in what exists — with the scout-first prompt pattern for discovering reusable assets.
- **The label-engineering example.** Excluding "Current" (unresolved) and "In Grace Period" (ambiguous) before training — agentic application of problem-specific reasoning, not predefined modeling steps.
- **The leakage example.** Removing post-origination payment data, hardship/settlement columns, and identifiers — domain reasoning that prevents training on features unavailable at prediction time.
- **The trade-off surfacing.** Temporal split vs. random split flagged with reasoning rather than silently chosen.

## Details

### Why the leakage examples are the post's argument

The concrete failure modes the walkthrough demonstrates (unlabeled "Current" rows, post-origination columns) are exactly the ones that produce *misleading* rather than merely weaker models — the audit-failures-before-training pattern that benchmark papers (SpecEngineeringBench, DSPath) identify as the core DS-agent skill. The argument is that Genie Code applies domain reasoning to these decisions (label definition, feature eligibility) rather than executing a fixed pipeline — which is what makes it a design partner: the human reviews and confirms the reasoning, the agent does the data archaeology.

### Why the scout-first step matters at scale

The "scout what already exists" prompt (existing Feature Views, augmentation pipelines, comparable models) is the memory-reuse question from the agentic-robotics taxonomy (what execution can reuse), applied to ML workflows: in larger projects, rebuilding features or models that already exist is days of wasted work — and the ontology-backed discovery is what makes the answer reliable rather than a guess.

## References

- Source: [databricks.com/blog/build-end-end-ml-workflows-genie-code](https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code)