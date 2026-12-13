---
title: "Genie One에서 Computer, by DevRev로 사용 신호를 답변으로 바꾸기"
description: "Computer, by DevRev가 Databricks Marketplace의 MCP 서버로 Genie One에 합류한다. 150개 이상 시스템의 지식 그래프가 거버넌스 데이터 곁에 놓여 '사용량이 35% 왜 떨어졌나'가 근거 인용 답변과 범위 지정 권한, 감사 로그를 받는다."
tags: [source, databricks, genie, mcp, customer-success, agentic-ai, ko]
locale: ko
source_url: "https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one"
blog: databricks
published_date: 2026-12-14
---

# Genie One에서 Computer, by DevRev로 사용 신호를 답변으로 바꾸기

**원문**: [databricks](https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one) · **게시일**: 2026-12-10

## 개요

대시보드는 고객 사용량이 35% 떨어졌음을 보여 줄 수 있지만, 무언가가 고장 나서인지 고객이 일하는 방식을 바꾼 것인지는 말하지 못한다. 이야기의 그 부분은 다른 시스템, 즉 티켓과 이슈, 엔지니어링 업데이트에 살며, 이를 모으는 일은 대시보드와 티켓 시스템, 엔지니어, 스프레드시트 사이를 오가다 일주일을 보내는 과정이었다. Databricks Marketplace에서 MCP 서버로 제공되는 Computer, by DevRev가 그 문맥을 Genie One 안의 숫자 곁에 가져온다. Unity Catalog에 한 번 설치되면, 질문이 지표 뒤의 작업을 필요로 할 때마다 Genie가 호출한다.

Computer는 고객과 직원 요청을 종단간 처리하는 AI 동료다. CRM과 지원, ITSM, 티켓, 코드, 채팅 등 150개 이상의 기록 시스템을 단일 조직 지식 그래프로 지속 조율하고, 공유 기억이 사용자·팀·애플리케이션을 넘어 문맥을 보존한다. 그 MCP 서버가 이 살아있는 문맥을 Genie One에 노출해 질문이 낡은 스냅샷이 아니라 비즈니스의 현재 상태에서 답힌다.

## 핵심 내용

- 작업 예시가 곧 제안서다. Genie One이 승인된 사용 원천에서 Brightwater Health의 API 요청 35% 감소를 확인한다(총계, 변화, 두 기간 — 원인 추측 없음). 이어서 Computer의 MCP 서버가 계정의 실시간 작업을 꺼내온다. 열린 티켓(TKT-8, 웹훅 전달 30분 이상 지연), 소유자, 연결된 엔지니어링 이슈(ISS-14). 레이크하우스로 아무것도 내보내지 않고.
- 근거를 존중하는 추론: 에이전트는 웹훅 티켓이 없는 여섯 계정도 같은 폭으로 떨어졌고 Brightwater의 웹훅 트래픽이 불균등하게 떨어지지 않았음을 짚는다. 데이터가 연결을 확인도 배제도 하지 않으므로, 기록을 인용하며 그렇게 말하고 모호함을 가를 네 가지 구체적 다음 단계(일곱 계정의 공통점 조사, 이슈 소유자에게 특정 질문, 고객 계정 소유자 확인, 티켓 주간 업데이트 유지)를 제안한다.
- 가드레일: 모든 기록이 연결에 설정된 권한 범위 안에 있다. 에이전트는 DevRev에서 아무것도 바꾸지 않았다고 분명히 말하고, 환불이나 계정 변경 같은 인간 판단이 필요한 행동은 사람에게 남는다.
- 거버넌스: 접근은 Unity Catalog 권한을 통과하고 MCP 호출은 Databricks 감사 로그에 나타난다. 누가 언제 어떤 도구를 호출했는지 볼 수 있다.
- 보고된 효과: 팀이 측정된 변화에 같은 날 근거 인용 답변으로 대응한다. DevRev는 Computer가 IT 티켓의 최대 60%를 자동 처리하고 20만 실제 고객 질의 개념 증명(BILL)에서 70% AI 해결률을 보고한다.

## 상세

글에서 가장 가르침이 되는 부분은 3단계의 추론 규율이다. 상관이 주어진 에이전트(티켓 존재, 사용량 하락, 시기 겹침)는 인과를 서술하고 싶어진다. 예시는 대신 반대 검증을 걷는다. 티켓 없이 떨어진 다른 계정들, 불균등하지 않은 웹훅 트래픽. 그래서 근거는 진심으로 결론 미정이고, 에이전트는 인용과 함께 그렇게 말한 뒤 모호함을 가를 다음 단계를 제안한다. 답변 생성기와 분석가의 차이가 바로 이것이다. 근거를 넘어 결론짓기를 거부하면서도 결론을 실행 가능하게 만드는 것.

아키텍처 패턴도 레이크하우스 팀에게 주목할 만하다. 고객의 사용 데이터는 Databricks에 남고 티켓 문맥은 DevRev에 남는다. MCP 경계가 둘을 저장 시점의 병합이 아니라 질문 시점의 결합으로 유지한다. 티켓의 역방향 ETL 사본도 없고 낡은 스냅샷도 없다. 지식 그래프가 살아있는 결합 상대다. 권한은 Unity Catalog를 흐른다(MCP 서비스에 대한 EXECUTE, Unity Gateway의 도구별 노출 선택)며, 감사 궤적은 Databricks 로그에 쌓여 통합이 레이크하우스의 기존 거버넌스를 물려받고 병렬 거버넌스를 만들지 않는다.

팀별 표(사용 하락 뒤의 티켓을 읽는 고객 성공, 반복 연락 뒤의 알려진 이슈를 읽는 지원 리더십, 인시던트 뒤의 영향 계정을 읽는 엔지니어링)는 의도된 재사용을 보여 준다. 하나의 문맥 통합, 많은 분석 질문. 설정 이야기는 의도적으로 관리자 전용이다. Marketplace에서 설치, DevRev 인증, EXECUTE 부여, 노출 도구 선택. 비즈니스 사용자는 아무것도 구성하지 않는다.

## 참고 자료

- 원문: [databricks](https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one)
