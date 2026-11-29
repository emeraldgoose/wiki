---
title: "Amazon OpenSearch Memory 발표: AI 에이전트를 위한 지속적 메모리"
description: "Amazon OpenSearch Memory가 OpenSearch Serverless 기반으로 AI 에이전트에 지속적이고 검색 가능한 메모리 추가"
tags: [source, aws-big-data, data-engineering, aws, opensearch, agents, ai-memory, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon OpenSearch Memory 발표: AI 에이전트를 위한 지속적 메모리

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents) · **게시일**: 2026-11-18

## 개요

Amazon OpenSearch Memory가 정식 출시되었습니다 — Amazon OpenSearch Serverless를 기반으로 AI 에이전트에 지속적 메모리를 추가하는 새로운 기능입니다. OpenSearch Memory는 에이전트 상호작용을 검색 가능한 이벤트로 저장하고, 유용한 메모리를 도출하며, 세션 전체에서 관련 컨텍스트를 검색합니다. 인프라를 프로비저닝하거나 별도의 추출, 인덱싱, 통합, 검색 시스템을 구축하지 않고도 에이전트에 장기 메모리를 부여할 수 있습니다.

AI 에이전트는 상호작용이 이전 세션의 정보에 의존할 때 메모리가 필요합니다. 지원 에이전트는 고객의 진행 중인 케이스와 제품 구성을 기억해야 하고, 코딩 에이전트는 저장소 규칙과 이전 결정이 필요하며, 개인 비서는 사용자의 선호도를 유지합니다. 재시작하거나 대화를 인계하는 에이전트는 그렇지 않으면 해당 컨텍스트를 잃습니다.

## 작동 방식

OpenSearch Memory는 두 종류의 레코드를 유지합니다:

- **이벤트**: 애플리케이션이 작성한 원본 상호작용.
- **메모리**: 해당 이벤트에서 도출된 사실, 선호도, 요약.

런타임 흐름:

1. **이벤트 캡처**: 각 상호작용 후 애플리케이션이 대화 턴을 이벤트로 공간에 기록합니다. OpenSearch Memory는 이벤트를 그대로 저장(CreateEvent)하고 키워드, 의미, 하이브리드 검색을 위해 인덱싱합니다.
2. **메모리 추출**: 백그라운드에서 공간에 구성된 메모리 전략이 이러한 이벤트에서 메모리를 추출합니다.
3. **메모리 통합**: OpenSearch Memory는 각 새 메모리를 기존 메모리와 비교하여 추가, 업데이트 또는 건너뛰어 저장된 메모리가 최신 상태를 유지하도록 합니다.
4. **컨텍스트 검색**: 에이전트가 응답하기 전에 애플리케이션이 컨텍스트를 검색합니다 — 과거 대화의 사용자에 대한 메모리, 현재 또는 이전 대화의 정확한 턴, 또는 둘 다 — 그리고 프롬프트에 추가합니다.

## 평가

이 글은 장기 대화 메모리 벤치마크인 LongMemEval로 OpenSearch Memory를 벤치마킹하고 콘솔 기반 온보딩을 제공합니다:

- **LongMemEval로 OpenSearch Memory 벤치마킹**
- **Amazon OpenSearch Memory 시작하기**
- **콘솔에서 OpenSearch Memory 시작**

## 의의

- **관리형 에이전트 메모리**: 추출, 인덱싱, 통합, 검색이 OpenSearch Serverless의 하나의 관리형 기능으로 제공
- **이벤트 + 도출된 메모리**: 원시 상호작용은 그대로 검색 가능하며 정제된 메모리가 컨텍스트를 컴팩트하고 최신으로 유지
- **검색 네이티브 검색**: 키워드, 의미, 하이브리드 검색이 컨텍스트 검색을 구동
- **크로스 세션 연속성**: 에이전트가 재시작과 인계 전반에서 사용자 선호도, 이전 결정, 케이스 히스토리 유지

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents](https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents)