---
title: "Klaviyo가 Amazon MSK Express로 하루 30억 이벤트를 대규모로 처리하는 방법"
description: "Klaviyo가 RabbitMQ에서 Amazon MSK Express 브로커로 마이그레이션하여 이벤트 파이프라인을 확장한 방법"
tags: [source, aws-big-data, data-engineering, aws, kafka, msk, streaming, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express"
blog: aws-big-data
published_date: "2026-11-29"
---

# Klaviyo가 Amazon MSK Express로 하루 30억 이벤트를 대규모로 처리하는 방법

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express) · **게시일**: 2026-11-19

## 개요

Klaviyo(NYSE: KVYO)는 20만 개 이상의 브랜드가 고객 관계를 실시간으로 이해하고 대응하는 데 사용하는 자율적인 B2C(기업-소비자) 고객 관계 관리(CRM) 플랫폼입니다. Klaviyo가 보내는 모든 개인화된 이메일, SMS, 푸시 알림은 하루 약 30억 개의 이벤트를 수집하는 스트리밍 파이프라인에 의존합니다. 이러한 이벤트는 이메일 열람과 웹사이트 방문부터 구매 완료와 장바구니 이탈까지 다양합니다.

이 글은 Klaviyo가 RabbitMQ에서 Amazon Managed Streaming for Apache Kafka(Amazon MSK) Express 브로커로 마이그레이션한 과정을 공유합니다. 또한 Amazon MSK Express가 소규모 팀이 블랙 프라이데이/사이버 먼데이(BFCM) 2025 전에 이벤트 파이프라인을 확장할 수 있게 한 방법을 보여줍니다. Amazon MSK Express로 Klaviyo는 피크 기간 동안 227억 개 이상의 메시지를 전달했으며 전년 대비 크게 증가했습니다.

## 요구 사항

이벤트 파이프라인은 네 가지 까다로운 목표를 충족해야 합니다:

- **극단적인 폭주 흡수**: BFCM은 5일에 집중된 약 7배의 평소 이벤트 볼륨을 만듭니다.
- **하나의 파이프라인에서 두 SLO 클래스 처리**: 실시간 트리거(5초 SLO)와 분석 집계(20분 SLO)가 인프라를 공유하므로 느린 작업이 시간이 중요한 이벤트를 절대 지연시킬 수 없습니다.
- **데이터 손실 제로**: 모든 이벤트는 개인화된 마케팅을 이끄는 고객 상호작용이므로 아무것도 조용히 유실될 수 없습니다.

## 아키텍처 하이라이트

- **이벤트 게이트웨이 클러스터**: 모든 인바운드 이벤트(이메일 열람, 클릭, 사이트 활동, API 호출)의 진입점으로, 미국에서 express.m7g.4xlarge 브로커로 실행되며 EU에 두 번째 클러스터가 있습니다.
- **3계층 우선순위 토픽**: 이벤트는 각각 360개 파티션을 가진 우선순위 토픽(p10, p20, p30)으로 라우팅됩니다. 파티션 수는 브로커 수가 아닌 컨슈머 토폴로지에 의해 설정됩니다.
- **단계적 재시도 아키텍처**: 지수 백오프가 있는 5개의 재시도 지연 수준과 데드-레터 큐를 통해 어떤 이벤트도 조용히 유실되지 않습니다.

## MSK Express로 블랙 프라이데이 대비 확장

MSK Express 브로커로 소규모 팀은 BFCM 2025 전에 파이프라인을 확장했고 피크 기간 동안 227억 개 이상의 메시지를 전달했습니다 — 약 7배 폭주를 흡수하면서 두 SLO 클래스를 모두 건강하게 유지하고 이벤트를 하나도 잃지 않았습니다.

## 의의

- **RabbitMQ에서 Kafka로의 마이그레이션**: 고볼륨 이벤트 파이프라인을 위한 관리형 Kafka 서비스로의 마이그레이션 경로 입증
- **Express 브로커 경제성**: 소규모 팀이 피크 시즌 폭주를 견딘 인프라 운영
- **우선순위 기반 라우팅**: 시간이 중요한 이벤트를 굶기지 않고 공유 인프라에서 SLO 클래스 혼합
- **설계에 의한 복원력**: 재시도 계층과 데드-레터 큐가 데이터 손실 제로를 아키텍처 속성으로 만듦

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express](https://aws.amazon.com/blogs/big-data/how-klaviyo-processes-3-billion-daily-events-at-scale-with-amazon-msk-express)