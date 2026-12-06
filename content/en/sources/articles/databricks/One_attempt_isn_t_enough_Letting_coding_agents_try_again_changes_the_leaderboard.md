---
title: "One attempt isn't enough: Letting coding agents try again changes the leaderboard"
description: "Databricks' Try Again evaluation: on failure, agents get high-level feedback (number of passing checks, not which or why) and up to five attempts in the same workspace — rankings change (Sonnet 5 led GPT-6 Sol by ~10 points one-shot; GPT-6 Sol overtakes by 5), solve rates rise 55–67% (SWE-bench-Live) and 8–23% (Databricks Bench V2) by attempt five, and the evaluation exposes both successful self-correction and wrong-hypothesis deepening."
tags: [source, databricks, en]
locale: en
source_url: "https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard"
blog: databricks
published_date: 2026-12-06
---

# One attempt isn't enough: Letting coding agents try again changes the leaderboard

**Source**: [databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard) · **Published**: 2026-12-03

## Overview

Coding agents have become a massive productivity multiplier for software engineering: merged PRs per engineer at Databricks jumped ~5.3x over the past two years alongside widespread adoption of agentic coding tools. As agents become central to how software is built, better measurement matters — especially at Databricks, where the research team iterates on Genie (the AI experience for data-driven tasks) and Smart Routing in Unity AI Gateway (automatic model selection for coding tasks). Most evaluations measure single-turn execution: agents get a codebase, environment, tests and prompt, and are graded on their first attempt — what they can solve one-shot, not their ability to recover when the first attempt fails. In practice, developers routinely ask agents to revise their work.

Evaluating that recovery behavior at scale usually requires a simulator with a second agent acting as human-in-the-loop generating tailored multi-turn critiques — extra complexity and new failure modes (feedback leaking ground-truth solutions, injecting variability and bias). Instead, the paper tests a simpler approach: "Try Again" evaluation. If a model's solution fails to pass a test, it gets exactly: "Not quite right, try again. You passed X of Y checks" — how many checks passed, not which ones failed or why, much like a user who knows the solution isn't right yet. Up to five attempts, continuing from the previous solution in the same workspace, ending on success or exhaustion; cumulative solve rate (percentage of tasks completed within the first N attempts) reported.

Benchmarks: SWE-bench-Live (97 curated tasks whose ground-truth patches passed in three independent runs, filtering flaky/ungradeable ones) and the internal Databricks Bench V2 (100 tasks from internal coding-agent usage: prompt + environment with repository commit + workspace files + rubric).

## Key points

- **Rankings change.** SWE-bench-Live: Sonnet 5 leads GPT-6 Sol by ~10 points one-shot; GPT-6 Sol overtakes by 5 after iterations. Databricks Bench V2: GPT-6 Astra's 9–11 point lead over Sonnet 5.5/GPT-6 Sol converges to 95–97% for all three by attempt five.
- **Success rates rise substantially.** SWE-bench-Live: GPT-6 configurations solve 55–67% more tasks by the fifth attempt than the first; Databricks Bench V2: 8–23% more from already-high rates.
- **The minimal-feedback finding.** The count-only feedback is enough to drive 50%+ improvements — agents re-examine the task and their own solution, finding overlooked edge cases or over-broad assumptions.
- **The failure mode.** Some agents deepen the wrong hypothesis: the format-detection agent spent all five attempts improving CSV recognition while the failing check tested invalid-input handling.
- **The implication.** One-shot evaluations underestimate iterative capability and can mis-rank models — what Genie Code and Smart Routing need is feedback-response measurement.

## Details

### Why count-only feedback is the honest simulation

The simulator-with-critiques approach risks two experimental failures: leaking ground truth (critiques that name the fix) and injecting the simulator's own biases into the comparison. Count-only feedback avoids both by construction — it gives exactly what a non-expert user can observe (something's wrong, some checks pass) and nothing that names the failure. The 50%+ improvement under this minimal signal is then a measurement of the agent's self-diagnosis, not of feedback quality — which is what makes cross-model comparison meaningful.

### The wrong-hypothesis finding's diagnostic value

The five-attempt CSV example is the evaluation's most instructive negative result: without knowing *which* check failed, the agent re-reads its own solution and doubles down on the most plausible failure theory — which may be wrong. This is the same deepening-vs-recovery split ReFocus documents (premature answers deepening vs retrying correctly), here measured in a coding context. The evaluation makes this behavior visible per-task, which is the data needed to build recovery training (the Try-Again-eval relationship to the persistent-exploration literature).

## References

- Source: [databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard)