---
title: "프라이빗 Amazon MQ for RabbitMQ를 위한 교차 리전 재해 복구 구축하기"
description: "프라이빗 Amazon MQ for RabbitMQ의 액티브-패시브 DR 패턴. Amazon MQ Private Networking(VPC Lattice + RAM + PrivateLink)이 스탠바이에서의 아웃바운드 프라이빗 경로를 만들고, RabbitMQ 페더레이션이 교차 리전 메시지를 끌어오며, 스탠바이 TTL 정책이 큐 크기와 중복 창을 제한한다."
tags: [source, article, huggingface, aws, data-engineering, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/build-cross-region-disaster-recovery-for-private-amazon-mq-for-rabbitmq"
blog: aws-big-data
published_date: 2026-12-07
---

# 프라이빗 Amazon MQ for RabbitMQ를 위한 교차 리전 재해 복구 구축하기

**원문**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/build-cross-region-disaster-recovery-for-private-amazon-mq-for-rabbitmq)

## 개요

프라이빗 Amazon MQ for RabbitMQ 브로커의 교차 리전 재해 복구(DR) 구성은 연결성 과제를 낳는다. 어느 브로커도 공개 엔드포인트가 없을 때 메시지를 어떻게 복제하는가? 프라이빗 브로커는 엔드포인트를 VPC 안에 두므로 두 AWS 리전 사이의 프라이빗 경로가 필요하다. Amazon MQ Private Networking이 연결성의 절반을 해결하고 — 나머지 절반은 복제이며, 글에서 다루는 RabbitMQ 전략으로 해결한다.

글은 Private Networking과 RabbitMQ 페더레이션, 스탠바이의 메시지 TTL(time-to-live) 정책을 결합한 액티브-패시브 DR 아키텍처를 안내한다. 도쿄(ap-northeast-1)의 프라이머리 브로커가 프라이빗 연결 위에서 시드니(ap-southeast-2)의 스탠바이 브로커로 비동기 복제한다. Private Networking은 세 AWS 서비스로 아웃바운드 연결을 수립한다. 목적지를 가리키는 VPC Lattice의 리소스 게이트웨이·리소스 구성, 구성을 공유하는 AWS Resource Access Manager(RAM), 그리고 AWS PrivateLink.

페더레이션에 관한 핵심 설계 통찰. 페더레이션 링크는 다운스트림 브로커에서 시작되어 업스트림에서 메시지를 당겨온다. 이 설계에서 스탠바이가 다운스트림이므로, Private Networking은 프라이머리를 목적지로 삼아 스탠바이 브로커에 구성된다.

## 핵심 내용

- **과제.** 프라이빗 브로커는 공개 엔드포인트가 없다. 복제에는 교차 리전 프라이빗 경로가 필요.
- **연결성.** Amazon MQ Private Networking. VPC Lattice 리소스 게이트웨이 + 리소스 구성, RAM으로 공유, 소스 브로커에 연결. 교차 리전 VPC 또는 Transit Gateway 피어링이 프라이머리 VPC로 트래픽 운반.
- **복제.** RabbitMQ 페더레이션. 스탠바이(다운스트림)가 프라이머리(업스트림)에서 당김. 페더레이션된 익스체인지에 게시된 메시지의 비동기 복사.
- **TTL의 역할.** 페더레이션은 승인을 복제하지 않는다 — 프라이머리에서 소비된 메시지가 스탠바이에 남아, 페일오버 뒤 중복을 예상해야 한다. 스탠바이 TTL이 큐 크기와 중복 창을 제한하고 복구 시점 목표(RPO)의 핵심 요인이다.
- **소비자 설계.** 소비자가 중복을 처리해야 한다. 멱등 처리 또는 처리된 메시지 ID 추적(DynamoDB, ElastiCache for Valkey).
- **전제.** 두 브로커가 RabbitMQ 4.3 + mq.m7g 인스턴스. 페더레이션 트래픽(TCP 5671 양방향)과 관리 접근(TCP 443)의 보안 그룹 규칙. 양방향 라우트·DNS를 지닌 교차 리전 피어링. 구성에 약 45~60분.

## 상세

### 연결성 절반

Private Networking의 경로는 스탠바이에서 바깥으로 흐른다. 스탠바이 브로커(VPC-B, 시드니)가 자기 리전의 VPC Lattice 리소스 게이트웨이에 도달하고, 교차 리전 피어링(또는 Transit Gateway 피어링)을 통해 프라이머리 브로커(VPC-A, 도쿄)로 전달된다. 방향이 중요한 두 이유. 페더레이션의 풀 의미론이 스탠바이가 연결을 시작하도록 명령하고(링크는 다운스트림에서 시작), 모든 VPC Lattice 자원과 AWS RAM 리소스 공유의 스탠바이 리전 배치가 공유 구성을 소비자 가까이 둔다. 보안 그룹이 트래픽을 양방향으로 인코딩한다 — 페더레이션용 시드니→도쿄 TCP 5671, 페일백 준비를 위한 선택적 역경로.

### 복제 절반과 그 정직한 한계

글은 페더레이션이 제공하지 않는 것을 명시한다. 승인이 복제되지 않으므로, 프라이머리에서 이미 소비된 메시지가 페일오버 뒤 스탠바이에 다시 나타난다. 이를 숨기는 대신 패턴이 답을 두 곳에 심는다. 스탠바이의 TTL 정책이 만료 후 복제된 메시지를 폐기해 — 큐 크기와 중복 창을 제한하고, RPO를 직접 결정한다(TTL이 소비와 일치하는 범위에서 잃을 수 있는 메시지의 거리다). 그리고 실제로 발생하는 중복을 소비자 계약이 처리한다. 멱등 처리 또는 처리 ID 저장소(DynamoDB / ElastiCache for Valkey).

### 운영 형태

안내가 종단간이다. 먼저 교차 리전 연결 검증(DNS 해석, TCP 5671, 피어링 상태), 리소스 게이트웨이·리소스 구성 생성, 공유·연결, 이어서 양 브로커에 RabbitMQ 페더레이션 구성과 복제 검증 — 11단계, 약 45~60분. RabbitMQ 공식 DR/HA 문서가 페더레이션이 DR에 할 수 있는 것과 없는 것의 깊은 다룸으로 인용된다.

## 참고 자료

- 원문: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/build-cross-region-disaster-recovery-for-private-amazon-mq-for-rabbitmq)
