---
title: "Accelerating Vector Search in the Lakehouse with Vector Optimization"
description: "Databricks announces Vector Optimization (Beta): an index that accelerates APPROX NEAREST BY searches on lakehouse embedding columns — 20x+ speedups on billion-vector batch searches, async builds maintained by Predictive Optimization, with newly appended data searchable before indexing."
tags: [source, article, huggingface, databricks, data-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization"
blog: databricks
published_date: 2026-12-07
---

# Accelerating Vector Search in the Lakehouse with Vector Optimization

**Source**: [Databricks Blog](https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization)

## Overview

Vector search services have traditionally focused on real-time applications — chatbots answering live, search bars returning results in milliseconds. Lakebase Search in Databricks serves those serving workloads. But enterprises also run vector search for analytics and machine learning: batch workloads that maximize throughput by finding nearest neighbors for many query vectors in parallel, across large datasets that already live in the lakehouse. The announced Vector Optimization (Beta) accelerates that half.

The post catalogs the batch use cases: entity resolution (matching transactions to merchants, linking supplier identities across systems), training-data deduplication (removing duplicate documents, images, and records), classification and tagging (labeling documents, categorizing support tickets, mapping products to taxonomies), and recommendation generation (personalized recommendations for millions of users through offline pipelines). Traditional vector databases and serving architectures aren't designed for these — running a batch query through them means orchestrating requests and managing serving capacity to search thousands or millions of query vectors against a large corpus, with high cost and low performance.

NEAREST BY is Databricks' SQL join that brings vector search into the lakehouse: run it directly in Databricks Runtime against lakehouse data in open table formats. Vector Optimization is the new acceleration layer: when enabled on an embedding column, APPROX NEAREST BY queries automatically use an index to narrow vector searches to promising candidates — for large batch searches against billion-vector datasets, a performance speedup of more than 20x.

## Key points

- **The split.** Real-time serving (Lakebase Search) vs batch analytics/ML workloads; the batch half gets Vector Optimization.
- **The batch use cases.** Entity resolution, training-data deduplication, classification/tagging, recommendation generation.
- **NEAREST BY.** A SQL join for vector search against lakehouse data in open table formats, run in Databricks Runtime; EXACT for guaranteed top-k, APPROX for index-narrowed search when recall tolerance allows.
- **Vector Optimization (Beta).** One SQL statement enables it on an embedding column (specifying the scoring function); the index is built asynchronously and maintained automatically by Predictive Optimization as the table changes.
- **Freshness.** Newly appended data appears in search results even before it's added to the index.
- **Results.** 20x+ speedup on large batch searches against billion-vector datasets.
- **Roadmap.** Optimizer/kernel improvements for cross-query data reuse; quantization for compact vector storage/comparison; automatic retraining to maintain search quality as data changes.

## Details

### The example: nightly training-data curation

The post's worked example makes the batch pattern concrete. A nightly Databricks pipeline adds resolved support tickets to a dataset for fine-tuning a support assistant; before adding each batch, question-answer pairs that closely repeat existing training examples must be filtered out. The mechanics: enable row tracking and vector optimization on the training table; stage each daily batch with row tracking; find up to ten candidate matches per ticket with APPROX NEAREST BY, keeping matches scoring 0.95+ as likely duplicates; add only tickets with no candidate at or above the threshold. The next training run reads the updated Delta table directly — each nightly batch reuses the index, and Predictive Optimization maintains it as the dataset grows.

### Why SQL-as-join matters for batch

Because the search runs in SQL, results join with other tables, apply business logic, and save to downstream pipelines — all inside Databricks. This is the architectural claim of NEAREST BY: vector search becomes a relational operation over lakehouse tables rather than an orchestrated call pattern against a serving system, which is what makes billion-vector batch queries economically feasible (and, with the index, 20x faster).

### Index maintenance without operator burden

Two operational properties carry the design: asynchronous index builds (enablement doesn't block the table) and Predictive Optimization maintaining the index automatically as data changes — plus the freshness rule that appended data is searchable before indexing, so the deduplication pattern above never has a gap between data landing and data being searchable.

## References

- Original post: [Databricks Blog](https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization)
