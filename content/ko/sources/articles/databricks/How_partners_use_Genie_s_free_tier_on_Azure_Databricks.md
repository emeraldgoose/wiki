---
title: "파트너가 Azure Databricks의 Genie 무료 제공액을 활용하는 방법"
description: "Azure Databricks의 모든 사용자는 매월 10달러의 무료 Genie 사용량을 받고, 2027년 1월 31일까지 Genie One·Genie Agents는 무료입니다. Genie 예산 통제(0달러 임계값, 사용자별 여유분, 그룹 한도, 알림 전용)로 비용 반대 논리를 도입 계획으로 바꾸는 파트너 관점을 정리합니다."
tags: [source, article, databricks, genie, partners, pricing, ko]
locale: ko
source_url: "https://www.databricks.com/blog/how-partners-use-genies-free-tier-azure-databricks"
blog: databricks
published_date: 2026-12-08
---

# 파트너가 Azure Databricks의 Genie 무료 제공액을 활용하는 방법

**원본**: [Databricks Blog](https://www.databricks.com/blog/how-partners-use-genies-free-tier-azure-databricks)

## 개요

Azure Databricks의 모든 사용자는 매월 10달러의 무료 Genie 사용량을 받습니다. 다른 AI 도구라면 과금되는 사용량이며, Genie는 고객이 쓸수록 저렴해지도록 설계됐습니다. Genie 온톨로지는 회사 전체가 이미 해둔 작업을 저장해 질문마다 다시 수행하지 않게 하고, 스마트 라우팅과 오픈 웨이트 모델은 답변 하나의 비용을 계속 낮춥니다.

AI를 고객에게 조언하는 파트너에게 익숙한 패턴이 있습니다. 고객이 Genie의 가능성을 경험하면 파일럿 팀이 아니라 모든 임직원 앞에 두고 싶어 합니다. 다음에 필요한 것은 비용 경계 안에서 확장하는 경로입니다. 소비 기반 AI 도구를 아예 차단하는 고객도 있고, 사용량이 늘 때 비용이 어떻게 되는지 걱정해 시범 도입 자체를 미루는 고객도 있습니다. Genie 예산 통제는 무료 제공액을 넘어서는 지출 여부를 관리자가 결정하게 하며, 파트너에게 비용 질문을 광범위한 도입의 근거로 바꿔줍니다.

## 핵심 내용

- 식별된 모든 사용자에게 매월 10달러의 무료 Genie 사용량이 매월 1일 초기화되며 지급됩니다. 2027년 1월 31일까지는 Genie One과 Genie Agents가 사용자에게 무료이므로 10달러 전액이 Genie Code에 쓰이고, 그 이후에는 세 경험에서 공유됩니다.
- 세 가지 경험이 세 청중에 대응하며 모두 Unity Catalog로 통제됩니다. Genie One은 모든 비즈니스 사용자에게 즉각적인 통제된 접근을 주는 AI 동료(가장 넓은 진입점 — 사용자별 설정 없이 조직 전체에 배포), Genie Agents는 데이터 팀이 신뢰할 데이터·메트릭·비즈니스 규칙을 구성하는 노코드 에이전트(파트너의 전달 작업이 이뤄지는 곳), Genie Code는 데이터 엔지니어링·ML·AI 워크플로를 수행하는 자율 에이전트(파트너 전달 가속)입니다.
- Genie는 시간이 지날수록 저렴해집니다. 온톨로지가 회사 전체 컨텍스트를 통제된 메모리에 보관해 답변을 원본 데이터에서 다시 계산하지 않고, 스마트 라우팅이 각 요청을 감당할 수 있는 저비용 모델로 보내며, 사용자가 많을수록 재사용되는 저장 컨텍스트가 늘어납니다.
- Genie 예산은 계정 콘솔에 있으며 무료 제공액 위의 종량제 사용량만 통제합니다(무료액은 제거 불가). 사용자당 0달러 임계값에 사용 차단을 설정하면 무료액 안에서만 씁니다(Genie Code는 소진 시 일시중지 후 매월 1일 재개). 30달러 임계값은 사용자당 여유분을 더하고, 공유 임계값은 기본 사용자 한도에 특정 사용자·그룹 예외를 조합하며, 알림 전용 임계값은 한도 설정 전 추이를 지켜봅니다.
- 고객에게 미리 알릴 세부 사항: 예산은 근실시간으로 지출을 추적하지만 추정치이므로 실제 지출이 임계값을 약간 넘거나 모자랄 수 있고 진행 중인 요청은 끝까지 실행됩니다. 즉 예산은 절대 상한이 아니라 지출 통제 도구입니다. SQL 웨어하우스 컴퓨트는 별도 과금되고, 서비스 프린시펄은 무료 제공액이 없어 자동화 사용량은 과금됩니다.

## 상세

- 권장 자세는 조달 사이클 대신 지출 통제로 시작하는 것입니다. 종량제 임계값을 0달러로 설정하고 무료 제공액 위에서 Genie를 널리 배포한 뒤, 실제 사용 방식을 학습하고 가치가 분명한 곳에만 예산을 추가합니다.
- Genie는 Unity Catalog 권한이 전 구간에 적용된 상태로 Microsoft Teams, Microsoft 365 Copilot, Copilot Cowork, Excel, Copilot Studio에서 동작합니다. 정식 출시된 Azure Databricks Genie 플러그인은 파트너가 고객의 Teams와 Microsoft 365 Copilot 환경에 한 단계로 들어오는 통로입니다. 일부 통합은 프리뷰이며 추가 설정이나 라이선스가 필요할 수 있습니다.
- Microsoft 365 Copilot에 Genie를 연결한다고 이중 과금되지 않습니다. Copilot은 Genie가 답할 수 있는 질문을 알아보고 Genie로 라우팅해 Copilot 측 비용을 피하고, Genie는 사용자당 라이선스 없이 소비 기반 과금이므로 두 벌의 사용자 라이선스도 없습니다.
- 시스템 통합사(SI)에게는: Genie는 모든 Microsoft 365 계정으로 들어가는 낮은 마찰의 통로입니다. 0달러 종량제 지출로 광범위한 배포를 열고, 그 주변에 서비스를 만듭니다(예산·페르소나 설계, Unity Catalog 거버넌스, Genie 셋업, 새 사용 사례 확장).
- ISV에게는: 제품이 Unity Catalog 데이터와 동작한다면, Genie가 그 통제된 데이터를 공동 고객의 Teams와 Copilot으로 가져와 기존 업무 워크플로에 AI를 연결할 수 있습니다.
