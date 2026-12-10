---
title: "SQL: The Supply Chain Scanner Gets a Sequel"
description: "Rebuilding an npm malware scanner from a Lambda pipeline into a lakehouse 'aquarium': retroactive hunting as SQL, identity correlation across ecosystems, and scheduled agent research jobs gated by probe failures."
tags: [source, databricks, lakehouse, security, supply-chain, agents, en]
locale: en
source_url: "https://www.databricks.com/blog/sql-supply-chain-scanner-gets-sequel"
blog: databricks
published_date: 2026-12-10
---

# SQL: The Supply Chain Scanner Gets a Sequel

**Source**: [databricks](https://www.databricks.com/blog/sql-supply-chain-scanner-gets-sequel) · **Published**: 2026-12-08

## Overview

The first version of this npm malware scanner ran on AWS as a linear pipeline: a fetcher, queues, Lambdas, an ECS fleet running static analysis, and an LLM triaging what deserved human attention — about 20,000 packages a day funneled to roughly 20 candidates. It worked, and the author called it malware-zoo: cages, one specimen each, each looked at once and filed. The sequel moves the work onto a lakehouse, and the metaphor changes with the architecture: an aquarium is one connected body of water. The engineering difference is that a pipeline makes one decision per package, while the aquarium keeps everything and lets questions be asked retroactively.

This post is the engineering version of that change: the scanner stops being a pipeline and becomes a multidimensional map of the crawler ecosystem, queryable, with research running on a schedule.

## Key points

- **Pipeline → map.** The linear pipeline becomes a multidimensional map of the crawler ecosystem — packages, authors, behaviors, relationships all coexisting in queryable tables.
- **Retroactive hunting as a query.** Hunting across the entire corpus after the fact is a query instead of a project — the payoff of having kept everything.
- **Cross-ecosystem identity correlation.** Correlating identities across GitHub and npm mirrors what a SIEM does when it maps one user across Okta, AWS, and email — the same linkage problem, different ecosystem.
- **Research on a schedule.** Agent roles read the corpus and leave their work in a ledger, making investigation itself a scheduled factory.
- **Mechanical jobs.** Plain job tasks compute facts with SQL into tables; maintenance probes evaluate every health assertion in a JSON file against dashboard datasets, one row per probe per run.
- **Gated judgment.** A condition task decides whether judgment is needed; the model is called only when at least one probe fails. A quiet day costs nothing.

## Details

The architectural argument is the classic case for lakehouses over pipelines, argued from a security workflow. A pipeline's output is a decision per input; a lakehouse's output is a state that queries can revisit. For malware scanning, the difference is the difference between a one-shot verdict and an evolving corpus that supports retroactive hunting — when a new malware family is discovered, everything it touched can be found by querying, not by re-running the pipeline over history.

The gated-judgment design addresses the cost profile of LLM calls in pipelines: an LLM called on every package is the dominant expense and mostly wasted on benign packages. Inverting the flow — mechanical SQL probes first, LLM judgment only when a probe fails — makes the expensive resource event-driven. The "quiet day costs nothing" property is the operating characteristic of the whole design.

The SIEM analogy for identity correlation is the most transferable idea. Correlating npm publishers with GitHub accounts is structurally the same problem as mapping one human across SSO, cloud, and email identities in a SOC: multiple identifiers, weak local signals, and the value emerging from linkage. Teams running threat hunting in one domain will recognize the pattern, and the lakehouse's advantage is that linkage is a query over retained data rather than a bespoke matcher per source. The scope is npm/malware scanning at Databricks-scale engineering; the architectural pattern (corpus + probes + gated judgment + scheduled agents) generalizes to other surveillance workloads.
