---
title: "70개 산업을 아우르는 인터랙티브 Databricks 참조 아키텍처"
description: "70개 산업, 클라우드 리전, 내보내기 형식을 커버하는 인터랙티브 참조 아키텍처 보드"
tags: [source, databricks, data-engineering, architecture, lakehouse, ko]
locale: ko
source_url: "https://www.databricks.com/blog/interactive-databricks-reference-architectures-across-70-industries"
blog: databricks
published_date: "2026-11-29"
---

# 70개 산업을 아우르는 인터랙티브 Databricks 참조 아키텍처

**원본**: [databricks](https://www.databricks.com/blog/interactive-databricks-reference-architectures-across-70-industries) · **게시일**: 2026-11-20

## 개요

대부분의 Databricks 아키텍처 발표는 같은 슬라이드로 시작했습니다: 왼쪽에 수집, 가운데에 레이크하우스, 오른쪽에 BI와 AI. 슬라이드는 옳지만 은행의 핵심 은행 원장과 SWIFT 결제 메시지가 어디로 가는지는 지정하지 않습니다. 병원은 EHR(전자 건강 기록) 시스템의 HL7 메시지와 DICOM 의료 영상이 어떻게 되는지 알고 싶어합니다. 유틸리티 회사는 스마트 미터 판독값과 그리드에서 나오는 SCADA 데이터를 묻습니다. 그래서 사람들이 산업별로 슬라이드를 다시 그렸고, 사본들이 서로 어긋났습니다. 모든 제품 릴리스마다 낡았고, 개인 노트북에 존재했으며, 어떤 것이 최신인지 알 방법이 없었습니다.

인터랙티브 참조 아키텍처 보드가 이를 해결합니다: 70개 산업을 아우르는 산업별 아키텍처의 유지 관리되는 단일 소스입니다.

## 주요 기능

- **산업에서 시작**: 70개 산업 중 하나와 클라우드를 선택하면 보드가 그에 맞는 소스 시스템, 팀, 사용 사례, Databricks 제품을 보여줍니다.
- **리전에서 실행되는 것 확인**: 리전을 선택하면 그곳에서 사용 가능한 제품과 기능의 목록을 각각의 릴리스 단계와 함께, 그렇다고 밝히는 문서 링크와 함께 받습니다.
- **다음 회의에 가져가기**: 보드를 PowerPoint 또는 PDF 덱, 이미지 또는 편집 가능한 draw.io, Visio, Excalidraw 파일로 16개 언어 중 하나로 내보냅니다.

## 모든 보드의 두 가지 뷰

- **간소화 뷰**: 모두가 아는 고수준 슬라이드
- **상세 뷰**: 산업별 소스 시스템 수준의 구체 사항

## 리전에서 실행되는 것과 아직 프리뷰인 것 확인

각 제품의 릴리스 단계가 리전별로 표시되어 설계자가 배포하는 곳에서 무엇이 GA, 프리뷰, 또는 사용 불가능한지 알 수 있습니다.

## 의의

- **산업 구체 사항이 중요**: 은행, 의료, 유틸리티는 서로 다른 소스 시스템과 규제를 가짐
- **단일 진실 소스**: 개인 노트북에 흩어진 사본 없음
- **리전 인식 계획**: 리전별 릴리스 단계가 사용 불가능한 기능에 기반한 아키텍처 결정 방지
- **회의 준비된 내보내기**: 16개 언어와 편집 가능한 형식이 보드를 실제 업무에서 사용 가능하게 유지

## 출처

- **원본 기사**: [https://www.databricks.com/blog/interactive-databricks-reference-architectures-across-70-industries](https://www.databricks.com/blog/interactive-databricks-reference-architectures-across-70-industries)