---
title: "AI for investment research, built on your own data"
description: "How Databricks' Genie for Financial Services uses proprietary firm data to power investment research intelligence and outperform consensus estimates"
tags: [source, databricks, ai, finance, investment-research, en]
locale: en
source_url: "https://www.databricks.com/blog/ai-investment-research-built-your-own-data"
blog: databricks
published_date: "2026-12-21"
---

# AI for investment research, built on your own data

**Source**: [databricks](https://www.databricks.com/blog/ai-investment-research-built-your-own-data) · **Published**: 2026-12-17

## Overview

Investment research faces a critical challenge: while AI models and market data are widely available, true competitive advantage comes from proprietary firm-specific data. When earnings reports are released, research teams need immediate insights into which holdings deviate most significantly from their internal estimates versus consensus data. Traditional approaches require manual consolidation across multiple systems, taking days to produce actionable intelligence. Databricks addresses this gap with Genie for Financial Services, featuring Investment Research Intelligence that transforms a firm's unique data assets—house estimates, analyst ratings, and research history—into actionable insights. Unlike generic AI solutions that rely solely on market-wide data, Genie operates on a firm's proprietary information, revealing patterns that external competitors cannot access.

## Key points and findings

- **Proprietary data advantage**: Investment Research Intelligence serves as the Genie Context Engine for asset managers, built on a pre-configured research ontology that integrates with the firm's Unity Catalog, enabling analysis of unique internal datasets that competitors cannot access.

- **Performance analytics**: Heads of Research, CIOs, and Portfolio Managers can identify which analysts consistently beat consensus estimates, detect stale coverage areas, and determine whether best research ideas actually translate into portfolio performance, all using the firm's historical data.

- **Data integration**: The system seamlessly incorporates licensed market data from major financial partners including FactSet, LSEG, S&P Global Market Intelligence, and Moody's, while maintaining full traceability to original sources through Unity Catalog governance.

- **Critical research questions**: The platform answers essential investment research questions such as identifying holdings where internal estimates diverge most significantly from consensus, analyzing whether positions with differing house views outperformed consensus-aligned positions, and assessing the accuracy of 12-month price targets issued two years prior by individual analysts.

- **Validation and deployment**: Solutions are rigorously tested on the firm's actual data before production deployment, ensuring reliability and accuracy while running directly within the firm's existing data infrastructure alongside already-licensed partner data.

## Implementation details

Genie for Financial Services operates on the principle that most AI solutions focus on market-wide data, while Genie leverages the firm's unique proprietary information. The Investment Research Intelligence component provides specific capabilities for capital markets firms, including governed metrics built for research accuracy, coverage analysis, and fund performance optimization. The implementation follows a phased approach: first establishing the research ontology within Unity Catalog, then integrating relevant proprietary and licensed data sources, followed by development of specific analytical workflows, and finally comprehensive testing on historical data before full deployment. This ensures that the system delivers measurable return on AI investment rather than simply serving as a question-answering interface, by transforming the firm's accumulated research knowledge into actionable intelligence that drives better investment decisions and portfolio performance.