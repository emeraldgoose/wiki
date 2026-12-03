---
title: "Building a high-volume metrics pipeline with OpenTelemetry and vmagent"
description: "How Airbnb migrated from StatsD to OpenTelemetry and vmagent to handle over 100 million metrics per second with improved performance and cost efficiency"
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/building-a-high-volume-metrics-pipeline-with-opentelemetry-and-vmagent"
blog: airbnb
published: "2026-04-16"
---

# Building a high-volume metrics pipeline with OpenTelemetry and vmagent

**Source**: [airbnb](https://airbnb.tech/infrastructure/building-a-high-volume-metrics-pipeline-with-opentelemetry-and-vmagent)  
**Date**: 2026-04-16  
**Published**: 2026-12-03

## Overview

When migrating to a new monitoring system, you'll want to frontload the work to collect all your metrics. This exposes bottlenecks at full write scale and unblocks the migration of assets which require real data for validation, such as dashboards and alerts. Collecting all your metrics first means you can focus on major technical challenges — scale, correctness and performance — without worrying about how users will adopt your new tools.

But for our project, this approach wasn't straightforward: most of our metrics were instrumented with StatsD libraries, OpenTelemetry was gaining traction, and our new storage system was based on Prometheus. We were left with a lot of open questions. Where do we fork the metrics? Should we adopt OpenTelemetry? Do our metrics work well with Prometheus? The task of collecting metrics required us to answer these questions and rethink our metrics infrastructure.

## Background and Migration Strategy

### Original Architecture
Our services originally used the StatsD protocol, with a Veneur sidecar collecting and forwarding metrics to our vendor. This approach served us well for years, but as our scale grew and new monitoring technologies emerged, we needed to evolve our approach.

### Protocol Selection
For the migration away from this architecture, we defined a clear set of supported and preferred instrumentation protocols:
- **OpenTelemetry Protocol (OTLP)**: Now recommended for internal services
- **Prometheus**: Preferred for OSS workloads  
- **StatsD (DogStatsD format)**: Remains as a fallback for legacy paths or applications that are difficult to update

This led us to adopt the vendor-neutral OpenTelemetry Collector (OTel Collector) as the central component of our new pipeline.

## Dual-Write Migration Approach

Roughly 40% of our services use a shared platform-maintained metrics library, which was the logical starting point for OTLP adoption and enabled broad rollout of OTLP emission across those services. By enabling this library to dual-emit metrics—StatsD for the existing pipeline and OTLP for the new OTel Collector—we made broad migration progress with low friction.

The collection pipeline during migration featured both protocols running simultaneously, allowing us to validate the new system while maintaining the old one as a safety net.

## Benefits of Moving to OTLP

### Performance Improvements
JVM profiling data shows that CPU time spent on metrics processing dropped from 10% to under 1% of total CPU samples in production after migrating from StatsD to OTLP. This dramatic improvement represents a 10x reduction in CPU overhead for metrics processing.

### Enhanced Reliability
OTLP provides greater reliability than StatsD, which relies on UDP and is more vulnerable to packet loss under high throughput. The protocol-based approach ensures better data integrity and consistency.

### Architecture Simplification
Emitting OTLP natively removed the need for an intermediate StatsD-to-OTLP translation step inside the OTel Collector. This eliminated a potential point of failure and reduced complexity in our pipeline.

### Prometheus Integration
Because our backend is Prometheus-based, remaining on StatsD would have restricted users to classic histograms. OTLP enabled us to adopt Prometheus-native capabilities such as exponential histograms with full fidelity, providing more accurate and detailed metrics data.

### Industry Standard Compliance
OTLP is a CNCF-sponsored, vendor-neutral protocol and the de facto industry standard for telemetry. Moving to OTLP positions us to support future observability use cases without protocol barriers, ensuring long-term maintainability and interoperability.

## Performance Challenges and Solutions

### High-Volume Service Issues
While most services handled the dual-write OTLP + StatsD mode without issues, our highest-volume metric emitters (many of which are also among our most critical services) experienced significant regressions in performance after enabling OTLP. In particular, these services began to suffer from memory pressure, increased garbage collection activity, and heap growth.

Through investigation, we connected the performance issues to the fact that those services emit very high-cardinality metrics (on the order of 10K+ samples per second per instance).

### Delta Temporality Solution
To mitigate this regression, we updated our common metrics library configuration to use delta temporality (`AggregationTemporalitySelector.deltaPreferred()`) for a select set of services. That change reduces the in-process memory burden, because delta temporality avoids retaining full state for all metric-label combinations between exports.

Based on our observations, we found that switching to delta temporality was only necessary for services emitting extremely high metric volume, so we left the rest of the services using default cumulative mode. That said, with delta metrics, unexpected failures result in visible gaps in the data, a trade-off we accepted in exchange for reduced memory usage and improved stability. With cumulative metrics, those same failures typically appear as a larger jump between data points rather than a gap.

## Final Collection Architecture

With OTLP now serving as the primary data flow and the fallback StatsD path maintained only where necessary, we arrived at a consistent and future-ready collection architecture. The OTel Collector anchors the pipeline, feeding directly into our Prometheus-based storage backend, with the legacy path available for compatibility.

This groundwork was essential before tackling more complex challenges like aggregation.

## Streaming Aggregation Solution

To keep costs under control, our previous pipeline used an internal fork of Veneur to aggregate away instance-level labels (e.g. pod, hostname) instead of submitting the raw metrics directly to our vendor. In the Prometheus world, we needed a similar aggregation step.

### Rejected Options
We considered several options but ultimately discarded them:

1. **Keep using Veneur**: Continuing with Veneur required a significant rewrite to support Prometheus' protocol and data model, and the fork was an ongoing maintenance burden.

2. **Recording rules**: While recording rules are great for improving query performance, they require storing the raw data in the TSDB first, which undermines our cost saving goal.

3. **m3aggregator**: Although battle-tested at other companies, the architecture seemed more complex than we wanted.

4. **OpenTelemetry Collector**: Lack of support for metric aggregation, despite proposals.

5. **Vector**: No built-in scaling capabilities. Written in Rust, which is not widely adopted at Airbnb.

### Choosing vmagent

We ended up looking into vmagent from VictoriaMetrics, which proved to be the ideal solution:

**Key Advantages:**
- Supports streaming aggregation for Prometheus metrics
- Supports sharding, providing a way to scale horizontally
- Documentation is extremely user-friendly and easy to set up
- It has a small codebase (~10K LOC), so it's easy to understand and modify if needed

### Architecture Implementation
Our architecture has two layers of vmagents: routers and aggregators. Routers are stateless and shard metrics by consistently hashing all labels except the ones you want to aggregate away (e.g. "pod", "host"). Aggregators do the aggregation (i.e. summing over counters) and maintain the in-memory state of outputs (i.e. the current running total). On the command line, each router is passed a static list of aggregator hostnames (Kubernetes gives StatefulSet pods stable network identity). This simple approach avoids additional service discovery dependencies and keeps the metrics sharding consistent between pods.

Once we figured out how to scale vmagent, we made a few internal customizations to support our metrics environment (including native histogram support and Mimir-style multitenancy). More generic changes were contributed back upstream (PRs 5931, 5938, 5990).

## Results and Outcomes

### Scale Achievements
We achieved our goal of aggregating metrics: our single production cluster scaled out to hundreds of aggregators, ingesting over 100 million samples per second.

### Cost Reduction
In addition to reducing the overall cost by an order of magnitude, our new aggregator pipeline provides another benefit. Because it's centralized and processes ALL our metrics, it's a convenient and powerful tool for other types of transformations. When users deploy a bad instrumentation change, it's handy to drop problematic metrics. When users temporarily need raw metrics, we use it to dual-emit raw metrics on the fly.

### Sparse Counters Optimization
After migrating to our new Prometheus-based metrics pipeline, we noticed our PromQL queries over certain counters were consistently undercounting compared to our previous vendor. The root cause lies in how Prometheus computes rates of change from cumulative counters, which presented additional challenges we had to address in our implementation.

## Key Technical Takeaways

1. **Dual-write migration** allows for safe transition between protocols while maintaining system stability
2. **Delta temporality** is crucial for high-cardinality metrics to prevent memory issues
3. **vmagent** provides excellent streaming aggregation capabilities with horizontal scaling
4. **OTLP** offers significant performance and reliability benefits over legacy protocols
5. **Incremental migration** with proper testing ensures successful large-scale infrastructure changes

This migration demonstrates how thoughtful planning and careful implementation can lead to dramatic improvements in monitoring infrastructure, enabling better observability at scale while reducing costs and improving performance.