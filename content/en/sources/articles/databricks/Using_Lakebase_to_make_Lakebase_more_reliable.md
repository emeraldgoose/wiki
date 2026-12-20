---
title: "Using Lakebase to make Lakebase more reliable"
description: "How Databricks built an autonomous AI software factory using Lakebase Postgres as persistent memory to automatically investigate and fix reliability issues"
tags: [source, databricks, lakebase, reliability, ai, automation, software-factory, en]
locale: en
source_url: "https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable"
blog: databricks
published_date: "2026-12-21"
---

# Using Lakebase to make Lakebase more reliable

**Source**: [databricks](https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable) · **Published**: 2026-12-18

## Overview

As software development increasingly relies on autonomous agent factories for code generation, the traditional human-driven software lifecycle creates critical bottlenecks in reliability management. When shipping velocity accelerates through AI-assisted development, all downstream processes—including testing, monitoring, incident response, and root cause analysis—must scale accordingly. If problem detection and resolution still depend on individual engineers manually investigating logs and traces, these processes become the primary constraint on overall system velocity. Databricks faced exactly this challenge with Lakebase, their managed Postgres service, where large-scale incidents already had a well-defined fast response path with immediate engineer paging and rapid fixes. However, the more insidious problem was everything below the alerting threshold: the smaller failures and gradual degradation that never trigger emergency response but accumulate to create substantial reliability issues over time.

To address this systematically, Databricks constructed an AI-powered software factory specifically designed to investigate Lakebase availability issues and autonomously propose fixes. Operating continuously, the system identifies availability dips in production telemetry every hour, then automatically initiates investigation workflows where agents analyze potential root causes. This represents a fundamental shift from reactive, human-triggered incident response to proactive, automated reliability management that scales with the pace of AI-accelerated development. The factory approach ensures that reliability work no longer competes with feature development for scarce engineering attention, but instead operates as a continuous, automated process that maintains quality standards as development velocity increases.

## Key points and findings

- **AI software factory for reliability**: Databricks built a specialized AI factory that continuously investigates Lakebase availability issues and proposes fixes. Every hour, the system scans production telemetry for availability dips, and agents automatically investigate potential root causes, creating a proactive reliability management system.

- **Lakebase Postgres as factory memory**: The factory uses Lakebase Postgres itself as its persistent memory, storing all investigations, evidence, verdicts, and test results in standard Postgres tables. Each stage of the workflow picks up exactly where the previous one stopped, ensuring work continuity beyond any single agent session.

- **Human-in-the-loop verification**: Engineers review factory work through a Databricks App running on the same database. They examine the evidence and either confirm or reject each proposed root cause, or send it back with feedback for further investigation. Critically, an engineer still approves every pull request, maintaining human oversight of all changes.

- **Evolution of automation levels**: The system demonstrates a progressive maturity model, from AI-triaged dips with humans doing root-cause analysis, to agents performing analysis while service owners validate it, to agents opening tested fixes while people approve the pull requests.

- **SLAyer reliability flywheel**: The system, named SLAyer, operates as a continuous improvement mechanism that gets better with every case, learning from previous investigations to improve future root cause analysis accuracy and fix proposal quality.

- **Complete technology stack integration**: The factory leverages three complementary Databricks technologies: the Lakehouse for large-scale data analysis, Lakebase Postgres for transactional case storage and workflow state, and Databricks Apps for the human review interface.

- **Cost-conscious design**: The architecture includes specific provisions for managing token costs, recognizing that without careful design, AI-driven investigation costs can escalate rapidly and undermine the economic benefits of automation.

## Technical architecture and implementation

The factory's architecture demonstrates sophisticated design in balancing automation with human oversight. The workflow proceeds through several distinct phases: detection of availability anomalies in production telemetry, automated initial investigation by AI agents, evidence collection and root cause analysis, and finally human review and approval before any changes reach production.

The choice of Lakebase Postgres as the factory's memory store is particularly strategic—it demonstrates confidence in their own product while providing the transactional guarantees and relational data model needed for complex workflow state management. Each investigation case is stored as a structured record with associated evidence, enabling agents to build on previous work and allowing engineers to audit the complete decision trail.

The Databricks App interface provides the critical human-in-the-loop component, allowing service owners and reliability engineers to review proposed root causes and evidence before any fixes are implemented. This ensures that automated systems augment rather than replace human judgment in critical decision-making, while still dramatically reducing the manual investigation burden.

The system's design addresses several key challenges in AI-driven operations: maintaining context across long-running investigations, managing computational costs through efficient agent orchestration, and ensuring that automated fixes meet the same quality standards as human-authored changes. The factory's continuous operation—scanning hourly and investigating automatically—means that reliability issues are addressed before they compound into larger problems, fundamentally improving the service's reliability posture.

This approach represents a template for how organizations can build self-improving reliability systems using AI agents, persistent memory stores, and human oversight, creating a sustainable model for maintaining quality as development velocity increases through AI-assisted development.