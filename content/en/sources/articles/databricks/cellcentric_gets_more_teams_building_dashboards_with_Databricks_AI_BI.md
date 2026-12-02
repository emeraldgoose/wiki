---
title: "cellcentric gets more teams building dashboards with Databricks AI/BI"
description: "cellcentric moved its Tableau reporting to Databricks AI/BI, enabling engineering and business teams to better self-serve analytics needs with Genie Code reducing migration work by more than 90%."
tags: [source, databricks, ai-bi, business-intelligence, data-analytics, en]
locale: en
source_url: "https://www.databricks.com/blog/cellcentric-gets-more-teams-building-dashboards-databricks-aibi"
blog: databricks
published_date: 2026-12-02
---

# cellcentric gets more teams building dashboards with Databricks AI/BI

**Original**: [databricks](https://www.databricks.com/blog/cellcentric-gets-more-teams-building-dashboards-databricks-aibi) · **Published**: 2026-12-01

## Overview

cellcentric develops, manufactures and sells hydrogen fuel cell systems for heavy-duty, long-haul trucks. Founded in 2021 as a joint venture of Daimler Truck and Volvo Group, the company employs more than 560 people and draws on more than 30 years of fuel cell research. Its engineering teams work with manufacturing records, laboratory results, test telemetry and field data, often combining several sources to answer a question.

cellcentric already used Databricks for its data foundation and governance, but reporting remained in Tableau. Only a small share of creators actively published dashboards, despite significant spending on licenses. Performance also fell short of expectations.

## Migration to Databricks AI/BI

The central data and AI team wanted colleagues across engineering and business units to create and adapt their own visualizations. That supported cellcentric's Data Mesh approach, which encourages teams to work with their own data. Improvements to AI/BI visualizations and the ease of getting started with Genie helped the team choose Databricks for reporting. The team also saw AI/BI Dashboards as a better fit for future use by AI agents.

### Genie Code Efficiency

Data analyst Mariella Rüttenauer used Genie Code's /importBI tool to migrate cellcentric's Tableau dashboards. Much of the migration ran in the background while she worked on other tasks.

"I was surprised how good it works, to be honest," says Rüttenauer.

cellcentric estimates that the tool reduced hands-on migration work by more than 90% compared with rebuilding the same dashboards manually in Databricks. The team completed the migration using AI/BI Dashboards and rebuilt a specialized dashboard as a Databricks App. With less time spent recreating reports, the data team could spend more time helping colleagues use the tools.

## Results and Impact

### Adoption and Usage
- **Before (Tableau)**: Limited dashboard creation and usage
- **After (Databricks)**: Significant increase in dashboard creation across engineering and business units
- **New users**: Joining at more than twice the previous rate, even though Tableau remains available

### Business Benefits
- **Self-service analytics**: Teams can now create and adapt their own visualizations
- **Data Mesh support**: Encourages teams to work with their own data while maintaining governance
- **Future-ready**: Better positioned for AI agent-based dashboard creation and interaction

## Getting Started with Genie Code

If you are planning a move from Tableau or Power BI, you can learn how to import your reports into Databricks AI/BI with Genie Code by reading the product documentation.

## Key Features and Capabilities

### Databricks AI/BI Overview
Databricks AI/BI combines interactive dashboards with natural-language data exploration through Genie. Teams can build visualizations, share reports and ask follow-up questions about their data within Databricks.

### Migration Capabilities
- **Genie Code /importBI tool**: Imports supported Tableau and Power BI files to create AI/BI Dashboards and metric views
- **Business logic preservation**: Generated calculations and visualizations represent underlying business logic
- **Review and refinement**: Authors can review generated content against original reports and refine with Genie Code

### Natural Language Dashboard Creation
With Genie Code, you can:
- Describe the dashboard you want
- Ask it to add charts, configure filters, or change the layout
- Find relevant tables and prepare datasets using only data and operations your permissions allow

### Interactive Data Exploration
- **Ask Genie**: Viewers can ask questions about dashboard data without writing SQL
- **Follow-up questions**: Select a chart and ask questions about the data it represents
- **Individual permissions**: Each viewer's Unity Catalog access rules apply to results they can see

### Access Control
Authors control:
- Who can access a dashboard
- Whether queries use the publisher's data permissions or each viewer's own permissions
- Individual data permissions including row filters and column masks

## Implementation Process

cellcentric's migration involved several key steps:

1. **Assessment**: Evaluate existing Tableau dashboards and identify migration candidates
2. **Planning**: Determine the migration scope and timeline
3. **Execution**: Use Genie Code to import and transform dashboards
4. **Optimization**: Refine generated dashboards and create specialized applications
5. **Training**: Enable business users through the Data Hub assistant
6. **Governance**: Ensure proper access controls and data governance

### Data Hub Integration
cellcentric enabled business users to create AI/BI Dashboards through its Data Hub:
- Assistant drafts dashboards from governed data products
- Uses Databricks' and cellcentric's dashboard skills
- Users refine and publish dashboards in Databricks

## Success Metrics

### Quantitative Results
- **90% reduction**: In manual migration work compared to manual rebuilding
- **2x increase**: In new user adoption rate
- **Improved performance**: Better dashboard performance compared to Tableau

### Qualitative Benefits
- **User satisfaction**: "Most new users had never visualized data before" - high satisfaction with ease of use
- **Team empowerment**: Engineering and business teams can now self-serve analytics needs
- **Future readiness**: Platform positioned for AI agent integration

## Use Case Examples

One team used dashboards to plot process curves against specification limits. The charts helped the team examine brief exceedances and determine that they were not critical. It then refined the specification to more accurately reflect actual process behavior.

This demonstrates how the platform enables:
- **Real-time monitoring**: Immediate visibility into process performance
- **Root cause analysis**: Quick identification of issues and their significance
- **Continuous improvement**: Data-driven refinement of specifications and processes

## Future Directions

cellcentric views AI/BI Dashboards as a foundation for future agent-based business intelligence:
- **AI agents**: Expect AI agents to build and interact with dashboards
- **Automated analysis**: Agents will perform independent analysis tasks
- **Predictive insights**: AI-powered predictive analytics and insight generation

The migration represents not just a tool replacement but a transformation of the organization's data culture, enabling more efficient data utilization and laying the groundwork for future AI-driven analytics.