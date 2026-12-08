---
title: "Microsoft의 Genie 새 소식: Copilot Cowork와 Chat, Microsoft Teams, Excel"
description: "Genie가 Microsoft 도구에 통제된 비즈니스 컨텍스트를 가져옵니다. Teams용 Databricks Genie 앱 정식 출시, Copilot Cowork·Chat을 Genie One에 연결하는 Azure Databricks Genie 플러그인, 출처 표시와 함께 일상 언어로 답하는 Excel 애드인, Genie Agents로 위임하는 Copilot Studio를 다룹니다."
tags: [source, article, databricks, genie, microsoft-teams, excel, copilot, ko]
locale: ko
source_url: "https://www.databricks.com/blog/whats-new-genie-microsoft-copilot-cowork-and-chat-microsoft-teams-and-excel"
blog: databricks
published_date: 2026-12-08
---

# Microsoft의 Genie 새 소식: Copilot Cowork와 Chat, Microsoft Teams, Excel

**원본**: [Databricks Blog](https://www.databricks.com/blog/whats-new-genie-microsoft-copilot-cowork-and-chat-microsoft-teams-and-excel)

## 개요

대부분의 AI 어시스턴트는 이메일, 파일, 일정을 읽을 수 있지만 어떤 매출 테이블이 인증됐는지, 재무가 순유지율을 어떻게 정의하는지는 알지 못합니다. 이 컨텍스트 격차는 들쭉날쭉한 결과, 낮은 도입률, 업무 사용자의 불신으로 이어집니다. Genie Ontology는 팀이 명시적으로 정의한 비즈니스 시맨틱(메트릭 뷰, 인증된 정의)과 일상 업무에서 학습한 컨텍스트를 결합해 이 문제를 해결하며, 답변이 비즈니스에 대한 완전한 이해 위에 놓이게 합니다. Genie Ontology는 이제 정식 출시(GA)됐습니다.

컨텍스트는 문제의 절반일 뿐입니다. 어시스턴트와 에이전트가 조직으로 퍼지면 데이터 접근, 지출, 도구 사용에 대한 통제도 필요합니다. Genie에서는 Unity Catalog가 사용자별 데이터 권한을 강제하고, Unity Gateway가 관리자에게 트레이스, MCP 정책, 예산 통제를 제공합니다. 이제 Genie는 팀이 이미 쓰는 Microsoft 도구 안에서 이 컨텍스트와 거버넌스를 모두 제공합니다. Azure Databricks Genie 플러그인이 Microsoft Copilot과 Copilot Cowork를 Genie One에 연결하고, Genie는 Microsoft Teams, Excel, Copilot Studio에서도 동작합니다.

## 핵심 내용

- Teams용 Genie 정식 출시: 사용자가 Genie에게 DM을 보내거나 채널·그룹 채팅에서 @Databricks Genie를 멘션하면, Genie는 조직의 통제된 비즈니스 컨텍스트에 기반한 답을 스레드에 남깁니다. 영업 관리자가 '이번 주 후속 조치가 없는 10만 달러 초과 오픈 리드'를 채널에 묻면 해당 리드, 최신 활동, 출처 링크를 질문이 나온 바로 그 자리에서 받습니다.
- Teams는 답변을 넘어 동작합니다. 정기 분석 예약(월요일 오전 9시마다 이 분석을 나에게 보내달라 — 결과는 DM으로), 파일을 첨부해 분석하고 PDF 같은 문서를 회신으로 수령, 스레드에 차트를 바로 공유할 수 있습니다.
- Copilot Cowork·Copilot Chat용 Azure Databricks Genie 플러그인은 Copilot이 스스로 답을 찾는 대신 Genie One에 작업을 위임하게 합니다. 예시 워크플로에서 고객 미팅 브리핑을 요청하면, Genie가 인증된 메트릭 정의로 사용량·지출·계정 추이를 끌어오고 Microsoft 365 커넥터로 최근 고객 이메일 스레드를 읽어 에스컬레이션을 짚어주며, Cowork가 이를 Word 브리핑, Excel 개요, 프레젠테이션으로 만듭니다. 모든 수치는 Genie에서 나옵니다.
- Excel 애드인의 Genie One: 일상 언어로 질문하면 출처 표시와 함께 답하고, Unity Catalog 메트릭 뷰·테이블 위에 필드를 끌어오는 순간 채워지는 라이브 피벗(새로고침 버튼 불필요)을 만들며, 예약 새로고침과 예산 가정 같은 확정 입력값의 Databricks 테이블 쓰기(Write-back)를 지원합니다.
- Copilot Studio에서는 Power Platform용 Azure Databricks 커넥터로 Genie Agents를 연결해, Copilot Studio 어시스턴트가 Azure Databricks 데이터 질문을 큐레이션된 데이터·지침·Unity Catalog 거버넌스로 답하는 Genie Agents에 위임할 수 있습니다.

## 상세

- 거버넌스 모델: Unity Gateway MCP 정책이 Genie가 사용할 수 있는 MCP 서버와 도구, 접근 가능한 사람, 사람의 승인이 필요한 작업을 결정하고, 트레이스는 Genie가 무엇을 했고 누가 물었는지 기록합니다. MCP 커넥터로 변경을 가하기 전에는 사용자 승인을 요청합니다.
- 보안 자세: 모든 질문은 질문한 사용자 자격으로 실행되므로 Genie는 Unity Catalog와 원본 권한상 그 사람이 볼 수 있는 데이터만 사용합니다. 질문은 Databricks 워크스페이스 내부에서 처리되며, Teams와 Databricks 사이 메시지를 중계하는 서비스는 질문·답변을 저장하지 않습니다. Private Link 워크스페이스는 컨텍스트 기반 인그레스 정책으로 지원됩니다.
- Teams에서는 데이터 전체를 살펴보는 Genie One이 기본이고, 대화나 채널을 특정 Genie Agent에 고정하면 Genie Agentic API를 통해 질문이 전달되어 그 에이전트의 큐레이션된 데이터·지침 범위 안에서 답합니다.
- 통합 범위: Genie는 Copilot Chat, Copilot Cowork, Teams, Excel, Copilot Studio, Power Platform, Microsoft Agent 365에서 동작하며, Microsoft Foundry의 Genie One은 양방향입니다. Foundry에서 만든 에이전트가 로그인 사용자 자격으로 Genie One을 쓸 수 있고, Foundry 모델도 Unity Gateway를 통해 Azure Databricks에서 사용 가능합니다. Work IQ와의 MCP 연결도 곧 제공되어 Microsoft 365 컨텍스트가 로그인 사용자의 Entra ID 신원 아래 들어옵니다.
- 시작 방법: 관리자가 Teams에 Databricks Genie 앱을 추가하고 응답 기본 공개 범위를 선택하면, 사용자는 첫 사용 시 Databricks에 로그인하고 워크스페이스를 고릅니다. Copilot Cowork의 플러그인은 켜기·연결·로그인 몇 번의 클릭이면 되고 OAuth 앱 등록이나 매니페스트 수정이 필요 없습니다.
