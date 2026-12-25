---
title: "Announcing Amazon Redshift Metadata Discovery: help AI agents find and query your data with AWS Context"
description: "Amazon Redshift publishes metadata to AWS Glue Data Catalog for AI agent data discovery"
tags: [source, aws, big-data, redshift, ai-agents, data-catalog, metadata, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/announcing-amazon-redshift-metadata-discovery-help-ai-agents-find-and-query-your-data-with-aws-context"
blog: aws-big-data
published_date: "2026-12-26"
---

# Announcing Amazon Redshift Metadata Discovery: help AI agents find and query your data with AWS Context

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/announcing-amazon-redshift-metadata-discovery-help-ai-agents-find-and-query-your-data-with-aws-context) · **Published**: 2026-12-23

## Overview

Agents can't accurately answer questions about data they don't understand. Without context, they may select the wrong table or misinterpret what a column means, which leads to inaccurate results. The same challenge applies to data in Amazon Redshift.

Amazon Redshift Metadata Discovery addresses this: when you turn on auto-discovery, Amazon Redshift publishes metadata to the AWS Glue Data Catalog, and AWS Context uses it so your agents can find your Amazon Redshift assets and learn what each one means. Amazon Redshift publishes metadata for every database, schema, table, view, late-binding view, and materialized view across provisioned clusters and Serverless namespaces, keeping metadata current as objects are created, changed, and dropped.

## The problem space

### Challenges with agent data access

The article identifies key challenges:

**Discovery competes with production**:
- Metadata queries run on the same compute that serves analytics
- Resource competition concerns
- Performance impact of discovery

**Business meaning is scattered**:
- Definitions live in notes, spreadsheets, steering files, and agent skills
- Different agents read the same table differently
- Inconsistent interpretation risks

**Cross-warehouse search takes custom work**:
- Teams build and maintain their own crawlers and indexes
- Search across warehouses requires custom solutions
- Maintenance burden for custom infrastructure

## The solution architecture

### Automatic metadata publication

The system simplifies metadata management:

**Publish automatically**:
- Administrator turns on auto-discovery once per account and AWS Region
- Amazon Redshift publishes every existing database, schema, table, view, late-binding view, and materialized view
- Metadata kept current as objects change

### Business context management

The system unifies business meaning:

**Add business context once**:
- Data stewards attach descriptions, glossary terms, and metadata forms to Redshift assets in the catalog
- Every person and agent reads the same definitions
- Context stays attached to assets

### Meaning-based search

The system provides intelligent discovery:

**Search by meaning, off the warehouse**:
- Search runs in the catalog, not competing with production queries
- Semantic search ranks results by business meaning, not only by name
- Production-safe discovery

## Implementation walkthrough

### Setup steps

The article provides an implementation path:

**Step 2: Deploy the AWS CloudFormation stack**:
- Infrastructure deployment
- Stack configuration

**Step 3: Create the AWS Context connection and agent context**:
- Connection establishment
- Agent context creation

**Step 5: Add business definitions and ask again**:
- Business definition attachment
- Query improvement verification

### Practical example

The article demonstrates real usage:

**Handle a data quirk with a column description**:
- Column description usage
- Data quirk resolution
- Practical metadata application

### Deployment options

The article covers different setups:

**If you use your own Amazon Redshift resources**:
- Existing resource integration
- Flexible deployment paths

## Implications

### For AI agent data access

The work establishes agent-data patterns:

**Metadata-driven discovery**:
- Catalog-based agent discovery
- Business context attachment
- Consistent interpretation across agents

**Production-safe search**:
- Off-warehouse search execution
- No analytics competition
- Semantic ranking

### For data governance

The article demonstrates governance patterns:

**Unified definitions**:
- Single source of business meaning
- Catalog-attached context
- Steward-managed metadata

**Automated publication**:
- Once-configured auto-discovery
- Always-current metadata
- Object lifecycle tracking

## Conclusion

Amazon Redshift Metadata Discovery addresses the fundamental challenge of AI agents accessing data warehouses: agents can't answer questions about data they don't understand. By publishing comprehensive metadata — every database, schema, table, view, late-binding view, and materialized view — to the AWS Glue Data Catalog automatically, the system gives agents the discovery foundation they need.

The three identified problems — discovery competing with production, scattered business meaning, and custom cross-warehouse search — map to the solution's three components: off-warehouse catalog search, unified business context, and automatic publication.

The implementation walkthrough, from CloudFormation deployment through business definition attachment to query improvement verification, provides a practical path for adoption. The column description example demonstrates immediate practical value.

As AI agents increasingly interact with enterprise data, catalog-based discovery with attached business context becomes essential infrastructure. This announcement establishes the pattern for Redshift, complementing the broader AWS Context ecosystem.

---

*This article is based on the original publication from the AWS Big Data Blog and provides an overview of Amazon Redshift Metadata Discovery.*