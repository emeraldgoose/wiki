---
title: "Building self-improving agents with Issue Detection powered by MLflow"
description: "How MLflow's Issue Detection turns production agent traces into a repeatable loop: surface recurring failures across quality, latency and cost, verify fixes on evalsets, then monitor live traffic for regressions."
tags: [source, databricks, data-engineering, mlflow, en]
locale: en
source_url: "https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow"
blog: databricks
published_date: 2026-12-17
---

# Building self-improving agents with Issue Detection powered by MLflow

**Source**: [Databricks blog](https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow) · **Published**: 2026-12-15

## Overview

Pre-launch evaluation is necessary, but it only covers failures a team can anticipate. Once an agent ships, new features, updated prompts and unexpected user-agent exchanges produce failure modes that no golden evalset was written for. The gap is not in the quality of the evaluation harness; it is in where the evidence comes from. Production trajectories contain far more behavioral signal than a small curated test set, yet teams usually lack a practical way to read them at scale.

MLflow's Issue Detection is aimed squarely at that gap. Instead of asking engineers to page through traces after an incident, the feature continuously analyzes agent traces and groups recurring problems into named issues. Each issue comes with a concise diagnosis and a proposed remediation, so the loop from "something looks wrong" to "we know which fix to test" becomes reviewable rather than exploratory. The output is deliberately human-gated: teams stay in control of which issues they act on, while the tool absorbs the scanning workload that previously limited them to sampling.

The product framing generalizes beyond a single application. As agent fleets grow to hundreds or thousands of runs per day, manual trace review stops being a viable quality-control mechanism, and the economics of review shift from individual inspection to automated triage. MLflow treats that triage as the entry point of a broader self-improvement cycle: detect the failure, prove the fix against known scenarios, then keep watching live traffic so the same problem cannot silently return.

## Key points

- Issue Detection continuously mines production traces for failures that matter, rather than waiting for a regression to show up in a pre-built test suite.
- Findings arrive as categorized issues with proposed fixes, which makes investigation tractable at agent-run volumes where manual review is no longer feasible.
- The feature supports a closed loop: validate a candidate fix against evalsets before rollout, then run scorers on live traffic to catch regressions after deployment.
- Reported failure classes span several dimensions of agent behaviour at once — interaction quality, reliability of tool use, and token or context efficiency — so a single investigation can surface issues that are invisible to pure correctness checks.
- Several concrete patterns recur in practice: multi-turn conversations where the user has to correct the agent repeatedly, tool calls that fail and fall back silently to another tool, and agents that keep pulling the same documents into context and waste tokens on redundancy.

## Details

The workflow has four stages. First, agent behaviour is captured as traces at Lakehouse scale, which means the telemetry lives where logs and evaluation data already sit rather than in a separate silo. Second, Issue Detection scans those traces to surface candidate issues across quality, performance, and cost. Third, each candidate is verified and fixed: a proposed change is checked against evalsets before anyone relies on it, which keeps automated diagnosis from becoming a source of unverified edits. Fourth, scorers run on live traffic so that a fix is not declared done merely because it worked offline; the same conditions that produced the original issue are still present in the stream.

The categories the feature distinguishes are instructive because they are not all correctness failures. Multi-turn friction shows up as repeated user corrections — the conversation reaches an acceptable answer, but only after several wasted turns. Silent tool fallbacks are different: a tool call fails, the agent quietly switches to another tool, and the task still completes, so nothing looks broken while latency and behaviour drift. Context bloat is the third: the agent keeps retrieving the same documents into its context window, spending tokens on material it has already seen and paying a recurring cost for no additional signal. Read together, these categories describe a class of production problems that accuracy metrics are structurally unlikely to catch.

The article positions Issue Detection as the first half of a self-improvement loop rather than the whole loop. Detection without a way to verify repairs produces another dashboard; verification without production monitoring produces fixes that decay. MLflow's contribution is to connect the three: an investigator-facing view of recurring issues, an evalset-based check on the proposed change, and a live traffic scorers that can confirm or refute the improvement once it ships.

## References

- Article: [Building self-improving agents with Issue Detection powered by MLflow](https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow)
