---
title: "Spark Structured Streaming용 네이티브 Lakebase Postgres 싱크 정식 출시 발표"
description: "계산된 결과를 Lakebase Postgres에 직접 기록하는 네이티브 Spark Structured Streaming 싱크"
tags: [source, databricks, data-engineering, spark, streaming, postgres, lakebase, ko]
locale: ko
source_url: "https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming"
blog: databricks
published_date: "2026-11-29"
---

# Spark Structured Streaming용 네이티브 Lakebase Postgres 싱크 정식 출시 발표

**원본**: [databricks](https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming) · **게시일**: 2026-11-23

## 개요

사기 탐지, 실시간 개인화, 실시간 특성 계산 같은 저지연 사용 사례는 서빙 준비가 된 OLTP 스토어에 계산된 결과를 필요로 합니다. Lakebase Postgres는 자동 확장, 브랜칭, 네이티브 Unity Catalog 통합, 10ms 미만 읽기를 갖춘 Databricks의 완전 관리형 서버리스 PostgreSQL 데이터베이스 제품입니다. 그러나 스트리밍 파이프라인에서 여기에 기록하려면 사용자 정의 foreach 라이터를 구축하고 배칭, 재시도, 업서트를 직접 처리해야 했는데, 이는 올바르게 구현하기 복잡하고 부하에서 성능을 유지하기 어렵습니다.

Apache Spark Structured Streaming용 네이티브 Lakebase 싱크가 정식 출시되었습니다 — 계산된 결과를 Lakebase에 직접 기록하고 이 모든 것을 대신 처리하는 커넥터입니다. 동일한 커넥터가 마이크로 배치와 Real-Time Mode 모두에서 작동합니다.

## 주요 기능

- **단일 writeStream 호출**: 계산된 결과를 Lakebase로 직접 스트리밍하여 사용자 정의 foreach 라이터 대체.
- **Real-Time Mode 통합**: Real-Time Mode와 네이티브 Lakebase 싱크가 함께 하나의 스트리밍 파이프라인에서 실시간 특성 계산과 Lakebase 수집을 가능하게 합니다.
- **대규모 입증**: 500만 사용자에 대해 초당 약 2만 건의 업서트를 엔드투엔드 p99 500ms 미만으로 Lakebase에 기록하는 실시간 특성 파이프라인.
- **사용 용이성**: 사용자 정의 싱크 코드 불필요; 배칭, 연결 재사용, 오류 처리가 내장.
- **업서트**: upsertkey를 선언하면 싱크가 키별 한 행을 유지합니다.
- **업서트를 위한 병합 전략**: 충돌 시 키가 아닌 열이 어떻게 업데이트되는지에 대한 선언적 사용자 정의 병합 로직.

## 예제: 추천 시스템을 위한 실시간 특성 파이프라인

이 글은 사용자별 특성을 계산하고 Lakebase 테이블로 지속적으로 업서트하여 추천 서빙을 위해 서빙 스토어를 최신 상태로 유지하는 실시간 특성 파이프라인을 안내합니다.

## 의의

- **스트림에서 서빙 준비된 OLTP로**: 사기 탐지, 개인화, 특성 계산이 저지연 Postgres 스토어에 직접 기록
- **더 적은 접착 코드**: 배칭, 재시도, 연결 재사용, 업서트 로직이 사용자 코드에서 커넥터로 이동
- **선언적 병합 전략**: 키가 아닌 열의 충돌 동작이 코드가 아닌 구성
- **하나의 파이프라인, 두 모드**: 동일한 싱크가 마이크로 배치와 Real-Time Mode 워크로드 모두 처리

## 출처

- **원본 기사**: [https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming](https://www.databricks.com/blog/announcing-general-availability-native-lakebase-postgres-sink-spark-structured-streaming)