---
title: "Surface and govern cloud secrets with Unity Catalog"
description: "Unity Catalog now governs secrets held in AWS Secrets Manager, Azure Key Vault, and Google Cloud Secret Manager: per-secret privileges, runtime reads (no copies), rotation without breaking workloads, and audit logs."
tags: [source, databricks, security, secrets-management, unity-catalog, governance, en]
locale: en
source_url: "https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog"
blog: databricks
published_date: 2026-12-14
---

# Surface and govern cloud secrets with Unity Catalog

**Source**: [databricks](https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog) · **Published**: 2026-12-10

## Overview

Most teams keep secrets — database passwords, API keys, encryption keys — in a cloud secret manager, and the details stay there. Using them inside Databricks, though, has meant copying: a secret lived in one workspace with no per-secret access control, and every rotation required updating every copy. Today Unity Catalog support for AWS Secrets Manager, Azure Key Vault, and Google Cloud Secret Manager is generally available, and it inverts the model: the cloud secret manager remains the single source of truth, while Unity Catalog governs how secrets are used across Databricks the same way it governs data and AI assets.

## Key points

- One source of truth: secret values stay in the cloud secret manager; Unity Catalog stores only names and metadata. Databricks reads the current value at runtime via secret references — no copies to update, nothing to redeploy on rotation.
- Where secrets can be referenced: passwords/tokens/client secrets in connections (Lakeflow Connect, Lakehouse Federation), API keys in Unity Gateway model providers, MCPs, and external service policies, and encryption keys/salts in masking functions.
- Governance: enable a cloud secret manager on a Unity Catalog schema (filtering by Azure scopes, AWS tags, or GCP labels); grant READ SECRET per schema or per individual secret to users, groups, or service principals; Unity Catalog audit logs record who read which secret, and the cloud provider logs each request.
- Rotation safety: jobs keep working through rotation because the value is read at runtime — the next read after rotation returns the new value.
- Availability: GA on AWS, Azure, and Google Cloud at no extra cost; works in serverless notebooks, jobs, and Databricks Runtime 17.3 LTS+.

## Details

The security architecture's key property is value separation: governance (who may read which secret) lives in Unity Catalog, while the secret values themselves never leave the cloud vault. That split closes the gap that made the old workspace-secret-scopes model painful — a scope belonged to one workspace and could only be granted wholesale, so teams either hard-coded values or maintained per-workspace copies with no unified view of who could read what. Now a secret appears as catalog.schema.secret_name across every workspace attached to the metastore, and its permissions travel with it.

Runtime reads are the operational payoff. Because Databricks fetches the current value at each use, rotation becomes a vault-side operation: the next read after rotation returns the new value, and no workload changes, redeployments, or copy updates are needed. This removes the classic drift problem where a rotated credential breaks one service while another keeps using the stale copy.

The audit story is dual-layered: Unity Catalog logs which principal read which secret, and the cloud provider independently logs each request to the vault. For compliance teams, that means secret access becomes reviewable per identity and per secret rather than per workspace — a meaningful shift for environments where secrets gate production data access.

The recommended posture is explicit in the FAQ: use Unity Catalog secrets wherever supported, since workspace secret scopes remain single-workspace and all-or-nothing at grant time. The Relias quote in the post — using Key Vault secrets in serverless notebooks "used to be a pain, and now it's effortless" — captures the practical delta for platform teams.

## References

- Original article: [databricks](https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog)
