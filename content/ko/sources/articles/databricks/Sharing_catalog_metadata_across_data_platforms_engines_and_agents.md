---
title: "데이터 플랫폼, 엔진, 에이전트 전반의 카탈로그 메타데이터 공유"
description: "Apache Iceberg REST Catalog API의 카탈로그 레이블이 플랫폼, 엔진, 에이전트 전반의 메타데이터 교환을 가능하게 함"
tags: [source, databricks, data-engineering, iceberg, unity-catalog, metadata, ai-agents, ko]
locale: ko
source_url: "https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents"
blog: databricks
published_date: "2026-11-29"
---

# 데이터 플랫폼, 엔진, 에이전트 전반의 카탈로그 메타데이터 공유

**원본**: [databricks](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents) · **게시일**: 2026-11-24

## 개요

Databricks가 카탈로그 레이블 지원을 발표합니다 — Apache Iceberg REST Catalog API의 새로운 기능으로, 플랫폼, 엔진, 에이전트가 Iceberg REST 호환 카탈로그에 유지되는 비즈니스 목적, 소유권, 데이터 분류 같은 컨텍스트에 접근할 수 있게 합니다. 이 공유 컨텍스트가 데이터 및 AI 생태계 전반에서 탐색, 거버넌스, 에이전틱 워크플로우를 지원합니다.

카탈로그 메타데이터는 그것이 설명하는 데이터만큼 개방적이고 이식 가능해야 합니다. 기업이 개방형 레이크하우스 아키텍처에 더 많은 도구를 도입함에 따라, 사용하는 도구와 관계없이 모든 팀을 위해 데이터를 이해 가능하고 유용하며 안전하게 만드는 컨텍스트를 공유하는 공통 방법이 필요합니다.

## 핵심 사항

- 카탈로그 레이블이 Apache Iceberg REST Catalog API를 통해 테이블 및 열 수준 컨텍스트를 공유하는 표준 방법을 제공합니다.
- Unity Catalog가 이 표준을 구현하여 자체 태그를 모든 도구와 플랫폼이 소비할 수 있게 합니다.
- Databricks, Google Cloud, Salesforce, ClickHouse, Atlan, Collibra, DataHub, Immuta, Trust3 AI, PhoenixAI, Datastrato가 데이터 및 AI 생태계 전반의 카탈로그 메타데이터 교환 비전에 동참합니다.

## 카탈로그 레이블이 가능하게 하는 것

- **탐색 개선**: 카탈로그가 검색 결과에 비즈니스 도메인과 의도된 목적을 표면화하여 사용자가 스크워드에게 그 컨텍스트를 재작성해 달라고 요청하지 않고 관련 데이터를 식별하게 합니다.
- **에이전트에 더 나은 컨텍스트 부여**: 지원 이슈를 조사하는 에이전트가 domain=customer_support와 system.certification_status=certified를 사용하여 관련 데이터셋을 식별한 다음 열 레이블을 사용하여 케이스 요약을 찾을 수 있습니다.
- **분류를 정책에 연결**: 거버넌스 플랫폼이 민감도 레이블을 로컬로 정의된 마스킹 규칙에 매핑할 수 있으며, 수신 플랫폼이 해당 규칙을 구성하고 집행할 책임을 집니다.

## 태그 교환이 개방형 메타데이터 교환을 발전시킴

이 글은 카탈로그 레이블을 개방형 메타데이터 교환을 발전시키는 태그 교환 노력의 일부로 배치하고 Databricks가 카탈로그 레이블을 지원하는 방법을 설명합니다.

## 의의

- **메타데이터 이식성**: 컨텍스트가 도구, 엔진, 플랫폼을 가로질러 데이터와 함께 이동
- **에이전트가 거버넌스를 읽음**: 인증 상태와 도메인이 에이전트가 쿼리 가능한 컨텍스트가 됨
- **연합 집행**: 레이블이 분류를 전달하고, 각 플랫폼이 이를 로컬 정책 집행에 매핑
- **생태계 정렬**: 스택 전반의 벤더가 동일한 교환 표준을 구현

## 출처

- **원본 기사**: [https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents)