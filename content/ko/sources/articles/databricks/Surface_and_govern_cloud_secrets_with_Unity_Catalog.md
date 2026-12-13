---
title: "Unity Catalog로 클라우드 시크릿을 노출하고 거버넌스하기"
description: "Unity Catalog가 AWS Secrets Manager, Azure Key Vault, Google Cloud Secret Manager의 시크릿을 거버넌스한다. 시크릿별 권한, 런타임 읽기(사본 없음), 워크로드를 깨지 않는 로테이션, 감사 로그."
tags: [source, databricks, security, secrets-management, unity-catalog, governance, ko]
locale: ko
source_url: "https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog"
blog: databricks
published_date: 2026-12-14
---

# Unity Catalog로 클라우드 시크릿을 노출하고 거버넌스하기

**원문**: [databricks](https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog) · **게시일**: 2026-12-10

## 개요

대부분의 팀은 데이터베이스 비밀번호, API 키, 암호화 키 같은 시크릿을 클라우드 시크릿 매니저에 두며 값은 그곳에 머문다. 그러나 Databricks 안에서 그것을 쓰는 일은 복제를 의미했다. 시크릿은 워크스페이스 하나에 살며 시크릿별 접근 제어가 없었고, 로테이션마다 모든 사본을 갱신해야 했다. 오늘 Unity Catalog의 AWS Secrets Manager, Azure Key Vault, Google Cloud Secret Manager 지원이 정식 출시되었고 모델을 뒤집는다. 클라우드 시크릿 매니저가 단일 진실 공급원으로 남고, Unity Catalog가 데이터와 AI 자산을 거버넌스하듯 시크릿의 Databricks 내 사용을 거버넌스한다.

## 핵심 내용

- 단일 진실 공급원: 시크릿 값은 클라우드 매니저에 남고 Unity Catalog는 이름과 메타데이터만 저장한다. Databricks는 시크릿 참조로 런타임에 현재 값을 읽는다. 갱신할 사본이 없고 로테이션에 재배포도 없다.
- 참조 가능한 위치: 연결(Lakeflow Connect, Lakehouse Federation)의 비밀번호·토큰·클라이언트 시크릿, Unity Gateway 모델 공급자와 MCP, 외부 서비스 정책의 API 키, 마스킹 함수의 암호화 키·솔트.
- 거버넌스: Unity Catalog 스키마에 클라우드 시크릿 매니저를 켜고(Azure 스코프, AWS 태그, GCP 라벨로 필터링), READ SECRET 권한을 스키마별 또는 개별 시크릿별로 사용자·그룹·서비스 주체에게 부여한다. Unity Catalog 감사 로그가 누가 어느 시크릿을 읽었는지 기록하고 클라우드 공급자도 각 요청을 기록한다.
- 로테이션 안전성: 값이 런타임에 읽히므로 작업은 로테이션 중에도 계속된다. 로테이션 후 첫 읽기가 새 값을 돌려준다.
- 가용성: AWS, Azure, Google Cloud에서 추가 비용 없이 GA. 서버리스 노트북, 작업, Databricks Runtime 17.3 LTS 이상에서 동작.

## 상세

보안 아키텍처의 핵심 성질은 값의 분리다. 거버넌스(누가 어느 시크릿을 읽을 수 있는가)는 Unity Catalog에 살고, 시크릿 값 자체는 클라우드 금고를 떠나지 않는다. 이 분리가 구 워크스페이스 시크릿 스코프 모델을 아프게 만든 간극을 닫는다. 스코프는 워크스페이스 하나에 속했고 통째로만 부여할 수 있었기에, 팀은 값을 하드코딩하거나 워크스페이스별 사본을 유지하며 누가 무엇을 읽을 수 있는지에 대한 통합 시야가 없었다. 이제 시크릿은 메타스토어에 붙은 모든 워크스페이스에서 catalog.schema.secret_name으로 나타나고 권한이 함께 움직인다.

런타임 읽기가 운영상의 보수다. Databricks가 사용 시점마다 현재 값을 가져오므로 로테이션은 금고 쪽 작업이 된다. 로테이션 후 첫 읽기가 새 값을 돌려주고, 워크로드 변경도 재배포도 사본 갱신도 필요 없다. 회전된 자격 증명이 한 서비스는 깨뜨리고 다른 서비스는 낡은 사본을 계속 쓰게 만드는 전형적 드리프트 문제를 제거한다.

감사 이야기는 이층이다. Unity Catalog가 어느 주체가 어느 시크릿을 읽었는지 기록하고, 클라우드 공급자가 금고로의 각 요청을 독립적으로 기록한다. 컴플라이언스 팀에게 시크릿 접근이 워크스페이스 단위가 아니라 신원별·시크릿별로 검토 가능해진다는 뜻이며, 시크릿이 생산 데이터 접근을 관문으로 하는 환경에서 의미 있는 전환이다.

권장 자세가 FAQ에 명시되어 있다. 지원되는 곳에서는 Unity Catalog 시크릿을 써라. 워크스페이스 시크릿 스코프는 여전히 단일 워크스페이스에 속하고 부여 시점에 전부 아니면 전무다. 글의 Relias 인용, 즉 서버리스 노트북에서 Key Vault 시크릿 쓰기가 '전에는 고통이었고 이제는 자연스럽다'는 말이 플랫폼 팀의 실질적 변화를 요약한다.

## 참고 자료

- 원문: [databricks](https://www.databricks.com/blog/surface-and-govern-cloud-secrets-unity-catalog)
