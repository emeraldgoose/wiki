---
title: "Improving search ranking for maps"
description: "Airbnb shows search results as both list-results and map-results, but ranking built for lists breaks down on maps. This post explains why spatial distribution and geographic clustering call for fundamentally different ranking logic."
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/improving-search-ranking-for-maps"
blog: airbnb
published_date: "2026-12-02"
---

# Improving search ranking for maps

**Source**: [airbnb](https://airbnb.tech/ai-ml/improving-search-ranking-for-maps) · **Published**: 2026-02-25

## Overview

Search is the core mechanism that connects guests with Hosts at Airbnb. Results from a guest's search for listings are displayed through two interfaces: (1) as a list of rectangular cards containing the listing image, price, rating, and other details, referred to as list-results, and (2) as oval pins on a map showing the listing price, called map-results. Since its inception, the core ranking algorithm that powered both interfaces was the same—ordering listings by their booking probabilities and selecting the top listings for display. However, some basic assumptions underlying traditional ranking, built for a world where search results are presented as lists, simply break down for maps due to their spatial nature and different user interaction patterns.

## Key points and findings

- **Attention decay in lists**: User attention decays starting from the top of the list, going down towards the bottom, as illustrated by rank vs click-through rates
- **Probability-based sorting**: To maximize connections between guests and Hosts, the ranking algorithm sorts listings by booking probabilities based on multiple factors
- **Spatial considerations for maps**: Unlike list-results, map-results display listings as scattered pins over an area without ranked ordering or attention decay by position
- **Different ranking logic needed**: Map results require fundamentally different ranking approaches that account for spatial distribution and geographic clustering

## Technical details

The traditional ranking algorithm worked well for list-results where users naturally scan from top to bottom, with click-through rates decreasing predictably. However, map-results present a completely different challenge—listings are displayed as spatial pins scattered across a geographic area without inherent ordering. This spatial nature means that traditional ranking based on booking probability alone becomes ineffective, as proximity and geographic clustering become more important factors. The system needed to develop new ranking methodologies that account for spatial distribution, ensuring that relevant listings are visible across different map zoom levels and geographic areas. This required rethinking the entire ranking approach to consider not just booking probability, but also geographic clustering, local relevance, and spatial coverage to provide users with comprehensive and meaningful search results on the map interface.