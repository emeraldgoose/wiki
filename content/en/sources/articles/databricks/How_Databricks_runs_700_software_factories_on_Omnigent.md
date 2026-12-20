---
title: "How Databricks runs 700+ software factories on Omnigent"
description: "Databricks' Omnigent platform orchestrates 700+ software factories that automate entire development pipelines, merging 46,000 PRs monthly with minimal human oversight"
tags: [source, databricks, omnigent, software-factories, automation, devops, en]
locale: en
source_url: "https://www.databricks.com/blog/how-databricks-runs-700-software-factories-omnigent"
blog: databricks
published_date: "2026-12-21"
---

# How Databricks runs 700+ software factories on Omnigent

**Source**: [databricks](https://www.databricks.com/blog/how-databricks-runs-700-software-factories-omnigent) · **Published**: 2026-12-17

## Overview

The evolution of AI-powered development has progressed through distinct stages: from individual prompts that complete tasks once, to automations that execute tasks repeatedly based on events or schedules, and finally to software factories that orchestrate complete development lifecycles. At Databricks, this evolution has culminated in the deployment of over 700 software factories built on the Omnigent platform, representing a paradigm shift in how software development and maintenance are approached. These factories operate as comprehensive systems that autonomously identify work, execute tasks, validate results, present outcomes for human approval, and continuously improve based on feedback. In the past month alone, these factories have merged 46,000 pull requests, driving improvements in service performance, legacy codebase migrations, customer experience optimization, and code quality enhancement. The scale and sophistication of this system demonstrate how AI can transition from assisting individual developers to managing entire development ecosystems, with one reliability factory merging over 650 PRs—including 150 bug fixes and 2,000 new tests—in just ten days, with 92% requiring no additional human iteration. This represents a fundamental transformation in software engineering productivity and quality assurance.

## Key points and findings

- **Complete lifecycle automation**: A software factory represents a holistic approach to engineering work, autonomously handling the entire development pipeline from work identification and task execution through result validation, human approval workflows, and continuous improvement based on historical feedback, creating self-optimizing systems that learn from every interaction.

- **Massive scale and impact**: Databricks has successfully deployed 700+ software factories on Omnigent that merged an impressive 46,000 pull requests in the most recent month, demonstrating the practical viability of large-scale AI-driven development automation across complex enterprise environments.

- **Comprehensive factory platform**: Omnigent has evolved into a full-fledged software factory platform with five major new capabilities: orchestration tools for complex workflow management, automations for event-driven execution, structured workflows for sequential process control, self-updating Kanban boards for visualization, and cross-harness memory for knowledge persistence across different factory instances.

- **Advanced coordination strategies**: The platform implements sophisticated multi-agent coordination patterns including orchestrator-worker architectures that decompose large tasks into context-window-sized units for parallel processing, fan-out mechanisms that run multiple independent attempts across different models and select optimal solutions, and long-lived specialists that maintain consistent state across multiple tasks for complex, ongoing processes.

- **High automation efficiency**: The system achieves remarkable automation rates, with 92% of pull requests requiring no additional human iteration, and specialized factories demonstrating significant problem-solving capabilities such as an on-call factory that accurately root-causes and fixes 65% of incoming issues without human intervention.

- **Continuous learning and adaptation**: Software factories incorporate feedback loops that enable continuous improvement, with systems that learn from on-call experiences, build execution patterns, and code review outcomes, progressively enhancing their performance and reducing the need for manual oversight.

- **Integration with existing workflows**: The factories seamlessly integrate with where work already lands, starting from existing development environments and automating the entire pipeline rather than requiring completely new workflows, making adoption practical and incrementally beneficial.

## Technical architecture and implementation

The Omnigent-based software factory architecture represents a sophisticated approach to AI-driven software development. At its core, the orchestrator-worker pattern enables the decomposition of complex tasks that exceed individual context window limitations, with an orchestrator maintaining the overall plan while distributing specific tasks to specialized workers with clean, focused contexts. This allows for both parallel processing and coherent task management across large, complex development projects. The fan-out mechanism enables exploration of multiple solution approaches simultaneously, running independent attempts across different models in isolated workspaces and then scoring them against deterministic signals to identify optimal solutions—a particularly valuable approach for performance optimization challenges. Long-lived specialists provide continuity for tasks where accumulated state and consistent enforcement are critical, such as scheduled build watchers that track historical CI failures and code quality trends. The platform's workflow encoding ensures reproducible execution plans that run in consistent order every time, while the self-updating Kanban boards provide real-time visibility into all active work items across the development organization. This architecture has been specifically designed to work with existing development workflows rather than requiring complete process reengineering, making it practical for gradual adoption and demonstrating measurable benefits from the initial deployment.