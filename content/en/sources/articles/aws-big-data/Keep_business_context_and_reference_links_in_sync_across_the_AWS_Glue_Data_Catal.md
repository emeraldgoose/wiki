---
title: "Keep business context and reference links in sync across the AWS Glue Data Catalog and Atlan"
description: "AWS Glue Data Catalog now integrates with Atlan to maintain consistent business context and reference links across data governance platforms"
tags: [source, aws, big-data, governance, metadata, data-catalog, atlan, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/keep-business-context-and-reference-links-in-sync-across-the-aws-glue-data-catalog-and-atlan"
blog: aws-big-data
published_date: "2026-12-26"
---

# Keep business context and reference links in sync across the AWS Glue Data Catalog and Atlan

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/keep-business-context-and-reference-links-in-sync-across-the-aws-glue-data-catalog-and-atlan) · **Published**: 2026-12-23

## Overview

Automated systems are only as effective as the context that powers them. To answer fundamental business questions like "What was net revenue last quarter?", a system needs far more than just table and column names—it requires understanding which column contains financial revenue data, what time zone order dates use, and which data elements are confidential. This critical business knowledge typically resides with the people who know the data best: data stewards, business analysts, and domain experts.

The AWS Glue Data Catalog's business context feature, now generally available, bridges this gap by placing essential business knowledge directly alongside technical metadata. Data stewards can now add business glossaries and terminology, attach detailed descriptions and metadata forms to tables and columns, and create reference links that connect data assets to guidance documents. This integration with Atlan creates a unified governance experience where business context flows seamlessly between AWS's native data catalog and Atlan's collaborative data intelligence platform.

## Key points

- **Unified business glossary**: Stewards can define business terms once and have them consistently applied across both AWS Glue Data Catalog and Atlan platforms
- **Bidirectional synchronization**: Changes made in either platform automatically sync to the other, ensuring consistency without manual reconciliation
- **Reference links for AI guidance**: Reference links point to guidance files (such as markdown files in Amazon S3) that instruct AI agents on how to work with specific tables
- **Semantic search enhancement**: Business context enriches metadata, enabling more intelligent search and discovery across the data ecosystem
- **Collaborative governance**: Data stewards can work in their preferred environment while maintaining a single source of truth for business definitions

## Technical integration

The integration between AWS Glue Data Catalog and Atlan represents a significant advancement in data governance:

### AWS Glue Data Catalog enhancements

The business context feature transforms the Data Catalog from a purely technical metadata repository into a comprehensive business intelligence hub:

- **Business glossary integration**: Organizations can define standardized business terms and their meanings, ensuring consistent terminology across the enterprise
- **Rich metadata forms**: Customizable forms allow stewards to capture specific business attributes, data quality rules, and usage guidelines
- **Reference link management**: Direct links to external guidance documents, data dictionaries, and documentation repositories
- **Column-level annotations**: Detailed descriptions at the column level explain business meaning, data sources, and transformation rules

### Atlan integration capabilities

Atlan brings collaborative data intelligence to the AWS ecosystem:

- **Real-time synchronization**: Any changes to business context in either platform immediately propagate to the other
- **Semantic search**: Business-enriched metadata enables more intelligent search capabilities that understand business context
- **AI agent guidance**: Reference links provide explicit instructions for AI systems on how to interpret and use data
- **Collaborative workflows**: Teams can work together on data governance tasks regardless of which platform they prefer

## Implementation workflow

The integration follows a straightforward implementation process:

### Step 1: Add business context in the Data Catalog

Data stewards begin by enriching the AWS Glue Data Catalog with business context:

1. **Define business glossary terms**: Create standardized definitions for key business metrics and concepts
2. **Attach metadata forms**: Add structured metadata that captures business rules, data quality requirements, and usage guidelines
3. **Create reference links**: Link to external documentation, data dictionaries, and guidance files stored in Amazon S3
4. **Add descriptions**: Provide clear, business-focused descriptions of tables and columns

### Step 2: Configure Atlan integration

Setting up the connection between platforms:

1. **Grant Atlan access**: Configure appropriate permissions for Atlan to access the AWS Glue Data Catalog
2. **Install and configure the connector**: Set up the Atlan connector for AWS Glue
3. **Test connectivity**: Verify that the integration is working correctly

### Step 3: Review imported context in Atlan

After integration, teams can review the imported business context:

1. **Verify data accuracy**: Ensure that business definitions and metadata have been correctly imported
2. **Validate reference links**: Confirm that links to external documentation are functioning properly
3. **Assess usability**: Evaluate how well the business context supports data discovery and usage

### Step 4: Test bidirectional synchronization

The integration's key strength is its bidirectional nature:

1. **Make changes in Atlan**: Modify business definitions, add new terms, or update descriptions in Atlan
2. **Verify Data Catalog updates**: Confirm that changes automatically appear in the AWS Glue Data Catalog
3. **Make changes in Data Catalog**: Update metadata or add new business context in the Data Catalog
4. **Verify Atlan updates**: Confirm that changes propagate back to Atlan

## Business benefits

### Single source of truth

The integration eliminates the problem of inconsistent business definitions:

- **One definition everywhere**: A steward defines "Net Revenue" once in the Data Catalog, and this definition can be linked to multiple related assets
- **Consistent terminology**: All teams use the same business definitions, reducing confusion and miscommunication
- **Reduced maintenance overhead**: Eliminates the need to maintain parallel documentation systems

### AI-ready data governance

The integration prepares organizations for AI and machine learning initiatives:

- **Guidance that travels with the table**: Reference links tell AI agents which column contains reported revenue and what filters to apply
- **Machine learning context**: Business context helps ML models understand data meaning and relationships
- **Automated data quality**: Business rules embedded in metadata can automatically validate data quality

### Enhanced data discoverability

Business context dramatically improves data discovery capabilities:

- **Semantic search**: Users can search for data using business terminology rather than technical names
- **Contextual recommendations**: The system can recommend related data based on business relationships
- **Usage insights**: Understanding how data is used across the organization helps identify opportunities for optimization

## Use cases

### Financial governance

Finance teams can maintain consistent definitions of financial metrics:

- **Revenue recognition**: Standard definitions for different types of revenue across the organization
- **Cost allocation**: Consistent methods for allocating costs to business units or products
- **Compliance support**: Business context that supports regulatory reporting requirements

### Data quality management

Business context enables more effective data quality management:

- **Validation rules**: Business rules embedded in metadata can automatically validate data quality
- **Anomaly detection**: Understanding normal business patterns helps identify data anomalies
- **Data lineage**: Business context enriches data lineage information, showing how data flows through business processes

### AI and analytics enablement

The integration supports advanced analytics and AI initiatives:

- **Training data preparation**: Business context helps identify appropriate training data for ML models
- **Model interpretability**: Business definitions help explain model predictions to stakeholders
- **Analytics governance**: Ensures that analytics results are based on consistent business definitions

## Best practices

### Governance strategy

Organizations should develop a comprehensive governance strategy:

1. **Define business domains**: Identify key business areas and their data requirements
2. **Establish stewardship roles**: Clearly define responsibilities for maintaining business context
3. **Develop standards**: Create standards for business terminology and metadata quality
4. **Implement review processes**: Establish regular review cycles for business context updates

### Technical implementation

Technical teams should follow these implementation guidelines:

1. **Start small**: Begin with a pilot program focusing on critical business domains
2. **Automate where possible**: Use automation tools to streamline context maintenance
3. **Monitor performance**: Regularly assess the performance of the integration and user adoption
4. **Scale gradually**: Expand coverage as confidence in the process grows

### Change management

Successful implementation requires effective change management:

1. **Stakeholder engagement**: Involve business stakeholders early and often
2. **Training programs**: Provide comprehensive training for data stewards and users
3. **Communication plans**: Keep stakeholders informed about progress and benefits
4. **Feedback mechanisms**: Establish channels for continuous improvement

## Future directions

The integration between AWS Glue Data Catalog and Atlan represents an evolving ecosystem:

### Enhanced AI integration

Future releases will likely include deeper AI integration:

- **Automated context generation**: AI-powered tools that can suggest business context based on data patterns
- **Natural language processing**: Systems that understand business queries and map them to appropriate data
- **Predictive governance**: AI that can predict potential governance issues before they arise

### Expanded platform support

The integration may expand to support additional platforms:

- **Multi-cloud support**: Extend integration to other cloud providers' data catalogs
- **On-premises connectivity**: Support for hybrid environments with on-premises data systems
- **Third-party tools**: Integration with additional data governance and analytics tools

### Advanced analytics capabilities

Future enhancements will likely include more sophisticated analytics:

- **Predictive analytics**: Business context enriched with predictive insights
- **Real-time governance**: Continuous monitoring and updating of business context
- **Advanced search**: More sophisticated semantic search capabilities

## Conclusion

The integration between AWS Glue Data Catalog and Atlan represents a significant advancement in data governance. By maintaining consistent business context and reference links across platforms, organizations can achieve a single source of truth for their data definitions while enabling more effective AI and analytics initiatives.

This integration addresses a fundamental challenge in data management: ensuring that automated systems have the business context they need to be truly valuable. By placing business knowledge directly alongside technical metadata and enabling bidirectional synchronization, organizations can create data governance programs that are both comprehensive and practical.

As organizations continue to invest in data-driven initiatives, the ability to maintain consistent business context across platforms will become increasingly critical. The AWS Glue Data Catalog and Atlan integration provides a solid foundation for this essential capability, helping organizations unlock the full value of their data assets.

---

*This article is based on the original publication from AWS Big Data Blog and provides a comprehensive overview of the AWS Glue Data Catalog and Atlan integration for business context management.*