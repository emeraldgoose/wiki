---
title: "아마존 중앙 데이터 팀, RG로 Redshift 비용을 낮추고 SLA를 개선"
description: "아마존 BDT-Content 팀이 14개 운영 Redshift 클러스터(370개 이상 RA3 노드)를 Elastic Resize로 Graviton 기반 RG로 이전해 쿼리 변경 없이 — 노드 30% 감소로 변환 작업이 약 33% 빨라지고 Spectrum 스캔 요금이 사라지며 절감이 130만 달러에 도달했다."
tags: [source, article, huggingface, aws, data-engineering, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/amazons-central-data-team-lowers-redshift-costs-improves-slas-with-rg"
blog: aws-big-data
published_date: 2026-12-07
---

# 아마존 중앙 데이터 팀, RG로 Redshift 비용을 낮추고 SLA를 개선

**원문**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/amazons-central-data-team-lowers-redshift-costs-improves-slas-with-rg)

## 개요

아마존의 Business Data Technologies(BDT) Content 팀은 아마존에서 가장 큰 Redshift 배포 중 하나를 운영한다. 14개 운영 클러스터에 370개가 넘는 노드가 매일 수천 개의 변환·적재·추출 작업을 하류 팀들을 위해 실행한다. 2026년 8월에서 9월 사이 팀은 14개 운영 클러스터 전부를 RA3에서 새로운 Graviton 기반 RG 인스턴스로 업그레이드했다. RG가 RA3와 완전한 기능 동등성을 지녀 쿼리 변경이 필요 없었고, Elastic Resize를 사용해 모든 클러스터 엔드포인트가 동일하게 유지되었다.

측정된 성과. 30일 시험에서 노드가 30% 적은 RG 클러스터가 RA3의 같은 구성보다 대부분의 데이터 변환 작업을 약 33% 빠르게 실행했다. RG가 클러스터 자체 컴퓨트로 데이터 레이크 쿼리를 실행하므로 팀은 별도의 Redshift Spectrum 스캔 요금도 제거했다. 팀의 특정 구성과 사용 패턴 기준으로 절감은 Redshift 비용에서 130만 달러에 도달했다.

플릿 규모가 업그레이드의 중요성을 설명한다. 이전 이전에 데이터 웨어하우스는 14개 클러스터에 걸친 374개 ra3.16xlarge 노드 위에서 수천 개 테이블과 여러 페타바이트의 Redshift Managed Storage를 다루며, 의존성 인지 작업 스케줄링을 지닌 카탈로그화된 데이터 레이크를 통해 수천 명의 내부 소비자(QuickSight, SQL 워크벤치, 데이터 공휌과 Spectrum을 통한 타 팀 클러스터, Athena·EMR, SageMaker AI)에게 데이터를 공급했다.

## 핵심 내용

- **플릿.** 14개 운영 클러스터, 374개 ra3.16xlarge 노드, 수천 테이블, 여러 PB의 관리 저장소. QuickSight·데이터 공유·Spectrum·Athena/EMR·SageMaker를 통한 수천 소비자.
- **업그레이드.** 14개 클러스터 전부 RA3→RG, Elastic Resize로 — 완전 기능 동등성, 쿼리 변경 없음, 엔드포인트 불변.
- **파일럿 설계.** 동일 작업 부하의 두 운영 클러스터. 하나는 RG로, 하나는 RA3 유지. 50개 ra3.16xlarge → 35개 rg.12xlarge(노드·vCPU −30%). 30일, 354개 정기 변환 작업, 일 ~30,000 쿼리를 실행별 비교.
- **결과.** 노드 30% 감소로 대부분 변환 작업 ~33% 가속. Spectrum TB당 스캔 요금 제거(레이크 쿼리가 클러스터 컴퓨트로). 130만 달러 절감.
- **RG 이유.** 노드당 같은 48 vCPU를 약 30% 싸게(us-east-1: rg.12xlarge 시간당 ~$9.13 vs ra3.16xlarge ~$13.04). 별도 Spectrum 요금 없음.

## 상세

### 두 목표와 RG가 충족한 방식

팀의 구속이 선택의 틀을 만들었다. 늘어나는 작업 부하와 SLA가 노드와 비용 추가 없이 더 많은 성능 여유를 요구했고, 데이터 레이크 비용(RA3에서 Spectrum이 TB당 청구되어 노드 비용 위에 얹힘)은 예측 가능해야 했다. RG가 둘 다에 답했다. Graviton 노드가 노드당 더 나은 성능을 내고(파일럿이 노드 30% 감소로 +33% 작업 속도를 보였다), 외부 S3 쿼리를 클러스터 자체 컴퓨트로 실행해 가변 Spectrum 요금을 완전히 제거한다 — 레이크 쿼리 청구서를 노드 비용으로 전환하는 것이다.

### 증거 설계로서의 나란히 파일럿

벤치마크를 믿는 대신 팀이 운영 위의 통제 비교를 실행했다. 같은 데이터, 같은 쿼리, 같은 트래픽을 지닌 두 클러스터가 노드 유형만 다르다. 파일럿의 작업 부하 프로파일이 결과를 강건하게 만든다. 모든 문 유형(COPY, INSERT, UPDATE, DELETE, CTAS, UNLOAD, SELECT, VACUUM, ANALYZE)을 다루는 354개 개별 정기 작업, 약 1분에서 3시간 미만의 런타임, 데이터 공유와 Spectrum으로 레이크를 읽는 일 500개 이상 쿼리, 일일 6,000~7,000억 행 기록, 레이크에서 일 ~11 TB 읽기, 약 2,000 테이블에 걸친 ~2 PB. 이 믹스에서 노드 30% 감소의 +33% 가속은 벤치마크 인공물이 아니라 플릿 수준 발견이다.

### 업그레이드 기계학

커트오버는 Elastic Resize를 사용했고 클러스터 엔드포인트를 보존한다 — 하류 소비자가 재구성이 필요 없고, 완전한 RA3 기능 동등성 주장(Concurrency Scaling, 데이터 공유, 외부 스키마, 스냅샷, 암호화)이 파이프라인이 수집부터 보고까지 변경 불필요함을 의미했다. 글이 강조하는 운영 교훈. 일대일 노드 사상(ra3.16xlarge와 rg.12xlarge 모두 48 vCPU)이 이전의 용량 계획을 vCPU 세기 연습으로 만든다.

## 참고 자료

- 원문: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/amazons-central-data-team-lowers-redshift-costs-improves-slas-with-rg)
