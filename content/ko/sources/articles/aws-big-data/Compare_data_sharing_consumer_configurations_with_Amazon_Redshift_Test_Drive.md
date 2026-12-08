---
title: "Amazon Redshift Test Drive로 데이터 공유 소비자 구성 비교하기"
description: "Amazon Redshift Test Drive의 NodeConfigCompare 새 datashare 모드가 작업 재생을 데이터 공유 소비자로 확장한다 — 타깃별 자동 datashare 구성, 프로비전+서버리스 혼합, 데이터베이스 라우팅, datashare 인지 필터링, 외부 스키마 지원 — 감사 로그의 실제 쿼리로 크기 결정을 검증한다."
tags: [source, article, huggingface, aws, data-engineering, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/compare-data-sharing-consumer-configurations-with-amazon-redshift-test-drive"
blog: aws-big-data
published_date: 2026-12-07
---

# Amazon Redshift Test Drive로 데이터 공유 소비자 구성 비교하기

**원문**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/compare-data-sharing-consumer-configurations-with-amazon-redshift-test-drive)

## 개요

Amazon Redshift 데이터 공유로 작업 부하를 자체 소비자 웨어하우스에 분리할 때 자연스러운 질문이 따른다. 분리된 작업 부하를 처리하도록 소비자를 제대로 크기 조정했는가? 글이 권하는 답. 추정이 아니라 실제 작업 부하로 시험하라. Amazon Redshift Test Drive는 웨어하우스의 실제 쿼리를 후보 구성들에 재생하는 오픈소스 도구로, 확약 전에 크기 조정이나 인스턴스 전환 같은 변경을 검증하게 한다. 지금까지 Test Drive는 로컬 테이블에 대해 실행된 쿼리만 재생해 데이터 공유 쿼리를 벤치마크에서 빠뜨렸다. NodeConfigCompare의 새 datashare 모드가 그 간극을 닫는다. 재생 커버리지를 데이터 공유 소비자로 확장하고, 재생 전에 각 후보에서 datashare 연결을 재수립해 데이터 공유 쿼리가 시험의 일부로 실행되게 한다. 재생은 읽기 전용 데이터 공유 작업 부하로 제한되어, 운영 작업을 방해하지 않고 소비자 구성을 검증한다.

DATASHARE_CONFIG.ENABLED가 true일 때 도구의 동작 루프. 시간 창에 걸쳐 소비자 감사 로그에서 쿼리를 추출하고, 소비자 스냅샷을 여러 타깃 구성(프로비전 클러스터와 서버리스 워크그룹)에 병렬로 복원하고, 각 타깃에 datashare를 구성하고(생산자 승인, 오래된 참조 제거, 새 datashare 데이터베이스 생성), 소비자의 datashare 쿼리를 각 타깃에 재생하고, 성능 지표를 임의 타깃에서 조회 가능한 비교 뷰로 모은다.

## 핵심 내용

- **질문.** 데이터 공유 소비자가 분리 작업 부하에 맞게 크기 조정되었는가? 추정이 아니라 실제 작업 부하로 시험.
- **닫힌 간극.** Test Drive가 로컬 테이블 쿼리만 재생. datashare 모드가 커버리지를 데이터 공유 소비자(읽기 전용)로 확장, 타깃별 datashare 연결 재수립.
- **다섯 기능.** 타깃별 자동 datashare 구성(승인, 오래된 참조 제거, 새 datashare DB, 재생 사용자 승인). 한 비교에서 프로비전+서버리스 타깃 혼합(ra3.xlplus 2노드 vs 128-RPU 워크그룹). 구성 가능 데이터베이스 라우팅. datashare 인지 쿼리 필터링(custom_replay_datashare.yaml). 외부 스키마 지원.
- **데이터베이스 라우팅.** 재생 쿼리는 datashare DB로. 관리 연산(DDL, 통계 수집, 결과 채우기)은 관리 DB로(MANAGEMENT_DATABASE, 기본 dev) — datashare DB는 DDL 미지원. 생산자 승인은 이름으로 datashare 해석.
- **외부 스키마.** 소비자 스냅샷에 보존되어, 같은 이름의 datashare DB가 각 타깃에 재생성되면 자동 해석. 감사 로그가 그런 쿼리를 dev에서 실행된 것으로 기록하므로 dev로 필터.
- **안내.** 소비자 파라미터 그룹 내보내기 → 새 소비자 스냅샷 → 구성 파일 커스터마이즈 → CloudFormation 배포 → 실행 → 나란히 결과 분석.

## 상세

### 왜 데이터 공유 재생에 특별 처리가 필요했는가

데이터 공유와 로컬 테이블 작업 사이의 두 구조적 차이가 설계를 끌었다. 데이터가 생산자에 있다. 소비자가 datashare 연결을 통해서 접근하지 로컬 저장소가 아니다 — 그래서 소비자 스냅샷 복원이 스키마와 로컬 객체는 주지만 데이터 경로는 주지 않는다. 그리고 datashare 연결이 스냅샷 복원을 살아남지 못한다. 각 타깃이 재연결되어야 하며, 도구가 이를 자동화한다(타깃당 4단계 구성). 이것이 순진한 재생이 실패하거나 조용히 잘못된 것을 벤치마크하게 만드는 이유다.

### 데이터베이스 라우팅의 미묘함

라우팅 설계가 Redshift 구속을 반영한다. datashare 데이터베이스는 DDL을 지원하지 않는다. 그래서 도구가 연결별로 관심사를 분리한다 — 재생 쿼리(읽기만 필요)는 작업이 실제로 실행되는 datashare DB로 가고, 관리 연산(DDL, 통계 수집, 결과 채우기)은 관리 DB로 간다. 생산자 측 승인이 이름으로 datashare를 해석해, datashare가 어느 데이터베이스에 있든 작동한다 — datashare가 dev에 없는 팀을 위한 강건성 디테일이다.

### 예시 결정

글의 실습 예시가 도구의 목적을 구체화한다. 프로비전 생산자가 BI를 서비스하는 소비자에게 데이터셋을 공유하며, 질문은 2노드 ra3.xlplus 프로비전 클러스터와 128-RPU 서버리스 워크그룹 중 어느 것이 더 맞는가다. 같은 감사 로그 유도 작업 부하가 양쪽에 병렬로 재생되고, 나란히 지표가 크기 질문에 추정 대신 증거로 답한다.

## 참고 자료

- 원문: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/compare-data-sharing-consumer-configurations-with-amazon-redshift-test-drive)
