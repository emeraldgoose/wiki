---
title: "Lakebase 해부하기"
description: "PGConf.EU 2026 발표를 옮긴 글. Lakebase는 Postgres 컴퓨트를 다중 AZ 레이크 저장소(Safekeeper 쿼럼 + get_page_at_lsn Pageserver)에서 분리하고, mmap/madvise/mprotect와 DynaTable 해시 테이블(조회 23% 단축)로 shared_buffers를 무중단 조정하며, LTAP으로 Spark가 Postgres 페이지를 몇 분 만에 만들고 Lakehouse//RT가 완전한 MVCC로 실시간 페이지를 읽는다."
tags: [source, databricks, postgres, lakebase, storage, ltap, performance, ko]
locale: ko
source_url: "https://www.databricks.com/blog/deconstructing-lakebase"
blog: databricks
published_date: 2027-01-02
---

# Lakebase 해부하기

**Source**: [databricks](https://www.databricks.com/blog/deconstructing-lakebase)
**게시일**: 2026-12-28

## 개요

Databricks Lakebase는 데이터 레이크에 사는 분리 저장소 위에 세워진 완전 관리형 서버리스 PostgreSQL 데이터베이스다(PGConf.EU 2026 발표를 옮긴 글). 컴퓨트와 저장소를 분리하면 1초 미만 데이터베이스 프로비저닝, 즉시 제로카피 브랜칭, 데이터 복사 없는 읽기 복제본, 유휴 시 0으로 줄어드는 오토스케일 컴퓨트가 가능해진다. 동시에 Postgres 내부의 새 시스템 엔지니어링 문제를 만들고 Postgres-레이크하우스 사이 데이터 이동의 새 아키텍처를 연다. 글은 세 부분으로 살펴본다. Lakebase 아키텍처(Databricks에 합류한 Neon 아키텍처 기반), 동적 공유 버퍼, LTAP(레이크 트랜잭션·분석 처리).

## 핵심 발견

- 분리 저장소: Postgres 컴퓨트가 WAL을 세 AZ에 분산된 Safekeeper로 스트리밍하고(AZ 2개 승인 시 쿼럼 내구), Pageserver가 WAL을 계속 재생해 Postgres 기본 페이지를 재구성해 객체 저장소에 불변 레이어 파일로 영속화한다. 트랜잭션은 Safekeeper 계층에서, 물질화된 페이지는 객체 저장소에서 내구화된다.
- 읽기 복제본은 프라이머리의 공유 저장소에 붙는다. 새 리더는 저장소가 아니라 컴퓨트만 추가한다. Safekeeper가 Pageserver와 읽기 노드 양쪽에 WAL을 흘려, 읽기 노드의 재생은 LSN 진행과 캐시 페이지 갱신만 하고, 복제본은 일관된 시점 스냅샷을 유지하는 비동기 복제다.
- Pageserver는 get_page_at_lsn을 구현한다. 모든 읽기가 페이지 키(x축)와 LSN(y축)의 2차원으로 주소화되며 LSM 트리로 구조화돼 컴팩션이 읽기 재구성 비용을 묶는다. 브랜칭은 선택한 LSN에서 공유 레이어 위의 기록 시 복사(copy-on-write)다.
- 컴퓨트는 격리된 microVM에서 Postgres를 돌리고 최소·최대 경계를 설정해 빠르게 오토스케일하며 유휴 시 0으로 줄어든다.
- 동적 공유 버퍼: 기본 Postgres는 부팅 시 shared_buffers를 한 번 정한다. 커뮤니티 노력(PostgreSQL 19에 커밋된 기초 프리미티브)에 Databricks의 두 패치 — 공유 버퍼 리사이징과 축소 가능한 DynaTable 해시 테이블 — 를 얹어, 정적 max_shared_buffers 상한 뒤에서 mmap/madvise/mprotect로 실행 중인 인스턴스가 버퍼를 늘리고 줄인다. 측정된 성능 퇴보는 없다(pgbench 처리량이 성장 창에서만 기준의 0.94까지 내려감).
- DynaTable이 버퍼 조회 테이블에서 DynaHash를 대체한다. 해시 원소가 버퍼 배열 슬롯과 1:1 정렬되고 C 포인터 대신 정수 인덱스를 쓴다. 조회가 20ns에서 16ns로(23% 단축, CPU 사이클 11개 절감) 줄고, DynaHash는 max_shared_buffers 64GB를 1GB로 줄였을 때 메모리의 약 50%를 잡아먹는다.
- LTAP(레이크 트랜잭션·분석 처리): 페이지가 객체 저장소에 있으므로 Spark 실행기가 샌드박스 Postgres 엔진으로 네이티브 힙 페이지와 프라이머리 키 인덱스를 오프라인에서 만들고, Lakebase가 ATTACH/DETACH PARTITION으로 원자적으로 교체한다. 1TB 내부 벤치마크 적재가 COPY 8시간에서 4분으로, 실고객 약 10억 행 파이프라인이 JDBC 8시간 초과에서 라이브 Postgres 영향 0으로 10분으로 줄었다.
- 반대 방향으로 Lakehouse//RT가 실시간 Postgres 페이지를 직접 읽는다(카탈로그·통계·읽기 LSN·MVCC 스냅샷에 대한 메타데이터 전용 핸드셰이크). 완전한 Postgres MVCC 필터링을 적용해 TPC-H SF10 총 시간은 Delta 네이티브 대비 3.3배, PostgreSQL 직접 실행 대비 33배 — Postgres 직접 질의보다 10배 빠르다.

## 세부 사항

- 내구성 비교 주의: 로컬 NVMe 쓰기는 빠르지만 단일 노드다. Lakebase의 다중 AZ 내구성을 맞추려면 AZ 간 동기 복제가 필요하고 그러면 같은 네트워크 지연이 커밋 경로에 돌아온다. 동등한 내구성 수준에서 시스템을 비교해야 한다.
- AZ 장애 시: Lakebase는 생존 AZ의 웜 Pageserver로 페일오버하고 두 Safekeeper가 쓰기 쿼럼을 유지하며, 객체 저장소의 페이지 레이어는 본래 다중 AZ다.
- 5단계 커밋 경로: 클라이언트 COMMIT, WAL 생성, 3개 Safekeeper 병렬 스테이징, 쿼럼 영속화(3개 중 2개 AZ 승인으로 커밋 반환), 셋째 Safekeeper 비동기 추격.
- 공유 버퍼 축소는 4단계로 진행된다. 퇴역 범위로의 신규 할당 중단, 핀 없는 버퍼 배출, 핀된 버퍼의 자연 해제 대기, mprotect 차단 후 madvise(MADV_REMOVE)로 물리 메모리 반환.
- Postgres 행을 객체 저장소의 개방형 컬럼 형식으로 무손실 트랜스코딩하는 기능이 로드맵에 있으며, 완성되면 분석 엔진이 ETL 없이 Postgres 데이터를 질의할 수 있다.
- 두 Databricks 패치는 pgsql-hackers에서 공개 개발 중이며 Ashutosh Bapat·Heikki Linnakangas와 협력해 PostgreSQL 20을 겨냥한다.
