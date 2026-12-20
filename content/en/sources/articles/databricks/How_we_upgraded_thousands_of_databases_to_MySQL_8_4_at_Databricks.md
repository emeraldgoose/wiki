---
title: "How we upgraded thousands of databases to MySQL 8.4 at Databricks"
description: "Databricks' automated approach to upgrading thousands of MySQL instances across 70+ regions using coding agents and systematic compatibility management"
tags: [source, databricks, mysql, database-upgrade, automation, devops, en]
locale: en
source_url: "https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks"
blog: databricks
published_date: "2026-12-21"
---

# How we upgraded thousands of databases to MySQL 8.4 at Databricks

**Source**: [databricks](https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks) · **Published**: 2026-12-17

## Overview

Databricks operates a massive-scale database infrastructure consisting of thousands of database instances that support business-critical OLTP services across more than 70 regions on AWS, Azure, and Google Cloud Platform. A significant portion of these instances run MySQL, making database version upgrades a complex, high-stakes operation. When MySQL 8.0 entered Oracle Sustaining Support in April 2026, MySQL 8.4 emerged as the next long-term support target for this substantial portion of their fleet. The challenge of upgrading this fleet safely involved coordinating database schema changes, resolving compatibility issues across numerous dependent services and tools, and maintaining business continuity throughout the transition. At Databricks' scale, these compatibility fixes typically span multiple teams and engineering organizations, creating substantial coordination overhead that could delay upgrades by quarters. However, for the MySQL 8.4 upgrade, coding agents transformed this equation, enabling just two engineers to resolve compatibility issues in a matter of weeks—completing work that had previously required multiple teams over several quarters during earlier version upgrades. This represents a fundamental shift in how large-scale database compatibility and remediation can be approached, demonstrating the potential of AI-powered development tools to dramatically accelerate complex infrastructure modernization efforts.

## Key points and findings

- **Comprehensive compatibility framework**: The upgrade process utilized an actionable MySQL 8.4 compatibility checklist covering application code, database schemas, authentication mechanisms, and development tooling, providing engineers and coding agents with a systematic approach to apply to their respective codebases.

- **Economic transformation through AI**: Coding agents fundamentally changed the economics of MySQL compatibility remediation, reducing what was previously a multi-quarter, multi-team effort into a matter of weeks handled by just two engineers, demonstrating the dramatic efficiency gains possible through AI-assisted development.

- **Write-heavy database optimization**: Specialized techniques were developed to optimize switchovers for write-intensive databases, including sophisticated failover mechanisms and performance tuning that minimized downtime during the transition period while maintaining data consistency.

- **Emergency recovery validation**: Rigorous testing of reverse replication capabilities was implemented to ensure reliable emergency recovery procedures, with comprehensive validation of failover and failback mechanisms to guarantee business continuity in disaster scenarios.

- **Authentication compatibility management**: While upstream MySQL 8.4 disables mysql_native_password by default, Databricks implemented cloud-specific compatibility strategies, with Google Cloud Platform allowing existing accounts using the plugin to continue connecting seamlessly after the upgrade.

- **SQL and schema evolution**: The upgrade addressed significant SQL and schema changes, including handling newly reserved words like QUALIFY and TABLESAMPLE, removing deprecated AUTO_INCREMENT support for FLOAT and DOUBLE data types, and implementing restrict_fk_on_non_standard_key to reject problematic foreign keys.

- **InnoDB default configuration updates**: MySQL 8.4 introduced changes to numerous system variables, including new variables, deprecated or renamed variables, and modified default values, with particular attention to the default value for innodb_flush_log_at_trx_commit and its impact on performance and durability.

## Strategic implementation approach

The MySQL 8.4 upgrade leveraged Databricks' existing database lifecycle control plane to create a systematic, repeatable process for managing large-scale database migrations. This approach emphasized automation and consistency, using the control plane to orchestrate upgrades across the entire fleet while maintaining strict compliance with business continuity requirements. The implementation followed a compressed timeline made possible by coding agents, which could rapidly analyze codebases, identify compatibility issues, and apply appropriate fixes across thousands of instances simultaneously.

A key innovation was the development of a comprehensive compatibility checklist that served as both a guide for manual remediation and a specification for automated fixes. This checklist covered the entire upgrade lifecycle, from pre-upgrade assessment through post-upgrade validation, ensuring that no compatibility issues were overlooked during the massive-scale transition.

The upgrade also embraced an N+1 mindset, where work on the next upgrade cycle began immediately after the current one entered continuous integration. This forward-looking approach ensured that compatibility issues were identified and addressed proactively rather than reactively, creating a continuous improvement cycle for database version management.

For write-heavy databases, specialized blue/green upgrade techniques were developed that minimized downtime while maintaining data consistency. These techniques involved sophisticated replication management, careful coordination of switchover timing, and comprehensive rollback procedures to handle any unexpected issues during the transition.

The success of this upgrade demonstrated that large-scale database modernization could be achieved dramatically faster and more efficiently than traditional approaches, with AI-powered tools enabling levels of automation and coordination that were previously impossible in complex, multi-team engineering environments.