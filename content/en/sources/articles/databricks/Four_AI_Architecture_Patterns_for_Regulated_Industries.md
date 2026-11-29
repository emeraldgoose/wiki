---
title: "Four AI Architecture Patterns for Regulated Industries"
description: "Production architecture patterns combining AI agents with deterministic controls and human authority"
tags: [source, databricks, ai-governance, agents, architecture, compliance, en]
locale: en
source_url: "https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries"
blog: databricks
published_date: "2026-11-29"
---

# Four AI Architecture Patterns for Regulated Industries

**Source**: [databricks](https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries) · **Published**: 2026-11-19

## Overview

Enterprise AI cannot replace every deterministic control. These four patterns help architects decide where agents can reason, act, and remain subject to controls or human authority. Enterprises are adding agents to systems built on fixed rules and repeatable processes. Agents can reason through complex problems, but enterprise systems — especially in regulated industries — must remain controlled and auditable. The question is not which one to choose. It is how to make them work together.

## The Four Patterns

- **Pattern 1: Deterministic control and agentic reasoning** — Agents reason within boundaries that deterministic systems enforce.
- **Pattern 2: Agentic execution and a deterministic judge** — Agents act, but a deterministic system validates the outputs.
- **Pattern 3: Agentic reasoning and human authority** — Agents recommend; humans hold the authority to act.
- **Pattern 4: Agentic execution with bounded autonomy** — Agents act autonomously inside explicitly bounded scopes.

## The Decision Framework

The patterns are chosen by answering three questions:

- **Where must determinism remain?** For example, when actions are irreversible or errors carry asymmetric risk.
- **Where can an agent be given authority?** Particularly if actions are reversible or low-cost to remediate.
- **Which data products and access levels qualify for straight-through processing?** That is, which decisions can flow without human touch.

## What Makes Agents Deployable

Governed data, lineage, enforcement, evaluation, and audit evidence — not the model alone — make enterprise agents deployable. The architecture around the agent carries the compliance burden.

## Why This Matters

- **Not agent versus rules**: The question is composition, not replacement
- **Risk-proportioned autonomy**: Authority scales with reversibility and remediation cost
- **Auditability by architecture**: Lineage and enforcement live in the platform, not in prompts
- **Choose the pattern before the agent**: The control regime determines the agent design, not the other way around

## Source

- **Original Article**: [https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries](https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries)