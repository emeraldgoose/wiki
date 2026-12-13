---
title: "Bosch and Databricks: Shaping the intelligent manufacturing value chain"
description: "Bosch's Manufacturing Co-Intelligence on the Databricks platform: semantic data models, a unified semantic layer, and digital twins that make product data usable by people, machines, and AI — 1.3B products described, 700M twins in operation."
tags: [source, databricks, manufacturing, semantic-layer, digital-twin, ai-governance, en]
locale: en
source_url: "https://www.databricks.com/blog/bosch-and-databricks-shaping-intelligent-manufacturing-value-chain"
blog: databricks
published_date: 2026-12-14
---

# Bosch and Databricks: Shaping the intelligent manufacturing value chain

**Source**: [databricks](https://www.databricks.com/blog/bosch-and-databricks-shaping-intelligent-manufacturing-value-chain) · **Published**: 2026-12-10

## Overview

Manufacturers' data problem is rarely volume. Product, process, quality, maintenance, and operations data sit siloed across many systems in inconsistent formats, with different definitions and unclear lineage — so every new integration redefines the same products and machines, duplicating data and effort. The bottleneck is meaning, not bytes.

Bosch's Manufacturing Co-Intelligence® portfolio, working on the Databricks Data + AI Platform, targets exactly that. It combines three pieces. Semantic data models define shared definitions — a "defect" in engineering and a "defect" on the shopfloor resolve to the same term for any system reading both. A unified semantic data layer applies those definitions consistently across sources. Digital twins give each physical product or machine a persistent, product-centric profile connecting its engineering history to real-world production and operations data.

The grounding standards matter for portability: the terms follow industry blueprints such as the IDTA Asset Administration Shell rather than a proprietary generic data model, so definitions hold across plants, suppliers, and product generations. Data arrives already described in manufacturing terms and stays reusable through standardized interfaces — serving AI models, agents, and conventional software equally.

## Key points

- Three-layer structure: semantic data models (shared definitions) → unified semantic data layer (consistent application across sources) → digital twins (persistent product-centric profiles linking engineering history to operations).
- Standards-based semantics: IDTA Asset Administration Shell and industry blueprints rather than a proprietary model, keeping meaning portable across plants, suppliers, and generations.
- Division of labour: Databricks provides the unified, governed platform; Bosch contributes deep manufacturing domain expertise and domain-specific agents that turn goals into structured, auditable workflows.
- Design principle: "AND rather than OR" — human judgment, deterministic systems, and agentic AI working together on contextualized data.
- Proven at scale: 1.3+ billion products semantically described, 700+ million digital twins in operation; applications arriving on Databricks Marketplace.

## Details

The measured effects are the section to read carefully, because they quantify what semantic harmonization is worth. Based on Bosch's industrial deployments: up to 70% lower data integration and maintenance costs for API provision when built on harmonized data; around 54% cost savings in data consumption through reuse of already integrated data across solutions; up to 30% time savings in data preparation; and roughly 3x higher correctness of AI-generated answers when grounded in semantically harmonized data. That last number is the one that connects this work to the AI era — an agent's answer quality is bounded by the coherence of the data semantics it reads, and a 3x correctness gain from harmonization alone is larger than most model upgrades.

The architecture's anti-silo principle is explicit: semantic context layers on top of governed data where it lives, rather than pushing sensitive industrial data into disconnected infrastructure. The digital twin is the persistent unit that carries that context — a product's engineering history travels with its operational data across departments, plants, and company borders, so an insight built at one site scales to many instead of being rebuilt.

The partnership structure itself is a template for domain AI: a horizontal platform (Databricks) supplies governance, compute, and model infrastructure, while a domain expert (Bosch) supplies the semantics, the agents, and the operational know-how encoded in them. Norbert Jung's summary line — "More data alone does not create value. What matters is that people, systems, and AI recognize the same meaning within it" — is effectively the pitch: shared meaning is the multiplier, and the marketplace distribution puts it where manufacturers already work.

## References

- Original article: [databricks](https://www.databricks.com/blog/bosch-and-databricks-shaping-intelligent-manufacturing-value-chain)
