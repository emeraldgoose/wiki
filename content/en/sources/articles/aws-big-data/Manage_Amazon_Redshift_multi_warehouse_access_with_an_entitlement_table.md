---
title: "Manage Amazon Redshift multi-warehouse access with an entitlement table"
description: "A producer-side entitlement table pattern that centralizes row-level access control for Amazon Redshift multi-warehouse consumption: define permissions once on the producer, enforce them consistently on every consumer through federated permissions and TIP."
tags: [source, aws-big-data, redshift, data-governance, security, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/manage-amazon-redshift-multi-warehouse-access-with-an-entitlement-table"
blog: aws-big-data
published_date: 2026-12-10
---

# Manage Amazon Redshift multi-warehouse access with an entitlement table

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/manage-amazon-redshift-multi-warehouse-access-with-an-entitlement-table) · **Published**: 2026-12-09

## Overview

Analytics across multiple Amazon Redshift warehouses creates a permissions consistency problem: the same data consumer may query through several warehouses, and access rules defined on each one drift out of sync. Amazon Redshift's multi-warehouse federated permissions support trusted identity propagation (TIP): register a warehouse, define data permissions once on the producer, and Redshift enforces them on TIP identities across every registered consumer — including producer-native fine-grained controls like row-level security (RLS).

The deeper problem the post addresses is organizational, not technical. With federated permissions, IAM Identity Center groups typically drive access. But group membership is often owned by a separate identity team, the same groups are shared by many systems, and changes can be slow or over-broad. The entitlement-table pattern moves the access decision back to the data producer: the producer's own table decides who sees what, centrally.

## Key points

- **Centralized authorization.** The entitlement table manages who has access from the producer itself — no changes on each consumer cluster; federated permissions handle enforcement everywhere.
- **RLS on an entitlement table.** The producer warehouse evaluates a row-level security policy checking whether the user's `current_user` value exists in the entitlement table; listed users see their rows, others see none — consistently on every registered consumer.
- **Query path.** A user signs in through the external IdP federated with IAM Identity Center, connects to a consumer warehouse, and queries the materialized view through the federated catalog.
- **Role separation in the walkthrough.** IAMR:Admin is an IAM role-based database user permitted to create the external schema, base table, materialized view, entitlement table, and to create/attach RLS policies — administration is role-scoped.
- **Group-free entitlement management.** Access is granted by listing identities in the producer's entitlement table rather than managing Identity Center group membership, keeping the identity team out of the data-access loop.

## Details

The pattern's value follows from where the two halves of access control naturally live. Enforcement belongs to the consumer (it must run where the query runs), but the decision belongs to the producer (the data owner knows who should see what). Multi-warehouse federated permissions solve enforcement propagation; the entitlement table solves decision centralization. Together, a change to access — adding a user, removing a team — is a single producer-side write, and every consumer enforces it on the next query.

Using the entitlement table inside an RLS policy is what turns it from a documentation convention into an enforced control: the same table that the admin maintains is the predicate Redshift evaluates per query, so drift between "what the table says" and "what the policy enforces" is structurally impossible.

The walkthrough's role separation matters in practice: administrative capabilities (creating schemas, tables, views, policies) are scoped to a dedicated IAM role, so entitlement management and infrastructure management are distinct duties — a least-privilege arrangement that matters once the entitlement table itself becomes the single point controlling data access across warehouses. The scope is Redshift multi-warehouse with TIP-enabled federated permissions; the entitlement-table pattern generalizes to any multi-consumer data platform, but the enforcement mechanics described are Redshift-specific.
