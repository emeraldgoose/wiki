---
title: "How Klaviyo processes 3 billion daily events at scale with Amazon MSK Express"
description: "How Klaviyo migrated from RabbitMQ to Amazon MSK Express brokers to scale its event pipeline"
tags: [source, aws-big-data, data-engineering, aws, kafka, msk, streaming, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express"
blog: aws-big-data
published_date: "2026-11-29"
---

# How Klaviyo processes 3 billion daily events at scale with Amazon MSK Express

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express) · **Published**: 2026-11-19

## Overview

Klaviyo (NYSE: KVYO) is an autonomous business-to-consumer (B2C) customer relationship management (CRM) platform used by more than 200,000 brands to understand and act on customer relationships in real time. Every personalized email, SMS, and push notification that Klaviyo sends depends on a streaming pipeline that ingests roughly 3 billion events per day. These events range from email opens and website visits to purchase completions and cart abandonments.

This post shares how Klaviyo migrated from RabbitMQ to Amazon Managed Streaming for Apache Kafka (Amazon MSK) Express brokers. It also shows how Amazon MSK Express let a small team scale its event pipeline ahead of Black Friday/Cyber Monday (BFCM) 2025. With Amazon MSK Express, Klaviyo delivered more than 22.7 billion messages during the peak period, up significantly year over year.

## The Requirements

The event pipeline must meet four demanding goals:

- **Absorb extreme bursts**: BFCM drives roughly 7 times normal event volume, concentrated into five days.
- **Serve two service level objective (SLO) classes on one pipeline**: Real-time triggers (5-second SLO) and analytics aggregates (20-minute SLO) share infrastructure, so slower work can never hold up time-critical events.
- **Zero data loss**: Every event is a customer interaction that drives personalized marketing, so nothing can be silently dropped.

## Architecture Highlights

- **Event gateway cluster**: The entry point for all inbound events (email opens, clicks, site activity, API calls), running on express.m7g.4xlarge brokers in the US, with a second cluster in the EU.
- **Three-tier priority topics**: Events are routed to priority topics (p10, p20, p30) with 360 partitions each. The partition count is set by the consumer topology rather than the broker count.
- **Graduated retry architecture**: Five retry delay levels with exponential backoff, plus a dead-letter queue, so no event is silently dropped.

## Scaling for Black Friday with MSK Express

With MSK Express brokers, the small team scaled the pipeline ahead of BFCM 2025 and delivered over 22.7 billion messages during the peak — absorbing the roughly 7x burst while keeping both SLO classes healthy and losing no events.

## Why This Matters

- **RabbitMQ to Kafka migration**: Demonstrates the migration path to a managed Kafka service for high-volume event pipelines
- **Express broker economics**: A small team operated infrastructure that survived peak-season bursts
- **Priority-based routing**: Mixing SLO classes on shared infrastructure without starving time-critical events
- **Resilience by design**: Retry tiers and dead-letter queues make zero data loss an architectural property

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express](https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express)