| 항목 | 내용 |
|---|---|
| 문서 제목 | ex) 문서 기본 템플릿 |
| 문서 목적 | ex) 본 문서는 팀 기본 문서 템플릿을 제공하므로서 문서관리를 체계적으로 관리하기 위한 문서이다 |
| 작성 및 관리 | Tasteam Team |
| 최초 작성일 | 2026.01.01 |
| 최종 수정일 | 2026.01.01 |
| 문서 버전 | v1.0 |
<br>

---


| 항목 | 내용 |
| --- | --- |
| 도메인 | Member (Auth 포함) |
| 소유 팀 | Backend |
| 버전 | v1 |
| 상태 | Draft |
| 연관 도메인 | Common(System), Notification(선택), Admin/Ops(선택) |
| 주요 기술 | Spring Security Filter Chain, JWT, OAuth2 Authorization Code, RDB(RefreshToken Blacklist), Redis(후속), Caffeine(선택) |

---

## 배경 (Background)

### 목적 (Objective)

- 서비스 전 기능의 전제 조건인 **인증(Authentication)** 및 **인가(Authorization)** 체계를 구축하여
    - Stateless 아키텍처 기반 확장성 확보
    - 토큰 탈취/재사용 리스크 최소화
    - OAuth2 기반의 안전한 소셜 로그인 경험 제공

### 문제 정의 (Problem)

- 서버 세션 기반 인증은 수평 확장 시 세션 동기화 비용과 운영 복잡도를 증가시킨다.
- 단일 토큰 방식은 탈취 시 피해 범위가 크고, 강제 로그아웃/기기 분실 대응이 어렵다.
- OAuth2 로그인에서 프론트가 code 또는 provider 토큰을 직접 다루면 공격면이 커진다.
- 토큰 기반 인증에서도 “로그아웃 / 강제 만료” 요구는 반드시 발생한다.

### 가설 (Hypothesis)

- JWT 기반 Stateless 구조에서
    - AccessToken은 **짧은 TTL로만 보호**하고
    - RefreshToken을 **서버에서 통제(Blacklist + Rotation)** 하면
- 확장성과 보안을 동시에 만족할 수 있다.
- OAuth2 Authorization Code를 **백엔드에서만 처리**하면
    - code/token 노출을 차단하고
    - 보안 경계를 명확히 할 수 있다.

### 채택한 방향

- JWT 기반 Stateless 인증
- AccessToken + RefreshToken 분리
- **RefreshToken Blacklist 방식**
    - MVP: RDB 저장
    - 이후 Redis 등 캐시 스토리지로 이전
- OAuth2 Authorization Code **백엔드 콜백 처리**
- AccessToken: Authorization Header
- RefreshToken: HttpOnly Cookie
- PWA 환경 고려

---

## 목표가 아닌 것 (Non-goals)

- 서버 세션 기반 로그인 / HttpSession
- 조직/프로젝트 단위의 복잡한 ACL
- SAML 기반 Enterprise SSO
- 기기 관리 UI (단, 서버 레벨 토큰 폐기는 지원)

---

## 도메인 책임 (Domain Responsibility)

### Member 도메인의 책임

- 회원 식별자(memberId) 기반 사용자 정체성 관리
- OAuth2 Provider 기반 회원 가입 및 로그인 처리
- AccessToken / RefreshToken 발급 및 재발급(Rotation)
- RefreshToken 무효화(로그아웃 / 강제 만료)
- 인증/인가에 필요한 최소 사용자 정보 제공

### 책임이 아닌 것

- 도메인별 권한 판단(Group Owner 등)은 각 도메인의 책임
- 알림 발송 자체는 Notification 도메인의 책임
- 이미지/미디어 관리는 Media 도메인의 책임

---

## 아키텍처 및 기술 개요 (Architecture & Technical)

### 인증/인가 전체 흐름

1. 클라이언트 요청 → `Authorization: Bearer {AccessToken}`
2. Spring Security Filter Chain에서 JWT 서명/만료 검증
3. RefreshToken 상태는 인증 과정에서 사용하지 않음
4. 인증 성공 시 SecurityContext에 인증 정보 세팅
5. Controller/Service에서 memberId 사용

> AccessToken은 블랙리스트를 사용하지 않으며,
> 
> 
> 짧은 TTL을 통해서만 보안을 확보한다.
> 

### 기술 선택

- Spring Security Filter Chain
- JWT
    - AccessToken: 짧은 TTL, Header 전달
    - RefreshToken: 긴 TTL, HttpOnly Cookie
- RefreshToken Blacklist
    - MVP: RDB 저장
    - 이후 Redis 전환 가능
- OAuth2 Authorization Code
    - 백엔드가 code를 provider에 직접 교환
    - 프론트는 provider token을 직접 다루지 않음
- Stateless 전략
    - HttpSession 미사용
    - 인증 상태는 토큰으로만 유지

---

## 데이터 모델 (ERD / Aggregate)

### Member (Aggregate Root)

- id (PK)
- nickname
- status (ACTIVE, SUSPENDED, DELETED)
- created_at, updated_at, deleted_at

### OAuthAccount

- id (PK)
- member_id (FK)
- provider
- provider_user_id
- connected_at
- last_login_at

### RefreshToken (Blacklist 대상)

> RefreshToken은 서버에서만 신뢰한다
> 
- id (PK)
- token_id (jti)
- member_id
- expires_at
- revoked_at
- rotated_from (선택)

### 상태 값

- MemberStatus: ACTIVE, SUSPENDED, DELETED
- RefreshTokenState(개념): ISSUED, ROTATED, REVOKED

---

## API 명세 (Domain API Specifications)

### 인증 / 토큰

- `POST /api/v1/auth/oauth2/{provider}/authorize`
- `POST /api/v1/auth/oauth2/{provider}/callback`
- `POST /api/v1/auth/token/refresh`
- `POST /api/v1/auth/logout`

### 회원

- `PATCH /api/v1/me`
- `DELETE /api/v1/me`

---

## API별 처리 흐름 (Business Flow)

### OAuth2 로그인 (Backend Callback)

1. 클라이언트가 Provider 로그인 페이지로 이동
2. Provider가 백엔드 콜백 URL로 code 전달
3. 백엔드가 provider token endpoint에 code 교환 요청
4. provider userinfo 기반 사용자 식별
5. OAuthAccount 조회 또는 신규 생성
6. AccessToken 발급 (Header)
7. RefreshToken 발급 (HttpOnly Cookie)
8. 프론트 성공 페이지로 리다이렉트

보안 포인트

- state 검증 필수
- redirect_uri whitelist
- code 1회성 보장
- PWA 환경에서도 code/token 프론트 노출 없음

---

### 토큰 재발급 (Refresh)

1. HttpOnly Cookie에서 RefreshToken 추출
2. RefreshToken 서명 및 만료 검증
3. DB에 저장된 RefreshToken 상태 확인
4. Rotation 수행
    - 기존 RT 폐기
    - 신규 RT 발급 및 저장
5. 새로운 AccessToken 발급
6. 응답 반환

---

### 로그아웃

1. RefreshToken 식별
2. RefreshToken 상태를 REVOKED로 변경
3. 클라이언트 쿠키 삭제
4. 응답 반환

> AccessToken은 TTL 만료 전까지 자연 만료
> 

---

## 트랜잭션 및 정합성

- OAuth2 최초 로그인
    - Member + OAuthAccount 생성은 단일 트랜잭션
- Refresh Rotation
    - 기존 RT 폐기 + 신규 RT 발급은 논리적 원자 처리
- SUSPENDED / DELETED 회원은
    - AccessToken 재발급 불가
    - RefreshToken 무효 처리

---

## 비동기 이벤트 연계 (Optional)

- MemberSignedUp
- MemberLoggedIn
- MemberLoggedOut
- RefreshTokenReusedDetected

---

## 보안 설계 (Security)

### 토큰 정책

- AccessToken
    - TTL: 10~30분
    - 저장: 프론트 메모리 / 상태 관리
    - 전달: Authorization Header
- RefreshToken
    - TTL: 14~30일
    - 저장: HttpOnly Cookie
    - 서버 DB에서 상태 관리

### 방어 전략

- AccessToken 탈취 → 짧은 TTL로 피해 최소화
- RefreshToken 탈취 → 서버 Blacklist로 즉시 차단
- RT 재사용 감지 시
    - 모든 RT 폐기
    - 강제 로그아웃

### CSRF / XSS

- RefreshToken은 HttpOnly Cookie
- SameSite=Lax or Strict 적용
- AccessToken은 Header 전달 → CSRF 리스크 낮음
- XSS 방어는 프론트 책임과 병행

---

## 성능 및 확장성

- 인증 요청은 DB 조회 없음 (AT 검증만)
- Refresh 요청만 DB 접근
- RefreshToken 테이블은
    - PK + token_id 인덱스 필수
- Redis 이전 시 무중단 마이그레이션 가능하도록 설계

---

## 장애/실패 시나리오

- DB 장애 시
    - Refresh 불가 → 재로그인 필요
- OAuth Provider 장애 시
    - 로그인 재시도 유도
- RT 재사용 감지 시
    - 보안 이벤트 발행
    - 계정 보호 조치 가능

---

## Open Questions

- RefreshToken DB → Redis 전환 시점
- PWA 환경에서 SameSite 정책 최종 결정
- PKCE 도입 여부
- 다중 디바이스 RefreshToken 전략(deviceId 도입 여부)

---

## Glossary

- AccessToken: API 접근용 단기 JWT
- RefreshToken: AccessToken 재발급용 장기 토큰
- Rotation: RefreshToken 교체 전략
- Blacklist: 무효화된 RefreshToken 목록
- Filter Chain: Spring Security 요청 처리 파이프라인

<br>

---

<br>

## 변경이력


| 버전 | 일자 | 작성자 | 변경 내역 | 비고 | 
|---|---|---|---|---|
| v1.0 | 2026.01.01 | devon(우승화) - Backend | 문서 초안 작성 | - |




