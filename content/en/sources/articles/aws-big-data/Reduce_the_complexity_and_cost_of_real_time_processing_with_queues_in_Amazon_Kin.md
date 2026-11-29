---
title: "Reduce the complexity and cost of real-time processing with queues in Amazon Kinesis Data Streams"
description: "Queues in Amazon Kinesis Data Streams add queue-style consumption for independent record processing"
tags: [source, aws-big-data, data-engineering, aws, kinesis, streaming, queues, en]
locale: en
source_url: "https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams"
blog: aws-big-data
published_date: "2026-11-29"
---

# Reduce the complexity and cost of real-time processing with queues in Amazon Kinesis Data Streams

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams) · **Published**: 2026-11-17

## Overview

Teams use Amazon Kinesis Data Streams to ingest data once and make it available to every application that needs to consume it in real time. Some of those applications process related records in sequence, building each result on the records before it. Others process each record independently.

Consider an online store that writes every order event to a stream. One application processes the orders in sequence to catch possible fraud. Its state is a count of each customer's recent orders. It updates that count with every order and flags any customer who places an unusual number in a short time (stateful processing). The fulfillment application processes each order independently, reserving inventory and starting the shipment. It treats every record as a self-contained unit of work that it can process on any worker (stateless processing).

Queues in Kinesis Data Streams serve the second class of applications: queue-style consumption for records that can be handled independently.

## The Queue Consumer Lifecycle

The queue consumer loop has three steps:

- **Receive**: Your application polls the queue with ReceiveQueueRecords and gets a batch of up to 10 records. Each record it receives is hidden from other consumer instances for a period called the visibility timeout, so two consumers don't process the same record.
- **Process**: Your application does the work that the record represents, such as reserving inventory for one order.
- **Acknowledge**: When it finishes, your application calls AcknowledgeQueueRecords, and the queue doesn't deliver the record again. If the consumer instance fails before it acknowledges, the visibility timeout expires and another consumer can receive the record.

## Choosing Between a Queue and a Stream Consumer

- **Read the stream directly with a stream consumer** when handling a record depends on the records before it, as the fraud check's running counts do.
- **Receive records through a queue with a queue consumer** when each record can be handled on its own, without strict ordering requirements, as reserving inventory for one order can.

## Getting Started

- **Build your first queue consumer**: A receive, process, and acknowledge loop on the AWS SDK alone, with long polling. Shown in TypeScript, and it works the same in any language with an AWS SDK.

The article also covers how queues in Kinesis Data Streams relate to Amazon SQS, and how to design consumers for at-least-once delivery.

## Why This Matters

- **One ingestion, two consumption models**: Stateful stream consumers and stateless queue consumers share a single stream
- **Simpler stateless scaling**: Queue consumers parallelize without partition-assignment management
- **At-least-once semantics**: Visibility timeouts and acknowledgements replace duplicate-handling boilerplate
- **Reduced architecture sprawl**: Independent-processing workloads no longer need a separate SQS stage beside the stream

## Source

- **Original Article**: [https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams](https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams)