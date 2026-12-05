---
title: "Build end-to-end ML workflows with Genie Code"
description: "A worked walkthrough of Databricks' Genie Code on a Lending Club loan-default model, showing crawl, walk and run stages from feature engineering to a monitored serving endpoint."
tags: [source, databricks, machine-learning, mlops, en]
locale: en
source_url: "https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code"
blog: databricks
published_date: 2026-12-06
---

# Build end-to-end ML workflows with Genie Code

**Source**: [Build end-to-end ML workflows with Genie Code](https://www.databricks.com/blog/build-end-end-ml-workflows-with-genie-code) — Databricks Data + AI Foundations · **Published**: 2026-12-03

## Overview

Training a model is the shortest part of getting a machine learning system into production. Teams must also engineer features, track experiments, serve predictions, schedule retraining and watch for drift — work that touches several Databricks products and frequently spans notebooks, catalogs, job definitions and dashboards. The article argues that this connective labor is where data scientists lose the most time and where handoffs between tools most often break.

Genie Code is presented as the connective layer. It is a natural-language assistant with access to Databricks tools and workspace context, grounded in Genie Ontology: it can look at Unity Catalog metadata and the surrounding workspace to understand which tables exist, how assets relate and what has already been built. Instead of generating isolated scripts, it reasons about the ambient project — a distinction the article illustrates by having it inspect the workspace, notice existing models and pick up a thread rather than rebuild it. The same context carries across the ML lifecycle: MLflow for experiment tracking, Feature Store for shared transformations, Model Serving for deployment and dashboards for monitoring.

The demonstration is a loan-default classifier trained on the Lending Club sample dataset that ships in every Databricks workspace. The walk-through is organized into three stages — crawl, walk and run — each driven by a small number of prompts whose outputs are reviewable and editable notebooks. The headline result: a tuned gradient-boosting model deployed over REST whose recall rose from roughly 4% on random-forest defaults to 62%, with the whole path from raw table to monitored endpoint documented in a single repository layout.

## Key points

- **Label engineering was treated as a modeling decision, not a preprocessing detail.** Genie Code excluded the two unresolved statuses ("Current" and "In Grace Period"), leaving only loans with a settled outcome; on 130,000-odd rows, training on unresolved cases would have produced labels that measured repayment status rather than default.
- **Leakage was removed before it could inflate metrics.** Of 145 source columns, the assistant dropped post-origination payment fields (`total_pymnt`, `last_pymnt_d`, recoveries), identifiers and URLs, hardship/settlement fields, and joint-applicant fields that are mostly null for individual applications — data that only exists after a loan goes bad, or that is unavailable at application time.
- **Feature definitions were registered, not duplicated.** All feature logic was wrapped in a single `compute_loan_features()` function and columns were declared in Unity Catalog using the ColumnSelection pattern, so the same governed definitions served training and inference instead of drifting apart — the standard defense against train/serve skew.
- **Model quality improved mainly on recall.** A default Random Forest gave AUC 0.7074, recall 0.0443 and F1 0.0831; an Optuna-tuned HistGradientBoosting model reached AUC 0.7212, recall 0.6215 and F1 0.4685 — a 14x-plus recall gain at the cost of some precision, a trade-off the article frames as a business decision rather than a technical one.
- **Explainability was produced in the same pipeline.** SHAP values computed by Databricks' `interpretability` notebook on a 1,000-row sample identified interest rate, loan grade and revolving utilization as the dominant global drivers, with waterfall plots for individual predictions.

## Details

### The dataset and the crawl stage

The starting point is the Lending Club loan-stats sample table containing 145 columns and roughly 130,000 rows. The target is binary: did the loan default? The article opens with a warning that is easy to underestimate — the target-status column mixes settled outcomes with cases whose outcome is simply unknown. "Current" loans have not yet resolved and "In Grace Period" loans could go either way, so treating them as negatives would teach the model to predict administrative status rather than credit risk. A chronological train/test split would have been the default in time-series lending data, but because this sample covers a single quarter of originations the split was made randomly; the article uses that choice to illustrate the kind of modeling decision an assistant should surface rather than silently make.

The leakage audit is the pedagogical centerpiece. Payment-related columns (`total_pymnt`, `recoveries`, `last_pymnt_d`) only exist because a loan was paid; hardship and settlement fields are populated when a loan deteriorates; identifiers and URLs carry no predictive signal in a tabular model. Stripping all of them alongside joint-application fields leaves a feature matrix consistent with what a lender could actually have known at application time. Genie Code also assembled scikit-learn Pipelines with ColumnTransformer: tree models received an OrdinalEncoder for categoricals, linear models a OneHotEncoder plus StandardScaler, with null handling delegated to SimpleImputer inside each pipeline so preprocessing differences cannot leak between training and evaluation.

The crawl stage ends with three trained candidate models logged to MLflow, complete with confusion matrices and ROC curves. The article emphasizes that the lineage is inspectable — every prompt and decision can be traced in the conversation — and explicitly cautions that AI-generated code must still be executed and validated rather than trusted on its appearance.

### Tuning, feature views and explainability

The walk stage starts by hardening the earlier experiment for production. One requirement is consistency between training and inference: a feature that is cleaned one way in a training notebook and another way in the serving path is the classic cause of silent degradation. Genie Code addressed this by writing all feature logic into one `compute_loan_features()` function and registering the resulting columns against Unity Catalog, following the ColumnSelection pattern keyed on the loan identifier. The registered definitions document and govern the features; the function remains the executable source of truth. Reusing the same definitions at both ends of the pipeline largely removes the train/serve skew risk and makes the feature set reusable across projects.

On prediction quality, the article is candid about the starting point. The default random forest had essentially no recall — it was barely flagging defaults — despite a decent AUC. Gradient boosting had materially more headroom under proper tuning, so an Optuna optimization over HistGradientBoostingClassifier's learning rate, max depth, regularization strength and leaf sizes was launched. The search space was modest and pragmatic; the payoff table is the story: AUC moved from 0.7074 to 0.7212 (a small gain), recall from 0.0443 to 0.6215 and F1 from 0.0831 to 0.4685. Precision correspondingly fell. The article treats that trade-off explicitly: for a lender, missing a default and flagging a good borrower are priced differently, so the acceptable operating point is a business judgement rather than an optimisation target to be maximised blindly.

Interpretability receives its own notebook because lending models are frequently subject to regulatory scrutiny. The best model was re-loaded from MLflow and explained with SHAP on a 1,000-example sample. Global importance was dominated by interest rate, loan grade and revolving utilization — three features that line up with prior underwriting intuition, which makes the explanation both useful and credible. Waterfall plots showed how individual loan features pushed a specific prediction toward or away from default, and those plots were logged as artifacts on the same MLflow run as the model, keeping the explanation with the artifact it explains.

### Deployment and the run stage

Deployment reads like a catalogue of small automation wins: the model was registered to Unity Catalog, a champion alias was established so downstream consumers always resolve the intended version, and a Model Serving endpoint was provisioned that scales to zero when idle. The endpoint was live in under ten minutes, after which scoring was available through either an SDK call or the REST API. Model Serving supplies the serving infrastructure so teams do not have to provision and operate inference compute themselves; the notebook sampled twenty loans and compared the endpoint's outputs against the known outcomes as a smoke test.

The run stage turns the manual workflow into an automated one. A Declarative Automation Bundle (DAB) was generated to hold the feature-engineering notebook, the training notebook and the deployment notebook in the correct dependency order, with dev and prod targets, a weekly Monday 6 AM schedule and email notifications on failure. The article flags one deliberate omission: this demo bundle retrains and redeploys every week without a promotion gate. In a real credit-risk pipeline, the author argues, a validation step should score the candidate on a held-out set and require it to beat the current champion before promotion, and high-stakes systems arguably need a human approval step as well. The point is not that the generated configuration is wrong for a demo, but that safety rails are product decisions that remain the developer's responsibility.

Monitoring closes the loop. A dashboard in the run stage tracks prediction-distribution drift, accuracy against a holdout and inference-log health, so an operator can see when input data has shifted enough to justify retraining. The article notes a nuance in the inference-log design: actual outcomes often arrive later than predictions, so outcomes have to be joined to the inference table separately; the monitoring notebook simulates a week of inference traffic with synthetic timestamps to exercise the datasource without waiting on real labels.

### Scope of the demonstration

The recap table makes the shape of the workflow explicit: crawl produced one notebook and three trained models; walk produced five notebooks covering Feature Views, tuning, SHAP and a live REST endpoint; run produced the automation bundle plus monitoring. The stated benefits are progressive rather than revolutionary — moving from experimentation toward production without starting over, spending less time connecting tools, and retaining human control over decisions that matter. The delivery mechanism is deliberately modest: natural-language prompts plus developer review, not a black-box pipeline that ships model changes unattended.

## References

- Article: [Build end-to-end ML workflows with Genie Code](https://www.databricks.com/blog/build-end-end-ml-workflows-with-genie-code) (Databricks Data + AI Foundations, published 2026-12-03; author Marshall Krassenstein)
- Companion repository linked in the article: `mpkrass7/ml-crawl-walk-run-with-genie-code` (`src/crawl`, `src/walk`, `src/run`)
