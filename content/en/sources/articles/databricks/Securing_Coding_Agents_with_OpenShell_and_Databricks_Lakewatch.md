---
title: "Securing Coding Agents with OpenShell and Databricks Lakewatch"
description: "OpenShell and Databricks Lakewatch provide comprehensive security for coding agents through sandboxing, visibility, detection and response, enabling secure adoption of AI in development workflows."
tags: [source, databricks, ai-security, coding-agents, development-tools, en]
locale: en
source_url: "https://www.databricks.com/blog/securing-coding-agents-with-openshell-and-databricks-lakewatch"
blog: databricks
published_date: 2026-12-02
---

# Securing Coding Agents with OpenShell and Databricks Lakewatch

**Original**: [databricks](https://www.databricks.com/blog/securing-coding-agents-with-openshell-and-databricks-lakewatch) · **Published**: 2026-12-01

## Overview

A developer asks a coding agent to update a data pipeline, run tests, and prepare a pull request. The code lives in a local repository, while the data needed to validate the change lives in Databricks. The developer wants to work in a familiar coding environment with powerful AI models while accessing the organization's Lakehouse for context and output storage.

That workflow crosses several security boundaries. The agent reads repository files and issues descriptions, executes code locally, and calls remote tools and services. Instructions embedded in those materials could attempt to expose credentials, send data to an unexpected destination, or access resources outside its assigned task.

## Security Architecture

OpenShell is an open-source secure runtime for running AI agents in sandboxed environments with policy-controlled access to files, credentials, and networks. The proposed reference workflow combines OpenShell runtime controls for a locally running coding agent, Databricks governance for remote data access, and Databricks Lakewatch for investigating related security signals.

The goal is to connect what the developer asked the agent to do with what it attempted, what each system permitted, and what response is appropriate.

## Workflow and Control Boundaries

### Agent Execution
Consider an agent working on a repository change and running SQL queries against authorized development data in a Databricks Lakehouse. The agent runs locally inside the OpenShell runtime and calls a configured model inference endpoint. The agent's execution location and the model's serving location are separate parts of the design.

### Security Enforcement Points
Suppose an issue description contains malicious instructions to export credentials or query a restricted production table. These are separate actions with separate enforcement points:
- **OpenShell**: Can deny outbound requests outside the configured policy
- **Databricks**: Can deny data requests outside the authenticated identity's permissions
- **Unity AI Gateway**: Records every prompt and response for investigation

Each enforcement point contributes evidence for investigation and security response.

## Detection and Investigation with Lakewatch

The developer typically doesn't notice any security issues. The agent reports that it couldn't push and that its query was refused, which appears to be a typical permissions issue. However, each denial creates a record:

- **OpenShell events**: Records blocked push attempts and blocked outbound connections
- **Unity Catalog audit logs**: Records rejected production queries and unauthorized operations
- **Lakewatch investigation**: Pulls both streams and runs detection rules over them

### Attack Pattern Detection
A single denial might just be a misconfigured policy, but the same agent attempting multiple suspicious actions in quick succession (pushing to main, reading production data, dropping shared tables, connecting to external hosts) represents an attack path worth investigating.

## Critical Data Sources

Lakewatch collects telemetry from the environment and supports detection and investigation:

### OpenShell Events
- Records every network connection the agent attempted
- Documents policy decisions and request initiation processes
- Provides real-time security event logging

### Databricks System Tables
- **Unity Catalog audit log**: Records SQL queries and updates
- **SQL query history**: Tracks all database interactions
- **Table lineage**: Shows data flow and relationships

## Detection Capabilities

Lakewatch brings signals for the entire sequence in one place. The earliest evidence appears in the agent's model calls through Unity AI Gateway, where injected instructions become visible in the gateway payload.

Detection examples include:
- **Outbound requests**: Unauthorized network connections
- **Attempted writes**: Modifications to restricted resources
- **Identity verification**: Authentication and authorization checks
- **Model activity**: Suspicious prompt patterns and responses

## From Alert to Investigation

The Lakewatch alert provides analysts with a comprehensive starting point, including:
- Agent identification and sandbox details
- Ownership information
- Signal sequence in chronological order
- Links to underlying events for detailed investigation

### Investigation Workflow
1. **Alert analysis**: Review the injected instructions in the gateway payload
2. **Evidence correlation**: Connect blocked actions to malicious intent
3. **Impact assessment**: Determine what data or systems were affected
4. **Response coordination**: Execute appropriate security response

## Custom Dashboards

Everything Lakewatch collects lives in Unity Catalog tables, making the same data available for Databricks dashboards. Security teams can build dashboards that show:

### Fleet Overview
- Individual agents and their owners
- Task assignments vs. actual behavior
- Action patterns over time
- Response logs and resolution times

### Security Metrics
- Expected behavior vs. observed actions
- Allowed and blocked action patterns
- Security incident frequency and response times
- Agent performance and compliance metrics

## Implementation Workflow

### Preparation Phase
1. **Environment setup**: Configure local OpenShell environment, compatible coding agent, and model inference endpoint
2. **Access verification**: Confirm access to required Databricks services, governed development data, and Lakewatch
3. **Policy configuration**: Define agent identity, permitted destinations, and response responsibilities
4. **Testing**: Use synthetic or authorized test data for validation

### Execution Phase
1. **Task assignment**: Run approved repository tasks and SQL tests against development data
2. **Monitoring**: Record agent identity and query/request identifiers
3. **Event collection**: Gather OpenShell security events and relevant Databricks audit records
4. **Validation**: Check timestamps, identity mappings, and collection freshness before investigation

## Security Benefits

This comprehensive approach provides:
- **Sandbox isolation**: Prevents malicious code execution
- **Access control**: Ensures agents only access authorized resources
- **Activity monitoring**: Full visibility into agent behavior
- **Rapid response**: Automated detection and investigation capabilities
- **Audit compliance**: Complete logging for security compliance

The integration of OpenShell and Databricks Lakewatch creates a secure environment where developers can leverage powerful AI tools while maintaining enterprise-grade security controls.