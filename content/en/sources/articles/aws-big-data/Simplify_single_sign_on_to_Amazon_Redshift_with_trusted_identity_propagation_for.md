---
title: "Simplify single sign-on to Amazon Redshift with trusted identity propagation for IAM federation"
description: "An AWS walkthrough of trusted identity propagation for IAM federation in Amazon Redshift: how per-user identity, group mapping, and audit logs replace a shared IAM role user without changing how people sign in."
tags: [source, aws-big-data, redshift, sso, iam, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/simplify-single-sign-on-to-amazon-redshift-with-trusted-identity-propagation-for-iam-federation"
blog: aws-big-data
published_date: 2026-12-09
---

# Simplify single sign-on to Amazon Redshift with trusted identity propagation for IAM federation

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/simplify-single-sign-on-to-amazon-redshift-with-trusted-identity-propagation-for-iam-federation) · **Published**: 2026-12-07

## Overview

Organizations increasingly federate their workforce into AWS through a SAML 2.0 or OIDC identity provider such as Okta, Microsoft Entra ID, or Ping Identity. When those users reach Amazon Redshift through an IAM role, the cluster historically saw a shared role user — for example `IAMR:AnalystRole` — rather than the person behind the connection. Queries from different analysts were indistinguishable in audit logs, and everyone assuming the role inherited the same access regardless of group membership.

Trusted identity propagation (TIP) for IAM federation closes that gap. Enabled once on the IAM identity provider, it lets AWS STS attach each user's identity — subject and issuer — to a role session, so Amazon Redshift signs the person in as themselves, applies their group-based permissions, and records them in CloudTrail and connection logs. The sign-in flow users already know, SAML or OIDC through their corporate IdP, stays unchanged.

## Key points

- **Per-user identity with no per-user provisioning.** On first sign-in, Redshift automatically creates a database user named after the user's subject (for example `alice@example.com`), so access is per-person instead of per-role.
- **The old option required extra session tags and management.** Before TIP, teams either pushed a `PrincipalTag:RedshiftDbUser` tag — which still prefixed names with `IAMR:` and required manual group-to-role mapping via `RedshiftDbRoles` — or stood up an IAM Identity Center integration spanning several steps and owners.
- **Multiple federation modes.** The post describes a Default mode that keeps the IAM role user behavior, plus a "Federate users and groups" mode that maps IdP groups to Redshift roles with the same names.
- **Group mapping and auditing improve together.** In Federate mode, Redshift reads group membership from IAM Identity Center (provisioned via SCIM) and attaches matching roles to the session; connection and CloudTrail logs record both the individual and the role.

## Details

The identity context is a property of the STS session rather than of Redshift: when a user authenticates, the IAM identity provider validates the assertion, and new STS calls assume the IAM role with `aws:OriginIdentity/Subject` and `aws:OriginIdentity/Issuer` attached. Those values cannot be changed for the life of the session. From there, the client obtains temporary credentials through `GetClusterCredentialsWithIAM` on a provisioned cluster, or `GetCredentials` on Redshift Serverless, and then establishes the database session.

## Details: configuration and prerequisites

Configuration happens in the IAM console. The administrator opens `Identity providers`, selects the SAML or OIDC provider used by their workforce, and chooses **Configure** on the Identity propagation tab. A template matching the provider (for example Okta) preselects the needed settings; the remaining work is to align the provider's subject mapping with the value Redshift will use as the database user name, and to ensure the group-based mode is enabled where needed. The subject must match exactly, including case, and cannot contain a colon; an email address is the recommended choice because it is readable, stable, and unique.

Prerequisites matter more than the click path. Clusters or workgroups must be on patch 207 or later; on earlier patches, sessions continue to sign in as the IAM role user. The feature must also be available in the target Region. The IdP must be federated with an IAM identity provider and role, and the calling client must request IAM credentials correctly — `GetClusterCredentialsWithIAM` for provisioned clusters, `GetCredentials` for Serverless, or the SAML/OIDC driver plugin; in Query Editor v2, choose "Temporary credentials using your IAM identity". For group-based access, each user's IAM Identity Center user name must exactly match the IdP subject. Enhanced VPC routing environments need an IAM Identity Center interface VPC endpoint.

Operationally, the main shift is ownership: federation settings now live on the IAM side, which means less per-cluster administration and no Redshift-side IAM Identity Center application or scope to maintain. The trade-off is tighter coupling between directory naming and database users — an organization that onboards and offboards users frequently must plan for subject continuity, since changing it would change database usernames.
