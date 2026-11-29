---
title: "Amazon MSK의 Standard 브로커에서 Express 브로커로의 인플레이스 업그레이드 발표"
description: "Amazon MSK가 완전 관리형 워크플로우로 Standard 브로커에서 Express 브로커로의 인플레이스 업그레이드 지원"
tags: [source, aws-big-data, data-engineering, aws, kafka, msk, streaming, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon MSK의 Standard 브로커에서 Express 브로커로의 인플레이스 업그레이드 발표

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk) · **게시일**: 2026-11-19

## 개요

Amazon Managed Streaming for Apache Kafka(Amazon MSK)가 이제 Standard 브로커에서 Express 브로커로의 인플레이스 업그레이드를 지원합니다. 인플레이스 업그레이드를 통해 기존 MSK 프로비저닝 클러스터를 완전 관리형 워크플로우로 Express 브로커로 현대화할 수 있으며, 전체 과정에서 애플리케이션 변경을 최소화하면서 고가용성을 유지하도록 설계되었습니다.

Express 브로커는 더 높은 처리량에서 향상된 안정성을 제공하고, 최대 20배 빠르게 확장되며, 표준 Apache Kafka 브로커보다 최대 90% 빠르게 복구됩니다. 인플레이스 업그레이드는 이러한 이점으로 가는 직접적인 경로입니다. 지금까지 Express 브로커 채택에는 클러스터 마이그레이션이 필요했지만, 인플레이스 업그레이드가 그 장애물을 제거합니다.

인플레이스 업그레이드를 통해 Amazon MSK는 기존 클러스터에 Express 브로커를 추가하고 토픽을 대신 이동시켜 클러스터 엔드포인트와 Kafka 토픽 오프셋을 모두 보존합니다. 파티션이 이동하는 동안 MSK는 전체 프로세스에서 가용성을 유지합니다.

## 사전 요구 사항 및 자격

업그레이드 전에 클러스터는 여러 요구 사항을 충족해야 합니다:

- **Kafka 버전 및 KRaft**: 클러스터가 이전 버전을 실행하거나 여전히 ZooKeeper를 사용하는 경우, 먼저 3.9로 업그레이드하고 ZooKeeper에서 KRaft로 마이그레이션해야 합니다. 업그레이드는 기존 Kafka 버전과 KRaft 구성을 Express 브로커에 유지합니다. 자세한 내용은 Amazon MSK의 인플레이스 ZooKeeper-KRaft 클러스터 업그레이드를 참조하세요.
- **3개 가용 영역**: 클러스터는 3개의 가용 영역에 걸쳐 배포되어야 합니다.
- **티어드 스토리지 미지원**: 티어드 스토리지가 활성화된 클러스터는 지원되지 않습니다.
- **토픽 구성 한도**: segment.ms는 최소 60,000밀리초 이상, max.message.bytes는 8MiB 이하로 설정되어야 합니다.

## 업그레이드 워크플로우

안내서는 다음을 다룹니다:

1. **토픽 이동 (제어 모드만)**: MSK가 제어된 순서로 토픽 파티션을 새 Express 브로커로 마이그레이션
2. **Express에서 애플리케이션 검증**: 전환 후 프로듀서와 컨슈머 동작 확인
3. **Amazon MSK에서 Express 브로커 시작하기**: 전환을 완료하고 Express 브로커에서 운영

## 의의

인플레이스 업그레이드 경로는 대규모로 Kafka를 운영하는 팀에 중요합니다:

- **클러스터 마이그레이션 불필요**: 새 클러스터를 구축하고 전환하는 대신 인플레이스로 현대화
- **엔드포인트 및 오프셋 보존**: 클러스터 엔드포인트와 Kafka 토픽 오프셋이 업그레이드 전체에서 안정적으로 유지
- **고가용성 유지**: 파티션 이동이 클러스터 가용성을 유지하도록 관리
- **Express 이점 직접 접근**: 더 빠른 확장(최대 20배)과 복구(최대 90% 빠름), 높은 처리량에서의 향상된 안정성

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk](https://aws.amazon.com/blogs/big-data/announcing-in-place-upgrades-from-standard-brokers-to-express-brokers-for-amazon-msk)