---
title: "Verana Health가 Databricks Genie로 임상 연구와 환자 치료를 가속한 방법"
description: "Verana Health가 Databricks Genie Agents 위에 Agent Claire for Life Sciences를 구축했다 — 검증 가능 산출물로서의 Research Plan, Unity Catalog 거버넌스, Declarative Automation Bundles를 통한 코드형 에이전트, 실시간 시각화 — DaaS 전달에서 대화형 임상 분석으로 이동했다."
tags: [source, article, huggingface, databricks, agents, ko]
locale: ko
source_url: "https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie"
blog: databricks
published_date: 2026-12-07
---

# Verana Health가 Databricks Genie로 임상 연구와 환자 치료를 가속한 방법

**원문**: [Databricks Blog](https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie)

## 개요

Verana Health는 원시 비정형 임상 데이터를, 생명과학 조직이 실세계 증거(RWE)를 만드는 데 도움이 되는 고품질 규제 등급 데이터셋으로 변환한다. 중심에는 Verana의 고유 플랫폼 VeraQ®가 있다. 25,000명이 넘는 임상의의 데이터를 수집·큐레이션해 Qdata를 만든다 — 완전한 환자 여정을 추적하는 질병 특화·연구 준비 완료 실세계 데이터(RWD) 데이터셋. Verana의 우위는 세계적 전문 레지스트리 — 미국안과학회 IRIS® 레지스트리와 미국비뇨의학회 AQUA® 레지스트리 — 의 비식별 종단 데이터에 대한 독점 접근이며, 고유 신경학·종양학 레지스트리를 유지하며 9,500만 건이 넘는 환자 기록을 통찰로 바꾼다.

Verana 고객의 문제. 생명과학 팀이 루틴 임상 질문 — 실현 가능성 카운트, 탐색적 코호트 분석, 연구 쿼리 범위 설정 — 을 데이터 과학자에게 의존했다. 일반 AI 도구는 이 간극을 닫지 못했다. 도메인 특수성 없이 부정확하고 재현 불가능한 결과를 돌려주었다. 타 클라우드 제공자 솔루션으로 도메인 특화 생명과학 에이전트를 만들려는 Verana의 초기 시도도 실패했다. 데이터의 복잡성과 문맥 인지 의미 계층 유지 노력이 연구자들이 신뢰할 수 없는 부정확·불일치 결과를 낳았고, 에이전트가 고도로 전문화된 임상 용어를 신뢰할 수 있게 해석하지 못했으며, 코드형 배포나 API를 통한 UI 내장 경로가 없었다.

해법. Databricks Genie Agents 위에 세워진 Agent Claire for Life Sciences. 연구자가 다양한 정교함의 대화형 질문으로 풍부한 RWD를 조회하고, 특화 임상 학습을 갖춘 에이전트가 실행 계획을 수립해 내장 임상 가드레일에 대해 평가한다. Genie Agents는 Genie Conversation API를 통해 Verana의 기존 제품 Qdata Explorer에 직접 통합된다.

## 핵심 내용

- **데이터 기반.** VeraQ®가 25,000명 이상 임상의의 데이터를 Qdata RWD 데이터셋으로 큐레이션. 독점 전문 레지스트리(AAO IRIS, AUA AQUA) + 신경학·종양학. 9,500만 건 이상 환자 기록.
- **간극.** 루틴 임상 질문이 데이터 과학자에 병목. 일반 AI가 부정확·재현 불가 결과. 타 클라우드 에이전트 시도가 의미 계층 유지·용어 해석·코드형/API 경로 부재로 실패.
- **Agent Claire.** 임상 가드레일을 지닌 RWD 대화형 조회. 문맥 인지 후속 질문, 완전 SQL·쿼리 가시성, 대화 이력, 자동 생성 차트. Genie Conversation API로 Qdata Explorer에 내장.
- **거버넌스.** Genie Agents가 Unity Catalog 등록 데이터와 권한 위에서 운영 — 사용자별 승인 접근. 응답이 큐레이션 데이터셋·예시 SQL·사업 정의·지표·조직별 지시에 접지.
- **Agent Mode.** 다단계 추론의 복합 AI. Research Plan(가설과 하위 과제를 밝히는 구별되고 검증 가능한 산출물)을 생성하고, 여러 쿼리를 실행·정제하며, 지식 저장소의 저자 정의 의미론에 접지된 발견·시각화·테이블의 구조화 보고서를 전달.
- **코드형 에이전트.** Declarative Automation Bundles가 Genie Agents를 정의·배포·버전 관리. 번들 변수 + 타깃별 구성이 카탈로그·스키마·웨어하우스를 적응시키며 같은 에이전트를 dev/staging/production으로 승격 — 임상 증거에 필수적인 동료 검토·변경 이력·재현성.
- **성과.** 셀프서비스 RWD 탐색이 인사이트 도달 속도를 가속. 인용과 기반 SQL이 딸린 보고서로 즉시 검증. 치료 패턴·비교 효과·안전 연구의 실시간 탐색. 임상시험 환자 식별.

## 상세

### 신뢰 산출물로서의 Research Plan

임상 설정에서 Agent Mode 설계의 가장 흥미로운 요소는 에이전트의 첫 출력이 Research Plan이라는 것이다. 쿼리가 실행되기 전에 가설과 하위 과제를 밝히는 구별되고 검증 가능한 산출물. 재현성이 규제 통화인 도메인에서 계획을 검사 가능하게 만드는 것이 에이전트를 블랙박스에서 검토 가능한 과정으로 바꾼다. 연구자가 발견을 신뢰하기 전에 틀을 검사할 수 있고, 최종 구조화 보고서가 직접 검증을 위한 인용과 기반 SQL과 함께 온다.

### 왜 타 클라우드 시도가 실패했는가

실패한 선행 시도에 대한 글의 기술이 유용한 부정적 결과다. 실패 모드는 의미 계층 유지(임상 용어의 문맥 인지 계층이 표류하고 깨짐), 전문 용어의 신뢰 불가 해석, 배포 경로 부재(코드형 없음, UI 내장 API 없음)였다. Genie의 우위가 생태계 깊이로 표현된다. 에이전트가 Unity Catalog 거버넌스를 직접 상속하고 문서화된 Conversation API로 통합된다 — 실패한 시도에 없던 두 가지.

### 임상 요구사항으로서의 거버넌스

거버넌스 이야기가 기업적 사치가 아니라 임상적 필수로 배치된다. Unity Catalog 권한이 각 사용자가 승인된 데이터만 보게 하고, 큐레이션 데이터셋과 저자 정의 의미론에의 접지가 답변을 일관되고 신뢰할 수 있게 유지하며, 코드형 에이전트 파이프라인(환경별 카탈로그·스키마·웨어하우스를 지닌 번들)이 임상 증거 워크플로가 요구하는 동료 검토·변경 이력·재현성을 준다 — 접근 통제를 훼손하지 않고 검증된 에이전트를 환경에 걸쳐 승격한다.

## 참고 자료

- 원문: [Databricks Blog](https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie)
