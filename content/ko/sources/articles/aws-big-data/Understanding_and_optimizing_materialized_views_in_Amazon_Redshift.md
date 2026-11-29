---
title: "Amazon Redshift의 머티리얼라이즈드 뷰 이해 및 최적화"
description: "Amazon Redshift 머티리얼라이즈드 뷰가 저장소와 리프레시 컴퓨팅을 빠른 읽기와 교환하는 방법과 최적화 방법"
tags: [source, aws-big-data, data-engineering, aws, redshift, performance, analytics, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon Redshift의 머티리얼라이즈드 뷰 이해 및 최적화

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift) · **게시일**: 2026-11-19

## 개요

분석 쿼리는 종종 동일한 비싼 조인과 집계를 반복하며, Amazon Redshift의 머티리얼라이즈드 뷰(MV)가 이 패턴을 최적화합니다. MV는 쿼리의 결과를 미리 계산하여 저장하므로 비싼 작업이 모든 읽기가 아닌 리프레시 시점에 발생합니다. 그렇지 않으면 대형 테이블을 스캔하고 집계해야 하는 쿼리가 저장된 결과의 빠른 조회가 됩니다.

그 속도에는 지속적인 비용이 있습니다. 모든 MV는 저장소를 소비하고, 모든 리프레시는 쿼리가 결과를 읽든 안 읽든 컴퓨팅을 소비합니다. 잘 사용되는 MV는 그 비용을 몇 배로 갚습니다. 끊임없이 리프레시되지만 읽히지 않는 MV는 절약하는 것보다 더 많은 비용이 듭니다. 소수의 쿼리를 위해 1억 행을 완전히 재계산하는 MV도 마찬가지입니다.

## 사전 요구 사항

- 하나 이상의 MV를 가진 Amazon Redshift 프로비저닝 클러스터 또는 Amazon Redshift Serverless 워크그룹.
- **sys:superuser 역할** 또는 **sys:monitor 역할** — 뷰가 클러스터나 워크그룹의 활동을 읽을 수 있어야 합니다. 없으면 뷰가 보고하는 리프레시와 쿼리 활동이 자신의 세션만 커버합니다. GRANT ROLE로 부여합니다.
- 비슈퍼유저(예: sys:monitor 사용자)의 경우 **MV가 포함된 각 스키마에 대한 USAGE** — SVV_MV_INFO가 사용자가 접근할 수 있는 스키마의 MV만 반환하기 때문입니다. GRANT USAGE ON SCHEMA로 부여합니다.

## 모니터링 뷰

이 글은 MV 관찰 가능성을 위한 시스템 뷰 세트를 가르칩니다:

- **상태 및 부실**: SVV_MV_INFO (현재 상태, 부실, 자동 리프레시 설정, 간격).
- **의존성**: SVV_MV_DEPENDENCY (MV-위- MV 관계).
- **리프레시 히스토리**: SYS_MV_REFRESH_HISTORY (리프레시 활동, 방법, 소요 시간).

## 외부 테이블의 머티리얼라이즈드 뷰 리프레시

이 글은 MV가 외부 테이블 위에 구축될 때 리프레시가 어떻게 작동하는지도 다루며, 이때 리프레시 비용과 부실이 네이티브 테이블과 다르게 작동합니다.

## 의의

- **MV 트레이드오프는 명시적**: 저장소 + 리프레시 컴퓨팅 대 읽기 속도 — 양쪽 모두 모니터링 필요
- **사용되지 않는 MV는 순수 비용**: 부실과 리프레시 히스토리가 아무도 읽지 않는 MV를 드러냄
- **의존성 인식**: MV-위-체인이 리프레시 비용을 곱합니다. SVV_MV_DEPENDENCY가 이를 노출
- **적정 크기의 리프레시**: 리프레시 방법과 소요 시간 히스토리가 증분 리프레시가 의도대로 작동하는지 보여줌

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift](https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift)