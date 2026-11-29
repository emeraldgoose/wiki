---
title: "Genie One 정확도: 큐레이션된 에이전트가 거버넌스된 컨텍스트를 필요로 하는 이유"
description: "큐레이션된 Genie 에이전트와 Unity Catalog의 거버넌스된 비즈니스 컨텍스트가 텍스트-to-SQL 정확도를 높이는 방법"
tags: [source, databricks, data-engineering, ai-agents, text-to-sql, governance, ko]
locale: ko
source_url: "https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context"
blog: databricks
published_date: "2026-11-29"
---

# Genie One 정확도: 큐레이션된 에이전트가 거버넌스된 컨텍스트를 필요로 하는 이유

**원본**: [databricks](https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context) · **게시일**: 2026-11-19

## 개요

Finance와 Underwriting에게 2024년에서 2025년 사이 손실 비율이 개선되었는지 물으면 둘 다 옳은 상충하는 두 답을 받게 됩니다. 이 테스트를 위해 구축한 가상의 상용 자동차 보험사에서 Finance는 8.2퍼센트포인트 악화를, Underwriting은 1.5퍼센트포인트 개선을 보고했습니다. 어느 쪽도 틀리지 않았습니다. Finance는 재보험 순 캘린더 연도를 추적하므로 오래된 청구에 대한 불리한 준비금 변동이 오늘의 숫자에 나타납니다. Underwriting은 보험 연도, 재보험 총액, 재앙 제외를 엄격히 봅니다. 그것이 가격 결정의 기반이기 때문입니다.

SQL이 완벽하게 옳아도 묻는 사람에게 맞지 않는 답을 생성할 수 있습니다. 과제는 같은 용어에 여러 의미가 있을 때 어떤 비즈니스 정의를 적용할지 아는 것입니다.

## 테스트 설정

가상 보험사에 대한 125개 질문에서 3가지 구성이 비교되었습니다:

- **테이블만**: Unity Catalog에 에이전트와 거버넌스 컨텍스트 없음.
- **큐레이션된 에이전트**: 각 에이전트가 자기 팀의 정의, 비즈니스 규칙, 문서를 보유.
- **거버넌스 계층, 에이전트 없음**: Unity Catalog의 Metric Views, 인증, 도메인, 하위 도메인, 페이지. Genie 에이전트 없음.

## 발견

- Databricks Genie One은 큐레이션된 Genie 에이전트를 모델링된 지식 — Unity Catalog에서 정의된 거버넌스된 비즈니스 컨텍스트 — 과 함께 사용할 때 가장 정확합니다.
- 에이전트와 거버넌스 계층은 서로 다른 문제를 해결합니다. Metric Views, 도메인, 하위 도메인, 페이지는 Genie One이 부족 지식에 의존해야 했을 정의 질문에 답하게 하고, 에이전트는 정적 정의가 커버하지 못하는 질문에 필요합니다.
- 각 비즈니스 측정치를 인증된 Metric View에서 한 번 정의하고 페이지로 언제 적용되는지 설명합니다. 별도의 변경 테스트에서 하나의 Metric View와 그 페이지를 업데이트하면 관련된 12개 Genie One 답이 모두 새 정의로 이동했습니다 — 한 곳에서 고침.

## 의의

- **정의 정확성이 SQL 정확성을 앞섬**: 텍스트-to-SQL 정확도의 어려운 부분은 올바른 비즈니스 정의
- **거버넌스 컨텍스트의 확장성**: Metric View에서 한 번 고친 정의가 모든 답으로 전파
- **에이전트와 거버넌스 계층은 상호 보완적**: 정적 정의가 정의 질문에 답하고, 에이전트가 나머지 처리
- **부족 지식이 모델링된 지식으로**: 페이지와 인증이 분석가의 머리에 살던 것을 포착

## 출처

- **원본 기사**: [https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context](https://www.databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context)