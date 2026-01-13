| 항목 | 내용 |
|---|---|
| 문서 제목 | 회원(Member) 테크 스펙 |
| 문서 목적 | 마이페이지(내 정보/내 활동) + 찜(즐겨찾기) 기능의 데이터·흐름·API·운영 정책을 “문서만 보고 개발 가능한 수준”으로 고정한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.13 |
| 문서 버전 | v1.0 |

<br>

# 회원(Member) - BE 테크스펙

<br>

---

# **배경 (Background)**

### 프로젝트 목표 (Objective)

로그인 사용자가 “내 정보/내 활동”을 한 곳에서 확인·수정·탈퇴할 수 있고, 관심 음식점을 찜으로 저장/해제/조회할 수 있는 회원 도메인을 제공한다.

- **핵심 결과 (Key Result) 1:** 마이페이지 `/api/v1/me` 조회 p95 `TBD`ms 달성
- **핵심 결과 (Key Result) 2:** 찜 등록/삭제 5xx 비율 `TBD`% 이하
- **핵심 결과 (Key Result) 3:** 찜/마이페이지 4xx 분포(409/403) 모니터링 및 급증 알람 운영

### 문제 정의 (Problem)

- 마이페이지는 여러 도메인(그룹/리뷰)을 조합하는 “집계 API” 성격이 강해, 커서/정렬 기준과 성능(인덱스/조인)이 없으면 p95가 쉽게 무너진다.
- 찜은 중복 요청/동시 요청이 빈번해(재시도/멀티 디바이스) 중복 데이터/409 정책을 고정하지 않으면 정합성이 깨진다.
- 회원 탈퇴는 인증 토큰/권한/노출 정책과 연결되므로 “탈퇴 상태 전이”와 데이터 보관 정책이 불명확하면 운영/보안 리스크가 발생한다.

### 가설 (Hypothesis)

회원(프로필/상태)과 찜(유니크/멱등) 정책을 DB 제약 + API 에러코드로 고정하고, 마이페이지 집계 API의 조회 패턴(커서/인덱스)을 문서에 명시하면 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.

### 관련 자료

- [ERD/DDL](프로젝트 정의서/ERD/SQL.sql)
- [API 명세(검토/수정본)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)
- [API 공통 컨벤션](프로젝트 정의서/API/API%20공통%20컨벤션%20문서.md)
- [확정된 기술/운영 전제](백엔드%20기술%20의사결정%20기록%20/백엔드_기술_결정_요약(확정사항).md)

<br>

---

# **목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 로그인/토큰 발급/재발급/로그아웃 정책(인증(Auth) 도메인)
- 회원 가입(온보딩) 및 약관/동의 UI(단, 탈퇴 시 상태 전이는 본 문서에서 다룸)
- 검색어 저장/최근 검색어(`search helper` 도메인)
- 음식점(restaurant) 자체 데이터 모델/조회/검색(음식점 도메인)
- 리뷰 작성/수정/삭제(리뷰 도메인) 및 그룹 가입/탈퇴(그룹 도메인)

<br>

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **도메인 범위(Owner)**

- 이 문서의 회원 도메인 범위는 “마이페이지(내 정보/내 활동 조회, 내 정보 수정, 회원 탈퇴)” + “찜(개인 찜 + 하위그룹 찜)”으로 정의한다.
- 소유(Owner) 데이터
  - 회원: `member`
  - 찜(개인): `member_favorite_restaurant`
  - 찜(하위그룹): `subgroup_favorite_restaurant`
- 의존(조회/검증/조합) 데이터
  - 음식점 정보: `restaurant`(이름/썸네일 등)
  - 그룹/하위그룹/멤버십: `group`, `subgroup`, `group_member`, `subgroup_member`
  - 내 활동(리뷰): `review`
  - 내 그룹 요청: `group_request`

## **모듈 구성(구현 단서)**

- 구현 관점에서 이 도메인은 “하나의 문서로 합의”하지만, 의존성 분리를 위해 코드를 아래처럼 **논리 모듈(패키지/컴포넌트)로 분리(권장)** 한다.
  - 주의: 아래 모듈들은 “현재 존재한다”는 의미가 아니라, 구현 시 생성/분리해야 하는 책임 단위다.
  - `Member Profile` 논리 모듈: 내 프로필 수정, 회원 탈퇴(상태 전이)
  - `MyPage Read` 논리 모듈: `GET /api/v1/me` 집계(내 정보 + 내 활동 프리뷰) 전용 읽기 유스케이스
  - `Favorite` 논리 모듈: 개인 찜 + 하위그룹 찜 + 찜 상태 조회
  - 경계 원칙(권장)
    - `MyPage Read`는 “조합(read)”만 담당하고, 다른 도메인이 이를 호출/의존하지 않는다.
    - `Favorite`는 음식점/하위그룹의 “존재/권한”만 참조하고, 음식점/그룹 도메인의 쓰기 로직을 직접 호출하지 않는다.
    - `Member Profile`은 회원 테이블 상태 전이의 단일 책임을 가진다(찜/리뷰/그룹 정리 정책은 별도 결정).

- HTTP 레이어
  - MyPage Read API: `GET /api/v1/me`
  - Member Profile API: `PATCH /api/v1/me/profile`, `DELETE /api/v1/me`
  - Favorite API: `GET/POST/DELETE /api/v1/me/favorites/restaurants`, `GET /api/v1/restaurants/{restaurantId}/favorite-status`, `GET/POST/DELETE /api/v1/subgroups/{subgroupId}/favorites`
- Application 레이어(유스케이스)
  - Member Profile
    - 회원 정보 수정: 인증 → 입력 검증 → `member` update
    - 회원 탈퇴: 인증 → 상태 전이(WITHDRAWN) + soft delete → (의존) Auth 토큰 무효화 트리거
  - MyPage Read
    - 마이페이지 조회: 인증 → `member` 조회 → 그룹요청/리뷰 프리뷰 조회(커서/인덱스 기반) → 응답 조합
  - Favorite
    - 개인/하위그룹 찜: 인증 → 대상 리소스 존재/권한 확인 → insert/delete(유니크 기반) → 응답
    - 음식점 찜 상태 조회: 인증 → 개인 찜 여부 조회 → (옵션) 하위그룹별 찜 여부 조합 → 응답
- Persistence 레이어
  - Member Profile: `MemberRepository`
  - MyPage Read: `MyPageReadRepository`(조합 조회 전용)
  - Favorite: `FavoriteRepository(member/subgroup)`

## **의존성 관계(Dependency Graph)**

```mermaid
flowchart LR
  subgraph MemberDomain["Member Domain<br/>Profile + MyPage Read + Favorite"]
    ApiLayer["HTTP API Layer"]

    subgraph ProfileModule["Member Profile Module"]
      ProfileUC["Profile Use-cases"]
      MemberDb[(DB: member)]
    end

    subgraph MyPageModule["MyPage Read Module"]
      MyPageUC["MyPage Read Use-cases"]
    end

    subgraph FavoriteModule["Favorite Module"]
      FavoriteUC["Favorite Use-cases"]
      FavoriteDb[(DB: member_favorite_restaurant<br/>subgroup_favorite_restaurant)]
    end
  end

  AuthDomain["Auth Domain<br/>AccessToken"]
  UploadDomain["Image/Upload Domain<br/>S3/CloudFront"]
  RestaurantRead["Restaurant Read<br/>via DB/repository"]
  ReviewRead["Review Read<br/>via DB/repository"]
  GroupRead["Group/Membership Read<br/>via DB/repository"]

  ApiLayer --> ProfileUC
  ApiLayer --> MyPageUC
  ApiLayer --> FavoriteUC

  ProfileUC --> MemberDb
  FavoriteUC --> FavoriteDb

  ApiLayer --> AuthDomain
  ProfileUC --> UploadDomain
  FavoriteUC --> UploadDomain

  MyPageUC --> MemberDb
  MyPageUC --> ReviewRead
  MyPageUC --> GroupRead

  FavoriteUC --> RestaurantRead
  FavoriteUC --> GroupRead
```

<br>

## **데이터베이스 스키마 (ERD)**

- ERD 소스: `프로젝트 정의서/ERD/SQL.sql`

### 주요 테이블 요약

- `member`: 회원 프로필/상태(활성/차단/탈퇴) 및 권한(사용자/운영 관리자)
- `member_favorite_restaurant`: 개인(내) 찜
- `subgroup_favorite_restaurant`: 하위그룹 단위 찜(내가 특정 하위그룹 컨텍스트로 찜)
- (조합 조회용) `group_member`, `group_request`, `review`, `restaurant`, `subgroup_member`

### 테이블별 핵심 컬럼/정책

| 테이블 | 목적 | 주요 컬럼 | 제약/정합성 | 삭제 정책 |
|---|---|---|---|---|
| `member` | 회원 | `nickname`, `email`, `status`, `role`, `profile_image_url?`, `created_at`, `updated_at`, `deleted_at?` | 상태: `ACTIVE|BLOCKED|WITHDRAWN`, 권한: `USER|ADMIN` | soft delete(`deleted_at`) + 상태 전이 |
| `member_favorite_restaurant` | 개인 찜 | `member_id`, `restaurant_id`, `created_at` | FK: `member_id -> member.id`, `restaurant_id -> restaurant.id` | hard delete(행 삭제) |
| `subgroup_favorite_restaurant` | 하위그룹 찜 | `member_id`, `subgroup_id`, `restaurant_id`, `created_at` | FK: `member_id -> member.id`, `subgroup_id -> subgroup.id`, `restaurant_id -> restaurant.id` | hard delete(행 삭제) |

### 인덱스/제약(권장)

> `SQL.sql`에는 유니크/인덱스가 거의 정의되어 있지 않으므로, 구현/성능/정합성을 위해 아래를 “권장 마이그레이션”으로 명시한다.

- 회원
  - `UNIQUE(member.email)` (정책 확정 필요: OAuth/다중 provider 시 중복 허용 여부)
  - `member(status, id)` (활성 사용자 필터가 빈번한 경우)
- 개인 찜
  - `UNIQUE(member_favorite_restaurant.member_id, member_favorite_restaurant.restaurant_id)` (중복 찜 방지, 409 근거)
  - `member_favorite_restaurant(member_id, created_at, id)` 또는 `(member_id, id)` (목록 조회 커서)
- 하위그룹 찜
  - `UNIQUE(subgroup_favorite_restaurant.member_id, subgroup_favorite_restaurant.subgroup_id, subgroup_favorite_restaurant.restaurant_id)`
  - `subgroup_favorite_restaurant(subgroup_id, created_at, id)` (하위그룹 찜 목록 커서)
  - `subgroup_favorite_restaurant(member_id, subgroup_id, restaurant_id)` (상태 조회/존재 확인)

<br>

---

## **API 명세 (API Specifications)**

- **목차:**
  - [마이페이지 회원 정보 조회](#마이페이지-회원-정보-조회)
  - [회원 정보 수정](#회원-정보-수정)
  - [회원 탈퇴](#회원-탈퇴)
  - [내 찜한 음식점 목록 조회](#내-찜한-음식점-목록-조회)
  - [내 찜 목록에 음식점 등록](#내-찜-목록에-음식점-등록)
  - [내 찜 목록에서 음식점 삭제](#내-찜-목록에서-음식점-삭제)
  - [음식점 찜 상태 조회](#음식점-찜-상태-조회)
  - [하위 그룹 찜 목록 조회](#하위-그룹-찜-목록-조회)
  - [하위 그룹 찜 목록에 음식점 등록](#하위-그룹-찜-목록에-음식점-등록)
  - [하위 그룹 찜 삭제](#하위-그룹-찜-삭제)
  - [회원 그룹 목록 조회(마이페이지)](#회원-그룹-목록-조회마이페이지)
  - [회원 그룹 요청 목록 조회(마이페이지)](#회원-그룹-요청-목록-조회마이페이지)
  - [회원 음식점 리뷰 목록 조회(마이페이지)](#회원-음식점-리뷰-목록-조회마이페이지)

<br>

---

### **[마이페이지 회원 정보 조회]**

**API 명세:** `GET /api/v1/me`  
**API 문서 링크:** [API 명세(섹션 53)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**처리 로직**
1. 인증/인가(AccessToken)
2. `member` 조회(`id=me`, `deleted_at is null`, `status=ACTIVE` 권장)
3. (프리뷰) `group_request` 최신 N개 조회(커서 기반, 기본 `size=10`, 최대 100)
4. (프리뷰) `review` 최신 N개 조회(커서 기반, 기본 `size=10`, 최대 100)
5. 응답 조합(명세의 `groupRequests.data/page`, `reviews.data/page` 유지)

**트랜잭션 관리:** 없음(읽기)  
**성능 고려:** `member(id)` 단건 + 프리뷰 2개 목록 조회(각각 인덱스 필요)  
**에러 코드(주요):** `UNAUTHORIZED`(401), `FORBIDDEN`(403), `MEMBER_NOT_FOUND`(404), `MEMBER_INACTIVE`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[회원 정보 수정]**

**API 명세:** `PATCH /api/v1/me/profile`  
**API 문서 링크:** [API 명세(섹션 55)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청 (Request Body)**
- `profileImageUrl?: string`
- `email?: string` (명세상 존재)

**명세 이슈(확정 필요)**
- ERD상 `member.nickname`은 NOT NULL이지만, 수정 API 요청에는 `nickname`이 없다. (Open Questions)
- `email` 수정 허용 여부(소셜 로그인/도메인 정책)와 유니크 정책이 필요하다. (Open Questions)

**처리 로직**
1. 인증/인가
2. `member` 조회(본인, soft delete 제외)
3. 요청 값 검증
   - `profileImageUrl`: 길이/URL 포맷
   - `email`: 포맷 + (정책) 유니크 체크
4. `member` update(변경 필드만) + `updated_at` 갱신
5. 204 반환

**트랜잭션 관리:** `member` update 단일 트랜잭션  
**동시성/멱등성:** 동일 요청 반복은 멱등(마지막 값 유지)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `MEMBER_NOT_FOUND`(404), `EMAIL_ALREADY_IN_USE`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[회원 탈퇴]**

**API 명세:** `DELETE /api/v1/me`  
**API 문서 링크:** [API 명세(섹션 54)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**처리 로직**
1. 인증/인가
2. `member` 조회(본인)
3. 탈퇴 가능 상태 검증
   - `status=BLOCKED` 탈퇴 허용 여부(정책 확정 필요)
   - 이미 `WITHDRAWN`인 경우의 응답 정책(409 vs 204) 확정 필요
4. 상태 전이 및 soft delete
   - `status=WITHDRAWN`
   - `deleted_at=now()`
   - `updated_at=now()`
5. (의존) Auth 도메인에 “토큰 무효화” 요청(예: refresh token 폐기/블랙리스트)
6. 204 반환

**트랜잭션 관리:** `member` update 단일 트랜잭션(토큰 무효화는 별도 트랜잭션/비동기 가능)  
**동시성/멱등성:** 중복 탈퇴 요청은 멱등하게 처리(권장: 이미 WITHDRAWN이면 204)  
**에러 코드(주요):** `UNAUTHORIZED`(401), `FORBIDDEN`(403), `MEMBER_NOT_FOUND`(404), `MEMBER_ALREADY_WITHDRAWN`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[내 찜한 음식점 목록 조회]**

**API 명세:** `GET /api/v1/me/favorites/restaurants`  
**API 문서 링크:** [API 명세(섹션 33)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청**
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**처리 로직**
1. 인증/인가
2. `member_favorite_restaurant`에서 `member_id=me` 기준으로 커서 기반 조회(최신순)
3. `restaurant` 조인으로 `name`, `thumbnailUrl` 구성
   - `thumbnailUrl`은 도메인 정책에 따라 `restaurant_image`의 대표 1장을 조회하거나(권장), 임시로 `restaurantImageUrl` 컬럼 도입(별도 도메인)
4. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**명세 이슈:** “찜 목록을 찾을 수 없습니다” 404는 빈 목록의 정상 응답과 충돌한다. → 권장: 찜이 없으면 200 + `data=[]`  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[내 찜 목록에 음식점 등록]**

**API 명세:** `POST /api/v1/me/favorites/restaurants`  
**API 문서 링크:** [API 명세(섹션 34)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청 (Request Body):** `restaurantId: number`

**처리 로직**
1. 인증/인가
2. `restaurant` 존재 확인(soft delete 제외)
3. `member_favorite_restaurant` insert
   - 유니크 충돌 시 409(`FAVORITE_ALREADY_EXISTS`)
4. 201 반환(`data.id`, `restaurantId`, `createdAt`)

**트랜잭션 관리:** insert 단일 트랜잭션  
**동시성/멱등성:** 유니크 제약 기반 중복 방지(동시 요청 시 1건만 성공)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `FAVORITE_ALREADY_EXISTS`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[내 찜 목록에서 음식점 삭제]**

**API 명세:** `DELETE /api/v1/me/favorites/restaurants/{restaurantId}`  
**API 문서 링크:** [API 명세(섹션 35)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**처리 로직**
1. 인증/인가
2. `member_favorite_restaurant`에서 `(member_id=me, restaurant_id)` 행 삭제
3. 삭제 대상이 없으면 정책에 따라
   - (안) 204(멱등) 또는
   - (안) 409(`FAVORITE_ALREADY_DELETED`) (명세에 존재)
4. 204 반환

**트랜잭션 관리:** delete 단일 트랜잭션  
**동시성/멱등성:** 권장: “없는 것도 204”로 멱등 처리(정책 확정 Open Questions)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `FAVORITE_ALREADY_DELETED`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[음식점 찜 상태 조회]**

**API 명세:** `GET /api/v1/restaurants/{restaurantId}/favorite-status`  
**API 문서 링크:** [API 명세(섹션 36)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**처리 로직**
1. 인증/인가
2. `restaurant` 존재 확인(soft delete 제외)
3. 개인 찜 여부 조회
   - `exists(select 1 from member_favorite_restaurant where member_id=me and restaurant_id=...)`
4. (옵션) “내가 속한 하위그룹” 중 이 음식점을 찜한 그룹별 상태를 조합
   - 내 하위그룹 목록: `subgroup_member(member_id=me and deleted_at is null)`
   - 하위그룹 찜 여부: `subgroup_favorite_restaurant(subgroup_id in ..., restaurant_id=...)`
   - 응답의 `favoriteState`: `FAVORITED_BY_ME|NOT_FAVORITED` (명세 기반)
5. 200 반환

**트랜잭션 관리:** 없음(읽기)  
**성능 고려:** 하위그룹 수가 많으면 N+1 위험 → IN 쿼리/조인으로 1~2번 쿼리로 제한  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[하위 그룹 찜 목록 조회]**

**API 명세:** `GET /api/v1/subgroups/{subgroupId}/favorites`  
**API 문서 링크:** [API 명세(섹션 37)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청**
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**처리 로직**
1. 인증/인가
2. 하위그룹 접근 권한 확인(권장)
   - `subgroup_member`에 `member_id=me and subgroup_id and deleted_at is null` 존재 확인
3. `subgroup_favorite_restaurant`에서 `subgroup_id` 기준으로 커서 기반 조회(최신순)
4. `restaurant` 조인으로 응답 구성
5. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `SUBGROUP_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[하위 그룹 찜 목록에 음식점 등록]**

**API 명세:** `POST /api/v1/subgroups/{subgroupId}/favorites`  
**API 문서 링크:** [API 명세(섹션 38)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청 (Request Body):** `restaurantId: number`

**처리 로직**
1. 인증/인가
2. 하위그룹 접근 권한 확인(`subgroup_member` 존재)
3. `restaurant` 존재 확인
4. `subgroup_favorite_restaurant` insert
   - 유니크 충돌 시 409(`FAVORITE_ALREADY_EXISTS`)
5. 201 반환(`data.id`, `restaurantId`, `createdAt`)

**트랜잭션 관리:** insert 단일 트랜잭션  
**동시성/멱등성:** 유니크 제약 기반 중복 방지  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `FAVORITE_ALREADY_EXISTS`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[하위 그룹 찜 삭제]**

**API 명세:** `DELETE /api/v1/subgroups/{subgroupId}/favorites/{restaurantId}`  
**API 문서 링크:** [API 명세(섹션 39)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**처리 로직**
1. 인증/인가
2. 하위그룹 접근 권한 확인(`subgroup_member` 존재)
3. `subgroup_favorite_restaurant`에서 `(subgroup_id, restaurant_id, member_id=me)` 행 삭제
4. 삭제 대상이 없으면 정책에 따라 204(멱등) 또는 409(`FAVORITE_ALREADY_DELETED`)
5. 204 반환

**트랜잭션 관리:** delete 단일 트랜잭션  
**동시성/멱등성:** 권장: “없는 것도 204”로 멱등 처리(정책 확정 Open Questions)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `FAVORITE_ALREADY_DELETED`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[회원 그룹 목록 조회(마이페이지)]**

**API 명세:** `GET /api/v1/me/groups`  
**API 문서 링크:** [API 명세(섹션 56)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청**
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**처리 로직**
1. 인증/인가
2. `group_member`에서 `member_id=me and deleted_at is null` 기준 커서 기반 조회
3. `group` 조인으로 `groupName`, `groupAddress` 구성(soft delete 제외)
4. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[회원 그룹 요청 목록 조회(마이페이지)]**

**API 명세:** `GET /api/v1/me/group-requests`  
**API 문서 링크:** [API 명세(섹션 57)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청**
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**처리 로직**
1. 인증/인가
2. `group_request`에서 `member_id=me` 기준 커서 기반 조회(최신순)
3. (선택) `group` 조인하여 `groupName/groupAddress`를 채우거나, `group_request`의 `company_name/address`를 그대로 사용(정책 확정 필요)
4. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[회원 음식점 리뷰 목록 조회(마이페이지)]**

**API 명세:** `GET /api/v1/me/reviews`  
**API 문서 링크:** [API 명세(섹션 58)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자(본인)

**요청**
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**처리 로직**
1. 인증/인가
2. `review`에서 `member_id=me and deleted_at is null` 기준 커서 기반 조회(최신순)
3. `restaurant` 조인으로 `restaurantName`, `restaurantAddress` 구성
4. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `INTERNAL_SERVER_ERROR`(500)

<br>

---

## **도메인 에러 코드(공통 정의)**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | `errors[]` 포함 |
| `UNAUTHORIZED` | 401 | 인증 실패 | no | 공통 |
| `FORBIDDEN` | 403 | 권한 없음 | no | 공통 |
| `MEMBER_NOT_FOUND` | 404 | 회원 없음/탈퇴/접근 불가 | no | `me` 리소스 조회 실패 |
| `RESTAURANT_NOT_FOUND` | 404 | 음식점 없음 | no | 찜 대상 검증 |
| `SUBGROUP_NOT_FOUND` | 404 | 하위그룹 없음/접근 불가 | no | 하위그룹 찜/조회 |
| `FAVORITE_ALREADY_EXISTS` | 409 | 이미 찜한 상태 | no | 유니크 충돌 |
| `FAVORITE_ALREADY_DELETED` | 409 | 이미 삭제한 상태 | no | 멱등 정책에 따라 미사용 가능 |
| `EMAIL_ALREADY_IN_USE` | 409 | 이메일 중복 | no | 이메일 수정 허용 시 |
| `MEMBER_ALREADY_WITHDRAWN` | 409 | 이미 탈퇴 처리됨 | no | 탈퇴 멱등 정책에 따라 미사용 가능 |
| `MEMBER_INACTIVE` | 409 | 차단/비활성 사용자 | no | `BLOCKED/WITHDRAWN` 정책 |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 오류 | yes | 관측/알람 |

<br>

## **기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, JPA
- **Database:** PostgreSQL
- **Cache:** Redis(선택: 마이페이지 프리뷰 캐시)
- **Async/Queue:** Redis Streams(탈퇴 후속 처리/정리 작업이 필요한 경우)
- **Infrastructure:** AWS(S3, CloudFront)
- **외부 연동:** (선택) Upload Domain(프로필 이미지), Auth Domain(토큰 무효화)

<br>

---

# **이외 고려사항들 (Other Considerations)**

- **성능:**
  - 목록/프리뷰는 cursor 기반 pagination을 강제한다(`size` 기본 10, 최대 100).
  - 마이페이지 집계(`/api/v1/me`)는 “member 단건 + 프리뷰 2개”의 쿼리 수를 고정하고, 필요한 인덱스를 사전 추가한다.
  - 음식점 찜 상태 조회는 하위그룹 N+1을 피하기 위해 IN 쿼리/조인으로 제한한다.
- **외부 연동 안정성:**
  - 프로필 이미지 URL이 Upload 도메인/S3를 참조하는 경우, “이미지 존재/상태(ACTIVE)” 검증을 할지 정책을 결정한다(Open Questions).
- **데이터 정합성:**
  - 찜 등록은 유니크 제약으로 중복을 방지하고, 중복 시 409를 반환한다.
  - 찜 삭제/탈퇴는 멱등(중복 요청에도 같은 결과)으로 처리하는 것을 기본값으로 둔다(Open Questions).
- **보안:**
  - 마이페이지/찜 API는 모두 `me` 또는 `memberId=me` 기준으로만 접근 가능해야 한다(타 사용자 조회 금지).
  - 로그에 email/프로필 URL을 남길 때 개인정보 마스킹 정책이 필요하다.
  - 시간 표준: API 응답은 ISO-8601(+09:00 권장)로 통일하고, 서버 저장 TZ는 도메인에서 고정한다(Open Questions).

<br>

---

## **리스크 및 대응 (Risks & Mitigations)**

- **정합성 리스크:** 찜 등록 동시 요청으로 중복 row 생성 → 유니크 제약 + 409(`FAVORITE_ALREADY_EXISTS`) 고정
- **성능 리스크:** 마이페이지 집계/목록의 인덱스 부재 → `(member_id, created_at, id)` 인덱스 마이그레이션 + 커서 기준 고정
- **권한 리스크:** 하위그룹 찜에 대한 무권한 조회/등록 → `subgroup_member` 기반 권한 확인(403) 강제
- **탈퇴 리스크:** 탈퇴 후 토큰이 유효하면 접근 가능 → Auth 도메인 토큰 무효화 트리거를 “필수 후속 처리”로 고정(실패 시 재시도/알람)

<br>

---

# **함께 논의하고 싶은 내용 (Open Questions)**

1) 마이페이지/목록 조회의 cursor 포맷을 무엇으로 고정할까? (`id` 기반 plain vs base64(createdAt|id) opaque) (Owner: @Backend, Due: TBD)  
2) 회원 정보 수정 API의 요청 필드는 무엇이 맞나? (명세의 `email/profileImageUrl` vs `nickname/profileImageUrl`) (Owner: @Backend, Due: TBD)  
3) `member.email` 유니크 정책: provider가 다른 경우 동일 email 허용 여부는? (Owner: @Backend, Due: TBD)  
4) 찜 삭제/하위그룹 찜 삭제에서 “없는 대상”의 응답은 204(멱등) vs 409(`FAVORITE_ALREADY_DELETED`) 중 무엇을 표준으로 할까? (Owner: @Backend, Due: TBD)  
5) 하위그룹 찜 목록 조회는 “하위그룹 멤버만” 조회 가능하게 할까? (public vs member-only) (Owner: @Backend, Due: TBD)  
6) 회원 탈퇴의 멱등 정책: 이미 WITHDRAWN이면 204로 처리할까? (Owner: @Backend, Due: TBD)  
7) 탈퇴 시 개인정보 처리: email/nickname/profile_image_url을 익명화/마스킹할까, 그대로 둘까? (Owner: @Backend+PM, Due: TBD)  
8) 프로필 이미지 URL 검증: Upload 도메인 `image.status=ACTIVE`만 허용할까? (Owner: @Backend, Due: TBD)  
9) 마이페이지 집계(`/api/v1/me`)에서 프리뷰 `groupRequests/reviews`의 기본 size를 1로 고정할까(명세 예시) vs 10으로 둘까? (Owner: @Backend+FE, Due: TBD)  
10) 시간 표준(TZ): 저장은 UTC vs KST(+09:00) 중 무엇으로 고정할까? (Owner: @Backend, Due: TBD)

<br>

---

# **용어 정의 (Glossary)**

- **MemberStatus:** `ACTIVE`(정상), `BLOCKED`(차단), `WITHDRAWN`(탈퇴)
- **Favorite(찜):** 회원이 관심 음식점을 저장한 관계(개인 찜/하위그룹 찜).
- **MyPage(마이페이지):** `me` 기준으로 회원 정보 및 내 활동(그룹/요청/리뷰)을 조회하는 집계 API.
- **Cursor Pagination:** 서버가 발급한 cursor(`cursor/size`) 기반 무한 스크롤 규약.

<br>

<br>

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| `v1.0` | 2026.01.13 | Backend Team | 문서 초안 작성 | - |
