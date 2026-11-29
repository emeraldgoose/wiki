---
title: "Introducing Amazon OpenSearch Memory: Persistent memory for AI agents"
description: "Amazon OpenSearch Memory adds persistent, searchable memory to AI agents on OpenSearch Serverless"
tags: [source, aws-big-data, data-engineering, aws, opensearch, agents, ai-memory, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents"
blog: aws-big-data
published_date: "2026-11-29"
---

# Introducing Amazon OpenSearch Memory: Persistent memory for AI agents

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents) · **Published**: 2026-11-18

## Overview

Amazon OpenSearch Memory is now generally available — a new capability built on Amazon OpenSearch Serverless for adding persistent memory to AI agents. OpenSearch Memory stores agent interactions as searchable events, derives useful memories, and retrieves relevant context across sessions. You can give agents long-term memory without provisioning infrastructure or building separate extraction, indexing, consolidation, and retrieval systems.

AI agents need memory when an interaction depends on information from an earlier session. A support agent might recall a customer's open case and product configuration, a coding agent needs repository conventions and prior decisions, and a personal assistant keeps a user's preferences. An agent that restarts or hands off a conversation otherwise loses that context.

## How It Works

OpenSearch Memory maintains two kinds of records:

- **Events**: The original interactions written by your application.
- **Memories**: Facts, preferences, and summaries derived from those events.

The runtime flow:

1. **Event capture**: After each interaction, your application writes the conversation turn to a space as an event. OpenSearch Memory stores the event verbatim (CreateEvent) and indexes it for keyword, semantic, and hybrid search.
2. **Memory extraction**: In the background, the memory strategies configured on the space extract memories from these events.
3. **Memory consolidation**: OpenSearch Memory compares each new memory with the existing ones and adds, updates, or skips it, so stored memories stay current.
4. **Context retrieval**: Before the agent responds, your application retrieves context — memories about the user from past conversations, the exact turns of the current or earlier conversations, or both — and adds it to the prompt.

## Evaluation

The article benchmarks OpenSearch Memory with LongMemEval, a benchmark for long-term conversational memory, and provides console-based onboarding:

- **Benchmarking OpenSearch Memory with LongMemEval**
- **Getting started with Amazon OpenSearch Memory**
- **Launch OpenSearch Memory from the console**

## Why This Matters

- **Managed agent memory**: Extraction, indexing, consolidation, and retrieval come as one managed capability on OpenSearch Serverless
- **Events + derived memories**: Raw interactions stay retrievable verbatim while distilled memories keep context compact and current
- **Search-native retrieval**: Keyword, semantic, and hybrid search power context retrieval
- **Cross-session continuity**: Agents keep user preferences, prior decisions, and case history across restarts and handoffs

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents](https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents)