---
title: "When history fails you, borrow from geography"
description: "Airbnb's innovative approach to forecasting during unprecedented market disruptions by leveraging geographical patterns as temporal proxies when historical data becomes unreliable."
tags: [source, airbnb, forecasting, data-science, geography, en]
locale: en
source_url: "https://airbnb.tech/data/when-history-fails-you-borrow-from-geography"
blog: airbnb
published_date: "2026-12-02"
---

# When history fails you, borrow from geography

**Source**: [airbnb](https://airbnb.tech/data/when-history-fails-you-borrow-from-geography) · **Published**: 2026-06-03

## Overview

Traditional forecasting systems operate on a fundamental assumption: the future will resemble the past. These systems train on historical data, validate on holdout periods, and trust that past patterns will at least roughly indicate future performance. However, when this assumption breaks down, models don't gracefully degrade—they fail confidently, producing precise, well-calibrated intervals around completely wrong answers. The COVID-19 pandemic provided a stark illustration of this limitation, but the more complex forecasting challenge emerged in the recovery period that followed the initial shutdown.

## Key points and findings

- **Multi-phase recovery complexity**: The period from late 2020 through 2022 was not a single coherent market regime but rather a sequence of overlapping, asynchronous changes including vaccine rollouts that reached different markets at different times and border reopenings that varied globally
- **Non-uniform demand recovery**: Demand rebounded unevenly across different geographical regions in ways that had no historical precedent and no single governing pattern, creating significant forecasting challenges
- **Geographical time machine concept**: Using geographical patterns as temporal proxies to predict future market behavior when historical data becomes unreliable due to unprecedented disruptions
- **Proactive forecasting strategy**: Instead of waiting for each affected market to accumulate its own post-shock data and retrain locally, the team leveraged geographical relationships to make more timely predictions
- **Data structure enablers**: Airbnb's unique data architecture facilitated this geographical approach by allowing cross-market comparisons and pattern recognition across different regions at various stages of recovery

## Methodological innovation

The forecasting team at Airbnb developed groundbreaking methodologies to handle the unprecedented nature of the COVID-19 recovery. Traditional approaches that rely solely on historical time series data proved inadequate when market dynamics changed fundamentally and irreversibly.

The key insight was recognizing that geographical markets can serve as temporal proxies. Markets at different stages of recovery can provide insights into what other markets might experience in the future. This geographical time machine concept allows forecasters to:

- Use early-recovering markets as leading indicators for later-recovering ones
- Identify patterns in geographical demand recovery that inform predictions for specific regions
- Make more accurate forecasts even when historical data is compromised by unprecedented events
- Develop more resilient forecasting systems that can adapt to structural changes rather than assuming temporary deviations

## Practical implementation

This approach required significant changes to Airbnb's forecasting infrastructure and methodology. The team had to develop new data structures that could capture and analyze geographical relationships while maintaining the temporal dimension of forecasting.

The implementation involved creating sophisticated analytical frameworks that could:
- Compare market recovery patterns across different geographical regions
- Identify leading and lagging indicators in the recovery process
- Develop models that could incorporate geographical relationships as predictive features
- Create real-time monitoring systems that could detect emerging patterns in different markets

## Impact and future applications

The geographical forecasting approach proved highly effective during the COVID-19 recovery period and has since been integrated into Airbnb's ongoing forecasting capabilities. This methodology represents a significant advancement in forecasting science, particularly for businesses operating in global markets with interconnected regional dynamics.

The approach has broader applications beyond pandemic response, making it valuable for handling various types of market disruptions, economic shocks, and unprecedented events that compromise traditional forecasting approaches. By leveraging geographical relationships as temporal proxies, businesses can develop more resilient and adaptive forecasting systems.