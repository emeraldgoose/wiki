---
title: "Instructed-Retriever-2: 기업 데이터 전역의 최전선 품질 검색"
description: "워크스페이스 자산, 문서, 기업 앱을 하나의 에이전트형 검색 모델이 다룬다. GLM-5.3과 GPT-6 Luna보다 정확하면서 지연은 절반. Wide & Deep 검색으로 품질·지연·비용 파레토 경계에 올라선다."
tags: [source, databricks, agentic-search, retrieval, enterprise-ai, ko]
locale: ko
source_url: "https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data"
blog: databricks
published_date: 2026-12-14
---

# Instructed-Retriever-2: 기업 데이터 전역의 최전선 품질 검색

**원문**: [databricks](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data) · **게시일**: 2026-12-10

## 개요

기업 에이전트는 무언가에 답하기 전에 테이블과 문서, 비즈니스 앱에서 신뢰할 만한 근거를 찾아야 한다. 그러나 범용 최전선 모델은 검색 임계 경로에서 느리고 비싸며, 검색 특화 학습이 없으면 피할 수 있는 검색 실수도 저지른다. Databricks의 Instructed-Retriever 시리즈는 그 역할을 위한 전용 에이전트형 검색 모델이다. 메인 에이전트가 검색 도구나 하위 에이전트로 호출하면 표적 질의를 작성하고 결과를 재순위화해 상위 근거만 돌려준다. 날것의 검색 결과가 메인 에이전트의 컨텍스트를 채우는 일이 없다. 1세대 모델은 이미 Genie Agents와 Genie One의 검색을 맡아 하루 수십억 토큰을 처리한다.

Instructed-Retriever-2는 시리즈를 문서에서 세 검색 도메인으로 확장한다. 기업 검색(연결된 Slack, Jira, Confluence, Google Drive의 메시지·티켓·문서·파일, MCP로 접근), 워크스페이스 자산 검색(자연어 질문에서 Databricks 워크스페이스의 알맞은 테이블·대시보드·Genie Agent 탐색), 콘텐츠 검색(문서에서 질문에 답하는 단락 탐색, 복잡한 PDF는 ai_prep_search가 검색 가능 콘텐츠로 바꾼다). 세 도메인은 완전히 다르게 보인다. 비공식적인 앱 콘텐츠, 이름·스키마·짧고 모호한 설명의 자산, 구조화된 PDF. 하나의 모델을 가벼운 단일 레시피로 학습시키는 것이 기술적 핵심이다.

결과는 이렇다. 단독으로 Instructed-Retriever-2는 GLM-5.3, GPT-6 Luna, Claude Sonnet 5, Qwen3.8-27B, Claude Haiku 5.5보다 정확하면서 지연은 절반 정도다. Wide & Deep 검색, 즉 병렬 검색의 폭과 반복 검색의 깊이를 결합하면 최고의 교차 도메인 IR Search Index를 달성하면서 Claude Opus 5.5와 GPT-6.2 Sol보다 빠르고 Gemini 4 Neon보다 약 4배 빠르다.

## 핵심 내용

- 하나의 모델, 세 도메인: 기업 앱(MCP 경유), Databricks 워크스페이스 자산, 문서 콘텐츠. 통합 학습이 검색 기술 전이를 살리고 서빙을 단순화한다.
- 스택 속 역할: 질의를 쓰고 재순위화하는 검색 도구·하위 에이전트. 상위 근거만 반환해 메인 에이전트의 컨텍스트를 작게 유지한다.
- 학습: 기반 모델의 일반 능력을 유지하면서 이질적 콘텐츠 유형에 걸친 질의 생성·재순위화로 특화하는 가벼운 단일 레시피.
- Wide & Deep 검색: 병렬 검색(폭) + 반복 검색(깊이). 에이전트가 검색마다 연산량을 고른다. 품질·지연·비용의 파레토 경계.
- 수치: GLM-5.3·GPT-6 Luna·Claude Sonnet 5·Qwen3.8-27B·Claude Haiku 5.5보다 정확, 지연 약 절반. 최고 교차 도메인 IR Search Index. Claude Opus 5.5·GPT-6.2 Sol보다 빠르고 Gemini 4 Neon보다 약 4배 빠름.

## 상세

도메인마다 하나씩이 아니라 하나의 모델이라는 아키텍처 주장은 서빙 비용만큼이나 기술 전이에 대한 논거다. 한 콘텐츠 유형에서 배운 검색 기술, 즉 모호한 스키마 설명을 견디는 질의 작성이나 잡음 섞인 앱 스레드의 재순위화는 모델이 공유될 때 다른 유형도 개선한다. 분리된 모델은 그 기술을 사일로 안에 얼린다. 대가는 학습 난이도이고, 콘텐츠 국면이 급격히 달라지기 때문이다. 논문의 응답이 가벼운 레시피다. 기반 모델을 다시 세우는 대신 두 핵심 기술(질의 생성과 재순위화)로 특화하면서 일반 능력을 보존해, 검색 모델이 에이전트가 호출할 구성요소로 남지 일반주의 경쟁자가 되지 않는다.

하위 에이전트 배치가 에이전트 개발자에게 가장 관련 깊은 부분이다. 검색 임계 경로의 최전선 모델은 모든 검색 단계에 최전선 지연을 치르고, 날것 검색 결과가 컨텍스트를 부풀려 하류 정확도를 갉는다. 상위 근거만 돌려주는 작은 전용 모델이 두 경제를 동시에 바꾼다. 지연이 떨어지고(더 높은 정확도에서 대략 절반) 메인 에이전트의 컨텍스트가 깨끗해 다단계 과업에서 복리로 작용한다.

Wide & Deep은 대부분의 검색 스택이 암묵으로 두는 연산 다이얼을 형식화한다. 병렬 확장은 질문이 여러 곳에서 답힐 수 있을 때 커버리지를 넓히고, 반복 확장은 근거가 묻혀 있을 때 깊어진다. 전략을 전역으로 고정하는 대신 에이전트가 검색마다 고르게 두면 시스템이 파레토 경계에 선다. 같은 모델이 질문 난이도에 따라 싸고 빠른 국면과 철저하고 느린 국면을 모두 섬긴다.

## 참고 자료

- 원문: [databricks](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)
