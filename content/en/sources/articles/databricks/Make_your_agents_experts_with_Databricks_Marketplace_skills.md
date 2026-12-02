---
title: "Make your agents experts with Databricks Marketplace skills"
description: "Databricks Marketplace now offers Unity Gateway Skills, enabling organizations to enhance AI agents with specialized expertise from trusted providers while maintaining governance and security."
tags: [source, databricks, marketplace, ai-agents, governance, en]
locale: en
source_url: "https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills"
blog: databricks
published_date: "2026-12-02"
---

# Make your agents experts with Databricks Marketplace skills

**Source**: [databricks](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) · **Published**: 2026-12-01

## Overview

Databricks has expanded its AI ecosystem by introducing Unity Gateway Skills to the Databricks Marketplace, revolutionizing how organizations can enhance their AI agents with specialized expertise. This innovation addresses a fundamental limitation of current AI systems: while models can write code and query data, they often lack the specific knowledge about how data from external vendors integrates together or how to configure specialized training frameworks.

The solution leverages the fact that critical domain knowledge resides with external vendors—the data providers who built the datasets and the tool creators who developed specialized frameworks. By making this expertise available through the Databricks Marketplace, organizations can significantly enhance their AI agents' capabilities while maintaining proper governance and security controls.

## Key points and findings

- **Seamless skill integration**: Genie and Genie Code enable teams to install skills and have Genie automatically apply them to their work, providing immediate enhancement to agent capabilities
- **Multiple coding agent support**: Organizations can connect various coding agents including Claude Code, Codex, Gemini CLI, OpenCode, and GitHub Copilot through the Unity Gateway CLI, creating a flexible AI ecosystem
- **Live skill loading**: Skills can load live over Model Context Protocol (MCP) or download locally, with Unity Catalog permissions enforced on every access to ensure security and governance
- **Trusted third-party expertise**: Marketplace skills come from known providers and undergo thorough review before publishing, ensuring quality and reliability
- **Advanced governance capabilities**: Installed skills function as securable assets in the catalog, allowing organizations to control access and track usage through comprehensive audit logs

## Enhanced governance and security

The Marketplace skills platform implements robust governance mechanisms that mirror data security practices:

**Access control**: Organizations can determine which team members or applications can use specific skills, ensuring that expertise is applied appropriately across the organization.

**Audit trails**: Every skill access is meticulously recorded with detailed information about the caller, the skill used, timestamp, and outcome, providing complete visibility into skill usage patterns.

**Automatic updates**: Provider updates to skills are automatically propagated to installed instances, ensuring that organizations always have access to the latest expertise without manual intervention.

**Expertise-data integration**: Data providers can attach skills directly to their marketplace listings as documentation for buyers' agents. For example, a healthcare data provider can ship a skill that explains how to integrate claims, lab results, and patient records data effectively.

## Business impact and competitive advantages

The introduction of Marketplace skills delivers significant business value:

- **Accelerated AI deployment**: Organizations can rapidly enhance AI agents with specialized expertise without extensive custom development
- **Reduced knowledge silos**: Critical domain knowledge becomes accessible to AI systems, breaking down traditional knowledge barriers
- **Improved decision quality**: AI agents with specialized expertise can make more informed and accurate decisions
- **Operational efficiency**: Reduced need for manual intervention in AI processes leads to faster and more efficient operations
- **Competitive differentiation**: Access to specialized expertise through the marketplace provides a competitive edge in AI-powered applications

## Technical implementation and architecture

The skills platform integrates seamlessly with existing Databricks infrastructure:

**Unity Gateway integration**: Skills are managed through Unity Gateway, ensuring consistent security policies and access controls across all AI agents.

**MCP protocol support**: Live skill loading over MCP enables real-time updates and dynamic skill application based on specific task requirements.

**Permission enforcement**: Unity Catalog permissions are enforced on every skill access, maintaining the same security standards as data access.

**Scalable architecture**: The platform supports skills from multiple providers and can handle large-scale deployment across organizations of various sizes.

This comprehensive skills marketplace represents a significant advancement in making AI systems more capable, reliable, and easier to deploy while maintaining the governance and security controls that enterprises require.