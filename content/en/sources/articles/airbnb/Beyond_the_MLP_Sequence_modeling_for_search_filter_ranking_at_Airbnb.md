---
title: "Beyond the MLP: Sequence modeling for search filter ranking at Airbnb"
description: "Airbnb's evolution from MLP-based to transformer-based search filter ranking across two model generations"
tags: [source, airbnb, search, ranking, transformer, machine-learning, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/beyond-the-mlp-sequence-modeling-for-search-filter-ranking"
blog: airbnb
published_date: "2026-12-26"
---

# Beyond the MLP: Sequence modeling for search filter ranking at Airbnb

**Source**: [airbnb](https://airbnb.tech/ai-ml/beyond-the-mlp-sequence-modeling-for-search-filter-ranking) · **Published**: 2026-12-15

## Overview

Airbnb offers a diverse inventory of accommodations, experiences, and services. Search filters play an important role in helping guests navigate this variety, refining search results to align with guest needs. Yet, while search filters are designed to facilitate conversions in online marketplaces, their direct impact on driving conversions remains underexplored in the existing literature.

This article shares how Airbnb's filter ranking system evolved across two generations of models: from a conversion-oriented MLP (V1) to SIFT, a Search Intent-to-Filter Transformer (V2) built on sequence modeling of the guest journey. The evolution reflects broader lessons about feature engineering brittleness, temporal blindness in aggregate features, and the value of learned sequence representations.

## Model evolution

### V1: A conversion-oriented MLP

The first generation reframed filter recommendations around bookings:

**Design philosophy**:
- Multi-layer perceptron (MLP) based approach
- Optimized for completed (uncancelled) bookings rather than clicks
- Conversion-oriented recommendation reframing

**V1 limitations**:
- Feature brittleness: Each new filter type or contextual cut (trip length, group size) needed its own, CPU-bound pipeline
- Temporal blindness: Using aggregates discards order
- No numeric filters: Numbers of beds, bedrooms, and bathrooms were unmodeled; treating "2 bedrooms" and "5 bedrooms" as unrelated classes discards their order
- Position weighting: Counting every post-filter booking as an equal positive teaches the model that a guest books, not that the filter helped

### V2: SIFT (Search Intent-to-Filter Transformer)

The second generation introduced sequence modeling:

**Architecture**:
- Multi-task transformer architecture
- Incorporates each guest's search and booking history
- Sequence modeling over the guest journey

**Key improvements over V1**:
- Replaces hand-engineered user features
- Preserves temporal ordering of interactions
- Learns representations instead of manual feature pipelines

## Empirical insights

### Temporal blindness quantified

The aggregate-feature problem is measurable:

**Filter usage instability**:
- Across two disjoint, season-matched years, the most-used filter changed for 60-65% of guests
- On average, just over half (2.65) of their top five filters carried over
- Aggregate features miss this temporal instability

### Feature engineering costs

The MLP era's maintenance burden:

**Pipeline proliferation**:
- Each new filter type required dedicated pipelines
- CPU-bound processing constraints
- Engineering overhead scaling with feature variety

## Beyond filters

The architecture generalizes:

### Hotel intent from one new head

The multi-task design enables extension:

**Multi-task heads**:
- Adding new prediction targets via new heads
- Hotel intent prediction example
- Architecture extensibility

## Related Airbnb work

The article connects to Airbnb's broader ML research:

**Multilingual refusal analysis**:
- "Understood, unaligned, or unrouted? Three failures behind one multilingual refusal rate"
- Related AI system analysis
- Failure mode taxonomy

**Privacy-preserving training**:
- "De-identifying text at scale: how Airbnb protects personal data in AI training"
- Related ML infrastructure
- Privacy considerations in training

## Lessons learned

### Feature engineering vs. sequence modeling

The evolution illustrates broader ML lessons:

**Hand-engineered features**:
- Brittleness under expansion
- Temporal information loss
- Maintenance burden

**Sequence modeling**:
- Learned representations
- Temporal awareness
- Architectural flexibility

### Conversion-oriented recommendation

The booking-centric objective matters:

**Clicks vs. bookings**:
- Clicks don't measure filter value
- Completed bookings as conversion signal
- Objective alignment with business value

## Conclusion

Airbnb's filter ranking evolution from MLP to SIFT illustrates a pattern common across industrial ML systems: hand-engineered feature pipelines eventually give way to learned sequence representations. The V1 approach's limitations — feature brittleness, temporal blindness, missing numeric modeling, and position weighting problems — are quantified empirically, showing that aggregate features discard order that matters: 60-65% of guests changed their most-used filter across matched years.

The V2 SIFT transformer addresses these limitations architecturally: multi-task sequence modeling over guest journeys preserves temporal information, eliminates per-feature pipelines, and enables extension through new heads (hotel intent).

The conversion-oriented objective refinement — optimizing for completed bookings rather than clicks — reflects the importance of aligning recommendation objectives with business value. Position weighting insights teach that the model should learn which filter helped, not just that a guest booked.

The work demonstrates that industrial ML evolution often follows this path: initial feature-engineered systems, quantified limitations, then architectural transitions to sequence models that learn representations directly from behavioral histories.

---

*This article is based on the original publication from Airbnb's engineering blog and provides an overview of the search filter ranking system evolution.*