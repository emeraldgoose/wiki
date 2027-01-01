---
title: "When can an AI agent benefit from a Lakehouse?"
description: "A decision framework walked through an insurance claim investigation: operational systems answer current state, vector search finds relevant context, graphs find connected entities, and analytical engines compute history — a lakehouse earns its place only when many agents and workloads must share one governed copy of the data."
tags: [source, aws-big-data, lakehouse, iceberg, agents, architecture, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/when-can-an-ai-agent-benefit-from-a-lakehouse"
blog: aws-big-data
published_date: 2027-01-02
---

# When can an AI agent benefit from a Lakehouse?

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/when-can-an-ai-agent-benefit-from-a-lakehouse)
**Published**: 2026-12-30

## Overview

AI agents are changing how enterprises use data, which raises a practical architecture question: when does an AI agent need a lakehouse? Enterprise architecture has long been purpose-built — transactions in operational databases, documents in object storage, analytics in warehouses, relationships in graphs, retrieval in dedicated indexes — and that design was made around applications and people. Agents work differently: they investigate a business question, move between systems, gather information, perform calculations, and combine results into an answer. The useful question is not "do we need AI-ready data?" but "what kind of reasoning will our agents do, and what systems suit each kind?"

The post answers with a decision framework worked through an insurance use case: a customer-support agent asked "Why was my insurance claim only partially covered?" The answer requires several kinds of investigation, and the post follows them in order, showing where each class of data system fits and when the shared, governed, multi-engine foundation of a lakehouse becomes — and does not become — the right choice.

## Key points

- Establishing current state is an operational question: the authoritative policy record lives in a transactional system of record (Aurora, DynamoDB), and copying it for the agent would introduce synchronization and freshness problems. Use the operational system for current operational state.
- Finding relevant context is a semantic problem: a vector index such as Amazon S3 Vectors locates policy-document passages even when wording differs, and S3 Metadata attaches queryable machine-readable context to individual objects. Vector search answers "What is similar?", not "What is true?"
- Investigating precedent is hybrid retrieval: Amazon OpenSearch Service combines semantic and keyword matching (hybrid search) with single-digit-millisecond in-memory latency. Similarity is only one kind of context.
- Distinguishing similarity from connection needs a graph: whether similar claims share a policyholder, address, or bank account is a traversal question for Amazon Neptune — and Neptune Analytics can combine graph and vector operations. Vector search answers "What is similar?"; graph traversal answers "What is connected?"
- Analytical computation — claim-frequency change over 24 months — is relational: filtering, joining, and aggregation belong in a grounded analytical context, not an embedding or a graph. For bounded investigations over open tables, a lightweight engine like DuckDB queries Apache Iceberg directly; the data format and the compute engine need not be the same thing.
- The lakehouse enters at enterprise scale: many agents, analysts, and ML workloads need overlapping historical data, and per-consumer copies diverge until two systems answer the same question differently. Apache Iceberg is an open table format, not "AI data format"; the lakehouse is the broader architecture around object storage, open tables, cataloging, governance, and multiple engines.
- The trigger is shared, enterprise-scale data access — not the fact that the workload is AI.

## Details

- The reference architecture reads bottom-up: ingestion through AWS Glue, Amazon MSK or Amazon Data Firehose, or zero-ETL integrations; an open data foundation of Iceberg tables on S3 and S3 Tables organized into business domains with Lake Formation boundaries; specialized planes above (current operational state via MCP and APIs, similarity via S3 Vectors and OpenSearch, relationships via Neptune, historical analysis via DuckDB, warehouse, or Spark); consumers including multi-agent systems on Bedrock AgentCore, data science, AI assistants, BI dashboards, and contact-center intelligence.
- A context and governance layer cuts across every layer: shared business knowledge and semantic meaning in AWS Context, technical and business metadata in the Glue Data Catalog, access control through Lake Formation, discovery and sharing through SageMaker Catalog.
- Agent orchestration's job is to determine what kind of computation a question requires and select the tool — the agent never needs to know that a table lives in S3 or that the format is Iceberg.
