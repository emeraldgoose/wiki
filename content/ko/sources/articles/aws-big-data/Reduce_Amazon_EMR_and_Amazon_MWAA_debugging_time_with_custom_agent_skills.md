---
title: "사용자 정의 에이전트 스킬로 Amazon EMR과 Amazon MWAA 디버깅 시간 줄이기"
description: "ZS Associates가 운영 지식을 AWS DevOps Agent용 SKILL.md 사용자 정의 스킬로 인코딩해 MWAA 사건 근본 원인 분석을 평균 2시간에서 몇 분으로 줄였다 — 패턴 추출, 결정 트리 작성, 읽기 전용 배포, 유도 실패로의 검증."
tags: [source, article, huggingface, aws, data-engineering, agents, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills"
blog: aws-big-data
published_date: 2026-12-07
---

# 사용자 정의 에이전트 스킬로 Amazon EMR과 Amazon MWAA 디버깅 시간 줄이기

**원문**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills)

## 개요

Amazon EMR 작업이 실패하거나 Amazon MWAA 위의 Apache Airflow DAG가 멈추면 당직 엔지니어는 익숙한 디버깅 과제를 마주한다. 수십 개의 CloudWatch 지표를 훑고, 실행기 로그를 파고, 근본 원인을 맞추어야 하는 것. 경험 많은 엔지니어에게도 수 시간의 수동 조사다. ZS Associates에서 엔지니어들은 MWAA 사건 근본 원인 분석이 평균 약 2시간 걸린다고 추정했다.

AWS DevOps Agent는 사건 조사를 자동화하는 생성 AI 서비스다 — 텔레메트리를 질의하고, 신호를 연관시키고, 근본 원인 가설을 자연어로 드러낸다. 기본값으로 일반 AWS 서비스는 이해하지만, 당신의 EMR 클러스터와 MWAA 환경 고유의 실패 패턴·지표 임계값·운영 런북은 모른다. 사용자 정의 스킬이 그 간극을 닫는다. 팀의 운영 지식이 구조화된 마크다운 파일(SKILL.md)로 인코딩되어 — 결정 트리, 조사 단계, 서비스별 임계값 — 관련 사건이 발화하면 에이전트가 그 지식을 쓴다. 스킬은 공개 Agent Skills 명세(AWS DevOps Agent는 실행 불가 부분집합인 마크다운·PDF·이미지·데이터 파일 지원)를 기반으로 이식·공유가 가능하다.

해법의 4단계. 운영 패턴 추출(과거 사건과 런북에서 상위 실패 범주 채굴), SKILL.md 작성(스킬 형식으로 결정 트리·단계별 절차 인코딩), AWS DevOps Agent 웹 앱에 배포(Agent Space에 업로드), 유도 실패로의 검증(알려진 실패를 의도적으로 트리거해 에이전트가 올바른 근본 원인에 도달함을 확인).

## 핵심 내용

- **기저.** ZS Associates의 MWAA 사건 근본 원인 분석이 평균 ~2시간. 수동 조사가 수십 지표와 실행기 로그 탐색을 요구.
- **DevOps Agent의 간극.** 일반 AWS 지식은 있지만 당신의 EMR/MWAA 실패 패턴·임계값·런북은 없다.
- **메커니즘.** SKILL.md 파일(Agent Skills 명세의 실행 불가 부분집합. 마크다운/PDF/이미지/데이터 파일)이 결정 트리·조사 단계·임계값을 나르고, 일치하는 사건 발화 시 에이전트가 사용.
- **4단계.** 패턴 추출 → SKILL.md 작성 → Agent Space 배포 → 유도 실패 검증.
- **조사 흐름.** CloudWatch 알람(EventBridge 경유)이나 엔지니어 질문 → 에이전트가 일치 스킬 선택 → 읽기 전용 역할로 지표·EMR/MWAA API·S3 로그 읽기 → 근본 원인·증거·순위 매긴 조치 반환.
- **결과.** ZS Associates의 사용자 정의 MWAA 스킬이 조사 시간을 ~2시간에서 몇 분으로 줄였다.

## 상세

### 패턴 추출이 진짜 작업

글의 첫 단계가 가장 중요한 것에 쓰인다. 스킬을 쓰기 전에 최근 10~20개 EMR 사건을 채굴하고 실패 범주별로 묶는 것. EMR의 범주들은 구체적 지표 서명으로 사상된다 — YARN 자원 고갈(PENDING에 갇힌 작업, YARNMemoryAvailablePercentage < 10%), 실행기 OOM(종료 코드 137/143, AppsFailed > 0), HDFS 용량(HDFSUtilization > 85%), Spot 중단(CoreNodesRunning 급락), 단계 실패(S3 LogUri의 단계 로그). 이것들을 결정 트리로 인코딩하는 것이 범용 에이전트를 도메인 조사자로 바꾸는 장치다. 스킬이 경험 많은 당직 엔지니어가 쓸 임계값과 질문 순서를 준다.

### 트리거 경로와 그 가드레일

조사는 CloudWatch 알람(예. YARNMemoryAvailablePercentage < 10을 3개 5분 주기, MRUnhealthyNodes > 0, 누락 데이터 위반 처리로 SchedulerHeartbeat, ImportErrors > 0)이 EventBridge를 통해 CreateBackPostTask를 호출하는 Lambda로 라우팅되거나(taskType INVESTIGATION, 우선순위 설정, clientToken을 알람 이름+상태 변경 시각에서 유도해 떨림 알람이 중복 조사를 열지 않게), 웹 앱의 엔지니어 질문에서 시작된다. IAM 설계가 최소 권한을 강제한다. 읽기 전용 Agent Space 역할이 스킬의 필요에 정확히 맞는 권한(CloudWatch GetMetricData/ListMetrics/DescribeAlarms, Logs 필터·질의, EMR describe/list 호출, 로그 버킷 S3 읽기, airflow:GetEnvironment)을 부여한다 — 글이 명시하는 원칙은 경계를 프롬프트에서 요청하지 않고 역할에서 강제하는 것이다.

### 유도 실패로의 검증

네 번째 단계가 신뢰의 루프를 닫는다. 알려진 실패를 의도적으로 트리거하고 생산에서 스킬을 신뢰하기 전에 에이전트의 올바른 근본 원인 도달 경로가 확인된다. ZS Associates의 측정 결과 — ~2시간에서 몇 분으로 — 가 전체 파이프라인의 사업 사례이고, 양 스킬의 2~3시간 구성 추정이 비용 쪽이다.

## 참고 자료

- 원문: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills)
