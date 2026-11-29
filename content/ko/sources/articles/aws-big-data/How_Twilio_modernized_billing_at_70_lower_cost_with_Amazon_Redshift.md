---
title: "Twilio가 Amazon Redshift로 70% 낮은 비용으로 청구 시스템을 현대화한 방법"
description: "Twilio Commerce Platform 팀이 Amazon Redshift Serverless 기반으로 청구 파이프라인을 재구축한 방법"
tags: [source, aws-big-data, data-engineering, aws, redshift, billing, kafka, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift"
blog: aws-big-data
published_date: "2026-11-29"
---

# Twilio가 Amazon Redshift로 70% 낮은 비용으로 청구 시스템을 현대화한 방법

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift) · **게시일**: 2026-11-19

## 개요

이 글(Twilio의 Sean McKibben과 공동 작성)은 Twilio의 Commerce Platform 팀이 레거시 MySQL 시스템에서 AWS의 현대적인 데이터 아키텍처로 마이그레이션하여 청구 파이프라인을 현대화한 방법을 설명합니다. 새로운 청구 플랫폼은 Amazon Redshift Serverless 기반으로 구축되었으며, Amazon Managed Streaming for Apache Kafka(Amazon MSK)를 사용한 스트리밍 수집과 Amazon Aurora MySQL과의 Zero-ETL 통합을 갖추고 있습니다.

팀의 말을 빌리면: "Amazon Redshift와의 청구 변혁은 비즈니스가 이전에는 고려할 수 없었던 새로운 판매 방식을 제공할 수 있게 했습니다. 동시에 비용을 70% 줄이고 운영 오버헤드를 감소시켰다는 점이 이 접근법이 얼마나 강력한지 알려주었습니다."

## 레거시 시스템의 과제

레거시 MySQL 청구 시스템은 다음과 같은 문제를 겪었습니다:

- **처리 지연**: 백로그 해소에 때때로 수 시간이 걸렸습니다.
- **운영 취약성**: 잦은 ETL 실패로 엔지니어가 새 기능 전달보다 파이프라인 문제 해결에 더 많은 시간을 소비했습니다.
- **더 높은 인프라 비용**: 전달된 비즈니스 가치에 비해 과도했습니다. 또한 가격 모델의 소급 변경이나 복잡한 조직 수명 주기와 같은 기능을 원활하게 제공할 유연성이 부족했습니다.

## 새 아키텍처의 장점

- **서버리스 운영**: Amazon Redshift Serverless는 프로비저닝, 용량 계획, 페일오버 관리를 제거합니다. 컴퓨팅이 워크로드 수요에 반응해 자동으로 확장되어 수동 개입 없이 비용을 최적화합니다.
- **실시간 스트리밍 수집**: 청구 이벤트가 Amazon MSK를 통해 지속적으로 스트리밍됩니다. Amazon Redshift 스트리밍 수집은 거의 실시간으로 이벤트 데이터를 중간 스토리지 계층 없이 데이터 웨어하우스로 직접 전달합니다.
- **트랜잭션 무결성**: Amazon Redshift와 함께 직렬화 가능 격리를 사용하여 동시 워크로드에서 일관된 쿼리 결과를 제공하고, 그렇지 않으면 사용자 정의 조정 로직이 필요했을 데이터 이상을 방지합니다.

## 의의

- **70% 비용 절감**: 현대화가 기능을 개선하면서 그 자체로 비용을 정당화했습니다
- **Zero-ETL 패턴**: Aurora MySQL이 명시적 ETL 파이프라인 없이 Redshift에 통합됩니다
- **스트리밍 네이티브 청구**: 청구 이벤트가 배치가 아닌 지속적으로 흐릅니다
- **정확성이 곧 기능**: 직렬화 가능 격리가 청구의 데이터 이상 제로 요구를 해결합니다

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift](https://aws.amazon.com/blogs/big-data/how-twilio-modernized-billing-at-70-lower-cost-with-amazon-redshift)