---
title: "Amazon Redshift로 에이전트 워크로드를 위한 가드레일과 비용 제어"
description: "Amazon Redshift에서 분석을 수행하는 AI 에이전트를 위한 보안 가드레일과 비용 제어 패턴"
tags: [source, aws-big-data, data-engineering, aws, redshift, agents, ai-governance, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/guardrails-and-cost-control-for-your-agentic-workloads-with-amazon-redshift"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon Redshift로 에이전트 워크로드를 위한 가드레일과 비용 제어

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/guardrails-and-cost-control-for-your-agentic-workloads-with-amazon-redshift) · **게시일**: 2026-11-19

## 개요

참고 (2026년 11월): 이 글은 두 MCP 서버를 모두 다룹니다. Redshift MCP 서버에는 AWS MCP 서버에는 아직 없는 Redshift 전용 설정(기본 읽기 전용, 결과 행 수 상한 등)이 있기 때문입니다. AWS MCP 서버가 동등한 기능에 도달하면 이 글을 업데이트할 예정입니다.

AI 에이전트가 분석 환경에서 쿼리의 점점 더 큰 비중을 처리함에 따라 가드레일과 비용 제어가 더욱 중요해집니다. "지난 주말 서부 지역 매출이 왜 하락했나요?"라는 질문을 받으면 에이전트는 테이블을 찾고, Amazon Redshift에서 SQL을 작성·실행하고, 후속 작업을 수행합니다. 이것이 데이터 웨어하우스와 레이크하우스 위에서의 에이전틱 분석입니다.

## 두 가지 핵심 위험

이 글은 에이전틱 분석의 두 가지 실패 모드를 식별합니다:

- **과도한 대리 권한**: 에이전트가 너무 많은 일을 할 수 있습니다. 에이전트는 모델이 결정한 대로 행동합니다. 작업에 필요한 것보다 더 많은 도구나 권한을 가지면, 잘못 읽은 요청이나 지원 티켓에 숨겨진 지시가 실제 행동으로 이어질 수 있습니다.
- **무제한 소비**: 에이전트가 너무 많이 쓸 수 있습니다. 재시도 루프가 무거운 쿼리를 밤새 재실행할 수 있습니다. 쿼리가 수백만 행을 반환하고 에이전트가 이를 입력 토큰으로 모델에 보낼 수 있습니다. 하나의 SQL 쿼리도 상당한 컴퓨팅을 소비할 수 있습니다.

## 3계층 방어

가드레일은 3개 계층에 걸쳐 구성됩니다:

- **에이전트 계층**: 에이전트 또는 애플리케이션, 그 프레임워크, Amazon Bedrock.
- **접근 계층**: 에이전트와 데이터 사이의 도구(MCP 서버, AgentCore Gateway(Amazon Bedrock AgentCore의 기능) 등)와 해당 도구가 사용하는 아이덴티티의 IAM 정책.
- **데이터 계층**: Amazon Redshift와, 레이크하우스 테이블의 경우 AWS Lake Formation.

## Redshift MCP 서버 기본값

Redshift MCP 서버는 보호 기본값과 함께 제공됩니다:

- DataPlatformAdmin 역할을 수임하는 프로필의 사용자가 모든 에이전트 쿼리를 해당 역할의 권한으로 IAMR:DataPlatformAdmin으로 실행합니다.
- 서버는 기본적으로 읽기 전용이며 에이전트는 프로필을 전환할 수 없습니다.

## 비용 봉투: 설계상 예측 가능

계층을 넘어, 이 글은 에이전트 워크로드를 위한 설계된 비용 봉투를 강조합니다 — 결과 행 수 제한, 쿼리 컴퓨팅 상한, 개방형이 아닌 예측 가능한 에이전트 소비.

## 의의

에이전틱 분석이 데모에서 프로덕션으로 이동함에 따라:

- **에이전트 최소 권한**: 에이전트는 작업에 필요한 도구와 권한만 받아야 합니다
- **경계화된 소비**: 재시도, 결과 크기, 쿼리 컴퓨팅에 명시적 상한이 필요합니다
- **계층화된 집행**: 단일 계층으로는 충분하지 않습니다. 에이전트, 접근, 데이터 계층이 정렬되어야 합니다
- **예측 가능한 비용**: 에이전트 워크로드는 개방형 지출이 아닌 비용 봉투를 갖도록 설계되어야 합니다

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/guardrails-and-cost-control-for-your-agentic-workloads-with-amazon-redshift](https://aws.amazon.com/blogs/big-data/guardrails-and-cost-control-for-your-agentic-workloads-with-amazon-redshift)