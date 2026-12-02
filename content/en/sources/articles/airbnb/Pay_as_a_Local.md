---
title: "Pay as a Local"
description: "Across the 220+ markets Airbnb operates in, cards are the primary way guests pay, but preferences vary worldwide. The Pay as a Local initiative launched 20+ local payment methods in just over a year, from digital wallets to real-time bank payments, to reduce checkout friction and unlock new markets."
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/payments/pay-as-a-local"
blog: airbnb
published_date: "2026-12-02"
---

# Pay as a Local

**Source**: [airbnb](https://airbnb.tech/payments/pay-as-a-local) · **Published**: 2026-02-25

## Overview

Across the more than 220 global markets that Airbnb operates in, cards are the primary way that guests pay for stays, experiences, and services. However, to help make the platform accessible to more people, reduce friction at checkout, and drive adoption, Airbnb introduced trusted, locally preferred payment methods called local payment methods or LPMs. By offering and supporting these diverse payment options, Airbnb enables guests worldwide to choose what works best for them. The Pay as a Local initiative successfully launched 20+ local payment methods across multiple markets in just over one year, demonstrating how understanding local payment preferences can significantly improve user experience and market penetration.

## Key points and findings

- **Diverse payment method types**: Country or region-specific digital wallets (M-Pesa, MTN, MoMo), online bank transfers, real-time bank payments (PIX, UPI), and local payment schemes (EFTPOS, Cartes Bancaires)
- **Business benefits**: Boost conversion and bookings by offering guests familiar, trusted payment options while unlocking new markets where credit card usage is low or non-existent
- **Implementation strategy**: Config-driven payment method integration with proper testability and observability to ensure reliability across diverse payment systems

## Technical implementation

The Pay as a Local initiative required a sophisticated technical infrastructure to support diverse payment methods across global markets. The implementation involved replatforming efforts that served as an enabler for local payment method expansion, allowing for flexible configuration of payment methods without requiring code changes for each new method. Key technical components included redirect mechanisms (such as Naver Pay redirect to their website), real-time payment processing capabilities, and robust observability systems to monitor payment success rates and failures across different methods and markets. The system was designed to handle the complex requirements of different payment ecosystems while maintaining security, compliance, and user experience standards. This approach not only improved accessibility for users in regions with low credit card penetration but also provided valuable insights into local payment behaviors that inform future product development and market expansion strategies.