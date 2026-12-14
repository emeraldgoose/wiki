---
title: "통신 AI의 유리천장을 깨다: AT&T가 Databricks 위에 Open Telco(OTel) 2.5를 만든 방법"
description: "AT&T가 자체 통신 파운데이션 모델 OTel 2.5를 학습하고 오픈소스로 공개했다. 4개 모델, 3조 토큰 이상 처리, Azure Databricks와 Unity Gateway로 데이터를 만들고 AWS 서버리스 AI Runtime GPU로 학습하며, Unity Catalog가 두 클라우드에 걸쳐 데이터·이미지·체크포인트를 통제했다."
tags: [source, databricks, telecom, foundation-models, unity-gateway, ai-governance, ko]
locale: ko
source_url: "https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks"
blog: databricks
published_date: 2026-12-15
---

# 통신 AI의 유리천장을 깨다: AT&T가 Databricks 위에 Open Telco(OTel) 2.5를 만든 방법

**원문**: [databricks](https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks) · **게시일**: 2026-12-14

## 개요

통신 사업자가 AI를 시험 단계에서 실제 운영으로 옮길 때 부딪히는 벽은 구조적이다. 첫째, 범용 모델은 통신을 말하지 못한다. 통신 지식은 3GPP, ETSI, ITU, GSMA, O-RAN, CAMARA, Mplify, TM Forum 같은 표준화 단체의 문서와, 망을 실제로 운영하는 노하우 양쪽에 흩어져 있는데, 어느 쪽도 프런티어 연구소가 접근할 수 있는 영역이 아니다. 둘째, 데이터와 AI가 떨어져 산다. 데이터는 플랫폼과 클라우드별 사일로에 갈라져 있고, 모델 제공사마다 엔드포인트와 키, 과금과 접근 규칙이 다르다. 도메인을 이해하지 못하는 모델은 그 도메인 위에서 행동하도록 신뢰할 수 없고, 플랫폼 경계를 넘어 잇는 에이전트는 보안과 거버넌스, 비용 통제가 가장 먼저 무너지는 지점이 된다.

AT&T의 해법은 Open Telco(OTel)다. 통신 전용 파운데이션 모델 계열을 직접 학습하고, 모델 가중치와 데이터셋, 벤치마크를 GSMA를 통해 오픈소스로 공개해 모든 사업자가 이미 통어 능력을 갖춘 모델에서 출발하게 만든다. 2.5 버전은 네 개의 핵심 모델을 추가했고, 운영 지식의 공백은 합성 데이터로 메웠다. 규모도 실감나는 수준이다. 여러 모델에 걸쳐 3조 토큰이 넘는 데이터를 처리했고, 그중 약 1조 토큰으로 학습했다. 엔지니어링 이야기는 발표의 두 번째 축이다. 데이터 생성과 전처리는 Azure Databricks에서, 학습은 AWS의 Databricks AI Runtime 서버리스 GPU에서 진행됐고, 그 사이에 재플랫포밍은 없었다. Unity Catalog가 두 클라우드 모두에서 데이터와 컨테이너 이미지, 체크포인트, 모든 모델 출력을 통제했다.

## 핵심 내용

- 오픈 도메인 모델이 기본 일꾼: 통신 특화 모델인 OTel이 대부분의 과제를 더 낮은 비용으로 처리하고, 어려운 사례만 Unity Gateway를 통한 통제된 프런티어 모델 접근으로 넘긴다. 접근 제어와 예산, 감사 로그는 한 벌로 운영된다.
- 학습 데이터 구성: telco-common-corpus와 표준 문서에서 만든 합성 질의응답, UTD 네트워크 트레이스와 NOC·도구 에이전트 대화(에이전트가 TM Forum, CAMARA, 3GPP API의 84개 도구와 실제 라우터 랩, 5G 코어를 직접 다룬 기록), 그리고 범용 역량 유지를 위한 일반 명령 수행·코딩·추론 데이터.
- 제어 평면의 처리량: Unity Gateway는 모델당 분당 입력 200만 토큰 초과, 출력 200만 토큰 수준을 지원하면서도 승인된 제공사만 통과시켰고, 모델별 사용량·지연·비용을 매일 보여 주었다.
- 클러스터 없는 학습: OTel의 300억 파라미터 언어모델을 서버리스 AI Runtime GPU에서 SFT와 강화학습으로 미세조정했다. GPU 8대 1대에서 시작해 네트워크로 연결된 2대 16 GPU 구성은 설정 파일의 숫자 하나 바꾸어 속도를 거의 두 배로 냈고, 미세조정과 강화학습 단계 사이에 트레이너를 살려 둔 것이 초기 테스트에서 각 단계를 약 5배 빠르게 만들었다.
- 하드웨어·소프트웨어 불가지론: OTel은 Azure, AWS, 온프레미스에서, AMD·NVIDIA·AWS·Intel·Apple·Tenstorrent 하드웨어에서 동작하며 학습용 소프트웨어 조합 27가지, 추론용 9가지를 지원한다. 이번 프로그램은 A100, MI300, Trainium 2, H100, MI355, H200을 클라우드와 온프레미스에 걸쳐 사용했다.

## 상세

이번 공개가 일반적인 기업 미세조정과 가장 다른 지점은 데이터 파이프라인이다. 통신 소스는 명세와 기술 문서, 코드, 구성과 스키마 자료, 요약, 근거가 있는 질의응답, RAG/RAFT 예제까지 포괄하며, 이동·코어 네트워크와 무선 접속, 네트워크 API, 서비스 아키텍처, 운영, SLA/QoS, 장애 처리를 다룬다. 운영 계층은 OTel 2.0 모델 카드가 빠졌다고 인정했던 부분이다. UTD 네트워크 트레이스 기반 질의응답과 Pleais의 NOC·도구 에이전트 대화에, Red Hat SDG Hub 파이프라인으로 생성한 라이브 MCP 워크플로가 더해졌다. 여기서 에이전트들은 TM Forum, CAMARA, 3GPP API의 84개 도구와 실제 라우터 랩, 5G 코어를 실제로 작동시켰다. RelationalAI는 TM Forum 명세를 Apache Ossie(구 Open Semantic Interchange)로 표현되는 온톨로지로 정리했고, 이 온톨로지로 TMF 명세 응용의 스키마에 맞는 사실적이고 상호 일관된 합성 데이터를 만들었다.

생성 단계에서 Foundation Model API는 Azure Databricks 위에서 오픈 웨이트 모델과 프런티어 모델을 하나의 인터페이스로 묶어 주었다. Nemotron Ultra와 Super, Muse Spark, MAI, OSS 120B, Gemma4 31B, Phi-4 등이 그 대상이고, AT&T가 이미 Microsoft Foundry에서 운영하던 모델도 함께 썼다. Unity Gateway가 제어 평면이었기 때문에 모델을 교체하는 일은 인프라 공사가 아니라 설정 변경이었고, 모델별 비용을 매일 확인할 수 있었던 것이 한 가지 모델 대신 여러 모델을 쓰는 선택을 실제로 가능하게 했다. Unity Catalog는 생성된 데이터셋과 학습 믹스처를 계보와 함께 등록해, 어떤 믹스처든 그것을 만든 모델과 프롬프트까지 거슬러 올라갈 수 있었다. Genie는 연구자들이 일상 언어로 데이터를 탐색하도록 돕는 AI 동료 역할을 했다.

학습도 같은 거버넌스 패턴을 따른다. OTel 팀은 자체 학습 코드와 컨테이너 이미지를 가져왔고 새 프레임워크를 배울 필요가 없었다. 연구자는 간단한 설정 파일에서 학습 설정을 바꾸고, 재구축 없이 새 학습 레시피 버전을 시도할 수 있었다. 첫 시험은 GPU 8대짜리 단일 머신에서 시작했고, 고속 네트워크로 연결된 두 머신으로 옮기는 것은 설정의 숫자 하나를 바꾸어 거의 두 배 속도의 16 GPU 잡이 되었다. 같은 경로로 64개 이상 GPU로도 확장할 수 있다. 미세조정 후에는 같은 환경에서 강화학습을 돌리며 단계 사이에 트레이너를 계속 띄워 두었다. 학습 실행에 필요한 모든 것은 한 곳에 통제된 채 모인다. 학습 데이터와 믹스처는 Unity Catalog 볼륨에, 컨테이너 이미지는 Artifact Registry에, 모든 체크포인트와 변환된 모델은 사설 네트워크를 통해 통제된 아티팩트로 기록되며, MLflow가 어떤 학습 코드 버전이 만들었는지까지 포함해 모든 미세조정과 강화학습 실행을 실시간으로 추적했다. 최종 체크포인트는 표준 공개 형식으로 변환되고 기반 모델과 비교 검증된다.

두 단계는 의도적으로 다른 클라우드에서 돌았다. 생성은 AT&T의 기존 워크스페이스인 Azure Databricks에서, 학습은 GPU 수요를 그때그때 확보할 수 있는 AWS에서 진행됐지만 그 사이에 재플랫포밍은 없었다. 같은 플랫폼과 거버넌스, 권한 모델이 양쪽에 적용됐고, 같은 체크포인트가 이후 후속 학습과 평가를 위해 온프레미스 GPU로도 이동한다. 앞으로의 계획도 이어진다. 데이터를 더 보강한 뒤 AT&T 사업부 전반에 Databricks Model Serving과 Unity Gateway로 서빙하고, 장기적으로는 사고를 심어 둔 합성 운영자 환경에서 OTel 에이전트가 티켓을 처리하고 장애를 추적하며 정답과 비교해 점수를 매기고, 그 결과를 다시 학습에 반영하는 것을 목표로 한다.

## 참고 자료

- 원문: [databricks](https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks)
