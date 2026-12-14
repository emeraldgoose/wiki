---
title: "Breaking the Telco AI Glass Ceilings: How AT&T Built Open Telco (OTel) 2.5 on Databricks"
description: "AT&T trained and open-sourced its telecom foundation model family Open Telco 2.5 — four models, 3T+ tokens processed, ~1T trained on — using Azure Databricks and Unity Gateway for generation, and AWS serverless AI Runtime GPUs for training, with Unity Catalog governing data, images and checkpoints across both clouds."
tags: [source, databricks, telecom, foundation-models, unity-gateway, ai-governance, en]
locale: en
source_url: "https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks"
blog: databricks
published_date: 2026-12-15
---

# Breaking the Telco AI Glass Ceilings: How AT&T Built Open Telco (OTel) 2.5 on Databricks

**Source**: [databricks](https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks) · **Published**: 2026-12-14

## Overview

Telecommunications operators face a pair of structural walls when they try to move AI beyond pilots. General-purpose models do not speak telecom: the domain knowledge is distributed across standards bodies — 3GPP, ETSI, ITU, GSMA, O-RAN, CAMARA, Mplify, TM Forum — and inside the operational practices of the networks themselves, neither of which frontier labs can see. And data and AI live apart: data sits in silos across platforms and clouds, while every model provider brings its own endpoints, keys, billing and access rules. A model that does not understand the domain cannot be trusted to act on it, and agents stitched across platform boundaries are exactly where security, governance and cost control break down.

AT&T's answer is Open Telco (OTel), a family of telecom foundation models trained in-house and released as open weights, datasets and benchmarks through the GSMA so every operator starts from a model that already speaks telecom. Version 2.5 adds four core models and leans on synthetic data to close the gap in operational telecom knowledge. The scale is substantial: more than 3 trillion tokens processed across many models, about 1 trillion used in training. The engineering story is the second half of the announcement: this ran across two clouds without re-platforming, with data generation and preprocessing on Azure Databricks and training on Databricks AI Runtime serverless GPUs on AWS, and Unity Catalog governing the data, container images, checkpoints and every model output in both places.

## Key points

- Open domain models as the default worker: a telecom-specific model like OTel handles most tasks at lower cost, while Unity Gateway provides governed access to frontier models for the hard cases under one set of access controls, budgets and audit logs.
- Training-data mixture: synthetic Q&A built from the telco-common-corpus and standards material; operational sources including UTD network traces and NOC/tool-agent conversations in which agents called 84 tools across TM Forum, CAMARA and 3GPP APIs, a live router lab and a 5G core; plus general instruction, coding and reasoning data to limit catastrophic forgetting.
- Throughput at the control plane: Unity Gateway sustained more than 20M input / 2M output tokens per minute per model, restricted the pipeline to approved providers, and exposed per-model usage, latency and spend daily.
- Training without a cluster: OTel's 30B language model was fine-tuned (SFT + RL) on serverless AI Runtime GPUs; scaling from 8 to 16 GPUs was a one-number config change, and keeping the trainer alive between fine-tuning and RL steps made each step roughly 5× faster in early tests.
- Hardware- and software-agnostic by design: OTel runs on Azure, AWS or premises, on AMD, NVIDIA, AWS, Intel, Apple and Tenstorrent hardware, with 27 training and 9 inference software options; the program itself used A100, MI300, Trainium 2, H100, MI355 and H200 across cloud and on-prem.

## Details

The data pipeline is where the release differs most from a typical enterprise fine-tune. Telecom sources include specifications, technical documents, code, configuration and schema material, summaries, grounded Q&A and RAG/RAFT examples covering mobile and core networks, radio access, network APIs, service architecture, operations, SLA/QoS and troubleshooting. The operational layer is the part the OTel 2.0 model card had flagged as missing: trace-based Q&A from UTD network traces, NOC and tool-agent conversations from Pleais, and live MCP workflows generated with Red Hat SDG Hub in which agents actually operated 84 tools across TM Forum, CAMARA and 3GPP APIs, a live router lab and a 5G core. RelationalAI processed TM Forum specifications into an ontology expressed in Apache Ossie (formerly Open Semantic Interchange), which was then used to generate realistic, cross-consistent synthetic data for the schemas underlying TMF-specified applications.

On the generation side, Foundation Model APIs gave the team open-weight and frontier models — Nemotron Ultra and Super, Muse Spark, MAI, OSS 120B, Gemma4 31B, Phi-4 — behind one interface on Azure Databricks, alongside models AT&T already ran in Microsoft Foundry. Because Unity Gateway was the control plane, swapping a model in was a configuration change rather than an infrastructure project, and daily per-model cost visibility is what made it practical to use many models instead of one. Unity Catalog registered the generated datasets and training mixtures with lineage, so each mixture traces back to the models and prompts that produced it. Genie served as an AI coworker for researchers exploring the data in plain language.

Training followed the same governance pattern. The OTel team brought its own training code and container image — no new framework to learn — and researchers adjusted training settings in a simple config file. The first smoke test ran on a single 8-GPU machine; moving to two machines with fast interconnect produced a 16-GPU job at nearly twice the speed by changing one number, with the same path available to scale to 64 or more GPUs. After fine-tuning, the same setup ran reinforcement learning, keeping the trainer running between steps. Everything a run needs sits in one governed place: training data and mixtures in Unity Catalog Volumes, the container image in the Artifact Registry, and every checkpoint and converted model written back as governed artifacts over private networking, with MLflow tracking each fine-tuning and RL run live, including which version of the training code produced it. The final checkpoint is converted to a standard open format and checked against the base model.

The two stages deliberately ran on different clouds — generation on Azure Databricks in AT&T's existing workspace, training on AWS where GPU capacity was available on demand — and nothing was re-platformed between them: the same platform, governance and permission model applied in both places, and the same checkpoints move to on-premises GPUs for later post-training and evaluation. Looking forward, AT&T plans to enrich the models with more data and serve them across its business units on Databricks Model Serving behind Unity Gateway; the longer-term goal is a synthetic operator environment with planted incidents and known answers, where OTel agents can work tickets, trace outages and be scored against ground truth, with results feeding back into training.

## References

- Original article: [databricks](https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks)
