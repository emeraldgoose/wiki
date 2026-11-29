---
title: "Announcing in-place upgrades from Standard brokers to Express brokers for Amazon MSK"
description: "Amazon MSK now supports in-place upgrades from Standard brokers to Express brokers with a fully managed workflow"
tags: [source, aws-big-data, data-engineering, aws, kafka, msk, streaming, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk"
blog: aws-big-data
published_date: "2026-11-29"
---

# Announcing in-place upgrades from Standard brokers to Express brokers for Amazon MSK

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk) · **Published**: 2026-11-19

## Overview

Amazon Managed Streaming for Apache Kafka (Amazon MSK) now supports in-place upgrades from Standard brokers to Express brokers. With in-place upgrade, you can modernize your existing MSK Provisioned cluster to Express brokers through a fully managed workflow, designed to minimize application changes while helping to maintain high availability throughout.

Express brokers deliver increased stability at higher throughputs, scale up to 20 times faster, and recover up to 90% faster than standard Apache Kafka brokers. The in-place upgrade is a direct path to those benefits. Until now, adopting Express brokers required cluster migration; the in-place upgrade removes that hurdle.

With the in-place upgrade, Amazon MSK adds Express brokers to your existing cluster and moves topics for you, preserving both the cluster endpoint and your Kafka topic offsets. As partitions move, MSK maintains availability throughout the process.

## Prerequisites and Eligibility

Before upgrading, the cluster must meet several requirements:

- **Kafka version and KRaft**: If the cluster runs an earlier version or still uses ZooKeeper, first upgrade to 3.9 and migrate from ZooKeeper to KRaft. The upgrade keeps your existing Kafka version and KRaft configuration on the Express brokers. See In-place ZooKeeper-to-KRaft cluster upgrades for Amazon MSK for more information.
- **Three Availability Zones**: The cluster must be deployed across three Availability Zones.
- **No tiered storage support**: Clusters with tiered storage enabled are not supported.
- **Topic configuration limits**: segment.ms must be set to at least 60,000 milliseconds, and max.message.bytes to no more than 8 MiB.

## Upgrade Workflow

The walkthrough covers:

1. **Move topics (controlled mode only)**: MSK migrates topic partitions to the new Express brokers in a controlled sequence
2. **Validate applications on Express**: Confirm producer and consumer behavior after the transition
3. **Get started with Express brokers on Amazon MSK**: Complete the cutover and operate on Express brokers

## Why This Matters

The in-place upgrade path matters for teams operating Kafka at scale:

- **No cluster migration**: Modernize in place rather than building and cutting over a new cluster
- **Endpoint and offsets preserved**: The cluster endpoint and Kafka topic offsets remain stable across the upgrade
- **High availability maintained**: Partition movement is managed to keep the cluster available
- **Direct access to Express benefits**: Faster scaling (up to 20x) and recovery (up to 90% faster) with greater stability at high throughput

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk](https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk)