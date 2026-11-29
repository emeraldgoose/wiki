---
title: "Amazon Kinesis Data Streams의 큐로 실시간 처리의 복잡성과 비용 줄이기"
description: "Amazon Kinesis Data Streams의 큐가 독립적 레코드 처리를 위한 큐 스타일 소비를 추가"
tags: [source, aws-big-data, data-engineering, aws, kinesis, streaming, queues, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon Kinesis Data Streams의 큐로 실시간 처리의 복잡성과 비용 줄이기

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams) · **게시일**: 2026-11-17

## 개요

팀은 Amazon Kinesis Data Streams를 사용하여 데이터를 한 번 수집하고 실시간으로 소비해야 하는 모든 애플리케이션이 사용할 수 있게 합니다. 그중 일부 애플리케이션은 관련 레코드를 순서대로 처리하며 각 결과를 이전 레코드 위에 쌓습니다. 다른 애플리케이션은 각 레코드를 독립적으로 처리합니다.

모든 주문 이벤트를 스트림에 기록하는 온라인 상점을 생각해 보세요. 한 애플리케이션은 가능한 사기를 잡기 위해 주문을 순서대로 처리합니다. 그 상태는 각 고객의 최근 주문 수입니다. 모든 주문으로 그 수를 업데이트하고 짧은 시간에 비정상적으로 많은 주문을 넣는 고객을 표시합니다(상태 저장 처리). 이행 애플리케이션은 각 주문을 독립적으로 처리하며 재고를 예약하고 배송을 시작합니다. 모든 레코드를 모든 워커에서 처리할 수 있는 자체 완결적 작업 단위로 취급합니다(상태 비저장 처리).

Kinesis Data Streams의 큐는 두 번째 부류의 애플리케이션을 위한 것입니다: 독립적으로 처리할 수 있는 레코드를 위한 큐 스타일 소비입니다.

## 큐 컨슈머 수명 주기

큐 컨슈머 루프는 3단계로 이루어집니다:

- **수신**: 애플리케이션이 ReceiveQueueRecords로 큐를 폴링하여 최대 10개 레코드의 배치를 받습니다. 수신한 각 레코드는 가시성 타임아웃이라는 기간 동안 다른 컨슈머 인스턴스에게 숨겨져 두 컨슈머가 같은 레코드를 처리하지 않습니다.
- **처리**: 애플리케이션이 레코드가 나타내는 작업(예: 한 주문의 재고 예약)을 수행합니다.
- **확인**: 완료되면 애플리케이션이 AcknowledgeQueueRecords를 호출하고 큐는 레코드를 다시 전달하지 않습니다. 컨슈머 인스턴스가 확인 전에 실패하면 가시성 타임아웃이 만료되고 다른 컨슈머가 레코드를 받을 수 있습니다.

## 큐 컨슈머와 스트림 컨슈머 사이의 선택

- **레코드 처리가 이전 레코드에 의존하는 경우** 사기 검사의 누적 카운트처럼 **스트림 컨슈머로 스트림을 직접 읽습니다**.
- **각 레코드가 엄격한 순서 요구 없이 독립적으로 처리될 수 있는 경우** 한 주문의 재고 예약처럼 **큐 컨슈머로 큐를 통해 레코드를 수신합니다**.

## 시작하기

- **첫 번째 큐 컨슈머 구축**: AWS SDK만으로 수신, 처리, 확인 루프, 롱 폴링 사용. TypeScript로 표시되며 AWS SDK가 있는 모든 언어에서 동일하게 작동합니다.

이 글은 또한 Kinesis Data Streams의 큐가 Amazon SQS와 어떻게 관련되는지, 최소 한 번 전달을 위해 컨슈머를 설계하는 방법을 다룹니다.

## 의의

- **한 번의 수집, 두 가지 소비 모델**: 상태 저장 스트림 컨슈머와 상태 비저장 큐 컨슈머가 단일 스트림 공유
- **더 간단한 상태 비저장 확장**: 큐 컨슈머가 파티션 할당 관리 없이 병렬화
- **최소 한 번 전달 의미론**: 가시성 타임아웃과 확인이 중복 처리 보일러플레이트를 대체
- **감소된 아키텍처 확산**: 독립 처리 워크로드가 더 이상 스트림 옆에 별도의 SQS 단계를 필요로 하지 않음

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams](https://aws.amazon.com/blogs/big-data/reduce-the-complexity-and-cost-of-real-time-processing-with-queues-in-amazon-kinesis-data-streams)