---
title: "Agentic observability with Amazon OpenSearch Service optimized engine"
description: "Observing AI agent behavior in production using OpenSearch optimized engine with OpenTelemetry"
tags: [source, aws, big-data, opensearch, observability, ai-agents, opentelemetry, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/agentic-observability-with-amazon-opensearch-service-optimized-engine"
blog: aws-big-data
published_date: "2026-12-26"
---

# Agentic observability with Amazon OpenSearch Service optimized engine

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/agentic-observability-with-amazon-opensearch-service-optimized-engine) · **Published**: 2026-12-15

## Overview

Agentic observability with the Amazon OpenSearch Service optimized engine shows you what an AI agent did and why, alongside the logs and traces of your services. As AI agents now act in production on a user's behalf — calling models, choosing tools, and changing state in your systems — the people who run those systems remain accountable for the outcome.

Accountability requires visibility: operators need to see the prompt an agent received, the models it called, and the tools it used. They also need to see what each step cost in time and tokens, and where it slowed down or failed. Agents can emit all of this as OpenTelemetry spans.

The optimized engine is built for log analytics. It stores telemetry in a columnar format, keeps full-text search for the fields that need it, and answers questions about logs and traces with Piped Processing Language (PPL), providing the observability foundation for agent systems.

## Technical architecture

### OpenTelemetry-based agent telemetry

The system leverages OpenTelemetry standards:

**Agent telemetry as spans**:
- Prompts received as trace data
- Model calls as spans
- Tool usage tracked
- Cost in time and tokens
- Failure and slowdown points

### Optimized engine capabilities

The OpenSearch optimized engine provides the storage foundation:

**Columnar telemetry storage**:
- Optimized for log analytics
- Columnar format for analytical queries
- Full-text search for fields that need it

**Piped Processing Language (PPL)**:
- Log and trace query capabilities
- Questions answered from raw spans and logs
- Interactive analysis support

## Implementation walkthrough

### Prerequisites

The demo requires specific setup:

**AWS account and permissions**:
- Test account recommended
- IAM permissions for OpenSearch Service, OpenSearch Ingestion, IAM, Amazon S3

**Region requirements**:
- Optimized engine availability in specific AWS Regions
- Amazon Bedrock model availability in the Region

**Tools**:
- AWS CloudShell or shell with AWS CLI
- Python 3.10 or later
- jq and awscurl

**Cost considerations**:
- About $1 per hour at on-demand prices in US East (N. Virginia)
- Plus Amazon Bedrock model calls
- cleanup.sh for resource cleanup

### Domain and pipeline setup

The implementation follows clear steps:

**Optimized domain creation**:
- Amazon OpenSearch Service console
- Standard create with Observability use case
- Optimized engine mode with OpenSearch 3.9 and OR2 instances
- Two or2.large instances

**OpenSearch Ingestion pipeline**:
- Two index templates installation
- Pipeline creation from sample YAML
- Log and trace routing
- Agent field copying

## Analysis capabilities

### Common questions answered

The system answers operational questions:

**Five common questions from raw spans and logs**:
- Agent behavior analysis
- Performance investigation
- Failure diagnosis

**Slow request investigation**:
- Find a slow agent request
- See why the agent takes longer
- Performance bottleneck identification

### Mapping guidance

The article provides configuration guidance:

**OpenTelemetry attribute mappings**:
- Choosing mappings for attributes
- Storage optimization
- Query performance considerations

### Storage comparison

The article includes engine comparison:

**Storage for the same data on both engines**:
- Optimized vs. general engine comparison
- Storage efficiency analysis
- Cost implications

## Implications

### For agent operations

The work establishes observability practices:

**Agent accountability**:
- Visible agent actions and reasoning
- Cost tracking per step
- Failure point identification

**Production readiness**:
- Observability as deployment requirement
- OpenTelemetry standard adoption
- Operational monitoring

### For observability engineering

The article demonstrates modern patterns:

**Log analytics optimization**:
- Columnar storage benefits
- PPL query capabilities
- Engine choice considerations

**Agent-specific telemetry**:
- Extending OTel for agents
- Prompt and tool tracking
- Token and cost accounting

## Conclusion

Agentic observability with the OpenSearch optimized engine addresses a critical operational need: as AI agents act autonomously in production, the humans operating those systems need complete visibility into what agents did, why, and at what cost.

The article's approach — emitting agent behavior as OpenTelemetry spans into a columnar-optimized log analytics engine with PPL queries — provides a practical implementation path. The walkthrough from domain creation through pipeline setup to analysis capabilities demonstrates the complete observability stack.

The cost analysis ($1/hour demo cost) and storage comparison between engines provides practical guidance for implementation decisions. The five common questions answered from raw spans and logs demonstrate the analytical value.

As agent deployments grow, observability systems designed for their unique telemetry — prompts, model calls, tool usage, token costs — become essential infrastructure. This article provides a reference implementation using AWS's optimized engine.

---

*This article is based on the original publication from the AWS Big Data Blog and provides an overview of agentic observability implementation.*