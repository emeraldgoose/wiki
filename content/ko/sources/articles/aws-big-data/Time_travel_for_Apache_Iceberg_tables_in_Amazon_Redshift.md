---
title: "Amazon Redshift의 Apache Iceberg 테이블 시간 여행"
description: "Redshift가 AS OF TIMESTAMP 절로 Iceberg 과거 스냅샷을 질의한다. 버전 칼럼, 예약 테이블 복사, 분리 엔진 워크로드를 하나의 SQL 절로 대체해 추세 분석·감사·재현성에 쓴다."
tags: [source, aws-big-data, redshift, iceberg, time-travel, sql, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/time-travel-for-apache-iceberg-tables-in-amazon-redshift"
blog: aws-big-data
published_date: 2026-12-14
---

# Amazon Redshift의 Apache Iceberg 테이블 시간 여행

**원문**: [aws-big-data](https://aws.amazon.com/blogs/big-data/time-travel-for-apache-iceberg-tables-in-amazon-redshift) · **게시일**: 2026-12-11

## 개요

웨어하우스 테이블은 하나의 질문에만 잘 답한다. 지금 무엇이 참인가. 팀이 지난주 월요일의 참, 즉 주말 기준 대기 주문이나 지표 추세, 모델을 만든 입력이 필요한 순간 테이블을 덮어쓰던 갱신은 이미 그것을 지워 버렸다. Amazon Redshift가 Apache Iceberg 테이블에 대해 그 간극을 AS OF TIMESTAMP 절로 메운다. 테이블 참조 뒤에 이 절을 붙이면 Redshift가 그 시각에 유효했던 Iceberg 스냅샷을 읽는다.

Iceberg는 이미 모든 테이블 변경을 만료될 때까지 보존되는 스냅샷으로 기록한다. 새 절은 Redshift가 그 스냅샷을 직접 읽게 한다. 글은 팀이 지불해 온 대안들을 짚는다. 각각이 비용 드는 우회이기 때문이다. 버전 칼럼(valid_from/valid_to)은 이력을 보존하지만 테이블을 계속 키우고 모든 파이프라인과 질의가 칼럼을 올바르게 다루도록 강요한다. 예약 복사는 되돌아보는 입자도를 복사 주기로 제한하고 몇 행만 바뀌어도 테이블 전체를 다시 저장한다. 엔진 분리(Redshift는 현재, Athena는 과거)는 중복을 피하지만 시간이 지나면 논리가 갈라지는 두 질의 경로를 유지한다. 셋 모두 이력이 필요해지기 전에 미리 세팅해야 하며, 재구성이 곧 본질인 재무 보고, ML 재현성, 감사 추적에는 팔기 어려운 조건이다.

## 핵심 내용

- 문법: Iceberg 테이블 참조 뒤의 AS OF TIMESTAMP. 타임스탬프 리터럴(없으면 세션 시간대) 또는 리터럴·캐스트·연산자·IMMUTABLE/STABLE 내장 함수만 쓸 수 있는 괄호 식을 받는다.
- 스냅샷 선택: Redshift가 지정 시각에 유효한 스냅샷을 찾아 읽는다. 스냅샷은 테이블 보존 정책의 만료까지 이용 가능하다.
- 순수 SQL의 추세 질의: 같은 집계의 UNION ALL 사슬에서 각 분기가 자신의 AS OF TIMESTAMP(DATE_TRUNC('week', SYSDATE) - INTERVAL 'n weeks')를 쓰면, 추가 칼럼이나 사본 없이 한 질의로 주차별 카운트가 나온다.
- 대체된 우회: 버전 칼럼, 예약 테이블 복사, 엔진 분리형 과거 질의. 각각 저장·엔지니어링·운영 복잡도를 필요가 알려지기 전에 치러야 했다.
- 활용처: 재무 보고, ML 재현성, 감사 추적. '특정 날짜에 이것이 어떻게 보였나'가 질문인 모든 곳.

## 상세

주목할 설계 결정은 이력이 사는 곳이다. 어디에도 새로 살지 않는다. Iceberg의 스냅샷 메커니즘이 이미 모든 커밋을 보존하고, Redshift의 기여는 읽기 측 통합이다. 그래서 과거 분석이 테이블의 기존 보존 정책과 접근 모델을 물려받는다. 추세 예시에 스키마 변경이 필요 없는 이유다. 현재 상태 집계와 같은 질의 형태에 분기마다 타임스탬프 절이 붙을 뿐이다. DATE_TRUNC('week', SYSDATE)가 세션 시간대로 각 기준점을 계산하고, 각 분기는 자신의 기준점 이전에 커밋된 데이터만 읽는다. 끊임없이 갱신되는 테이블에서도 주차 비교가 잘 정의되는 이유다.

시간대 의미론이 운영상 중요하다. 영역 없는 리터럴은 세션 시간대로 읽히고, 식은 일관되게 평가될 수 있도록 불변이거나 안정적이어야 한다. 날짜 기준 재구성 로직을 이월하는 팀은 둘 다 신경 써야 한다. 조용한 시간대 드리프트가 시간 여행의 전형적 버그다.

플랫폼 팀에게 이 절은 이전에는 엔지니어링이 필요했던 세 패턴의 만들기 대 사기 계산을 바꾼다. 유한한 되돌아보기 창(일 단위 질문을 위해 월요일 복사를 두지 않는다), 교차 엔진 일관성(흘러가는 Athena/Redshift 논리 분리가 없다), 감사 재구성(미리 설계한 테이블별 버전 칼럼이 없다). 이력 깊이의 손잡이는 Iceberg 스냅샷 만료로 옮겨간다. 이력의 깊이가 아키텍처적 약속이 아니라 테이블별 저장 비용 결정이 된다는 뜻이다.

## 참고 자료

- 원문: [aws-big-data](https://aws.amazon.com/blogs/big-data/time-travel-for-apache-iceberg-tables-in-amazon-redshift)
