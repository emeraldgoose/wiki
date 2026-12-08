---
title: "How Verana Health accelerated clinical research and patient treatments with Databricks Genie"
description: "Verana Health built Agent Claire for Life Sciences on Databricks Genie Agents — Research Plans as verifiable artifacts, Unity Catalog governance, agents-as-code via Declarative Automation Bundles, and real-time visualizations — moving from DaaS delivery to conversational clinical analytics."
tags: [source, article, huggingface, databricks, agents, en]
locale: en
source_url: "https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie"
blog: databricks
published_date: 2026-12-07
---

# How Verana Health accelerated clinical research and patient treatments with Databricks Genie

**Source**: [Databricks Blog](https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie)

## Overview

Verana Health converts raw, unstructured clinical data into high-fidelity, regulatory-grade datasets that help life sciences organizations generate real-world evidence (RWE). At the center is VeraQ®, Verana's proprietary platform, which ingests and curates data from more than 25,000 clinicians to produce Qdata: disease-specific, research-ready real-world data (RWD) datasets tracking the complete patient journey. Verana's advantage is exclusive access to de-identified, longitudinal data from world-class specialty registries — the American Academy of Ophthalmology IRIS® Registry and the American Urological Association AQUA® Registry — plus proprietary neurology and oncology registries, turning more than 95 million patient records into insights.

The problem Verana's customers had: life sciences teams depended on data scientists for routine clinical questions — feasibility counts, exploratory cohort analyses, research query scoping. Generic AI tools didn't close the gap; without domain specificity they returned inaccurate, non-reproducible results. Verana's early attempts to build domain-specific life sciences agents on other cloud providers failed: the complexity of the data and the effort to maintain context-aware semantic layers produced inaccurate, inconsistent results researchers couldn't trust; the agents couldn't reliably interpret specialized clinical terminology, and there was no path to as-code deployments or UI embedding through APIs.

The solution: Agent Claire for Life Sciences, built on Databricks Genie Agents. Researchers query rich RWD conversationally at varying sophistication; the agent, with specialized clinical training, formulates execution plans and evaluates them against embedded clinical guardrails. Genie Agents are integrated directly into Verana's existing product, Qdata Explorer, through the Genie Conversation API.

## Key points

- **The data foundation.** VeraQ® curates 25,000+ clinicians' data into Qdata RWD datasets; exclusive specialty registries (AAO IRIS, AUA AQUA) plus neurology/oncology; 95M+ patient records.
- **The gap.** Routine clinical questions bottlenecked on data scientists; generic AI returned inaccurate, non-reproducible results; other-cloud agent attempts failed on semantic-layer maintenance, terminology interpretation, and missing as-code/API paths.
- **Agent Claire.** Conversational querying of RWD with clinical guardrails; context-aware follow-ups; full SQL and query visibility; conversation history; auto-generated charts; embedded in Qdata Explorer via the Genie Conversation API.
- **Governance.** Genie Agents operate on Unity Catalog–registered data with Unity Catalog permissions — per-user authorized access; responses grounded in curated datasets, example SQL, business definitions, metrics, org-specific instructions.
- **Agent Mode.** Compound AI with multi-step reasoning: generates a Research Plan (a distinct, verifiable artifact outlining hypotheses and sub-tasks), runs and refines multiple queries, delivers a structured report with findings, visualizations, and tables grounded in the knowledge store's author-defined semantics.
- **Agents as code.** Declarative Automation Bundles define, deploy, and version-control Genie Agents; bundle variables + target-specific configs promote the same agent across dev/staging/production while adapting catalogs, schemas, warehouses — peer review, change history, reproducibility for clinical evidence.
- **Outcome.** Self-service RWD exploration accelerated speed to insight: reports with citations and underlying SQL for verification; real-time exploration of treatment patterns, comparative effectiveness, safety studies; clinical trial patient identification.

## Details

### The Research Plan as the trust artifact

The Agent Mode design's most interesting element for a clinical setting is that the agent's first output is a Research Plan — a distinct, verifiable artifact that outlines hypotheses and sub-tasks before any query runs. In a domain where reproducibility is regulatory currency, making the plan inspectable converts the agent from a black box into a reviewable process: researchers can check the framing before trusting the findings, and the final structured report comes with citations and underlying SQL for direct verification.

### Why the other-cloud attempts failed

The post's account of failed prior attempts is a useful negative result: the failure modes were semantic-layer maintenance (context-aware layers of clinical terminology drift and break), unreliable interpretation of specialized terminology, and missing deployment paths (no as-code, no API for UI embedding). Genie's advantage is framed as ecosystem depth: agents inherit Unity Catalog governance directly and integrate through a documented Conversation API — the two things the failed attempts lacked.

### Governance as a clinical requirement

The governance story is positioned not as enterprise nicety but as clinical necessity: Unity Catalog permissions mean each user sees only authorized data; grounding in curated datasets and author-defined semantics keeps answers consistent and trusted; and the agents-as-code pipeline (Bundles with environment-specific catalogs/schemas/warehouses) gives the peer review, change history, and reproducibility that clinical evidence workflows demand — promoting a tested agent across environments without compromising access controls.

## References

- Original post: [Databricks Blog](https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie)
