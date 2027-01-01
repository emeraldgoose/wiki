---
title: "이제 정식 출시된 Genie Migrate Assessment로 Databricks Lakehouse 이전을 자신 있게 계획하기"
description: "Genie Migrate Assessment가 레거시 SQL 자산을 목록화하고 의존성을 지도화한다. 250파일 SQL Server 샘플이 251스크립트·791객체·8,317줄 코드의 보고서가 되고, 프롬프트 하나가 251파일을 의존성 순서의 7단계로 묶으며, 에이전트가 1단계의 95%를 첫 실행에서 깨끗이 변환한다."
tags: [source, databricks, migration, agents, lakehouse, sql, ko]
locale: ko
source_url: "https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally"
blog: databricks
published_date: 2027-01-02
---

# 이제 정식 출시된 Genie Migrate Assessment로 Databricks Lakehouse 이전을 자신 있게 계획하기

**Source**: [databricks](https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally)
**게시일**: 2026-12-29

## 개요

레거시 데이터 웨어하우스 이전은 수년간 쌓인 테이블·뷰·저장 프로시저·스크립트의 미로를 통과하는 일이다. 원래 코드를 쓴 엔지니어는 퇴사했을 수 있고, 얽힌 의존성 때문에 어떤 객체가 함께 옮겨질 수 있는지 알기 어렵다. 명확한 목록과 의존성 지도가 없으면 무엇을 먼저, 어떤 순서로 옮길지 결정할 수 없다. Genie Migrate의 이전 평가와 계획이 정식 출시됐다. 레거시 코드를 분석 보고서로 목록화하고 모든 의존성을 계보 그래프로 지도화한 뒤, 그 결과를 편집 가능한 단계별 이전 계획으로 묶는다. 계획이 확정되면 Genie Migrate가 클릭 한 번으로 각 워크로드를 병렬로 이전하는 에이전트를 띄운다.

평가와 계획은 Microsoft SQL Server, Azure Synapse Analytics, Teradata, Oracle, Snowflake, Amazon Redshift, Google BigQuery를 지원한다. 실습은 250파일 SQL Server 웨어하우스 샘플 이전으로 진행된다.

## 핵심 발견

- 먼저 목록화: 파일을 올리고 Analyze all을 누르면 250개 스크립트 전부와 각각 읽고 쓰는 테이블이 나열되며, 변환 전에 빠진 의존성을 표시한다(예제에서 5개 누락 테이블을 DDL 스크립트 추가로 해결).
- 보고서 탭이 자산 전체를 보여준다. Genie Migrate는 251스크립트·791객체·8,317줄 코드의 1,130문장 100%를 분석하고, 객체를 유형별로 나눠 사용 빈도순으로 정렬한다.
- 계보 탭은 파일별로 읽고 쓰는 테이블의 인터랙티브 그래프로 확대와 상·하류 강조를 지원한다. 예: 고객 생애가치 보고서를 재작성하기 전에 의존하는 모든 테이블 추적.
- 계획은 프롬프트로 만든다. "이 이전을 단계로 묶어라. 고객 보고가 먼저다" 한 문장이 의존성 순서의 7단계를 만들어 고객 보고의 선행물을 1단계에 당긴다. 코드를 옮기기 전에 모든 단계를 계보 탭에서 눈으로 검증할 수 있다.
- 단계는 에이전트가 병렬 실행하는 작업 단위다. 1단계 76파일을 ANSI SQL로 변환했을 때 95%가 첫 실행에서 깨끗했고, 남은 4개 저장 프로시저에는 확인 필요 항목이 붙었다(예: DATEPART 요일 번호가 일요일부터인지).
- 확인 필요 항목은 재사용 지식이 된다. Genie Migrate가 원인을 설명하고 수정안을 권고하며 커스텀 스킬로 저장해 2~7단계 변환에도 적용한다.

## 세부 사항

- 단계별 이동은 웨어하우스 전체가 옮겨질 때까지 기다리지 않고 한 번에 하나의 비즈니스 성과를 Databricks에서 실현하게 해준다.
- 의존성 순서 계획이 무엇을 먼저 옮겨도 안전한지에 대한 추측을 없앤다. 데이터 엔지니어링 리더와 사업 책임자가 코드가 움직이기 전에 무엇이 언제 이전되는지 정확히 본다.
- 1단계 이후에는 각 단계가 자기완결적이므로 나머지를 병렬로 착수할 수 있다.
- Genie Migrate는 자체 운영도 Databricks 파트너와의 진행도 가능하며 이전 계획 지원이 제공된다.
