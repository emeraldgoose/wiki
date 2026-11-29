---
title: "Amazon EMR Serverless Flex 발표: 긴급하지 않은 Spark 작업을 할인된 가격으로 실행"
description: "Amazon EMR Serverless Flex가 긴급하지 않은 Spark 워크로드를 할인된 여분 용량에서 실행"
tags: [source, aws-big-data, data-engineering, aws, spark, emr, big-data, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount"
blog: aws-big-data
published_date: "2026-11-29"
---

# Amazon EMR Serverless Flex 발표: 긴급하지 않은 Spark 작업을 할인된 가격으로 실행

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount) · **게시일**: 2026-11-19

## 개요

Amazon EMR Serverless를 사용하면 클러스터를 프로비저닝하거나 관리하지 않고도 Apache Spark 애플리케이션을 실행할 수 있습니다. 작업을 제출하면 EMR Serverless가 컴퓨팅을 할당하고, 실행 중에 확장하며, 작업이 완료되면 해제합니다. 튜닝할 클러스터도 없고 지불할 유휴 용량도 없습니다. 출시 이후 고객들은 EMR Serverless를 사용하여 전용 엔지니어링 노력이 필요한 Spark 클러스터를 대체하며 프로덕션 ETL(추출, 변환, 적재) 파이프라인, 머신러닝(ML) 특성 엔지니어링, 대규모 데이터 변환을 실행해 왔습니다.

고객에게는 시간에 민감하지 않은 워크로드도 있습니다. EC2의 EMR 또는 EC2의 자체 관리 Spark 클러스터에서 팀은 Amazon Elastic Compute Cloud(Amazon EC2) 스팟 인스턴스를 사용하여 이러한 워크로드를 할인된 여분 컴퓨팅 용량에서 실행합니다. EMR Serverless Flex는 동일한 여분 용량 경제성을 서버리스 모델에 도입합니다: 긴급하지 않은 Spark 작업이 할인된 가격으로 실행되며 일부 지연 시간을 비용과 교환합니다.

## 오늘날 여분 용량에서 Spark 실행하기 (수동 방식)

Flex 이전에 팀은 스팟 기반 클러스터에 복원력을 수동으로 엔지니어링하여 할인된 Spark를 달성했습니다:

- **스팟 할당 전략(용량 최적화)이 있는 인스턴스 플릿**이 용량 요청을 인스턴스 유형과 가용 영역에 분산합니다.
- **우아한 폐기**는 스팟 인스턴스가 2분 종료 통지를 받을 때 Spark가 셔플 데이터를 마이그레이션하고 실행 중인 작업을 완료할 시간을 줍니다.
- **Spark 복원력 향상**(폐기 인식 작업 스케줄링, 폐기 중 노드 제외, 셔플 블록 추적)이 Spark가 페치 실패에 갇히지 않고 노드 손실에서 복구하도록 돕습니다.
- **인스턴스 플릿 다양화**: vCPU와 메모리 요구 사항을 충족하는 인스턴스 변형(m5, m5a, m5d, r5, r5a, r5d) 전반의 적절한 인스턴스 유형 조합을 선택합니다. 스팟 인스턴스 어드바이저를 사용하여 중단률이 낮은 유형을 대상으로 합니다.
- **다중 AZ 배치**: 여러 가용 영역을 대상으로 클러스터를 시작하여 전체 AWS 리전의 용량을 활용합니다.
- **YARN 노드 레이블을 통한 드라이버 보호**: YARN 노드 레이블을 구성하여 Spark 드라이버를 온디맨드 코어 노드에 고정하고 스팟 작업 노드에서 벗어나게 합니다. 드라이버가 스팟 인스턴스에 있고 해당 인스턴스가 회수되면 작업이 죽습니다.

## Flex가 Spark 플랫폼에 중요한 이유

EMR Serverless Flex는 위의 운영 엔지니어링을 관리형 서비스에 흡수합니다:

- **긴급하지 않은 작업의 할인 실행**: 야간 집계, 백필, 대규모 배치 변환은 가변 지연을 견딜 수 있고 더 적게 지불합니다
- **클러스터 엔지니어링 불필요**: 스팟 복원력 메커니즘(할당 전략, 우아한 폐기, 셔플 복구)이 서비스가 처리합니다
- **동일한 서버리스 인체공학**: 작업은 여전히 EMR Serverless에 제출됩니다. Flex는 워크플로우가 아닌 비용 프로필을 변경합니다

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount](https://aws.amazon.com/blogs/big-data/introducing-amazon-emr-serverless-flex-run-non-urgent-spark-jobs-at-a-discount)