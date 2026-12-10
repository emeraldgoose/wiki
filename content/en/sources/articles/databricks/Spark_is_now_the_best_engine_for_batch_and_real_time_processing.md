---
title: "Spark is now the best engine for batch and real-time processing"
description: "Spark 4.3 Real-Time Mode adds stateful streaming (asynchronous progress tracking) and matches Flink's latency — ~30 ms P99, statistical tie on Scala, PySpark faster at the median — removing the two-engine rationale."
tags: [source, databricks, spark, streaming, flink, en]
locale: en
source_url: "https://www.databricks.com/blog/spark-now-best-engine-batch-and-real-time-processing"
blog: databricks
published_date: 2026-12-10
---

# Spark is now the best engine for batch and real-time processing

**Source**: [databricks](https://www.databricks.com/blog/spark-now-best-engine-batch-and-real-time-processing) · **Published**: 2026-12-09

## Overview

Running Apache Spark and needing millisecond latency used to mean adding a second engine like Apache Flink — two systems to deploy, two security models, two skill sets. Spark Real-Time Mode (contributed upstream in Spark 4.1) attacks that rationale by processing each event as it arrives rather than in micro-batches, with up to 100× lower latency than micro-batch mode. Its first release handled stateless queries only, ruling out any workload that must remember what it has seen.

Spark 4.3 closes the stateful gap: Real-Time Mode now runs streaming aggregations, saves progress in the background via asynchronous progress tracking, and on stateless pipelines matches Flink's latency outright.

## Key points

- **RTM's latency claim.** Up to 100× lower latency than micro-batch mode by processing each event as it arrives.
- **Stateful queries in Real-Time Mode.** Spark 4.3 runs stateful streaming aggregations under the same DataFrame APIs and Spark SQL used for batch.
- **Asynchronous progress tracking.** Progress is saved in the background, eliminating the stall structure of synchronous progress commits.
- **Flink parity, measured.** Spark RTM 4.3 achieves ~30 ms P99 pipeline latency (excluding Kafka reads/writes): Scala P99 27.7 ms vs Flink 27.4 ms (a statistical tie), medians nearly identical at 6.3 vs 6.1 ms.
- **Python parity with a win at the median.** PySpark RTM beats PyFlink at the median (6.3 vs 8.6 ms) and ties at P99 (30.1 vs 30.7 ms).
- **End-to-end numbers.** In a separate single Spark 4.3 Scala run over a 10-minute window: P99 pipeline latency 29.3 ms, end-to-end latency 61.3 ms.

## Details

The two-engine problem is the post's economic frame, and it is worth taking seriously because the costs are organizational, not just infrastructural: a second engine means a second security model, a second operational runbook, and a split skill base. Any change that removes the latency reason for the second engine removes its whole rationale — and the statefulness limitation was the strongest remaining one.

The benchmark methodology is presented carefully enough to be checked: P99 pipeline latency excludes Kafka reads/writes (so the comparison is of the engines, not the transport), the Scala comparison is called a statistical tie rather than a win at 27.7 vs 27.4, and the separate end-to-end run (61.3 ms including transport) is reported distinctly from the pipeline number. The honest framing is parity with Flink on stateless, plus stateful support Flink's Spark-side advantage no longer requires choosing.

The asynchronous progress tracking is the mechanism that makes stateful RTM latency possible. Synchronous progress commits stall the pipeline to checkpoint progress; doing it in the background removes those stalls, which is the same principle behind background compaction in other streaming systems. The scope is Spark 4.3 RTM workloads on Spark's supported stack; Flink's ecosystem beyond latency (its own state backends, exactly-once semantics details) is not the comparison's subject, and the benchmark is Databricks-conducted for the Scala end-to-end run.
