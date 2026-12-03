---
title: "Recommending travel destinations to help users explore"
description: "How Airbnb recommends travel destinations to users in the exploration stage of trip planning, using transformer-based destination intent prediction with multi-task learning over user action sequences."
tags: [source, airbnb, ai-ml, recommendation, en]
locale: en
source_url: "https://airbnb.tech/ai-ml/recommending-travel-destinations-to-help-users-explore"
blog: airbnb
published_date: "2026-12-03"
---

# Recommending travel destinations to help users explore

**Source**: [airbnb](https://airbnb.tech/ai-ml/recommending-travel-destinations-to-help-users-explore) · **Published**: 2026-12-03

## Overview

Airbnb users in the trip planning stage may not have a clear idea of travel destinations, travel dates, or other preferences. They exhibit different behaviors compared to users who have a clear itinerary in mind. More exploratory users visit the Airbnb platform less often and are less likely to book listings in the near future; they're more likely to search for a broad area such as "France" looking for inspiration. By helping users in the exploration stage, Airbnb aims to spark inspiration, reduce decision friction, and drive improvements in engagement and conversions.

This post describes how Airbnb helps users in the exploration stage by recommending travel destinations. Modeling destination intent poses several unique challenges: how to effectively integrate diverse signals (users' long-term interests vs. short-term interests), how to balance dormant user behavior vs. active user behavior, and how to encode rich geolocation knowledge.

## Model architecture

Travel destination is one of the primary aspects users explore during trip planning, as it largely determines subsequent decisions such as travel timing, budget, and accommodation preferences. User travel destination preferences are driven by a combination of historical behavior, contextual signals, and temporal factors.

The model generalizes destination prediction based on historical user preference data (users can opt out of this personalization). Inspired by language modeling, each user action is treated as a token. Transformers model sequences of user actions recorded in various sources: booking history, view history, and search history. Each action is represented by the sum of embeddings of city/region/days-to-today. Contextual information, such as the current time, captures seasonality. This setup enables the model to summarize a user's short-term interests (views, searches) and long-term interests (bookings), and make a holistic prediction of destination intent.

Specifically, three transformers encode a user's last 20 bookings, last 20 views, and last 20 searches; their outputs are combined with the current time into one representation, which predicts the destination at several levels: city, region, and other destination levels.

## Balancing active users and dormant users

Airbnb needs to make predictions not only for "active users" but also for "dormant users," who behave differently:

- **Active users**: User A recently issued a search in the California Bay Area last week. She is currently looking for more affordable listings in the Bay Area.
- **Dormant users**: User B made several bookings in 2025, and hasn't returned to Airbnb since then. He is currently exploring ideas for a summer vacation in 2026.

Motivated by these two different types of goals, the training data is designed with two parts. For each booking, 14 training examples are created in total:

1. Seven training examples for active users, from 1, 2, 3…7 days before the booking date. For these 7 examples, up-to-date booking/view/search data is used. This mimics the late booking stage when users have a rough idea where to go.
2. Seven training examples for dormant users, randomly sampled from 8 to 365 days before the booking. For these 7 examples, only booking data is used, to mimic the early planning stage when users don't have a concrete idea and haven't come to Airbnb.

## Improving location understanding

Airbnb has rich geolocation information about cities and their relationships. For example, the California Bay Area contains many closely related cities; a user interested in staying in San Francisco may also consider nearby cities such as San Jose. For the purposes of destination recommendation, the Bay Area can be viewed as a broader "region" that encompasses multiple cities.

To incorporate this information into the framework, the team uses multi-task learning. Multiple prediction heads are added at the final layer of the model, each corresponding to a different prediction task. The model is trained to predict both the region-level and the city-level destination. By jointly learning these tasks and encouraging consistency between region and city predictions, the model learns richer geolocation representations of cities.

## Applications

The resulting model is deployed in two features of the Airbnb platform:

- **Autosuggest**: When users click on the search bar, multiple city recommendations are presented. Online A/B testing shows significant booking gains in regions where English is not the primary language; further analysis indicates that these recommendations benefit not only users who have not yet decided on a destination, but also users who are open to booking more affordable listings in neighboring cities.

- **Abandoned search email notifications**: When a user abandons a search on Airbnb, follow-up emails feature listings from areas predicted by the destination recommendation model. This helps drive bookings by encouraging users to explore alternative listings within the recommended destinations and re-engaging them to complete a booking.

## Conclusion

This destination recommendation framework supports users in the exploration stage of trip planning, when intent is often ambiguous and preferences are still forming. The framework includes several key innovations: modeling multiple sequences of user actions to balance short-term and long-term interests, designing training data to accommodate both active and dormant user behaviors, and using multi-task learning to incorporate rich geolocation information. Deployed in autosuggest and abandoned search email notifications, the model helps users discover relevant destination alternatives and drives measurable booking gains. Looking ahead, this framework provides a solid foundation for modeling other preferences, such as travel times and price preferences, enabling broader and deeper personalization across the travel planning journey.

---

*This article was originally published on the Airbnb Tech Blog and has been adapted for the EmeraldGoose wiki with additional technical context and structure.*