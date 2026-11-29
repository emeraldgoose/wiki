---
title: "What 5,400 Malicious npm Packages Reveal about Software Supply Chain Risk in 2026"
description: "An analysis of 5,400 confirmed malicious npm packages reveals hijacked packages dominate exposure"
tags: [source, databricks, security, supply-chain, npm, malware, en]
locale: en
source_url: "https://www.databricks.com/blog/what-5400-malicious-npm-packages-reveal-about-software-supply-chain-risk-2026"
blog: databricks
published_date: "2026-11-29"
---

# What 5,400 Malicious npm Packages Reveal about Software Supply Chain Risk in 2026

**Source**: [databricks](https://www.databricks.com/blog/what-5400-malicious-npm-packages-reveal-about-software-supply-chain-risk-2026) · **Published**: 2026-11-23

## Overview

This report is the first of a series of blogs analyzing the supply chain threat landscape. In this first part, the team analyzed approximately 5,400 confirmed malicious npm packages published between December 2025 and October 2026 — the first year following npm's revocation of long-lived authentication tokens. Eight findings follow.

The dataset comprises packages detected by the scanner, which analyzes npm publish events for suspicious packages, with results filtered for precision by retaining only packages with at least one independent source: a public advisory, a vendor-published campaign report, an npm security takedown, or analyst review. Time is measured by npm publish date. The unit of record is the package version; a package is dated by its first malicious version.

## Key Findings

- **Hijacked real packages cause nearly all the exposure**: Compromised legitimate packages are only 7% of the 5,400 malicious packages, but they account for over 99% of downloads.
- **Attackers have moved from stolen tokens to build pipelines**: After npm revoked long-lived tokens, attackers took over CI environments and published through trusted publishing; 85% of trusted-published packages in the set came from compromised pipelines.
- **AI development tools are a new target**: Malicious MCP servers, packages that tamper with AI assistant configuration, and stealers of AI service keys go after an attack surface that didn't exist two years ago.
- **Exposure is concentrated in compromised legitimate packages**: Attacker-created malware packages constitute 89% of the set but 0.2% of its recorded downloads; compromised legitimate packages constitute 7% of the set and over 99% of downloads.
- **Install-script controls address roughly half of observed malware**: 54% of packages declare a lifecycle script; the remainder execute on import or invocation. The largest campaign of the period, exceeding one thousand packages, is among them.
- **Account compromise has shifted from stolen tokens to compromised build pipelines**: The highest-exposure victims of the August 2026 self-replicating worm campaign were republished through OIDC trusted publishing from compromised build environments.

## Why This Matters

- **Defend the trusted, not the unknown**: The small set of hijacked packages carries virtually all download exposure — integrity of legitimate packages is the real battleground
- **Trusted publishing is the new attack path**: CI/CD compromise replaced token theft after npm's revocation
- **AI tooling is new attack surface**: MCP servers and AI assistant configs need supply-chain scrutiny
- **Lifecycle scripts are a partial fix**: Nearly half of malware executes without scripts, so import-time defenses matter too

## Source

- **Original Article**: [https://www.databricks.com/blog/what-5400-malicious-npm-packages-reveal-about-software-supply-chain-risk-2026](https://www.databricks.com/blog/what-5400-malicious-npm-packages-reveal-about-software-supply-chain-risk-2026)