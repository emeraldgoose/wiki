---
title: "Monitoring reliably at scale"
description: "What happens when your observability stack depends on the very systems that are failing? This post examines the circular dependency risks of monitoring on shared production clusters versus dedicated clusters, and the isolation-versus-overhead tradeoff at Airbnb scale."
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/monitoring-reliably-at-scale"
blog: airbnb
published_date: "2026-12-02"
---

# Monitoring reliably at scale

**Source**: [airbnb](https://airbnb.tech/infrastructure/monitoring-reliably-at-scale) · **Published**: 2026-05-07

## Overview

When an incident hits, teams lean on observability to answer the only questions that matter: what's broken, and why? Monitoring systems are designed to help answer these questions, and they usually do. But what happens when your observability stack is dependent on the same systems that are failing? In that moment, the dashboards go dark, alerts stop firing, and the tools meant to guide recovery become part of the outage. This creates a dangerous paradox where the monitoring systems meant to detect and resolve problems become unavailable when problems occur. At Airbnb's scale, this challenge is magnified by the complexity of thousands of interconnected services and the critical need for high availability.

## Key points and findings

- **Shared production cluster risk**: Running observability on shared production clusters minimized operational overhead but created tight coupling to the very applications being monitored
- **Dedicated cluster isolation**: Operating separate Kubernetes clusters provided full isolation but required deep operational expertise and ongoing maintenance
- **Operational expertise gap**: The small but mighty observability team was reluctant to take on the additional operational burden of dedicated clusters
- **Circular dependency challenge**: Traditional approaches created hidden risks where observability systems depended on the same infrastructure they were meant to monitor

## Technical details

Airbnb faced a fundamental challenge in monitoring at scale: how to maintain observability when the systems being monitored could fail. The initial approach of running observability on shared production clusters minimized operational overhead but created dangerous circular dependencies. When monitoring systems depend on the same infrastructure they're meant to protect, a failure in one area can cascade, taking down both the applications and the monitoring systems simultaneously. The alternative of dedicated Kubernetes clusters provided better isolation but introduced significant operational complexity. This required deep expertise in cluster management, networking, and infrastructure maintenance—resources that the observability team, while skilled, was stretched thin maintaining. The solution needed to balance isolation from operational overhead while maintaining the reliability that Airbnb's guests and hosts depend on. This challenge led to innovative approaches in network architecture, cluster design, and monitoring strategy that could provide true independence from the systems being monitored.