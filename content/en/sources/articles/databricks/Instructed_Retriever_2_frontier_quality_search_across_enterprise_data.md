---
title: "Instructed-Retriever-2: frontier-quality search across enterprise data"
description: "A single agentic search model for workspace assets, documents, and enterprise apps — more accurate than GLM-5.3 and GPT-6 Luna at about half the latency; Wide & Deep search puts it on the quality/latency/cost Pareto frontier."
tags: [source, databricks, agentic-search, retrieval, enterprise-ai, en]
locale: en
source_url: "https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data"
blog: databricks
published_date: 2026-12-14
---

# Instructed-Retriever-2: frontier-quality search across enterprise data

**Source**: [databricks](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data) · **Published**: 2026-12-10

## Overview

Enterprise agents need reliable evidence from tables, documents, and business apps before answering anything, but general-purpose frontier models are slow and expensive on the search critical path and still make avoidable retrieval mistakes. Databricks's Instructed-Retriever series is a dedicated agentic search model for that role: called by a main agent as a search tool or sub-agent, it writes targeted queries and reranks results, returning only top-ranked evidence so raw results never fill the main agent's context. The first model already powers search in Genie Agents and Genie One, processing billions of tokens per day.

Instructed-Retriever-2 extends the series from documents to a single model across three search domains: enterprise search (messages, tickets, pages, files in connected apps like Slack, Jira, Confluence, Google Drive, accessed via MCPs), workspace asset search (the right table, dashboard, or Genie Agent in a Databricks workspace from a natural-language question), and content search (the passages that answer a question in documents, with complex PDFs turned into searchable content by ai_prep_search). The three domains look very different — informal app content, name/schema/short-ambiguous-description assets, structured PDFs — and training one model across them with a single lightweight recipe is the technical centerpiece.

The results: on its own, Instructed-Retriever-2 is more accurate than GLM-5.3, GPT-6 Luna, Claude Sonnet 5, Qwen3.8-27B, and Claude Haiku 5.5 at about half their latency. With Wide & Deep search — combining parallel search for breadth with iterative search for depth — it achieves the highest cross-domain IR Search Index while running faster than Claude Opus 5.5 and GPT-6.2 Sol and about 4x faster than Gemini 4 Neon.

## Key points

- One model, three domains: enterprise apps (via MCPs), Databricks workspace assets, and document content — unified training preserves search-skill transfer and simplifies serving.
- Role in the stack: a search tool/sub-agent that writes queries and reranks, returning only top-ranked evidence so the main agent's context stays small.
- Training: a single lightweight recipe that maintains the base model's general skills while specializing for query generation and reranking across heterogeneous content types.
- Wide & Deep search: parallel search (breadth) + iterative search (depth), letting agents choose how much compute each search gets; Pareto frontier on quality/latency/cost.
- Numbers: more accurate than GLM-5.3/GPT-6 Luna/Claude Sonnet 5/Qwen3.8-27B/Claude Haiku 5.5 at ~half latency; highest cross-domain IR Search Index; faster than Claude Opus 5.5, GPT-6.2 Sol, and ~4x faster than Gemini 4 Neon.

## Details

The architectural claim — one model rather than one per domain — is an argument about skill transfer as much as about serving cost. Search skills learned over one content type (writing queries that survive ambiguous schema descriptions, reranking noisy app threads) improve the others when the model is shared; separate models freeze those skills in silos. The cost is training difficulty, since the content regimes differ radically, and the paper's response is the lightweight recipe: rather than rebuilding the base model, the recipe specializes it for the two core skills (query generation and reranking) while preserving general capabilities, so the search model remains a component an agent can call rather than a rival generalist.

The sub-agent positioning is the part most relevant to agent builders. Frontier models on the search critical path pay frontier latency on every retrieval step, and raw search results bloat context, which then costs accuracy downstream. A smaller dedicated model that returns only top-ranked evidence changes both economics: latency drops (roughly half of frontier models at higher accuracy) and the main agent's context stays clean, which compounds across multi-step tasks.

Wide & Deep formalizes the compute dial that most search stacks leave implicit. Parallel scaling broadens coverage when a question might be answerable from many places; iterative scaling deepens when evidence is buried. Letting the agent choose per-search — instead of fixing the strategy globally — is what puts the system on the Pareto frontier: the same model serves cheap-and-fast and thorough-and-slow regimes depending on the question's difficulty.

## References

- Original article: [databricks](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)
