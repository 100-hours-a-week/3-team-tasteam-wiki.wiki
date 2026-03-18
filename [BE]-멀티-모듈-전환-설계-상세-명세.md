# [BE] 멀티 모듈 전환 설계 상세 명세

`tasteam-be`를 `app-api` 단일 실행체에서 `app/common/domain` 기준 멀티 모듈 구조로 전환하기 위한 구현 기준 문서.
일반론이 아니라 현재 저장소와 현재 분리 상태를 기준으로 적는다.

## 관련 문서

- [멀티 모듈 아키택처]([BE]-멀티-모듈-아키택처)
- [멀티 모듈 아키텍처가 필요한 이유]([ADR]-멀티-모듈-아키텍처가-필요한-이유)
- [백엔드 전체 구조 인벤토리]([BE]-백엔드-전체-구조-인벤토리)

## 배경과 목표

현재 백엔드는 Gradle 멀티 프로젝트 형태였지만 실제 포함 모듈은 `app-api` 하나였다.
이 상태에서는 외부 API, 관리자 기능, 배치 스케줄러, 비동기 워커, 공통 설정, 외부 연동이 하나의 실행체에 계속 누적된다.

이번 전환의 목표는 아래 세 가지다.

- 실행체를 `API / Admin / Batch` 관점으로 나눌 준비를 한다.
- 도메인 규칙과 인프라 기술을 빌드 단위로 분리한다.
- 경계를 문서가 아니라 `Gradle + 검증 스크립트 + 테스트`로 관리한다.

## 현재 적용 범위

| 항목 | 상태 |
|---|---|
| 상위 모듈 그룹 | 적용 |
| `:app:api`, `:app:admin`, `:app:batch` 생성 | 적용 |
| `:domain:core`, `:domain:rdb` 생성 | 적용 |
| `:common:support`, `:common:web`, `:common:security`, `:common:infra` 생성 | 적용 |
| 단일 런타임 유지용 `app-api -> app-admin/app-batch` 조립 | 적용 |
| `AdminApplication`, `BatchApplication` 독립 부팅 | 미적용 |
| `app-api`에서 `app-admin`, `app-batch` 의존 제거 | 미적용 |
| 전체 테스트 스위트 정리 | 미적용 |

## 모듈 구조

### 모듈 트리

```mermaid
flowchart TB
  subgraph Apps["app 계층"]
    API[":app:api<br />ApiApplication"]
    ADM[":app:admin<br />admin controller / admin SPA"]
    BAT[":app:batch<br />scheduler / worker"]
  end

  subgraph Domain["domain 계층"]
    DCORE[":domain:core<br />entity / service / policy / repository contract"]
    DRDB[":domain:rdb<br />DatabaseConfig / QueryDslConfig / Flyway"]
  end

  subgraph Common["common 계층"]
    CSUP[":common:support<br />dto / exception / utils / validation / JwtProperties"]
    CWEB[":common:web<br />GlobalExceptionHandler / swagger / metrics / health"]
    CSEC[":common:security<br />jwt / oauth2 / filter"]
    CINF[":common:infra<br />redis / kafka / s3 / fcm / webpush / email"]
  end

  API --> ADM
  API --> BAT
  API --> DCORE
  API --> DRDB
  API --> CSUP
  API --> CWEB
  API --> CSEC
  API --> CINF

  ADM --> BAT
  ADM --> DCORE
  ADM --> DRDB
  ADM --> CWEB
  ADM --> CSEC
  ADM --> CINF

  BAT --> DCORE
  BAT --> DRDB
  BAT --> CWEB
  BAT --> CINF

  DRDB --> DCORE
  DRDB --> CSUP
  DCORE --> CSUP

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

  class API,ADM,BAT accent
  class DCORE,DRDB,CSUP,CWEB,CSEC,CINF primary
```

### 모듈 책임

| 모듈 | 현재 소유 범위 | 비고 |
|---|---|---|
| `:app:api` | `ApiApplication`, public/user controller, `domain.chat.ws`, `domain.chat.stream.ChatStreamSubscriber`, `RestaurantAnalysisFacade`, `ReviewCreatedAiAnalysisEventListener` | Phase 1 조립자 |
| `:app:admin` | `domain.admin.controller..`, `AdminNotificationController`, `UserActivityOutboxAdminController`, `MessageQueueTraceAdminController`, `WebMvcConfig`, `static/admin/**` | 아직 단독 부팅 아님 |
| `:app:batch` | `com.tasteam.batch..`, `NotificationOutboxScanner`, `FileCleanupScheduler`, `SearchMvRefreshScheduler`, `UserActivityDispatchScheduler`, `UserActivityReplayScheduler` | 아직 단독 부팅 아님 |
| `:domain:core` | 도메인 엔티티, 도메인 서비스, 정책, repository contract, chat stream publisher, admin DTO 일부 | controller 제외 |
| `:domain:rdb` | `DatabaseConfig`, `JpaAuditingConfig`, `QueryDslConfig`, `SpatialFunctionContributor`, Flyway 리소스 | DB 부트스트랩 |
| `:common:support` | 공통 DTO, 예외, 유틸, validation, `JwtProperties` | 가장 아래 기반 |
| `:common:web` | 전역 예외 처리, health, swagger, metrics, async/cache 설정 | 웹 공통 |
| `:common:security` | JWT/OAuth2/filter/provider | 실제 체인은 후속 분리 |
| `:common:infra` | Redis, Kafka, S3, FCM, WebPush, 메일, geocode, messaging adapter | 외부 연동 |

### 경계 규칙

- `:app:*` 는 조립자다.
- `:domain:core` 는 controller를 직접 소유하지 않는다.
- `:domain:rdb` 는 DB 설정과 migration만 가진다.
- `:common:*` 는 기반 성격만 가진다.
- `@Scheduled` 는 `app-batch` 기준으로 옮기고, `ChatStreamSubscriber`만 예외로 `app-api`에 남긴다.
- Phase 1에서는 `app-api`가 `app-admin`, `app-batch`를 함께 의존한다.

## 런타임 흐름

### 현재 상태

```mermaid
sequenceDiagram
  participant Client as "Client"
  participant Api as ":app:api"
  participant Admin as ":app:admin"
  participant Batch as ":app:batch"
  participant Core as ":domain:core"
  participant Rdb as ":domain:rdb"
  participant Infra as ":common:infra"

  Client->>Api: public / user API
  Api->>Core: use case 호출
  Core->>Rdb: JPA / QueryDSL / Flyway 기반 저장소 사용
  Core->>Infra: Redis / Kafka / S3 / FCM / 메일

  Client->>Api: admin API
  Api->>Admin: admin controller 조립
  Admin->>Core: admin use case 호출

  Batch->>Core: scheduler / worker 실행
  Core->>Rdb: 읽기 / 쓰기
  Core->>Infra: 외부 연동
```

### 목표 상태

```mermaid
flowchart LR
  API[":app:api<br />public / user / chat"]
  ADM[":app:admin<br />admin api / admin spa"]
  BAT[":app:batch<br />scheduler / worker"]
  CORE[":domain:core"]
  RDB[":domain:rdb"]
  WEB[":common:web"]
  SEC[":common:security"]
  INFRA[":common:infra"]
  SUP[":common:support"]

  API --> CORE
  API --> RDB
  API --> WEB
  API --> SEC
  API --> INFRA
  API --> SUP

  ADM --> CORE
  ADM --> RDB
  ADM --> WEB
  ADM --> SEC
  ADM --> INFRA
  ADM --> SUP

  BAT --> CORE
  BAT --> RDB
  BAT --> WEB
  BAT --> INFRA
  BAT --> SUP

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px

  class API,ADM,BAT accent
  class CORE,RDB,WEB,SEC,INFRA,SUP primary
```

## 설정 계약

### Gradle 계약

- `settings.gradle` 에서 `:app:api`, `:app:admin`, `:app:batch`, `:domain:core`, `:domain:rdb`, `:common:support`, `:common:web`, `:common:security`, `:common:infra`를 포함한다.
- `app-api/build.gradle` 은 Phase 1 조립용으로 `app-admin`, `app-batch`에 의존한다.
- 각 모듈은 `sourceSets.main` 으로 현재 소유 소스를 명시한다.

### 검증 계약

- 메인 소스 컴파일 검증
  - `./gradlew :app:api:compileJava :app:admin:compileJava :app:batch:compileJava :domain:core:compileJava :domain:rdb:compileJava :common:support:compileJava :common:web:compileJava :common:security:compileJava :common:infra:compileJava --continue`
- 모듈 소유권 검증
  - `./gradlew verifyModuleOwnership`
- JUnit 구조 검증 초안
  - `app-api/src/test/java/com/tasteam/architecture/ModuleOwnershipRulesTest.java`

### 현재 검증 결과

| 항목 | 결과 |
|---|---|
| 메인 소스 `compileJava` | 통과 |
| `verifyModuleOwnership` | 통과 |
| 전체 `test` 소스 컴파일 | 미통과 |

### 현재 열려 있는 항목

- `app-api` 전체 테스트 컴파일은 기존 테스트 불일치가 남아 있다.
- `app-admin`, `app-batch`는 아직 `Spring Boot` 실행 모듈로 독립 부팅하지 않는다.
- 보안 체인과 설정 파일도 Phase 2에서 다시 나눠야 한다.

## 전환 전략

### Phase 0. 구조 확정

- 상위 그룹 `app / domain / common` 확정
- 모듈 이름과 책임 고정
- `verifyModuleOwnership` 같은 구조 검증 추가

### Phase 1. 코드 소유권 분리

- `sourceSets` 기준으로 실제 소유 파일을 모듈로 분리
- admin controller와 batch scheduler를 `app-api`에서 빼고 조립 구조만 남김
- 메인 소스 컴파일과 ownership 검증 통과

### Phase 2. Admin 실행체 분리

- `AdminApplication` 추가
- admin 보안 체인 분리
- `app-api -> app-admin` 의존 제거
- `/admin/**`, `/api/v1/admin/**`를 `app-admin` 단독으로 처리

### Phase 3. Batch 실행체 분리

- `BatchApplication` 추가
- `@EnableScheduling` 을 `app-batch`로 한정
- `app-admin -> app-batch` 직접 의존 제거
- 배치 실행체를 worker 전용으로 전환

### Phase 4. CI와 테스트 정리

- 모듈별 선택 빌드
- ArchUnit 규칙 확대
- 기존 테스트 컴파일 불일치 정리

## 검토 체크리스트

- 새 코드가 어느 모듈 소유인지 `sourceSets`에 반영했는가
- 새 `@Scheduled` 가 `app-batch` 소유인지 확인했는가
- admin 전용 진입점이 `app-admin` 소유인지 확인했는가
- 공통 설정이 `common`에 과적재되지 않았는가
- 도메인 규칙이 `app-*` 구현 디테일을 직접 참조하지 않는가
- `verifyModuleOwnership` 결과를 같이 확인했는가
- 문서와 실제 build 파일이 다르면 문서를 즉시 갱신했는가

## 참고

- 현재 구현은 Phase 1 기준이다.
- 이 문서는 멀티 모듈 일반 설명이 아니라 `tasteam-be` 현재 브랜치 기준 전환 명세다.
