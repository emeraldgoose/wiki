---
title: "Skipper: building Airbnb's embedded workflow engine"
description: "Skipper is Airbnb's embedded workflow engine that provides durable execution capabilities for long-running workflows without adding critical dependencies or requiring complex infrastructure changes."
tags: [source, airbnb, workflow-engine, en]
locale: en
source_url: "https://airbnb.tech/infrastructure/skipper-building-airbnbs-embedded-workflow-engine"
blog: airbnb
published_date: "2026-12-02"
---

# Skipper: building Airbnb's embedded workflow engine

**Source**: [airbnb](https://airbnb.tech/infrastructure/skipper-building-airbnbs-embedded-workflow-engine) · **Published**: 2026-04-29

## Overview

Skipper addresses a fundamental challenge in distributed systems: how to ensure reliable execution of long-running workflows that may span minutes, hours, or even days. Traditional workflow engines often introduce critical dependencies, complex infrastructure requirements, or performance constraints that make them difficult to adopt at scale. Airbnb's solution is an embedded workflow engine that leverages existing infrastructure while providing durable execution capabilities.

## Key points and findings

- **Durable execution without critical dependencies**: Skipper operates without adding new single points of failure to tier 0 services, making it safe for mission-critical workflows
- **Infrastructure efficiency**: Leverages the database services already depend on rather than requiring separate storage or coordination systems
- **Self-service adoption**: Enables engineering teams to implement workflow capabilities without requiring dedicated support or specialized expertise
- **Developer-friendly programming model**: Supports rapid development cycles and straightforward maintenance through simplified abstractions
- **Performance transparency**: The engine is designed to be performance-neutral, ensuring it doesn't constrain the scalability of host services

## Technical details

Skipper was developed to solve real-world problems like insurance claim processing at Airbnb, where workflows must handle interruptions gracefully. When a server crashes mid-workflow, traditional systems often result in inconsistent states or duplicate processing. Skipper's embedded approach ensures that workflows can resume from their exact state after failures.

The engine integrates seamlessly with existing infrastructure by using the same databases that host services already depend on. This eliminates the need for separate coordination systems while maintaining consistency guarantees. Teams can adopt Skipper through a simple programming model that abstracts away the complexities of distributed execution.

## Implementation highlights

- **No new critical dependencies**: Tier 0 services cannot add single points of failure
- **Leverage existing infrastructure**: Use the database the service already depends on
- **Self-service integration**: Enable teams to adopt Skipper without dedicated support
- **Simple programming model**: Support rapid development and easy maintenance
- **Performance neutrality**: The workflow engine shouldn't constrain host service scalability

Skipper represents a practical approach to workflow orchestration that balances reliability, simplicity, and operational efficiency for large-scale distributed systems.