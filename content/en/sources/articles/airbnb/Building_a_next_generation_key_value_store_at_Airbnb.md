---
title: "Building a next-generation key-value store at Airbnb"
description: "How Airbnb rearchitected Mussel from v1 to v2, creating a scalable cloud-native key-value store with real-time streaming and bulk ingestion capabilities"
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/building-a-next-generation-key-value-store-at-airbnb"
blog: airbnb
published: "2026-04-16"
---

# Building a next-generation key-value store at Airbnb

**Source**: [airbnb](https://airbnb.tech/infrastructure/building-a-next-generation-key-value-store-at-airbnb)  
**Date**: 2026-04-16  
**Published**: 2026-12-03

## Overview

Airbnb's core key-value store, internally known as Mussel, bridges offline and online workloads, providing highly scalable bulk load capabilities combined with single-digit millisecond reads. Since first writing about Mussel in a 2022 blog post, we have completely deprecated the storage backend of the original system (what we now call Mussel v1) and have replaced it with a NewSQL backend which we are referring to as Mussel v2. Mussel v2 has been running successfully in production for a year, and we wanted to share why we undertook this rearchitecture, what the challenges were, and what benefits we got from it.

## Why Rearchitect

Mussel v1 reliably supported Airbnb for years, but new requirements — real-time fraud checks, instant personalization, dynamic pricing, and massive data — demand a platform that combines real-time streaming with bulk ingestion, all while being easy to manage.

## Key Challenges with v1

Mussel v2 solves a number of issues with v1, delivering a scalable, cloud-native key-value store with predictable performance and minimal operational overhead.

### Operational Complexity
Scaling or replacing nodes required multi-step Chef scripts on EC2; v2 uses Kubernetes manifests and automated rollouts, reducing hours of manual work to minutes.

### Capacity & Hotspots
Static hash partitioning sometimes overloaded nodes, leading to latency spikes. V2's dynamic range sharding and presplitting keep reads fast (p99 < 25ms), even for 100TB+ tables.

### Consistency Flexibility
v1 offered limited consistency control. v2 lets teams choose between immediate or eventual consistency based on their SLA needs.

### Cost & Transparency
Resource usage in v1 was opaque. v2 adds namespace tenancy, quota enforcement, and dashboards, providing cost visibility and control.

## New Architecture

Mussel v2 is a complete re-architecture addressing v1's operational and scalability challenges. It's designed to be automated, maintainable, and scalable, while ensuring feature parity and an easy migration for 100+ existing user cases.

### Dispatcher
In Mussel v2, the Dispatcher is a stateless, horizontally-scalable Kubernetes service that replaces the tightly coupled, protocol-specific design of v1. It translates client API calls into backend queries/mutations, supports dual-write and shadow-read modes for migration, manages retries and rate limits, and integrates with Airbnb's service mesh for security and service discovery.

**Reads are simplified**: Each dataname maps to a logical table, enabling optimized point lookups, range/prefix queries, and stale reads from local replicas to reduce latency. Dynamic throttling and prioritization maintain performance under changing traffic.

**Writes are persisted in Kafka for durability first**, with the Replayer and Write Dispatcher applying them in order to the backend. This event-driven model absorbs bursts, ensures consistency, and removes v1's operational overhead. Kafka also underpins upgrades, bootstrapping, and migrations until CDC and snapshotting mature.

The architecture suits derived data and replay-heavy use cases today, with a long-term goal of shifting ingestion and replication fully to the distributed backend database to bring down latency and simplify operations.

### Bulk Load
Bulk load remains essential for moving large datasets from offline warehouses into Mussel for low-latency queries. v2 preserves v1 semantics, supporting both "merge" (add to existing tables) and "replace" (swap datasets) semantics.

To maintain a familiar interface, v2 keeps the existing Airflow-based onboarding and transforms warehouse data into a standardized format, uploading to S3 for ingestion. Airflow is an open-source platform for authoring, scheduling, and monitoring data pipelines. Created at Airbnb, it lets users define workflows in code as directed acyclic graphs (DAGs), enabling quick iteration and easy orchestration of tasks for data engineers and scientists worldwide.

A stateless controller orchestrates jobs, while a distributed, stateful worker fleet (Kubernetes StatefulSets) performs parallel ingestion, loading records from S3 into tables. Optimizations — like deduplication for replace jobs, delta merges, and insert-on-duplicate-key-ignore — ensure high throughput and efficient writes at Airbnb scale.

### TTL
Automated data expiration (TTL) can help support data governance goals and storage efficiency. In v1, expiration relied on the storage engine's compaction cycle, which struggled at scale.

Mussel v2 introduces a topology-aware expiration service that shards data namespaces into range-based subtasks processed concurrently by multiple workers. Expired records are scanned and deleted in parallel, minimizing sweep time for large datasets. Subtasks are scheduled to limit impact on live queries, and write-heavy tables use max-version enforcement with targeted deletes to maintain performance and data hygiene.

These enhancements provide the same retention functionality as v1 but with far greater efficiency, transparency, and scalability, meeting Airbnb's modern data platform demands and enabling future use cases.

## The Migration Process

### Challenge
Mussel stores vast amounts of data and serves thousands of tables across a wide array of Airbnb services, sustaining mission-critical read and write traffic at high scale. Given the criticality of Mussel to Airbnb's online traffic, our migration goal was straightforward but challenging: Move all data and traffic from Mussel v1 to v2 with zero data loss and no impact on availability to our customers.

### Process
We adopted a blue/green migration strategy, but with notable complexities. Mussel v1 didn't provide table-level snapshots or CDC streams, which are standard in many datastores. To bridge this gap, we developed a custom migration pipeline capable of bootstrapping tables to v2, selected by usage patterns and risk profiles. Once bootstrapped, dual writes were enabled on a per-table basis to keep v2 in sync as the migration progressed.

The migration itself followed several distinct stages:

1. **Blue Zone**: All traffic initially flowed to v1 ("Blue"). This provided a stable baseline as we migrated data behind the scenes.

2. **Shadowing (Green)**: Once tables were bootstrapped, v2 ("Green") began shadowing v1 — handling reads/writes in parallel, but only v1 responded. This allowed us to check v2's correctness and performance without risk.

3. **Reverse**: After building confidence, v2 took over active traffic while v1 remained on standby. We built automatic circuit breakers and fallback logic: If v2 showed elevated error rates or lagged behind v1, we could instantly return traffic to v1 or revert to shadowing.

4. **Cutover**: When v2 passed all checks, we completed the cutover on a dataname-by-dataname basis, with Kafka serving as a robust intermediary for write reliability throughout.

To further de-risk the process, migration was performed one table at a time. Every step was reversible and could be fine-tuned per table or group of tables based on their risk profile. This granular, staged approach allowed for rapid iteration, safe rollbacks, and continuous progress without impacting the business.

### Migration Pipeline
As described in our previous blog post, the v1 architecture uses Kafka as a replication log — data is first written to Kafka, then consumed by the v1 backend. During the data migration to v2, we leveraged the same Kafka stream to maintain eventual consistency between v1 and v2.

To migrate any given table from v1 to v2, we built a custom pipeline consisting of the following steps:

1. **Source data sampling**: We download backup data from v1, extract the relevant tables, and sample the data to understand its distribution.

2. **Create pre-split table on v2**: Based on the sampling results, we create a corresponding v2 table with a pre-defined shard layout to minimize data reshuffling during migration.

3. **Bootstrap**: This is the most time-consuming step, taking hours or even days depending on table size. To bootstrap efficiently, we use Kubernetes StatefulSets to parallelize the data loading process across multiple nodes.

4. **Enable dual writes**: Once bootstrapped, we enable dual writes for the table, ensuring that both v1 and v2 receive all write operations.

5. **Monitor and validate**: We monitor the table's performance and data consistency between v1 and v2 during this phase.

6. **Cutover**: When we're confident in v2's performance and data consistency, we cut over all traffic to v2 and decommission the v1 table.

## Key Technical Innovations

### Dynamic Range Sharding
Unlike v1's static hash partitioning, v2 uses dynamic range sharding that can adapt to changing data access patterns. This prevents hotspots and ensures even distribution of load across all nodes.

### Event-Driven Architecture
By using Kafka as the write-ahead log, v2 can handle bursty workloads gracefully and ensures data durability even during failures.

### Automated Operations
Kubernetes-based deployment and management reduces operational overhead significantly. Automated rollouts, health checks, and scaling eliminate much of the manual work required in v1.

### Multi-Tenancy Support
v2 introduces namespace-based tenancy with quota enforcement, allowing multiple teams to share the infrastructure while maintaining isolation and cost transparency.

## Performance Improvements

### Latency
Single-digit millisecond reads are consistently achieved, even for large datasets. The p99 latency remains under 25ms, even for 100TB+ tables.

### Throughput
Bulk ingestion capabilities have been significantly improved, with parallel processing and optimized write patterns enabling much higher data loading rates.

### Scalability
The system can scale horizontally by adding more nodes, and the dynamic sharding ensures that load is distributed evenly across all available resources.

## Operational Benefits

### Reduced Manual Intervention
Automated rollouts and health monitoring have reduced the need for manual intervention by over 90%.

### Improved Visibility
Comprehensive dashboards and monitoring provide real-time visibility into system performance and resource usage.

### Faster Deployments
New features and bug fixes can be deployed in minutes rather than hours, significantly improving the development velocity.

## Lessons Learned

### Start with the End in Mind
The migration planning began with the end state clearly defined, which helped guide all architectural decisions and ensured that v2 would meet future needs.

### Embrace Incremental Migration
The table-by-table approach allowed us to mitigate risks and learn from each migration, making subsequent migrations smoother and faster.

### Invest in Tooling
Building custom migration and monitoring tools was essential for the success of the project, though it required significant upfront investment.

## Future Directions

Mussel v2 represents a significant step forward in our data infrastructure, but we're already planning for the future. Our long-term goals include:

- **Full distributed backend**: Shifting ingestion and replication fully to the distributed backend database to reduce latency further
- **Advanced analytics**: Integrating more sophisticated analytics capabilities directly into the storage layer
- **Multi-region support**: Extending the architecture to support multiple regions for better disaster recovery and lower latency

## Conclusion

The rearchitecture of Mussel from v1 to v2 demonstrates how thoughtful design and careful execution can transform legacy systems into modern, scalable platforms. By addressing the operational and scalability challenges of v1 while maintaining feature parity and ensuring a smooth migration path, we've created a key-value store that can support Airbnb's current and future data needs for years to come.