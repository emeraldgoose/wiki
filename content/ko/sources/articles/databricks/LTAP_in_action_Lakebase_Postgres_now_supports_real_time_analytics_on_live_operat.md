---
title: "LTAP 실전: Lakebase Postgres가 이제 라이브 운영 데이터의 실시간 분석을 지원하다"
description: "Databricks의 레이크 트랜잭션/분석 처리(LTAP) 아키텍처. Lakehouse//RT가 Lakebase Postgres 저장소를 직접 조회 — TPC-H SF=10에서 Postgres 내 분석 대비 평균 18배, 복잡 쿼리 100배 이상 속도 향상, 파이프라인 0, MVCC 일관 라이브 읽기, TCO 60% 절감."
tags: [source, article, huggingface, databricks, data-engineering, ko]
locale: ko
source_url: "https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data"
blog: databricks
published_date: 2026-12-07
---

# LTAP 실전: Lakebase Postgres가 이제 라이브 운영 데이터의 실시간 분석을 지원하다

**원문**: [Databricks Blog](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)

## 개요

조직은 일관성·신선도·응용 성능을 희생하지 않으면서 라이브 트랜잭션 데이터의 실시간 분석을 원한다. 역사적으로 이는 지나치게 복잡하고 비싼 시스템 없이는 불가능했다. Lakebase Postgres와 Lakehouse//RT가 떠받치는 레이크 트랜잭션/분석 처리(LTAP) 아키텍처가 라이브 운영 데이터의 분석 쿼리를 평균 18배 이상, 복잡 쿼리에서 100배 이상 빠르게 실행하며 — OLTP 성능에 영향 없이 TCO를 60% 줄인다.

이전 패턴의 알려진 비용. 엔지니어링 팀이 파이프라인으로 데이터를 복사·전송해 분석 쿼리를 OLAP 시스템으로 오프로드했다 — 컴퓨트 비용 증가, 운영 부담 추가, 데이터 가용성 지연(약 5분 이상), 데이터 거버넌스 우회 가능. 새 요구. 실시간 보고·사기 탐지·임시 조사·에이전틱 AI를 위해, 운영 데이터가 가용해지는 즉시 서브초 분석 쿼리 — 에이전트가 가드레일 안에서 작동하고 데이터가 오용되지 않는 일관된 거버넌스와 함께.

글이 LTAP이 무엇이 아닌지를 명시한다. HTAP이 아니다. HTAP은 라이브 데이터의 실시간 분석을 약속했지만 각 데이터베이스가 트랜잭션과 분석을 하나의 새 엔진 안에서 통합하려 했다 — 그 엔진들은 성숙한 데이터베이스 기능과 생태계에 뒤처졌고 두 작업 부하를 같은 하드웨어에서 실행해 분석이 트랜잭션과 직접 경쟁했다. LTAP은 레이크하우스 위에 세워진다. 운영·분석 데이터를 레이크의 분리된 저장소 위에서 통일해, 서로 다른 엔진이 한 사본 위에서 각자 자기 임무에 최적인 방식으로, 완전히 격리되어 작업한다.

공개된 기능. Lakehouse//RT가 Lakebase Postgres 저장소에서 직접 분석 쿼리를 실행한다. 신선하고 일관된 결과, 운영 작업 부하에 영향 없음 — 유지할 파이프라인 없음, 조율할 두 번째 사본 없음, 가운데의 페더레이션 계층 없음.

## 핵심 내용

- **수치.** 평균 18배, 복잡 쿼리 100배 이상 속도 향상. TCO 60% 절감.
- **이전 패턴의 비용.** 파이프라인 사본이 컴퓨트 비용·운영 부담을 높이고 가용성을 ~5분 지연하며 거버넌스를 우회할 수 있다.
- **HTAP 아님.** LTAP이 하나의 엔진에서 작업을 융합하지 않는다. 분리된 레이크 저장소로 별개·교체 가능 엔진이 각자 최선을 다하며 완전 격리.
- **기능.** Lakehouse//RT가 Lakebase Postgres 저장소를 직접 읽는다. Postgres가 강한 일관 읽기(스냅샷 + 커트오프)의 메타데이터를 주고, Lakehouse//RT가 저장소에서 무거운 읽기를 수행 — 파이프라인·사본·페더레이션 계층 없음.
- **벤치마크.** TPC-H 유도, SF=10의 22개 쿼리(~10 GB). Lakehouse//RT(Lakebase 직접 읽는 X-Large) 5.2초 vs Postgres 내부(112 CU, 자체 실행기) 96.4초. 무거운 집계를 동반한 복잡 다중 조인은 일부 사례에서 100배 이상 빠름.
- **신선도와 안전.** 읽기가 Postgres MVCC를 따른다 — 커밋된 데이터를 즉시·트랜잭션 일관하게 조회 가능. 파이프라인 실패 모드(멈춘 테일러가 프라이머리에게 놓을 수 없는 로그 데이터를 쥐여 저장소를 채움)가 사라진다.

## 상세

### 양쪽 작업 부하가 이기게 만드는 메커니즘

설계 지점은 의도된 컴퓨트 비대칭이다. 벤치마크의 Lakehouse//RT 클러스터가 Postgres 인스턴스보다 크다 — 그것이 요점의 일부다. LTAP은 대규모 병렬 처리(MPP) 분석 컴퓨트를 운영 데이터에 적용하게 하며, Postgres와 결코 경쟁하지 않는 자체 컴퓨트 위에서. 일관성은 노동 분담으로 보존된다. Postgres가 강한 일관 읽기를 위한 메타데이터(스냅샷과 커트오프)를 공급하고, Lakehouse//RT가 공유 저장소에서 무거운 읽기를 수행한다 — 운영 데이터베이스를 늦추지 않고 라이브 데이터의 신선하고 MVCC를 따르는 트랜잭션 일관 쿼리다.

### 왜 파이프라인이 약한 고리였는가

글의 파이프라인 비판이 성능뿐 아니라 운영 쪽이다. 파이프라인이 데이터베이스 로그를 따라가며 변경을 두 번째 시스템으로 복사하는데, 멈추거나 뒤처지면 프라이머리가 놓을 수 없는 로그 데이터를 쥐고 있어야 한다 — 압력이 쌓이고 저장소가 차고, 최악의 경우 분석 쪽 문제 때문에 생산 데이터베이스가 내려간다. 건강한 파이프라인조차 소스에서 표류할 수 있고 소스에 적용되는 거버넌스 바깥에 있는 두 번째 데이터베이스를 남긴다. 직접 읽기가 이 실패 부류 전체를 제거하고 분석 접근을 레이크하우스 나머지와 같은 Unity Catalog 권한·계보·감사 아래에 둔다.

### 포지셔닝으로서의 HTAP 대조

명시적 not-HTAP 표현이 글의 전략적 논거다. HTAP의 단일 엔진 융합은 성숙한 기능과 생태계에 뒤처졌고 공유 하드웨어에 두 작업 부하를 함께 놓았다(분석이 트랜잭션과 경쟁). LTAP의 분리 아키텍처가 각 엔진의 성숙성과 교체 가능성을 유지한다 — 트랜잭션엔 Postgres, 분석엔 Lakehouse//RT — 작업 부하별 컴퓨트 조정을 가능하게 하는 격리와 함께.

## 참고 자료

- 원문: [Databricks Blog](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)
