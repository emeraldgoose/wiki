---
title: "Auto-TTL로 데이터 보존 정책 구현하기"
description: "Auto-TTL은 Unity Catalog 관리형 테이블에서 보존을 SQL 한 줄로 바꾼다. DELETE ROWS N DAYS AFTER 한 줄을 선언하면 Predictive Optimization이 DELETE, PURGE, VACUUM을 백그라운드에서 실행하며, 물리 삭제 시점까지 계산하는 타이밍 모델을 함께 제시한다."
tags: [source, databricks, unity-catalog, governance, data-lifecycle, ko]
locale: ko
source_url: "https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl"
blog: databricks
published_date: 2026-12-15
---

# Auto-TTL로 데이터 보존 정책 구현하기

**원문**: [databricks](https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl) · **게시일**: 2026-12-14

## 개요

모든 테이블에는 결국 보존 규칙이 필요하다. EU 개인정보보호법(GDPR) 같은 규제는 개인 데이터를 얼마나 오래 보관할 수 있는지 제한하고, 수명이 다한 행이 남아 있을수록 스토리지 비용은 늘어나며, 오래된 레코드는 그 테이블을 읽는 분석가와 AI 에이전트에 잡음을 더한다. 얼마나 보관할지 정하는 것은 쉽다. 문제는 집행이다. 보통의 패턴은 테이블마다 DELETE 작업을 예약하고, 그 뒤에 파일을 실제로 스토리지에서 치우도록 VACUUM 일정을 잡으며, 둘 중 하나가 실패하면 누군가 알아채야 하는 구조다. 규칙이 서로 다른 수천 개 테이블에 적용되면 그 자체가 두 번째 파이프라인 세트가 된다.

2026년 6월부터 정식 제공된 Auto-TTL은 그 작업들을 선언형 정책 하나로 바꾼다. Unity Catalog 관리형 테이블에서 지정한 DATE 또는 TIMESTAMP 열 값으로부터 정해진 일수가 지나면 행을 삭제한다는 규칙을 테이블에 선언하면, Predictive Optimization이 삭제 절차를 백그라운드에서 대신 수행한다. 작성하거나 예약할 정리 파이프라인이 없다. 출시 이후 수백 고객이 페타바이트 규모의 데이터 정리에 사용했고, Yottaa의 CTO는 수백 테라바이트를 정리하며 레코드 보존 정책을 정의·집행하는 명확하고 신뢰할 수 있는 방법이 되었다고 말한다.

지원 범위는 Unity Catalog 관리형 Delta Lake 테이블, 관리형 Apache Iceberg 테이블, Spark Declarative Pipelines의 스트리밍 테이블이다. 구체화된 뷰(materialized view)와 외부 테이블은 지원하지 않는다. 다만 외부 테이블은 `ALTER TABLE ... SET MANAGED`로 제자리에서 관리형으로 바꿀 수 있고, 이름·권한·이력이 유지되며 카탈로그 커밋 덕분에 전환 후에도 외부 엔진이 안전하게 계속 쓸 수 있다.

## 핵심 내용

- SQL 한 줄 정책: `ALTER TABLE ... DELETE ROWS 30 DAYS AFTER created_at`(또는 `CREATE STREAMING TABLE` 시 같은 절)이 정책 전부다. `SHOW TBLPROPERTIES`에서 `autottl.expireInDays`와 `autottl.timestampColumn` 속성으로 적용을 확인하고, `ALTER TABLE ... DROP ROW DELETION`으로 제거한다.
- 요건은 짧다. Unity Catalog 관리형 테이블, Predictive Optimization 활성화(기본값이며 테이블에서 끄면 Auto-TTL도 멈춘다), MODIFY 권한, 정책 설정은 Databricks Runtime 17.3 이상(이전 런타임도 정책이 걸린 테이블을 읽고 쓰는 것은 가능).
- 삭제의 양쪽 절반이 자동이다. 행이 만료되면 Predictive Optimization이 DELETE를 실행하고 이어서 VACUUM을 실행한다. 삭제 벡터가 켜진 테이블에서는 그 사이에 PURGE를 돌려 삭제된 행이 빠진 파일로 다시 쓴다.
- 타이밍은 비동기다. DELETE와 VACUUM은 각각 최대 3일까지 늦어질 수 있고, 그 사이의 삭제 파일 보존 기간(기본 7일) 동안에는 삭제된 행이 타임 트래블로 여전히 도달 가능하다. 30일 정책이 곧 30일째에 사라진다는 뜻이 아니다.
- 정확한 삭제 기한이 필요하면 역산한다. `expiration_days = target_days − 6 − deleted_file_retention_days`. 기본 보존 기간에서 30일 안에 스토리지를 비우려면 정책을 17일로 설정한다.
- 전 과정이 관측 가능하다. `system.storage.predictive_optimization_operations_history` 시스템 테이블이 실패와 예상 DBU 소비를 포함한 모든 DELETE·PURGE·VACUUM 작업을 기록하고, 테이블별로는 DESCRIBE HISTORY가 같은 작업을 나열한다.

## 상세

문법보다 운영 모델이 중요한데, 글은 이를 정확하게 짚는다. 시간 열 값이 t인 행은 파일이 사라지기까지 네 단계를 지난다. 만료, DELETE, 삭제 파일 보존 구간, VACUUM이다. DELETE와 VACUUM이 각각 비동기로 최대 3일 늦어질 수 있고 그 사이에 7일 보존 구간이 있으므로, 데이터가 물리적으로 제거되는 시점은 만료 후 최대 6일 + 삭제 파일 보존 기간, 기본값 기준 만료 후 최대 13일이다. 규제 대응 관점의 공식도 여기서 바로 나온다. 목표 기한에서 이 최악의 경우 창을 빼서 만료 기간을 정하고, 실제 삭제는 모니터링 질의로 확인해야지 명목상 숫자를 믿으면 안 된다.

모니터링이 설계의 다른 절반이다. 시스템 테이블은 성공만 기록하지 않는다. 작업별로 실패와 예상 DBU 소비까지 남기므로, 실패한 작업을 찾는 질의에 알림을 걸어 정리가 멈춰 있으면 가정이 아니라 통보로 알게 하는 패턴을 권한다. 글에는 최근 7일의 DELETE가 있던 테이블 집합과 작업 이력을 조인해 DELETE·PURGE·VACUUM 흔적을 시작 시각 역순으로 돌려주는 바로 쓸 수 있는 질의도 포함되어 있다.

스트리밍 상호작용도 별도로 짚는다. Auto-TTL의 삭제는 스트리밍 읽기에서 데이터 변경으로 나타나므로, TTL이 걸린 테이블을 읽는 스트림은 `skipChangeCommits`를 설정해야 하고 그렇지 않으면 행이 삭제될 때 스트림이 실패한다. 운영에서만 드러나는 디테일을 FAQ가 물리 삭제 시점 질문 바로 옆에 놓은 셈이다.

로드맵은 Auto-TTL을 Predictive Optimization이 데이터 전체 수명 주기를 관리하는 첫 단계로 위치시킨다. 여러 테이블에 한 번에 보존 규칙을 걸는 태그 기반 정책, 더 표현력 있는 만료 규칙, 자동 정책 추천, 자주 읽지는 않지만 보관해야 하는 데이터를 위한 아카이빙·티어링, 그리고 Governance Hub에서의 Auto-TTL 관측성이 예고되어 있다. 시작 방법도 의도적으로 작다. 보존 규칙이 명확한 테이블 하나를 골라 `ALTER TABLE ... DELETE ROWS`로 정책을 걸고, 다음 며칠간 시스템 테이블을 지켜보라는 것.

## 참고 자료

- 원문: [databricks](https://www.databricks.com/blog/how-implement-data-retention-policies-auto-ttl)
