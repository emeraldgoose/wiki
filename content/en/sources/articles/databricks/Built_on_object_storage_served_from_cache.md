---
title: "Built on object storage, served from cache"
description: "Lakebase Postgres builds on object storage but almost never reads from it in queries — 99.46% of page accesses served by compute-local cache, 0.54% by pageserver NVMe, ~39 req/s (1 in 28M) by object storage — with p90 GetPage reads replaying under 1 delta."
tags: [source, article, huggingface, databricks, data-engineering, en]
locale: en
source_url: "https://www.databricks.com/blog/built-object-storage-served-cache"
blog: databricks
published_date: 2026-12-08
---

# Built on object storage, served from cache

**Source**: [Databricks Blog](https://www.databricks.com/blog/built-object-storage-served-cache)

## Overview

The common argument against running Postgres on object storage goes like this: Postgres processes many small, latency-sensitive reads; object storage is built for larger requests at higher latency (a single read can take hundreds of milliseconds); therefore a Postgres backed by object storage must be slow. The premise is right but the conclusion isn't — it assumes a database built on object storage has to read from object storage to answer queries, and Lakebase Postgres almost never does.

The production evidence, across a slice of the fleet: reads are split into tiers, and every page read is served by the first tier that has the page. The compute's local cache serves ~1.1 billion page accesses per second — about 99.46% of the total — without a read ever leaving the compute node. On a local miss, the read crosses the network to a pageserver, which serves it from its own local NVMe: ~6 million reads per second, about 0.54%. Only if the pageserver doesn't have the data locally does the read reach object storage: ~39 requests per second. Put another way, only about 1 in 28 million page accesses needs an object-storage fetch — more than 99.99999% are served without it — and those reads are typically wakeups of long-dormant projects, restores, or branches created in the past.

## Key points

- **The rebuttal.** "Built on object storage" ≠ "reads from object storage per query"; the tiered design keeps object storage out of the query path.
- **The numbers.** ~1.1B page accesses/s from compute-local cache (99.46%); ~6M/s from pageserver NVMe (0.54%); ~39 req/s from object storage (1 in 28M accesses).
- **The read path.** Compute checks local cache → on miss, GetPage@LSN to a pageserver (page + LSN → page as of that LSN) → only on pageserver miss, fetch from object storage.
- **Tier caching.** Every tier caches what it fetches from the tier below — a deeper tier's cost is paid once, the next read stays local.
- **Pageserver internals.** Image layers (page snapshots at one LSN) + delta layers (WAL records across LSN ranges); GetPage@LSN collects deltas down to the first image and replays them — p90 under 1 delta per read, p99 ~6 after a change that creates base images more eagerly.
- **Why build on object storage.** Durability (S3-class 11 nines), cheap elastic storage with no provisioning, immutable addressable history (branching/instants as metadata ops), stateless compute, and one copy for transactions and analytics via LTAP.

## Details

### The lakebase architecture

Compute and storage are decoupled. The compute layer runs standard Postgres, keeping hot pages in a local cache and holding no durable state — it can start, stop, scale, or fail without putting data at risk. The storage layer owns correctness, durability, and history through three components: safekeepers replicate the WAL (a transaction commits once a quorum acknowledges; a Paxos-based protocol handles leader election and failover); pageservers turn WAL into pages (an LSM tree on local NVMe, with materialized history persisted to object storage asynchronously); and object storage holds the immutable long-term history that backs the pageservers — Postgres never reads it directly.

### The pageserver read math

A GetPage@LSN request walks down through layers, collecting the WAL records (deltas) for the page until it hits the first image of the page, then replays the collected deltas on top. The delta count is the read's cost measure — and fleet data shows p90 stays under 1 delta per GetPage (most requests served straight from an image, no replay) with p99 around 6 after a change that creates base pages more eagerly, putting images closer to the LSNs reads ask for.

### What object storage buys despite rarity of reads

The design's payoff list: durability that doesn't depend on any single machine; storage that grows with data with no disks to size; immutable, addressable history making branching and instant restores metadata operations (no data copies); stateless compute that scales to zero and restarts without moving data; and — once operational data lives in the lake — analytical engines reading the same copy through LTAP.

## References

- Original post: [Databricks Blog](https://www.databricks.com/blog/built-object-storage-served-cache)
