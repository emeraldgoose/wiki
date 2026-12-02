---
title: "Diagnosing serverless job performance: A practitioner's guide to query performance insights"
description: "Databricks introduces Query Performance Insights to automatically identify and optimize problematic queries, making serverless job performance diagnosis significantly more efficient for data practitioners."
tags: [source, databricks, serverless, performance, query-optimization, en]
locale: en
source_url: "https://www.databricks.com/blog/diagnosing-serverless-job-performance-practitioners-guide-query-performance-insights"
blog: databricks
published_date: "2026-12-02"
---

# Diagnosing serverless job performance: A practitioner's guide to query performance insights

**Source**: [databricks](https://www.databricks.com/blog/diagnosing-serverless-job-performance-practitioners-guide-query-performance-insights) · **Published**: 2026-11-30

## Overview

When serverless jobs experience performance slowdowns, data practitioners face the challenging task of identifying the root cause among multiple potential factors. Query metrics, code efficiency, input data layout, and resource allocation each could be the bottleneck, and traditional investigation methods often require significant time investment without guaranteed results.

Databricks has addressed this challenge with the general availability of Query Performance Insights, a powerful tool that automatically flags queries with optimization potential and provides actionable recommendations. This feature is available for any query in your query history, whether it originated from a job or an interactive session, and has been seamlessly integrated into the Jobs UI with significant enhancements.

## Key points and findings

- **General availability and UI integration**: Query Performance Insights is now generally available and directly surfaced in the Jobs UI, providing practitioners with immediate access to performance optimization opportunities
- **Automated query optimization**: The system automatically identifies queries with optimization potential and offers one-click optimization options using Genie Code, significantly reducing manual troubleshooting time
- **Visual performance indicators**: Queries with performance insights are flagged directly in job runs with a distinctive red lightbulb icon, making it easy to identify problematic queries at a glance
- **Comprehensive data volume tracking**: Data volumes are rolled up to both job and task run levels, enabling practitioners to immediately determine if performance issues are simply due to increased data processing volume
- **Prioritized optimization recommendations**: Genie Code helps prioritize insights based on estimated performance improvements, ensuring that optimization efforts focus on the most impactful changes

## Performance investigation framework

The new Query Performance Insights framework provides a systematic approach to diagnosing serverless job performance issues:

**Problem verification**: Use the job's run breakdown to confirm that query execution is the actual bottleneck rather than other factors like resource constraints or network latency.

**Four key troubleshooting scenarios**:
- **Data volume issues**: Excessive data reading that can be optimized through filtering, partitioning, or sampling strategies
- **Inefficient query shape**: Poorly structured queries that can be rewritten for better performance
- **Data spill**: Memory management issues where data spills from memory to disk, causing significant performance degradation
- **Data skew**: Uneven data distribution across partitions leading to some workers being overloaded while others remain underutilized

## Practical implementation features

The Jobs UI integration includes several powerful features that make performance optimization more accessible:

**One-click optimization**: Users can either drill down into specific queries or use the "Optimize" button directly from the job run sidebar, with Genie Code providing intelligent prioritization of optimization opportunities.

**Roll-up analytics**: Data volumes are aggregated at multiple levels, allowing practitioners to quickly identify whether a slowdown is caused by increased data volume rather than query inefficiency.

**Visual diagnostics**: The red lightbulb icon provides immediate visual feedback about which queries have optimization potential, reducing the time needed for initial diagnosis.

## Business impact and operational efficiency

The introduction of Query Performance Insights delivers significant business value:

- **Reduced troubleshooting time**: Automatic identification of problematic queries reduces investigation time from hours to minutes
- **Improved resource utilization**: By optimizing queries, organizations can achieve better performance with the same or fewer resources
- **Proactive performance management**: Teams can identify and address performance issues before they impact business operations
- **Enhanced developer productivity**: Data engineers and analysts can focus on value-added activities rather than manual performance tuning
- **Cost optimization**: More efficient queries reduce computational costs and improve overall infrastructure ROI

This comprehensive performance diagnostics solution represents a significant advancement in making serverless data processing more efficient and manageable for organizations of all sizes.