---
title: "From static rate limiting to adaptive traffic management in Airbnb's key-value store"
description: "Every lookup on Airbnb, from search to customer support, ultimately hits Mussel, the multi-tenant key-value store for derived data. This post covers the shift from static rate limiting to adaptive traffic management with resource-aware rate control, criticality-tiered load shedding, and hot-key detection."
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/from-static-rate-limiting-to-adaptive-traffic-management-in-airbnbs-key-value-store"
blog: airbnb
published_date: "2026-12-02"
---

# From static rate limiting to adaptive traffic management in Airbnb's key-value store

**Source**: [airbnb](https://airbnb.tech/infrastructure/from-static-rate-limiting-to-adaptive-traffic-management-in-airbnbs-key-value-store) · **Published**: 2026-02-25

## Overview

Every request lookup on Airbnb, from stays, experiences, and services search to customer support inquiries ultimately hits Mussel, our multi-tenant key-value store for derived data. Mussel operates as a proxy service, deployed as a fleet of stateless Kubernetes pods that handle millions of predictable point and range reads daily. During peak events, however, the system must absorb several-fold higher volume, terabyte-scale bulk uploads, and sudden bursts from automated bots or DToS attacks. This traffic volatility requires sophisticated quality of service (QoS) mechanisms to ensure reliable performance. The first-generation QoS system provided basic isolation but couldn't effectively handle the complex challenges of modern traffic patterns, leading to the development of a more adaptive traffic management system.

## Key points and findings

- **Resource-aware rate control (RARC)**: Charges each request in request units (RU) that reflect rows, bytes, and latency, rather than treating all requests equally
- **Load shedding with criticality tiers**: Guarantees that high-priority traffic (e.g., customer support, trust and safety) stays responsive when capacity evaporates
- **Hot-key detection & DDoS mitigation**: Detects skewed access patterns in real time and shields the backend by caching or coalescing duplicate requests before they hit the database
- **Cost variance problem**: Previously, a one-row lookup and a 100,000-row scan were treated equally despite vastly different backend loads
- **Traffic skew challenges**: Per-caller rate limits provided client-level isolation but were blind to data access patterns, leaving the system vulnerable to hot keys

## Technical details

The new adaptive traffic management system addresses several critical limitations of the previous static rate limiter. The resource-aware rate control (RARC) system assigns different request units based on actual resource consumption, enabling more accurate cost allocation and capacity planning. Load shedding with criticality tiers ensures that essential services remain available even during extreme load conditions, while hot-key detection provides real-time protection against both legitimate traffic spikes and malicious DDoS attacks. The system uses the P² algorithm for dynamic calculation of quantiles and histograms without storing observations, allowing for efficient real-time analysis of traffic patterns. This comprehensive approach transforms Mussel from a simple key-value store into an intelligent traffic management system that can handle the unpredictable demands of modern web applications while maintaining high availability and performance for critical business functions.