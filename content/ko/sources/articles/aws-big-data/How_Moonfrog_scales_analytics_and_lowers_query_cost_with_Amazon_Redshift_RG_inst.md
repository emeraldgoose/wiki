---
title: "Moonfrog가 Amazon Redshift RG 인스턴스로 분석을 확장하고 쿼리 비용을 낮춘 방법"
description: "Moonfrog Labs가 Redshift 분석 웨어하우스를 확장하고 Redshift 최적화 인스턴스로 쿼리 비용을 절감한 방법"
tags: [source, aws-big-data, data-engineering, aws, redshift, analytics, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances"
blog: aws-big-data
published_date: "2026-11-29"
---

# Moonfrog가 Amazon Redshift RG 인스턴스로 분석을 확장하고 쿼리 비용을 낮춘 방법

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances) · **게시일**: 2026-11-19

## 개요

Moonfrog Labs는 Amazon Redshift를 사용하여 모바일 게임 텔레메트리를 분석합니다. 각 세션, 구매, 플레이어 이탈이 게임 성능을 이해하기 위해 제품 및 분석 팀이 사용하는 이벤트를 생성합니다. 더 빠른 로딩과 쿼리가 이러한 팀이 더 신선한 데이터로 작업하는 데 도움이 됩니다.

Moonfrog는 Amazon Redshift Managed Storage(RMS)에 약 148TB와 약 4,000개의 웨어하우스 테이블을 갖춘 단일 프로덕션 분석 클러스터를 운영합니다. 약 1,000개의 외부 데이터 레이크 테이블도 쿼리합니다. 이 웨어하우스는 텔레메트리 수집, 매출 보고, 마케팅 어트리뷰션, 제품·데이터 사이언스·분석·지원 팀을 위한 셀프서비스 대시보드를 지원합니다.

## 성장 문제

워크로드 성장이 용량을 추월하고 있었습니다:

- 일일 SELECT 쿼리가 1월부터 7월까지 31% 증가했습니다.
- 최우선순위 쿼리의 평균 워크로드 관리(WLM) 큐 대기 시간이 5월 505밀리초에서 7월 940.7밀리초로 상승했습니다.
- 동시성 확장 사용량이 같은 기간 4,453초에서 8,516초로 거의 두 배가 되었습니다.

## AWS 스택

- **Amazon Redshift**: 분석 웨어하우스 및 통합 데이터 레이크 엔진.
- **Amazon S3**: 이벤트 파일, 로드 스테이징 데이터, 외부 데이터 레이크 테이블 저장.
- **AWS Glue Data Catalog**: 외부 스키마와 테이블의 메타데이터 저장.

## 마이그레이션 절차

이 글은 Redshift RG(Redshift 최적화 범용) 인스턴스로의 단계적 마이그레이션을 안내합니다:

- **2단계: 대상 구성 검증 및 탄력적 리사이즈 사용** — 대상 구성이 워크로드에 맞는지 확인한 후 리사이즈
- **3단계: 웨어하우스 및 데이터 레이크 접근 검증** — 이동 후 웨어하우스 테이블과 외부 레이크 테이블 모두 확인
- **4단계: 워크로드 관리 규칙 검토** — WLM 큐와 우선순위 규칙 조정
- **2단계(스테이지): 워크로드 성장에 따른 성능 유지** — 사용량이 계속 증가함에 따른 지속적인 튜닝

## 의의

- **비용에 미치는 인스턴스 선택의 영향**: RG 인스턴스가 성능을 유지하면서 쿼리 비용을 낮췄습니다
- **마이그레이션 전 측정**: 큐 대기 및 동시성 확장 메트릭이 변경을 정당화하고 결과를 검증했습니다
- **마이그레이션 도구로서의 탄력적 리사이즈**: 인플레이스 리사이징으로 병렬 클러스터 전환 회피
- **하나의 엔진에서 웨어하우스와 레이크**: 하나의 쿼리 표면에서 약 4,000개 웨어하우스 테이블과 약 1,000개 외부 레이크 테이블

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances](https://aws.amazon.com/blogs/big-data/how-moonfrog-scales-analytics-and-lowers-query-cost-with-amazon-redshift-rg-instances)