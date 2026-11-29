---
title: "AWS Glue 작업을 위한 자동 버전 업그레이드 발표"
description: "AWS Glue 자동 업그레이드가 작업을 분석하고 승인을 요청한 후 최신 Glue 버전으로 이동"
tags: [source, aws-big-data, data-engineering, aws, glue, spark, etl, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs"
blog: aws-big-data
published_date: "2026-11-29"
---

# AWS Glue 작업을 위한 자동 버전 업그레이드 발표

**원본**: [aws-big-data](https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs) · **게시일**: 2026-11-19

## 개요

많은 조직이 AWS Glue에서 Apache Spark 파이프라인을 실행하며, 새로운 AWS Glue 릴리스마다 또 한 번의 버전 업그레이드 라운드가 필요합니다. 새 버전은 더 나은 성능과 새 기능을 제공하지만 업그레이드에는 작업이 필요합니다. 각 작업마다 엔지니어는 Spark, Python, 라이브러리 전반의 호환성 깨짐 변경을 검토한 다음 새 버전에서 작업을 실행하고 동일한 결과를 생성하는지 확인합니다. 많은 작업이 변경이 필요 없다는 것이 밝혀지지만 팀은 작업을 한 후에야 알게 됩니다. 수백 개의 작업에서 업그레이드는 계속 돌아오는 프로젝트가 되어 많은 작업이 이전 버전에 머물게 됩니다.

AWS Glue가 이제 자동 버전 업그레이드(자동 업그레이드)를 제공합니다. 작업의 버전을 auto로 설정하면 AWS Glue가 작업을 분석하고 승인을 요청한 후 작업을 최신 버전으로 이동합니다.

## 요구 사항

- 자동 업그레이드에 대한 IAM 권한이 있는 사용자 또는 역할.
- 작업이 AWS Glue 2.0 이상의 Spark ETL 작업(glueetl)일 것.
- 작업의 MaxRetries 파라미터가 1 이상으로 설정되어 있고 작업 실행 대기열이 꺼져 있을 것.

## 두 가지 안내서

1. **AWS Glue 콘솔에서 자동 업그레이드 사용**: 작업에 대해 자동 업그레이드를 켜고 AWS Glue 콘솔에서 업그레이드를 승인합니다.
2. **AI 에이전트로 작업 플릿 업그레이드**: AI 에이전트를 사용하여 작업 플릿을 평가하고, 이메일 알림과 함께 자동 업그레이드를 켜고, 업그레이드를 승인하고, 결과를 확인합니다.

## AI 에이전트 워크플로우

플릿 규모 업그레이드를 위해 이 글은 에이전틱 접근법을 보여줍니다:

- **AI 에이전트 요구 사항**: 스킬과 MCP 서버를 지원하는 AI 에이전트(예: Kiro 또는 Claude Code)와 GitHub의 AWS Glue 샘플 저장소에 있는 managing-glue-jobs 스킬.
- **플릿 평가**: 에이전트가 어떤 작업이 자격이 있는지 평가합니다.
- **2단계: 자동 업그레이드 켜기 및 이메일 알림 설정**: 승인을 위한 알림과 함께 대규모로 업그레이드 구성.

## 의의

- **수고 없는 버전 최신성**: 수백 개의 작업이 버전 부채를 축적하지 않습니다
- **승인 게이트 자동화**: Glue가 분석하고 제안하며, 인간이 승인합니다
- **플릿 규모 운영**: AI 에이전트가 알림과 함께 이 패턴을 전체 작업 플릿으로 확장합니다
- **안전 장치**: MaxRetries ≥ 1, 대기열 끄기 같은 요구 사항이 업그레이드 실행이 재시도되고 관찰 가능하도록 보장합니다

## 출처

- **원본 기사**: [https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs](https://aws.amazon.com/blogs/big-data/introducing-automatic-version-upgrades-for-aws-glue-jobs)