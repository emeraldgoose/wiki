---
title: "AWS Glue Data Catalog 데이터 계보 발표: 소스 테이블에서 학습된 모델까지, AWS Context의 영향 분석"
description: "AWS Glue Data Catalog 계보는 소스 테이블에서 학습된 모델까지 자동 데이터 계보를 제공합니다"
tags: [source, aws, big-data, glue, lineage, data-catalog, governance, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/announcing-data-lineage-in-aws-glue-data-catalog-from-source-tables-to-trained-models-with-impact-analysis-in-aws-context"
blog: aws-big-data
published_date: "2026-12-26"
---

# AWS Glue Data Catalog 데이터 계보 발표: 소스 테이블에서 학습된 모델까지, AWS Context의 영향 분석

**원본 출처**: [aws-big-data](https://aws.amazon.com/blogs/big-data/announcing-data-lineage-in-aws-glue-data-catalog-from-source-tables-to-trained-models-with-impact-analysis-in-aws-context) · **게시일**: 2026-12-23

## 개요

데이터 계보는 테이블, 작업, 모델 간에 데이터가 어떻게 이동하는지 보여줍니다. 이것이 없으면 데이터를 사용하는 팀은 종종 무언가가 깨진 후에야 상류 변경을 알게 됩니다. 소스 팀이 열의 이름을 바꾸거나 테이블을 삭제하려 할 때, 어떤 작업과 모델이 이를 읽는지 명확하지 않습니다.

계보 기록이 없으면 세 가지 작업이 비용이 많이 듭니다: 영향 분석(변경 전에 열에 의존하는 것 확인), 근본 원인 조사(재학습된 모델을 악화시킨 상류 변경 찾기), 감사 준비(생산 모델을 학습시킨 데이터셋 표시). 팀은 보통 작업 정의와 스크립트를 읽어 이에 답합니다 — 느리고 오류가 발생하기 쉬운 과정입니다.

AWS Glue Data Catalog 계보가 이를 해결합니다: 여러 소스에서의 자동 캡처, 카탈로그 콘솔에서의 시각화, AI 에이전트 쿼리를 위한 AWS Context 통합, Amazon S3 테이블로의 SQL 쿼리 가능 내보내기를 제공하는 새로운 데이터 계보 기능입니다.

## 능력 개요

### 자동 계보 캡처

시스템은 여러 소스에서 계보를 캡처합니다:

**내장 캡처 소스**:
- Amazon EMR (릴리스 emr-spark-8.2.0 이상)
- AWS Glue 추출, 변환, 적재(ETL) 작업 (6.1 이상)
- 크롤러
- 자체 생산자가 보내는 OpenLineage 이벤트

**크로스 플랫폼 수집**:
- AWS Glue 크롤러를 통한 Snowflake 및 Databricks Unity Catalog
- 해당 플랫폼과 AWS에 걸친 하나의 그래프로 데이터 추적

**모델 계보**:
- Amazon SageMaker AI 모델에서의 캡처
- 모델을 학습 데이터셋으로 거슬러 추적

### 접근 및 분석 방법

시스템은 여러 소비 경로를 제공합니다:

**콘솔 시각화**:
- AWS Glue Data Catalog 콘솔에서 직접 계보 시각화

**AWS Context 통합**:
- 사람과 AI 에이전트가 테이블 및 열 메타데이터와 함께 계보 탐색
- 자연어 질문: 무엇이 테이블을 제공하는가, 열이 변경되면 무엇이 깨지는가

**SQL 내보내기**:
- 계보를 계보 시스템 테이블로 Amazon S3 테이블로 내보내기
- Apache Iceberg 호환 엔진에서 SQL로 쿼리: Amazon Athena, Amazon Redshift 또는 Apache Spark

## 실용적 워크플로우

### 모델 회귀 조사

이 글은 모델 중심 워크플로우를 보여줍니다:

**SageMaker 학습 작업 계보**:
- Amazon SageMaker AI 학습 작업이 계보를 캡처하는 방법

**근본 원인 분석**:
- 모델 회귀의 원인 찾기 및 추적
- 모델 품질에 영향을 미치는 상류 변경 식별

**엔드투엔드 가시성**:
- 콘솔에서 모델의 엔드투엔드 계보 확인

### 열 수준 추적

시스템은 열 수준 분석을 지원합니다:

**특징 계보**:
- 어떤 소스 열이 특징을 제공하는지 찾기
- 열-특징 추적

**에이전트 지원 분석**:
- AI 에이전트에게 무엇이 테이블을 제공하는지 또는 열이 변경되면 무엇이 깨지는지 질문
- 자연어 계보 쿼리

### SQL 기반 계보

내보내기는 커스텀 분석을 가능하게 합니다:

**S3 테이블 내보내기**:
- 계보 시스템 테이블로서의 계보
- Iceberg 호환 쿼리

**크로스 엔진 SQL**:
- Amazon Athena, Amazon Redshift 또는 Apache Spark에서 쿼리

## 함의

### 데이터 거버넌스를 위한

이 연구는 계보 인프라를 확립합니다:

**해결되는 세 가지 비용 많은 작업**:
- 변경 전 영향 분석
- 회귀를 위한 근본 원인 조사
- 규정 준수를 위한 감사 준비

**신뢰와 안전한 변경**:
- "데이터가 어디서 오는지 무엇이 의존하는지 아는 것은 신뢰, 규정 준수, 안전한 변경에 필수적"

### AI 에이전트 데이터 이해를 위한

AWS Context 통합은 다음을 가능하게 합니다:

**에이전트 계보 쿼리**:
- 자연어 계보 탐색
- 에이전트가 답변하는 영향 질문
- 에이전트 컨텍스트로서의 계보

## 결론

AWS Glue Data Catalog 계보는 데이터 거버넌스의 근본적인 격차를 해결합니다: 계보가 없으면 팀은 무언가가 깨진 후에야 상류 변경을 알게 되고, 세 가지 필수 작업 — 영향 분석, 근본 원인 조사, 감사 준비 — 이 느리고 수동적인 프로세스가 됩니다.

포괄적인 캡처 전략 — EMR과 Glue ETL부터 OpenLineage 이벤트까지, Snowflake와 Databricks를 위한 크로스 플랫폼 크롤러, SageMaker 모델 계보 — 는 현대 데이터 스택 전반의 광범위한 커버리지를 보장합니다. 학습된 모델로의 확장, 학습 데이터셋으로의 역추적은 ML 시스템의 고유한 거버넌스 요구를 다룹니다.

세 가지 소비 경로 — 콘솔 시각화, AWS Context 자연어 쿼리, S3 테이블로의 SQL 내보내기 — 는 서로 다른 청중에게 서비스를 제공합니다: 운영자, AI 에이전트와 그 사용자, 데이터 엔지니어. 이 다중 모달 접근은 계보를 전체 생태계에 실용적으로 만듭니다.

데이터 시스템이 더 복잡해지고 AI 에이전트가 기업 데이터와 점점 더 상호작용함에 따라, 계보가 필수 인프라가 됩니다. 이 발표는 캡처부터 분석, 에이전트 접근 가능 컨텍스트까지 AWS 데이터 카탈로그 생태계에 계보를 깊이 통합합니다.

---

*이 기사는 AWS Big Data Blog의 원본 게시물을 기반으로 하며 AWS Glue Data Catalog 계보에 대한 개요를 제공합니다.*