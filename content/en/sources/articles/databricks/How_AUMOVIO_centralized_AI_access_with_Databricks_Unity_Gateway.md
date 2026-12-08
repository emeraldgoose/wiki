---
title: "How AUMOVIO centralized AI access with Databricks Unity Gateway"
description: "AUMOVIO consolidated fragmented LLM access onto Databricks Unity Gateway: one governed entry point with Microsoft Entra ID token exchange, vendor-neutral 1adp-* model aliases, Terraform-managed configuration, and token-based cost attribution."
tags: [source, article, databricks, unity-gateway, ai-governance, cost-management, en]
locale: en
source_url: "https://www.databricks.com/blog/how-aumovio-centralized-ai-access-databricks-unity-gateway"
blog: databricks
published_date: 2026-12-08
---

# How AUMOVIO centralized AI access with Databricks Unity Gateway

**Source**: [Databricks Blog](https://www.databricks.com/blog/how-aumovio-centralized-ai-access-databricks-unity-gateway)

## Overview

As AI adoption grew across AUMOVIO, individual teams developed their own ways to reach large language models — provider integrations in some places, purpose-built gateways in others. Each approach solved a real need, but the variety added complexity to operations, cost attribution, and consistent governance as usage expanded. The team identified four areas to improve: shared visibility into model usage, cost transparency down to a user, team, or use case, simplified operations for provider updates and incidents, and consistent governance for model approvals, logging, and guardrails.

AUMOVIO's cross-functional AI taskforce — drawing in security, data protection, business areas, and IT — decided on one central AI gateway as the shared route for LLM access and governance. Choosing Databricks Unity Gateway came down to a build-versus-buy argument: building an AI gateway is straightforward, but operating one as an enterprise service is a permanent commitment to patching provider APIs, handling incidents, and supporting users. Five arguments settled the decision.

## Key points

- Databricks was already the data platform: 1ADP, the One AUMOVIO Data Platform, runs on Databricks, so model access sits next to governed enterprise data with no new vendor, no new network path to review, and no isolated stack to operate.
- Corporate identity integration: applications present Microsoft Entra ID tokens and reach Unity Gateway through token exchange — no separate accounts, no API keys to distribute. Onboarding a new AI-enabled application takes a permission grant, and access to every model ends automatically when the corporate identity does.
- Governance in one place: model approvals, access policies, usage tracking, and logging sit centrally instead of being reimplemented per application. Payload logging through inference tables is off by default and enabled only with an explicit, approved justification, matching AUMOVIO's data protection agreements.
- Freedom to choose providers: a curated catalog of 1adp-* model aliases routes each alias to Databricks-hosted foundation models, Google Vertex AI, Azure OpenAI, AWS Bedrock, or others. Re-pointing an alias to a different provider or a newer model requires no consumer to change a line of code.
- Infrastructure as code: Terraform expresses the endpoints behind each alias, the provider each model routes to, the fallback order when a provider degrades, rate limits, and per-endpoint guardrails. Changes are reviewed, versioned pull requests, reproducible across environments.

## Details

- Cost attribution and chargeback: every user assigns token consumption to a personal cost center or a project, pipelines join that assignment with Databricks system tables, and dashboards show which models are used, by whom, how consumption develops, and what it costs — giving budget owners near-real-time spend visibility.
- A curated model catalog is the single source of truth for which models are approved, what they map to, and which consumption tier they run in; teams still test their applications against the model they choose but no longer build infrastructure to reach it.
- One infrastructure, two audiences: the 1ADP AI App runs on the same gateway and gives employees governed no-code AI access, while developers get an OpenAI-compatible endpoint they can point compatible agentic coding tools at.
- Next phase: sharing agents inside 1ADP projects and connecting knowledge sources, web search, and other tools through managed and bring-your-own MCP connections — which raises governance questions about what an agent may retrieve, which tools it may call, and whose permissions it acts under.
- Lessons learned: involve security, data protection, business areas, and IT in the operating model; price the decade rather than the prototype when comparing build to buy; and build only what genuinely encodes how the company works — for AUMOVIO the cost attribution, model catalog, and employee-facing AI App, not the gateway itself.
