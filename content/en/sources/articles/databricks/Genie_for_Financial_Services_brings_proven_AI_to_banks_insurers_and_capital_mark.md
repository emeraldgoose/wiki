---
title: "Genie for Financial Services brings proven AI to banks, insurers and capital markets"
description: "Databricks launches the first Genie for Industries offering: five finance-specific Context Engines that connect industry ontologies and benchmark questions to governed data in Unity Catalog."
tags: [source, databricks, data-engineering, ai-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/genie-for-financial-services"
blog: databricks
published_date: 2026-12-11
---

# Genie for Financial Services brings proven AI to banks, insurers and capital markets

**Source**: [databricks](https://www.databricks.com/blog/genie-for-financial-services)
**Date**: 2026-12-10

## Overview

Financial institutions run on a small number of definitions that every downstream report has to respect. Two banks can both report net interest margin to two decimal places and still compute it differently, because the adjustments differ, the source systems differ, and the person who signs off differs. A general-purpose assistant that knows how to *calculate* a metric from documentation therefore cannot reliably produce the number the finance function will accept. When a figure feeds a credit decision, a capital calculation, or a compliance filing, an approximation is not good enough — the answer is expected to be traceable to a source table and defensible in front of risk committees.

Genie for Financial Services, the first offering in the planned Genie for Industries line, targets that gap. Rather than shipping another generic skill file, it packages industry ontologies together with agents and benchmark questions for specific workflows. Each Context Engine maps reference definitions and metrics from an industry ontology onto the customer's governed data in Unity Catalog, so the agent answers with the customer's own definitions and with a lineage trail back to the underlying records.

## Key points

- **Five Context Engines for core workflows.** The launch covers credit risk, finance and treasury, anti-money laundering (AML), insurance underwriting, and investment research. Customers pick the engines that match their teams and start with the workflows they already have.
- **Reference definitions, not generic prompts.** Each engine contains a reference ontology for a financial domain: industry definitions and metrics, benchmark questions with expected answers, and the skills and data connections needed for that use case. A skills file can teach an agent how to compute a metric; a Context Engine additionally maps that metric to the firm's own tables and tests the agent before go-live.
- **Answers trace to governed data.** Genie runs inside the customer's Databricks environment and answers under the customer's existing Unity Catalog permissions, lineage, and audit controls. Users see only what their permissions allow, and each answer shows the definition used plus a trace to the source data.
- **Usable data beyond the company's own.** Answers can be enriched with licensed data from ten leading financial services data providers, broadening coverage where internal data is incomplete.
- **A portability mechanism for metrics.** Where a firm's definition of net interest margin, NPL ratio, or loss ratio differs from the reference engine, the firm's definition wins: metric views live in Unity Catalog and the team can adjust formulas, dimensions, or institution-specific filters.

## Details

The evaluation loop is built into the deployment path. After choosing Context Engines in the Databricks Marketplace, a customer installs them with Genie Code, which automatically maps the reference definitions to the customer's tables. Domain experts then review and approve the proposed mappings; the team runs the bundled benchmark questions against real data and confirms the expected answers; only then is the Genie Agent handed to the business team and wired into existing research, prioritization, and approval workflows. That sequencing matters in regulated settings: the benchmark step makes "does this agent produce the numbers we can defend?" a testable question rather than a matter of trust.

Each Context Engine is, concretely, a reference ontology for one financial domain. It combines industry definitions and metrics, a mapping layer to trusted data, benchmark questions with expected answers, and the skills and data connections for the use case. Installing the Genie Code skill seeds a definition-to-table mapping in the customer's Unity Catalog; the customer's team then owns those metric views and can revise them. The post's FAQ makes the ownership model explicit: the answer is calculated from the customer's data, not from a model's general knowledge, and the definition displayed with the answer is the one the customer approved.

Security and data handling follow the same pattern. Genie executes within the customer's environment and respects Unity Catalog permissions, lineage, and audit controls; users see only what their permissions allow. Databricks also notes that contextual definitions can be combined with licensed third-party datasets for the ten provider integrations, which is where cross-industry benchmarking data enters.

The post frames financial services as the beginning rather than the end. Offerings for manufacturing, retail, healthcare, and life sciences are planned for January 2027, each backed by an expanding library of Context Engines and by forward-deployed engineering services for rapid deployment and customization. For teams evaluating now, the entry point is the Databricks Marketplace listing plus an account team conversation for a first deployment.

## References

- [Genie for Financial Services announcement](https://www.databricks.com/blog/genie-for-financial-services)
