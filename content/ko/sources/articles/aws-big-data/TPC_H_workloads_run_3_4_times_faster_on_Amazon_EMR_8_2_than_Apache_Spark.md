---
title: "TPC-H 워크로드에서 Amazon EMR 8.2가 Apache Spark보다 3.4배 빠름"
description: "Amazon EMR 8.2.0이 TPC-H 워크로드에서 오픈소스 Apache Spark보다 3.4배 높은 성능과 5배 낮은 비용을 제공"
tags: [source, aws, big-data, emr, spark, 성능, 벤치마크, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/tpc-h-workloads-run-3-4-times-faster-on-amazon-emr-8-2-than-apache-spark"
blog: aws-big-data
published_date: "2026-12-24"
---

# TPC-H 워크로드에서 Amazon EMR 8.2가 Apache Spark보다 3.4배 빠름

**원본 출처**: [aws-big-data](https://aws.amazon.com/blogs/big-data/tpc-h-workloads-run-3-4-times-faster-on-amazon-emr-8-2-than-apache-spark) · **게시일**: 2026-12-15

## 개요

Amazon EMR 8.2.0은 Apache Spark 워크로드에 상당한 성능 개선과 비용 절감을 제공합니다. TPC-H 벤치마크에서 파생된 3TB 데이터셋을 기준으로 Amazon EMR 8.2.0은 오픈소스 Apache Spark 4.1.3 워크로드보다 3.4배 빠르게 실행되면서 비용은 5분의 1로 줄입니다. 또한 동일한 TPC-H 벤치마크에서 Amazon EMR 8.1.0보다 1.28배 더 높은 성능을 보입니다. 이러한 성능 향상은 Amazon EMR 8.2.0의 최신 AWS Apache Spark 런타임(emr-spark-8.2.0 릴리스 레이블)에서 비롯되며, 이는 Apache Spark 4.1.3을 포함하며 오픈소스 Apache Spark 4.1과 완전한 API 호환성을 가집니다. 이는 기존 Spark 4.1 애플리케이션이 코드 변경 없이 Amazon EMR 8.2.0에서 실행될 수 있음을 의미하며, 더 나은 성능과 비용 효율성을 위한 쉬운 업그레이드 경로가 됩니다.

## 주요 포인트

- **성능 개선**: Amazon EMR 8.2.0이 TPC-H 워크로드에서 오픈소스 Apache Spark 4.1.3보다 3.4배 빠름
- **비용 절감**: 오픈소스 Apache Spark 대비 5배 비용 절감 달성
- **버전 비교**: 동일한 TPC-H 벤치마크에서 Amazon EMR 8.1.0보다 1.28배 빠름
- **완전한 호환성**: 오픈소스 Apache Spark 4.1.3과 완전한 API 호환성
- **코드 변경 불필요**: 기존 Spark 4.1 애플리케이션이 수정 없이 실행
- **다중 배포 옵션**: Amazon EC2, Amazon EKS, Amazon EMR Serverless에서 사용 가능

## 기술적 세부사항

### 비용 구조 분석

비용 최적화는 여러 요인에서 비롯됩니다:

- **EC2 인스턴스 비용**: 인스턴스 수 × r8gd.4xlarge 시간당 비용($1.17568) × 작업 실행 시간
- **EBS 저장소 비용**: 인스턴스 수 × EBS per GB-hour 비용($0.000137) → 루트 볼륨 크기 × 실행 시간
- **EM 프리미엄**: 인스턴스 수 × r8gd.4xlarge EMR 시간당 비용($0.29392) × 실행 시간

### 성능 벤치마크 방법론

벤치마크는 데이터베이스 및 데이터 웨어하우징 시스템 표준 산업 벤치마크인 TPC-H에서 파생된 3TB 데이터셋을 사용했습니다. 테스트는 다음을 비교했습니다:

1. Amazon EMR 8.2.0 with Apache Spark 4.1.3
2. Open source Apache Spark 4.1.3
3. Amazon EMR 8.1.0 with Apache Spark 4.1.3

모든 테스트는 공정한 비교를 위해 동일한 워크로드와 구성을 사용했습니다.

### 배포 유연성

Amazon EMR 8.2.0의 최적화된 런타임은 여러 배포 모델에서 사용 가능합니다:

- **Amazon EMR on EC2**: 전통적인 클러스터 기반 배포
- **Amazon EMR on EKS**: 컨테이너 환경을 위한 Kubernetes 기반 배포
- **Amazon EMR Serverless**: 가변 워크로드를 위한 서버리스 배포

이 유연성은 조직이 특정 요구에 가장 적합한 배포 모델을 선택하면서도 성능 개선의 이점을 누릴 수 있게 합니다.

## 구현 가이드라인

Amazon EMR 8.2.0으로 업그레이드하려는 조직을 위한 가이드:

1. **평가**: 기존 Spark 4.1 애플리케이션을 EMR 8.2.0에서 테스트
2. **구성**: emr-spark-8.2.0 릴리스 레이블 사용
3. **검증**: 성능 개선을 확인하기 위해 워크로드 실행
4. **마이그레이션**: 이전 EMR 버전에서 워크로드 점진적 마이그레이션

전체 벤치마크 결과 및 상세 방법론은 원본 AWS Big Data 블로그 게시물에서 확인할 수 있습니다.