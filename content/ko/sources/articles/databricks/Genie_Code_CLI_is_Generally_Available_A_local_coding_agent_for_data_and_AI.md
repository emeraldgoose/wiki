---
title: "Genie Code CLI 정식 출시: 데이터와 AI를 위한 로컬 코딩 에이전트"
description: "데이터브릭스가 Genie Code CLI를 정식 출시했습니다. 로컬 터미널에서 파일을 편집하고 명령을 실행하면서, Genie 온톨로지와 Unity Catalog 권한 체계 위에서 애픕과 파이프라인, 모델을 만들고 배포하는 에이전트입니다."
tags: [source, databricks, data-engineering, ai-engineering, ko]
locale: ko
source_url: "https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai"
blog: databricks
published_date: 2026-12-11
---

# Genie Code CLI 정식 출시: 데이터와 AI를 위한 로컬 코딩 에이전트

**원문**: [databricks](https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai) · **게시일**: 2026-12-10

## 개요

데이터브릭스는 Genie Code CLI를 일반적으로 사용할 수 있는(generally available) 제품으로 내놓았다. 이 에이전트는 워크스페이스 UI 안이 아니라 개발자의 터미널에서 실행되며, 로컬 파일 편집과 명령 실행, 데이터 조회, 그리고 앱·파이프라인·모델 같은 Databricks 리소스의 생성과 배포를 맡는다. 사용자가 직접 타사 에이전트를 조합할 필요가 없도록, Databricks가 미리 작성해 둔 스킬과 워크스페이스의 비즈니스 컨텍스트가 기본 장착된 상태로 제공된다는 점이 핵심이다.

한 번의 프롬프트로 작업이 끝까지 이어질 수 있다. 게시글의 예에서는 Genie Code CLI가 로컬 파일을 정리하고, 업로드한 데이터를 Unity Catalog의 테이블로 등록한 뒤, 최종 사용자용 대시보드까지 만든다. 이 과정에서 에이전트는 데이터, 대시보드, Unity Catalog 객체를 다룰 때 회사가 기대하는 방식을 담은 Databricks 공식 스킬을 참조했다. 덕분에 코드가 문법적으로는 멀쩡하더라도 엉뚱한 테이블을 조인하거나 '활성 고객' 같은 지표를 잘못 정의하는 실패를 줄일 수 있다.

## 핵심 내용

- **별도의 모델 구독이 필요 없다.** Genie Code CLI는 Unity Gateway를 통해 최신 모델을 사용하며, 워크스페이스의 Genie Code와 동일한 계정과 예산으로 과금된다. 사용자별로 좌석을 따로 구매하지 않아도 된다.
- **비즈니스 맥락이 기본 제공된다.** 에이전트는 Genie 온톨로지를 활용하므로, 자연어 질문에 대해 인증된 테이블과 지표 정의, 업무 규칙에 근거한 답과 데이터 출처 인용을 돌려준다.
- **사용자 신원 기준으로 통제된다.** 워크스페이스에서 수행되는 모든 작업은 호출한 사용자의 Databricks 권한을 그대로 따르고, Unity Catalog 권한도 계속 적용된다. 반면 로컬 머신에서 실행되는 파일 편집이나 셸 명령은 Databricks의 거버넌스 범위 밖에 있다.
- **스킬 계층이 함께 제공된다.** Databricks가 튜닝하고 구성한 지침이 에이전트의 기본 동작에 녹아 있고, 같은 스킬을 다른 코딩 에이전트에도 재사용할 수 있다. 데이터 탐색, SQL 작성, 문서화의 방식이 도구가 달라져도 일관되게 유지된다.
- **워크스페이스 단위 비용 관리.** 사용량은 Unity Gateway를 통해 집계되며, `system.billing.usage` 테이블에 `usage_metadata.genie.surface = GENIE_CODE_CLI` 형태로 남는다. 관리자는 기존과 동일한 예산 화면에서 지출을 귀속시킬 수 있다.

## 상세

이전까지 로컬에서 AI 보조를 받아 개발하려면 여러 항목을 따로 조합해야 했다. 에이전트 제공자를 고르고 별도의 엔터프라이즈 구독을 관리하는 일, 접근 권한과 예산 정책을 정하는 일이 각각 분리되어 있었고, 머신마다 스킬과 Model Context Protocol 서버를 설치한 뒤 모델이 바뀔 때마다 이를 갱신해야 했다. Genie Code CLI는 이런 조립 작업을 없애는 대신, 필요한 지침과 연결 설정을 제품에 내장했다.

이 에이전트는 로컬과 워크스페이스 양쪽에 걸쳐 쓸 수 있을 때 진짜 위력이 나온다. 로컬에서는 파일을 편집하고 명령을 실행하고, 워크스페이스에 대해서는 쿼리를 날리고 리소스를 빌드하고 배포한다. 또한 코드를 생성하기 전에 어떤 테이블을 써야 하는지, '활성 고객'을 어떻게 정의하는지 같은 질문을 먼저 던지기 때문에, 에이전트 기반 데이터 작업에서 가장 흔한 실패 지점인 '문법은 맞지만 데이터가 틀린 결과'를 크게 줄일 수 있다.

플랫폼 팀이 눈여겨볼 세부 사항도 두 가지 있다. 첫째, Windows에서는 지원되는 Windows 11 기기를 기준으로 Microsoft Execution Containers(MXC)가 기본 격리 계층으로 쓰인다. MXC를 쓸 수 없거나 정책·네트워크 설정 때문에 막힌 경우에는 설정된 Windows 샌드박스나 읽기 전용 권한으로 자동 폴백한다. 둘째, 서비스 지역은 워크스페이스가 위치한 지역과 '워크스페이스 지오그래피 내 지정된 서비스 데이터 처리 강제' 설정 여부에 달려 있다. Genie Code CLI가 제공 지역에서 지정된 서비스(Designated Service)로 분류되기 때문이다. macOS, Linux, Windows를 모두 지원한다.

게시글은 이 밖에 두 가지 다음 단계도 예고한다. 워크스페이스 UI에서 이미 제공되는 것과 같은 자동 노력 수준을 포함해, 모델과 노력 수준 사이를 전환하는 기능이 추가될 예정이며, 여러 에이전트 세션을 한 곳에서 운영·공유하는 메타 하네스인 Omnigent와의 연동도 계획되어 있다. 지금 도입하는 팀을 위한 실질적 조언은 새 계정을 하나 더 만드는 대신 기존 Genie 예산과 Unity Catalog 권한에서 출발하라는 것이다. 비용 기록이 재무·플랫폼 팀이 보는 청구 테이블에 그대로 쌓이므로, 사용량 추적을 별도로 설계할 필요가 없다.

## 참고 자료

- 제품 안내: [Genie Code CLI 소개](https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai)
