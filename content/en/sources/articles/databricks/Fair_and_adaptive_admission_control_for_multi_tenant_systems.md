---
title: "Fair and adaptive admission control for multi-tenant systems"
description: "Databricks built AAC, a zero-configuration admission control layer in its RPC framework that adapts concurrency to real-time process health and enforces tenant fairness under overload."
tags: [source, databricks, infrastructure, reliability, en]
locale: en
source_url: "https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems"
blog: databricks
published_date: 2026-12-06
---

# Fair and adaptive admission control for multi-tenant systems

**Source**: [Fair and adaptive admission control for multi-tenant systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems) — Databricks Data + AI Foundations · **Published**: 2026-12-04

## Overview

Operating shared infrastructure for thousands of tenants makes isolation a first-order design constraint. In a multi-tenant platform, a traffic spike or a resource-intensive operation originating with one customer can propagate through shared services and degrade performance for everyone; yet the mechanisms teams usually reach for — static per-tenant rate limits or fixed per-server concurrency limits — react to the wrong signal. They count requests rather than work, and they assume capacity is constant.

Databricks' RPC layer had been protected by a distributed rate-limiting system that established baseline tenant quotas. That system remains the first line of defense, but it cannot observe the health of an individual replica or distinguish a cheap metadata lookup from an expensive query. A garbage-collection pause, CPU throttling or a slow downstream dependency can shrink a replica's effective capacity mid-flight; a limit fixed in advance cannot shrink with it. The result is queuing, retries and cascading failures.

Adaptive Admission Control (AAC) was developed to complement rate limiting with a local, per-process control loop. On by default for JVM services — including Model Serving, AI Gateway and Genie — and recently extended to Rust, Go and Python services such as those behind AI Functions, AAC monitors process health, adjusts a per-process concurrency limit in real time and enforces tenant-fair scheduling when capacity is constrained. The article reports production results from two distinct scenarios: protecting non-offending tenants during an overload incident and safely expanding concurrency beyond a configured ceiling during a traffic surge.

## Key points

- **Boundary conditions are quantified.** In a matched pair of production overload incidents, availability for non-offending tenants improved from 91.43% to 99.79% once AAC was enabled, and their p90 served latency fell from 327 ms to 52 ms.
- **Overload is often a local, not a global, problem.** Static limits fail in two ways: they count requests instead of work, and they assume capacity is fixed. A single expensive query can consume as much CPU and memory as many cheap lookups, while a mandatory GC pause can invalidate the buffer a fixed limit assumed.
- **Fairness is enforced per tenant, not per request.** When permits are scarce, AAC queues requests and orders them by each tenant's recent and active resource consumption rather than arrival order, so the tenant generating the overload bears the rejections.
- **The control loop is deliberately local.** A JVM hiccups sampler measures scheduling delays every few milliseconds; a control loop lowers concurrency when delays spike and raises it when the process grows healthy — no centralized tuning service required.

## Details

### Why static limits fall short

The article's argument against static limits is set out in two steps. First, a rate limit counts requests, but load depends on what those requests do. One expensive scan can consume as much CPU and memory as a large number of cheap metadata lookups; a limit tuned low enough to protect against a burst of expensive work rejects perfectly reasonable cheap requests, while a limit tuned high enough to pass cheap traffic lets a handful of expensive requests saturate the server without the limit ever being reached. Second, a static limit assumes fixed capacity. A garbage-collection pause, CPU throttling, a degraded node or a slow downstream call can temporarily reduce what a replica can process; a concurrency ceiling set in advance cannot follow that curve. In both cases requests queue, clients retry, and latency spreads to dependent services.

Effective protection therefore has to be an in-process mechanism guided by four principles: tenant fairness (contain the source of excess load and preserve availability for others); real-time response (no network round trip to a central service, because each process needs its own local loop); zero-configuration operation (no per-workload tuning of thread pools or queue sizes); and work-conserving behavior (a healthy server should not throttle merely because one tenant uses more resources). Those principles also determine the shape of the implementation: AAC runs inside the request path rather than as an external gate.

### Architecture: four cooperating components

AAC is implemented directly in the inbound RPC path of every service built on Databricks' unified RPC framework, which is what allows one implementation to protect the whole fleet. Four components cooperate. A Hiccup Sampler runs a background thread that measures JVM scheduling delays every few milliseconds. An Admission Controller acts as a semaphore-like gate that enforces the concurrency limit maintained by the sampler. A Load Shedding Controller enqueues requests that cannot acquire a permit, assigning each a queued priority from the tenant's recent and active load plus traffic priority. A Request Scoped Executor (RSE) gives each admitted request a single-threaded executor that multiplexes over a shared, direct-handoff, unbounded cached thread pool.

The runtime flow is straightforward: a request first attempts to acquire a permit; if one is available it is admitted immediately and executes through its RSE; otherwise it enters the fair queue. When a permit is released, it goes to the head of the queue — and, critically, the queue orders by consumption rather than arrival time, a design that subordinates latency amplification to fairness.

### Elastic threading and isolation

Thread management is where AAC's design becomes visible. Before AAC, each JVM service maintained its own thread pools, and thread-pool exhaustion was a common source of overload. The RSE model ties thread usage to AAC's concurrency limit: an RSE runs one task at a time, so a blocking handler occupies a thread for the duration of the request while an asynchronous handler occupies a thread only while executing a callback and holds none while waiting on a downstream call. Across the process, request-processing threads never exceed the number of admitted requests. Because the underlying pool is unbounded, an admitted request never waits for a thread; when AAC lowers the limit under CPU saturation or throttling, the number of occupied threads falls accordingly. The contract is enforced by convention rather than by the runtime — a handler that needs intra-request parallelism can use its own thread pool, whose threads are not counted against the concurrency limit, so sizing that pool remains the application's responsibility.

### Fairness in practice

The fairness mechanism is deliberately simple in its signaling and more interesting in its scheduling policy. AAC tracks per-request statistics for each fairness identity — currently the combination of RPC method and tenant ID — an identity that is extensible without altering the admission algorithm. Each queued request receives a weight derived from the tenant's recent load, its already-admitted work and the request's traffic priority; the more capacity a tenant has consumed or committed to, the lower its position in the queue. Under-constrained requests from underserved tenants therefore drain first as permits free up.

### Two production data points

The first production example compares two similar overload events at the same service, one before AAC and one after. Without it, load from a single tenant degraded availability and tail latency for everyone in the fleet; both offending and non-offending tenants saw elevated rejection rates. With AAC, the offending tenant was isolated while non-offending tenants improved from two perspectives: overall availability rose from 91.43% to 99.79%, and p90 served latency dropped from 327 ms to 52 ms. The improvement is not a matter of raw throughput — it is a redistribution of scarcity: AAC protects the healthy portion of the fleet by shedding work from the single tenant whose load caused the queue to form.

The second example tests the opposite direction. A critical service experienced a sudden surge on a single endpoint while its pods remained healthy and had spare capacity. Under the static configuration the server would have rejected traffic once the configured concurrency limit was reached. With AAC, healthy hiccups signals allowed the maximum concurrency to rise from roughly 100 to around 750, and more than 300 active requests per pod were served without triggering unnecessary rejections. The conclusion drawn is that AAC is work-conserving: it expands admitted concurrency when the process has headroom, rather than permanently throttling to protect against a hypothetical worst case.

## References

- Article: [Fair and adaptive admission control for multi-tenant-systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems) (Databricks Data + AI Foundations, published 2026-12-04; authors Jiaying Wang, Gaurav Nanda and Darci Peoples)
