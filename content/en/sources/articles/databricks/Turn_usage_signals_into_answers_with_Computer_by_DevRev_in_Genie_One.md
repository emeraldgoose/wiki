---
title: "Turn usage signals into answers with Computer, by DevRev, in Genie One"
description: "Computer, by DevRev, joins Genie One as an MCP server in Databricks Marketplace: a 150+ system knowledge graph sits next to governed data, so 'why did usage drop 35%?' gets evidence-cited answers with scoped permissions and audit logging."
tags: [source, databricks, genie, mcp, customer-success, agentic-ai, en]
locale: en
source_url: "https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one"
blog: databricks
published_date: 2026-12-14
---

# Turn usage signals into answers with Computer, by DevRev, in Genie One

**Source**: [databricks](https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one) · **Published**: 2026-12-10

## Overview

A dashboard can show that a customer's usage dropped 35%; it cannot say whether something broke or the customer simply changed how they work. That part of the story lives in other systems — tickets, issues, engineering updates — and assembling it has meant bouncing between dashboards, ticketing systems, engineers, and spreadsheets until a week is gone. Computer, by DevRev, available as an MCP server in Databricks Marketplace, brings that context next to the number inside Genie One: installed once in Unity Catalog, called by Genie whenever a question needs the work behind the metric.

Computer is an AI teammate that reconciles 150+ systems of record (CRM, support, ITSM, ticketing, code, chat) into a single organizational knowledge graph, with shared memory that retains context across users, teams, and applications. Its MCP server exposes that live context to Genie One, so a question is answered from the live state of the business rather than a stale snapshot.

## Key points

- The worked example is the pitch: Genie One confirms a 35% API-request drop for Brightwater Health from the approved usage source (totals, change, two windows — no guessed cause); Computer's MCP server then surfaces the account's live work — an open ticket (TKT-8, webhook deliveries delayed 30+ minutes), its owner, and the linked engineering issue (ISS-14) — without exporting anything into the lakehouse.
- Evidence-respecting reasoning: the agent notes that six other accounts with no webhook ticket fell the same way and Brightwater's webhook traffic did not fall disproportionately — so the data neither confirms nor rules out a link. It cites records and proposes four concrete next steps (compare the seven accounts, question the issue owner, confirm with the customer's account owner, keep weekly ticket updates).
- Guardrails: every record is scoped to the connection's configured permissions; the agent states plainly it changed nothing in DevRev; actions needing human judgment (refunds, account changes) stay with people.
- Governance: access goes through Unity Catalog permissions, and MCP calls appear in Databricks audit logs — who called which tool, when.
- Reported impact: teams act on measured changes the same day with evidence-cited answers; DevRev reports Computer resolves up to 60% of IT tickets automatically and a 70% AI resolution rate in a 200,000-query proof of concept (BILL).

## Details

The most instructive part of the post is the reasoning discipline in step 3. An agent handed a correlation (ticket exists, usage fell, timing overlaps) would be tempted to narrate causation. Instead, the example walks through the counter-checks: other accounts fell without the ticket, and the affected endpoint did not fall disproportionately — so the evidence is genuinely inconclusive, and the agent says so, with citations, then proposes next steps that would disambiguate. That is the difference between an answer generator and an analyst: refusing to conclude beyond the evidence, while still making the conclusion actionable.

The architecture pattern is also notable for lakehouse teams. The customer's usage data stays in Databricks; the ticketing context stays in DevRev; the MCP boundary keeps them joined at question time rather than merged at rest. No reverse-ETL copy of tickets into the lakehouse, no stale snapshots — the knowledge graph is the live join partner. Permissions flow through Unity Catalog (EXECUTE on the MCP service, per-tool exposure choices in Unity Gateway), and the audit trail lands in Databricks logs, so the integration inherits the lakehouse's existing governance rather than creating a parallel one.

The team-by-team table (customer success reading tickets behind usage drops, support leadership reading known issues behind repeat contacts, engineering reading affected accounts behind incidents) shows the intended reuse: one context integration, many analytical questions. The setup story is deliberately admin-only — install from Marketplace, authenticate DevRev, grant EXECUTE, choose exposed tools — so business users never configure anything.

## References

- Original article: [databricks](https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one)
