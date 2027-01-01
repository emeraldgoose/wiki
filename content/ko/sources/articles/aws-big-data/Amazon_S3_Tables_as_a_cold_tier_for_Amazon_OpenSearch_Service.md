---
title: "Amazon OpenSearch Service의 콜드 티어로서의 Amazon S3 Tables"
description: "카탈로그 퍼블리싱으로 OpenSearch Service가 노화된 로그 인덱스를 S3 Tables의 Apache Iceberg 테이블로 복사한다. 4억 1,700만 레코드 하루치가 1분 안에 퍼블리시되고, DuckDB는 30일치 로그(125억 레코드, 737GB Parquet)에 대한 구조화 질의를 약 10초에 답하며, strict_mapping 가드레일이 공유 스키마를 지킨다."
tags: [source, aws-big-data, opensearch, s3-tables, iceberg, log-analytics, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/amazon-s3-tables-as-a-cold-tier-for-amazon-opensearch-service"
blog: aws-big-data
published_date: 2027-01-02
---

# Amazon OpenSearch Service의 콜드 티어로서의 Amazon S3 Tables

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/amazon-s3-tables-as-a-cold-tier-for-amazon-opensearch-service)
**게시일**: 2026-12-30

## 개요

로그 데이터는 뜨거운 수명이 짧고 차가운 수명이 길다. 팀은 최근 며칠을 끊임없이 검색하지만 그 이후 몇 달은 감사·장기 추세·예상보다 멀리 거슬러 올라가는 사건 조사를 위해 보관해야 한다. 그 몇 달을 검색 클러스터에 두면 대부분 놀고 있는 컴퓨트 비용을 지불하는 것이고, 내보내면 모든 문서를 다시 읽는 파이프라인을 만들어 운영해야 한다. 카탈로그 퍼블리싱으로 Amazon OpenSearch Service가 이제 최적화 엔진 도메인의 인덱스를 고객 계정의 Amazon S3 Tables 내 Apache Iceberg 테이블로 직접 퍼블리시한다.

메커니즘이 싼 이유는 일이 이미 끝나 있기 때문이다. 최적화 엔진은 각 인덱스를 Apache Parquet로 저장하므로 퍼블리시는 데이터를 재인코딩하지 않고 파일을 복사한다. 기존 ISM 정책이 데이터 스트림의 백킹 인덱스를 노화되면 S3 테이블로 옮기고 보존 기한이 끝나면 제거하게 할 수 있다. 도메인은 최근 데이터를 검색 가능하게 유지하고, 노화된 데이터는 자체 엔진 — DuckDB, EMR Serverless의 Spark, Iceberg v3 호환 엔진 — 으로 질의하며, 이 S3 테이블이 콜드 티어다. 최적화 엔진은 모든 데이터를 Parquet에 저장하고 검색 설정 필드를 Lucene 역색인에 추가로 기록하는 로그 분석용 엔진 모드로, 분석은 벡터화된 Apache DataFusion 엔진이 수행하고 검색 술어는 같은 쿼리 안에서 Lucene으로 넘긴다.

## 핵심 발견

- 두 독립 경로: 쓰기 경로는 로그를 데이터 스트림에 수집하고 ISM이 노화된 백킹 인덱스를 Iceberg 테이블에 퍼블리시한 뒤(테이블 커밋이 성공한 후에만) 도메인에서 삭제한다. 읽기 경로는 질의 엔진이 자체 IAM 역할로 Iceberg REST를 통해 S3 Tables 카탈로그에 직접 붙는다. OpenSearch 구성 요소는 관여하지 않는다.
- 리전에서 카탈로그 퍼블리싱을 처음 켜면 계정에 opensearch 테이블 버킷이 만들어지고 각 도메인은 자기 이름공간으로 퍼블리시한다.
- OpenSearch 매핑이 타입별로 Iceberg 스키마에 대응한다(keyword/text→string, date_nanos→timestamp_ns, object→struct, flat_object→string to string map 등). object 필드는 SQL에서 점 표기 이름을 유지하고 카탈로그가 출처 열(index_name, _index_uuid, _shard_id, _start_time, _end_time)을 추가한다.
- 스키마 진화는 필드 이름으로 병합한다. 새 필드는 열을 추가하고, 타입 확장은 받아들이고, 충돌하는 타입 변경은 거부한다. index.catalog.strict_mapping이 이 검사를 매핑 갱신 시점(명시적 PUT _mapping과 동적 벌크)으로 옮겨 필드 이름을 밝힌 400으로 실패시키고, 바인딩된 인덱스는 append-only여야 하며 하나의 기록된 시간 필드를 공유해야 한다.
- 퍼블리시는 Parquet 푸터에서 파일별·열별 통계를 재스캔 없이 기록하고, Iceberg 기본 100열 통계 상한을 들어 어떤 매핑 필드로도 프루닝이 가능해진다. index.catalog.timestamp_epoch가 시간 범위를 좁힌다.
- 글의 2티어 ISM 정책에서 각 생성은 10일간 뜨겁게 유지되다 10일 차에 퍼블리시되어 도메인에서 삭제되고, 30일 차에 테이블에서 제거된다.

## 세부 사항

- 측정된 퍼블리시 성능: 하루치 로그(인덱스 1개, 프라이머리 샤드 3개, 약 53GB 프라이머리 저장소, 4억 1,700만 레코드)가 55~62초에 퍼블리시됐고, 행 수·파일 수·바이트가 원본과 정확히 일치했다.
- 30일 스트레스 테스트는 125억 레코드 — 1,438개 데이터 파일에 737GB Parquet — 를 쌓았고, 인터페이스 VPC 엔드포인트를 거쳐 c7gn.16xlarge 1대(64 vCPU, 128GiB, 200Gbit/s)의 DuckDB 2.0으로 질의했다. 콜드캐시 타이밍에 S3 다운로드가 포함된다.
- 10분 창 질의는 3개 파일, 93개 로우 그룹 중 8개 — 125억 레코드 중 약 800만 — 만 읽고 0.42초에 돌아왔다. 3단계 프루닝(매니페스트 리스트 파티션 범위, 매니페스트 엔트리 열 통계, Parquet 로우 그룹 통계) 덕이다. 시간 순으로 기록된 로그는 로우 그룹을 10분 슬라이스로 유지하고, 타임스탬프가 흩어진 백필은 모든 로우 그룹이 하루 전체를 덮게 만들어 전부 읽게 했다.
- 30일 데이터의 대표 질의 지연: 희귀 용어 최근 100건 1.0초, 결제 오류가 가장 많은 날 9.7초, 심각도별 이벤트 10.7초, 한 트레이스의 전체 이벤트 19.8초, 심각도별 정규식 접두사 매치 77.3초.
- 같은 정규식 개수 세기를 Spark on EMR Serverless에서 수행(10일간 2,400,995개 ERROR 이벤트, DuckDB와 동일)한 결과 사전 초기화된 16vCPU 실행기 10개에서 73.8초가 걸렸다.
- 정리 시 주의: 테이블은 고객 소유이며 도메인보다 오래 산다. 인덱스를 테이블에서 제거하고 빈 테이블을 드롭한 뒤 도메인을 삭제한다.
- 시작 방법: OpenSearch 3.9를 실행하는 최적화 엔진 도메인에서 카탈로그 퍼블리싱을 켜고, 데이터 스트림 인덱스 템플릿에 index.catalog.table을, ISM 정책에 publish_to_catalog를 추가한다.
