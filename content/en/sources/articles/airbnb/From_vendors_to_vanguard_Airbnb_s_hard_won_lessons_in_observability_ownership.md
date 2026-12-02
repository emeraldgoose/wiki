---
title: "From vendors to vanguard: Airbnb's hard-won lessons in observability ownership"
description: "Airbnb initially outsourced observability to vendors, but ingestion-based pricing and misaligned incentives pushed the company toward internal ownership. This post shares the hard-won lessons of that transition: storage validation, migration tooling, customer education, and phased rollout."
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/from-vendors-to-vanguard-airbnbs-hard-won-lessons-in-observability-ownership"
blog: airbnb
published_date: "2026-12-02"
---

# From vendors to vanguard: Airbnb's hard-won lessons in observability ownership

**Source**: [airbnb](https://airbnb.tech/infrastructure/from-vendors-to-vanguard-airbnbs-hard-won-lessons-in-observability-ownership) · **Published**: 2026-03-18

## Overview

Observability — the function of providing visibility into the performance and reliability of applications using metrics, logs and traces — is one of the most important tools of the Infrastructure group at any company. Without a reliable, cost-effective, and user-friendly observability platform, organizations limit their ability to empower engineers to assess, support, and improve the reliability of their applications. Like many of its peers, Airbnb initially outsourced its observability needs to vendors. However, as the company matured, its needs diverged from typical vendor incentives. Vendors typically charge by the amount of data ingested, causing Airbnb's costs to rise while not automatically leading to faster insights or reduced mean time to detect (MTTD) or repair (MTTR). This misalignment prompted Airbnb to transition from vendor dependency to internal observability ownership.

## Key points and findings

- **Storage validation**: Ensure the storage engine can handle required scale and observe behavior during incidents
- **Migration tooling**: Deliver translator tools to migrate existing dashboards and alerts to the new system
- **Customer education**: Invest in customer-facing documentation, education, and training programs
- **Phased rollout**: Introduce new visualization tools to small user groups, allowing adjustment time while gathering UX feedback before scaling deployment

## Technical details

The transition from vendor to self-managed observability required careful planning and execution. Airbnb's approach began with validating that their chosen storage engine could handle the required scale and perform adequately during real-world incidents. The team developed comprehensive migration tooling to translate existing dashboards and alerts, ensuring continuity of service during the transition. Significant investment was made in customer-facing documentation and training programs to empower engineers with the knowledge needed to effectively use the new platform. A phased rollout strategy was implemented, starting with a small set of users who could provide valuable feedback on user experience gaps. This approach allowed the team to refine the system before scaling deployment across the organization. The result was a more cost-effective observability solution that better aligned with Airbnb's specific needs, providing faster insights and improved reliability metrics compared to the vendor-based approach.