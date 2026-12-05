---
title: "Reaching for the right tool: A practitioner's guide to ad-tech data collaboration"
description: "A decision framework for ad-tech partnerships: name the business question, set a trust boundary, then choose the least complex mechanism — governed share, clean room, packaged clean room, Marketplace or app."
tags: [source, databricks, data-sharing, clean-rooms, partnerships, en]
locale: en
source_url: "https://www.databricks.com/blog/reaching-right-tool-practitioners-guide-ad-tech-data-collaboration"
blog: databricks
published_date: 2026-12-06
---

# Reaching for the right tool: A practitioner's guide to ad-tech data collaboration

**Source**: [Reaching for the right tool: A practitioner's guide to ad-tech data collaboration](https://www.databricks.com/blog/reaching-right-tool-practitioners-guide-ad-tech-data-collaboration) — Databricks Data + AI Foundations · **Published**: 2026-12-03

## Overview

Ad-tech data collaborations tend to get scoped as if every engagement required a clean room. The conversation is familiar: a partner asks for a cross-platform segment or a weekly performance feed, everyone nods, and eventually someone says "we're doing clean rooms". What was supposed to be a short project becomes a quarter-long procurement exercise with lots of infrastructure. The article's central claim is that this is usually the wrong starting point. Most ad-tech asks can be met with a governed share; a clean room earns its cost only when a collaboration needs a stronger boundary around both the data and the computation.

The practical method is to work backwards from the business question. Nearly every ad-tech collaboration maps to one of four questions — identity, audience, activation or measurement — and each has a different answer about what kind of mechanism is needed. A second axis decides the tool: what each side can safely reveal. If the recipient can be trusted with specific rows, columns or aggregates after filtering and masking, a governed share is sufficient; the sensitivity of the source dataset is not by itself the deciding factor. A clean room becomes relevant when neither party can disclose the raw data *and* both need to review the code that computes over the combined data. Those are two separate conditions; satisfying one is not enough.

The piece then maps the decision onto Databricks capabilities: governed sharing (Delta Sharing, now branded OpenSharing), standard collaborative clean rooms, packaged clean rooms for methods that must remain hidden, and the Marketplace and apps as distribution mechanisms rather than privacy tools. It also spends a section on operational mistakes — over-sharing, under-reviewing computation, and forgetting what happens after a result leaves the room.

## Key points

- **Start with the business question, not the product.** Identity, audience, activation, measurement each imply a different shape of collaboration, and naming the question first prevents an expensive default to a full clean-room build.
- **Decide the trust boundary in two steps.** First ask whether the recipient may see the specific rows or aggregates it needs; if yes, use a governed share. Only if the data cannot be disclosed on both ends *and* both parties must approve the computation does a standard clean room become the right tool.
- **Governed sharing is the lightest mechanism.** When teams can expose a masked or filtered view and trust the recipient with those permitted rows, a joint-compute environment adds nothing; a share also keeps the data in place and replaces one-off feeds that everyone later has to synchronize.
- **A packaged clean room is a different trust model, not a stronger one.** A standard room protects data by requiring both sides to approve the code; a packaged room protects a provider's method, which the partner deliberately cannot inspect and must therefore choose to trust.
- **Distribution is not privacy.** Marketplace listings and apps — including third-party apps that run in the installing team's workspace — multiply reach and usability; they do not change the confidentiality boundary of the underlying share or clean room.

## Details

### The business questions behind the requests

The framework begins with four recurring campaign lifecycle questions. Identity asks how much two audiences overlap or how records can be linked. Audience asks who resembles the best customers, so teams can find more of them. Activation asks whether a segment can reach a DSP or publisher on time without an awkward manual handoff. Measurement asks whether the campaign worked — lift, incrementality, or some measurable outcome. Each question points to a different kind of deliverable, which is why starting from the product is less reliable than starting from the question.

The article points out that many partnerships keep running on flat files: an S3 drop, a nightly SFTP job, a CSV arriving by email. Those feeds have kept teams running for years, and nothing here argues they must be replaced. But where a live share can replace a copy, the advantage is freshness: the data stays in place rather than being duplicated, and both sides work from the same current version. A recurring theme is that a low-friction option already exists; the article's argument is to recognize its limits rather than to force it into a shape it does not fit.

### The mechanism ladder

The first decision concerns trust, not distribution. The lightest mechanism is a governed share, which in current Databricks terms is the OpenSharing service that continues the Delta Sharing lineage. If the recipient can be authorized to see the particular rows or columns needed, the team can expose a dynamic view whose row filters and column masks decide what each partner sees. The same view can be updated as segments change, and partners can be attached or detached as contracts change without rebuilding the underlying pipeline. The article notes one technical caveat: shared materialized views generally require the partner to read them on Databricks serverless compute; otherwise the provider-compute path materializes a temporary copy first.

When neither party can disclose the raw records, a standard collaborative clean room is the next step. On Databricks, the room is generally available on all three clouds and currently supports up to ten collaborators per room. In the standard model, each side can read a notebook before approving it while the data itself remains private — collaborators see column names and types, not values. Approval is part of the security boundary, not paperwork. The approved computation writes to output tables; done properly, only aggregates above a threshold both sides agreed on leave the room. The same space can host compiled code such as JAR workloads and Python libraries when a team wants to keep its own method private, but that is still joint approval rather than a packaged service.

A packaged clean room solves a different problem: the provider's method is the product. The provider packages notebooks, compiled code and its own data; the partner sees notebook names but not the code or provider data, contributes its data and receives the answer. Without shared-output configuration, the provider never sees the result either. This is the right shape when one side offers a reusable method — an identity graph, an attribution model or a measurement recipe — to many partners. Standard rooms protect against disclosure of raw data; packaged rooms protect a method the consumer cannot inspect.

### Reading the boundary correctly

Two misapplications are worth naming. First, exposing raw PII does not by itself call for a clean room. What matters is whether the parties must compute together over records neither may disclose; a simple overlap measurement or a masked share can often do the job. Second, the article is careful not to treat the two-condition test as a universal rule: a packaged room can satisfy a different pattern of trust, where one party supplies a method and the other elects to trust it.

The framework also draws a clear line between privacy and reach. The Marketplace multiplies the number of partners a product can reach; an app multiplies the people and workflows that can use it. Neither replaces the trust analysis — a listing or an app runs on top of the same share or room, and inherits its boundary. The article suggests that when both sides only need an aggregate or an approved join, that can be delivered through a share without a joint environment at all.

### Operational discipline

The final section turns to failure modes, and the article groups them into three: exposing more data than intended, trusting computation without the right review, and forgetting what happens after a result exists. Which of these applies depends on the mechanism chosen; the controls are different for a share, a standard room and a packaged room.

For a share, the guidance is to curate the grain rather than to hand over a whole internal model, and to place row filters and column masks in the view itself. The article explains why that placement matters: some table-level controls do not survive sharing — a table with row filters or column masks may not be directly shareable, and attribute-based access policies do not travel to the recipient. The protection therefore has to be expressed in the shared object.

For computation, the emphasis is on reviewing what actually runs. In a standard clean room, approval is a key control, yet automatic approval is enabled by default for whoever is designated to run the other side's notebook; teams must decide who reviews and should not treat the existence of an approval button as the review itself. Output behavior deserves the same scrutiny: "only aggregates leave" is a design choice enforced by the approved notebook, not an automatic platform guarantee. With a packaged room, the consumer cannot inspect the provider's code, so the network egress policy matters even more; an overly permissive policy could let hidden code send consumer data elsewhere.

The operational advice extends to lifecycle. Clean-room output tables are readable by the notebook runner unless sharing is configured, and should be treated as retained for a limited window (the article cites 30 days). Apps add a setup surface: they declare external calls, data movement, resource scopes and admin-granted permissions, reside in the installing workspace, and may require allowlisted endpoints in restricted-egress environments. The article closes by arguing that expertise in building durable partnerships is not a reason to default to the most complex tool; the better design is to ask what each partner must learn or do, protect whatever must stay private, and then pick the mechanism — and the distribution channel — that fits.

## References

- Article: [Reaching for the right tool: A practitioner's guide to ad-tech data collaboration](https://www.databricks.com/blog/reaching-right-tool-practitioners-guide-ad-tech-data-collaboration) (Databricks Data + AI Foundations, published 2026-12-03; author Amelia Chu)
- Capability references: OpenSharing (formerly Delta Sharing), Databricks Clean Rooms, and the Databricks Marketplace
