---
title: "다중 테넌트 시스템을 위한 공정하고 적응적인 입장 제어"
description: "Databricks의 Adaptive Admission Control(AAC). 통합 RPC 프레임워크 안의 구성 불필요 과부하 보호다. JVM 스케줄링 지연을 측정하는 Hiccup Sampler가 동시성을 조정하고 세마포어식 Admission Controller + Load Shedding Controller + Priority Gate가 테넌트 공정성을 지킨다. 한 과부하 사고에서 비가해 테넌트 가용성이 AAC 이전 유사 사고의 91.43% 대비 99.79%를 유지하고 p90 지연이 327ms에서 52ms로 떨어졌다."
tags: [source, databricks, ko]
locale: ko
source_url: "https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems"
blog: databricks
published_date: 2026-12-06
---

# 다중 테넌트 시스템을 위한 공정하고 적응적인 입장 제어

**원문**: [databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems) · **게시일**: 2026-12-04

## 개요

수백 마이크로서비스가 수천 테넌트를 서빙하는 Databricks의 대규모 공유 플랫폼은 테넌트 격리라는 근본 공학 과제를 안는다. 한 고객의 예기치 못한 트래픽 급증이나 자원 집약 연산이 공유 서비스를 타고 전파되어 다른 이들의 플랫폼 성능을 떨어뜨릴 수 있다. 분산 레이트 리밋(이전 글)이 1차 방어선과 기본 테넌트 격리를 제공하지만, 사전 정의 레이트 리밋은 실시간 프로세스 건강에 응답하지 못하고 실행 비용이 크게 다른 요청을 반영하지 못한다(한 테넌트 급증이나 열화된 레플리카도 과부하를 일으킬 수 있다).

보완재가 Adaptive Admission Control(AAC)이다. 통합 RPC 프레임워크에 직접 통합된 구성 불필요 안전장치로 프로세스 건강을 감시하고, 국소 동시성을 동적으로 조정하며, 과부하 아래 테넌트 공정성을 유지한다. JVM 서비스(Model Serving, AI Gateway, Genie)에 기본 켜져 있고 최근 AI Functions 등 Rust·Go·Python 서비스로 확장됐다. 생산 결과: 한 과부하 사고에서 비가해 테넌트 가용성이 99.79%를 유지했고(AAC 이전 유사 사고 91.43%), p90 지연은 327ms에서 52ms로 떨어졌다.

정적 한계가 실패하는 이유: (1) 요청 '개수'를 세지만 부하는 요청이 '무엇을 하는지'에 달렸다. 비싼 질의 하나가 싼 메타데이터 조회 수십 번만큼 CPU·메모리를 쓴다. 비싼 요청 폭발로부터 보호할 만큼 낮은 한계는 싼 트래픽을 불필요히 거절하고, 싼 트래픽을 받아들일 만큼 높은 한계는 소수의 비싼 요청이 한계에 닿지 않고 서버를 과부하시키게 한다. (2) 용량 고정 가정이다. GC 일시정지, CPU 스로틀링, 열화 노드, 느린 하류가 레플리카가 처리할 수 있는 양을 줄여도 사전 선택된 한계는 줄지 않는다. 두 경우 모두 요청이 대기하고, 클라이언트가 재시도하고, 느려짐이 의존 서비스로 퍼진다. AAC의 4원칙: 테넌트 공정성(과잉 부하 원천 격리, 타 테넌트 가용성 유지), 실시간 응답(각 프로세스 자체 국소 제어 루프, 중앙 서비스 네트워크 호출 배제), 구성 불필요(워크로드별 스레드 풀·동시성·큐 수동 조정 불필요), 작업 보존(불건강할 때만 공정 스로틀링, 건강한 서버는 스로틀하지 않음).

아키텍처는 인바운드 RPC 요청 경로에 앉아 요청마다 즉시 승인·대기·거절을 결정하며 4구성이 함께 일한다. Hiccup Sampler(백그라운드 스레드가 수 ms마다 JVM 스케줄링 지연, 즉 히컵을 측정, 제어 루프가 활성 동시성 한계를 조정 — 지연 증가 시 하향, 건강·한계 근접 시 상향), Admission Controller(활성 한계를 강제하는 세마포어형 구성, 허가증 있으면 승인, 없으면 부하 감축 경로), Load Shedding Controller(요청을 큐잉하는 [절단]), Priority Gate다. LinkedIn Hodor(JVM 스케줄링 지연을 과부하 신호로), Netflix concurrency-limits(적응 동시성 제어), Amazon 다중 테넌트 공정성(테넌트 정체성을 입장 제어의 일급 입력으로), WeChat DAGOR(서비스 경계를 넘나드는 트래픽 우선순위 전파), Meta Fail at Scale(큐 배수를 위한 CoDel)의 아이디어 위에 세워지고 Uber의 Cinnamon이 독립적으로 유사 아키텍처에 도달했다.

## 핵심 내용

- **간극.** 정적 레이트·동시성 한계가 프로세스 건강이나 요청 비용 이질성에 응답하지 못한다. 과부하가 재시도·의존 서비스를 타고 퍼진다.
- **4원칙.** 테넌트 공정성, 실시간 국소 제어 루프(중앙 호출 없음), 구성 불필요, 작업 보존(건강한 서버는 스로틀하지 않음).
- **메커니즘.** Hiccup Sampler(JVM 스케줄링 지연 → 동시성 한계 조정) + Admission Controller(세마포어) + Load Shedding Controller + Priority Gate — 통합 RPC 경로 안, 기본 켜짐.
- **결과.** 한 과부하 사고: 비가해 테넌트 가용성 99.79% vs 91.43%, p90 327ms → 52ms. JVM + Rust·Go·Python 서비스로 확장.

## 상세

### 왜 히컵 신호인가

과부하 신호는 국소적이어야 하고(중앙 호출 지연 예산 없음) 프로세스가 '지금' 실제로 처리할 수 있는 것을 반영해야 한다. JVM 스케줄링 지연(히컵)이 정확히 그것이다. 모든 요청 유형을 계측하지 않고도 프로세스 자신의 응답성을 직접 측정한다. 제어 루프의 양방향 조정(지연 시 한계 하향, 건강·한계 근접 시 상향)이 단순 보호가 아니라 적응이게 만드는 것으로, 작업 보존 원칙이다.

### 왜 공정성에 테넌트가 일급 입력인가

적응 동시성 단독(Netflix식)은 서버는 보호하지만 테넌트는 보호하지 않는다. 과부하 아래 감축 결정이 과잉 부하의 '원천'을 격리해야 한다. 테넌트 정체성을 입장 제어의 일급 입력으로 만드는 것(워크스페이스·계정 수준 입도, Amazon 다중 테넌트 공정성 연구에서 영감)이 과부하 보호를 테넌트 격리로 바꾸며, 99.79%의 비가해 테넌트 가용성이 그 설계의 측정된 결과다.

## 참고 자료

- 출처: [databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems)