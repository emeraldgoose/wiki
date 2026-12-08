---
title: "Spokeo가 Amazon EMR on EC2에서 실시간 Apache Spark 관측성을 구축한 방법"
description: "AWS 고객 사례 연구. Amazon EMR 7에서 빠진 Ganglia 대시보드를 대신해 Spark 내장 메트릭을 Prometheus로 흘려보내고 Amazon Managed Grafana에서 조회하는 파이프라인을 재구성한 과정을 다룹니다."
tags: [source, aws-big-data, emr, spark, observability, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/how-spokeo-built-real-time-apache-spark-observability-on-amazon-emr-on-ec2"
blog: aws-big-data
published_date: 2026-12-09
---

# Spokeo가 Amazon EMR on EC2에서 실시간 Apache Spark 관측성을 구축한 방법

**원본**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/how-spokeo-built-real-time-apache-spark-observability-on-amazon-emr-on-ec2) · **게시일**: 2026-12-08

## 개요

Spokeo는 120억 건이 넘는 공개 기록을 수집·정리해 3억 명이 넘는 사용자에 대한 인물 정보를 만드는 회사입니다. 이 규모의 데이터 파이프라인은 Amazon EMR on EC2 클러스터에서 상시 실행되는 작업과 수명이 짧은 작업을 함께 처리하기 때문에, 클러스터 상태를 빠르게 파악하는 능력이 운영의 핵심이 됩니다. 작업이 정상 진행 중인지, 아니면 지연되거나 실패했는지를 즉시 구분할 수 있어야 하며, 클러스터가 종료된 뒤에도 성능 이력을 남겨야 했습니다.

가장 직접적인 걸림돌은 EMR 7로의 업그레이드였습니다. Python 3.7의 지원 종료에 맞춰 EMR 7로 옮겨야 했지만, 그 버전에서는 기존에 클러스터 전반을 모니터링하던 Ganglia가 더 이상 제공되지 않습니다. 그 결과 드라이버와 실행기의 성능 지표를 사후에 분석할 수단이 사라졌고, Spark UI 자체도 로그 롤링 때문에 장기 실행 작업의 이력을 유지하지 못한다는 문제가 있었습니다. 이 글은 Spark에 내장된 메트릭 시스템을 Prometheus로 전달하고 Amazon Managed Grafana로 시각화하는 아키텍처로 그 공백을 메우는 방법을 설명합니다.

## 핵심 내용

- **애플리케이션 코드를 고치지 않고 Spark 내장 메트릭을 활용합니다.** 작업 코드에 계측 로직을 추가하는 대신, Spark의 카운터를 GraphiteSink를 통해 외부로 내보내는 방식입니다.
- **Graphite와 Prometheus 사이를 오픈소스 에이전트 Telegraf로 연결합니다.** 각 EMR 노드에서 구동되는 Telegraf 에이전트가 로컬 Graphite 수집기를 통해 스파크 메트릭을 스크레이프하고, 이를 Prometheus 원격 쓰기 엔드포인트로 전달합니다.
- **네 계층을 한 화면에서 봅니다.** Amazon Managed Grafana 대시보드는 운영체제, JVM, YARN, Spark 애플리케이션 계층의 메트릭을 나란히 보여줘, 사용 중인 애플리케이션 식별자(applicationId)만 알면 해당 작업의 전체 수명 주기를 추적할 수 있습니다.
- **클러스터가 사라진 뒤에도 기록이 남습니다.** 메트릭이 Prometheus에 저장되므로 클러스터가 종료된 뒤에도 이력을 조회할 수 있어, 기존에 Spark UI가 남기지 못했던 공백을 메웁니다.

## 상세 내용

이 구성의 출발점은 Spark 자체의 메트릭 수집기입니다. EMR 클러스터 구성에 `spark-metrics-properties` 분류를 추가하면, 드라이버와 실행기 모두 GraphiteSink를 통해 10초 간격으로 로컬 2003번 포트의 Graphite 리스너로 측정값을 내보냅니다. prefix를 `spark`로 두고 JVM 소스를 함께 지정해 드라이버와 실행기의 메모리·스레드 계측치도 함께 수집되도록 합니다.

이때 필요한 전제 조건은 몇 가지로 정리됩니다. Amazon EMR on EC2 클러스터와 Amazon Managed Grafana 워크스페이스가 준비되어야 하고, 클러스터 노드와 Grafana 워크스페이스 사이의 연결을 위해 VPC 서브넷 구성이 갖춰져 있어야 합니다. 부트스트랩 스크립트를 보관할 S3 버킷과 EMR 클러스터 생성 권한, Telegraf의 원격 쓰기 권한, 그리고 대시보드 작업을 위한 Grafana 관리 권한도 필요합니다. 에이전트는 EMR 노드 역할에 연결된 EC2 인스턴스 프로파일을 통해 필요한 리소스에 접근합니다.

설치와 운영 흐름은 다음과 같이 이어집니다. 각 노드에 설치할 `spark-install_prometheus.sh`와 `install-telegraf-bootstrap.sh` 부트스트랩 스크립트를 S3에 올린 뒤 클러스터 생성 시 부트스트랩 액션으로 등록합니다. 생성된 클러스터에서는 AMI 인스턴스와 텔레메트리 수집 경로가 동일한 방식으로 유지되며, 이후 Grafana 워크스페이스에 Prometheus 데이터 원본을 추가하고 SigV4 인증을 설정합니다. 대시보드는 EMR 클러스터 개요, 개별 인스턴스 상세, Spark 작업 메트릭, YARN 큐 메트릭 네 종류로 구성되는데, 작업 메트릭 대시보드에서는 `applicationId`로 필터링해 지연 원인을 좁힐 수 있습니다.

마지막으로 검증 절차를 자동화할 수 있습니다. 클러스터에 SSH로 접속해 Telegraf가 포트 9273에서 Spark의 Graphite 출력을 수신하는지 확인하고, Prometheus의 `/api/v1/targets` 엔드포인트에서 모든 수집 대상이 정상인지 조회한 뒤, 스핀 테스트용 작업을 제출해 실제 메트릭이 흐르는지 확인합니다. 이후 Prometheus에서 `spark_executor_memoryUsed_MB` 같은 지표를 조회하고, Grafana에서 동일한 계열의 지표가 시각화되는지를 대조하면 전체 파이프라인이 정상 동작하는지 확인할 수 있습니다.

이 설계의 실무적 장점은 모두 공개 도구 조합으로 구현할 수 있다는 점과, 기존 배치 파이프라인의 코드를 변경하지 않아도 된다는 점입니다. 에이전트 계층과 애플리케이션 계층이 분리되어 있어, 특정 노드의 장애나 수집기 버전 교체가 Spark 작업에 영향을 주지 않습니다.
