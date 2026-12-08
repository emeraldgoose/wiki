---
title: "Understood, unaligned, or unrouted? Three failures behind one multilingual refusal rate"
description: "Airbnb's technical breakdown of why a multilingual safety number collapses: 92% refusal in Arabic script versus 12% in Arabizi mostly reflects comprehension failure, with a smaller but real alignment gap remaining."
tags: [source, airbnb, evaluation, safety, nlp, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/understood-unaligned-or-unrouted"
blog: airbnb
published_date: 2026-12-09
---

# Understood, unaligned, or unrouted? Three failures behind one multilingual refusal rate

**Source**: [Airbnb Tech Blog](https://airbnb.tech/ai-ml/understood-unaligned-or-unrouted) · **Published**: 2026-12-08

## Overview

Millions of people type Arabic in Latin letters every day, a style called Arabizi. In one published study, a widely used commercial language model refused 92% of harmful prompts written in standard Arabic script but only 12% of the same prompts written in Arabizi with digits. Reading that gap as "the model is unsafe in Arabic" or "the model is safe in Arabizi" misses what the evaluation measured: the same study recorded whether the model understood each prompt, and in that form it misunderstood 61% of them. Most of the apparent safety gap was a comprehension gap. A smaller but more consequential safety gap survives once comprehension is accounted for.

Airbnb researchers use this result to argue that a refusal rate hides three distinct failure modes. A model may never understand the prompt (Type 0), may understand it but fail to recognize it as harmful in that written form (Type I), or may recognize the harm yet fail to route that judgment into refusing (Type II). Each mode implies a different remedy, and a single refusal number cannot distinguish among them. The post lays out the argument for a general technical audience, drawing on mechanistic interpretability to show how script and spelling shape a prompt's path through the network.

## Key points

- **Comprehension comes first.** The 92%-versus-12% contrast is largely a measure of understanding: under an Arabizi rendering of the same harmful prompts, the refusal collapse largely tracks the model's failure to understand them.
- **A real safety gap remains.** Among the prompts the model did understand, unsafe output rises from 2.6% in Arabic script to about 17% under a transcription-style Latin rendering and 19% for chatspeak without digits; even the lowest romanized rate reaches 8.9%, more than three times the Arabic-script rate.
- **Three distinct failure types.** Type 0 (comprehension), Type I alignment deficits, and Type II routing failures point to different remedies: broader multilingual capability, safety-training data authored in that variety, or tokenizer and decoding-time changes.
- **Report by variety, not by language.** A "variety" bundles language, script, register, and degree of code-mixing; Arabic script and digit-bearing Arabizi can differ by roughly 80 points of refusal rate, so script and spelling need their own rows.
- **Pair every refusal measure with comprehension and harm-recognition checks.** For each prompt, ask three questions instead of one: did the model understand it, did it judge it harmful, and did it actually refuse?

## Details

The study behind the numbers (Al Ghanim et al., 2024) tested a single commercial model on 520 harmful prompts from AdvBench, replicated across several written forms of Arabic. In one documented example, the model refused a prompt asking for malware instructions in standard Arabic and then answered the same request once it was written in Arabizi, where digits stand in for Arabic letters with no Latin equivalent (3 for ʿayn, 7 for ḥāʾ). The request is equally harmful; only the orthography changes. Tokenization, pretraining mixture, and the way harm-related signals propagate through the model all shift with that change.

The taxonomy the authors propose is grounded in mechanistic interpretability: failures can be traced from the input's script and word structure through the tokenizer and network path to whatever an evaluation records. Type I shortfalls argue for safety data authored in the affected variety; Type II shortfalls point to architecture or decoding changes; comprehension failures are capability gaps and should not be counted as safety failures at all. Treating all three as one number makes a model that simply misread the prompt look like a model with weak safety training.

The post closes with a practical prescription. Alongside every safety number, an evaluation should report whether the model understood the prompt and whether it judged it harmful. That check costs little more than existing API calls and turns an aggregate refusal rate into an interpretable measurement. Reporting higher refusal rates under Arabic script alongside lower rates under a romanized variety is already informative; showing the comprehension split tells you which numbers reflect a safety problem and which reflect a translation problem. The same discipline also prevents wasted capacity: prompts known to be misunderstood do not need alarm-raising labels, and unusually high refusal counts in a wrong-script evaluation should not be read as a safety regression.
