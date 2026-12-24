---
title: "TPC-H workloads run 3.4 times faster on Amazon EMR 8.2 than Apache Spark"
description: "Amazon EMR 8.2.0 delivers 3.4x performance improvement and 5x cost reduction compared to open source Apache Spark on TPC-H workloads"
tags: [source, aws, big-data, emr, spark, performance, benchmark, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/tpc-h-workloads-run-3-4-times-faster-on-amazon-emr-8-2-than-apache-spark"
blog: aws-big-data
published_date: "2026-12-24"
---

# TPC-H workloads run 3.4 times faster on Amazon EMR 8.2 than Apache Spark

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/tpc-h-workloads-run-3-4-times-faster-on-amazon-emr-8-2-than-apache-spark) · **Published**: 2026-12-15

## Overview

Amazon EMR 8.2.0 delivers significant performance improvements and cost reductions for Apache Spark workloads. On a 3 TB benchmark derived from TPC-H, Amazon EMR 8.2.0 runs Apache Spark 4.1.3 workloads 3.4 times faster than open source Apache Spark 4.1.3, while reducing costs by one-fifth. Additionally, Amazon EMR 8.2.0 demonstrates 1.28 times better performance compared to Amazon EMR 8.1.0 on the same benchmark. These performance gains come from the latest AWS runtime for Apache Spark in Amazon EMR 8.2.0 (release label emr-spark-8.2.0), which includes Apache Spark 4.1.3 with full API compatibility. This means existing Spark 4.1 applications can run on Amazon EMR 8.2.0 without requiring any code changes, making it an easy upgrade path for better performance and cost efficiency.

## Key points

- **Performance improvement**: Amazon EMR 8.2.0 is 3.4x faster than open source Apache Spark 4.1.3 on TPC-H workloads
- **Cost reduction**: Achieves 5x cost reduction compared to open source Apache Spark
- **Version comparison**: 1.28x faster than Amazon EMR 8.1.0 on the same TPC-H benchmark
- **Full compatibility**: Complete API compatibility with open source Apache Spark 4.1.3
- **No code changes**: Existing Spark 4.1 applications run without modifications
- **Multiple deployment options**: Available on Amazon EC2, Amazon EKS, and Amazon EMR Serverless

## Technical details

### Cost structure analysis

The cost optimization comes from several factors:

- **EC2 instance costs**: Number of instances × r8gd.4xlarge hourly rate ($1.17568) × job runtime
- **EBS storage costs**: Number of instances × EBS per GB-hour rate ($0.000137) × root volume size × runtime
- **EMR premium**: Number of instances × r8gd.4xlarge EMR hourly rate ($0.29392) × runtime

### Performance benchmark methodology

The benchmark used a 3 TB dataset derived from TPC-H, which is a standard industry benchmark for database and data warehousing systems. The testing compared:

1. Amazon EMR 8.2.0 with Apache Spark 4.1.3
2. Open source Apache Spark 4.1.3
3. Amazon EMR 8.1.0 with Apache Spark 4.1.3

All tests used identical workloads and configurations to ensure fair comparison.

### Deployment flexibility

Amazon EMR 8.2.0's optimized runtime is available across multiple deployment models:

- **Amazon EMR on EC2**: Traditional cluster-based deployment
- **Amazon EMR on EKS**: Kubernetes-based deployment for containerized environments  
- **Amazon EMR Serverless**: Serverless deployment for variable workloads

This flexibility allows organizations to choose the deployment model that best fits their specific needs while still benefiting from the performance improvements.

## Implementation guidance

For organizations looking to upgrade to Amazon EMR 8.2.0:

1. **Assessment**: Test your existing Spark 4.1 applications on EMR 8.2.0
2. **Configuration**: Use the emr-spark-8.2.0 release label
3. **Validation**: Run your workloads to verify performance improvements
4. **Migration**: Gradually migrate workloads from older EMR versions

The full benchmark results and detailed methodology are available in the original AWS Big Data blog post.