---
title: "How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router"
description: "Unity Gateway Smart Router routes coding-agent traffic across models to set a new quality-cost Pareto frontier — 30.2 points above the frontier at 71% lower cost than Opus 5.5, and up to 50% real production cost cut at Databricks."
tags: [source, databricks, agents, llm-routing, cost-optimization, en]
locale: en
source_url: "https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router"
blog: databricks
published_date: 2026-12-10
---

# How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router

**Source**: [databricks](https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router) · **Published**: 2026-12-09

## Overview

Coding agents are expanding from interactive assistants to software factories that run projects for days, and what holds that expansion back is cost. Unity Gateway Smart Router is Databricks' answer: a multi-model router that routes coding-agent traffic across any provider's models to set a new Pareto frontier of quality versus cost — on coding benchmarks including Terminal-Bench 4.1 and SWE Atlas Q&A, it scores 30.2 points above the prior frontier at 71% lower cost than Opus 5.5.

The production claim is measured internally: at Databricks, the router cut coding-agent costs by up to 50% on real engineering tasks with no drop in code quality or developer productivity.

## Key points

- **New Pareto frontier.** 30.2 points above the prior frontier at 71% lower cost than Opus 5.5 on coding benchmarks including Terminal-Bench 4.1 and SWE Atlas Q&A, outperforming all tested models and competing routers.
- **50% production cut.** Real engineering tasks at Databricks saw coding-agent costs drop by up to 50% with no measured drop in code quality or developer productivity.
- **Multi-AI by design.** Works out of the box in Claude Code and Codex, routing across any team-approved model from any provider.
- **Continuous improvement loop.** An agent loop continuously evaluates new models, discovers new routing strategies, and optimizes router quality — the router improves itself.
- **Real-world task grounding.** Built and evaluated on real-world engineering tasks, not only public benchmarks.
- **Frontier-portability.** Supports any model on the Pareto frontier, so routing updates as the frontier moves.

## Details

The routing thesis has a sound economic basis given the agent-workload shape. Coding-agent sessions consist of many heterogeneous calls — trivial file edits, hard debugging, synthesis — and a single-model deployment prices all of them at one point on the quality-cost curve. A router that classifies each call and sends it to the cheapest sufficient model collects the spread between that point and the frontier, which is why the gains (71% vs a frontier model, 50% in production) are large rather than marginal.

The Pareto-frontier framing is the right evaluation language for routing: any fixed model choice is one point, and the router's claim is that its mixture dominates the available single points. Reporting "above the frontier" at lower cost than Opus 5.5 means there exists a model (or mix) the router uses that achieves the same quality for less — the composition is the product.

The continuous improvement loop is the part with the longest consequence. Routers built once go stale as models improve; a router whose evaluation loop runs continuously re-discovers routing strategies as the frontier moves, which turns model releases from a re-engineering event into a data point. The scope is coding-agent routing in Claude Code/Codex-style harnesses; the routing evaluation depends on benchmark-grade task labeling, and the production cut is Databricks-internal measurement. The generalization to other agent workloads follows from the same heterogeneous-call structure but is not evaluated here.
