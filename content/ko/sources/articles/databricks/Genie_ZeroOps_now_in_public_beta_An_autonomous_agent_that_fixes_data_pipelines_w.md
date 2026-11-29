---
title: "Genie ZeroOps, 공개 베타 출시: 8만 건 고객 이슈의 교훈을 담은 데이터 파이프라인을 수정하는 자율 에이전트"
description: "데이터 파이프라인 이슈를 감지, 조사, 검증, 해결하는 자율 에이전트, 공개 베타 출시"
tags: [source, databricks, data-engineering, ai-agents, data-quality, pipelines, ko]
locale: ko
source_url: "https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer"
blog: databricks
published_date: "2026-11-29"
---

# Genie ZeroOps, 공개 베타 출시: 8만 건 고객 이슈의 교훈을 담은 데이터 파이프라인을 수정하는 자율 에이전트

**원본**: [databricks](https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer) · **게시일**: 2026-11-19

## 개요

6월에 Databricks는 업스트림 스키마 변경이나 데이터 품질 이상 같은 데이터 파이프라인 이슈를 감지, 조사, 해결하는 자율 에이전트인 Genie ZeroOps를 소개했습니다. 수백 명의 고객과의 광범위한 비공개 프리뷰 테스트를 바탕으로, 데이터 팀이 이슈를 더 빨리 분류하도록 돕는 새 기능이 추가되었습니다 — 수신함 공유, 알림, 원클릭 PR 생성, 특정 회사 워크플로우를 따르는 사용자 정의 비즈니스 지시 추가 기능이 그것입니다. Genie ZeroOps가 이제 공개 베타로 제공되며, 워크스페이스 관리자가 워크스페이스 프리뷰 페이지에서 켤 수 있습니다.

데이터 엔지니어링 팀은 하루에 수천 개의 파이프라인을 관리하며 물살에 휩쓸리고 있습니다. 일부 파이프라인 실패는 찾고 고치기 쉽습니다 — 작업이 실패하고, 파이프라인 업데이트가 오류를 내고, 누군가 호출을 받습니다. 다른 것들은 조용합니다: 데이터는 계속 흐르지만 틀렸거나, 낡았거나, 불완전합니다.

## 8만 이슈에서 구축

- Genie ZeroOps는 8만 건이 넘는 고객 파이프라인 이슈에 대한 관찰로 구축되고 개선되었습니다.
- Unity Catalog, 메타데이터, 파이프라인 계보에 대한 직접 접근이 자율 해결 엔진을 구동합니다.
- 새로운 팀 협업 및 원클릭 PR 기능이 공개 베타에서 모든 워크스페이스가 활성화할 수 있게 라이브되었습니다.

## ZeroOps가 파이프라인 이슈를 분류하는 방법

- **감지**: 작업, 파이프라인, 테이블의 실패를 지속적으로 모니터링합니다. 작업 모니터링으로 경성 작업 실패와 데이터 품질 모니터링으로 조용한 데이터 신선도 및 완전성 문제를 모두 감지합니다.
- **조사**: 로그, 소스 코드, 테이블 메타데이터, 계보 전반에서 컨텍스트를 수집합니다. SQL 쿼리를 실행하여 근본 원인을 정확히 찾고, 수정을 추천하고, 다운스트림 영향별로 통찰의 우선순위를 정합니다.
- **검증**: 변경을 적용하기 전에 샌드박스에서 단위 테스트와 드라이 런으로 제안된 수정을 테스트하여 가설을 안전하게 검증합니다.

## FAQ 하이라이트

이 글은 일반적인 질문에 답합니다:

- **Genie ZeroOps가 내 파이프라인을 직접 변경할 수 있나요?**
- **ZeroOps는 어떻게 조용한 데이터 품질 문제를 감지하나요?**
- **ZeroOps는 Claude Code 같은 코딩 에이전트에게 실패 디버깅을 맡기는 것과 어떻게 다른가요?**
- **ZeroOps는 어떤 데이터를 읽고 어디서 처리되나요?**
- **ZeroOps가 예상된 실패에 대해 알림을 보내지 않게 할 수 있나요?**

## 의의

- **조용한 실패가 어려운 부류**: 신선도와 완전성 모니터링이 호출로 놓치는 것을 포착
- **샌드박스 검증 우선**: 수정이 프로덕션에 닿기 전에 테스트와 드라이 런으로 검증
- **조직 지식의 지시화**: 사용자 정의 비즈니스 지시가 회사 워크플로우를 에이전트에 인코딩
- **계보 기반 근본 원인**: Unity Catalog 메타데이터와 계보가 자율 조사를 실행 가능하게 만듦

## 출처

- **원본 기사**: [https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer](https://www.databricks.com/blog/genie-zeroops-now-public-beta-autonomous-agent-fixes-data-pipelines-lessons-80000-customer)