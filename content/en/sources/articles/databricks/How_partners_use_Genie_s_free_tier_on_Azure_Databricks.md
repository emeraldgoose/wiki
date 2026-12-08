---
title: "How partners use Genie's free tier on Azure Databricks"
description: "Every Azure Databricks user gets $10 of free Genie usage each month, with Genie One and Genie Agents free through January 31, 2027. Genie budgets turn cost objections into a rollout plan: $0 thresholds, per-user headroom, group limits, and alert-only controls."
tags: [source, article, databricks, genie, partners, pricing, en]
locale: en
source_url: "https://www.databricks.com/blog/how-partners-use-genies-free-tier-azure-databricks"
blog: databricks
published_date: 2026-12-08
---

# How partners use Genie's free tier on Azure Databricks

**Source**: [Databricks Blog](https://www.databricks.com/blog/how-partners-use-genies-free-tier-azure-databricks)

## Overview

Every Azure Databricks user gets $10 of free Genie usage each month — usage many AI tools charge for — and Genie is built to get cheaper as customers use it. The Genie ontology saves the work the whole company has already done instead of redoing it for every question, and smart routing with open-weight models keeps lowering the cost of each answer.

Partners advising customers on AI see a familiar pattern: once customers experience what Genie can do, they want it everywhere, in front of every employee, not just a pilot team. What they need next is a path to scale within cost boundaries — some customers block consumption-based AI tools entirely, and others hold off on trials worrying about what happens to costs as usage grows. Genie budgets let admins decide whether anyone spends beyond the free allowance, which turns the cost question into a reason to roll Genie out broadly.

## Key points

- Every identified user gets $10 of free Genie usage each month, resetting on the first. Through January 31, 2027, Genie One and Genie Agents are free for users, so the full $10 goes to Genie Code; after that date the $10 allowance is shared across Genie One, Genie Agents, and Genie Code.
- Three experiences map to three audiences, all governed through Unity Catalog: Genie One is the AI coworker giving every business user instant governed access (the broadest entry point — roll it out org-wide with no per-user setup); Genie Agents are no-code agents where data teams configure trusted data, metrics, and business rules (where partner delivery work lives); Genie Code is the autonomous agent for data engineering, ML, and AI workflows (accelerating partner delivery).
- Genie gets cheaper over time: the ontology keeps company-wide context in governed memory so answers aren't recomputed from raw data, smart routing sends each request to a cost-efficient model that can handle it, and the more people use Genie the more saved context it reuses.
- Genie budgets live in the account console and control only pay-as-you-go usage above the free allowance — they can't remove it. A $0 per-user threshold with Block usage keeps users on the free allowance (Genie Code pauses when exhausted and resumes on the first of the month); a $30 threshold adds headroom; shared thresholds combine a default per-user limit with overrides for specific users or groups; alert-only thresholds watch trends before limits are set.
- Fine print worth telling customers: budgets track spend in near real time but are estimates — actual spend can land slightly above or below the threshold and in-progress requests finish — so budgets are spend control rather than an absolute cap; SQL warehouse compute is billed separately; service principals don't get the free allowance, so automated usage is billed.

## Details

- The recommended posture is starting with spend control instead of a procurement cycle: set the pay-as-you-go threshold to $0, roll Genie out broadly on the free allowance, learn how people actually use it, and add budget only where the value is clear.
- Genie works in Microsoft Teams, Microsoft 365 Copilot, Copilot Cowork, Excel, and Copilot Studio with Unity Catalog permissions applied throughout; the Azure Databricks Genie Plugin, now generally available, gives partners a one-step way into a customer's Teams and Microsoft 365 Copilot environment. Some integrations are in preview and may require additional setup or licensing.
- Plugging Genie into Microsoft 365 Copilot doesn't mean paying twice: Copilot knows what Genie can answer and routes appropriate questions to Genie, avoiding those costs on the Copilot side, and because Genie is consumption-priced with no per-user license there is no second set of user licenses.
- For systems integrators: Genie is a low-friction way into every Microsoft 365 account — open with a broad rollout at $0 pay-as-you-go spend, then build services around it (budget and persona design, Unity Catalog governance, Genie setup, expansion into new use cases).
- For ISVs: if a product works with Unity Catalog data, Genie can bring that governed data into Teams and Copilot for joint customers, connecting AI to existing business workflows.
