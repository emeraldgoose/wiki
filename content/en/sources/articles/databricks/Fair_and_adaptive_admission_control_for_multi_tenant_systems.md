---
title: "Fair and adaptive admission control for multi-tenant systems"
description: "Databricks' Adaptive Admission Control (AAC): zero-configuration overload protection in the unified RPC framework — a Hiccup Sampler measuring JVM scheduling delays adjusts concurrency, a semaphore-like Admission Controller + Load Shedding Controller + Priority Gate preserve tenant fairness; in one overload incident, non-offending tenants' availability stayed 99.79% vs 91.43% before AAC with p90 latency 327ms→52ms."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems"
blog: databricks
published_date: 2026-12-06
---

# Fair and adaptive admission control for multi-tenant systems

**Source**: [databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems) · **Published**: 2026-12-04

## Overview

At Databricks, a large-scale shared platform where hundreds of microservices serve thousands of tenants faces the fundamental challenge of tenant isolation: an unexpected traffic surge or resource-intensive operation from one customer can propagate through shared services and degrade platform performance for others. Distributed rate limiting (an earlier post) provides the first line of defense and baseline tenant isolation — but predefined rate limits can't respond to real-time process health or account for requests with substantially different execution costs (a spike from one tenant or a degraded replica can still cause overload).

The complement is Adaptive Admission Control (AAC): integrated directly into the unified RPC framework, a zero-configuration safeguard monitoring process health, dynamically adjusting local concurrency, and preserving tenant fairness under overload — on by default for JVM services (Model Serving, AI Gateway, Genie) and recently extended to Rust, Go, and Python services (AI Functions). Production results: in one overload incident, availability for non-offending tenants stayed at 99.79% (vs 91.43% in a similar incident before AAC), with p90 latency falling from 327 ms to 52 ms.

Why static limits fail: (1) they count requests while load depends on what requests *do* — one expensive query can consume as much as many cheap lookups, so a low limit needlessly rejects cheap traffic and a high limit lets expensive requests overload without being reached; (2) they assume fixed capacity — a GC pause, CPU throttling, degraded node, or slow downstream shrinks what a replica can handle, but a pre-chosen limit doesn't shrink with it; requests queue, clients retry, slowdown spreads. AAC's four principles: tenant fairness (isolate the excess-load source, preserve others' availability), real-time response (each process's own local control loop — no network call to a centralized service), zero-configuration (no manual thread-pool/concurrency/queue tuning per workload), work-conserving (fair throttling only when unhealthy — a healthy server doesn't throttle).

The architecture sits in the inbound RPC request path deciding admit/queue/reject per request, with four components: Hiccup Sampler (background thread measuring JVM scheduling delays every few ms; the control loop adjusts the active concurrency limit — delays up → limit down, healthy-and-near-limit → limit up), Admission Controller (semaphore-like enforcement of the active limit; permits admit, otherwise load-shedding path), Load Shedding Controller (enqueues requests to [truncated]), and Priority Gate — built on ideas from LinkedIn Hodor (JVM scheduling delays as overload signal), Netflix concurrency-limits (adaptive concurrency), Amazon multi-tenant fairness (tenant identity as first-class input), WeChat DAGOR (traffic priority across service boundaries), and Meta Fail at Scale (CoDel queue draining), with Uber's Cinnamon independently arriving at a similar architecture.

## Key points

- **The gap.** Static rate/concurrency limits can't respond to process health or request-cost heterogeneity — overload still spreads through retries and dependent services.
- **The four principles.** Tenant fairness, real-time local control loops (no centralized calls), zero-configuration, work-conserving (healthy servers don't throttle).
- **The mechanism.** Hiccup Sampler (JVM scheduling delays → concurrency limit adjustment) + Admission Controller (semaphore) + Load Shedding Controller + Priority Gate — in the unified RPC path, default-on.
- **The results.** One overload incident: 99.79% vs 91.43% non-offending-tenant availability, p90 327ms → 52ms; now across JVM + Rust/Go/Python services.

## Details

### Why the hiccup signal

The overload signal must be local (no centralized-call latency budget) and reflect what the process can actually handle *now* — JVM scheduling delays (hiccups) are exactly that: a direct measurement of the process's own responsiveness without instrumenting every request type. The control loop's two-direction adjustment (limit down on delays, limit up when healthy and near-limit) is what makes it adaptive rather than merely protective — the work-conserving principle.

### Why fairness needs the tenant as first-class input

Adaptive concurrency alone (Netflix-style) protects the server but not the tenants: under overload, the shedding decision must isolate the *source* of excess load. Making tenant identity a first-class admission input (workspace/account-level granularity, informed by Amazon's multi-tenant fairness work) is what converts overload protection into tenant isolation — the 99.79% non-offending-tenant availability being the measured outcome of that design.

## References

- Source: [databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems)