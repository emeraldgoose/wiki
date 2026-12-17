---
title: "Picnic이 Amazon MQ에 여러 OAuth 제공자를 구성한 방법"
description: "Picnic이 Amazon MQ for RabbitMQ 브로커 하나에서 Keycloak(운영자 SSO)과 AWS IAM/STS 웹 아이덴티티(EKS 워크로드)라는 두 OAuth 2.0 제공자를 동시에 신뢰하도록 구성한 방법. audience 기반 리소스 서버, 스코프-권한 매핑, 무중단 전환 절차를 정리한다."
tags: [source, aws, auth, oauth, iam, rabbitmq, kubernetes, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/how-picnic-configured-multiple-oauth-providers-for-amazon-mq/"
blog: aws
published_date: 2026-12-17
---

# Picnic이 Amazon MQ에 여러 OAuth 제공자를 구성한 방법

**원문**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/how-picnic-configured-multiple-oauth-providers-for-amazon-mq/) · **게시일**: 2026-08-27

## 개요

네덜란드 암스테르담의 식품 배달 기업 Picnic은 고객 앱부터 물류 플랫폼, 공급망, 수천 대의 전기 배송차량을 안내하는 라우팅 기술까지 모든 소프트웨어를 자체 개발한다. 이 시스템의 중심에는 RabbitMQ가 있다. 주문·물류·배달·재무 전반의 수백 개 마이크로서비스를 잇는 통신 골격이 바로 RabbitMQ이고, 피크 타임에는 초당 100만 건에 가까운 메시지를 처리한다. 이런 규모에서 가용성·확장성·복원력을 유지하기 위해 Picnic은 브로커를 직접 운영하는 대신 Amazon MQ 관리형 서비스로 이 워크로드를 떠받치기로 했다.

처리량보다 어려운 문제는 신원이었다. Picnic의 인증 전략은 사람과 서비스를 뚜렷이 구분한다. 운영자는 회사 SSO인 Keycloak으로 로그인하고, Amazon EKS 워크로드는 정적 자격 증명을 없애기 위해 AWS IAM 인증으로 갈아타는 중이다. 그 결과 하나의 RabbitMQ 브로커가 서로 다른 두 신원 제공자를 동시에 신뢰해야 하는 상황이 된다. Amazon MQ 공식 문서는 단일 제공자 OAuth 2.0 구성만 다루므로, 이 글은 같은 브로커 위에서 제공자를 여러 개 두는 구성으로 그 안내를 확장한다.

결과물은 일회성 설정이 아니라 패턴이다. Amazon MQ for RabbitMQ 브로커가 여러 OAuth 2.0 제공자의 토큰을 받아들이게 하고, 각 제공자의 스코프를 RabbitMQ 권한으로 매핑하며, 접속 중인 사용자를 끊지 않고 운영 중인 브로커에 그 변경을 적용하는 절차까지를 다룬다.

## 핵심 내용

- RabbitMQ의 OAuth 2.0 플러그인은 리소스 서버와 audience를 여러 개 지원하므로, 브로커 하나가 서로 다른 제공자가 발급한 토큰을 모두 검증할 수 있다. 어느 제공자를 적용할지는 브로커 단위가 아니라 토큰 단위로 결정된다.
- 판별 기준은 토큰의 `aud`(audience) 클레임이다. 들어온 토큰의 audience를 구성된 리소스 서버와 대조하고, 각 리소스 서버는 OAuth 2.0 제공자 하나에 묶여 있다. 즉 audience가 서명 키 검증에 쓸 키와 적용할 권한 규칙을 함께 결정한다.
- 예제 브로커에는 두 리소스 서버가 나란히 선다. 사람 운영자용 `rabbitmq-keycloak`(Keycloak SSO)과 기계 워크로드용 `rabbitmq-iam`이다. EKS 서비스는 `aws sts get-web-identity-token --audience "rabbitmq-iam"`으로 토큰을 얻으며(이 명령에는 AWS CLI 2.27 이상이 필요하다), 정적 자격 증명 없이 기계 경로가 완성된다.
- vhost·exchange·queue·topic에 대한 인증과 자원 권한은 각 제공자의 스코프 체계로 일원화된다. `scope_prefix`는 선택값이고 토큰이 기본 형식을 따르지 않을 때만 필요하다. 접두사가 어긋나면 토큰은 인증에 성공해도 브로커가 읽을 스코프가 없어 아무 권한도 얻지 못한다.
- 프로덕션에서는 `verify_aud`를 끄지 말아야 한다. 플러그인은 토큰 폐기(revocation) 검사를 하지 않으므로, audience 결합이 다른 서비스용 토큰이 브로커 접근 권한을 얻지 못하게 막는 핵심 통제 장치가 된다.
- 폐기 검사가 없다는 건 곧 토큰 수명이 유출 대응의 주 수단이라는 뜻이기도 하다. 짧은 수명의 접근 토큰을 발급하고, 클라이언트는 수명의 약 75% 지점에서 미리 갱신해 세션 도중 끊김을 피하도록 한다.

## 상세

브로커 설정은 OAuth 2.0과 내장 백엔드를 나란히 두는 것에서 출발한다(`auth_backends.1 = oauth2`, `auth_backends.2 = internal`). 이어서 `auth_oauth2.resource_servers` 아래에 제공자별 리소스 서버를 하나씩 선언한다. 각 항목에는 id, 서명 키 원본(JWKS), 스코프 매핑이 들어가고, Keycloak의 호스트명 검증 같은 제공자별 세부는 `auth_oauth2.oauth_providers` 아래에 둔다. 관리 UI는 OAuth를 켠 상태에서 로컬 관리용 기본 인증을 함께 남겨 둘 수 있다. 이 설정들은 Amazon MQ API로 적용하는 브로커 수준 설정이라 별도 코드 저장소가 필요 없으며, 글의 진행 방식도 브로커 구성을 갱신한 뒤 `rabbitmq-iam` audience로 STS 웹 아이덴티티 토큰을 요청해 AMQPS로 접속하는 것으로 기계 경로를 검증한다.

운영 관점에서 이 글은 다층 방어를 강조한다. 제공자의 서명 키를 교체할 때는 오래된 키를 철회하기 전에 새 키를 JWKS 엔드포인트에 먼저 게시해야 한다. 브로커는 키를 캐싱하므로 전환 구간에 두 키가 겹쳐 있어야 캐시가 새로워지는 동안 인증 실패가 생기지 않는다. 스코프는 최소 권한 원칙을 따른다. 포괄적인 `read:all`보다 `read:orders`처럼 좁은 스코프를 쓰면 한 제공자의 자격 증명이 유출됐을 때 피해 범위가 줄어든다. 인증 실패와 거부된 토큰은 CloudWatch의 브로커 접속 로그 그룹에 기록되고, `RabbitMQMemUsed`·`RabbitMQDiskFree`·`ConnectionCount` 알람이 분 단위 이상 징후를 잡아 주며, Prometheus 메트릭 엔드포인트의 `rabbitmq_auth_attempts_failed_total` 같은 지표는 노드 단위로 더 빠르게 OAuth 거부를 드러낸다. 보안 그룹으로 AMQPS와 관리 엔드포인트를 허용된 VPC·IP 범위로 제한하는 것도 필수인데, 한 번 발급된 토큰은 만료 전에 폐기할 수 없다는 점 때문에 여기서는 더욱 중요하다.

결론은 일반화된다. audience 기반 리소스 서버 덕분에 Picnic은 사람 인증(Keycloak)과 기계 인증(AWS IAM)을 브로커 하나 위에서 깔끔하게 분리했고, 브로커를 나눠 운영하는 부담 없이 서로 다른 신원 경계를 유지했다. 같은 패턴은 OAuth 2.0 제공자 조합이라면 어떤 것이든 적용할 수 있어, 메시징 인프라를 통합하면서도 신원 경계를 지키고 싶은 조직에 그대로 쓸 수 있다.

## 참고 자료

- 글: [How Picnic configured multiple OAuth providers for Amazon MQ](https://aws.amazon.com/blogs/big-data/how-picnic-configured-multiple-oauth-providers-for-amazon-mq/)
