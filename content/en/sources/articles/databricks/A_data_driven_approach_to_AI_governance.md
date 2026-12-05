---
title: "A data-driven approach to AI governance"
description: "How Databricks uses usage, trace and benchmark data to set AI budgets, route models and enforce contextual security policies across agents, and why uniform spending limits fail at enterprise scale."
tags: [source, databricks, ai-governance, cost-optimization, en]
locale: en
source_url: "https://www.databricks.com/blog/data-driven-approach-ai-governance"
blog: databricks
published_date: 2026-12-06
---

# A data-driven approach to AI governance

**Source**: [A data-driven approach to AI governance](https://www.databricks.com/blog/data-driven-approach-ai-governance) — Databricks Data + AI Foundations · **Published**: 2026-12-03

## Overview

Enterprise AI investment has grown to the point where finance, engineering-security and platform teams all see the same graph but draw different conclusions from it. Coding agents spread through engineering organizations within months, and many companies now watch AI spend curve upward like a hockey stick. CFOs need to know what the money buys, engineering leaders need productivity gains that stay affordable, and CISOs need a clear picture of which data agents touch and which actions they can take. Databricks describes its own situation: with more than 12,000 employees, adoption climbed fastest among some of the most productive engineers, so blanket restrictions would have punished exactly the behavior the company was trying to encourage.

The article's argument is that governance has to become empirical rather than declarative. Instead of setting one flat quota per team, Databricks draws on four kinds of telemetry — usage, cost, performance and agent behavior — to decide budgets, model selection, agent configuration and security policy. That operating model was generalized in Databricks Unity Gateway, described as an enterprise AI gateway and control plane that centralizes access, cost management, observability, intelligent routing and policy enforcement across models, agents, MCP servers and skills, including ones hosted outside Databricks. The name given to the underlying discipline is deliberately unglamorous: govern AI the way any expensive shared resource is governed, with measurement and feedback loops rather than fixed rules alone.

The concrete case studies make the premise plausible. Starting from its own traces, the team found seven broken MCP servers that accounted for an estimated $499,000 of annual token cost plus 12,000 hours of engineering waiting time, and fixed them in about an hour once the traces made them visible. The same instrumentation produced optimizations at the model layer: an internal coding-agent benchmark built from real pull requests showed that lowering reasoning effort and switching to lighter agent harnesses could cut costs by roughly half without hurting quality. Read together, the article is a working example of treating agent telemetry as a first-class operational dataset rather than as a log that is reviewed only when something breaks.

## Key points

- **One system of record for AI usage.** Unity Gateway aggregates dashboards across users, models, providers and agent harnesses, so spend and adoption stop being split across billing exports from every vendor a team happened to adopt.
- **Traces find waste that dashboards miss.** Requests, responses and tool calls land in a unified trace table protected by attribute-based access control (ABAC); the Databricks team used such traces to expose seven MCP server defects generating roughly half a million dollars of annual token spend and 12,000 hours of waiting, then repaired them in a single hour.
- **Cost per successful task beats token price.** Benchmarking on real pull requests showed that reduced reasoning effort plus lighter harnesses cut cost by about 50% with no quality regression; Unity Gateway Smart Routing delivered more than 30% lower average task cost at quality comparable to the most expensive model in the evaluated set.

## Details

### Observability and tracing

Unity Gateway collects requests, responses and tool calls into a single trace table rather than leaving each agent's logs in a separate console. Attribute-based access control lets administrators decide who may inspect which parts of those traces, which the article treats as a precondition for using traces to hunt waste. On top of the raw data sits Unity Gateway Insights, which asks Genie to automate the analysis: teams can generate reports that summarize what their engineers are working on, rank sources of token waste, and recommend fixes ranging from recurring MCP errors to routing routine tasks to cheaper models or converting repetitive workflows into shared skills. The seven-bug example is the article's proof that agent-level instrumentation pays for itself once it exposes errors that per-tool logs obscure.

### Developer-level controls

Between the platform telemetry and the organization-wide policy sit controls aimed at individual developers. The Unity Gateway CLI exposes a `ug usage` command that shows consumption against monthly budgets and daily spending limits, so each engineer can see the marginal cost of choosing one model, harness or reasoning setting over another. The same CLI distributes approved models, MCP servers, skills and settings across supported coding agents, which means the governance decision is configured centrally but experienced inside the developer's existing terminal workflow instead of through a separate approval queue.

### Budgets, routing and contextual security

Budgets in Unity Gateway can be shared or per-user, with alerts configured at several thresholds and hard spending limits enforced automatically. The article contrasts this with task-level limits implemented in Omnigent, Databricks' open-source meta-harness, where a developer can start an agent on a task with a $10 ceiling; when the agent reaches it, execution pauses and the developer decides whether to authorize more spend. On security, the piece moves beyond static allow-or-deny lists: an agent that has already read customer data containing PII may need permission to write to an external blog, while an agent working only with public data could reasonably be allowed the same action. Calendars of policy here depend on session history; Omnigent's contextual rules together with Unity Gateway's guardrails and runtime policies implement that idea.

### Keeping model choices current

The closing operational section is about cadence. Databricks' AI Index, cited in the article, reports a new flagship proprietary or open-weight model roughly every week since May 2026, which makes any static model allow-list obsolete within a quarter. The recommended routine is to benchmark models, harnesses and reasoning settings on representative work and only then change defaults — judging outcomes by cost per successful task rather than sticker price per token. The internal PR benchmark described above is exactly that loop: measure, tune reasoning effort and harness choice, observe roughly halved costs at comparable quality, and fold the winning configuration into default agent settings.

## References

- Article: [A data-driven approach to AI governance](https://www.databricks.com/blog/data-driven-approach-ai-governance) (Databricks Data + AI Foundations, published 2026-12-03)
- Related webinar: *Govern AI Spend at Scale: A Data-Driven Approach to AI Governance* (available on demand with Databricks co-founder and CTO Matei Zaharia and AI Product Director Kasey Uhlenhuth)
