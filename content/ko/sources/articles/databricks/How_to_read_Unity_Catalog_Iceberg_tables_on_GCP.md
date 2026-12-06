---
title: "GCP에서 Unity Catalog Iceberg 테이블 읽는 법"
description: "Dataproc의 순수 오픈소스 Spark로 Unity Catalog 관리 Iceberg 테이블을 읽고 쓰는 워크스루다. Iceberg REST API 경로(Unity Catalog의 /api/2.1/unity-catalog/iceberg-rest 구현, 공개 자격증 판매)와 이식성을 위한 Hive 메타스토어 register_table 경로이며, 3개 공개 층(형식, 카탈로그 API, 자격증 판매)으로 Databricks 라이브러리 없이 거버넌스는 한곳에 유지한다."
tags: [source, databricks, ko]
locale: ko
source_url: "https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp"
blog: databricks
published_date: 2026-12-06
---

# GCP에서 Unity Catalog Iceberg 테이블 읽는 법

**원문**: [databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp) · **게시일**: 2026-12-04

## 개요

Unity Catalog 관리 Iceberg 테이블은 자기 GCS 버킷에 저장된 표준 Apache Iceberg 메타데이터와 Parquet 파일이다. Dataproc 위 오픈소스 Apache Spark가 Databricks 라이브러리 없이 Iceberg REST API로 읽고 쓰며, 같은 파일을 다른 Iceberg 카탈로그(예: Hive 메타스토어)에 등록해 이식 가능 읽기 전용 접근도 가능하다. 워크스루가 평범한 Dataproc 클러스터에서 실행 가능 스크립트로 두 경로를 종단으로 시연한다.

세 층이 이를 가능하게 하며 어느 것도 독점적이지 않다. '공개 형식': 관리 Iceberg 테이블(USING ICEBERG)은 카탈로그·스키마 관리 저장 위치 아래 GCS 버킷의 Apache Iceberg 메타데이터(metadata.json, 매니페스트 리스트, 매니페스트)와 Parquet 데이터 파일이다. 파일 어디에도 Databricks를 읽기에 요구하지 않는다. '공개 카탈로그 API': Unity Catalog가 /api/2.1/unity-catalog/iceberg-rest에서 Iceberg REST Catalog 명세를 구현하고, 명세 클라이언트(Spark, Trino, Flink, PyIceberg, Snowflake, Dremio)가 모두 같은 type=rest·uri·warehouse·token 설정을 쓴다. Spark 구성에 Databricks jar도 Databricks 전용 속성도 없다(uri·warehouse를 바꾸면 같은 작업이 다른 Iceberg REST 카탈로그를 겨냥). '공개 자격증 판매': Spark가 테이블을 로드하면 Unity Catalog가 호출자 권한을 검사하고 테이블 위치로 범위 지어진 단기 GCS 자격증을 돌려준다(표준 Iceberg REST 접근 위임 흐름). Dataproc 클러스터에 버킷 키가 필요 없고 서비스 계정에도 접근이 불필요하다. 거버넌스는 한곳에 남는다.

설정: 메타스토어에서 외부 데이터 접근 활성화, Dataproc 정체성용 자격증 생성(워크스루는 PAT, 생산은 OAuth 서비스 주체), EXTERNAL USE SCHEMA 부여(Unity Catalog가 외부 엔진에 저장 자격증을 팔게 허용하는 권한)와 쓰기용 MODIFY·CREATE TABLE. 단일 노드 Dataproc 이미지 2.3(2026년 11월 기준 Spark 3.5·Scala 2.12 → Iceberg 런타임 아티팩트 매칭)과 Maven Central용 Cloud NAT 이그레스가 필요하며, iceberg-spark-runtime + iceberg-gcp-bundle(둘 다 1.10.0, 같은 버전이어야 함 — GCP 번들이 없으면 Spark가 카탈로그에는 닿지만 GCS 파일을 못 열고 권한 오류가 아니라 클래스 미발견 오류가 나온다). REST를 통한 읽기·쓰기는 각각 작업 제출 하나다. Dataproc에서 만든 테이블은 평범한 Unity Catalog 관리 Iceberg 테이블로 나타나며(Catalog Explorer, SQL 웨어하우스 즉시 질의, 권한·계보·감사 적용, 커밋이 REST API로 갔으므로 두 엔진이 테이블 상태에 동의), Hive 경로(Dataproc Hive 메타스토어에 metadata.json을 register_table)는 이식성 시연일 뿐이다. 생산에서는 각 테이블이 단일 카탈로그 소유여야 한다(같은 metadata.json을 여러 카탈로그에 등록하면 Iceberg 문서 경고대로 갱신 누락·데이터 손실·테이블 손상 위험).

## 핵심 내용

- **3개 공개 층.** 공개 형식(자기 버킷의 표준 Iceberg 메타데이터 + Parquet), 공개 카탈로그 API(/api/2.1/unity-catalog/iceberg-rest의 Iceberg REST 명세), 공개 자격증 판매(권한 검사된 단기 테이블 범위 GCS 자격증).
- **Databricks 없음 주장.** Spark 구성에 Databricks jar·속성 없음. 다른 곳을 겨냥하는 것은 uri·warehouse 한 줄 변경이다.
- **거버넌스 중심 유지.** Dataproc에 Unity Catalog 버킷 키 불필요. 모든 접근이 Unity Catalog 권한 검사 + 자격증 판매를 거친다.
- **두 경로.** REST(읽기 + 쓰기, 완전 통합: Catalog Explorer·계보·감사) 대 Hive register_table(읽기 전용 이식성 시연 — 생산에서 이중 소유 금지).
- **함정.** iceberg-gcp-bundle 누락이 클래스 미발견 오류(권한 오류 아님)로 실패. GCS 파일 열기에 GCSFileIO가 필요하다.

## 상세

### 왜 자격증 판매가 거버넌스 핵심 층인가

이식 가능 형식과 공개 API만으로는 버킷 자격증이 공유될 경우 어느 클라이언트든 버킷을 읽을 수 있다. 자격증 판매가 접근 결정을 Unity Catalog에 유지한다. 모든 외부 엔진(Spark, Trino, Snowflake)이 권한 검사 후에만 단기·테이블 범위 자격증을 받으므로, EXTERNAL USE SCHEMA가 문을 여는 단일 권한이고 모든 읽기가 한곳에서 감사 가능하다. '데이터는 자기 버킷에'와 '거버넌스는 카탈로그에'가 양립하게 만드는 것으로, 구성 가능 지표 글과 같은 단일 거버넌스 지점 논거다.

### 왜 Hive 경로를 시연하지만 권하지 않는가

register_table 시연이 파일이 표준 Iceberg임을 증명한다(어느 Iceberg 카탈로그든 채택 가능). 그러나 이중 카탈로그 소유는 Iceberg의 단일 작성자 일관성 가정을 깬다(명세 자체 경고대로 갱신 누락, 데이터 손실, 손상). 블로그의 이 정직성이 요점이다. 이식성이란 테이블을 다른 카탈로그로 '옮길 수 있다'는 것이지 둘을 동시에 겨냥해야 한다는 것이 아니다.

## 참고 자료

- 출처: [databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp)