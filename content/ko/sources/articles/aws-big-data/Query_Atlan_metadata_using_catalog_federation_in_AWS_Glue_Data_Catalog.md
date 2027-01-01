---
title: "AWS Glue Data Catalog의 카탈로그 페더레이션으로 Atlan 메타데이터 질의하기"
description: "Atlan Lakehouse를 AWS Glue Data Catalog로 페더레이션하면 거버넌스 메타데이터가 Iceberg 테이블로 질의 가능해진다. 약 56만 8천 자산 대상 AI 준비도 질의가 약 3초에 끝나고, 텍스트-SQL 에이전트는 26,077개 테이블을 12개 신뢰 후보로 좁히며, 계보를 걷는 PR 리뷰어가 열 영향을 약 11초에 추적한다."
tags: [source, aws-big-data, glue, lake-formation, athena, metadata, agents, atlan, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/query-atlan-metadata-using-catalog-federation-in-aws-glue-data-catalog"
blog: aws-big-data
published_date: 2027-01-02
---

# AWS Glue Data Catalog의 카탈로그 페더레이션으로 Atlan 메타데이터 질의하기

**Source**: [aws-big-data](https://aws.amazon.com/blogs/big-data/query-atlan-metadata-using-catalog-federation-in-aws-glue-data-catalog)
**게시일**: 2026-12-30

## 개요

조직들이 데이터 앞에 AI 에이전트와 텍스트-SQL 비서를 세우고 있다. 그런 에이전트의 정확도는 가진 맥락에 비례한다. 어떤 테이블이 인증됐는지, 비즈니스 용어가 무슨 뜻인지, 데이터셋 소유자가 누구인지 모르는 에이전트는 추측할 수밖에 없고 자주 잘못된 테이블을 고르거나 지표를 오독한다. 맥락을 찾기 어려운 이유는 데이터가 각자 카탈로그를 두는 웨어하우스·레이크·BI 도구에 흩어져 있기 때문이다. Atlan은 이 맥락을 한곳에 모으고, Atlan Lakehouse로 Iceberg REST 카탈로그 엔드포인트를 통해 Apache Iceberg 테이블로 퍼블리시한다.

AWS Glue Data Catalog는 원격 Iceberg 테이블에 대한 카탈로그 페더레이션을 지원한다. Atlan Lakehouse를 페더레이션하면 Atlan 메타데이터가 데이터 카탈로그의 테이블로 나타나고, 분석가·데이터팀·AI 에이전트가 Amazon Athena에서 SQL로 질의하며 AWS Lake Formation이 각자 볼 수 있는 테이블·열·행을 통제한다. 데이터 이동도 내보내기 파이프라인도 없다. Atlan은 테이블별로 수명이 짧은 읽기 전용 S3 자격증명을 발급하고, 통합은 개방형 Iceberg REST 표준을 써서 Athena·Redshift·EMR·Glue를 지원한다(저자들은 Athena로 시험).

## 핵심 발견

- 데모 테넌트의 gold 이름공간이 구성 요소를 제공한다. assets(자산별 한 행 — 소유자·설명·인증·태그), lineage_adjacency_list(상·하류 링크), glossary_details(비즈니스 용어와 연결 자산), data_quality_details(검사와 결과), relational_asset_details·bi_asset_details(열·테이블·대시보드·보고서 상세), data_mesh_details(데이터 제품과 도메인).
- 에이전트는 Atlan 맥락을 다른 테이블처럼 SQL로 읽는다. Athena 도구(StartQueryExecution/GetQueryResults)나 같은 호출을 Lambda로 감싸 Bedrock AgentCore 게이트웨이 대상으로 등록한 MCP 서버로.
- 접근 통제는 분업이다. Atlan이 무엇을 공유할지 정하고(수명 짧은 발급 자격증명, 고객 계정은 Atlan 버킷에 접근 불가) Lake Formation이 AWS 안에서 누가 질의할 수 있는지 정한다. Lake Formation은 역할이 보는 것을 좁힐 수 있지만 Atlan이 공유하지 않는 테이블을 노출할 수는 없다.
- 아키텍처는 세 부분이다. OAuth2로 Atlan에 인증하는 Glue 연결(클라이언트 시크릿은 Secrets Manager, scope PRINCIPAL_ROLE:lake_readers, vended-credential 위임), Atlan+Lake Formation 접근 통제, AWS 분석 서비스의 직접 질의. Atlan은 퍼블리시된 맥락을 보통 15분마다 갱신한다.
- 권한 부여는 카탈로그가 아니라 테이블에 DESCRIBE와 SELECT로 걸어야 한다.
- 분석에서 에이전틱 워크플로까지 일곱 패턴을 제시하며 앞의 셋은 테스트 테넌트에서 실행됐다.

## 세부 사항

- 패턴 1, AI 준비도 측정: Athena 질의 하나가 커넥터별 미문서화·무소유·VERIFIED 인증·계보 보유 테이블 수를 돌려준다. 약 56만 8천 자 asset 테스트 테넌트에서 약 3초에 끝났다. 예시 발견: 최대 원천의 23,498개 테이블 거의 전부가 설명은 있지만 소유자와 인증서는 하나도 없다 — 그 원천에는 에이전트가 고를 신뢰할 만한 테이블이 없다.
- 패턴 2, 텍스트-SQL 에이전트 근거화: glossary_details에서 비즈니스 용어를 찾고, assets에서 인증·문서화된 테이블만 고르고, 그 위에 SQL을 쓴다. "active customer" 질의가 26,077개 활성 테이블·뷰를 12개 신뢰 후보로 좁혀, 에이전트가 추측 대신 합의된 90일 정의를 필터로 적용하게 했다.
- 패턴 3, 병합 전 파이프라인 변경 검토: PR 웹훅이 Lambda를 시작해 lineage_adjacency_list를 재귀적으로 걷는다(Athena 재귀는 10단계, Atlan이 입력-출력 사이 프로세스를 기록하므로 변환 하나에 두 홉). STG_ORDERS의 TOTAL_AMOUNT_USD 이름 변경은 하류 열 셋(Redshift 2, Quick Sight 데이터셋 1)과, 테이블 수준 계보를 통해 Verified 대시보드 하나에 영향을 줬고, 에이전트가 PR에 코멘트를 달고 보류를 권고했다. 질의는 약 11초에 끝났다.
- 참고 패턴 4~7: GDPR 준비도(EventBridge Scheduler 주간 격차 보고서, 수정사항 소유자 배정), 운영 데이터와의 맥락 결합(Athena 교차 카탈로그 조인 + Data Exports·CloudTrail), 실패한 품질 검사에서 시작되는 데이터 사건 분류.
