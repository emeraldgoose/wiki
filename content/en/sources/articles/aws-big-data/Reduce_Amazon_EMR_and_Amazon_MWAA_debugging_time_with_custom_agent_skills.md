---
title: "Reduce Amazon EMR and Amazon MWAA debugging time with custom agent skills"
description: "ZS Associates cut MWAA incident root-cause analysis from ~2 hours to minutes by encoding operational knowledge as SKILL.md custom skills for AWS DevOps Agent — pattern extraction, decision-tree authoring, read-only deployment, and validation with induced failures."
tags: [source, article, huggingface, aws, data-engineering, agents, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills"
blog: aws-big-data
published_date: 2026-12-07
---

# Reduce Amazon EMR and Amazon MWAA debugging time with custom agent skills

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills)

## Overview

When an Amazon EMR job fails or an Apache Airflow DAG on Amazon MWAA stops running, the on-call engineer faces a familiar debugging challenge: navigate dozens of CloudWatch metrics, dig through executor logs, piece together root causes — hours of manual investigation, even for experienced engineers. At ZS Associates, engineers estimated MWAA incident root-cause analysis at about 2 hours on average.

AWS DevOps Agent is a generative AI service that automates incident investigation — querying telemetry, correlating signals, surfacing root-cause hypotheses in natural language. By default it understands common AWS services, but not the specific failure patterns, metric thresholds, or operational runbooks unique to your EMR clusters and MWAA environments. Custom skills close that gap: the team's operational knowledge is encoded in a structured Markdown file (SKILL.md) — decision trees, investigation steps, service-specific thresholds — that the agent uses when a relevant incident fires. Skills are based on the open Agent Skills specification (DevOps Agent supports its non-executable subset: Markdown, PDFs, images, data files), making them portable and shareable.

The solution's four phases: extract operational patterns (mine past incidents and runbooks for the top failure categories); author SKILL.md files (decision trees and step-by-step procedures in the skill format); deploy in the AWS DevOps Agent web app (upload to your Agent Space); validate with induced failures (intentionally trigger known failures to confirm the agent reaches the correct root cause).

## Key points

- **The baseline.** MWAA incident root-cause analysis took ~2 hours on average at ZS Associates; manual investigation requires navigating dozens of metrics and executor logs.
- **The gap DevOps Agent has.** Generic AWS knowledge, not your EMR/MWAA failure patterns, thresholds, or runbooks.
- **The mechanism.** SKILL.md files (Agent Skills spec's non-executable subset: Markdown/PDF/images/data files) carrying decision trees, investigation steps, thresholds — picked up by the agent when a matching incident fires.
- **Four phases.** Pattern extraction → SKILL.md authoring → Agent Space deployment → validation with induced failures.
- **Investigation flow.** CloudWatch alarm (routed via EventBridge) or engineer question → agent picks the matching skill → reads metrics, EMR/MWAA APIs, S3 logs through a read-only role → returns root cause, evidence, ranked remediation.
- **The result.** ZS Associates' custom MWAA skill reduced investigation time from ~2 hours to minutes.

## Details

### Pattern extraction as the real work

The post spends its first phase on what matters most: mining the last 10–20 EMR incidents and grouping them by failure category before writing any skill. For EMR the categories map to concrete metric signatures — YARN resource exhaustion (jobs stuck in PENDING; YARNMemoryAvailablePercentage < 10%), executor OOM (exit codes 137/143; AppsFailed > 0), HDFS capacity (HDFSUtilization > 85%), Spot interruption (CoreNodesRunning drop), step failure (step logs in S3 LogUri). Encoding these as a decision tree is what turns a general-purpose agent into a domain investigator: the skill gives it the thresholds and the order of questions an experienced on-call engineer would use.

### The triggering path and its guardrails

Investigations start from a CloudWatch alarm (e.g., YARNMemoryAvailablePercentage < 10 for three 5-minute periods, MRUnhealthyNodes > 0, SchedulerHeartbeat missing-data-treated-as-breaching, ImportErrors > 0) routed through EventBridge to a Lambda calling CreateBacklogTask (taskType INVESTIGATION, priority set, clientToken derived from alarm name + state-change time so flapping alarms don't open duplicates), or from an engineer's question in the web app. The IAM design enforces least privilege: a read-only Agent Space role grants exactly the skills' needs (CloudWatch GetMetricData/ListMetrics/DescribeAlarms, Logs filters and queries, EMR describe/list calls, S3 read on the log bucket, airflow:GetEnvironment) — the post's explicit principle is to enforce the boundary in the role, not request it in the prompt.

### Validation with induced failures

The fourth phase closes the loop on trust: known failures are intentionally triggered and the agent's path to the correct root cause is confirmed before the skill is trusted in production. ZS Associates' measured outcome — from ~2 hours to minutes — is the business case for the whole pipeline, and the 2–3 hour setup estimate for both skills is the cost side.

## References

- Original post: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills)
