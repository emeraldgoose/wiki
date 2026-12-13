---
title: "Performant, low-cost trillion-vector search on Amazon OpenSearch Service"
description: "Cost-optimized vector storage lets OpenSearch Service run trillion-vector workloads at 40x lower cost per vector with p90 hot latency under 25 ms — half-size copies, writable warm tiers, compact 1-bit codes with rescoring."
tags: [source, aws-big-data, vector-search, opensearch, cost-optimization, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/performant-low-cost-trillion-vector-search-on-amazon-opensearch-service"
blog: aws-big-data
published_date: 2026-12-14
---

# Performant, low-cost trillion-vector search on Amazon OpenSearch Service

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/performant-low-cost-trillion-vector-search-on-amazon-opensearch-service) · **Published**: 2026-12-11

## Overview

Vector workloads are scaling past what default configurations price well. Agentic applications multiply the pressure: a single task fires many queries, and each step creates new data to search — session memories, RAG indexes, embeddings at finer grain (one vector per video frame instead of per scene). Domains that held billions of vectors are heading toward hundreds of billions and beyond. Amazon OpenSearch Service's answer is cost-optimized vector storage: trillion-scale search in a single domain with p90 hot-data latency under 25 ms, recall above 90 percent, and more than 40x lower cost per vector than default settings (benchmark on a pre-release OpenSearch 3.9 build).

The design starts from an economic observation: every vector search system pays three per-vector costs — storage, memory, compute — but only a small share of vectors is searched constantly. Paying uniformly for all of them sends most of the spend to rarely searched data. The optimizations therefore target each cost while sharing one foundation: store each vector in two forms. A compact 1-bit code enables fast, memory-light scanning of many candidates; a high-precision copy is reserved for rescoring the closest matches, keeping recall above 90 percent.

## Key points

- Store less: derived source (OpenSearch 3.0+) drops the duplicated text copy of each vector; half_float (3.9) stores the high-precision copy at 16 bits with recall intact — together, one half-size copy per vector instead of two full copies. Writable warm (OI2 instances) moves infrequently accessed data to a lower-cost tier that still takes writes; S3 holds the durable copy and node-local storage acts as cache, so each warm node addresses 5x its local cache.
- Load less: searches scan compact 1-bit codes in memory and touch the high-precision copy only for rescoring — far more data fits in memory at far lower comparison cost.
- Compute less: faster index builds and less work per vector, so builds and live searches stop competing for the same processors.
- Benchmark: trillion vectors in one domain, p90 hot latency <25 ms, >90% recall, >40x lower cost per vector than defaults.
- Prerequisites for a trillion-scale domain: OpenSearch 3.9, OI2 warm nodes, encryption at rest/in transit/node-to-node for multi-tier storage, and quota headroom (the benchmark used 200 data nodes + 3 dedicated cluster managers).

## Details

The two-form storage trick is the load-bearing idea. Graph-based vector indexes traditionally must sit entirely in memory, which prices memory as the dominant cost at scale. Splitting each vector into a 1-bit compact code (scanning) plus a 16-bit half-float copy (rescoring) shrinks the memory-resident data by an order of magnitude while the rescoring step protects recall — high compression usually costs recall, and the two-tier lookup is what buys it back. The paper's claim structure is careful: the 40x cost figure comes from the combined effect across storage (fewer bytes), memory (compact codes), and compute (faster builds), benchmarked on one configuration.

Writable warm addresses the operational half of the cost story. Cold tiers historically forced a choice between cheap-but-read-only and writable-but-expensive; vectors that keep changing (agent memories, continuously embedded content) could not live on cheap storage. Writable warm on OI2 instances removes that fork: S3 holds the durable copy, local storage is a cache, indexes move to warm without rewrite, and both reads and writes continue there. For trillion-vector estates, most data is exactly this kind — written occasionally, searched rarely — so the tier boundary is where most of the cost lives.

The framing for builders is that these are configuration-level changes (OpenSearch 3.9, instance types, tiering settings) rather than a new service: existing applications keep their API surface while the cost curve changes underneath. The prerequisites section is the practical checklist — instance availability by region, encryption requirements for multi-tier, and quota planning at the 200-node scale the benchmark used.

## References

- Original article: [aws-big-data](https://aws.amazon.com/blogs/big-data/performant-low-cost-trillion-vector-search-on-amazon-opensearch-service)
