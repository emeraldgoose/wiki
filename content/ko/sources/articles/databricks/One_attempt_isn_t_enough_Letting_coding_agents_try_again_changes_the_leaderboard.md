---
title: "한 번 시도로는 부족하다: 코딩 에이전트에게 다시 시도하게 하면 리더보드가 바뀐다"
description: "Databricks의 Try Again 평가. 실패 시 에이전트가 고수준 피드백(몇 개 검사를 통과했는지만, 무엇이 왜 실패했는지 아님)과 같은 작업공간에서 최대 5회 시도를 받는다. 순위가 바뀌고(원샷에서 Sonnet 5가 GPT-6 Sol을 ~10포인트 리드, GPT-6 Sol이 역전), SWE-bench-Live에서 해결률 55–67%, Databricks Bench V2에서 8–23% 상승하며, 성공적 자기 교정과 잘못된 가설 심화를 모두 노출한다."
tags: [source, databricks, ko]
locale: ko
source_url: "https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard"
blog: databricks
published_date: 2026-12-06
---

# 한 번 시도로는 부족하다: 코딩 에이전트에게 다시 시도하게 하면 리더보드가 바뀐다

**원문**: [databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard) · **게시일**: 2026-12-03

## 개요

코딩 에이전트가 소프트웨어 엔지니어링의 대규모 생산성 배수자가 됐다. Databricks에서 엔지니어당 병합 PR이 에이전트 코딩 도구 보급과 함께 2년간 약 5.3배로 뛰었다. 에이전트가 소프트웨어 구축 방식의 중심이 되면서 더 나은 측정이 중요하다. 특히 연구팀이 Genie(데이터 기반 과제용 AI 경험)와 Unity AI Gateway의 Smart Routing(코딩 과제용 자동 모델 선택)을 반복 개선하는 Databricks에서는 더욱 그렇다. 대부분의 평가는 단일 턴 실행만 측정한다. 에이전트에게 코드베이스·환경·테스트·프롬프트를 주고 첫 시도로 채점한다. 원샷으로 풀 수 있는 것이지 첫 시도가 실패했을 때의 회복 능력은 아니다. 실제로 개발자는 에이전트에게 작업 수정을 상시 요청한다.

그 회복 행동을 규모 있게 평가하려면 보통 두 번째 에이전트가 맞춤형 다중 턴 비평을 만드는 맞춤 시뮬레이터가 필요하다. 추가 복잡성과 새 실패 양상(피드백이 정답을 새거나 변동·편향을 주입)이다. 대신 더 간단한 접근, 'Try Again' 평가를 시험한다. 모델 해법이 테스트를 통과하지 못하면 정확히 이것을 준다. "정확하지 않다, 다시 시도하라. Y개 검사 중 X개 통과." 몇 개를 통과했는지는 말하지만 어느 것이 왜 실패했는지는 말하지 않는다. 아직 틀렸다는 것만 아는 사용자처럼. 같은 작업공간에서 이전 해법에서 이어지는 최대 5회 시도, 성공 또는 소진으로 종료, 누적 해결률(처음 N회 안 완료율)을 보고한다.

벤치마크: SWE-bench-Live(정답 패치가 3회 독립 실행에서 통과한 97개 큐레이션 과제, 불안정·채점 불가 제거)와 사내 Databricks Bench V2(사내 코딩 에이전트 사용에서 만든 100과제, 프롬프트 + 저장소 커밋·작업공간 파일 환경 + 루브릭)다.

## 핵심 내용

- **순위 변동.** SWE-bench-Live: 원샷에서 Sonnet 5가 GPT-6 Sol을 ~10포인트 리드, 반복 후 GPT-6 Sol이 5포인트 역전. Databricks Bench V2: GPT-6 Astra의 Sonnet 5.5·GPT-6 Sol 대비 9–11포인트 리드가 5회 시도까지 세 모델 모두 95–97%로 수렴.
- **해결률 대폭 상승.** SWE-bench-Live: GPT-6 구성이 5회 시도까지 첫 시도보다 55–67% 더 많은 과제 해결. Databricks Bench V2: 이미 높은 성공률에서 8–23% 추가.
- **최소 피드백 발견.** 개수만 있는 피드백이 50%+ 개선을 이끄는 데 충분하다. 에이전트가 과제와 자기 해법을 재검토해 놓친 엣지 케이스나 지나치게 넓은 가정을 찾는다.
- **실패 양상.** 일부 에이전트는 잘못된 가설을 심화한다. 형식 감지 과제에서 5회 전부 CSV 인식 개선에 쓰는 동안 실패 검사는 무효 입력 처리를 시험했다.
- **함의.** 원샷 평가가 반복 능력을 과소평가하고 모델 순위를 틀릴 수 있다. Genie Code·Smart Routing에 필요한 것은 피드백 응답 측정이다.

## 상세

### 왜 개수 전용 피드백이 정직한 시뮬레이션인가

비평 시뮬레이터 접근은 두 실험 실패를 겪는다. 정답 누출(수정을 이름으로 말하는 비평)과 비교에 시뮬레이터 자신의 편향 주입이다. 개수 전용 피드백이 구성상 둘 다를 피한다. 비전문가 사용자가 관찰할 수 있는 것(뭔가 틀렸고 일부 검사는 통과)만 주고 실패를 이름으로 말하지 않는다. 이 최소 신호 아래 50%+ 개선은 피드백 품질이 아니라 에이전트의 자기 진단 측정이며, 교차 모델 비교를 의미 있게 만드는 지점이다.

### 잘못된 가설 발견의 진단 가치

5회 시도 CSV 사례가 평가의 가장 교훈적 음성 결과다. '어느' 검사가 실패했는지 모르면 에이전트가 자기 해법을 다시 읽고 가장 그럴듯한 실패 이론에 배팅하는데, 그것이 틀릴 수 있다. ReFocus가 문서화하는 것과 같은 심화 대 회복 분할을 코딩 맥락에서 측정한 것이다. 평가가 이 행동을 과제별로 보이게 하여, 회복 학습(지속 탐색 문헌과의 Try-Again-eval 관계)을 만드는 데 필요한 데이터를 준다.

## 참고 자료

- 출처: [databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard)