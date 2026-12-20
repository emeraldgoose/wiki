---
title: "How we swap the Paxos quorum behind every Lakebase Postgres commit"
description: "Databricks implements zero-downtime safekeeper replacement in Lakebase Postgres using versioned consensus and joint consensus protocols"
tags: [source, databricks, lakebase, postgres, paxos, consensus, database, en]
locale: en
source_url: "https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit"
blog: databricks
published_date: "2026-12-21"
---

# How we swap the Paxos quorum behind every Lakebase Postgres commit

**Source**: [databricks](https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit) · **Published**: 2026-12-17

## Overview

In Lakebase Postgres, high availability is fundamentally designed into the storage layer rather than being an add-on compute feature. Every commit operation is written to a quorum of safekeepers before being confirmed to the client, ensuring data durability and consistency from the ground up. Safekeepers serve as the storage nodes that maintain Postgres's write-ahead log (WAL), with each database's safekeepers strategically distributed across multiple availability zones. This architectural choice means that losing individual machines or even entire availability zones does not result in data loss for committed transactions. The system works in conjunction with redundant pageservers that serve database pages, creating storage redundancy that functions regardless of whether high availability is enabled at the compute layer. With a standard configuration of three safekeepers, a database can continue processing commits even if one node fails, maintaining service continuity. However, this degraded state represents a single point of failure where the system can no longer tolerate additional failures without risking data integrity. The challenge becomes how to restore full redundancy while the database remains active and serving write operations, requiring a sophisticated approach to consensus-based member replacement that maintains both availability and consistency guarantees.

## Key points and findings

- **Quorum-based durability**: Every commit in Lakebase Postgres is confirmed by a Paxos quorum of safekeepers distributed across three availability zones, providing automatic protection against node failures while maintaining data consistency through distributed consensus protocols.

- **Consensus replacement challenge**: Replacing a member of an active Paxos quorum presents a fundamental consensus problem that cannot be solved by simple node removal, requiring careful coordination to maintain both availability and consistency guarantees during the transition.

- **Joint consensus with versioning**: The solution employs joint consensus with versioned membership, where every commit during the switchover process requires a majority from both the old and new safekeeper sets, ensuring that no commits are lost or duplicated during the transition period.

- **Storage Controller coordination**: The migration process is orchestrated by the Storage Controller rather than the Postgres compute layer, enabling safekeeper draining and rebalancing without requiring active database restarts or waking up scaled-to-zero instances, minimizing operational overhead and service disruption.

- **Graceful migration states**: The system manages multiple migration-related states including generation numbers that only increase, current sets representing active safekeepers holding the timeline, and new sets that appear only during active migrations, providing clear visibility into the migration process.

- **Zero-downtime operations**: The architecture enables safekeeper replacement without interrupting ongoing database operations, allowing maintenance and scaling activities to occur during normal business hours without service degradation or data loss risks.

- **Idle timeline optimization**: The system includes capabilities for completely detaching idle timelines, providing additional operational flexibility and resource optimization for databases that are not actively serving traffic but need to maintain data availability.

## Technical implementation details

The Paxos quorum replacement mechanism represents a sophisticated approach to distributed consensus management. Unlike simpler systems that might require quorum recreation or service interruption, this implementation uses versioned membership to create a smooth transition between quorum configurations. The joint consensus protocol ensures that during the migration window, every commit operation must achieve majority consensus from both the old and new safekeeper sets, effectively creating a safety barrier that prevents data loss or inconsistency. This approach allows the Storage Controller to coordinate complex migrations while maintaining continuous write availability for the database.

The system's state management is particularly elegant, with generation numbers providing a monotonic counter that tracks the evolution of safekeeper configurations, ensuring that all participants have a consistent view of the current system state. The current set represents the active safekeepers currently responsible for maintaining the timeline, while the new set appears only during migration operations, clearly indicating the target configuration for the upcoming transition.

One of the key advantages of this architecture is its decoupling from the Postgres compute layer. By handling safekeeper coordination at the storage level, the system can perform maintenance operations without affecting the compute instances that are actively serving database requests. This separation of concerns enables more efficient operations and reduces the complexity of database maintenance activities.

The system also includes robust handling for migration interruption scenarios, ensuring that even if a migration process is terminated unexpectedly, the database can safely return to a known good state without data corruption or availability loss. This resilience is particularly important for production environments where maintenance operations must be both reliable and non-disruptive.

By implementing these advanced consensus techniques, Lakebase Postgres achieves a level of operational flexibility that traditional database systems struggle to match, enabling zero-downtime scaling, maintenance, and configuration changes while maintaining the strong consistency guarantees that enterprise applications require.