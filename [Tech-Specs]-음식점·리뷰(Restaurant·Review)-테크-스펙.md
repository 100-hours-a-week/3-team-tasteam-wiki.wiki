| 항목 | 내용 |
|---|---|
| 문서 제목 | 음식점+리뷰(Restaurant+Review) 테크 스펙 |
| 문서 목적 | 음식점 조회(주변/상세)와 리뷰 작성/조회/삭제의 데이터·흐름·API·운영 정책을 “문서만 보고 개발 가능한 수준”으로 고정한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.13 |
| 문서 버전 | v1.0 |

<br>

# 음식점+리뷰(Restaurant+Review) - BE 테크스펙

<br>

---

# **배경 (Background)**

### 프로젝트 목표 (Objective)

사용자가 현재 위치 기반으로 음식점을 탐색하고, 음식점 상세에서 리뷰를 확인하며, 그룹/하위그룹 컨텍스트로 리뷰를 작성/삭제할 수 있는 핵심 탐색·콘텐츠 흐름을 제공한다.

- **핵심 결과 (Key Result) 1:** 음식점 목록(`/api/v1/restaurants`) 조회 p95 `TBD`ms 달성(위치 기반)
- **핵심 결과 (Key Result) 2:** 음식점 상세(`/api/v1/restaurants/{id}`) 조회 p95 `TBD`ms 달성
- **핵심 결과 (Key Result) 3:** 리뷰 작성/삭제 5xx 비율 `TBD`% 이하 + 409/403 급증 알람 운영

### 문제 정의 (Problem)

- 위치 기반 목록은 PostGIS 거리 계산이 포함되어 인덱스/쿼리 패턴이 없으면 성능이 급격히 악화된다.
- 리뷰는 “작성 주체(회원) + 컨텍스트(그룹/하위그룹)” 권한 검증이 필수이며, 누락 시 데이터 무결성이 쉽게 깨진다.
- 이미지/키워드/AI 요약처럼 다중 조합 데이터가 포함되어, N+1/과도한 조인으로 상세 조회 비용이 커지기 쉽다.

### 가설 (Hypothesis)

음식점 조회의 표준 쿼리(거리/페이징)와 리뷰 작성의 권한/멱등/정합성 규칙을 한 문서로 고정하면 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.

### 관련 자료

- [ERD/DDL](프로젝트 정의서/ERD/SQL.sql)
- [API 명세(검토/수정본)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)
- [API 공통 컨벤션](프로젝트 정의서/API/API%20공통%20컨벤션%20문서.md)
- [확정된 기술/운영 전제](백엔드%20기술%20의사결정%20기록%20/백엔드_기술_결정_요약(확정사항).md)

<br>

---

# **목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 검색어 저장/최근 검색어(`search helper` 도메인)
- 찜 등록/삭제/목록(회원(Member) 도메인)
- AI 추천 생성 파이프라인/학습/배치(`ai_restaurant_*`의 “생성 로직” 자체)
- 실시간 채팅/알림 트리거(채팅/알림 도메인)
- 관리자용 음식점 생성(명세에 없음) 및 운영 백오피스 UI

<br>

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **도메인 범위(Owner)**

- 이 문서의 범위는 “음식점 조회(목록/상세)” + “리뷰 작성/조회/삭제”로 정의한다.
- 소유(Owner) 데이터
  - 음식점: `restaurant`, `restaurant_address`, `restaurant_image`, `restaurant_food_category`
  - 리뷰: `review`, `review_image`, `review_keyword`
  - 분류: `food_category`, `keyword`
  - AI 요약/특징(읽기 모델): `ai_restaurant_review_analysis`, `ai_restaurant_feature` (생성/갱신은 범위 밖)
- 의존(조회/검증)
  - 회원/작성자: `member`
  - 리뷰 컨텍스트 권한: `group_member`, `subgroup_member`, `group`, `subgroup`
  - 이미지 실제 메타/URL: `image`(Upload 도메인)

## **모듈 구성(구현 단서)**

- 구현 관점에서 이 도메인은 “하나의 문서로 합의”하지만, 코드는 아래처럼 **2개 모듈로 분리**되는 것을 기본값으로 둔다.
  - `Restaurant` 모듈: 음식점 조회/관리(내부) + 음식점에 귀속된 읽기 모델(AI 요약/이미지/카테고리)
  - `Review` 모듈: 리뷰 CRUD(작성/조회/삭제) + 음식점 리뷰 목록
  - 경계 원칙(권장): `Review` → `Restaurant`(존재/조회) 방향의 단방향 의존을 기본으로 하고, `Restaurant`은 `Review`의 유스케이스를 직접 호출하지 않는다(집계는 read model/프로젝션으로 해결).

- HTTP 레이어
  - Restaurant Public API: 음식점 목록/단건/음식점 리뷰 목록(리뷰는 Review 모듈이 제공하되 URL은 restaurant 하위로 유지)
  - Review Public API: 리뷰 작성/단건/삭제
  - Restaurant Internal API: 음식점 수정/삭제(`/internal/**`)
- Application 레이어(유스케이스)
  - Restaurant
    - 음식점 목록 조회: 좌표 검증 → 반경/정렬 기준 결정 → PostGIS 거리 기반 조회 → 카테고리/썸네일 조합
    - 음식점 단건 조회: 음식점 조회 → 주소/카테고리/이미지/AI 요약 조합 → (선택) `recommendStat` 조합(집계 전략은 Open Questions)
    - 내부 음식점 수정/삭제: 관리자 권한 검증 → 업데이트/삭제(soft delete)
  - Review
    - 음식점 리뷰 목록 조회: 음식점 존재 확인(restaurant) → 커서 기반 조회 → 작성자/키워드/썸네일 조합
    - 리뷰 작성: 권한 검증(그룹/하위그룹) → 입력 검증 → 리뷰 저장 → 키워드/이미지 연결 저장
    - 리뷰 단건 조회: 리뷰 조회(soft delete 제외) → 음식점/작성자/키워드/이미지 조합
    - 리뷰 삭제: 작성자 본인 검증 → soft delete(`deleted_at`) + 매핑 정리 정책 적용
- Persistence 레이어
  - Restaurant: `RestaurantRepository(+GeoQuery)`, `RestaurantCategoryRepository`, `RestaurantImageRepository`, `RestaurantAiReadRepository`
  - Review: `ReviewRepository`, `ReviewKeywordRepository`, `ReviewImageRepository`

## **의존성 관계(Dependency Graph)**

```mermaid
flowchart LR
  subgraph RDomain["Restaurant+Review Domain"]
    ApiLayer["HTTP API Layer"]

    subgraph RestaurantModule["Restaurant Module"]
      RestaurantUC["Restaurant Use-cases"]
      RestaurantDb[(DB: restaurant/restaurant_address<br/>restaurant_food_category/food_category<br/>restaurant_image/ai_restaurant_*)]
    end

    subgraph ReviewModule["Review Module"]
      ReviewUC["Review Use-cases"]
      ReviewDb[(DB: review/review_keyword/keyword<br/>review_image)]
    end
  end

  AuthDomain["Auth Domain<br/>AccessToken"]
  MemberDomain["Member Domain<br/>member"]
  GroupDomain["Group Domain<br/>group/subgroup membership"]
  UploadDomain["Upload Domain<br/>image + S3/CloudFront"]

  ApiLayer --> RestaurantUC
  ApiLayer --> ReviewUC

  RestaurantUC --> RestaurantDb
  ReviewUC --> ReviewDb

  ReviewUC --> RestaurantUC

  ApiLayer --> AuthDomain
  ReviewUC --> MemberDomain
  ReviewUC --> GroupDomain
  RestaurantUC --> UploadDomain
  ReviewUC --> UploadDomain
```

<br>

## **데이터베이스 스키마 (ERD)**

- ERD 소스: `프로젝트 정의서/ERD/SQL.sql`

### 주요 테이블 요약

- `restaurant`: 음식점 기본 정보 + 위치(`geometry(Point, 4326)`), soft delete
- `restaurant_address`: 주소 세부(시도/시군구/우편번호)
- `restaurant_food_category` + `food_category`: 음식점 카테고리 매핑
- `restaurant_image` + `image`: 음식점 이미지 매핑(대표 이미지 `sort_order` 기반)
- `review`: 리뷰 본문/추천 여부 + 작성자 + 그룹/하위그룹 컨텍스트, soft delete
- `review_keyword` + `keyword`: 리뷰 키워드 매핑
- `review_image` + `image`: 리뷰 이미지 매핑
- `ai_restaurant_review_analysis`, `ai_restaurant_feature`: AI 요약/특징(읽기 모델)

### 테이블별 핵심 컬럼/정책

| 테이블 | 목적 | 주요 컬럼 | 제약/정합성 | 삭제 정책 |
|---|---|---|---|---|
| `restaurant` | 음식점 | `name`, `address`, `location`, `created_at`, `updated_at`, `deleted_at?` | `location`은 WGS84(4326) | soft delete |
| `restaurant_address` | 주소 상세 | `restaurant_id`, `sido?`, `sigungu?`, `eupmyeondong?`, `postal_code?` | FK: `restaurant_id -> restaurant.id` | hard delete(정책) |
| `restaurant_food_category` | 카테고리 매핑 | `restaurant_id`, `food_category_id` | FK: restaurant/food_category | hard delete |
| `restaurant_image` | 이미지 매핑 | `restaurant_id`, `image_id`, `sort_order`, `created_at` | FK: `image_id -> image.id` | hard delete |
| `review` | 리뷰 | `restaurant_id`, `member_id`, `group_id`, `subgroup_id?`, `content?`, `is_recommended`, `created_at`, `updated_at`, `deleted_at?` | FK: restaurant/member/group/subgroup | soft delete |
| `review_keyword` | 키워드 매핑 | `review_id`, `keyword_id` | FK: review/keyword | hard delete |
| `review_image` | 이미지 매핑 | `review_id`, `image_id`, `sort_order` | FK: review/image | hard delete |
| `ai_restaurant_review_analysis` | AI 요약 | `restaurant_id`, `summary`, `positive_review_ratio` | FK: restaurant | 갱신 정책(범위 밖) |
| `ai_restaurant_feature` | AI 특징 | `restaurant_id`, `content` | FK: restaurant | 갱신 정책(범위 밖) |

### 인덱스/제약(권장)

> `SQL.sql`에는 유니크/인덱스 정의가 거의 없으므로, 구현/성능/정합성을 위해 아래를 “권장 마이그레이션”으로 명시한다.

- 음식점 조회(Geo)
  - `GIST(restaurant.location)` (반경 검색/거리 정렬의 기본)
  - `restaurant(deleted_at)` 또는 `WHERE deleted_at is null` partial index (soft delete 필터)
- 음식점 카테고리
  - `UNIQUE(restaurant_food_category.restaurant_id, restaurant_food_category.food_category_id)`
  - `restaurant_food_category(food_category_id, restaurant_id)`
- 음식점 이미지
  - `UNIQUE(restaurant_image.restaurant_id, restaurant_image.image_id)`
  - `restaurant_image(restaurant_id, sort_order)` (대표 이미지 선택)
- 리뷰
  - `review(restaurant_id, created_at desc, id desc)` (음식점 리뷰 목록 커서)
  - `review(member_id, created_at desc, id desc)` (마이페이지 연계)
  - (정책) “중복 리뷰 금지”가 필요하면 `UNIQUE(restaurant_id, member_id, group_id, subgroup_id)` (단, soft delete 고려가 필요)
- 리뷰 키워드/이미지
  - `UNIQUE(review_keyword.review_id, review_keyword.keyword_id)`
  - `review_image(review_id, sort_order)`

<br>

---

## **API 명세 (API Specifications)**

- **목차:**
  - [음식점 단건 조회](#음식점-단건-조회)
  - [음식점 목록 조회](#음식점-목록-조회)
  - [음식점 리뷰 목록 조회](#음식점-리뷰-목록-조회)
  - [음식점 수정(내부)](#음식점-수정내부)
  - [음식점 삭제(내부)](#음식점-삭제내부)
  - [리뷰 작성](#리뷰-작성)
  - [리뷰 단건 조회](#리뷰-단건-조회)
  - [리뷰 삭제](#리뷰-삭제)

<br>

---

### **[음식점 단건 조회]**

**API 명세:** `GET /api/v1/restaurants/{restaurantId}`  
**API 문서 링크:** [API 명세(섹션 9)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**처리 로직**
1. 인증/인가
2. `restaurant` 조회(`deleted_at is null`)
3. `restaurant_address` 조회/조합(있다면)
4. 카테고리 조합
   - `restaurant_food_category` + `food_category.name`
5. 이미지 조합
   - `restaurant_image`의 `sort_order` 기준 정렬 후 `image` 조인으로 URL 구성
6. AI 요약/특징 조합(있다면)
   - `ai_restaurant_review_analysis.summary/positive_review_ratio`
   - `ai_restaurant_feature.content`
7. (명세 호환) `isFavorite`는 v2 이후 제거 예정 → 현재는 Optional로 취급(회원 도메인과 결합 금지)
8. 200 반환

**트랜잭션 관리:** 없음(읽기)  
**성능 고려:** 카테고리/이미지/AI 조합은 N+1 방지를 위해 조인 또는 batch 조회로 고정  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[음식점 목록 조회]**

**API 명세:** `GET /api/v1/restaurants`  
**API 문서 링크:** [API 명세(섹션 10)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**요청**
- query (필수): `latitude: number`, `longitude: number`
- query (선택): `cursor?: string`, `size?: number`(기본 10, 최대 100), `category?: string`

**명세 이슈:** GET 요청에 body 예시가 포함되어 있으나, 공통 컨벤션상 GET body는 금지한다. → 모든 필드는 query로 정리하거나 별도 POST search로 분리(Open Questions).

**처리 로직**
1. 인증/인가
2. 좌표 검증(범위/형식)
3. (정책) 조회 반경/정렬 기준 확정(예: 가까운 순, `distanceMeter` 포함)
4. PostGIS 거리 기반 목록 조회(권장 패턴)
   - `ST_DWithin(restaurant.location, ST_SetSRID(ST_MakePoint(:lng,:lat),4326), :radiusMeters)`
   - 정렬: `ST_Distance(...) asc, id asc`
5. 카테고리 필터(선택): `restaurant_food_category` join
6. 썸네일 이미지 조합: `restaurant_image.sort_order=0`(또는 최소값) 1장만 가져오기
7. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**동시성/멱등성:** 조회 API(해당 없음)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[음식점 리뷰 목록 조회]**

**API 명세:** `GET /api/v1/restaurants/{restaurantId}/reviews`  
**API 문서 링크:** [API 명세(섹션 11)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**요청**
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**명세 이슈:** 응답 status가 201로 표기되어 있으나 목록 조회는 200이 표준이다.

**처리 로직**
1. 인증/인가
2. `restaurant` 존재 확인(soft delete 제외)
3. `review`에서 `restaurant_id` + `deleted_at is null` 기준 커서 기반 조회(최신순)
4. 작성자 프리뷰 조합: `member.nickname` (필요 시 `profile_image_url`)
5. 키워드 조합: `review_keyword` + `keyword.name`
6. 썸네일 이미지 조합: `review_image.sort_order=0` 1장 + `image` url
7. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**성능 고려:** 리뷰 N개에 대해 키워드/이미지/작성자 조합은 batch 조회로 고정(N+1 금지)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[음식점 수정(내부)]**

**API 명세:** `PATCH /internal/restaurants/{restaurantId}`  
**API 문서 링크:** [API 명세(섹션 12)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 운영 관리자(`member.role=ADMIN`)

**요청**
- body: `name?`, `address?`, `location?`, `foodCategoryIds?`, `imageIds?`, `businessHours?` (명세 기반)

**명세 이슈(중요)**
- ERD에 `businessHours` 저장 모델이 없다. (테이블 신설 vs JSON 컬럼 vs 별도 도메인) (Open Questions)
- 이미지 ID 타입이 명세는 string(UUID)인데, ERD의 `image.id`는 BIGINT다. (Open Questions)

**처리 로직**
1. 인증/인가 + 운영 관리자 권한 확인
2. `restaurant` 조회(soft delete 제외)
3. 변경 값 검증(길이/좌표 범위)
4. `restaurant` update + `updated_at`
5. (선택) 주소/카테고리/이미지 매핑 갱신
6. 200 반환(명세상 `data.id/createdAt/updatedAt`)

**트랜잭션 관리:** 음식점 기본 정보 + 매핑 갱신을 단일 트랜잭션으로 처리(갱신 범위에 따라 분리 가능)  
**동시성/멱등성:** 동일 PATCH 반복은 멱등(최종 상태 동일)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[음식점 삭제(내부)]**

**API 명세:** `DELETE /internal/restaurants/{restaurantId}`  
**API 문서 링크:** [API 명세(섹션 13)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 운영 관리자(`member.role=ADMIN`)

**명세 이슈:** 제목이 “음식점 작성(내부)”로 표기되어 있으나 method/path는 삭제로 해석한다.

**처리 로직**
1. 인증/인가 + 운영 관리자 권한 확인
2. `restaurant` 조회(soft delete 제외)
3. soft delete 처리: `deleted_at=now()`, `updated_at=now()`
4. 204 반환

**트랜잭션 관리:** `restaurant` update 단일 트랜잭션  
**동시성/멱등성:** 이미 삭제된 경우 204(멱등) 또는 404 중 정책 확정(Open Questions)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[리뷰 작성]**

**API 명세:** `POST /api/v1/restaurants/{restaurantId}/reviews`  
**API 문서 링크:** [API 명세(섹션 14)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**요청 (Request Body)**
- `restaurantId: number` (명세상 존재하나 path와 중복 → 서버는 path를 우선)
- `groupId: number`
- `subgroupId?: number`
- `content?: string`(최대 1000)
- `isRecommended: boolean`
- `keywordIds?: number[]`
- `imageIds?: (string|number)[]` (명세/ERD 불일치, Open Questions)

**처리 로직**
1. 인증/인가
2. `restaurant` 존재 확인
3. 리뷰 작성 권한 확인(권장 기본값)
   - `group_member`: `member_id=me and group_id` 존재 + `deleted_at is null`
   - `subgroupId`가 있으면 `subgroup_member`: `member_id=me and subgroup_id` 존재 + `deleted_at is null`
4. 입력 검증(길이/enum/배열 크기)
5. `review` insert
6. (선택) `review_keyword` bulk insert(존재하는 keywordId만 허용)
7. (선택) `review_image` bulk insert(`sort_order` 부여)
8. 201 반환(`data.id`, `createdAt`)

**트랜잭션 관리:** `review` + 매핑(`review_keyword/review_image`)을 단일 트랜잭션으로 처리  
**동시성/멱등성:** 중복 리뷰 허용 여부에 따라 유니크/409 정책 필요(Open Questions)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `KEYWORD_NOT_FOUND`(404), `IMAGE_NOT_FOUND`(404), `REVIEW_ALREADY_EXISTS`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[리뷰 단건 조회]**

**API 명세:** `GET /api/v1/reviews/{reviewId}`  
**API 문서 링크:** [API 명세(섹션 15)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**명세 이슈:** 요청 query에 latitude/longitude 등이 포함되어 있으나, 리뷰 단건 조회와 무관하다(오기 가능). → path param만 사용 권장.

**처리 로직**
1. 인증/인가
2. `review` 조회(`deleted_at is null`)
3. `restaurant` 프리뷰 조합
4. `member`(author) 프리뷰 조합
5. 키워드/이미지 조합
6. 200 반환

**트랜잭션 관리:** 없음(읽기)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `REVIEW_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[리뷰 삭제]**

**API 명세:** `DELETE /api/v1/reviews/{reviewId}`  
**API 문서 링크:** [API 명세(섹션 16)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**처리 로직**
1. 인증/인가
2. `review` 조회(soft delete 제외)
3. 작성자 본인 검증(`review.member_id == me`) (아니면 403)
4. soft delete 처리: `deleted_at=now()`, `updated_at=now()`
5. 204 반환

**트랜잭션 관리:** `review` update 단일 트랜잭션(매핑 row는 유지/정리 여부 정책 확정)  
**동시성/멱등성:** 이미 삭제된 경우 204(멱등) 또는 404 중 정책 확정(Open Questions)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `REVIEW_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

---

## **도메인 에러 코드(공통 정의)**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | `errors[]` 포함 |
| `UNAUTHORIZED` | 401 | 인증 실패 | no | 공통 |
| `FORBIDDEN` | 403 | 권한 없음 | no | 공통 |
| `RESTAURANT_NOT_FOUND` | 404 | 음식점 없음 | no | soft delete 포함 |
| `REVIEW_NOT_FOUND` | 404 | 리뷰 없음 | no | soft delete 포함 |
| `KEYWORD_NOT_FOUND` | 404 | 키워드 없음 | no | 작성 시 검증 |
| `IMAGE_NOT_FOUND` | 404 | 이미지 없음/비활성 | no | 업로드 도메인 연계 |
| `REVIEW_ALREADY_EXISTS` | 409 | 중복 리뷰 | no | 정책 확정 필요 |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 오류 | yes | 관측/알람 |

<br>

## **기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, JPA
- **Database:** PostgreSQL + PostGIS
- **Cache:** Redis(선택: 음식점 목록 캐시/쿼리 캐시)
- **Async/Queue:** Redis Streams(선택: AI 요약/집계 갱신 트리거가 필요하면 outbox)
- **Infrastructure:** AWS(S3, CloudFront)
- **외부 연동:** Upload Domain(image), (선택) AI 서비스

<br>

---

# **이외 고려사항들 (Other Considerations)**

- **성능:**
  - 음식점 목록은 PostGIS 기반이므로 `GIST(location)` 인덱스를 전제로 한다.
  - 리뷰 목록/단건 조합은 N+1을 피하기 위해 “리뷰 N개 배치 조회 + 매핑 배치 조회” 패턴으로 고정한다.
  - 썸네일은 대표 1장만 조합하고, 상세에서만 전체 이미지를 조합한다.
- **외부 연동 안정성:**
  - 이미지 URL은 Upload 도메인/CloudFront에 의존한다. `image.status=ACTIVE`만 노출할지 정책을 결정한다.
- **데이터 정합성:**
  - 리뷰 삭제는 soft delete이며, 목록/집계는 `deleted_at is null`을 항상 포함해야 한다.
  - 리뷰 작성의 권한(그룹/하위그룹 멤버십) 검증을 “필수”로 고정한다.
- **보안:**
  - 내부 API(`/internal/**`)는 운영 관리자 권한을 요구한다.
  - 입력 검증 실패는 `INVALID_REQUEST` + `errors[]`로 통일한다.

<br>

---

## **리스크 및 대응 (Risks & Mitigations)**

- **성능 리스크:** 위치 기반 목록에서 거리 계산/정렬로 p95 악화 → `GIST(location)` + 반경 제한 + 커서/정렬 기준 고정
- **정합성 리스크:** 리뷰가 그룹/하위그룹 컨텍스트와 불일치 → 멤버십 검증 + FK 기반 무결성(존재 확인) 강화
- **스키마/명세 불일치 리스크:** businessHours/imageId 타입 불일치 → Open Questions로 정책/스키마 확정 후 반영
- **운영 리스크:** 삭제/수정의 멱등 정책 불명확 → 204 vs 404 표준을 문서로 고정(Open Questions)

<br>

---

# **함께 논의하고 싶은 내용 (Open Questions)**

1) 음식점 목록의 조회 반경/정렬 기준을 무엇으로 고정할까? (예: 반경 2km, distance asc) (Owner: @Backend+PM, Due: TBD)  
2) 음식점 목록의 GET body 예시를 어떻게 처리할까? (query로 이관 vs `POST /restaurants/search` 신설) (Owner: @Backend, Due: TBD)  
3) `businessHours` 저장 모델이 필요하다. (테이블 신설 vs JSON 컬럼 vs 별도 도메인) (Owner: @Backend, Due: TBD)  
4) 이미지 ID 타입을 무엇으로 표준화할까? (ERD는 BIGINT, API 예시는 UUID string) (Owner: @Backend, Due: TBD)  
5) 리뷰 중복 정책: 동일 컨텍스트(restaurant+member+group(+subgroup)) 중복 작성 허용/금지? (Owner: @Backend+PM, Due: TBD)  
6) 리뷰 삭제 시 매핑 테이블(`review_keyword/review_image`)을 유지할까, 정리할까? (Owner: @Backend, Due: TBD)  
7) 음식점 단건의 `isFavorite`(v2 이후 제거 예정) 처리: 제거 일정 전까지는 어디서 계산할까? (회원 도메인 조합 vs 프론트에서 별도 호출) (Owner: @Backend+FE, Due: TBD)  
8) 음식점 상세의 `recommendStat`(추천/비추천 집계)을 어디서/어떻게 제공할까? (리뷰 테이블 실시간 집계 vs 별도 projection 테이블 vs AI read model 활용) (Owner: @Backend, Due: TBD)  
9) 삭제된 음식점/리뷰에 대한 표준 응답: 404 vs 204(멱등) 중 무엇을 채택할까? (Owner: @Backend, Due: TBD)

<br>

---

# **용어 정의 (Glossary)**

- **Restaurant(음식점):** 위치(`location`)를 가진 조회 대상 엔티티.
- **Review(리뷰):** 음식점에 대한 사용자 평가(추천 여부/본문/키워드/이미지).
- **Context(컨텍스트):** 리뷰가 속한 그룹/하위그룹 단위의 범위(`group_id`, `subgroup_id?`).
- **Geo Query:** PostGIS 기반 반경 검색/거리 정렬 쿼리.
- **Soft Delete:** `deleted_at`이 null이 아닌 row는 조회에서 제외.

<br>

<br>

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| `v1.0` | 2026.01.13 | Backend Team | 문서 초안 작성 | - |
