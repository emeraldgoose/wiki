---
title: "When Can You Ship on Offline Evals Alone?"
description: "When offline evals can substitute for A/B tests in AI feature iteration — and the strong assumptions required"
tags: [source, spotify, ai, evaluation, experiment, ab-testing, en]
locale: en
source_url: "https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone"
blog: spotify
published_date: "2026-11-29"
---

# When Can You Ship on Offline Evals Alone?

**Source**: [spotify](https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone) · **Published**: 2026-11-19

## Overview

Teams building AI features want to skip slow A/B tests and decide from offline evals alone. This post looks at when that's possible while keeping the risk of harming the online metric low. It can work, but only under strong assumptions that are hard to verify and can change over time. Noise is a problem too, because it can hide a strong link between offline and online results. In the article's example, a naive estimate says the eval explains 24% of the variation in online results, when the true figure is 60%.

As agentic and LLM-based products and features become increasingly common, there is growing discussion about how to iterate on them efficiently. To assess product quality and the impact of changes, offline evals have become a standard part of the toolkit, alongside human evaluations and online testing.

## Offline Evals vs A/B Tests

- **Offline evals** are quick tests run on a fixed set of sample prompts before any real use.
- **A/B tests** expose changes to real users and measure online metrics, but take days or weeks.
- The potential upside is substantial: offline evals take hours; A/B tests often take days or weeks.
- The recurring question: can we skip A/B tests and rely only on offline evals?

## Questioning the Assumptions

The article examines the assumptions required for offline-only shipping:

- **The importance of handling measurement error correctly**: Naive correlation estimates understate the true offline-online link when evals are noisy (24% vs 60% in the example).
- **Questioning the assumptions: The importance of a homogeneous dataset**: Offline samples must represent the online population.
- **Questioning the assumptions: Bias from LLMs as judges**: Judge models carry their own biases.
- **Questioning the assumptions: What happens once we deploy the gate?**: Decisions change behavior once the gate becomes the standard.

## So, When Can We Ship Based on Offline Evals Alone?

The answer is: only under strong, hard-to-verify assumptions — a homogeneous sample, unbiased judges, correctly handled measurement error, and a stable offline-online relationship over time. Where those fail, A/B tests remain necessary.

## Why This Matters

- **Speed versus risk**: Offline evals compress iteration time from weeks to hours, at the price of strong assumptions
- **Noise hides signal**: Correcting for measurement error can more than double the estimated offline-online correlation
- **Judge bias is real**: LLM-as-judge setups import the judge's blind spots into every decision
- **The gate itself changes behavior**: Once teams rely on the eval gate, its weaknesses compound

## Source

- **Original Article**: [https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone](https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone)