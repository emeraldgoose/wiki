---
title: "Genie Code로 종단 ML 워크플로 구축하기"
description: "Genie Code의 ML 수명주기 워크스루를 크롤·워크·런으로 보여준다. 원시 Lending Club 데이터에서 작동하는 분류기까지(미해결 'Current'를 미라벨로 제외한 라벨 엔지니어링, 사후 상환 컬럼의 누출 제거), 재사용 Feature View와 Model Serving 배포를 거쳐 예약 재학습·모니터링까지. Genie Ontology(Unity Catalog + 작업공간 맥락)로 구동되는 설계 파트너다."
tags: [source, databricks, ko]
locale: ko
source_url: "https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code"
blog: databricks
published_date: 2026-12-06
---

# Genie Code로 종단 ML 워크플로 구축하기

**원문**: [databricks.com/blog/build-end-end-ml-workflows-genie-code](https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code) · **게시일**: 2026-12-03

## 개요

ML 모델 구축은 생산 투입의 일부일 뿐이다. 데이터 과학자는 특징 엔지니어링, 실험 추적, 모델 배포, 파이프라인 자동화, 시간에 걸친 성능 모니터링도 해야 하며, 이 상호 연결된 워크플로를 여러 도구에 걸쳐 관리해야 한다. Genie Code가 자연어로 ML 수명주기를 다루게 돕는다. Databricks 도구와 작업공간 맥락에 접근해 데이터를 탐색하고, 모델을 만들고, 잠재 문제를 식별하고, 배포·운영 인프라를 세운다. 개발자가 워크플로를 안내하고, 결정을 검토하고, 진행하며 반복한다.

워크스루는 원시 Lending Club 데이터(samples/databricks/datasets/lending-club-loan-stats, 145컬럼)의 대출 불이행 예측 모델을 3단계로 다룬다. '크롤' — 원시 데이터에서 작동하는 모델까지(데이터셋 탐색, 누출 식별, 특징 엔지니어링, 모델 학습, MLflow 실험 추적). '워크' — 실험을 배포 가능한 ML 해법으로(재사용 Feature View, 성능 튜닝, 설명 생성, Model Serving 배포). '런' — 자동화·모니터링(예약 재학습, 배포 워크플로, 생산 MLOps 모니터링).

왜 ML에 Genie Code인가: Genie Ontology로 구동되어 Unity Catalog와 작업공간의 맥락으로 데이터 의미, 자산 관계, 이미 구축된 것을 이해해 고립된 코드 생성이 아니라 정보에 기반한 권고를 하고, MLflow·Feature Store·Model Serving 등 Databricks ML 능력을 넘나들어 각 단계를 별도 프로젝트로 취급하지 않고 실험부터 배포·모니터링까지 이어서 구축한다. 구축 전에 기존 것을 정찰하라. 기존 특징·파이프라인·모델·노트북을 묻는 프롬프트가 재사용 Feature View, 증강 파이프라인, 유사 모델을 드러내 큰 프로젝트에서 며칠을 절약할 수 있다.

라벨 엔지니어링 발견이 이 글의 진단 예시다. 6개 대출 상태 중 'Current'(122,469행)는 미해결 결과이고 'In Grace Period'는 모호하다. 13만 행 전체에 분류기를 돌리면 미라벨 데이터로 학습하는 것이다. Genie Code가 즉시 이를 잡아 둘 다 제외하고 나머지를 매핑했다. 마찬가지로 145원본 컬럼에서 사후 개시 상환 데이터(total_pymnt, recoveries, last_pymnt_d, 상환했기 때문에 존재), 식별자·무관 텍스트, 고난·합의 컬럼(대출이 나쁘게 끝난 뒤에만 채워짐), 공동 신청 필드(개인 신청에 대부분 null)를 제거했다. 결과를 훼손할 수 있는 모델링 결정을 학습 전에 식별하는 도메인 추론이며, 개시 분기가 한 분기라 시간 분할이 의미 없어 무작위 분할을 쓴다는 트레이드오프도 표면화했다.

## 핵심 내용

- **3단계 틀.** 크롤(작동 모델) → 워크(배포 가능 해법) → 런(자동화 + 모니터링). 별도 프로젝트가 아니라 에이전트 워크플로로서의 ML 수명주기다.
- **맥락 이점.** Genie Ontology(Unity Catalog + 작업공간 그래프)가 기존 것에 권고를 접지시킨다. 재사용 자산 발견용 정찰 우선 프롬프트 패턴이 있다.
- **라벨 엔지니어링 예시.** 학습 전 'Current'(미해결)와 'In Grace Period'(모호) 제외. 사전 정의된 모델링 단계가 아니라 문제 특화 추론의 에이전트 적용이다.
- **누출 예시.** 사후 개시 상환 데이터, 고난·합의 컬럼, 식별자 제거. 예측 시점에 unavailable한 특징으로 학습하는 것을 막는 도메인 추론이다.
- **트레이드오프 표면화.** 시간 분할 대 무작위 분할을 조용히 선택하지 않고 근거와 함께 플래그한다.

## 상세

### 왜 누출 예시가 이 글의 논거인가

워크스루가 시연하는 구체적 실패 양상(미라벨 'Current' 행, 사후 개시 컬럼)은 약한 모델이 아니라 '오도하는' 모델을 만드는 것들이며, 벤치마크 논문(SpecEngineeringBench, DSPath)이 DS 에이전트의 핵심 기술로 식별하는 학습 전 감사 실패 패턴이다. 논거는 Genie Code가 이 결정(라벨 정의, 특징 적격성)에 도메인 추론을 적용한다는 것이며, 이것이 설계 파트너인 이유다. 인간이 추론을 검토·확인하고 에이전트가 데이터 고고학을 한다.

### 왜 정찰 우선 단계가 규모에서 중요한가

'기존 것을 정찰' 프롬프트(기존 Feature View, 증강 파이프라인, 유사 모델)는 에이전트적 로봇공학 분류의 재사용 질문(실행이 무엇을 재사용할 수 있는가)을 ML 워크플로에 적용한 것이다. 큰 프로젝트에서 이미 존재하는 특징·모델을 다시 만드는 것은 며칠의 낭비이며, 온톨로지 뒷받침 발견이 답을 추측이 아니라 신뢰롭게 만든다.

## 참고 자료

- 출처: [databricks.com/blog/build-end-end-ml-workflows-genie-code](https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code)