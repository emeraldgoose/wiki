---
title: "Amazon Redshift와 Apache Iceberg v3로 데이터 레이크를 제자리에서 진화시키기"
description: "Amazon Redshift의 Iceberg v3 지원으로 기본값이 있는 컬럼 추가, 행 단위 변경 추적, 빈번한 갱신과 삭제 처리를 전체 재작성 없이 수행할 수 있습니다."
tags: [source, aws-big-data, data-engineering, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/transform-data-lakes-in-place-with-amazon-redshift-and-apache-iceberg-v3"
blog: aws-big-data
published_date: 2026-12-11
---

# Amazon Redshift와 Apache Iceberg v3로 데이터 레이크를 제자리에서 진화시키기

**원문**: [aws-big-data](https://aws.amazon.com/blogs/big-data/transform-data-lakes-in-place-with-amazon-redshift-and-apache-iceberg-v3) · **게시일**: 2026-12-10

## 개요

분석용 데이터를 개방형 레이크 포맷에 보관하는 팀은 대개 같은 고민에 부딪힌다. 컬럼 하나를 추가하려면 기존 파일을 다시 써야 하고, 증분 파이프라인은 마지막 실행 이후 어떤 행이 바뀌었는지 알 수 없으며, 잦은 갱신과 삭제는 삭제 파일을 계속 쌓아 스캔 비용을 끌어올린다. Apache Iceberg는 데이터 한 벌을 여러 엔진이 읽을 수 있게 해 주지만, 그 데이터 조각을 최신 상태로 유지하는 일은 여전히 별도 도구나 레이크 밖으로의 복사를 요구하는 경우가 많았다.

이 글은 차라리 그 자리에서 처리하는 쪽을 다룬다. Amazon Redshift의 SQL로 레이크에 이미 존재하는 개방형 데이터를 스키마 진화하고, 변경 이력을 추적하고, 레코드를 갱신하는 방식을 설명한다. Redshift는 Amazon S3에 있는 Iceberg 테이블(v2와 v3 모두)을 표준 SQL로 읽고 쓰며, 조인과 집계, 윈도 함수, 스키마 진화, 은닉 파티셔닝을 그대로 활용한다. 여기에 v3가 세 가지 기능을 더한다. 기본값을 가진 컬럼, 행 계보(row lineage), 삭제 벡터가 그것이다. Redshift가 만드는 결과가 표준 Iceberg v3 테이블이기 때문에, 이 테이블은 Apache Spark(Amazon EMR)처럼 v3를 이해하는 다른 엔진에서도 곧바로 읽을 수 있다.

## 핵심 내용

- **기본값 지정으로 백필이 사라진다.** v2에서는 의미 있는 값을 가진 컬럼을 추가하려면 기존 데이터 파일을 전부 다시 써야 했다. v3에서는 스키마 변경 시 기본값을 함께 선언하면 이전 파일은 건드리지 않아도 되고, 컬럼이 생기기 전에 기록된 행을 읽으면 그 기본값이 반환된다. 컬럼을 생략하거나 `DEFAULT`를 명시한 새 쓰기에도 같은 값이 적용된다.
- **행 계보가 증분 처리 범위를 좁힌다.** 각 행에는 고유한 `_row_id`와 함께, 해당 행을 삽입하거나 갱신한 마지막 쓰기의 순번을 담은 `_last_updated_sequence_number`가 부여된다. 파이프라인은 전체 테이블을 다시 훑는 대신 이 순번을 기준으로 지난 실행 이후의 삽입·갱신 건만 골라낼 수 있다. 삭제된 행은 이 계보에 포함되지 않으므로 삭제 전파는 별도로 처리해야 한다.
- **삭제 벡터가 잦은 갱신 비용을 억제한다.** 위치가 기록된 삭제 파일을 계속 쌓는 대신, 삭제된 행을 압축된 비트맵으로 인코딩해 Puffin 파일 안에 담는다. 데이터 파일 하나에는 삭제 벡터가 최대 하나만 존재할 수 있고, 이후의 삭제는 그쪽으로 합쳐지므로 삭제 파일 개수가 폭발하지 않고 읽기 성능도 안정적으로 유지된다. 비트맵은 행을 논리적으로만 삭제하므로 이전 스냅샷은 여전히 원본 행을 가리키며, 보존 기간상 실제 제거가 필요할 때는 압축(compaction)으로 정리한다.

## 상세

세 가지 기능 모두 새 API 대신 기존 SQL 워크플로 위에서 동작한다는 점이 중요하다. 게시글은 전자상거래 플랫폼이 수십억 건 규모의 주문 테이블에 `loyalty_tier` 컬럼을 기본값 'standard'로 추가하는 사례를 보여 준다. `ALTER TABLE`은 몇 초 안에 끝나고, 다운스트림 소비자는 백필 작업 없이 곧바로 새 컬럼을 조회할 수 있다.

계보 기능은 증분 처리에서 빛을 발한다. 밤새 예적금 합계를 다시 계산하는 금융 서비스 팀을 예로 들면, `_last_updated_sequence_number`를 기준으로 직전 실행 시점의 값보다 큰 순번만 고르면 삽입되거나 갱신된 행만 골라낼 수 있다. 반면 삭제 행은 추적 대상이 아니므로, 삭제 전파는 별도의 소프트 삭제 컬럼 등으로 따로 설계해야 한다.

삭제 벡터는 매일 반복되는 정정 작업이나 고객 정보 삭제 요청처럼 `UPDATE`·`DELETE`·`MERGE`가 빈번한 워크로드를 겨냥한다. v2에서는 이런 작업마다 위치 기반 삭제 파일이 하나씩 생겼고, 압축이 돌기 전까지 그대로 누적됐다. v3에서는 삭제 정보가 한 번의 파일이 아니라 압축 비트맵으로 표현되므로, 변경이 누적되어도 읽기 경로의 비용이 일정하게 유지된다. 물리적 삭제를 위해서는 Apache Spark나 Amazon S3 Tables의 관리형 유지보수를 이용한 압축이 여전히 필요하며, 그 전까지는 소유 데이터에 대한 이전 스냅샷이 정상적으로 원본 행을 참조한다.

또 하나 중요한 지점은 읽기와 쓰기 경로가 같은 카탈로그를 공유한다는 것이다. Redshift는 테이블 메타데이터를 AWS Glue Data Catalog에 보관하고, 실제 파일은 Amazon S3 및 Amazon S3 Tables에 둔다. 그래서 Apache Spark를 EMR에서 사용하는 팀도 데이터를 복사하지 않고 동일한 테이블을 열 수 있다. 포맷을 개방형으로 유지하는 것이 실제로 주는 이점이 바로 여기에 있으며, 하나의 사본으로 창고 기반 분석과 레이크하우스 도구를 함께 커버할 수 있다.

## 참고 자료

- 문서: [Amazon Redshift와 Iceberg v3](https://aws.amazon.com/blogs/big-data/transform-data-lakes-in-place-with-amazon-redshift-and-apache-iceberg-v3)
