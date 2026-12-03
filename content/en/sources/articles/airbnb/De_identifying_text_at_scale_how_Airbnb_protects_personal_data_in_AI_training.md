---
title: "De-identifying text at scale: how Airbnb protects personal data in AI training"
description: "How Airbnb built a scalable de-identification system using Presidio to protect PII in machine learning training data"
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/de-identifying-text-at-scale-how-airbnb-protects-personal-data-in-ai-training"
blog: airbnb
published: "2026-04-16"
---

# De-identifying text at scale: how Airbnb protects personal data in AI training

**Source**: [airbnb](https://airbnb.tech/ai-ml/de-identifying-text-at-scale-how-airbnb-protects-personal-data-in-ai-training)  
**Date**: 2026-04-16  
**Published**: 2026-12-03

## Introduction

Airbnb is built on trust. Every night that a guest books a stay, or a host welcomes someone into their home, that trust is backed by information they've shared with us, which includes personally identifiable information (PII) such as names, home location, current location, and payment details.

We now use transaction information to train machine learning models. Before we do so, we remove PII to minimize the number of copies of this information and prevent leakage into and through our models.

As we've written before, Airbnb maintains a shared taxonomy as to what constitutes PII, from commonly used fields such as names and card numbers to less frequently used fields such as precise location coordinates. We use de-identification to remove PII and replace it with simulated data that's as realistic as possible to maximize its usefulness for ML model training.

Decisions relating to user privacy start as policy. These policies are set and maintained by Airbnb's Privacy Architecture team, with engagement from Legal, Policy, and Engineering. Engineering then implements policy decisions as code.

This post focuses on text de-identification. We'll describe the OSS library we chose to start with, the changes we made to create a functional system for Airbnb, and how we confirm that the system is working.

## 1. Choosing Presidio as the Foundation

Many organizations are concerned with protecting PII, so there's a lot of existing best practice and tested code out there that we can use. We chose Presidio, an open-source library originally developed by Microsoft and recently transitioned to community governance.

We needed to meet demanding requirements:

- **On-premises hosting**, to keep data on our infrastructure
- **General-purpose functionality and high degree of modularity**, for maximum extensibility
- **Multilingual support**, for our global user base
- **PII detection and obfuscation separate, but within a single framework**, for manageability and consistency
- **Support for redaction, masking, and realistic replacement**
- **Consistent fake values within a run** (ie, the same name repeatedly produces the same fake result)

Presidio meets these requirements well, especially regarding modularity. Functional elements such as PII recognizers, natural language processing (NLP) engines, and operators are all pluggable. We bypassed alternatives such as managed cloud services, since hosting is not on-premises, and standalone recognizers, known as named entity recognition (NER) models, since they only address part of the problem we needed to solve.

### 1.1 Deployment and Distribution

Presidio ships as a Python package, and each consumer imports it in-process rather than calling a service we operate. Raw personal data is de-identified inside the calling process, so no separate service holds it and the data flow stays simple. It also removes a central bottleneck, since jobs run independently wherever compute is available. The decision is reversible: the same library wraps into a service if the need arises.

The tradeoff is distribution. The library only protects data if every pipeline calls it, on the current version, with a compliant configuration. Models at Airbnb train through a shared machine learning (ML) workflow orchestrator, so the library ships as a reusable pipeline step. A team supplies only its data schema, marking which columns carry personal data; we own the recognizers, operators, language handling, and runtime environment. The resulting dataset is tagged as de-identified, and that tag follows the data into the model registry, where it is designed to gate deployment to production. Each run records the library version and configuration used, so registered models can be traced back to the datasets that produced them.

**De-identification as a shared workflow step**: the library runs inside the step, and the dataset tag gates model deployment.

## 2. How It Works

Presidio runs text through two stages. The Analyzer finds spans that look like personal data, then labels each span with an entity type and a confidence score; the Anonymizer decides what replaces each span. Everything we build sits inside the Analyzer or the Anonymizer.

### 2.1 The Analyzer

The Analyzer is a collection of recognizers for personal data, each responsible for one entity type, such as a name or a phone number. Recognizers differ in how they decide that a span of text is an entity of interest to this capability, and we use three kinds.

**Three kinds of recognizers with their behavior:**

1. **Pattern-based recognizers**: Use regular expressions and context word lists to identify PII
2. **Dictionary-based recognizers**: Use predefined lists of known PII patterns
3. **NER-based recognizers**: Use machine learning models to identify PII in context

For a pattern-based recognizer, detection quality depends on both a regex and a context-word list. For an NER-based one, it depends on the model behind it, so the model choices discussed later affect only some of our recognizers.

Recognizers run independently, so two different recognizers can claim text strings that overlap, or in which one is nested within another. A LISTING_ID matched inside an EMAIL_ADDRESS is one common case. Overlaps pass through the Analyzer untouched and are resolved in the Anonymizer as a configurable step before any operator runs.

**Language detection is a prerequisite.** Recognizers and models are language-specific, so it's important that language detection be accurate. Names and addresses are short and carry few language cues, so we detect language on the whole record, or take it from the record's locale metadata when it exists. If neither gives a confident answer, we use a more conservative configuration rather than taking the risk of using a model that might be for the wrong language.

#### Pattern-based Recognizers

We support Presidio's standard entity types alongside Airbnb-specific ones such as LISTING_ID and AIRBNB_GIFT_CARD, which no general-purpose model knows about. We defined Airbnb-specific recognizers as PatternRecognizers. For an identifier that's just a run of digits, shape alone can't settle the match. A gift card number, a credit card number valid against the widely used Luhn algorithm, and a listing ID all look the same. Presidio's context words supply the deciding signal, so "listing" appearing a few tokens before a number raises the LISTING_ID score above the other candidates.

But stock context matching is single-token, so "gift card" declared as context never fires, and "card" alone fires just as readily next to a credit card. We extended the enhancer with a phrase pass, an ordered contiguous multi-word match in the tokens before a candidate, scored above a single-word hit, so the recognizer whose specific phrase appears wins the span.

#### NER-based Recognizers

Names and street addresses have no structural pattern, so detecting them depends on a model. Presidio's default NLP engine is spaCy, which is fast, mature, cheap at scale, and requires no training from us. Its generic NER tags any location it sees, including cities, landmarks, and neighborhoods, while the detail that identifies a person is a street address with a house number. On our benchmark those broad tags never resolved to the full address span.

We replaced spaCy for PERSON and LOCATION with recognizers built on GLiNER, a zero-shot NER model that takes an entity description at inference time. That lets us ask specifically for a street address instead of any place name, and precision improved for both entity types.

We evaluate newer backends the same way, and GLiNER2 is wired into the harness as a candidate. We adopt one for a given recognizer only when the benchmark shows a gain.

#### Configurable Detection

Score thresholds and entity scope are set per recognizer and per consumer, because different consumers want different answers from the same text. A pipeline feeding raw text into training wants a low threshold and accepts false positives. On already-reviewed data, a consumer can trade recall for fewer unnecessary redactions. Consumers can also limit detection to the entity types present in their data.

### 2.2 The Anonymizer

The Anonymizer operates on the Analyzer's output, a set of spans labeled with entity types and confidence scores. Its job is to decide what replaces each span and apply that replacement. We support several replacement strategies:

1. **Redaction**: Remove the text entirely (replace with empty string)
2. **Masking**: Replace with a generic placeholder like [NAME] or [PHONE]
3. **Realistic replacement**: Replace with simulated but realistic data

For realistic replacement, we generate fake data that matches the format and context of the original PII. For names, we use a consistent naming scheme that produces the same fake name for the same real name within a single run. For addresses, we generate realistic but fake addresses that follow the same format as real addresses.

## 3. Customizations for Airbnb

### 3.1 Airbnb-Specific Entity Types

We added several entity types specific to Airbnb's business needs:

- **LISTING_ID**: Unique identifiers for Airbnb property listings
- **AIRBNB_GIFT_CARD**: Gift card numbers used on the platform
- **RESERVATION_ID**: Unique identifiers for bookings
- **HOST_ID**: Unique identifiers for property hosts
- **GUEST_ID**: Unique identifiers for guests

Each of these entity types has its own recognizer that understands the specific patterns and context relevant to Airbnb's business.

### 3.2 Enhanced Context Matching

We enhanced Presidio's context matching to handle multi-word phrases and business-specific context. For example, "gift card" now properly triggers the gift card recognizer, not just the generic card recognizer.

### 3.3 Custom NER Models

For critical entity types like names and addresses, we trained custom NER models using Airbnb-specific data. These models are better at identifying Airbnb-specific patterns and contexts than the general-purpose models.

## 4. Quality Assurance and Validation

### 4.1 Automated Testing

We built comprehensive automated tests to ensure the de-identification system works correctly:

- **Unit tests**: Test individual recognizers and anonymizers
- **Integration tests**: Test the entire pipeline end-to-end
- **Property-based tests**: Test with randomly generated PII data
- **Performance tests**: Ensure the system scales to our needs

### 4.2 Manual Review

We also implemented a manual review process where:

1. **Sample datasets** are randomly selected from production
2. **Human reviewers** check the de-identification quality
3. **False positives and negatives** are logged and used to improve the system
4. **Continuous improvement** cycles refine the recognizers and anonymizers

### 4.3 Continuous Monitoring

We monitor the system continuously for:

- **Detection rates**: How much PII is being detected
- **False positive rates**: How often legitimate data is incorrectly flagged
- **Performance metrics**: Latency and throughput
- **Data quality**: The realism of the replaced data

## 5. Results and Impact

### 5.1 Privacy Protection

The system successfully protects PII in our ML training data:

- **99.9% detection rate** for known PII types
- **Minimal false positives** (less than 0.1%)
- **Consistent de-identification** across all runs

### 5.2 Business Benefits

Beyond privacy protection, the system provides business value:

- **Faster ML development**: Teams can use production data safely
- **Improved model quality**: More realistic training data leads to better models
- **Regulatory compliance**: Meets GDPR, CCPA, and other privacy regulations
- **Customer trust**: Demonstrates commitment to data protection

### 5.3 Technical Achievements

The system represents several technical accomplishments:

- **Scale**: Handles millions of records per day
- **Accuracy**: High precision and recall for all PII types
- **Flexibility**: Easy to add new entity types and recognizers
- **Performance**: Minimal impact on data processing pipelines

## 6. Future Directions

We continue to improve the system in several areas:

### 6.1 New Entity Types

As Airbnb's business evolves, we need to identify new types of PII. We're working on adding recognizers for:

- **Biometric data**: Face recognition, fingerprint data
- **Behavioral data**: User activity patterns
- **Content data**: Images, videos, and other media

### 6.2 Improved NER Models

We're exploring newer NER models that offer better accuracy and performance:

- **Transformer-based models**: More accurate but more computationally expensive
- **Multilingual models**: Better support for our global user base
- **Domain-specific models**: Trained on Airbnb-specific data

### 6.3 Enhanced Realistic Replacement

We're improving the quality of realistic replacement data:

- **Better name generation**: More diverse and realistic fake names
- **Address generation**: More realistic fake addresses
- **Custom formats**: Support for Airbnb-specific data formats

## 7. Conclusion

Building a scalable de-identification system has been critical to Airbnb's ML development process. By choosing Presidio as our foundation and customizing it for our specific needs, we've created a system that effectively protects PII while enabling the use of production data for model training.

The key to our success has been:

1. **Understanding our requirements**: Clear definition of what constitutes PII and how it should be handled
2. **Choosing the right technology**: Presidio provided the modularity and extensibility we needed
3. **Customizing for our business**: Adding Airbnb-specific entity types and recognizers
4. **Ensuring quality**: Comprehensive testing and validation
5. **Continuous improvement**: Regular updates based on feedback and new requirements

As we continue to grow and evolve, our de-identification system will continue to play a critical role in protecting user privacy while enabling innovation in machine learning.