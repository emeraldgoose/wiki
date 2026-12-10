---
title: "Lakehouse//RT로 PostgreSQL 스토리지에 직접 실시간 분석 실행하기"
description: "Lakehouse//RT가 Lakebase의 PostgreSQL 스토리지를 직접 읽는 구조와, CDC 파이프라인의 복제 지연·스키마 변경 문제를 없애는 LTAP 방식을 설명합니다."
tags: [source, databricks, data-engineering, ko]
locale: ko
source_url: "https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage"
blog: databricks
published_date: 2026-12-11
---

# Lakehouse//RT로 PostgreSQL 스토리지에 직접 실시간 분석 실행하기

**원문**: [databricks](https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage) · **게시일**: 2026-12-10

## 개요

Lakebase 사용자의 오랜 요구는 명확했다. 운영 애플리케이션에 쓰이는 데이터베이스를 그대로 둔 채, 같은 데이터에 대해 지연 없는 분석을 하고 싶다는 바람이다. 기존에는 두 가지 선택뿐이었다. PostgreSQL 안에서 무거운 분석 쿼리를 실행해 트랜잭션과 CPU·메모리·입출력을 나눠 쓰거나, 데이터를 분석 시스템으로 복제해 별도 사본을 유지하는 방법이었다. 전자는 애플리케이션 응답 시간을 해치고, 후자는 복제 파이프라인이라는 영구적인 운영 부담을 만든다.

데이터브릭스는 이 문제를 LTAP(Lake Transactional/Analytical Processing) 관점에서 다룬다. 트랜잭션은 Postgres 엔진이 처리하고, 분석은 Lakehouse 엔진이 맡되, 두 엔진이 같은 저장소 위의 동일한 스냅샷을 보는 구조다. 이 글은 그 구조의 실무적 세부를 설명하고, PostgreSQL 복제 파이프라인이 낳는 지연과 실패 지점을 어떻게 제거했는지 보여준다.

## 핵심 내용

- **복제 파이프라인 없는 분석.** Lakehouse//RT는 Lakebase의 PostgreSQL 스토리지를 직접 읽는다. 따라서 트랜잭션을 실행하는 데이터베이스에 분석 부하를 얹지 않고도 실시간 분석을 실행할 수 있고, 별도의 데이터 복사본이나 동기화 간격이 필요 없다.
- **복제 슬롯이 만드는 운영 위험 제거.** PostgreSQL의 모든 변경은 WAL로 기록되며, 전통적 CDC 파이프라인은 논리 복제 슬롯을 통해 이 스트림을 해석해 별도 사본에 적용한다. 이때 슬롯이 확인되지 않은 WAL 세그먼트를 계속 보관하므로, 파이프라인이 지연되면 원본 인스턴스의 저장 공간이 줄어들고, 심한 경우 쓰기를 받지 못하는 상태가 된다. 저장 한계를 두는 설정을 쓰면 결국 파이프라인이 무효화되어 처음부터 다시 복제해야 하는 상황이 벌어진다.
- **성능과 동일 스냅샷 보장을 동시에.** TPC-H에서 유래한 벤치마크에서 Lakehouse//RT는 전체 실행 구간에서 평균 18.5배 빠른 결과를 보였고, 복잡한 조인과 집계에서는 최대 144배까지 앞섰다. 이 수치는 Postgres가 돌려줄 것과 동일한 일관적 스냅샷을 대상으로 측정된 것이다.

## 상세

성능 개선의 근거는 저장 계층 구조에 있다. 이 구조에서 PostgreSQL 연산 계층은 내구성 있는 상태를 보유하지 않고, 스토리지는 LSN(로그 시퀀스 번호)로 버전이 매겨진다. 저장소에는 스캔 대역폭을 제공하는 객체 스토리지와 최근 커밋을 담은 페이지서버 계층이 함께 존재한다. 분석 엔진은 별도의 복제 시점을 기다리지 않고 두 계층을 조합해 필요한 버전을 읽는다.

기존 복제 방식과의 구조적 차이는 schema 변경 처리에서 더 선명해진다. 논리 복제는 DDL을 전달하지 않으므로, 테이블 구조 변경은 파이프라인 쪽에서 수동으로 처리해야 했다. 기본키가 없는 테이블은 `REPLICA IDENTITY` 설정이 추가로 필요하고, 이런 예외 처리들이 누적되면서 복제 파이프라인은 들어올 때부터 열 개의 명확한 실패 지점을 가진 시스템이 된다. 또한 복제된 사본은 원본에 적용된 접근 제어 밖에 존재하기 때문에 권한 체계도 처음부터 다시 세워야 했다.

이에 비해 Lakehouse//RT는 Postgres의 버전 정보와 페이지 상태를 활용해 읽기 전용 경로를 만든다. 애플리케이션이 커밋한 순간의 상태를 관측하므로, 배치 주기를 기다릴 필요도, 별도의 분석용 사본을 유지할 필요도 없다. 이 방식이 LTAP에서 말하는 "복제 없는 실시간 분석"이며, 트랜잭션 엔진과 분석 엔진이 서로 다른 자원 풀을 쓰기 때문에 운영 트랜잭션의 피크 시간대에도 분석 쿼리가 안정적으로 동작하는 것이 이 구조가 노리는 효과다.

## 참고 자료

- 원문: [PostgreSQL 스토리지에서 직접 실행되는 실시간 분석](https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage)
