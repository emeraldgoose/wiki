---
title: "Amazon MWAA로 DuckDB 분석 파이프라인 오케스트레이션하기"
description: "Amazon MWAA의 Apache Airflow가 오케스트레이션하는 인프로세스 DuckDB 분석 파이프라인 실행"
tags: [source, aws-big-data, data-engineering, aws, airflow, duckdb, orchestration, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon MWAA로 DuckDB 분석 파이프라인 오케스트레이션하기

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa) · **게시일**: 2026-11-18

## 개요

Apache Airflow는 데이터 수집과 머신러닝부터 SQL 기반 분석까지 다양한 데이터 파이프라인을 오케스트레이션합니다. 일일 롤업과 사용량 보고서 같은 일부 분석 워크로드는 경계가 있는 데이터셋을 처리하며 단일 워커의 리소스 내에서 실행될 수 있습니다. 이러한 워크로드의 경우 분산 쿼리 클러스터를 배포하는 것은 불필요한 인프라와 운영 복잡성을 추가할 수 있습니다.

DuckDB는 별도의 데이터베이스 서버 없이 애플리케이션 내에서 실행되는 오픈소스 인프로세스 분석 데이터베이스입니다. 칼럼형 벡터화 실행 엔진이 스캔, 조인, 집계를 포함한 분석 SQL 작업을 지원합니다. DuckDB를 Amazon MWAA와 결합하면 경계가 있는 분석 워크로드에 분산 쿼리 엔진 없이 실제 오케스트레이션을 제공합니다.

## DuckDB와 Amazon MWAA가 함께 작동하는 방식

예제 파이프라인 — AI 추론 이벤트에 대한 쇼백 계산 — 은 5단계로 구성됩니다:

- **1단계: 원본 데이터 저장**: Amazon S3 버킷이 추론 이벤트, 모델 요율, 애플리케이션 소유권 레코드에 대한 Parquet 파일을 저장합니다.
- **2단계: DAG 트리거**: 수동 작업이 이 예제 DAG를 시작합니다. Amazon MWAA가 두 작업을 오케스트레이션하고 상태를 추적하며 작업 로그를 Amazon CloudWatch Logs로 보냅니다. 반복 실행을 위한 일정을 구성할 수 있습니다.
- **3단계: 레코드 읽기, 정리, 결합**: transform_and_publish_showback 작업이 DuckDB를 사용하여 Amazon S3에서 Parquet 파일을 직접 읽고, 이벤트를 중복 제거하며, 모델 요율과 소유권 레코드 효과를 적용합니다.
- **4단계: 결과 게시**: 동일한 transform_and_publish_showback 작업에서 DuckDB가 처리된 레코드를 Amazon S3 Tables의 costed_invocations Iceberg 테이블로 병합하고 업데이트를 커밋합니다. 이 작업은 보고 아티팩트도 생성합니다.
- **5단계: 게시된 테이블 검증**: 게시 후 두 번째 Airflow 작업인 validate_showback이 DuckDB를 사용하여 행 수를 확인하고, 이벤트 ID의 고유성을 확인하고, 예상되는 할당 상태를 검증합니다.

## Apache Airflow DuckDB 프로바이더

이 글은 Apache Airflow DuckDB 프로바이더를 소개합니다:

- **내장 DuckDB 프로바이더와 연결 사용**: DuckDB를 위한 표준 Airflow 연결 관리
- **Parquet 파일 읽기 및 중복 제거**: S3에 저장된 Parquet에 대한 직접 DuckDB SQL
- **이벤트 시점에 요율과 소유권 적용**: 인프로세스 조인과 집계

## 요구 사항

- Apache Airflow 3.3.1과 Python 3.12를 실행하는 Amazon MWAA 프로비저닝 환경. 현재 지원되는 버전은 Amazon MWAA의 Apache Airflow 버전을 참조하세요.

## 의의

- **적정 크기의 분석**: 경계가 있는 워크로드가 분산 쿼리 클러스터 오버헤드 회피
- **별도 데이터베이스 서버 불필요**: DuckDB가 Airflow 워커 내에서 인프로세스로 실행
- **S3 네이티브 SQL**: DuckDB가 Amazon S3에서 Parquet을 직접 읽음
- **Iceberg 쓰기 경로**: 결과가 검증 작업과 함께 S3 Tables Iceberg 테이블로 병합

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa](https://aws.amazon.com/blogs/big-data/orchestrate-duckdb-analytics-pipelines-with-amazon-mwaa)