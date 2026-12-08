---
title: "Vector Optimization으로 레이크하우스 벡터 검색 가속하기"
description: "Databricks가 Vector Optimization(베타)을 발표한다. 임베딩 열의 APPROX NEAREST BY 검색을 가속하는 인덱스로 — 10억 벡터 배치 검색에서 20배 이상 속도 향상, Predictive Optimization이 자동 유지, 새로 적재된 데이터는 인덱싱 전에도 검색 가능."
tags: [source, article, huggingface, databricks, data-engineering, ko]
locale: ko
source_url: "https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization"
blog: databricks
published_date: 2026-12-07
---

# Vector Optimization으로 레이크하우스 벡터 검색 가속하기

**원문**: [Databricks Blog](https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization)

## 개요

벡터 검색 서비스는 전통적으로 실시간 응용 — 실시간 응답하는 챗봇, 밀리초 안에 결과를 돌려주는 검색 바 — 에 집중해 왔다. Databricks의 Lakebase Search가 그 서빙 작업 부하를 담당한다. 그러나 기업들은 분석과 기계 학습을 위한 벡터 검색도 실행한다. 많은 쿼리 벡터의 최근접 이웃을 병렬로 찾아 처리량을 극대화하는 배치 작업 부하로, 대개 레이크하우스에 이미 살고 있는 대규모 데이터셋 위에서. 발표된 Vector Optimization(베타)이 그 절반을 가속한다.

글이 배치 사용 사례를 목록화한다. 엔티티 해석(파편화된 데이터셋에 걸쳐 거래를 상인에, 공급자 정체성을 시스템에 연결), 학습 데이터 중복 제거(중복 문서·이미지·기록 제거), 분류·태깅(문서 라벨링, 지원 티켓 범주화, 제품의 대형 분류 매핑), 추천 생성(오프라인 파이프라인으로 수백만 사용자의 개인화 추천). 전통 벡터 데이터베이스와 서빙 아키텍처는 이들을 위해 설계되지 않았다 — 그것들로 배치 쿼리를 실행하면 요청을 오케스트레이션하고 서빙 용량을 관리해 대규모 코퍼스에 대해 수천~수백만 쿼리 벡터를 검색해야 하며, 비용은 높고 성능은 낮다.

NEAREST BY는 벡터 검색을 레이크하우스로 가져오는 Databricks의 SQL 조인이다. Databricks Runtime에서 오픈 테이블 형식의 레이크하우스 데이터에 대해 직접 실행한다. Vector Optimization은 새 가속 계층이다. 임베딩 열에서 활성화되면 APPROX NEAREST BY 쿼리가 자동으로 인덱스를 사용해 벡터 검색을 유망 후보로 좁힌다 — 10억 벡터 데이터셋에 대한 대형 배치 검색에서 20배 이상의 속도 향상이다.

## 핵심 내용

- **분할.** 실시간 서빙(Lakebase Search) vs 배치 분석·ML 작업 부하. 배치 절반이 Vector Optimization을 얻는다.
- **배치 사용 사례.** 엔티티 해석, 학습 데이터 중복 제거, 분류·태깅, 추천 생성.
- **NEAREST BY.** 오픈 테이블 형식의 레이크하우스 데이터에 대한 벡터 검색용 SQL 조인, Databricks Runtime에서 실행. EXACT는 보장된 톱k, APPROX는 재콜 허용 시 인덱스 좁힘 검색.
- **Vector Optimization(베타).** 임베딩 열에서 단일 SQL 문으로 활성화(벡터 비교 점수 함수 지정). 인덱스는 비동기 구축되고 테이블 변화에 따라 Predictive Optimization이 자동 유지.
- **신선도.** 새로 적재된 데이터가 인덱스에 추가되기 전에도 검색 결과에 나타난다.
- **결과.** 10억 벡터 데이터셋 배치 검색에서 20배 이상 속도 향상.
- **로드맵.** 쿼리 간 데이터 재사용을 위한 최적화기·커널 개선. 압축 벡터 저장·비교의 양자화. 데이터 변화에 따른 검색 품질 유지의 자동 재학습.

## 상세

### 예시. 밤마다의 학습 데이터 큐레이션

글의 실습 예시가 배치 패턴을 구체화한다. 밤마다 Databricks 파이프라인이 해결된 지원 티켓을 지원 비서 미세조정용 데이터셋에 추가한다. 각 배치 추가 전에 기존 학습 예시와 유사한 질문-답변 쌍을 걸러야 한다. 기계학. 학습 테이블에서 행 추적과 벡터 최적화 활성화. 매일의 배치를 행 추적으로 스테이징. APPROX NEAREST BY로 티켓마다 최대 열 개 후보 매치를 찾고 0.95 이상 점수를 중복 후보로 유지. 임계값 이상 후보가 없는 티켓만 추가. 다음 학습 실행이 갱신된 Delta 테이블을 직접 읽는다 — 매일의 배치가 인덱스를 재사용하고, 데이터셋이 커져도 Predictive Optimization이 유지한다.

### 배치에서 SQL-조인이 중요한 이유

검색이 SQL로 실행되므로 결과가 다른 테이블과 조인되고, 사업 논리를 적용하고, 하류 파이프라인으로 저장된다 — 모두 Databricks 안에서. 이것이 NEAREST BY의 아키텍처 주장이다. 벡터 검색이 서빙 시스템에 대한 오케스트레이션 호출 패턴이 아니라 레이크하우스 테이블 위의 관계형 연산이 되어, 10억 벡터 배치 쿼리가 경제적으로 실현 가능해지고(인덱스로 20배 빨라진다).

### 운영자 부담 없는 인덱스 유지

두 운영 성질이 설계를 나른다. 비동기 인덱스 구축(활성화가 테이블을 막지 않음)과 데이터 변화에 따라 Predictive Optimization이 자동으로 인덱스를 유지하는 것 — 그리고 적재된 데이터가 인덱싱 전에 검색 가능하다는 신선도 규칙으로, 위의 중복 제거 패턴이 데이터 착륙과 검색 가능 사이의 간극을 결코 갖지 않는다.

## 참고 자료

- 원문: [Databricks Blog](https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization)
