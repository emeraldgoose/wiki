---
title: "Amazon EMR Serverless 및 AWS Glue ETL을 위한 Apache Spark 최적화 에이전트 발표"
description: "Spark 작업 실행을 분석하고 비용 및 성능 최적화를 제공하는 정식 출시 에이전트"
tags: [source, aws-big-data, data-engineering, aws, spark, emr, glue, ai-agents, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon EMR Serverless 및 AWS Glue ETL을 위한 Apache Spark 최적화 에이전트 발표

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl) · **게시일**: 2026-11-18

## 개요

Amazon EMR Serverless 및 AWS Glue ETL을 사용하면 클러스터를 프로비저닝하거나 관리하지 않고도 Apache Spark 애플리케이션을 실행할 수 있습니다. 작업을 제출하면 서비스가 컴퓨팅을 할당하고, 실행 중에 확장하며, 작업이 완료되면 해제합니다. 두 서비스 모두 기본적으로 균형 잡힌 성능 프로필을 제공합니다. 그러나 데이터셋과 변환이 다르기 때문에 비용이나 성능을 더 끌어올리고 싶은 고객은 여전히 Spark 설정을 튜닝해야 합니다. 특정 작업이 느리거나 비싼 이유를 조사하는 것은 종종 깊은 Spark 전문 지식이 필요합니다: Spark History Server 타임라인, 셔플 동작, 메모리 프로필 분석 등이 그렇습니다.

Amazon EMR Serverless 및 AWS Glue ETL을 위한 Apache Spark 최적화 에이전트가 정식 출시되었습니다. 에이전트는 완료된 Spark 작업 실행을 분석하고 최적화를 제공하여 수동 Spark 포렌식을 자동화된 분석 워크플로우로 대체합니다.

## 에이전트의 기능

- **단일 작업 실행 분석**: 에이전트가 하나의 완료된 실행을 검사하고 비효율의 일반적인 원인을 식별합니다: 데이터 스큐, 메모리 압박, 과도한 셔플과 디스크 스플, 과소 또는 과대 크기의 워커, 차선의 조인 전략 등.
- **베이스라인 비교**: 목표를 충족하던 작업이 더 오래 실행되거나 더 많은 비용이 들기 시작하면, 잘 수행된 실행과 비교합니다. 현재 실행과 이전 베이스라인을 제공하면 에이전트가 비교하여 회귀를 격리합니다.

## 에이전트의 작동 방식

- **일반어 의도**: 완료된 작업 실행에 대한 의도 — 성능 또는 비용 — 를 명시합니다.
- **MCP 전송**: MCP 클라이언트 또는 AWS 콘솔이 작업 실행을 원격 MCP 서버로 보냅니다.
- **텔레메트리 수집**: 에이전트가 TLS 암호화 연결을 통해 기존 API를 통해 실행의 Spark History Server 텔레메트리, 구성, 로그, 비용을 읽고 특성 추출과 컨텍스트 구축에 사용합니다.
- **추천 엔진**: 추천 엔진이 규칙 기반 조사, 의도 기반 결정론적 모델, 지식 베이스를 결합하여 병목을 찾고 수정 방법을 결정합니다.

## 의의

- **온디맨드 Spark 전문 지식**: 스큐, 스플, 셔플 진단에 더 이상 Spark 전문가가 필요하지 않습니다
- **회귀 추적**: 베이스라인 비교가 "왜 지금 더 느린가?"를 체계적인 점검으로 전환합니다
- **서버리스 네이티브 도구**: MCP를 통해 EMR Serverless 및 AWS Glue ETL 작업 실행과 작동합니다
- **구조화된 추천**: 규칙 기반 점검, 결정론적 모델, 지식 베이스가 실행 가능한 수정을 생성합니다

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl](https://aws.amazon.com/blogs/big-data/introducing-the-apache-spark-optimization-agent-for-amazon-emr-serverless-and-aws-glue-etl)