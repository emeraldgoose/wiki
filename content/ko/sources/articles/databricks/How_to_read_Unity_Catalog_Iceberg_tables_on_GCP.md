---
title: "GCP에서 Unity Catalog Iceberg 테이블 읽기"
description: "Unity Catalog가 관리하는 Iceberg 테이블은 오픈 포맷이라는 점을 실증하는 실습: GCP Dataproc의 오픈소스 Spark가 Databricks 라이브러리 없이 Iceberg REST API로 읽고 쓰는 방법과, 같은 파일을 Hive 카탈로그에 등록해 읽기 전용으로 공유하는 절차를 정리한다."
tags: [source, databricks, data-engineering, iceberg, gcp, ko]
locale: ko
source_url: "https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp"
blog: databricks
published_date: 2026-12-06
---

# GCP에서 Unity Catalog Iceberg 테이블 읽기

**원문**: [How to read Unity Catalog Iceberg tables on GCP](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp) — Databricks Data + AI Foundations · **게시일**: 2026-12-04

## 개요

Unity Catalog가 관리하는 Iceberg 테이블은 밖에서 보면 평범한 Apache Iceberg 테이블처럼 보인다. 내부는 표준 Iceberg 메타데이터(`metadata.json`과 매니페스트 목록, 매니페스트)와 Parquet 데이터 파일로 구성되며, 이 파일들은 고객 소유의 Google Cloud 프로젝트 안의 GCS 버킷, 그중에서도 스키마에 지정된 관리형 저장 위치에 자리한다. 그 파일들을 해석하기 위해 Databricks 런타임이나 Databricks가 만든 클라이언트가 반드시 필요한 것은 아니며, 자체 메타데이터가 열려 있다면 어떤 Iceberg 클라이언트든 접근할 수 있다. Databricks가 얹어주는 것은 이 테이블을 누가 사용할 수 있는지, 어떤 인증과 감사 규칙 아래에서 다뤄야 하는지를 정하는 관리 계층이다.

이 글은 그 테이블에 Databricks가 아닌 쪽에서 접근하는 두 가지 경로를 실제로 보여 준다. 첫 번째는 오픈소스 Spark가 GCP Dataproc 클러스터에서 실행되면서 Iceberg REST API를 통해 정보를 주고받는 방식이고, 두 번째는 같은 테이블의 메타데이터 파일을 Hive 메타스토어에 등록해 읽기 전용으로 조회하는 방식이다. 두 방식 모두 별도의 Databricks 전용 라이브러리 없이 동작하며, 글은 각 경로가 어떤 상황에 어울리고 어디서 한계가 드러나는지를 함께 짚는다.

## 핵심 내용

- **파일이 열려 있다는 주장의 근거가 명확하다.** Unity Catalog가 관리형으로 구성된 Iceberg 테이블은 표준 메타데이터 파일과 Parquet 파일로만 이루어진다. 데이터 파일은 고객 소유의 GCS 버킷, 스키마가 지정한 관리형 위치에 저장되며, 그 파일들을 읽는 데 필요한 것은 Iceberg 클라이언트뿐이다.
- **카탈로그 접속 방식은 표준 스펙을 따른다.** Unity Catalog는 Iceberg REST Catalog 명세를 구현한 엔드포인트를 제공하며, Spark는 익숙한 `type=rest`, `uri`, `warehouse`, 인증 토큰 설정만으로 붙는다. 별도의 Databricks 전용 설정이나 자국이 필요한 연결은 아니다.
- **자격 증명은 테이블 단위로 발급된다.** 외부 엔진이 모든 버킷 자격을 오래 들고 있는 대신, Unity Catalog가 테이블 단위의 짧은 수명 GCS 자격 증명을 매 접근마다 내준다. 이 방식은 Dataproc 클러스터가 표준 IAM 구성만으로 끝난다는 뜻이기도 하며, 버킷 단위 권한을 주는 대신 테이블 단위의 최소 권한을 유지할 수 있게 한다.
- **Hive 등록은 '복사'가 아니라 '가리키기'다.** 같은 `metadata.json`을 두 번째로 등록하는 것은 그 시점의 스냅샷을 참조하는 일일 뿐, 소유권을 옮기지 않는다. 이후 Dataproc을 통해 갱신된 내용이 Databricks 쪽에 즉시 반영되는 일도, 반대도 마찬가지도 없다.

## 상세

### 왜 파일 자체가 열려 있는가

실습은 기존 Unity Catalog 관리형 Iceberg 테이블을 출발점으로 삼는다. 이 테이블은 `USING ICEBERG`로 만들어졌으며, 실제로는 Iceberg 메타데이터 파일과 Parquet 데이터 파일, 그 둘이 전부다. 눈에 띄지 않는 부분까지 포함하면 파일의 구조는 모두 Iceberg 명세가 정의하는 형태라서, Databricks 플랫폼에 대한 참조 없이도 표준 도구로 접근할 수 있다. 논문에서는 "여기서 Databricks가 아무것도 하지 않는다"고 말하지 않는다. 다만 어떠한 요소도 독점 형식이 아니며, 같은 위치에 다른 클라이언트를 붙여도 동일한 결과를 얻는다는 점을 강조한다.

### REST API를 통한 접근

엔드포인트 경로는 `/api/2.1/unity-catalog/iceberg-rest`다. Spark 클라이언트는 `spark.sql.catalog` 계열 설정 대신 Iceberg 고유의 표준 속성을 사용해 접속하며, 핵심은 `type=rest`와 `uri`다. 클라이언트가 참조하는 구성은 Iceberg 런타임 jar에 따라 달라지지만 모두 표준 사양에 근거한다. 예컨대 `iceberg-spark-runtime` jad 3.5용(스칼라 2.12에서 동작)과 GCP용 번들 `iceberg-gcp-bundle`을 함께 사용하는 식이다. 실제로는 Spark의 스키마 설정과 Iceberg 런타임의 선택 조합이 소스의 버전과 맞아야 한다. 글에서는 2026년 11월 시점에 안정 버전으로 1.10.0을 언급하고 있다.

이 방식의 핵심은 '클러스터에 Databricks 라이브러리를 설치할 필요가 없다'는 점이다. 분석은 샘플을 출력하는 단순한 배치 잡 하나로 시작할 수 있으며, 새 테이블을 만들어 데이터를 채우는 것도 같은 수준의 복잡성을 가진다. Spark가 생성한 쓰기 요청은 동일한 REST 인터페이스를 통해 Unity Catalog에 커밋되며, 그 지점에서 양쪽 엔진이 같은 메타데이터를 가리키게 된다. 구체적으로는 `metadata.json` 조각의 위치가 갱신되는 것이다.

REST 경로가 가진 API적 이점과 별개로, 보안 측면의 접근 제어 설계도 주목할 만하다. Unity Catalog는 외부 클라이언트가 테이블을 로드할 때마다 해당 테이블에만 유효한 짧은 수명의 GCS 자격 증명을 발급한다. 이때 요청자의 주체에 스키마에 대한 `EXTERNAL USE SCHEMA` 권한이 있으면 자격 증명이 함께 반환된다. GCS 관련 자격 증명은 외부 쪽에서 별도로 구성할 필요가 없으며, 세션 전반에 영구 보관되는 키도 없다.

### Hive 카탈로그에 등록하기

여기서는 Dataproc에 기본 포함된 Hive 메타스토어를 활용한다. 현재 테이블의 메타데이터 파일 경로를 먼저 확보해야 하는데, REST API의 `loadTable` 응답에는 `metadata-location` 필드가 포함되어 있으므로 한 번의 호출로 얻을 수 있다. 받아 온 파일을 Iceberg의 `register_table` 절차로 등록하고 나면, 옆에 마련된 예제처럼 동일 데이터를 Hive 카탈로그를 통해 조회할 수 있게 된다. 두 카탈로그에 기록된 결과가 서로 일치한다는 점은, 앞서 확인한 파일 수준의 개방성이 실제 운영에서도 어떻게 드러나는지를 보여주는 장면이다.

다만 이 장에서는 이 과정을 곧바로 실무에 옮길 때 발생할 수 있는 오해를 짚어 준다. 등록은 테이블의 소유권을 이전하는 작업이 아니며, 실제 작업은 첫 번째 경로에서 이뤄진 상태를 잠깐 들여다보는 것에 가깝다. 같은 메타데이터를 두 개의 카탈로그에 등록하는 행위에는 구조적인 위험이 따른다. Iceberg의 `register_table` 자체가 한 테이블의 스냅샷을 여러 곳이 동시에 참조하면 정합성 문제가 생길 수 있다고 경고하고, 저자는 이 글의 예제에 "production 용도로 쓰지 않음"이라는 단서를 붙인다. 말 그대로의 이전이 필요하다면 원본 쪽에서 등록 해제를 먼저 수행하는 편이 안전한데, 글에 소개된 `UNREGISTER → REGISTER` 순서가 그 원칙에 더 가깝다. 다만 이 기능 자체가 2026년 11월 시점의 내부 시험 단계에 있다는 점도 짚어 둔다.

### 두 번째 카탈로그가 낡는 이유

두 경로의 차이가 가장 선명하게 드러나는 지점은 갱신 문제다. Databricks에서 행이 하나라도 수정될 때마다, 즉 `INSERT`, `MERGE`, `UPDATE`, `DELETE` 같은 연산이 발생할 때마다 해당 테이블의 새 메타데이터 파일이 만들어지고 Unity Catalog가 가리키는 포인터만 새 파일로 이동한다. 첫 번째 저장소에 등록된 두 번째 테이블은 이 과정을 알지 못한 채 예전 스냅샷을 계속 바라보게 된다. 두 카탈로그가 서로 다른 세대를 가리키는 상태가 이어지는 것이다. 이런 불일치를 피하려면 큐레이션 시점에 새 파일을 다시 가리키는 방식으로 해당 카탈로그의 등록을 갱신해야 하며, 게시글에 소개된 절차도 그 실습과 다르지 않다.

### 운영 시스템과 주의사항

운영 관점에서 가장 자주 걸리는 지점은 카탈로그 간 표류다. 두 등록 지점이 서로 다른 시점을 가리키기 시작하면 Dataproc 쪽은 갱신되지 않은 스냅샷을 읽고, 그 사실을 알려 주는 경고도 없다. 이 문제를 줄이려면 Databricks 쪽에서 새 데이터를 커밋한 작업이 끝날 때마다 Hive 쪽 등록도 이어서 갱신하는 절차를 두는 편이 안전하다. 갱신은 REST API로 현재 메타데이터 위치를 다시 받아 온 뒤, 기존 등록된 표를 PURGE 없이 DROP하고 새 파일로 register_table을 다시 호출하는 방식으로 이뤄진다. 이렇게 되면 갱신 사이의 짧은 구간에는 이전 스냅샷을 읽게 된다는 점도 함께 감수해야 한다.
또한 `DROP TABLE ... PURGE`는 Iceberg의 한 카탈로그에 등록된 참조를 지우는 명령이 아니라, 실제로 가리키는 파일까지 삭제하는 명령이다. 데이터 파일은 여전히 Unity Catalog 쪽 테이블의 소유이므로, 두 카탈로그가 같은 파일을 공유하는 상황에서 이 명령을 두 번째 카탈로그에 적용하면 안 된다. 정리가 필요할 때는 `PURGE` 없이 등록만 해제하고, 파일이 더 이상 필요하지 않을 때에는 원본 쪽에서 별도로 정리하는 편이 안전하다.
환경 특유의 제약도 있다. Dataproc에서 Spark 잡이 간헐적으로 실패하는 원인은 대개 라이브러리 조합의 불일치다. 이미지에 깔린 Spark·Scala 버전과 짝이 맞는 `iceberg-spark-runtime` 아티팩트가 필요하고, GCS 파일을 읽으려면 같은 버전의 GCS 커넥터(또는 해당 글에서 안내하는 GCP 번들)가 함께 있어야 한다. 두 아티팩트의 버전이 맞지 않으면 오류가 권한 문제처럼 보이는 경우가 많으므로, 이미지의 Spark 버전을 먼저 확인하고 그에 맞는 아티팩트를 골라야 한다. 더 근본적으로는 외부 클라이언트가 할 수 있는 일의 범위가 아직 제한적이다. 스냅샷 만료나 고아 파일 정리 같은 테이블 유지보수 작업은 이 경로에서 실행할 수 없고, Iceberg v3 테이블의 행 수준 변경 역시 외부 엔진에서 수행할 때 복사 기반 방식이나 삭제 벡터를 사용해야 한다.

## 참고 자료

- 글: [How to read Unity Catalog Iceberg tables on GCP](https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp) — Databricks Data + AI Foundations, 2026-12-04 게시, 저자 Harika Mariyala와 Saurav Bhowmick
- 글의 실습 코드: GitHub에 공개된 단계별 실행 스크립트 저장소
- 관련 문서: Unity Catalog 테이블과 호환되는 Iceberg 클라이언트, Databricks의 Iceberg 개요, Iceberg v3의 삭제 벡터와 행 수준 선형(row lineage) 기능
