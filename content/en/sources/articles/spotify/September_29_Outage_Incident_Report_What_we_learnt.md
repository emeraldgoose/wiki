---
title: "September 29 Outage Incident Report: What we learnt"
description: "Spotify's incident report on the September 29 outage triggered by conflicting deployment-system changes"
tags: [source, spotify, reliability, incident-response, kubernetes, en]
locale: en
source_url: "https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt"
blog: spotify
published_date: "2026-11-29"
---

# September 29 Outage Incident Report: What we learnt

**Source**: [spotify](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt) · **Published**: 2026-11-27

## Overview

On September 29, Spotify experienced an outage that disrupted users' access to the platform. This outage was triggered by a series of changes to the deployment platforms that resulted in a set of conflicts that ended up impacting the main authentication system. This had a cascading effect across the fleet, leading to a long tail in resolution. Spotify shares these learnings to hold itself accountable and improve the service.

## The Deployment System Context

Spotify's deployment system deploys two main types of workloads: regular Kubernetes Deployments, and Argo Rollouts. These workload types are similar, but the schema for defining them differs slightly. Spotify deploys these workloads via ArgoCD to one test environment and to several production environments.

## What Happened

- Two changes were rolled out to the deployment system that were independently tested, but conflicted when combined. The first change affected how test environments are configured (e.g., testing runs fewer instances, and different resource settings).
- The conflict: one rollout changed the type of the deployed workloads (from Kubernetes Deployment to Argo Rollout), and the second changed which configuration parameters are excluded from the automated diff. Because of how these interacted, configuration drift went undetected for affected services.
- This only happened under certain conditions: the affected services needed to use Argo Rollouts but also have a testing environment. Among the services affected was one that's critical to keeping people logged in, and the impact cascaded across the fleet.

## Why This Matters

- **Independently tested changes can conflict in combination**: Integration testing of platform changes matters as much as unit-level testing
- **Diff-exclusion logic is safety-critical**: Changing what the automated diff ignores can hide configuration drift
- **Rare condition combinations still bite**: Argo Rollouts + test environment was the narrow intersection where the failure lived
- **Authentication is a blast-radius multiplier**: An auth outage cascades across every service that depends on it

## Source

- **Original Article**: [https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt)