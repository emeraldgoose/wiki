---
title: "Announcing data lineage in AWS Glue Data Catalog: From source tables to trained models, with impact analysis in AWS Context"
description: "AWS Glue Data Catalog Lineage provides automatic data lineage from source tables to trained models"
tags: [source, aws, big-data, glue, lineage, data-catalog, governance, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/announcing-data-lineage-in-aws-glue-data-catalog-from-source-tables-to-trained-models-with-impact-analysis-in-aws-context"
blog: aws-big-data
published_date: "2026-12-26"
---

# Announcing data lineage in AWS Glue Data Catalog: From source tables to trained models, with impact analysis in AWS Context

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/announcing-data-lineage-in-aws-glue-data-catalog-from-source-tables-to-trained-models-with-impact-analysis-in-aws-context) · **Published**: 2026-12-23

## Overview

Data lineage shows how data moves between tables, jobs, and models. Without it, teams that use the data often learn about upstream changes only after something breaks. When a source team wants to rename a column or drop a table, it isn't clear which jobs and models read it.

Without lineage records, three tasks become expensive: impact analysis (checking what depends on a column before it changes), root-cause investigation (finding which upstream change made a retrained model worse), and audit readiness (showing which datasets trained the production model). Teams usually answer these by reading job definitions and scripts — a slow, error-prone process.

AWS Glue Data Catalog Lineage addresses this: new data lineage capabilities providing automatic capture from multiple sources, visualization on the catalog console, integration with AWS Context for AI agent queries, and SQL-queryable export to Amazon S3 Tables.

## Capability overview

### Automatic lineage capture

The system captures lineage from multiple sources:

**Built-in capture sources**:
- Amazon EMR (release emr-spark-8.2.0 and later)
- AWS Glue extract, transform, and load (ETL) jobs (6.1 and later)
- Crawlers
- OpenLineage events from your own producers

**Cross-platform collection**:
- Snowflake and Databricks Unity Catalog via AWS Glue crawlers
- Data tracing across those platforms and AWS in one graph

**Model lineage**:
- Capture from Amazon SageMaker AI models
- Tracing a model back to its training datasets

### Access and analysis methods

The system provides multiple consumption paths:

**Console visualization**:
- Lineage visualization directly on the AWS Glue Data Catalog console

**AWS Context integration**:
- People and AI agents explore lineage with table and column metadata
- Natural language questions: what feeds a table, what breaks if a column changes

**SQL export**:
- Export lineage to Amazon S3 Tables as the lineage system table
- Query with SQL from any Apache Iceberg-compatible engine: Amazon Athena, Amazon Redshift, or Apache Spark

## Practical workflows

### Model regression investigation

The article demonstrates model-focused workflows:

**SageMaker training job lineage**:
- How Amazon SageMaker AI training jobs capture lineage

**Root-cause analysis**:
- Find and trace the cause of the model regression
- Identify upstream changes affecting model quality

**End-to-end visibility**:
- See the model's end-to-end lineage on the console

### Column-level tracing

The system supports column-level analysis:

**Feature lineage**:
- Find which source column feeds a feature
- Column-to-feature tracing

**Agent-assisted analysis**:
- Ask an AI agent what feeds a table or what breaks if a column changes
- Natural language lineage queries

### SQL-based lineage

The export enables custom analysis:

**S3 Tables export**:
- Lineage as the lineage system table
- Iceberg-compatible querying

**Cross-engine SQL**:
- Query from Amazon Athena, Amazon Redshift, or Apache Spark

## Implications

### For data governance

The work establishes lineage infrastructure:

**Three expensive tasks addressed**:
- Impact analysis before changes
- Root-cause investigation for regressions
- Audit readiness for compliance

**Trust and safe change**:
- "Knowing where your data comes from and what depends on it is essential for trust, compliance, and safe change"

### For AI agent data understanding

The AWS Context integration enables:

**Agent lineage queries**:
- Natural language lineage exploration
- Impact questions answered by agents
- Lineage as agent context

## Conclusion

AWS Glue Data Catalog Lineage addresses the fundamental gap in data governance: without lineage, teams discover upstream changes only after something breaks, and the three essential tasks — impact analysis, root-cause investigation, and audit readiness — become slow, manual processes.

The comprehensive capture strategy — from EMR and Glue ETL to OpenLineage events, cross-platform crawlers for Snowflake and Databricks, and SageMaker model lineage — ensures broad coverage across the modern data stack. The extension to trained models, tracing back to training datasets, addresses the unique governance needs of ML systems.

The three consumption paths — console visualization, AWS Context natural language queries, and SQL export to S3 Tables — serve different audiences: operators, AI agents and their users, and data engineers. This multi-modal access makes lineage practical for the full ecosystem.

As data systems grow more complex and AI agents increasingly interact with enterprise data, lineage becomes essential infrastructure. This announcement integrates lineage deeply into the AWS data catalog ecosystem, from capture through analysis to agent-accessible context.

---

*This article is based on the original publication from the AWS Big Data Blog and provides an overview of AWS Glue Data Catalog Lineage.*