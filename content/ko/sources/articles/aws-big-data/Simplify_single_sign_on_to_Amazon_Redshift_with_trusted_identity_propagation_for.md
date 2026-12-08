---
title: "IAM 페더레이션에 신뢰할 수 있는 ID 전파를 적용해 Amazon Redshift 싱글 사인온 단순화하기"
description: "AWS 기술 문서. Amazon Redshift에서 IAM 페더레이션 사용자가 공유 역할 사용자로 기록되던 문제를 신뢰할 수 있는 ID 전파(TIP)로 해결하고, 사용자별 데이터베이스 사용자 생성·그룹 기반 권한·감사 로그까지 한 번에 정리한 방법을 소개합니다."
tags: [source, aws-big-data, redshift, sso, iam, ko]
locale: ko
source_url: "https://aws.amazon.com/blogs/big-data/simplify-single-sign-on-to-amazon-redshift-with-trusted-identity-propagation-for-iam-federation"
blog: aws-big-data
published_date: 2026-12-09
---

# IAM 페더레이션에 신뢰할 수 있는 ID 전파를 적용해 Amazon Redshift 싱글 사인온 단순화하기

**원본**: [AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/simplify-single-sign-on-to-amazon-redshift-with-trusted-identity-propagation-for-iam-federation) · **게시일**: 2026-12-07

## 개요

많은 조직이 Okta, Microsoft Entra ID, Ping Identity 같은 SAML 2.0 또는 OIDC 기반 ID 공급자(IdP)로 직원들을 AWS에 페더레이션합니다. 이 사용자들이 IAM 역할을 거쳐 Amazon Redshift에 접속하면, Redshift는 접속 뒤에 있는 개인이 아니라 `IAMR:AnalystRole` 같은 공유 역할 사용자만 봅니다. 그 결과 어떤 분석가가 어떤 쿼리를 실행했는지 감사 로그에서 구분하기 어렵고, 역할을 함께 쓰는 모든 사용자가 그룹 소속과 무관하게 동일한 권한을 갖게 됩니다.

이 문제를 푸는 기능이 IAM 페더레이션용 신뢰할 수 있는 ID 전파(trusted identity propagation, TIP)입니다. IAM ID 공급자에서 한 번만 활성화하면, AWS STS가 각 사용자의 신원 정보(주체와 발급자)를 역할 세션에 붙여줍니다. Amazon Redshift는 이 정보로 개인을 그대로 데이터베이스에 로그인시키고, 그룹 기반 권한을 적용하며, CloudTrail과 연결 로그에 개인 단위 기록을 남깁니다. 사용자 입장의 로그인 방식, 즉 회사 IdP를 통한 SAML/OIDC 로그인은 그대로 유지됩니다.

## 핵심 내용

- **사용자별 사전 프로비저닝 없이 개인 식별이 가능합니다.** 첫 로그인 시 Redshift가 사용자의 주체(예: alice@example.com)를 이름으로 하는 데이터베이스 사용자를 자동 생성해, 역할 단위가 아닌 사람 단위 접근이 만들어집니다.
- **기존 방식은 세션 태그와 수동 매핑 부담이 있었습니다.** TIP 이전에는 IdP가 `PrincipalTag:RedshiftDbUser` 세션 태그를 보내도 이름이 `IAMR:` 접두사를 유지했고, 그룹-역할 매핑은 `RedshiftDbRoles` 태그로 직접 관리해야 했습니다. IAM Identity Center 연동을 선택하면 세부 권한은 좋아지지만 여러 단계와 담당자가 걸리는 설정이 필요했습니다.
- **페더레이션 모드를 선택할 수 있습니다.** 기본 모드는 기존처럼 IAM 역할 사용자로 동작을 유지하고, '사용자 및 그룹 페더레이션' 모드는 IdP 그룹을 같은 이름의 Redshift 역할에 자동 매핑합니다.
- **그룹 매핑과 감사 개선이 함께 이뤄집니다.** 페더레이션 모드에서 Redshift는 SCIM으로 프로비저닝된 IAM Identity Center 디렉터리 기록에서 그룹 소속을 읽고, 이름이 같은 Redshift 역할을 세션에 붙입니다. 연결 로그와 CloudTrail에는 개인과 역할이 함께 기록됩니다.

## 상세 내용

신원 정보는 Redshift 설정이 아니라 STS 세션의 속성으로 붙습니다. 사용자가 인증하면 IAM ID 공급자가 어설션을 검증하고, 이후 STS 호출이 역할을 수임할 때 `aws:OriginIdentity/Subject`와 `aws:OriginIdentity/Issuer`를 세션에 부착합니다. 이 값은 세션이 유지되는 동안 변경할 수 없습니다. 클라이언트는 프로비저닝된 클러스터에서는 `GetClusterCredentialsWithIAM`, Redshift Serverless에서는 `GetCredentials`로 임시 자격 증명을 받아 데이터베이스 세션을 시작합니다.

설정은 IAM 콘솔에서 이뤄집니다. 관리자가 Identity providers에서 회사가 쓰는 SAML 또는 OIDC 공급자를 열고, Identity propagation 탭에서 구성을 시작하면 템플릿이 필요한 값을 미리 채워 줍니다. 남은 작업은 IdP의 주체 매핑을 Redshift가 데이터베이스 사용자 이름으로 쓸 값과 일치시키는 것, 그리고 그룹 기반 모드가 필요하면 이를 활성화하는 것입니다. 주체는 대소문자까지 정확히 일치해야 하고 콜론을 포함할 수 없으며, 읽기 쉽고 변하지 않는 고유 값(일반적으로 이메일 주소)이 권장됩니다.

전제 조건은 클릭 경로보다 중요합니다. 클러스터와 워크그룹은 패치 207 이상이어야 하고, 그 이전 패치에서는 여전히 IAM 역할 사용자로 로그인됩니다. 해당 리전에서 기능을 사용할 수 있어야 하며, IdP는 IAM ID 공급자와 역할로 페더레이션되어 있어야 합니다. 클라이언트는 올바른 API로 임시 자격 증명을 요청해야 합니다. 프로비저닝 클러스터는 `GetClusterCredentialsWithIAM`, Serverless는 `GetCredentials`, 또는 드라이버의 SAML/OIDC 플러그인을 쓰면 되고, 쿼리 편집기 v2에서는 'IAM ID를 사용한 임시 자격 증명' 옵션을 고릅니다. 그룹 기반 접근을 쓰려면 각 사용자의 IAM Identity Center 사용자 이름이 IdP 주체와 정확히 일치해야 하고, 향상된 VPC 라우팅 환경에는 IAM Identity Center 인터페이스 VPC 엔드포인트가 필요합니다.

운영 관점에서 가장 큰 변화는 설정 소유권이 IAM 쪽으로 옮겨간 것입니다. Redshift 쪽에서 IAM Identity Center 애플리케이션이나 범위를 따로 관리하지 않아도 되어 클러스터별 관리 부담이 줄어듭니다. 다만 디렉터리 이름과 데이터베이스 사용자가 강하게 연결되므로, 사용자를 자주 온보딩·오프보딩하는 조직은 주체 값의 연속성을 계획해야 합니다. 주체가 바뀌면 데이터베이스 사용자 이름도 함께 바뀌기 때문입니다.
