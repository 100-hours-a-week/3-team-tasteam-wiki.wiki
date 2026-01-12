| 항목 | 내용 |
|---|---|
| 문서 제목 | 인증(Auth) 테크 스펙 |
| 문서 목적 | 인증/인가 도메인 구현에 필요한 데이터·흐름·API·보안 정책을 문서만 보고 개발 가능한 수준으로 정리한다 |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.12 |
| 최종 수정일 | 2026.01.12 |
| 문서 버전 | v1.0 |

<br>

# 인증(Auth) - BE 테크스펙

<br>

---

# **배경 (Background)**

- **프로젝트 목표 (Objective):** 세션 기반 인증의 확장/운영 복잡도를 줄이고, OAuth2 Authorization Code + JWT 기반 인증으로 안전한 로그인 및 토큰 무효화 요구를 충족한다.
    - **핵심 결과 (Key Result) 1:** 토큰 재발급 실패율(5xx) `<X%` 이하
    - **핵심 결과 (Key Result) 2:** 인증 실패(401) 비율 모니터링 및 급증 알람 운영
    - **핵심 결과 (Key Result) 3:** OAuth 콜백 실패 코드(`OAUTH_*`) 분포 대시보드 운영
- **문제 정의 (Problem):**
    - 서버 세션 기반 인증은 수평 확장 시 세션 동기화 비용과 운영 복잡도를 증가시킨다.
    - 단일 토큰 방식은 탈취 시 피해 범위가 크고, 강제 로그아웃/기기 분실 대응이 어렵다.
    - OAuth2 로그인에서 프론트가 `code/provider` 토큰을 직접 다루면 공격면이 커진다.
    - 토큰 기반 인증에서도 “로그아웃/강제 만료” 요구는 반드시 발생한다.
- **가설 (Hypothesis):** 인증을 백엔드 중심(OAuth code 교환/토큰 발급/검증)으로 통제하고 RefreshToken 회전+차단 정책을 적용하면, 확장성과 보안/운영 대응력이 개선된다.
- **관련 자료:**
    - ERD/SQL: `프로젝트 정의서/ERD/SQL.sql`
    - 요구사항: `도메인 설계서/required/인증 테크 요구사항.md`
    - 요구사항(상세): `도메인 설계서/required/인증 테크 요구사항_상세.md`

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

- MFA(다단계 인증) 도입
- SSO 확장
- 권한(Role/Permission) 모델 전면 개편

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
- 시간 표준: `+09:00` (서비스 표준 TZ로 통일)
- 아키텍처 요약
    - AccessToken: Stateless, `Authorization: Bearer {token}`
    - RefreshToken: 서버 통제(회전 + 블랙리스트), HttpOnly Cookie로 전달
    - OAuth2 Authorization Request는 쿠키에 저장(단기 TTL) 후 콜백에서 복원
    - Spring Security Filter Chain에서 JWT 검증 후 `SecurityContext` 세팅

## **토큰/세션 정책**

### **Access Token**

- 포맷: JWT
- 만료: 10~30분(운영값 확정 필요)
- 전달: `Authorization` Header
- 검증: 서명/만료/issuer/audience(사용 시) 검증
- 블랙리스트: 정책에 따라 적용(선택)
    - 기본: 블랙리스트 미사용(짧은 TTL로 피해 최소화)
    - 필요 시: `jti` 기반 블랙리스트(저장소는 Redis 등 후속)로 강제 만료 지원
- 클레임(권장): `memberId`, `role`, `iat`, `exp`, `jti`(선택)

### **Refresh Token**

- 만료: 14~30일(운영값 확정 필요)
- 전달: HttpOnly Cookie
- 쿠키: `refreshToken`
    - `HttpOnly`
    - `SameSite=Strict`
    - `Path=/auth`
    - `Secure`: 운영 필수(환경별 적용)
- 서버 신뢰(통제)
    - 회전(Rotation): 재발급 시 기존 RT 폐기 + 신규 RT 발급
    - 블랙리스트: 로그아웃/탈퇴/보안 이벤트 시 즉시 차단
- 재사용 감지(권장)
    - 동일 RT 재사용 또는 회전된 RT 사용 감지 시 보안 이벤트 발행 및 전체 로그아웃(정책 확정 필요)

### **로그아웃/세션 종료**

- 무효화 범위: `<단일 디바이스/전체 디바이스>` (정책 확정 필요)
- 처리: RefreshToken 블랙리스트 등록 + 클라이언트 쿠키 삭제

## **핵심 흐름**

```mermaid
sequenceDiagram
  autonumber
  participant U as 사용자
  participant FE as 프론트(SPA)
  participant BE as 백엔드(API & OAuth2 Client)
  participant OP as 인증서버(OAuth Provider)
  participant RS as 인증 리소스 서버(JWT 보호 API)

  U->>FE: 소셜 로그인 클릭
  FE->>BE: GET /oauth2/authorization/{provider} (+ optional redirect_uri)
  BE->>BE: oauth2_auth_request 쿠키 저장(TTL 180s)
  BE->>BE: 허용된 redirect_uri이면 redirect_uri 쿠키 저장(TTL 180s)
  BE-->>OP: 302 Provider authorize
  OP-->>BE: 302 /login/oauth2/code/{provider}?code=...
  BE->>BE: 쿠키 기반 auth request 복원 후 code 교환

  alt OAuth 로그인 성공
    BE->>BE: refreshToken 발급 및 Set-Cookie (HttpOnly, SameSite=Strict, Path=/auth)
    BE->>BE: oauth2_auth_request/redirect_uri 쿠키 삭제
    BE-->>FE: 302 redirect_uri 또는 기본 /oauth/callback
    FE->>BE: POST /api/v1/auth/token/refresh (refresh 쿠키 전송)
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
    BE-->>FE: 302 /login?error
  end

  alt 보호 API 호출 시 Access 토큰 없음/만료/형식 오류
    FE->>RS: Bearer 누락/무효 상태로 호출
    RS->>RS: 필터가 인증 미설정
    RS-->>FE: 401 JSON (CustomAuthenticationEntryPoint)
  end
```

### **Flow 1: OAuth 로그인 시작**

- API: `GET /api/v1/auth/oauth/kakao/authorize`
- 처리(요약)
    1. 로그인 시작 요청 수신
    2. `oauth2_auth_request` 쿠키 저장(TTL 180s)
    3. 허용된 `redirect_uri`일 때만 `redirect_uri` 쿠키 저장(TTL 180s)
    4. provider 로그인 페이지로 302 리다이렉트
- 보안 포인트
    - `redirect_uri`는 허용 오리진(CORS allowlist)일 때만 저장
    - cookie: `oauth2_auth_request`, `redirect_uri`는 HttpOnly + SameSite=Lax
    - state/nonce는 Spring OAuth2 client 메커니즘에 의해 관리(설정/검증 방식은 구현에서 확정)
    - rate limit(비정상 요청 차단)

### **Flow 2: OAuth 콜백 처리(로그인 완료)**

- API: `POST /api/v1/auth/oauth/kakao/callback`
- 처리(단계)
    1. 쿠키 기반 auth request 복원
    2. authorization code → provider access token 교환(백엔드에서만)
    3. provider user info 조회
    4. `member` 조회/생성 + `member_oauth_account` upsert
    5. RefreshToken 발급 및 Set-Cookie(`refreshToken`, HttpOnly, SameSite=Strict, Path=/auth)
    6. `oauth2_auth_request`, `redirect_uri` 쿠키 삭제
    7. 프론트로 리다이렉트(302)
- DB 변경
    - `member`, `member_oauth_account`
    - (정책에 따라) refresh 저장소/블랙리스트

### **Flow 3: 토큰 재발급(Refresh)**

- API: `POST /api/v1/auth/token/refresh`
- 처리(단계)
    1. HttpOnly Cookie에서 `refreshToken` 추출
    2. refresh 토큰 유형/만료 검증
    3. 블랙리스트 조회(차단 여부 확인)
    4. 회원 상태 검증(`ACTIVE`만 허용)
    5. 회전 정책 수행(기존 RT 폐기/신규 RT 발급 및 저장)
    6. AccessToken 발급(응답 JSON)
- 실패/복구
    - 블랙리스트/만료/서명불일치: 401
    - 재사용 감지: 보안 이벤트 발행 + 전체 폐기(정책 확정)

### **Flow 4: 로그아웃**

- API: `POST /api/v1/auth/logout`
- 처리(요약)
    1. RefreshToken 식별
    2. 블랙리스트 등록
    3. 쿠키 삭제
    4. 응답 반환
- 비고
    - AccessToken은 TTL 만료 전까지 자연 만료

## **데이터베이스 스키마 (ERD)**

- ERD 소스: `프로젝트 정의서/ERD/SQL.sql`

| 테이블 | 목적 | 주요 컬럼 | 제약/인덱스 | 비고 |
|---|---|---|---|---|
| `member` | 사용자 계정/권한의 기준 엔티티 | `id`, `status`, `role`, `last_login_at`, `deleted_at` | `status`/`role` 값은 코드와 동기화 | `status`: `ACTIVE`/`BLOCKED`/`WITHDRAWN`, `role`: `USER`/`ADMIN` |
| `member_oauth_account` | OAuth provider 계정 매핑 | `member_id`, `provider`, `provider_user_id` | `UNIQUE(provider, provider_user_id)`(ERD에 없다면 추가) | provider 예: `KAKAO`, `GOOGLE` |
| `refresh_token_blacklist` | 무효화된 refresh token 차단 | `refresh_token`, `expires_at`, `created_at` | `INDEX(refresh_token)`(조회/삽입 빈번) | `expires_at` 이후 N일 보관 후 정리(정책 확정 필요) |

## **API 명세 (API Specifications)**

- **목차:**
    - `GET /api/v1/auth/oauth/kakao/authorize`
    - `POST /api/v1/auth/oauth/kakao/callback`
    - `POST /api/v1/auth/token/refresh`
    - `POST /api/v1/auth/logout`
    - (내부) `GET /oauth2/authorization/{provider}`
    - (내부) `GET /login/oauth2/code/{provider}`

<br>

---

### **`GET /api/v1/auth/oauth/kakao/authorize` — 카카오 OAuth 인증 시작**

- **API 명세:**
    - `GET /api/v1/auth/oauth/kakao/authorize`
- **권한 :**
    - 비로그인
- **구현 상세 :**
    - query: `redirect_uri`(선택)
    - `oauth2_auth_request`, `redirect_uri` 쿠키 저장(TTL 180s)
    - provider authorize로 302 리다이렉트
    - 성공: `302` + `Location: Provider authorize`
    - 실패: `302 /login?error` 또는 `400 INVALID_REQUEST`(정책 확정)

### **`POST /api/v1/auth/oauth/kakao/callback` — 카카오 OAuth 인증 완료**

- **API 명세:**
    - `POST /api/v1/auth/oauth/kakao/callback`
- **권한 :**
    - 비로그인
- **구현 상세 :**
    - provider `code` 교환 및 user info 조회
    - RefreshToken Set-Cookie
    - 프론트 redirect(`redirect_uri` 또는 기본 `/oauth/callback`)
    - 성공: `302` + `Location: <redirect_uri>`
    - 실패: `302 /login?error`

### **`POST /api/v1/auth/token/refresh` — 액세스 토큰 재발급**

- **API 명세:**
    - `POST /api/v1/auth/token/refresh`
- **권한 :**
    - RefreshToken 필요
- **구현 상세 :**
    - Cookie: `refreshToken`
    - 성공: `200` (`data.accessToken: string`)
    - 실패: `401 REFRESH_TOKEN_INVALID|REFRESH_TOKEN_EXPIRED|UNAUTHORIZED`(코드 체계 확정)

### **`POST /api/v1/auth/logout` — 로그아웃**

- **API 명세:**
    - `POST /api/v1/auth/logout`
- **권한 :**
    - RefreshToken 필요(정책 확정)
- **구현 상세 :**
    - 블랙리스트 등록 + cookie 삭제
    - 성공: `200 { \"data\": {} }` 또는 `204`
    - 실패: `401 AUTHENTICATION_REQUIRED|UNAUTHORIZED`(정책 확정)

### **`GET /oauth2/authorization/{provider}` — OAuth2 인증 시작(내부)**

- **API 명세:**
    - `GET /oauth2/authorization/{provider}`
- **권한 :**
    - 비로그인
- **구현 상세 :**
    - Spring OAuth2 Client 엔드포인트(실제 공개/노출 방식은 라우팅 정책에 따름)

### **`GET /login/oauth2/code/{provider}` — OAuth2 콜백(내부)**

- **API 명세:**
    - `GET /login/oauth2/code/{provider}`
- **권한 :**
    - 비로그인
- **구현 상세 :**
    - Spring OAuth2 Client 콜백 엔드포인트(실제 처리 흐름은 5.2 참고)

### **Webhook/Event 처리**

- 해당 없음

## **기술 스택 (Technology Stack)**

- **Backend:** Java / Spring Boot, Spring Security (OAuth2 Client)
- **Database:** RDB (프로젝트 표준)
- **Cache:** Redis (선택: Access 블랙리스트/세션성 데이터 저장소로 전환 가능)
- **Infrastructure:** `<예: AWS/GCP 등>`
- **외부 연동:** OAuth Provider(예: Kakao/Google)

<br>

---

# **이외 고려사항들 (Other Considerations)**

- **인가(Authorization):**
    - Role 정의(ERD): `USER`, `ADMIN`
    - 인증 도메인의 책임: 토큰 유효성 검증 및 `memberId/role` 제공
    - 책임이 아닌 것: 그룹 소유자/서브그룹 관리자 등 도메인별 권한 판단은 각 도메인에서 수행
- **보안 체크리스트(구현 기준):**
    - HTTPS 강제: 적용
    - CSRF
        - `refreshToken`이 Cookie이므로 refresh endpoint의 CSRF 방어 방식 확정 필요
        - 쿠키 정책
            - `oauth2_auth_request`, `redirect_uri`: HttpOnly + SameSite=Lax + TTL 180s
            - `refreshToken`: HttpOnly + SameSite=Strict + Path=/auth
    - 시크릿 관리
        - OAuth client secret/JWT signing key는 리포지토리 저장 금지
    - 민감정보 로깅 금지
        - token/cookie/authorization 헤더는 로그 마스킹
    - 공격 대응
        - refresh 재사용 감지 시 대응 정책 확정(전체 폐기/계정 보호)
        - rate limit(특히 authorize/callback/refresh)
- **성능/확장성:**
    - 인증 요청은 DB 조회 없이 AccessToken 검증만 수행
    - refresh 요청만 DB 접근(블랙리스트/회전)
    - 블랙리스트 저장소는 MVP RDB, 이후 Redis 전환 가능(무중단 전환 절차 필요)
- **관측성:**
    - 주요 키: `memberId`, `provider`, `oauth_error_code`, `request_id/trace_id`
    - 대시보드: refresh 실패(401/403) 비율, OAuth 실패 코드 분포, 429 발생량
- **장애 시나리오:**
    - DB 장애: refresh 불가 → 재로그인 유도
    - provider 장애: 로그인 재시도 유도
- **결정 기록(Decision Log):**
    - `DEC-01` Stateless 인증 채택: 세션 미사용, AccessToken은 짧은 TTL로만 보호
    - `DEC-02` RefreshToken은 서버 통제: 회전 + 블랙리스트 전략 채택
    - `DEC-03` RefreshToken 전달: HttpOnly Cookie 채택(PWA 고려)

<br>

---

# **함께 논의하고 싶은 내용 (Open Questions)**

- RefreshToken 저장소 스키마
    - ERD에는 `refresh_token_blacklist(refresh_token)`만 존재한다.
    - 회전/재사용 감지를 위해 별도 저장 테이블(`auth_refresh_token` 등) 추가 여부 결정 필요.
- PWA 환경에서 SameSite 정책 최종 결정
- PKCE 도입 여부
- 다중 디바이스 RefreshToken 전략(deviceId 도입 여부, 단일/다중 RT 정책)
- AccessToken 전달 방식(콜백/refresh 응답 계약) 확정
- 로그아웃 무효화 범위(단일/전체) 확정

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

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.12 | `<작성자> - <포지션>` | 인증 테크 스펙 문서 템플릿 양식으로 마이그레이션 | - |
