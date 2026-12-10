---
title: "Powering Genie Agents with SNOMED CT and other industry ontologies"
description: "Industry ontologies such as SNOMED CT, loaded into Unity Catalog as ordinary tables, let Genie Agents resolve clinical codes by hierarchy instead of guessing; cohort accuracy rose from 63% to 86%."
tags: [source, databricks, data-engineering, ai-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies"
blog: databricks
published_date: 2026-12-11
---

# Powering Genie Agents with SNOMED CT and other industry ontologies

**Source**: [databricks](https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies)
**Date**: 2026-12-10

## Overview

A cohort question looks simple until a domain expert defines it precisely. A medical device manufacturer building a cohort of every patient with abdominal cancer paired to abdominal CT scans asked a Genie Agent for such a cohort from a test dataset and received no patients at all. The correct answer was 90. The agent had generated valid SQL and correctly noticed that the dataset contained only breast, colon, prostate, and lung cancer codes — but malignant neoplasm of the colon is a subtype of malignant neoplasm of abdomen, and without a governed definition saying so, the agent had no principled way to expand the query. The question was not really "which rows match this string" but "which codes belong to this clinical concept".

Industry ontologies answer that second question. Systematized Nomenclature of Medicine Clinical Terms (SNOMED CT) encodes each clinical meaning as a concept with a permanent numeric identifier and explicit IS-A relationships, so an agent that loads the hierarchy can expand "abdominal cancer" to every descendant code instead of relying on text similarity. The post explains the failure mode, then quantifies the fix: 100 cohort definitions from the OHDSI Phenotype Library, three runs each, on 10,000 synthetic patients.

## Key points

- **Accuracy nearly doubled in relative terms.** Across 1,104 OHDSI definitions, the team kept the 530 defined purely by SNOMED CT codes, narrowed to 180 that matched conditions in the synthetic data, removed duplicates, and sampled the 100 definitions with the most patients. With SNOMED CT the agent returned exactly the right patient set 86% of the time (257 of 300 answers); without it, 63% (190 of 300).
- **Single-code definitions fool the weaker agent.** Without the hierarchy, exact-match was 82% for definitions covering a single code in the data but fell to 17% when six or more codes were involved. Two failure modes recurred: leaving subtypes out (a headache query that missed migraine patients) and pulling in siblings (adding general myocardial infarction when acute myocardial infarction was requested).
- **Average F1 rose from 0.82 to 0.93** (p = 0.0002), reflecting both the missed patients and the wrongly added ones. Stability also improved: the same patients were returned on all three runs for 94 of the 100 definitions with SNOMED CT, versus 81 without.

## Details

Setup was deliberately symmetric. Two separate Genie Agents were compared over the same 10,000 synthetic patients generated with Synthea, conditions coded exclusively in SNOMED CT, with the same instructions to find every patient matching the named condition including its subtypes. One agent could read the four SNOMED CT tables — `concept_current`, `synonym`, `is_a`, and `ancestor_closure`; the other could read only the patient and condition tables. Questions were posed by definition name alone, such as "List the patient IDs of all patients who have Headache", so the agent had to resolve the term itself. Each agent answered each question three times in a fresh conversation (300 answers each) and every answer was compared patient by patient against a gold cohort; an answer counted as correct only when the patient set was exactly right, with no missing and no extra rows.

The representation question is where most of the gain comes from. SNOMED CT models clinical meaning as a concept with a permanent numeric ID and one or more names; IS-A links place each concept under more general ones, and a concept may have several parents, producing a polyhierarchy rather than a tree. An example makes the difference concrete: Malignant neoplasm of abdomen has concept ID 188366002 regardless of where it appears, and Malignant neoplasm of colon sits underneath it. Without the hierarchy the agent chooses an interpretation on the fly; with it, term expansion is deterministic within a release and auditable — anyone can inspect which codes a given definition produced.

Operationally, the team avoided introducing a graph database. SNOMED CT arrives from the National Library of Medicine as Release Format 2 (RF2) files: the relationship file contains one row per parent-child link, with a type ID marking IS-A relationships, and the hierarchy file supplies ancestor closures. Those files are loaded into Unity Catalog as tables beside the data the agent already queries, so expansion happens in SQL. Of the file's 3,647,177 relationship rows, only 650,757 are active IS-A links; retired links are flagged inactive rather than deleted. Keeping them as data means an agent can reason with the same published semantics clinical teams use, and the individual definitions remain inspectable.

## References

- [Powering Genie Agents with SNOMED CT and other industry ontologies](https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies)
