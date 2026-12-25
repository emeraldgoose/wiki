---
title: "Inside the Amazon OpenSearch Service optimized engine"
description: "Amazon OpenSearch Service optimized engine combines columnar analytics with full-text search in a unified architecture"
tags: [source, aws, big-data, opensearch, analytics, search, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/inside-the-amazon-opensearch-service-optimized-engine"
blog: aws-big-data
published_date: "2026-12-26"
---

# Inside the Amazon OpenSearch Service optimized engine

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/inside-the-amazon-opensearch-service-optimized-engine) · **Published**: 2026-12-17

## Overview

In July 2026, Amazon OpenSearch Service introduced the optimized engine, a revolutionary approach to storing and querying log data that combines the best of both worlds: columnar analytics and full-text search in a single, unified architecture. This new columnar engine runs sophisticated filters and aggregations over large time ranges while maintaining full compatibility with the existing console, security, and networking infrastructure that users rely on today.

The optimized engine addresses a fundamental challenge in log data management: as log volumes continue to grow year over year, organizations face a difficult trade-off between retaining less data or adding capacity to keep it. Traditional general-purpose OpenSearch engines prioritize full-text search by default, indexing every field and running queries one row at a time while storing raw JSON in a document store. While this approach excels at finding individual events quickly, it becomes increasingly expensive and inefficient for analytical workloads that require counting and grouping events across large datasets.

## Key points

- **Dual storage architecture**: The optimized engine maintains log data in two complementary stores—a Parquet file for analytical queries and a Lucene index for full-text search—allowing efficient access patterns for different query types
- **Unified query capabilities**: Users ingest data using the same Bulk API they're familiar with, but can now run full-text searches while simultaneously combining search predicates with analytical aggregations in the same query
- **Columnar analytics foundation**: The engine is designed specifically for columnar analytics without sacrificing OpenSearch's core search functionality, enabling efficient processing of large-scale log data
- **Performance optimization**: Through intelligent data organization and query processing, the engine significantly reduces computational overhead for analytical workloads while maintaining search performance

## Technical architecture

The optimized engine represents a sophisticated multi-layered architecture:

1. **API layer**: Maintains full compatibility with existing OpenSearch APIs, ensuring no disruption to current applications and tools
2. **Query planning and batch ingestion**: Handles query optimization and coordinates efficient data ingestion processes
3. **Distributed execution and stage exchange**: Manages distributed query execution and data movement between processing stages
4. **Composite engine**: Coordinates the interaction between different execution engines and optimizes query flow
5. **Execution engines**: Utilizes both Lucene (for full-text search) and DataFusion (for columnar analytics) as specialized executors

## Indexing process

The indexing process represents a significant evolution from traditional OpenSearch indexing:

- **Columnar organization**: Data is organized in columnar format optimized for analytical queries while maintaining searchable indexes
- **Dual storage**: Each log entry is stored in both Parquet format (for analytical access) and Lucene format (for full-text search)
- **Efficient compression**: Columnar storage enables advanced compression techniques that reduce storage requirements while maintaining fast access
- **Index optimization**: The engine maintains separate optimized indexes for different access patterns, ensuring both search and analytical performance

## Query execution

Query execution in the optimized engine leverages the dual-store architecture:

- **Single-pass processing**: When queries combine both search predicates and analytical aggregations, the engine can process the data in a single pass rather than multiple separate operations
- **Predicate pushdown**: Search conditions are applied early in the processing pipeline to minimize the amount of data that needs to be analyzed
- **Aggregation optimization**: Columnar storage enables highly efficient aggregation operations that can process large datasets quickly
- **Result combination**: Results from both the Lucene and DataFusion executors are combined seamlessly to provide comprehensive query responses

## Performance benefits

The optimized engine delivers significant performance improvements for analytical workloads:

- **Reduced computational overhead**: Columnar processing requires fewer CPU cycles for analytical operations compared to row-based processing
- **Improved storage efficiency**: Advanced compression and columnar organization reduce storage requirements while maintaining access performance
- **Faster aggregations**: Native columnar support enables highly optimized aggregation operations that can process millions of records per second
- **Scalability**: The architecture scales efficiently with growing data volumes, maintaining consistent performance as datasets expand

## Use cases

The optimized engine excels in scenarios that require both search and analytical capabilities:

- **Log analysis**: Security operations teams can quickly search for specific events while analyzing trends across large log datasets
- **Monitoring and observability**: Operations teams can monitor system performance while investigating specific incidents
- **Business intelligence**: Analysts can search for specific business events while analyzing broader trends and patterns
- **Cost optimization**: Organizations can retain more historical data for analysis without proportionally increasing infrastructure costs

## Implementation considerations

Organizations considering the optimized engine should evaluate:

- **Data access patterns**: Workloads that frequently combine search with analytical operations benefit most from the dual-store architecture
- **Storage requirements**: While columnar storage reduces space needs, the dual-store approach requires additional storage capacity compared to traditional indexing
- **Query complexity**: The engine shines for complex queries that combine multiple predicates with aggregations, while simple searches may see less dramatic improvements
- **Migration strategy**: Organizations can adopt the optimized engine incrementally, starting with new domains or specific workloads before broader deployment

## Future directions

The optimized engine represents Amazon's ongoing commitment to advancing search and analytics capabilities:

- **Enhanced analytics**: Future iterations will likely include more sophisticated analytical functions and optimizations
- **Machine learning integration**: Potential for native ML model integration directly within the engine for advanced pattern detection
- **Cross-domain optimization**: Extensions to support additional data types and analytical workloads beyond log data
- **Performance tuning**: Continuous optimization based on real-world usage patterns and emerging requirements

The Amazon OpenSearch Service optimized engine demonstrates how modern data management systems can effectively balance the competing demands of search performance and analytical efficiency, providing organizations with a powerful tool to extract maximum value from their log data investments.

---

*This article is based on the original publication from AWS Big Data Blog and provides a comprehensive overview of the Amazon OpenSearch Service optimized engine architecture and capabilities.*