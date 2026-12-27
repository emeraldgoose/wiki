---
title: "De-identifying text at scale: how Airbnb protects personal data in AI training"
description: "Airbnb details their approach to text de-identification using Presidio, focusing on PII removal from transaction data used to train machine learning models."
tags: [source, airbnb, ai-ml, privacy, machine-learning, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/de-identifying-text-at-scale-how-airbnb-protects-personal-data-in-ai-training"
blog: airbnb
published_date: "2026-12-27"
---

# De-identifying text at scale: how Airbnb protects personal data in AI training

**Source**: [Airbnb Engineering & Data Science](https://airbnb.tech/ai-ml/de-identifying-text-at-scale-how-airbnb-protects-personal-data-in-ai-training) · **Published**: 2026-11-17

## Overview

Airbnb is built on trust. Every night that a guest books a stay, or a host welcomes someone into their home, that trust is backed by information they've shared with us, which includes personally identifiable information (PII) such as names, home location, current location, and payment details. We now use transaction information to train machine learning models. Before we do so, we remove PII to minimize the number of copies of this sensitive information and prevent leakage into and through our models.

Airbnb maintains a shared taxonomy as to what constitutes PII, from commonly used fields such as names and card numbers to less frequently used fields such as precise location coordinates. The company uses de-identification to remove PII and replace it with simulated data that's as realistic as possible to maximize its usefulness for ML model training while preserving privacy.

## Key points

- **Presidio foundation**: Airbnb chose Presidio, an open-source library originally developed by Microsoft and recently transitioned to community governance, as the foundation for their de-identification system
- **On-premises hosting**: Data remains on Airbnb's infrastructure, providing better control and security
- **Modular architecture**: The system offers general-purpose functionality with high modularity for maximum extensibility
- **Multilingual support**: Built to support Airbnb's global user base with multiple languages
- **Separate detection and obfuscation**: PII detection and obfuscation are separate but within a single framework for manageability and consistency
- **Comprehensive redaction**: Supports redaction, masking, and realistic replacement of PII
- **Consistent simulation**: Ensures the same fake values are produced consistently within a single run (e.g., the same name always produces the same fake result)

## Technical implementation

The system uses Presidio's two-stage approach: the Analyzer finds spans that look like personal data and labels each with an entity type and confidence score, while the Anonymizer decides what replaces each span.

### Recognizers

Airbnb employs three kinds of recognizers:
- **Pattern-based recognizers**: Use regex and context-word lists for detection
- **NER-based recognizers**: Use models like GLiNER for entities like names and addresses
- **Custom Airbnb-specific recognizers**: For unique entity types like LISTING_ID and AIRBNB_GIFT_CARD

### Anonymization process

The anonymizer handles overlaps between different recognizers and provides configurable detection with score thresholds and entity scope tailored to different consumer needs.

## Quality assurance

Decisions relating to user privacy start as policy, set and maintained by Airbnb's Privacy Architecture team with engagement from Legal, Policy, and Engineering. Engineering then implements these policy decisions as code. The system includes rigorous evaluation and iteration processes to ensure de-identification quality meets the highest standards.

## References

- Original article: [De-identifying text at scale: how Airbnb protects personal data in AI training](https://airbnb.tech/ai-ml/de-identifying-text-at-scale-how-airbnb-protects-personal-data-in-ai-training) (Airbnb Engineering & Data Science, 2026-11-17)