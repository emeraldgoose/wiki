---
title: "Rethinking read replicas for the lakebase architecture"
description: "How Lakebase read replicas differ from traditional Postgres replicas — seconds to create, no duplicated storage, autoscaling"
tags: [source, databricks, data-engineering, postgres, lakebase, cloud-architecture, en]
locale: en
source_url: "https://www.databricks.com/blog/rethinking-read-replicas-lakebase-architecture"
blog: databricks
published_date: "2026-11-29"
---

# Rethinking read replicas for the lakebase architecture

**Source**: [databricks](https://www.databricks.com/blog/rethinking-read-replicas-lakebase-architecture) · **Published**: 2026-11-26

## Overview

The idea behind read replicas makes sense: when your app gets busy, you add a couple of read-only replicas, route the heavy reads to them, and let the primary focus on writes. In practice, that rarely works well. In traditional managed Postgres, a replica is a physical clone of the primary: its own instance, its own storage volume, and its own copy of every page. That makes replicas impractical for scaling reads on the go. They take minutes to hours to create, each one adds a full copy of the data to your bill, and they keep running long after the traffic spike is gone. What was supposed to be a nimble way to scale reads turns into one more instance to manage.

## Deploying a Replica Is Deploying a New Instance (in traditional Postgres)

- RDS takes a snapshot of the primary instance.
- It provisions a new instance from that snapshot, with its own compute and its own storage volume, and the volume has to be filled with the snapshot's data.
- The primary keeps taking writes the whole time, so once the new instance is up, it uses Postgres streaming replication to catch up with every change made since the snapshot, and to keep up from then on.

## Rethinking Read Replicas in the Lakebase

It all starts with compute and storage being separate:

- **A lakebase replica is just another compute**: On the lakebase architecture, a read replica is just another compute on the storage the primary already uses.
- **Lakebase replicas don't duplicate storage**: Ready in seconds, adds no storage to the bill.
- **Lakebase replicas autoscale and scale to zero**: Replicas scale with read load and disappear when idle.
- **You pay for compute only while it's working**; you don't pay for a second copy of the data.

## Read Replicas Suddenly Get Useful: 7 Use Cases

The article enumerates seven workload types that become practical with lightweight replicas, including launches, dashboards, background jobs, read-only access for AI agents, and agents that add read capacity for their own tasks.

## Why This Matters

- **Replicas as ephemeral compute**: Disaggregated storage turns a heavyweight clone into a lightweight attachment
- **Per-workload read scaling**: Spin up read capacity for a launch or a dashboard, then let it scale to zero
- **AI agents as consumers**: Agents can add read capacity for their own tasks without standing infrastructure
- **Cost model aligned with use**: Pay for replica compute only while it serves reads

## Source

- **Original Article**: [https://www.databricks.com/blog/rethinking-read-replicas-lakebase-architecture](https://www.databricks.com/blog/rethinking-read-replicas-lakebase-architecture)