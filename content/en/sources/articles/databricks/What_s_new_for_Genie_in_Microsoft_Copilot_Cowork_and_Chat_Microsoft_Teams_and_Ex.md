---
title: "What's new for Genie in Microsoft: Copilot Cowork and Chat, Microsoft Teams, and Excel."
description: "Genie brings governed business context into Microsoft tools: the Databricks Genie app for Teams is generally available, the Azure Databricks Genie plugin connects Copilot Cowork and Chat to Genie One, the Excel Add-in answers in plain English with citations, and Copilot Studio can delegate to Genie Agents."
tags: [source, article, databricks, genie, microsoft-teams, excel, copilot, en]
locale: en
source_url: "https://www.databricks.com/blog/whats-new-genie-microsoft-copilot-cowork-and-chat-microsoft-teams-and-excel"
blog: databricks
published_date: 2026-12-08
---

# What's new for Genie in Microsoft: Copilot Cowork and Chat, Microsoft Teams, and Excel.

**Source**: [Databricks Blog](https://www.databricks.com/blog/whats-new-genie-microsoft-copilot-cowork-and-chat-microsoft-teams-and-excel)

## Overview

Most AI assistants can read a person's email, files, and calendar, but they cannot tell which revenue table is certified or how finance defines net retention. That context gap produces inconsistent outcomes, low adoption, and mistrust among business users. Genie Ontology solves it for Genie by combining business semantics teams explicitly define — metric views, certified definitions — with context learned from everyday work, so answers are grounded in a full understanding of the business. Genie Ontology is now generally available.

Context is only half the problem; organizations also need control over data access, spend, and tool usage as assistants and agents spread. In Genie, Unity Catalog enforces each user's data permissions, and Unity Gateway gives admins the traces, MCP policies, and budget controls to manage AI across the organization. Genie now delivers both context and governance inside the Microsoft tools teams already use: the Azure Databricks Genie plugin connects Microsoft Copilot and Copilot Cowork to Genie One, and Genie also works in Microsoft Teams, Microsoft Excel, and Microsoft Copilot Studio.

## Key points

- Genie in Microsoft Teams is now generally available: users send Genie a direct message or mention @Databricks Genie in a channel or group chat, and Genie replies in the thread with answers grounded in the organization's governed business context — for example, a sales manager can ask which open leads over $100K haven't had follow-up this week and get the matching leads, latest activity, and source links right where the question was asked.
- Teams goes beyond answers: schedule recurring analyses ("send me this analysis every Monday at 9 AM" with results in your DM), attach files for analysis and get documents such as PDFs back, and share charts directly in the thread.
- The Azure Databricks Genie plugin for Copilot Cowork and Copilot Chat lets Copilot delegate work to Genie One instead of searching for answers on its own; in the example workflow, an account director asks Cowork for a customer-meeting briefing, Genie pulls usage, spend, and account trends using certified metric definitions and reads recent customer email threads through its Microsoft 365 connector, and Cowork turns the insights into a Word brief, an Excel overview, and a presentation — every figure coming from Genie.
- Genie One in the Azure Databricks Excel Add-in answers questions in plain English with citations, builds live pivots on Unity Catalog metric views and tables that populate as fields are dragged in (no refresh button), supports scheduled refreshes, and can write back finalized inputs such as forecast assumptions to Databricks tables.
- In Microsoft Copilot Studio, builders connect Genie Agents using the Azure Databricks connector for Power Platform, letting a Copilot Studio assistant delegate Azure Databricks data questions to Genie Agents that answer with curated data, instructions, and Unity Catalog governance.

## Details

- Governance model: Unity Gateway MCP policies decide which MCP servers and tools Genie can use, who can access them, and which actions need human approval; traces record what Genie did and who asked. Genie asks for user approval before making changes through MCP connectors.
- Security posture: every question runs as the user who asked it, so Genie only sees data that person is allowed to see under Unity Catalog and source permissions; questions are processed inside the Databricks workspace, and the service routing messages between Teams and Databricks stores neither questions nor answers. Workspaces using Private Link are supported via a context-based ingress policy.
- Genie One is the default in Teams, looking across the whole data estate; a conversation or channel can be pinned to a specific Genie Agent, sending questions through the Genie Agentic API so answers stay scoped to that agent's curated data and instructions.
- Breadth of integration: Genie works across Copilot Chat, Copilot Cowork, Teams, Excel, Copilot Studio, Power Platform, and Microsoft Agent 365, and Genie One in Microsoft Foundry works in both directions — Foundry-built agents can use Genie One as the signed-in user, and Microsoft Foundry models are available in Azure Databricks through Unity Gateway. Genie will also soon connect to Work IQ over MCP, bringing Microsoft 365 context under the signed-in user's Entra ID identity.
- Getting started: admins add the Databricks Genie app to Teams and choose default response visibility; users sign in to Databricks and pick a workspace on first use. In Copilot Cowork, the plugin is a few clicks — turn on, Connect, sign in — with no OAuth app registration or manifest edits.
