---
title: "9월 29일 장애 인시던트 보고서: 우리가 배운 것"
description: "배포 시스템의 상충하는 변경으로 촉발된 9월 29일 장애에 대한 Spotify의 인시던트 보고서"
tags: [source, spotify, reliability, incident-response, kubernetes, ko]
locale: ko
source_url: "https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt"
blog: spotify
published_date: "2026-11-29"
---

# 9월 29일 장애 인시던트 보고서: 우리가 배운 것

**원본**: [spotify](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt) · **게시일**: 2026-11-27

## 개요

9월 29일 Spotify는 사용자의 플랫폼 접근을 방해하는 장애를 겪었습니다. 이 장애는 배포 플랫폼에 대한 일련의 변경이 촉발했으며, 그 결과 생긴 충돌들이 결국 주 인증 시스템에 영향을 미쳤습니다. 이것은 플릿 전체에 연쇄 효과를 미쳐 해결에 긴 꼬리를 남겼습니다. Spotify는 이 교훈을 공유하여 책임을 지고 서비스를 개선합니다.

## 배포 시스템 맥락

Spotify의 배포 시스템은 두 가지 주요 유형의 워크로드를 배포합니다: 일반 Kubernetes Deployment와 Argo Rollout. 이러한 워크로드 유형은 유사하지만 정의 스키마가 약간 다릅니다. Spotify는 ArgoCD를 통해 이러한 워크로드를 하나의 테스트 환경과 여러 프로덕션 환경에 배포합니다.

## 무슨 일이 있었나

- 배포 시스템에 개별적으로 테스트되었지만 결합했을 때 충돌한 두 가지 변경이 롤아웃되었습니다. 첫 번째 변경은 테스트 환경의 구성 방식(예: 테스트에서 더 적은 인스턴스 실행, 다른 리소스 설정)에 영향을 미쳤습니다.
- 충돌: 한 롤아웃이 배포된 워크로드의 유형(Kubernetes Deployment에서 Argo Rollout으로)을 변경했고, 두 번째가 자동화된 diff에서 제외되는 구성 파라미터를 변경했습니다. 이들이 상호작용한 방식 때문에 영향을 받은 서비스의 구성 드리프트가 감지되지 않았습니다.
- 이것은 특정 조건에서만 발생했습니다: 영향을 받은 서비스는 Argo Rollout을 사용하면서도 테스트 환경을 가져야 했습니다. 영향을 받은 서비스 중에는 사람들을 로그인 상태로 유지하는 데 중요한 하나가 있었고 영향이 플릿 전체로 전파되었습니다.

## 의의

- **개별적으로 테스트된 변경이 결합에서 충돌할 수 있음**: 플랫폼 변경의 통합 테스트가 단위 수준 테스트만큼 중요
- **Diff 제외 로직은 안전에 중요**: 자동화된 diff가 무시하는 것을 변경하면 구성 드리프트를 숨길 수 있음
- **희귀 조건 조합도 여전히 물림**: Argo Rollout + 테스트 환경이 실패가 살던 좁은 교차점이었음
- **인증은 폭발 반경 배수기**: 인증 장애는 이에 의존하는 모든 서비스로 전파

## 출처

- **원본 기사**: [https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt)