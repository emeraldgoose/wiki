---
title: "How we raised Databricks cluster rate limits by 7.5×"
description: "Databricks replaced fixed request-rate limits for cluster creation with adaptive concurrency limits that track in-flight provisioning workflows and system health, raising cluster creation throughput by 7.5× while containing retry storms."
tags: [source, databricks, data-engineering, infrastructure, en]
locale: en
source_url: "https://www.databricks.com/blog/how-we-raised-databricks-cluster-rate-limits-75"
blog: databricks
published_date: 2026-12-05
---

# How we raised Databricks cluster rate limits by 7.5×

**Source**: [databricks](https://www.databricks.com/blog/how-we-raised-databricks-cluster-rate-limits-75)
**Published**: 2026-11-18

## Overview

Cluster creation looks like a fast API call but is a long-running operation underneath. The handler that receives a CreateCluster request validates it, records a work item and returns in milliseconds; the real work — coordinating services, updating state, provisioning virtual machines across AWS, Azure and Google Cloud — runs asynchronously afterwards and can take minutes. How long it takes depends on the health and capacity of dependencies, especially cloud providers. That mismatch is why a fixed request-rate limit protects this system poorly: the API-level limiter counts requests entering the door, not the amount of provisioning work actually in flight.

The Compute Platform team had historically protected the system with fixed request-rate limits tuned against expected load patterns. That grew harder as workloads diversified and dependency failures became routine. Conservative limits turned away customer requests even when spare capacity existed, yet kept accepting new work while the system or a cloud provider slowed down, so engineers manually lowered limits during incidents and raised them again afterwards. A single number had to cover both healthy and degraded days, and it did neither well.

The fix was to stop counting requests and start counting active operations. Each accepted cluster-creation workflow now holds a slot until its entire provisioning operation finishes, and the number of slots is adjusted adaptively based on capacity signals. The team reports this raised cluster creation throughput by 7.5× while keeping a fixed API request-rate ceiling as a final guardrail against exceptionally high incoming traffic.

## Key points

- The limiter was moved from the API entry point to the actual unit of work: one slot per in-flight cluster-creation workflow, held from request acceptance until provisioning (including background work after the API returns) completes.
- Concurrency, not request rate, is the quantity that matches capacity for long-running operations. One workflow can provision many VMs, so a slot has no fixed resource cost; running clusters and allocated vCPUs are measured separately.
- The slot limit is adaptive: when signals such as provisioning duration or saturated thread pools indicate congestion, the controller reduces concurrent provisioning workflows; as conditions recover it cautiously allows more.
- Retries from already-accepted work are invisible to a request-rate limiter and can sustain a retry storm against a struggling dependency; bounding active workflows contains that pressure and lets unfinished work drain.
- Rejections now explain themselves — the response distinguishes "system at capacity" from "too many requests", and requests that would wait too long fail fast with a clear reason instead of a silent timeout.
- The measured rollout outcome: 7.5× higher default cluster-creation request-rate limits, more than 99.99% fewer cluster-creation rate-limit errors in the reported scope, and over a hundred customer-specific rate-limit overrides removed — with no new manual overrides added since.

## Details

The post uses a kitchen analogy to motivate the design: a fixed rule of "ten new orders per minute" both rejects orders when the kitchen is idle and accepts more than it can cook when an oven breaks. The concurrency approach instead keeps a short queue and bounds how many meals are being prepared at once — when an oven breaks, fewer meals start; as capacity returns, more begin. Orders wait only while there is still time to serve them.

The terminology matters operationally. A request-rate limit caps requests per time window and is the right tool for quotas, abuse prevention and protecting the handler itself. A concurrency limit caps active operations and is the right tool when each request unfolds into minutes of background work. The two are complementary: adaptive concurrency protects the provisioning pipeline, and a fixed request-rate ceiling remains as the outer guardrail against traffic surges that are anomalous by any measure.

Several engineering details determine whether the system behaves well in practice. The slot covers the whole workflow, not just the API call, and does not require holding a thread. When the limit drops, new operations stop starting but active ones still need time to finish, so the controller's response time matters for workflows that run minutes. Retries inside active workflows need backoff and attempt caps so they do not overwhelm a recovering dependency. And because concurrency limiting cannot repair an unavailable dependency, the goal is bounded degradation — keep useful work moving and recover quickly — rather than preventing every failure. The measured result the team highlights is 7.5× higher cluster creation throughput, achieved by letting customers run at full throttle when capacity allows and easing off only when the system struggles.

## References

- Original article: [https://www.databricks.com/blog/how-we-raised-databricks-cluster-rate-limits-75](https://www.databricks.com/blog/how-we-raised-databricks-cluster-rate-limits-75)
