---
title: "One attempt isn't enough: Letting coding agents try again changes the leaderboard"
description: "Databricks AI Research introduces a lightweight “Try Again” evaluation protocol that lets coding agents retry after test failures, showing substantially higher solve rates and different model rankings than one-shot benchmarks."
tags: [source, databricks, ai-research, evaluation, coding-agents, en]
locale: en
source_url: "https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard"
blog: databricks
published_date: 2026-12-06
---

# One attempt isn't enough: Letting coding agents try again changes the leaderboard

**Source**: [One attempt isn't enough: Letting coding agents try again changes the leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard) — Databricks AI Research · **Published**: 2026-12-03

## Overview

Coding agents are now a substantial part of how software gets written, and Databricks' internal metrics show the shift: merged pull requests per engineer rose roughly 5.3 times over two years as agentic coding tools became widely adopted. At the same time, the benchmarks used to compare agents are increasingly out of step with how developers actually work. Most evaluations give an agent a repository, an environment, tests and a prompt, then grade the first attempt. That measures one-shot performance, but real usage is iterative: an engineer reviews the output, notices something wrong and asks for another pass.

The article's argument is that this gap matters for everyday tooling decisions as well as research. Databricks points to products such as Genie Code and Smart Routing in Unity AI Gateway, where users routinely go back and forth with an agent and a model is selected per task. A benchmark that captures recovery from failure is a better proxy for those settings than a single-attempt leaderboard.

The proposed method is deliberately simple. Instead of building a simulated human feedback loop — usually a second agent acting as a reviewer, which adds complexity and its own failure modes — the evaluation simply tells the agent to try again when a test fails. The feedback template is minimal: the agent learns how many checks passed, not which ones failed or why. That level of signal mirrors a user who knows the result is not right yet but cannot or does not want to provide detailed debugging guidance.

## Key points

- **The evaluation is one prompt more, not a simulator.** `Try Again` appends a generic high-level retry message after the failed attempt; no second agent is introduced, so there is no reviewer that must be steered away from leaking ground truth or introducing bias.
- **Retries produce large gains.** On SWE-bench-Live, the GPT-6 configurations evaluated solved roughly 55–67% more tasks by the fifth attempt than on the first; on the internal Databricks Bench V2, the six agents improved between 8 and 23% over their first attempt.
- **Rankings can flip.** On SWE-bench-Live, Sonnet 5 initially led by nearly ten percentage points over GPT-6 Sol, but GPT-6 Sol overtook it and finished ahead by five points; on Databricks Bench V2, GPT-6 Astra's early 9–11 point lead converged to 95–97% success for all three models by the fifth attempt.
- **Some recoveries fail in instructive ways.** In one SWE-bench-Live format-detection case, an agent spent all five attempts refining how it recognized CSV files, while the failing check concerned invalid-input handling — a reminder that retrying does not guarantee the right diagnosis is fixed.

## Details

### Method and setup

The evaluation runs each benchmark as usual but with a retry loop. When an agent's solution fails a test, the harness returns a short message of the form "not quite right, try again," together with a count of how many checks passed. The agent is not told which check failed or why; the ceiling of five total attempts applies, and the run continues under the same workspace so it can revise its previous solution rather than starting over. The reported metric is the cumulative solve rate after N attempts, which makes the comparison to one-shot pass rates explicit.

Two benchmarks were used. The first is SWE-bench-Live, where agents solve GitHub issues and are graded against the tests from the eventual pull request. To keep the comparison stable, the team curated 97 tasks whose ground-truth patches had passed in three independent runs, filtering out flaky or ungradeable cases. The second is Databricks Bench V2, an internal benchmark of 100 tasks derived from real coding-agent usage at Databricks. Each item specifies a natural-language task, a repository snapshot with the relevant commit and workspace files, and a rubric against which the agent's output is judged. The dataset design matters for reading the results: SWE-bench-Live leans on executable tests, while Bench V2 leans on rubric-based grading of realistic internal work.

### Reading the numbers

The headline gain is substantial. On SWE-bench-Live, the GPT-6 configurations evaluated solved approximately 55–67% more tasks by the fifth attempt than they did on the first attempt. On Databricks Bench V2, where baseline success rates start higher, the six agents still solved 8–23% more tasks by the fifth attempt. The article is careful to note that these improvements are not monotonic for every model: a model that starts ahead can converge with several others; the spread narrows as attempts accumulate. On Bench V2, GPT-6 Astra began with a 9–11 point lead over both Sonnet 5.5 and GPT-6 Sol and all three converged to 95–97% success by the fifth attempt.

The ordering result is the subtler one. On SWE-bench-Live, Sonnet 5 initially outperformed GPT-6 Sol by nearly ten percentage points; with retries allowed, GPT-6 Sol improved steadily across attempts and ended up five points ahead. The article's interpretation is not that one model is categorically better but that a one-shot comparison measures the wrong property for iterative workflows, where recovery from a failed attempt is itself a capability. Databricks frames the relevance directly: these two evaluations inform work on Genie Code and Smart Routing, where users iterate with agents rather than accepting a single answer.

### Where retries still fail

Not every retry converges on the right solution. The paper's most instructive counterexample is a format-detection task in SWE-bench-Live: the agent spent all five attempts polishing how it recognized CSV files, while the failing check actually tested handling of invalid inputs. The agent was not simply making random edits; it was refining a hypothesis that was locally plausible but wrong. The article uses this to qualify the headline numbers: additional attempts expose both genuinely useful self-correction and misdirection that wastes effort. That nuance matters for teams deciding how much compute to spend on retries, and it reinforces the point that "try again" should not be read as a guarantee of eventual success.

## References

- Article: [One attempt isn't enough: Letting coding agents try again changes the leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard) (Databricks AI Research, published 2026-12-03; authors Krista Opsahl-Ong, Ivan Zhou and Erich Elsen)
- Benchmarks referenced: SWE-bench-Live (curated 97-task subset in the evaluation) and the internal Databricks Bench V2 (100 tasks)
