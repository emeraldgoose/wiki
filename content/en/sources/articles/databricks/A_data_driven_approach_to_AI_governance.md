---
title: "A data-driven approach to AI governance"
description: "Databricks' AI governance practice, informed by its own 12,000-employee deployment: unified observability (Unity Gateway dashboards + trace table with ABAC), AI tracing that found seven MCP server bugs costing ~$499K/year in tokens and 12,000 hours of wait time (fixed in ~1 hour), real-time developer spending visibility (ug usage), Omnigent per-task spending limits, budgets + Smart Routing (−30% task cost at comparable quality), and trace-informed contextual security policies."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/data-driven-approach-ai-governance"
blog: databricks
published_date: 2026-12-06
---

# A data-driven approach to AI governance

**Source**: [databricks.com/blog/data-driven-approach-ai-governance](https://www.databricks.com/blog/data-driven-approach-ai-governance) · **Published**: 2026-12-03

## Overview

AI is now a resource every company must manage, like compute or energy — the difference being how quickly it arrived. Coding agents spread across engineering teams in months, and many enterprise AI cost graphs look like hockey sticks. CFOs want to know what's spent and what it buys; engineering leaders want developer productivity with sustainable costs; CISOs want to know what data agents can access, what they can do, and what risks they introduce. Databricks' own experience (12,000+ employees): the initial focus was adoption, but some of the heaviest AI users were also among the most productive engineers — simply restricting consumption would work against the productivity gains. The practice: use data on AI usage, costs, performance, and agent behavior to inform decisions on budgets, model selection, agent configurations, and security policies — the lessons shaping Unity Gateway, the enterprise AI gateway and control plane centralizing access, cost management, observability, intelligent routing, and policy enforcement across models, agents, MCP servers, and skills (including those hosted outside Databricks).

The pillars: **Measure and monitor** (unified observability across models and agents — usage/fragmentation across providers needs a governed system of record; out-of-the-box dashboards across users/models/providers/harnesses). **AI tracing to identify and eliminate waste** (requests/responses/tool calls in a unified trace table with ABAC protection for sensitive information; Genie used to uncover inefficiencies — uncached context, failed tool calls, expensive frontier models on routine tasks; the headline: seven MCP server bugs responsible for an estimated $499,000 in annual token costs and 12,000 hours of engineering wait time, fixed in ~1 hour; Unity Gateway Insights automating the analysis — waste ranking, cost-reduction recommendations from fixing recurring MCP errors to routing routine tasks to efficient models and turning repetitive workflows into shared skills). **Developer empowerment** (real-time spending visibility in the terminal — `ug usage` tracking consumption against monthly budgets and daily limits; central configuration/distribution of approved models, MCP servers, skills, and settings across coding agents; Omnigent's per-task/sub-agent spending limits — set a $10 budget, agent pauses and notifies when reached). **Cost and security policies** (Unity Gateway budgets — shared and per-user, multi-threshold alerts, enforcement across hosted and external providers; cost-per-successful-task optimization — with a new flagship model launching roughly weekly since May 2026, internal coding-agent benchmarking on real PRs found lowering reasoning effort and lighter harnesses cut costs ~50% at comparable quality; Smart Routing −30% average task cost at quality comparable to the most expensive model; trace-informed contextual security — traces uncovered agents downloading packages from untrusted repositories, and policies that account for what an agent did earlier in the session).

## Key points

- **The framing.** AI as a managed resource with governance decisions driven by usage/cost/performance/behavior data — restricting consumption alone works against productivity (the heaviest users were the most productive).
- **The trace payoff.** Seven MCP server bugs = ~$499K/year tokens + 12,000 hours wait, found via trace analysis, fixed in ~1 hour; Insights automates waste ranking and recommendations.
- **The developer controls.** Terminal-level spending visibility (`ug usage`), centrally distributed approved models/servers/skills, Omnigent per-task budgets with pause-and-notify.
- **The optimization findings.** Reasoning-effort + harness choice ≈ 50% cost reduction at comparable quality (internal PR benchmark); Smart Routing −30% task cost; optimization measured by cost-per-successful-task, not token price.
- **The security use.** Trace analysis surfacing risky behaviors (untrusted package downloads) and session-aware policies beyond allow/deny.

## Details

### Why the MCP-bug example is the post's argument

The $499K/12,000-hour finding is the concrete proof that AI governance is a *data* discipline rather than a policy document: the waste was structural (recurring tool-call failures burning tokens and waiting on humans), invisible in aggregate dashboards, and findable only in traces. The one-hour fix — and the fact that the fix came from reading agent behavior rather than from a security or cost policy — is what distinguishes "governance as observability + routing + budgets" from "governance as restriction."

### Why cost-per-successful-task is the right unit

Token prices don't compare models or configurations fairly (a cheap model failing the task costs more than an expensive one succeeding). The internal benchmark's finding (lighter harnesses + lower reasoning effort ≈ 50% savings at comparable quality) and Smart Routing's −30% are both measured in the task-successful unit — the same evaluation logic as the Try-Again-eval post (rankings change under iteration), applied to cost: the configuration that looks expensive per-token may be cheapest per-solved-task.

## References

- Source: [databricks.com/blog/data-driven-approach-ai-governance](https://www.databricks.com/blog/data-driven-approach-ai-governance)