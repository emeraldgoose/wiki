---
title: "Unity Gateway Insights 소개"
description: "Unity Gateway Insights는 Genie로 수백만 개 에이전트 트레이스를 비즈니스 데이터·온톨로지와 함께 자동 분석해 토큰 낭비를 찾아냅니다. 반복되는 MCP 오류, 단순 작업에 쓰이는 프론티어 모델, 공유 스킬로 만들 가치가 있는 반복 워크플로를 비용 순으로 보여줍니다."
tags: [source, article, databricks, unity-gateway, genie, observability, cost-management, ko]
locale: ko
source_url: "https://www.databricks.com/blog/introducing-unity-gateway-insights"
blog: databricks
published_date: 2026-12-08
---

# Unity Gateway Insights 소개

**원본**: [Databricks Blog](https://www.databricks.com/blog/introducing-unity-gateway-insights)

## 개요

AI 비용을 줄이려 할 때 팀들은 보통 예산 제한이나 저렴한 오픈소스 모델부터 검토합니다. 하지만 에이전트 트레이스를 분석하면 다른 절감 기회가 드러납니다. Databricks는 트레이스 분석에서 세 가지를 발견했습니다. 오프라인 리플레이 결과 Opus 4.8에서 Opus 5로 올려도 성능 이득이 없어 더 저렴한 4.8을 유지했고, 흔한 MCP 오류를 고쳐 연간 약 120만 달러의 비용을 회복했으며, 트레이스에서 단순 프롬프트가 비싼 모델로 향하는 것을 확인해 Smart Routing을 도입했습니다.

Unity Gateway Insights는 이런 조사를 제품으로 만든 것입니다. Genie가 수백만 개의 에이전트 트레이스를 여러분의 비즈니스 데이터·온톨로지와 함께 자동 분석해, 토큰이 낭비되는 지점 — 되풀이되는 MCP 오류, 비싼 프론티어 모델에서 돌아가는 단순 작업, 공유 스킬로 만들 가치가 있는 반복 워크플로 — 을 비즈니스 맥락 안에서, 다른 데이터와 같은 거버넌스 아래에서 보여줍니다.

## 핵심 내용

- 리포트는 AI Gateway > Observability > Insights에서 최근 1일, 7일, 30일 단위로 생성하며, 사람들이 무엇을 작업하는지와 어디서 비용을 아낄 수 있는지에 답합니다.
- 워크스트림 분석은 각 워크스트림의 세션 점유율과 토큰 점유율을 비교합니다. 세션은 10%인데 토큰은 35%인 워크스트림이 가장 먼저 볼 곳입니다.
- 낭비 유형별로 비용 규모 순으로 순위를 매기고, 각 발견 항목은 예시 세션으로 연결되며, 반복 워크플로에는 복사해 바로 쓸 수 있는 프롬프트를 제공해 공유 스킬로 전환하게 합니다.
- 리포트에 직접 질문을 최대 10개 추가할 수 있고, Genie와 대화를 이어갈 수 있습니다. 예컨대 이번 달 가장 많은 토큰을 낭비한 MCP 서버와 그 소유자를 물으면 바로 보낼 수 있는 버그 리포트가 됩니다.
- Databricks가 회수한 120만 달러는 MCP 서버의 작은 버그 일곱 개에서 나왔습니다. 낭비된 토큰 49.9만 달러와 에이전트를 기다린 엔지니어 시간 12,000시간이었고, 일곱 개 수정에 약 1시간이 걸렸습니다.

## 상세

- Insights가 보고하는 세 가지 낭비: MCP 오류·낭비(도구 호출이 실패하면 에이전트는 과제가 끝날 때까지 재시도·우회하므로 세션은 성공처럼 보이지만 재시도 비용을 모두 지불), 비효율적 모델 사용(프론티어 모델 세션의 과제 복잡도를 평가해 빠르고 단순한 세션을 세고, Smart Routing이 더 저렴한 모델로 보낼 수 있는 대상을 가림), 코드화할 가치가 있는 공통 워크플로(3개 이상 세션 또는 2명 이상 엔지니어에게서 반복되면 워크플로로 간주하며, 공유 스킬이 그 단계를 미리 제공).
- 이런 낭비를 찾으려면 모든 에이전트 세션의 모든 단계(입출력, 도구 호출, 서브에이전트, 중간 단계, 지연, 토큰 비용)에 대한 완전한 기록이 필요합니다. 독립형 게이트웨이는 통과하는 요청만 기록하므로 나머지는 직접 모든 코딩 에이전트를 계측해야 합니다.
- Insights가 독립형 게이트웨이로는 불가능한 네 가지에 의존합니다. 모든 에이전트 자동 트레이싱(ug CLI가 Claude Code, Codex, GitHub Copilot의 OpenTelemetry 트레이싱을 켜고, 트레이스는 Unity Catalog의 통제된 Delta 테이블인 통합 트레이스 테이블에 개방형 포맷으로 적재), 비즈니스를 아는 Genie(Genie Ontology로 프로젝트 명칭과 뉘앙스를 반영해 SQL을 작성·세션을 읽음), Databricks SQL의 수백만 트레이스 규모 처리, 기본 잠금(관리자가 Unity Catalog 권한과 행 필터로 접근을 허용하기 전에는 테이블 소유자만 조회 가능하며, Insights는 제자리에서 읽어 민감 데이터를 내보내지 않음).
- 시작 방법: Unity Gateway가 트레이스를 기록하도록 통합 트레이스 테이블을 설정하고, 팀이 ug CLI로 코딩 에이전트를 실행하게 한 뒤, AI Gateway > Observability > Insights에서 리포트를 생성합니다.
