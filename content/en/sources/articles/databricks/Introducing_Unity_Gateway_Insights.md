---
title: "Introducing Unity Gateway Insights"
description: "Unity Gateway Insights uses Genie to automatically analyze millions of agent traces alongside business data and ontology, surfacing token waste: recurring MCP errors, frontier models on simple tasks, and repeated workflows worth turning into shared skills."
tags: [source, article, databricks, unity-gateway, genie, observability, cost-management, en]
locale: en
source_url: "https://www.databricks.com/blog/introducing-unity-gateway-insights"
blog: databricks
published_date: 2026-12-08
---

# Introducing Unity Gateway Insights

**Source**: [Databricks Blog](https://www.databricks.com/blog/introducing-unity-gateway-insights)

## Overview

When teams set out to cut AI costs, they usually start with budgets or cheaper open-source models. Agent traces reveal other opportunities to save. At Databricks, trace analysis surfaced three: offline replays showed no performance gain from upgrading from Opus 4.8 to Opus 5, so Databricks stayed on the cheaper 4.8; fixing common MCP errors recovered an estimated $1.2M in costs a year; and traces showed simple prompts going to expensive models, prompting adoption of Smart Routing.

Unity Gateway Insights turns that kind of investigation into a product. It automatically uses Genie to analyze millions of agent traces alongside your business data and ontology, and surfaces where tokens are being wasted: MCP errors that keep recurring, simple tasks running on expensive frontier models, and repeated workflows worth turning into shared skills — all in the context of your business and under the same governance as your other data.

## Key points

- Reports are generated from AI Gateway > Observability > Insights for the last day, 7 days, or 30 days, and answer: what are people working on, and where can money be saved.
- Workstream analysis compares each workstream's share of sessions with its share of tokens — a workstream with 10% of sessions but 35% of tokens is the first place to look.
- Each kind of waste is ranked by what it costs, each finding links to example sessions you can open, and for repeated workflows Insights writes a prompt you can copy to turn the workflow into a shared skill.
- You can add up to 10 questions of your own to a report and continue the conversation with Genie — for example, which MCP server wasted the most tokens this month and who owns it, producing a ready bug report.
- The $1.2M Databricks recovered came from just seven small bugs in MCP servers: $499K in wasted tokens plus 12,000 hours of engineers waiting on agents; fixing all seven took about an hour.

## Details

- The three kinds of waste Insights reports: MCP Errors & Waste (when a tool call fails, agents retry or work around it until the task gets done, so the session looks successful while you pay for every retry); Inefficient Model Usage (Insights rates task complexity in each frontier-model session and counts the quick, routine ones that Smart Routing can send to a cheaper model); and common workflows to codify (a workflow counts when it recurs in at least three sessions or across two engineers — a shared skill gives agents those steps up front).
- Finding this waste requires a full record of every step of every agent session — inputs and outputs, tool calls, subagents, intermediate steps, latency, and token cost. A standalone gateway records only the requests that pass through it; capturing the rest means instrumenting every coding agent yourself.
- Insights depends on four things a standalone gateway cannot have: every agent traced automatically (the ug CLI turns on each agent's own OpenTelemetry tracing for Claude Code, Codex, or GitHub Copilot, landing traces in the unified trace table — a governed Delta table in Unity Catalog in an open format); a Genie that knows your business through Genie Ontology, writing the SQL and reading sessions with your project names and nuances; scale for millions of traces via Databricks SQL; and lockdown by default — only the table's owner can query traces until admins grant access with Unity Catalog grants and row filters, and Insights reads the table in place so sensitive data is never exported.
- To get started: set up the unified trace table so Unity Gateway records traces, have teams launch their coding agents with the ug CLI, then generate a report from AI Gateway > Observability > Insights.
