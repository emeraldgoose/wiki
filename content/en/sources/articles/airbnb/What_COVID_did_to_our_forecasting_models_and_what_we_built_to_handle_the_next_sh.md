---
title: "What COVID did to our forecasting models (and what we built to handle the next shock)"
description: "Airbnb's forecasting models faced unprecedented challenges during COVID-19, leading to innovative solutions for handling structural shifts in booking patterns and lead-time compositions."
tags: [source, airbnb, forecasting, covid-19, data-science, en]
locale: en
source_url: "https://airbnb.tech/data/what-covid-did-to-our-forecasting-models-and-what-we-built-to-handle-the-next-shock"
blog: airbnb
published_date: "2026-12-02"
---

# What COVID did to our forecasting models (and what we built to handle the next shock)

**Source**: [airbnb](https://airbnb.tech/data/what-covid-did-to-our-forecasting-models-and-what-we-built-to-handle-the-next-shock) · **Published**: 2026-03-24

## Overview

In March 2020, Airbnb's forecasting models encountered an unprecedented challenge: predicting outcomes in a world that had fundamentally and suddenly changed. The models that had performed reliably during stable times struggled to adapt to the new reality created by the COVID-19 pandemic. At Airbnb, many financial forecasting metrics depend on two distinct events: when guests make bookings and when they actually travel. This temporal separation creates complex forecasting challenges that traditional approaches were ill-equipped to handle.

## Key points and findings

- **Gross metrics analysis**: Daily booking metrics recorded along the booking date axis, representing standard univariate or multivariate time series problems that track bookings (nights, fees) recorded each day
- **Lead-time composition complexity**: The distribution of time gaps between bookings and actual trips, which drives how current bookings translate into future revenue, requiring compositional time series analysis rather than traditional approaches
- **Structural shift modeling**: Development of sophisticated models that can learn and adapt to permanent changes in booking patterns rather than assuming temporary deviations
- **Intervention effectiveness**: New intervention models that reduced Aitchison distance (the natural error metric for compositional data) by 31% compared to baseline approaches
- **Adaptive transition modeling**: Implementation of direction vectors, amplitude parameters, and logistic gate functions to handle gradual transitions rather than assuming instantaneous changes

## Technical innovations

The forecasting team at Airbnb developed groundbreaking approaches to handle the structural shifts caused by COVID-19. Traditional forecasting models assume that distributions will eventually return to their previous states, but COVID-19 revealed that some changes are permanent rather than temporary.

The solution involved separating the "what" from the "when" in forecasting models. This architectural insight allowed the team to build models that could learn structural shifts in booking patterns and lead-time compositions. The models incorporate sophisticated mathematical frameworks including:

- Direction vectors that specify which components of compositional data gain or lose share during transitions
- Amplitude parameters controlling the magnitude of redistribution in compositional data
- Logistic gate functions governing the timing and speed of transitions, allowing for gradual shifts over time rather than instantaneous jumps

## Practical applications

These innovations have significant practical implications for Airbnb's business operations. The improved forecasting models enable better revenue predictions, more accurate resource allocation, and more informed strategic decisions during periods of market disruption.

The compositional data approach specifically addresses the unique challenge that Airbnb faces: bookings made today may correspond to trips occurring days, weeks, or months in the future. Understanding how this lead-time composition changes during disruptive events is crucial for accurate financial forecasting and operational planning.

## Future resilience

The lessons learned from COVID-19 have positioned Airbnb to better handle future shocks and disruptions. The forecasting models are now designed to be more resilient and adaptive, capable of identifying and responding to structural changes in market conditions more quickly and effectively.

This approach represents a significant advancement in time series forecasting, particularly for businesses with complex temporal dependencies and exposure to external shocks. The methodologies developed continue to evolve and improve as Airbnb gains more experience with different types of market disruptions.