---
title: "How Twilio modernized billing at 70% lower cost with Amazon Redshift"
description: "How Twilio's Commerce Platform team rebuilt its billing pipeline on Amazon Redshift Serverless"
tags: [source, aws-big-data, data-engineering, aws, redshift, billing, kafka, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift"
blog: aws-big-data
published_date: "2026-11-29"
---

# How Twilio modernized billing at 70% lower cost with Amazon Redshift

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift) · **Published**: 2026-11-19

## Overview

This post (co-written with Sean McKibben from Twilio) describes how Twilio's Commerce Platform team modernized their billing pipeline by migrating from a legacy MySQL system to a modern data architecture on AWS. The new billing platform is built on Amazon Redshift Serverless, with streaming ingestion using Amazon Managed Streaming for Apache Kafka (Amazon MSK) and Zero-ETL integration with Amazon Aurora MySQL.

As the team put it: "Our billing transformation with Amazon Redshift empowered the business to deliver new ways of selling which were impossible to consider before. The fact that it did this while simultaneously reducing costs by 70% and reducing operational overhead told us how powerful the approach was."

## Challenges with the Legacy System

The legacy MySQL billing system suffered from:

- **Processing slowdowns**, with backlogs sometimes taking hours to clear.
- **Operational fragility** because of frequent ETL failures requiring engineers to spend more time troubleshooting pipelines than delivering new features.
- **Higher infrastructure costs** that were disproportionate to the business value delivered. It also lacked the flexibility to smoothly deliver features like backdated changes to pricing models or complex organizational lifecycles.

## The New Architecture's Advantages

- **Serverless operations**: Amazon Redshift Serverless eliminates provisioning, capacity planning, and failover management. Compute scales automatically in response to workload demand, optimizing cost without manual intervention.
- **Real-time streaming ingestion**: Billing events stream continuously through Amazon MSK. Amazon Redshift streaming ingestion delivers near real-time event data directly into the data warehouse with no intermediate storage layer required.
- **Transactional integrity**: Using serializable isolation with Amazon Redshift helped deliver consistent query results across concurrent workloads, preventing data anomalies that would otherwise require custom reconciliation logic.

## Why This Matters

- **70% cost reduction**: Modernization paid for itself while improving capability
- **Zero-ETL pattern**: Aurora MySQL integrates into Redshift without explicit ETL pipelines
- **Streaming-native billing**: Billing events flow continuously rather than in batches
- **Correctness as a feature**: Serializable isolation addresses billing's zero-tolerance for data anomalies

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift](https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift)