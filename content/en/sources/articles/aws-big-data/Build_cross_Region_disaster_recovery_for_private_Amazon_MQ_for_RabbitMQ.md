---
title: "Build cross-Region disaster recovery for private Amazon MQ for RabbitMQ"
description: "An active-passive DR pattern for private Amazon MQ for RabbitMQ: Amazon MQ Private Networking (VPC Lattice + RAM + PrivateLink) builds the outbound private path from the standby, RabbitMQ federation pulls messages cross-Region, and a standby TTL policy bounds queue size and the duplication window."
tags: [source, article, huggingface, aws, data-engineering, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/build-cross-region-disaster-recovery-for-private-amazon-mq-for-rabbitmq"
blog: aws-big-data
published_date: 2026-12-07
---

# Build cross-Region disaster recovery for private Amazon MQ for RabbitMQ

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/build-cross-region-disaster-recovery-for-private-amazon-mq-for-rabbitmq)

## Overview

Setting up cross-Region disaster recovery (DR) for private Amazon MQ for RabbitMQ brokers raises a connectivity challenge: how do you replicate messages when neither broker has a public endpoint? Private brokers keep their endpoints inside your VPC, so a private path between the two AWS Regions is required. Amazon MQ Private Networking solves the connectivity half — the other half is replication, addressed with a RabbitMQ strategy.

The post walks an active-passive DR architecture that combines Private Networking with RabbitMQ federation and a message time-to-live (TTL) policy on the standby. A primary broker in Tokyo (ap-northeast-1) asynchronously replicates messages to a standby broker in Sydney (ap-southeast-2) over a private connection. Private Networking uses three AWS services to establish the outbound connection: VPC Lattice (a Resource Gateway and Resource Configuration pointing to the destination), AWS Resource Access Manager (sharing the configuration), and AWS PrivateLink.

The key design insight about federation: federation links start from the downstream broker, which pulls messages from the upstream. In this design the standby is the downstream, so Private Networking is configured on the standby broker, with the primary as the destination.

## Key points

- **The challenge.** Private brokers have no public endpoints; replication needs a private cross-Region path.
- **Connectivity.** Amazon MQ Private Networking: VPC Lattice Resource Gateway + Resource Configuration, shared via AWS RAM, associated with the source broker; cross-Region VPC or Transit Gateway peering carries traffic to the primary's VPC.
- **Replication.** RabbitMQ federation: the standby (downstream) pulls from the primary (upstream); asynchronous copying of messages published to the federated exchange.
- **The TTL role.** Federation doesn't replicate acknowledgments — messages consumed on the primary stay on the standby, so expect duplicates after failover; the standby TTL bounds queue size and duplication window, and is a key factor in the recovery point objective (RPO).
- **Consumer design.** Consumers must handle duplicates: idempotent processing or processed-message-ID tracking (DynamoDB, ElastiCache for Valkey).
- **Prerequisites.** Both brokers on RabbitMQ 4.3 with mq.m7g instances; security-group rules for federation traffic (TCP 5671 both directions) and admin access (TCP 443); cross-Region peering with routes and DNS both ways; setup takes ~45–60 minutes.

## Details

### The connectivity half

Private Networking's path runs from the standby outward: the standby broker (in VPC-B, Sydney) reaches a VPC Lattice Resource Gateway in its own Region, which forwards through cross-Region peering (or Transit Gateway peering) to the primary broker in VPC-A (Tokyo). The direction matters for two reasons: federation's pull semantics dictate that the standby initiates connections (links start from the downstream broker), and the standby-Region placement of all VPC Lattice resources and the AWS RAM Resource Share keeps the shared configuration near its consumer. The security groups encode the traffic both ways — TCP 5671 from Sydney to Tokyo for federation, and an optional reverse path for failback readiness.

### The replication half and its honest limitations

The post is explicit about what federation does not provide: acknowledgments are not replicated, so any message already consumed on the primary will reappear on the standby after failover. Rather than hiding this, the pattern builds the answer into two places. The TTL policy on the standby discards replicated messages after expiry — bounding queue size and the duplication window, and directly determining the RPO (the TTL is how far back you can lose messages and still be consistent with what was consumed). And the consumer contract handles the duplicates that do occur: idempotent processing or a processed-ID store (DynamoDB / ElastiCache for Valkey).

### Operational shape

The walkthrough is end-to-end: verify cross-Region connectivity first (DNS resolution, TCP 5671, peering status), create the Resource Gateway and Resource Configuration, share and associate them, then configure RabbitMQ federation on both brokers and verify replication — 11 steps, ~45–60 minutes. The RabbitMQ DR/HA official documentation is cited for the deeper treatment of what federation can and cannot do for DR.

## References

- Original post: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/build-cross-region-disaster-recovery-for-private-amazon-mq-for-rabbitmq)
