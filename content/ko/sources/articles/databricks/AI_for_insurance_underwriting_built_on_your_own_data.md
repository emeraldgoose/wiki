---
title: "자체 데이터 기반 보험 underwriting AI"
description: "Databricks 금융 서비스용 Genie는 Underwriting Intelligence를 도입하여 보험 underwriting 팀이 자체 데이터를 분석하여 손실률, 요율 적정성, 축적 추적에 대한 더 나은 의사결정을 내릴 수 있도록 지원하는 AI 기반 도구입니다."
tags: [source, databricks, ai, insurance, underwriting, ko]
locale: ko
source_url: "https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data"
blog: databricks
published_date: "2026-12-23"
---

# 자체 데이터 기반 보험 underwriting AI

**원천**: [databricks](https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data) · **게시일**: 2026-12-21

## 개요

갱신 계획 주간입니다. underwriting 책임자는 명확한 답변이 필요합니다: 어떤 세그먼트가 성장하고 있는지, 기술적 가치보다 낮게 가격 책정된 부분은 어디이며, 어디서 손실이 누적(accumulating)되고 있는지입니다. 데이터는 시장 피드에 있는 것이 아니라 정책, 견적 및 청구 시스템에 있습니다. 수동으로 데이터를 모으는 데 며칠이 걸리며, 한 팀의 스프레드시트의 손실률이 다음 팀과 일치하지 않을 수 있습니다.

12월 10일, Databricks는 Genie for Financial Services를 출시했으며, 이는 Genie for Industries의 첫 번째 제품이며, 더 많은 산업이 뒤따를 것입니다. Genie는 Databricks의 데이터 스마트 AI 동료로, 거버넌스된 엔터프라이즈 컨텍스트를 기반으로 비즈니스 사용자를 위한 것입니다. Genie for Financial Services는 Genie Context Engines를 통해 은행, 보험사 및 자본 시장 기업의 핵심 워크플로우로 가져오며, 이는 검증된 산업 정의와 메트릭을 각 비즈니스 기능에 가장 중요한 데이터와 쌍을 이룹니다.

## 주요 내용 및 발견

- **금융 서비스용 Genie**: Genie for Industries의 첫 번째 제품으로, 보험사를 위한 특별히 설계된 Underwriting Intelligence를 포함하는 Genie Context Engine입니다.
- **데이터 기반 통찰력**: underwriting 책임자들은 Genie에게 손실률, 요율 적정성 및 축적에 대해 문의합니다. 답변은 자체 데이터에서 나오며, 선택적으로 라이선스 파트너의 데이터를 포함할 수 있습니다.
- **거버넌스된 분석**: 거버넌스된 메트릭 뷰와 예시 벤치마크 질문은 라이브 전에 데이터에서 답변을 테스트하고, 배포 후에는 모든 숫자를 소스 테이블로 추적합니다.
- **성능 추적**: 실시간 분석을 통해 새로운 비즈니스와 갱신 간의 격차를 좁히고 계획 달성도를 추적합니다.
- **가격 최적화**: 요율 변경 및 유지율이 하락하는 라인 및 무역 그룹을 찾아 갱신 시 가격을 조정하여 수익성을 유지합니다.
- **위험 예방**: 손실이 성숙하기 전에 기술적 가격보다 낮게 쓰여진 세그먼트를 포착하여 선제적 위험 관리를 가능하게 합니다.

## 구현 세부사항

보험 underwriting 팀은 이제 Genie의 AI 기능을 활용하여 다음을 수행할 수 있습니다:

1. **역사적 데이터 분석**: 다양한 세그먼트의 과거 성과를 검토 수동 분석으로는 보이지 않을 수 있는 트렌드를 식별합니다.
2. **가정 검증**: 거버넌스된 메트릭 뷰를 사용하여 가격 책정 및 위험에 대한 가설을 구현 전에 테스트합니다.
3. **축적 추적**: 다양한 비즈니스 라인에서 축적 패턴을 모니터링하여 잠재적 집중 위험을 식별합니다.
4. **벤치마크 성과**: 실제 데이터를 사용하여 산업 표준 및 내부 벤치마크와 성과를 비교합니다.
5. **결정 추적**: 모든 숫자와 통찰력이 원본 소스 테이블로 추적되어 투명성과 감사 가능성을 보장합니다.

## 보험 운영상의 이점

- **더 빠른 의사결정**: 수동 데이터 추출에 며칠이 걸리던 작업이 AI 기반 쿼리를 통해 실시간으로 이루어집니다.
- **일관된 메트릭**: 모든 팀과 시스템에 일관적으로 적용되는 하나의 손실률 정의.
- **오류 감소**: 스프레드시트 불일치 및 수동 계산 오류를 제거합니다.
- **선제적 관리**: 지속적인 모니터링을 통해 잠재적 문제가 주요 문제가 되기 전에 식별합니다.
- **데이터 거버넌스**: 민감한 보험 데이터에 대한 통제를 유지하면서 강력한 분석 기능을 제공합니다.

## 시작 방법

시스템은 보험사가 이미 가지고 있고 신뢰하는 데이터로 작동하도록 설계되었습니다. 효과적으로 작동하기 위해 제3자 데이터 라이선스가 필요하지는 않지만, 필요한 경우 추가 라이선스 데이터를 통합할 수 있습니다. 구현은 기존 데이터 인프라 및 거버넌스 프레임워크를 기반으로 합니다.

## 참고 자료

- 원본 기사: [https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data](https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data)
- 금융 서비스용 Genie 문서 및 구현 가이드