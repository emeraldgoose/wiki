---
title: "Amazon S3 Tables with dbt: Iceberg-based data transformations using AWS Glue"
description: "Running SQL-based data transformations on Amazon S3 Tables with dbt and the dbt-glue adapter"
tags: [source, aws-big-data, data-engineering, aws, dbt, apache-iceberg, lakehouse, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon S3 Tables with dbt: Iceberg-based data transformations using AWS Glue

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue) · **Published**: 2026-11-19

## Overview

Amazon S3 Tables, a capability of Amazon Simple Storage Service (Amazon S3), deliver a cloud object store with built-in Apache Iceberg support and streamline storing tabular data at scale. When you integrate them with dbt and AWS Glue, you can run SQL-based data transformations with the reliability and performance of a modern lakehouse, bringing software engineering best practices to the data space.

This post demonstrates how to configure and implement dbt transformations using Amazon S3 Tables with the dbt-glue adapter. Starting with version 1.12.4, the dbt-glue adapter adds incremental merge support for S3 Tables, which the patterns in this post build on. The article covers the specific configuration requirements for the dbt-glue adapter and practical implementation patterns built on S3 Tables.

## Prerequisites

The setup requires several components:

- An AWS Identity and Access Management (IAM) role that dbt-glue assumes to run the AWS Glue interactive session, with permissions for AWS Glue, the AWS Glue Data Catalog, Amazon S3, and Amazon S3 Tables
- dbt-glue 1.12.4 or later (required for S3 Tables incremental models)
- Python 3.10, 3.11, or 3.12 (see the Python compatibility matrix for supported versions per dbt-core version)
- AWS Command Line Interface (AWS CLI) version 2.x

## Setup Walkthrough

The implementation walks through:

1. **Integrate Amazon S3 table buckets with AWS analytics services**: Connect S3 Tables to the AWS analytics stack so dbt and Glue can access the table buckets
2. **Create S3 Tables namespace and AWS Glue databases**: Establish the namespace structure that organizes tables and maps to Glue databases
3. **Install dbt, the dbt CLI, and the dbt adapter**: Set up the dbt-glue adapter (project name in the walkthrough: dbt_glue_s3_tables)
4. **Configure the dbt-glue adapter**: Point dbt at the S3 Tables catalog through Glue

## Incremental Merge and Append on Iceberg Tables

A core pattern demonstrated is incremental materialization on Iceberg tables:

- **Incremental merge**: dbt-glue 1.12.4+ supports merge-based incremental models on S3 Tables, applying only changed rows instead of full table rebuilds
- **Append mode**: For workloads where rows are only added, append-based incremental models avoid merge overhead

These patterns bring dbt's software engineering best practices — version control, testing, documentation, and modular SQL — to data stored in S3 Tables.

## Why This Matters

Combining S3 Tables with dbt and Glue gives teams a lakehouse workflow with:

- **Tabular data at scale** on a cloud object store with built-in Iceberg support
- **SQL-based transformations** managed as code with dbt
- **Serverless execution** through AWS Glue interactive sessions
- **Incremental efficiency** through Iceberg merge and append strategies

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue](https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue)