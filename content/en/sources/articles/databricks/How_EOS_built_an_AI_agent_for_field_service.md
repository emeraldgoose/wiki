---
title: "How EOS built an AI agent for field service"
description: "EOS GmbH built a Databricks agent that answers field-service questions in seconds by searching 130,000+ past cases, manuals and parts data — with most of the quality coming from document parsing and verification rather than model choice."
tags: [source, databricks, data-engineering, ai-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/how-eos-built-an-ai-agent-for-field-service"
blog: databricks
published_date: 2026-12-17
---

# How EOS built an AI agent for field service

**Source**: [Databricks blog](https://www.databricks.com/blog/how-eos-built-an-ai-agent-for-field-service) · **Published**: 2026-12-15

## Overview

When an EOS industrial 3D printer stops at a customer site, the repair knowledge usually already exists somewhere in the organization — recorded, though, by a different engineer in a different country at a different time. Before the agent, recovering it could take fifteen to thirty minutes spread across five systems. EOS GmbH, headquartered in Krailling near Munich, makes the metal and polymer systems, the materials around them, and the software and services that keep customers printing. With more than 250 service employees in the field, that search time scales directly into machine downtime.

The team's response was a custom AI agent on Databricks rather than a general-purpose chatbot. The agent searches more than 130,000 past service cases together with manuals, spare-parts data and training videos, and returns a cited answer in seconds. Its value is not that it knows more about 3D printing than an experienced technician; it is that it can locate the relevant passage across the full historical corpus faster, and with fewer missed branches. An engineer who receives a sourced lead can confirm it or discard it, instead of restarting the same search from five unrelated systems.

The design deliberately concentrates effort upstream of the model. Industrial manuals are visual documents: procedures are embedded in diagrams, part labels sit inside illustrations, and instructions that matter are often split across pages. Turning those into text that a retrieval system can find again is a document-pipeline problem, and EOS treats it as such. The article traces the agent build through ai_parse_document for parsing, hybrid AI Search with reranking for retrieval, Model Serving for exposure, and Unity Catalog for the shared data layer. Accuracy is framed as a result of that pipeline rather than of a model choice — parsing quality determines the ceiling, and retrieval quality determines how often the agent finds the right passage.

## Key points

- A single field-service question previously required searching up to five systems; the EOS agent consolidates past cases, manuals, spare-parts data and training videos into one cited-answer flow.
- The corpus is large: more than 130,000 past service cases plus technical documentation, which makes the retrieval and ranking layer the decisive accuracy lever.
- Document preparation is the hard part. Visual manuals containing diagrams and tables must first be parsed into usable text and then re-ranked, because an extracted string only helps if an engineer's informal phrasing can find it again.
- Grounding and serving are equally explicit: hybrid AI Search with reranking feeds answers rendered through Model Serving, with Unity Catalog providing the shared data layer.
- Each answered question saves an estimated 2 to 15 minutes; across more than 22,000 questions in 2026, the article puts the aggregate saving at roughly 730 to 5,500 hours.

## Details

The architecture follows the question rather than the layer diagram. An engineer describes a symptom in whatever words are available — a fault code, an unusual noise, or an informal description of a worn component — and the agent has to translate that into a retrieval query that still lands on the right manual section. Hybrid search and reranking earn their place here: exact identifiers such as part numbers are matched lexically, while paraphrased descriptions are matched semantically, and the reranker orders the surviving passages so the answer is assembled from content that is actually relevant. Serving through Model Serving lets the same pipeline behave as a responsive internal tool rather than a batch job, and Unity Catalog keeps document and data provenance usable across teams.

The spare-parts path is treated separately because informal descriptions resist mechanical matching. A technician rarely knows the manufacturer's part number and may describe a worn component by appearance or function. EOS therefore uses the ERP data — spare parts and product structure — plus a quality check against the product structure to bridge colloquial descriptions to canonical identifiers. Once a paragraph can be mapped to a part number, the following manual lookup becomes dependable; before it, an agent searching by description alone has a much higher chance of returning a plausible but wrong section.

Quality measurement in production is treated as a distinct step rather than an afterthought. The article describes scoring each answer and reviewing it in light of the sources it cites, which is what makes an operational assistant defensible: a confident but wrong instruction can damage equipment, so agreement with a retrieved passage matters more than answer fluency. The manuals, installation guides and functional descriptions in the document repositories are maintained iteratively, so every improvement to parsing or retrieval changes the candidate set for the next question.

## References

- Article: [How EOS built an AI agent for field service](https://www.databricks.com/blog/how-eos-built-an-ai-agent-for-field-service)
