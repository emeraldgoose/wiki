---
title: "How Airbnb evaluates coding models"
description: "How Airbnb builds benchmarks from its engineers' usage and uses them to evaluate the cost and effectiveness of agentic coding models."
tags: [source, airbnb, ai-ml, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models"
blog: airbnb
published_date: "2026-12-03"
---

# How Airbnb evaluates coding models

**Source**: [airbnb](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models) · **Published**: 2026-12-03

## Overview

Airbnb evaluates coding models by building benchmarks from its engineers' own usage. The team creates task benchmarks from real engineering work and uses them to assess the cost and effectiveness of agentic coding models.

This evaluation approach lets the team compare coding models on tasks that reflect actual development workflows. In one evaluation, the team benchmarked a fine-tuned E2B model against frontier APIs on a real production classification task, and the fine-tuned model matched frontier API quality in under 100 milliseconds at about a hundredth of the cost.

## Model architecture and benchmark suites

At Airbnb, the team built and now maintains 14 benchmark suites spanning 241 real engineering tasks that run on every release to evaluate a model before internal deployment. Across those runs, no single lab owns the efficiency frontier: the best model changes with both the work and the budget, and the frontier turns over within weeks. Results are sliced across visual, data, frontend, mobile, and backend engineering to make deployment, default, and enablement decisions.

External coding benchmarks give a useful read on which labs sit in the top tier. Internal suites tell a similar headline story overall, and a subtly different one once the work is broken apart. After OpenAI stopped reporting SWE-bench Verified, citing flawed tests and training exposure that made its scores unreliable at the frontier, Airbnb hit a related ceiling on its own retired one-shot suite, which also tested merged changes in a single turn: frontier models clustered above 90%, leaving little room to separate real capability differences from grading noise. On multi-turn, long-horizon tasks, tested configurations spread across 58 points, exposing clear differences in what models can actually finish.

Importantly, the best model changes with the work and the budget. On the current mix, GPT-6.2 Astra leads overall and on mobile and Java tasks, Anthropic's models lead writing and ML engineering, and Google's Gemini 4 Neon leads frontend and visual work. Budget flips the winner too: Anthropic leads the code review suite at lower cost, OpenAI leads in the middle, and Google takes the lead when cost is unconstrained. This is why Airbnb both evaluates and routes by work type rather than picking one global default.

## Tasks from their own work

Writing benchmark and eval tasks entirely by hand is a ton of work and not scalable. Instead, the team runs an internal session-donation system where engineers can share coding-agent transcripts, which are screened and scrubbed before use. This builds on teams sourcing benchmarks from internal engineering work, including Databricks turning recent merged pull requests into tasks and Cursor deriving CursorBench from real coding sessions. Donated transcripts capture the steering corrections that never appear in a final pull request.

The focus is on sessions where the agent eventually finished the job, yet the engineer had to step in and correct it along the way. When reviewing a correction, the team checks: did the agent already have enough context to get it right? If it did, that correction becomes a test case phrased in the engineer's own words. If the engineer changed their mind mid-session or hit a broken build environment, it is left out.

Before a new case enters a suite, it has to pass three checks: the known-good solution must earn full credit, the untouched starting code must score zero, and a separate reviewer has to approve the case.

Most of the hardest tasks run across multiple turns in a real monorepo. Like Stripe's integration evals, which use a roleplaying agent to guide models through follow-up turns, long-horizon tasks pair the coding agent with a simulated user: the agent builds a feature, responds when the simulated user changes a requirement mid-stream, integrates a prewritten patch simulating a teammate's parallel change, and has to verify that the combined result actually works.

This system requires continuous updates and new suites. The first suite of tasks had models scoring around 75% and became fully saturated within 3 months. So old suites are continuously retired and new ones added; when adding new tasks the team aims for scores below 50% on the frontier models.

## Grading

Writing the rubric is the hardest part, because models are bad at evaluating themselves. The team relies on a mix of the donated session transcript the benchmark case is built off of, alongside manual human review and guidance. Within each rubric, mandatory categories (correctness & verification) are differentiated from nice-to-have categories (autonomy, reporting, etc.): accurately reporting that you failed to implement things doesn't net you any more points.

Early on, models graded their own outputs. On the architecture suite, an unblinded grader from the same family gave GPT-6.1 Sol scores spanning 38 points across five effort levels, from 50.8 at low to 89.0 at xhigh. When those same outputs were regraded blind with a grader from another family, all five effort levels landed between 64.5 and 75.6. That tighter range on five runs of the same model shows the blind cross-family grader removed family bias and cut within-model noise while keeping a 35-point spread across different models.

Databricks grades solely with held-out tests so LLM judges cannot reward plausible-sounding wrong code, while Stripe separates mandatory rubric criteria from recommendations and checked for judge bias with a second model. Airbnb combines those ideas: automated tests and task verifiers are used wherever a task has a clear check, and for judgment-heavy work the team either strips identifying metadata and uses a blind grader from another family, or combines graders from both families. Rubrics are calibrated by hand against donated sessions and human-reviewed examples; when building the rubrics, the team targets an 80% human agreement rate with the calibrator. Mandatory caps on correctness and verification prevent a model from scoring well on a polished summary when it skipped verification. The rubrics mirror how an engineer reviews work, and verification is the hardest criterion for both models and graders to get right. In one long-horizon run, an agent passed hundreds of unit tests and never sent a real request through the code path.

## Impact and significance

This approach lets Airbnb measure coding models' real performance and cost-effectiveness accurately through custom benchmarks that reflect actual engineering work. It goes beyond simple quality metrics to deliver practical value in real development workflows.

The system captures real engineers' work habits and the ability to handle complex multi-turn tasks that public vendor benchmarks fail to predict. Through continuous updates and blind cross-family grading that maintain fairness and reliability, Airbnb can evaluate each model's actual fitness before internal deployment.

---

*This article was originally published on the Airbnb Tech Blog and has been adapted for the EmeraldGoose wiki with additional technical context and structure.*