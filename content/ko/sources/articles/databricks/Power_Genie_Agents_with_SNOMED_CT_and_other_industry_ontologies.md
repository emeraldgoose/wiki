---
title: "SNOMED CT 등 산업 온톨로지로 구동하는 Genie 에이전트"
description: "Loading an industry ontology such as SNOMED CT into Unity Catalog raises Genie Agents' cohort-definition accuracy from 63% to 86% on 100 OHDSI phenotype definitions."
tags: [source, databricks, data-engineering, ai-engineering, ko]
locale: ko
source_url: "https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies"
blog: databricks
published_date: 2026-12-11
---

# SNOMED CT 등 산업 온톨로지로 구동하는 Genie 에이전트

**원문**: [databricks](https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies) · **게시일**: 2026-12-10

## 개요

의료·생명과학 조직에서는 임상시험 대상자 코호트를 정의하는 일이 일상적이다. MedTech 기기 제조사가 복부 CT 영상과 짝지을 복부암 환자 전체를 뽑는다고 하자. Genie 에이전트에게 "복강암 환자 코호트를 만들어 달라"고 물으면 답이 비어 돌아올 수 있다. 데이터셋에 유방·대장·전립선·폐암 코드만 있었기 때문이다. 실제로는 대장암이 '복강의 악성 신생물'의 하위 개념이므로 90명의 환자가 답이어야 했다. 문제는 SQL이 틀린 것이 아니라 정의가 틀린 것이었다. 어떤 코드가 해당 질환에 포함되는지에 대한 거버넌스된 기준이 없으면, 에이전트는 임상의의 판단을 추측할 수밖에 없다.

SNOMED CT 같은 산업 온톨로지는 이 간극을 데이터로 메운다. 용어 체계의 상하위(IS-A) 관계와 동의어를 테이블로 적재하면, 에이전트가 문자열을 부분일치시키는 대신 계층을 따라 하위 개념까지 확장해 검색한다. 데이터브릭스는 이 글에서 SNOMED CT를 Unity Catalog에 테이블로 올려 Genie 에이전트에 연결하는 방법과, 그 효과를 정량적으로 측정한 결과를 함께 소개한다.

## 핵심 내용

- **코호트 정의 정확도 63% → 86%.** OHDSI Phenotype Library의 코호트 정의 100개를 골라 10,000명의 합성 환자 데이터에 적용한 결과, SNOMED CT가 있을 때 정확히 일치하는 진료 질과(정확도)이 63%에서 86%로 올랐다. 300회 답변 중 257회가 정답이었다.
- **부분 일치만 잘하는 단일 코드 정의에서 특히 취약.** SNOMED CT가 없으면 정확히 답한 비율이 정의가 단일 코드에 머문 경우 82%였지만, 여섯 개 이상의 코드를 아우르는 경우에는 17%까지 떨어졌다. 하위 유형을 놓치거나(예: 편두통 환자를 제외한 두통 질의) 너비를 과하게 잡는(예: 급성 심근경색에 일반 심근경색까지 포함) 두 종류의 오류가 반복됐다.
- **순위 지표도 함께 개선.** 미탐지 환자와 오탐지를 모두 벌점화하는 평균 F1은 0.82에서 0.93으로 상승했으며(p = 0.0002), 두 에이전트는 동일한 지시와 데이터 테이블 아래에서 유일한 차이인 SNOMED CT 접근 여부만 달랐다.

## 상세

테스트는 완전히 통제된 조건에서 진행됐다. 데이터에 쓰이는 질환 코드는 SNOMED CT로만 부여되어 있고, 두 Genie 에이전트는 동일한 질의 지시("해당 상태와 하위 질환에 속한 모든 환자를 찾아라")를 받았다. 한쪽만 SNOMED CT 테이블(concept\_current, synonym, is\_a, ancestor\_closure)을 읽을 수 있었고, 두 에이전트 모두 Synthea로 만든 환자·질환 테이블은 조회할 수 있었다. 질문 자체는 OHDSI 코호트 정의를 이름으로만 제시했다. 예를 들어 "Headache"라고 하면 코드나 정의를 주지 않고 이름만으로 물었기 때문에, 에이전트가 스스로 의미적 동의어를 찾아야 했다. 답변과 기준 코호트(모집단 환자 목록)를 환자 단위로 비교했고, 하나라도 빠지거나 추가되면 오답으로 처리했다.

계층 조회를 어떻게 구현했는지도 실용적이다. SNOMED CT는 본질적으로 그래프지만, Genie 에이전트는 SQL로 답한다. 그래서 별도 그래프 데이터베이스를 두지 않고 SNOMED CT를 Unity Catalog에 그대로 두고, 재귀 SQL 또는 폐쇄 테이블 방식(예: 성·조상 폐집합)으로 계층을 따라가게 했다. National Library of Medicine이 배포하는 RF2 파일을 적재한다고 보면 되는데, 관계 테이블의 각 행은 sourceId와 destinationId로 자식과 부모를 연결하고, 특정 typeId 값이 IS-A를 뜻한다. 파일 전체 3,647,177행 가운데 실제 계층에 쓰이는 활성 IS-A 링크는 650,757개뿐이며, 폐기된 링크는 삭제하지 않고 활성 플래그를 0으로 바꾸어 남긴다. 이런 구조를 그대로 테이블로 옮기면, 에이전트는 질문받은 개념을 기준으로 하위 개념까지 일관된 규칙으로 확장할 수 있으므로, 사람 분석가가 매번 코드 목록을 다시 판단해야 하는 부담이 없어진다.

## 참고 자료

- 원문: [SNOMED CT와 Genie 에이전트 튜토리얼](https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies)
