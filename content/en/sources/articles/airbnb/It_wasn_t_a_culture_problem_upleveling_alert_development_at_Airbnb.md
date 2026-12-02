---
title: "It wasn't a culture problem: upleveling alert development at Airbnb"
description: "Observability as Code brings software discipline to alerting, yet alert behavior often stays unvalidated until production. Airbnb closed that workflow gap with fast feedback loops to preview, validate, and test alerts, scaling from 1,000 to 300,000 alerts on its Interferon platform."
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/it-wasnt-a-culture-problem-upleveling-alert-development-at-airbnb"
blog: airbnb
published_date: "2026-12-02"
---

# It wasn't a culture problem: upleveling alert development at Airbnb

**Source**: [airbnb](https://airbnb.tech/infrastructure/it-wasnt-a-culture-problem-upleveling-alert-development-at-airbnb) · **Published**: 2026-03-04

## Overview

Observability as Code (OaC) — defining alerts, dashboards, and SLOs via code rather than UI — is table stakes for large engineering organizations. With OaC, observability adopts software development's version control, code review, and testing processes, achieving the same level of discipline as a result. At Airbnb's scale (thousands of engineers and services), this is the foundation that lets teams ship confidently while maintaining the reliability our guests and hosts depend on. Yet there's a critical gap in most OaC workflows. While we bring rigor to alert definitions through code review and version control, the actual behavior of those alerts often can't be validated until they're live. Production becomes the proving ground, where problems surface either as noise that erodes trust or silence that creates blind spots.

## Key points and findings

- **Workflow gap identified**: High alert noise tolerance appeared to be a culture problem but was actually a gap in the developer workflow
- **Feedback loops solution**: Built accessible, fast feedback loops to preview, validate, and test alert behavior before deployment
- **North Star vision**: Product teams should receive out-of-the-box, best-practice monitoring from platform teams when adopting new technologies
- **Scalability journey**: Started with 1,000 alerts over 10 years ago, now managing 300,000 alerts through their Interferon platform

## Technical details

Airbnb's Observability as Code implementation addresses a critical limitation in traditional monitoring workflows. While code review and version control provide rigor to alert definitions, the actual alert behavior often remained unvalidated until production deployment. This created a situation where alerts could either generate excessive noise (eroding team trust) or fail to trigger when needed (creating dangerous blind spots). The solution involved developing comprehensive feedback loops that allow engineers to preview, validate, and test alert behavior before deployment. This includes simulation capabilities, historical backtesting, and real-time validation tools. The platform's evolution from 1,000 to 300,000 alerts demonstrates its success in scaling monitoring practices across thousands of engineers and services. The North Star vision ensures that when product engineers adopt Kubernetes, service frameworks, or databases, they receive monitoring that follows best practices without requiring deep platform expertise.