---
title: "How Picnic configured multiple OAuth providers for Amazon MQ"
description: "How Picnic's Amazon MQ for RabbitMQ broker trusts two OAuth 2.0 identity providers at once — Keycloak for operators and AWS IAM/STS web identity for EKS workloads — using audience-routed resource servers, scope-to-permission mapping, and a zero-disruption rollout."
tags: [source, aws, auth, oauth, iam, rabbitmq, kubernetes, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/how-picnic-configured-multiple-oauth-providers-for-amazon-mq/"
blog: aws
published_date: 2026-12-17
---

# How Picnic configured multiple OAuth providers for Amazon MQ

**Source**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/how-picnic-configured-multiple-oauth-providers-for-amazon-mq/) · **Published**: 2026-08-27

## Overview

Picnic is an Amsterdam-based scale-up that reinvents grocery shopping, and its software is engineered in-house: the customer app, the fulfillment platform, the supply chain, and the routing technology steering a fleet of thousands of electric vehicles across the Netherlands, Germany, and France. At the center of that system sits RabbitMQ — the communication backbone connecting hundreds of microservices across ordering, logistics, delivery, and finance. At peak the platform processes close to one million messages per second, which is why the team runs it on Amazon MQ as a managed service rather than operating brokers by hand.

The hard part was identity, not throughput. Picnic's authentication strategy draws a sharp line between people and services: human operators sign in through Keycloak, the company's single sign-on provider, while its Amazon EKS workloads are adopting AWS IAM authentication to eliminate static credentials. One RabbitMQ broker therefore has to trust two identity providers at the same time. The official Amazon MQ documentation covers configuring OAuth 2.0 with a single provider; this post extends that guidance to a multi-provider setup on the same broker.

The result is a pattern rather than a one-off: configure an Amazon MQ for RabbitMQ broker to accept tokens from multiple OAuth 2.0 identity providers, map each provider's scopes to RabbitMQ permissions, and roll the change out on a running broker without disrupting connected users.

## Key points

- RabbitMQ's OAuth 2.0 plugin supports multiple resource servers and audiences, so a single broker can validate tokens issued by different providers. The broker decides which provider applies per token, not per broker.
- The dispatch key is the `aud` (audience) claim: each incoming token's audience is matched against a configured resource server, and each resource server is bound to one OAuth 2.0 provider. The audience therefore determines both which signing keys validate the token and which permission rules apply.
- The working example binds two resource servers on one broker: `rabbitmq-keycloak` for human operators via Keycloak SSO, and `rabbitmq-iam` for machine workloads. EKS services obtain tokens with `aws sts get-web-identity-token --audience "rabbitmq-iam"` (AWS CLI 2.27 or later is required for this command), removing the need for static credentials.
- Authentication and resource permissions for vhosts, exchanges, queues, and topics are centralized through each provider's scope system. `scope_prefix` values are optional and only needed when tokens do not follow the default format — a token can otherwise authenticate yet grant nothing because the broker reads no scopes carrying the expected prefix.
- `verify_aud` must stay enabled in production. The plugin does not perform token revocation checks, which makes audience binding the critical control that prevents tokens issued for other services from granting access to the broker.
- Because revocation is unsupported, token lifetime is the primary control over leaked credentials: issue short-lived access tokens and have clients refresh proactively at roughly 75 percent of the token's lifetime to avoid mid-session connection disruptions.

## Details

The broker-side configuration treats OAuth 2.0 and the internal backend as coexisting auth backends (`auth_backends.1 = oauth2`, `auth_backends.2 = internal`), then declares one resource server per provider — its id, signing-key source, and scope mapping — under `auth_oauth2.resource_servers`, with provider-specific settings such as Keycloak hostname verification under `auth_oauth2.oauth_providers`. The management UI can stay OAuth-enabled while basic authentication is kept available for local administration. These are broker-level settings applied through the Amazon MQ API, so no standalone code repository is needed; the walkthrough drives the change through the broker configuration and verifies the machine path by requesting an STS web-identity token for the `rabbitmq-iam` audience and connecting over AMQPS.

Operationally, the post leans on defense in depth. When rotating a provider's signing key, publish the new key in the JWKS endpoint before revoking the old one — the broker caches keys, so overlapping both during the transition window prevents authentication failures while the cache refreshes. Scopes should follow least privilege (prefer narrow scopes like `read:orders` over blanket `read:all`) so a compromised provider's credentials have limited reach. Authentication failures and refused tokens land in the broker's connection log group in Amazon CloudWatch; alarms on `RabbitMQMemUsed`, `RabbitMQDiskFree`, and `ConnectionCount` catch trouble at the minute granularity, while the Prometheus metrics endpoint (for example `rabbitmq_auth_attempts_failed_total`) surfaces OAuth rejections per node even faster. Security groups should restrict the AMQPS and management endpoints to authorized VPCs and IP ranges, which matters especially here because a token, once issued, cannot be revoked before it expires.

The conclusion generalizes: with audience-routed resource servers, Picnic cleanly separated human and machine authentication on a single broker — Keycloak for operators, AWS IAM for machine-to-machine services — without the overhead of running separate brokers, and the same pattern works with any combination of OAuth 2.0 providers where an organization wants to consolidate messaging infrastructure while keeping distinct identity boundaries.

## References

- Article: [How Picnic configured multiple OAuth providers for Amazon MQ](https://aws.amazon.com/blogs/big-data/how-picnic-configured-multiple-oauth-providers-for-amazon-mq/)
