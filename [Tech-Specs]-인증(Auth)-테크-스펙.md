| 항목 | 내용 |
|---|---|
| 문서 제목 | 인증(Auth) 테크 스펙 |
| 문서 목적 | 인증/인가 도메인 구현에 필요한 데이터·흐름·API·보안 정책을 문서만 보고 개발 가능한 수준으로 정리한다 |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.12 |
| 최종 수정일 | 2026.01.13 |
| 문서 버전 | v1.3 |

<br>

# 인증(Auth) - BE 테크스펙

<br>

---

# **배경 (Background)**

### 프로젝트 목표 (Objective)

세션 기반 인증의 확장/운영 복잡도를 줄이고, OAuth2 Authorization Code + JWT 기반 인증으로 **사용자 보안(토큰 탈취 대비/무효화/강제 로그아웃)** 과 **서비스 확장성(Stateless)** 을 확보한다.
- 확장성: 세션 스토어/스티키 세션/동기화 부담 없이 수평 확장 가능(AccessToken stateless).
- 보안/대응: “로그아웃/강제 만료/기기 분실” 요구를 RefreshToken 통제(회전/차단)로 충족.
- 공격면 축소: OAuth `code` 교환/검증을 백엔드로 집중시켜 프론트가 provider 토큰을 직접 다루지 않게 한다.

### 문제 정의 (Problem)

- 서버 세션 기반 인증은 수평 확장 시 세션 동기화 비용과 운영 복잡도를 증가시킨다.
- 단일 토큰 방식은 탈취 시 피해 범위가 크고, 강제 로그아웃/기기 분실 대응이 어렵다.
- OAuth2 로그인에서 프론트가 `code/provider` 토큰을 직접 다루면 공격면이 커진다.
- 토큰 기반 인증에서도 “로그아웃/강제 만료” 요구는 반드시 발생한다.

### 가설 (Hypothesis)

=> 인증을 백엔드 중심(OAuth code 교환/토큰 발급/검증)으로 통제하고 RefreshToken 회전+차단 정책을 적용하면, 확장성과 보안/운영 대응력이 개선된다.

<br>

---

# **목표가 아닌 것 (Non-goals)**

<!--
이 섹션에 무엇을 작성하나요?
- “이번에 하지 않는 것”을 기능/업무 단위로 명시합니다.

주의할 점
- “추후 논의”처럼 모호한 표현만 적지 말고, 제외 사유/경계(어디까지가 이번 범위인지)를 함께 씁니다.
-->

**이번 작업에서 다루지 않는 내용:**

| 항목 | 제외 사유/범위 |
|---|---|
| MFA(다단계 인증) 도입 | 1차 범위는 OAuth2+JWT 로그인/재발급 안정화에 집중하며, MFA는 후속 보안 단계에서 별도 설계한다. |
| SSO 확장 | 현재 단일 도메인 기준이며, 다중 서비스/프로바이더 통합은 추후 SSO 과제로 분리한다. |
| 권한(Role/Permission) 모델 전면 개편 | 현행 Role 기반을 유지하며, RBAC/ABAC 재설계는 인증 범위 밖으로 둔다. |
| 관측성 대시보드/알람 운영 체계 | 런타임 모니터링/알람은 운영 단계에서 별도 프로젝트로 정의한다. |

<br>

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

<!--
이 섹션에 무엇을 작성하나요?
- 인증 관련 정책/모델/데이터/흐름/API를 한 문서에서 “구현 가능한 수준”으로 고정합니다.
-->

## **인증 모델 개요**

- 사용자 식별 방식: OAuth2 Authorization Code + JWT(Access)
- 인증 주체: `member.id`
- 권한 모델: Role 기반 (`member.role`)
- 시간 표준: 서버 저장은 ISO TIMESTAMP(UTC), 외부 표시는 클라이언트 로컬 시간(국가/타임존)
- 아키텍처 요약
    - AccessToken: Stateless, `Authorization: Bearer {token}`
    - RefreshToken: 서버 통제(회전 + 블랙리스트 + 재사용 감지), HttpOnly Cookie로 전달
    - OAuth2 Authorization Request는 쿠키에 저장(단기 TTL, HMAC 서명) 후 콜백에서 복원
    - Spring Security Filter Chain에서 JWT 검증 후 `SecurityContext` 세팅

## **인증 필터/예외 설계 (JWT/OAuth2)**

- 필터 체인 배치
    - `FilterChainExceptionFilter`: 전역 필터 예외 캐치 → 공통 500 JSON 응답
    - `JwtAuthenticationFilter`: `Authorization: Bearer <access>` 검증 후 `SecurityContext` 설정 (유효하지 않으면 로그만 남기고 통과)
    - OAuth2 클라이언트 필터(스프링 내장): `/api/v1/auth/oauth/{provider}` 시작 → `/login/oauth2/code/{provider}` 콜백 처리
- 예외 처리
    - 401: `CustomAuthenticationEntryPoint` (JSON 에러)
    - 403: `CustomAccessDeniedHandler`
    - 필터 체인 예외: `FilterChainExceptionFilter`
- 범위
    - 일반 로그인(이메일/비밀번호) 필터는 현 단계 문서에서 의도적으로 제외

## **모듈 구성(구현 단서)**

- HTTP 레이어
    - Public API: OAuth 로그인 시작/콜백(스프링 시큐리티 내장 엔드포인트 `/oauth2/authorization/{provider}`, `/login/oauth2/code/{provider}`), 토큰 재발급(`/auth/refresh`), 로그아웃(`/auth/logout`)
- Application 레이어(유스케이스)
    - OAuth 로그인 완료: provider user info 조회 → 회원 upsert → 토큰 발급/저장 정책 수행
    - 토큰 재발급: RefreshToken 검증 → 재사용 감지 → 회전/차단 정책 적용 → AccessToken 발급
    - 로그아웃: RefreshToken 차단 + 회원별 최신 RT 삭제 + 쿠키 삭제
- Persistence 레이어
    - 회원 조회/생성: `member`, `member_oauth_account`
    - RefreshToken 차단 저장소: Redis 블랙리스트(해시 키, TTL) — 어댑터 패턴으로 DB 전환 가능
    - 회전/재사용 감지 저장소: Redis에 회원별 최신 RefreshToken 해시 저장(어댑터 패턴)
- External/Infra
    - OAuth Provider: code 교환/token/userinfo
    - Redis: 블랙리스트/최신 RT/세션성 데이터 저장소

### **모듈 의존성(요약)**
- `SecurityConfig` → `JwtSecurityConfig`(JWT 필터 등록), `OAuth2SecurityConfig`(OAuth2 클라이언트 설정) 호출
- `OAuth2SecurityConfig` → `OAuthLoginService`(사용자 조회/등록), `HttpCookieOAuth2AuthorizationRequestRepository`(인가 요청 쿠키 저장), `OAuthLoginSuccessHandler`/`OAuthLoginFailureHandler`
- `JwtSecurityConfig` → `JwtAuthenticationFilter`
- JWT 서비스 계층: `TokenRefreshService` ↔ `JwtTokenProvider`/`TokenBlacklistService`/`RefreshTokenStore` (Redis), `AuthController`에서 사용
- 공통 상수/설정: `SecurityConstants`(URL), `SecurityCookieProperties`(Secure/SameSite), `JwtProperties`(시크릿/만료)

### **의존성 개요**

```mermaid
flowchart LR
  FE["클라이언트<br/>Web/PWA"]
  API["Auth/Resource API<br/>Spring MVC + Security"]
  SEC_FILTER["Security Filter Chain<br/>JwtAuthenticationFilter + OAuth2 Filters"]
  CTRL["Protected Controllers<br/>(JWT 인증 필요)"]
  OAUTH_CLIENT["OAuth2 Client\n(Authorization Code)"]
  OAUTH_PROVIDER["OAuth Provider"]
  AUTH_APP["Auth Application<br/>Use Cases"]
  MEMBER_REPO["Member Repository<br/>RDB"]
  OAUTH_REPO["OAuthAccount Repository<br/>RDB"]
  RT_POLICY["RefreshToken Policy<br/>rotation/재사용 감지/블랙리스트"]
  RT_STORE["RefreshToken Store<br/>Redis (latest RT hash)"]
  RT_BLACK["RefreshToken Blacklist<br/>Redis (SHA256 + TTL)"]
  JWT_ISSUER["JWT Issuer/Verifier<br/>HS256 secret"]

  FE --> API
  API --> SEC_FILTER
  SEC_FILTER --> CTRL

  API --> OAUTH_CLIENT --> OAUTH_PROVIDER
  API --> AUTH_APP
  AUTH_APP --> MEMBER_REPO
  AUTH_APP --> OAUTH_REPO
  AUTH_APP --> RT_POLICY
  RT_POLICY --> RT_STORE
  RT_POLICY --> RT_BLACK
  SEC_FILTER --> JWT_ISSUER
```

### **OAuth2 Provider 확장성**
- Provider 추상화: `OAuthUserInfo` 인터페이스 + 팩토리(`OAuthUserInfoFactory`)로 구현. 현재 `google`, `github` 구현체 존재.
- 확장 방법: 새 provider 추가 시 팩토리 분기 + Provider별 `*UserInfo` 구현체 추가로 user-info 파싱만 확장하면 된다.
- 엔드포인트는 공통(`/oauth2/authorization/{provider}` / `/login/oauth2/code/{provider}`)을 재사용하므로 Swagger 문서만 추가하면 된다.

## **토큰/세션 정책**

### **Access Token**

- 포맷: JWT
- 만료: 10~30분(운영값 확정 필요)
- 전달: `Authorization` Header
- 검증: 서명/만료/issuer/audience(사용 시) 검증
- 블랙리스트: 정책에 따라 적용(선택)
    - 기본: 블랙리스트 미사용 — 짧은 TTL로 피해 최소화
    - 필요 시: `jti` 기반 블랙리스트(저장소는 Redis 등 후속)로 강제 만료 지원
- 클레임: `sub`, `role`, `iat`, `exp`, `jti`

### **Refresh Token**

- 포맷: JWT
- 만료: 14~30일(운영값 확정 필요)
- 전달: HttpOnly Cookie
- 쿠키: `refreshToken`
    - `HttpOnly`
    - `SameSite=Strict`
    - `Path=/api/v1/auth`
    - `Secure`: 운영 필수(환경별 적용)
- 서버 신뢰(통제)
    - 회전(Rotation): 재발급 시 기존 RT 블랙리스트 등록 + 신규 RT 발급/쿠키 재발급
    - 재사용 감지: 회원별 최신 RT 해시와 불일치 시 재사용 오류로 차단
    - 블랙리스트: 로그아웃/탈퇴/보안 이벤트 시 즉시 차단
- 저장
    - 블랙리스트/최신 RT 해시는 Redis에 저장(TTL은 토큰 만료 기준). 어댑터 패턴으로 DB 전환 가능.

### **로그아웃/세션 종료**

- 무효화 범위: `<단일 디바이스/전체 디바이스>` (정책 확정 필요)
- 처리: RefreshToken 블랙리스트 등록 + 클라이언트 쿠키 삭제

## **인증 핵심 Flow**

```mermaid
sequenceDiagram
  autonumber
  participant U as 사용자
  participant FE as 프론트 SPA
  participant BE as 백엔드 Auth API
  participant OP as OAuth Provider
  participant RS as 보호 API

  U->>FE: 소셜 로그인 클릭
  FE->>BE: GET /api/v1/auth/oauth/{provider} (redirect_uri optional)
  BE->>BE: oauth2_auth_request 쿠키 저장(TTL 180s)
  BE->>BE: 허용된 redirect_uri이면 redirect_uri 쿠키 저장(TTL 180s)
  BE-->>OP: 302 Provider authorize
  OP-->>BE: 302 /login/oauth2/code/{provider}?code=...
  BE->>BE: 쿠키 기반 auth request 복원 후 code 교환

  alt OAuth 로그인 성공
    BE->>BE: refreshToken 발급 및 Set-Cookie (HttpOnly, SameSite=Strict, Path=/api/v1/auth)
    BE->>BE: oauth2_auth_request/redirect_uri 쿠키 삭제
    BE-->>FE: 302 redirect_uri 또는 기본 /oauth/callback
    FE->>BE: POST /auth/refresh (refresh 쿠키 전송)
    BE->>BE: refresh 검증(유형/만료/블랙리스트/회원 활성)
    alt Refresh 유효
      BE-->>FE: 200 JSON {accessToken}
      FE->>RS: Authorization: Bearer accessToken
      RS->>RS: JwtAuthenticationFilter로 액세스 토큰 검증
      RS-->>FE: 보호 자원 응답
    else Refresh 무효/만료/블랙리스트
      BE-->>FE: 401 JSON (REFRESH_TOKEN_INVALID/EXPIRED)
    end
  else OAuth 로그인 실패
    BE-->>FE: 302 /login?error (실패 핸들러가 쿠키 삭제)
  end

  alt 보호 API 호출 시 Access 토큰 없음/만료/형식 오류
    FE->>RS: Bearer 누락/무효 상태로 호출
    RS->>RS: 필터가 인증 미설정
    RS-->>FE: 401 JSON (CustomAuthenticationEntryPoint)
  end
```

### **Flow 1: OAuth 로그인 시작**

- API: `GET /api/v1/auth/oauth/{provider}` (Spring Security OAuth2 authorizationEndpoint baseUri 커스텀)
- 처리(요약)
    1. 로그인 시작 요청 수신
    2. `oauth2_auth_request` 쿠키 저장(TTL 180s)
    3. 허용된 `redirect_uri`일 때만 `redirect_uri` 쿠키 저장(TTL 180s)
    4. provider 로그인 페이지로 302 리다이렉트
- 보안 포인트
    - `redirect_uri`는 허용 오리진(CORS allowlist)일 때만 저장하며 불일치 시 400
    - cookie: `oauth2_auth_request`, `redirect_uri`는 HttpOnly + SameSite=Lax + HMAC 서명
    - state/nonce는 Spring OAuth2 client 메커니즘에 의해 관리(설정/검증 방식은 구현에서 확정)
    - rate limit(비정상 요청 차단)

### **Flow 2: OAuth 콜백 처리(로그인 완료)**

- API: `GET /login/oauth2/code/{provider}` (Spring Security 기본 엔드포인트)
- 처리(단계)
    1. 쿠키 기반 auth request 복원
    2. authorization code → provider access token 교환(백엔드에서만)
    3. provider user info 조회
    4. `member` 조회/생성 + `member_oauth_account` upsert
    5. RefreshToken(JWT) 발급 및 Set-Cookie(`refreshToken`, HttpOnly, SameSite=Strict, Path=/api/v1/auth)
    6. 회원별 최신 RefreshToken을 저장소(Redis 어댑터)에 기록(회전/재사용 감지용)
    7. `oauth2_auth_request`, `redirect_uri` 쿠키 삭제
    8. 프론트로 리다이렉트(302)
- DB 변경
    - `member`, `member_oauth_account`
    - (정책에 따라) refresh 저장소/블랙리스트

### **Flow 3: 토큰 재발급(Refresh)**

- API: `POST /auth/refresh`
- 처리(단계)
    1. HttpOnly Cookie에서 `refreshToken` 추출
    2. refresh 토큰 유형/만료 검증
    3. 블랙리스트 조회(차단 여부 확인)
    4. 회원 상태 검증(`ACTIVE`만 허용)
    5. 재사용 감지: 회원별 최신 RT 해시와 비교(불일치 시 재사용 예외 + 차단)
    6. 회전 정책: 기존 RT 블랙리스트 등록 + 신규 RT 발급/저장(회원별 최신 RT 해시 저장)
    7. AccessToken 발급(응답 JSON) + 신규 RT 쿠키 재발급
- 실패/복구
    - 블랙리스트/만료/서명불일치: 401
    - 재사용 감지: 401(REFRESH_TOKEN_REUSED) + 블랙리스트 등록

### **Flow 4: 로그아웃**

- API: `POST /auth/logout`
- 처리(요약)
    1. RefreshToken 식별
    2. 블랙리스트 등록
    3. 회원별 최신 RT 저장소 삭제
    4. 쿠키 삭제
    5. 응답 반환
- 비고
    - AccessToken은 TTL 만료 전까지 자연 만료

## **데이터베이스 스키마 (ERD)**

- ERD 소스: [ERD/SQL](프로젝트 정의서/ERD/SQL.sql)

### 주요 테이블

#### `member`

- 목적: 사용자 계정/권한의 기준 엔티티
- 주요 컬럼: `id`, `email`, `status`, `role`, `last_login_at`, `deleted_at`
- 제약/인덱스
    - `status`/`role` 값은 코드와 동기화(ENUM 수준으로 관리)
- 비고
    - `status`: `ACTIVE`/`BLOCKED`/`WITHDRAWN`
    - `role`: `USER`/`ADMIN`

#### `member_oauth_account`

- 목적: OAuth provider 계정 매핑
- 주요 컬럼: `member_id`, `provider`, `provider_user_id`, `provider_user_email`
- 제약/인덱스
    - (권장) `UNIQUE(provider, provider_user_id)`로 중복 가입/로그인을 방지한다(현재 ERD에는 명시 제약이 없다).
- 비고
    - provider 예: `KAKAO`, `GOOGLE`

#### `refresh_token_blacklist`

- 목적: 무효화된 RefreshToken 차단(로그아웃/탈퇴/보안 이벤트)
- 주요 컬럼: `refresh_token`, `expires_at`, `created_at`
- 제약/인덱스
    - (권장) `INDEX(refresh_token)`(조회/삽입 빈번)
- 비고
    - 저장 값은 원문 토큰이 아니라 해시(예: SHA-256) 저장을 권장한다(“토큰/세션 정책” 참고).
    - `expires_at` 이후 N일 보관 후 정리(정책 확정 필요)

## **API 명세 (API Specifications)**

- **목차:**
    - `GET /api/v1/auth/oauth/{provider}`
    - `POST /auth/refresh`
    - `POST /auth/logout`
    - (내부) `GET /login/oauth2/code/{provider}`

<br>

---

### **[카카오 OAuth 인증 시작]**

**API 명세:** `GET /api/v1/auth/oauth/{provider}`  
**API 문서 링크:** [API 명세(섹션 1)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 비로그인

**요청**
- query `redirect_uri` (선택, API 명세에는 미기재)

**처리 로직**
1. `redirect_uri`가 있으면 allowlist 기준으로 검증한다(불일치 시 400).
2. OAuth2 Authorization Request 정보를 쿠키에 저장한다(TTL 180s).
3. (선택) `redirect_uri`도 쿠키에 저장한다(TTL 180s).
4. OAuth Provider authorize로 302 리다이렉트한다.

**트랜잭션 관리:** 없음  
**동시성/멱등성:** 동일 요청 반복은 허용(단, rate limit 적용)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `OAUTH_LOGIN_FAILED`(401), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

### **[카카오 OAuth 인증 완료]**

**API 명세:** `GET /login/oauth2/code/{provider}` (Spring Security 내부 엔드포인트)  
**API 문서 링크:** [API 명세(섹션 2)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 비로그인

**요청**
- body: provider `code`(API 명세에는 미기재)

**처리 로직**
1. 쿠키에서 OAuth2 Authorization Request를 복원한다(TTL 만료면 실패).
2. authorization code를 provider token endpoint로 교환한다(백엔드에서만 수행).
3. provider user info를 조회한다.
4. `member` 조회/생성하고 `member_oauth_account`를 upsert한다.
5. RefreshToken을 발급하고 Set-Cookie로 전달한다(보안 옵션은 “토큰/세션 정책”을 따른다).
6. `oauth2_auth_request`, `redirect_uri` 쿠키를 삭제한다.
7. 프론트 redirect(`redirect_uri` 또는 기본 경로)로 302 응답한다.

**트랜잭션 관리**
- `member` + `member_oauth_account` upsert는 DB 단일 트랜잭션으로 처리한다.
- 외부 연동(provider) 실패는 트랜잭션 시작 전/또는 예외로 전체 실패로 처리한다(부분 저장 방지).

**동시성/멱등성**
- 동일 `provider_user_id`로 동시 가입/로그인이 들어오면 `UNIQUE(provider, provider_user_id)`로 중복 생성을 방지한다(충돌 시 재조회).

**에러 코드(주요):** `INVALID_REQUEST`(400), `OAUTH_TOKEN_ISSUE_FAILED`(500), `OAUTH_USER_INFO_FETCH_FAILED`(500), `OAUTH_PROVIDER_ERROR`(502), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500). 실패 시 실패 핸들러가 인가 요청/redirect 쿠키를 삭제하고 `/login?error`로 리다이렉트한다.

### **[액세스 토큰 재발급]**

**API 명세:** `POST /api/v1/auth/token/refresh`  
**API 문서 링크:** [API 명세(섹션 3)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** RefreshToken 필요

**요청**
- Cookie `refreshToken`

**응답(요약)**
- 성공: 200 (`data.accessToken: string`, API 명세에는 `data: {}`로 미기재)

**처리 로직**
1. Cookie에서 `refreshToken`을 추출한다(없으면 401).
2. refresh 토큰을 검증한다(형식/서명/만료).
3. 블랙리스트에서 차단 여부를 확인한다(차단이면 401).
4. 토큰의 `sub`(= `member.id`)로 회원을 조회하고 `ACTIVE`만 허용한다.
5. (정책) 회전(Rotation)을 적용한다.
   - 성공 경로: 기존 RT를 즉시 차단 처리 + 신규 RT 발급(Set-Cookie)
   - 재사용 감지: 회전된 RT 재사용이면 401(`REFRESH_TOKEN_REUSED`) + 보안 이벤트 발행/전체 로그아웃(정책)
6. AccessToken을 발급하고 JSON으로 응답한다.

**트랜잭션 관리**
- 최소 보장: 블랙리스트 등록(insert)까지는 DB 단일 트랜잭션으로 처리한다.
- 회전 저장소가 DB/Redis 등으로 확정되면 “차단 + 신규 발급 기록”의 원자성 보장 방식(트랜잭션/락/스크립트)을 추가로 고정한다.

**동시성/멱등성**
- 동일 RT로 동시 refresh 요청이 오면 1개만 성공하고 나머지는 실패 처리한다(정책에 따라 `REFRESH_TOKEN_REUSED` 또는 `REFRESH_TOKEN_INVALID`).

**에러 코드(주요):** `INVALID_REQUEST`(400), `AUTHENTICATION_REQUIRED`(401), `UNAUTHORIZED`(401), `ACCESS_DENIED`(403), `REFRESH_TOKEN_INVALID`(401), `REFRESH_TOKEN_EXPIRED`(401), `REFRESH_TOKEN_REUSED`(401), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

### **[로그아웃]**

**API 명세:** `POST /api/v1/auth/logout`  
**API 문서 링크:** [API 명세(섹션 4)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** RefreshToken 필요(정책 확정)

**요청**
- Cookie `refreshToken`

**처리 로직**
1. Cookie에서 `refreshToken`을 추출한다(없으면 401 또는 204 멱등 처리; 정책 확정).
2. 블랙리스트에 등록한다(이미 등록되어 있어도 멱등하게 처리).
3. `refreshToken` 쿠키를 삭제한다.
4. 200 또는 204로 응답한다.

**트랜잭션 관리:** 블랙리스트 등록은 DB 단일 트랜잭션  
**동시성/멱등성:** 동일 RT로 중복 로그아웃 호출은 204(권장) 또는 200으로 멱등 처리  
**에러 코드(주요):** `INVALID_REQUEST`(400), `AUTHENTICATION_REQUIRED`(401), `UNAUTHORIZED`(401), `ACCESS_DENIED`(403), `REFRESH_TOKEN_INVALID`(401), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

### **[OAuth2 인증 시작(내부)]**

**API 명세:** `GET /oauth2/authorization/{provider}`  
**권한:** 비로그인  
**구현 상세:** Spring OAuth2 Client 엔드포인트(실제 공개/노출 방식은 라우팅 정책에 따름)

### **[OAuth2 콜백(내부)]**

**API 명세:** `GET /login/oauth2/code/{provider}`  
**권한:** 비로그인  
**구현 상세:** Spring OAuth2 Client 콜백 엔드포인트(실제 처리 흐름은 “핵심 흐름/Flow” 참고)

### **Webhook/Event 처리**

- 해당 없음

## **도메인 에러 코드(공통 정의)**

> API 섹션에서는 “이 API에서 쓰는 코드”만 나열하고, 의미/재시도/UX는 아래 정의를 따른다.

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패/redirect_uri 불일치 등 | no | `errors[]` 포함 |
| `UNAUTHORIZED` | 401 | 인증 실패(토큰 없음/만료/검증 실패) | no | 공통 |
| `AUTHENTICATION_REQUIRED` | 401 | 로그인 필요(토큰/쿠키 미제공) | no | API 명세에 존재 |
| `FORBIDDEN` | 403 | 권한 없음(예: ADMIN 전용) | no | 공통 |
| `ACCESS_DENIED` | 403 | 접근 권한 필요 | no | API 명세에 존재(403 표준 코드와 관계 정리 필요) |
| `TOO_MANY_REQUESTS` | 429 | 비정상적으로 많은 요청 | yes | API 명세에 존재 |
| `OAUTH_LOGIN_FAILED` | 401 | OAuth 로그인 실패 | no | API 명세에 존재 |
| `OAUTH_TOKEN_ISSUE_FAILED` | 500 | provider access token 발급 실패 | yes | API 명세에 존재 |
| `OAUTH_USER_INFO_FETCH_FAILED` | 500 | provider user info 조회 실패 | yes | API 명세에 존재 |
| `OAUTH_PROVIDER_ERROR` | 502 | provider 연동 실패(code 교환/userinfo) | yes | timeout/retry 정책 적용 |
| `REFRESH_TOKEN_INVALID` | 401 | refresh 토큰 위변조/형식 오류/차단 | no | 로그아웃 유도 |
| `REFRESH_TOKEN_EXPIRED` | 401 | refresh 만료 | no | 재로그인 유도 |
| `REFRESH_TOKEN_REUSED` | 401 | 회전된 refresh 재사용 감지 | no | 보안 이벤트/전체 로그아웃(정책) |
| `INTERNAL_SERVER_ERROR` | 500 | 예기치 못한 서버 오류 | yes | 관측/알람 |

## **기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, Spring Security(OAuth2 Client), JPA
- **Database:** RDB (프로젝트 표준)
- **Cache:** Redis(선택: refresh 차단/회전 저장소로 전환 가능)
- **Async/Queue:** Redis Streams(기본), 필요 시 Kafka
- **Infrastructure:** AWS(운영 기준)
- **외부 연동:** OAuth Provider(예: Kakao/Google)

<br>

---

# **이외 고려사항들 (Other Considerations)**

- [ ] **인가(Authorization)**
    - Role 정의(ERD): `USER`, `ADMIN` (`ADMIN`은 운영 관리자)
    - 인증 도메인의 책임: 토큰 유효성 검증 및 `sub/role` 제공
    - 책임이 아닌 것: 그룹 소유자/서브그룹 관리자 등 도메인별 권한 판단은 각 도메인에서 수행
- [ ] **보안 체크리스트(구현 기준)**
    - HTTPS 강제(운영): 적용
    - CSRF
        - `refreshToken`이 Cookie이므로 refresh endpoint의 CSRF 방어 방식을 고정해야 한다(정책 확정 필요)
        - 쿠키 정책(초안)
            - `oauth2_auth_request`, `redirect_uri`: HttpOnly + SameSite=Lax + TTL 180s
            - `refreshToken`: HttpOnly + SameSite=Strict + Path=/api/v1/auth + Secure(운영 필수)
    - 시크릿 관리
        - OAuth client secret/JWT signing key는 리포지토리 저장 금지(Secret Manager 사용)
        - signing key 교체(회전) 시 “기발급 토큰 검증” 전략 포함(키 버전/키셋 등)
    - 민감정보 로깅 금지
        - token/cookie/authorization 헤더는 로그 마스킹(원문 저장 금지)
    - 공격 대응
        - refresh 재사용 감지 시 대응 정책 확정(전체 폐기/계정 보호)
        - rate limit(특히 authorize/callback/refresh)
- [ ] **성능/확장성**
    - 보호 API는 DB 조회 없이 AccessToken 검증만 수행(Stateless).
    - refresh 요청만 저장소 접근(블랙리스트/회전).
    - 블랙리스트 저장소는 MVP RDB, 이후 Redis 전환 가능(무중단 전환 절차 필요).
- [ ] **관측성**
    - 주요 키: `sub`, `provider`, `oauth_error_code`, `request_id/trace_id`
    - 범위: 본 문서(MVP)는 “보안/확장성” 구현이 목적이며, 아래 항목은 **추후 운영 단계에서 필요한 관측성 가이드(선택)** 이다.
    - 대시보드(추후 권장)
        - `POST /api/v1/auth/token/refresh`: 요청수/5xx 비율, 401 비율(원인 코드별 `REFRESH_TOKEN_*`), p95/p99 지연
        - 보호 API: `Authorization` 헤더 존재 요청 중 401 비율
        - OAuth 콜백: `OAUTH_*` 에러 코드 분포, `OAUTH_PROVIDER_ERROR` 비율
        - 429 발생량(authorize/callback/refresh)
    - 알람(추후 권장)
        - refresh 5xx 비율 급증
        - 보호 API “auth-present 401” 급증
        - `OAUTH_PROVIDER_ERROR` 급증
- [ ] **장애 시나리오**
    - DB 장애: refresh 불가 → 재로그인 유도
    - provider 장애: 로그인 재시도 유도
- [ ] **결정 기록(Decision Log)**
    - `DEC-01` Stateless 인증 채택: 세션 미사용, AccessToken은 짧은 TTL로만 보호
    - `DEC-02` RefreshToken은 서버 통제: 회전 + 블랙리스트 전략 채택
    - `DEC-03` RefreshToken 전달: HttpOnly Cookie 채택(PWA 고려)

## **리스크 및 대응 (Risks & Mitigations)**

- **RefreshToken 저장 정책 미확정(회전/재사용 감지)**: 현재 ERD는 `refresh_token_blacklist`만 존재하여 “회전 상태”를 표현할 수 없다
  - 대응: 최소 정책(회전 미사용 + 블랙리스트만) vs 저장소 확장(별도 테이블/Redis) 중 하나를 Open Questions에서 확정한다.
- **CSRF 방어 방식 미확정(Refresh Endpoint)**: SameSite만으로 충분한지/추가 토큰이 필요한지에 따라 클라이언트 계약이 달라진다
  - 대응: SameSite=Strict + Origin 검증 + (필요 시) double-submit CSRF 토큰 중 하나로 고정한다.
- **OAuth Provider 장애 전파**: 로그인 성공률이 외부 장애에 직접 영향을 받는다
  - 대응: timeout/retry/backoff 정책 + 에러 코드 표준화(`OAUTH_PROVIDER_ERROR`) + 알람 + 운영 수동 대응 가이드(필요 시)를 정의한다.

<br>

---

# **함께 논의하고 싶은 내용 (Open Questions)**

1. **[RefreshToken 저장소/회전 모델]**
   - ERD에는 `refresh_token_blacklist(refresh_token)`만 존재한다.
   - 회전/재사용 감지를 위해 별도 저장 테이블(예: `auth_refresh_token`) 추가 또는 Redis 전환 여부를 결정해야 한다.
   - RefreshToken 포맷(opaque vs JWT)과 “원문 저장 금지(해시 저장)” 기준을 함께 확정한다. ([관련자: @TBD])
2. **[CSRF 방어 방식(Refresh Endpoint)]**
   - Cookie 기반 refresh 호출의 CSRF 방어 방식을 확정해야 한다(SameSite=Strict만으로 충분한지, Origin 검증, CSRF 토큰 필요 여부). ([관련자: @TBD])
3. **[PWA 환경 쿠키 정책]**
   - SameSite/Domain/Path 정책이 PWA/인앱 브라우저에서 문제 없는지 최종 결정이 필요하다. ([관련자: @TBD])
4. **[PKCE 도입 여부]**
   - provider/클라이언트 환경에 따라 PKCE 적용 필요 여부를 결정한다. ([관련자: @TBD])
5. **[다중 디바이스 RefreshToken 전략]**
   - deviceId 도입 여부, 단일/다중 RT 정책, 로그아웃 범위(단일/전체) 확정이 필요하다. ([관련자: @TBD])
6. **[AccessToken 전달 계약]**
   - OAuth 콜백에서 AccessToken을 직접 전달할지, refresh로만 발급받게 할지 계약을 확정한다. ([관련자: @TBD])
7. **[API 스펙-테크스펙 불일치 정리]**
   - `/api/v1/auth/oauth/kakao/authorize`의 `redirect_uri` 지원 여부(현재 API 명세 미기재)
   - `/api/v1/auth/oauth/kakao/callback`의 `code` 전달 방식(body/query)(현재 API 명세 미기재)
   - `/api/v1/auth/token/refresh` 응답 계약(`data.accessToken` vs `data: {}`)(현재 API 명세 불명확) ([관련자: @TBD])
8. **[에러 코드 표준화]**
   - `FORBIDDEN` vs `ACCESS_DENIED`(403), OAuth 관련 code(`OAUTH_PROVIDER_ERROR` vs `OAUTH_*_FAILED`)를 문서/코드/API 명세에서 1개 체계로 고정한다. ([관련자: @TBD])

<br>

---

# **용어 정의 (Glossary)**

- **도메인 상태 (Domain Status):**
    - `ACTIVE`: 정상 사용자
    - `BLOCKED`: 차단 사용자
    - `WITHDRAWN`: 탈퇴 사용자
- **Role:**
    - `USER`: 일반 사용자
    - `ADMIN`: 관리자
- **Access Token:** 보호 API 호출 시 `Authorization: Bearer`로 전달되는 JWT
- **Refresh Token:** AccessToken 재발급을 위해 사용하는 장기 토큰(서버 통제, HttpOnly Cookie 전달)
- **Rotation(회전):** refresh 재발급 시 기존 RT를 폐기하고 신규 RT를 발급하는 정책
- **Blacklist:** 무효화된 토큰을 조회로 차단하기 위한 저장소/정책
- **PKCE:** Authorization Code 흐름에서 코드 탈취 공격을 완화하기 위한 확장(도입 여부 Open)

<br>


---

# 관련 자료

- [ERD/SQL](프로젝트 정의서/ERD/SQL.sql)
- [API 명세(검토/수정본)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)
- [인증 테크 요구사항](도메인 설계서/required/인증 테크 요구사항.md)
- [인증 테크 요구사항(상세)](도메인 설계서/required/인증 테크 요구사항_상세.md)
- [확정된 기술/운영 전제](<백엔드 기술 의사결정 기록 /백엔드_기술_결정_요약(확정사항).md>)

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.12 | Devon(우승화) - Backend | 인증 테크 스펙 문서 템플릿 양식으로 마이그레이션 | - |
| v1.1 | 2026.01.13 | Devon(우승화) - Backend | 배경 섹션 헤더화, 시간 표준 확정사항 반영, 의존성 그래프/공통 에러 정의/리스크 섹션 추가, Open Questions 번호화 | - |
| v1.2 | 2026.01.13 | Devon(우승화) - Backend | API별 요청/응답/에러 코드 보강, API 명세 불일치 항목을 Open Questions로 명시, 에러 코드 카탈로그에 API 명세 코드 반영 | - |
| v1.3 | 2026.01.14 | Devon(우승화) - Backend | OAuth 시작 경로 커스텀(`/api/v1/auth/oauth/{provider}`), OAuth 쿠키 HMAC 서명, Refresh 토큰 회전/재사용 감지/Redis 저장 반영 | - |
