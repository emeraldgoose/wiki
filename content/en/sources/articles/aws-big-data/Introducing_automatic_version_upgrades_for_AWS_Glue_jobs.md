---
title: "Introducing automatic version upgrades for AWS Glue jobs"
description: "AWS Glue auto upgrade analyzes jobs, asks for approval, and moves them to the latest Glue version"
tags: [source, aws-big-data, data-engineering, aws, glue, spark, etl, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs"
blog: aws-big-data
published_date: "2026-11-29"
---

# Introducing automatic version upgrades for AWS Glue jobs

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs) · **Published**: 2026-11-19

## Overview

Many organizations run their Apache Spark pipelines on AWS Glue and each new AWS Glue release means another round of version upgrades. New versions bring better performance and new features, but upgrading takes work. For every job, an engineer reviews breaking changes across Spark, Python, and libraries, then runs the job on the new version and confirms that it produces the same results. Many jobs turn out to need no changes, but the team learns that only after doing the work. Across hundreds of jobs, upgrading becomes a project that keeps coming back, so many jobs stay on older versions.

AWS Glue now offers automatic version upgrades (auto upgrade). When you set a job's version to auto, AWS Glue analyzes the job, asks for your approval, and moves the job to the latest version.

## Requirements

- A user or role with the IAM permissions for auto upgrade.
- The job is a Spark ETL job (glueetl) on AWS Glue 2.0 or later.
- The job's MaxRetries parameter is set to 1 or higher, and job run queuing is turned off.

## Two Walkthroughs

1. **Use auto upgrade in the AWS Glue console**: Turn on auto upgrade for a job and approve the upgrade in the AWS Glue console.
2. **Upgrade a fleet of jobs with an AI agent**: Use an AI agent to assess a fleet of jobs, turn on auto upgrade with email notifications, approve the upgrades, and check the results.

## AI Agent Workflow

For fleet-scale upgrades, the article shows an agentic approach:

- **AI agent requirement**: An AI agent that supports skills and MCP servers, such as Kiro or Claude Code, with the managing-glue-jobs skill from the AWS Glue samples repository on GitHub.
- **Fleet assessment**: The agent assesses which jobs are eligible.
- **Step 2: Turn on auto upgrade and set up email notifications**: Configure upgrades at scale with notifications for approvals.

## Why This Matters

- **Version currency without toil**: Hundreds of jobs stop accumulating version debt
- **Approval-gated automation**: Glue analyzes and proposes; humans approve
- **Fleet-scale operations**: AI agents extend the pattern to whole job fleets with notifications
- **Safety rails**: Requirements like MaxRetries ≥ 1 and queuing off ensure upgrade runs are retried and observable

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs](https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs)