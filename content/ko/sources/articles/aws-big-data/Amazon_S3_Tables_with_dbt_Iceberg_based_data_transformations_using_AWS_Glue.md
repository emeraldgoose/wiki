---
title: "Amazon S3 Tables와 dbt: AWS Glue를 사용한 Iceberg 기반 데이터 변환"
description: "dbt와 dbt-glue 어댑터로 Amazon S3 Tables에서 SQL 기반 데이터 변환 실행하기"
tags: [source, aws-big-data, data-engineering, aws, dbt, apache-iceberg, lakehouse, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon S3 Tables와 dbt: AWS Glue를 사용한 Iceberg 기반 데이터 변환

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue) · **게시일**: 2026-11-19

## 개요

Amazon S3 Tables는 Amazon Simple Storage Service(Amazon S3)의 기능으로, 내장된 Apache Iceberg 지원을 제공하는 클라우드 객체 스토어를 통해 대규모 테이블 형식 데이터 저장을 간소화합니다. dbt 및 AWS Glue와 통합하면 현대 레이크하우스의 신뢰성과 성능으로 SQL 기반 데이터 변환을 실행할 수 있어 소프트웨어 엔지니어링 모범 사례를 데이터 영역에 도입할 수 있습니다.

이 글은 dbt-glue 어댑터로 Amazon S3 Tables를 사용하여 dbt 변환을 구성하고 구현하는 방법을 보여줍니다. 버전 1.12.4부터 dbt-glue 어댑터는 S3 Tables에 대한 증분 병합 지원을 추가했으며, 이 글의 패턴은 이를 기반으로 합니다. dbt-glue 어댑터의 구체적인 구성 요구 사항과 S3 Tables 위에 구축된 실용적인 구현 패턴을 다룹니다.

## 사전 요구 사항

설정에는 여러 구성 요소가 필요합니다:

- AWS Glue 대화형 세션을 실행하기 위해 dbt-glue가 수임하는 IAM(AWS Identity and Access Management) 역할로, AWS Glue, AWS Glue Data Catalog, Amazon S3 및 Amazon S3 Tables에 대한 권한 보유
- dbt-glue 1.12.4 이상 (S3 Tables 증분 모델에 필요)
- Python 3.10, 3.11 또는 3.12 (dbt-core 버전별 지원 Python 버전은 호환성 매트릭스 참조)
- AWS Command Line Interface(AWS CLI) 버전 2.x

## 설정 절차

구현은 다음을 안내합니다:

1. **Amazon S3 테이블 버킷을 AWS 분석 서비스와 통합**: dbt와 Glue가 테이블 버킷에 접근할 수 있도록 S3 Tables를 AWS 분석 스택에 연결
2. **S3 Tables 네임스페이스 및 AWS Glue 데이터베이스 생성**: 테이블을 조직화하고 Glue 데이터베이스에 매핑되는 네임스페이스 구조 구축
3. **dbt, dbt CLI 및 dbt 어댑터 설치**: dbt-glue 어댑터 설정 (안내서의 프로젝트 이름: dbt_glue_s3_tables)
4. **dbt-glue 어댑터 구성**: Glue를 통해 S3 Tables 카탈로그를 가리키도록 dbt 설정

## Iceberg 테이블에서의 증분 병합 및 추가

핵심 패턴은 Iceberg 테이블에서의 증분 머티리얼라이제이션입니다:

- **증분 병합**: dbt-glue 1.12.4+는 S3 Tables에서 병합 기반 증분 모델을 지원하여 전체 테이블 재구축 대신 변경된 행만 적용
- **추가 모드**: 행만 추가되는 워크로드의 경우 추가 기반 증분 모델이 병합 오버헤드 회피

이러한 패턴은 dbt의 소프트웨어 엔지니어링 모범 사례 — 버전 관리, 테스트, 문서화, 모듈식 SQL — 를 S3 Tables에 저장된 데이터에 적용합니다.

## 의의

S3 Tables를 dbt 및 Glue와 결합하면 다음을 갖춘 레이크하우스 워크플로우를 팀에 제공합니다:

- 내장 Iceberg 지원이 있는 클라우드 객체 스토어에서의 **대규모 테이블 형식 데이터**
- dbt로 코드처럼 관리되는 **SQL 기반 변환**
- AWS Glue 대화형 세션을 통한 **서버리스 실행**
- Iceberg 병합 및 추가 전략을 통한 **증분 효율성**

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue](https://aws.amazon.com/blogs/big-data/amazon-s3-tables-with-dbt-iceberg-based-data-transformations-using-aws-glue)