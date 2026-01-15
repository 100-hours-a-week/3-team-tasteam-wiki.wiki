| 항목 | 내용 |
|---|---|
| 문서 제목 | 음식점+리뷰(Restaurant+Review) 테크 스펙 |
| 문서 목적 | 음식점 조회(주변/상세) 및 리뷰 작성/조회/삭제 기능과, 리뷰 작성 이벤트 기반 알림 생성 정책의 요구사항·데이터 모델 <br> ·API 계약·처리 흐름을 정의하여 구현/리뷰/테스트 기준으로 활용한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.15 |
| 문서 버전 | v1.1 |

<br>

# 음식점+리뷰(Restaurant+Review) - BE 테크스펙

---

# **[1] 배경 (Background)**

## **[1-1] 프로젝트 목표 (Objective)**

사용자가 현재 위치 기반으로 음식점을 탐색하고, 음식점 상세에서 리뷰를 확인하며, 그룹/하위그룹 컨텍스트로 리뷰를 작성/삭제할 수 있는 핵심 탐색·콘텐츠 흐름을 제공한다.

- **핵심 결과 (Key Result) 1:** 음식점 목록(`GET /api/v1/restaurants`) 조회 p95 `TBD`ms 달성(위치 기반)
- **핵심 결과 (Key Result) 2:** 음식점 상세(`GET /api/v1/restaurants/{restaurantId}`) 조회 p95 `TBD`ms 달성
- **핵심 결과 (Key Result) 3:** 리뷰 작성/삭제 5xx 비율 `TBD`% 이하 + 409/403 급증 알람 운영
- **핵심 결과 (Key Result) 4:** (알림) 리뷰 작성 → 인앱 알림 생성 p95 `TBD`s 달성 + 누락/중복률 `TBD`% 이하

<br>

## **[1-2] 문제 정의 (Problem)**

- 위치 기반 목록은 PostGIS 거리 계산이 포함되어 인덱스/쿼리 패턴이 없으면 성능이 급격히 악화된다.
- 리뷰는 “작성 주체(회원) + 컨텍스트(그룹/하위그룹)” 권한 검증이 필수이며, 누락 시 데이터 무결성이 쉽게 깨진다.
- 이미지/키워드/AI 요약처럼 다중 조합 데이터가 포함되어, N+1/과도한 조인으로 상세 조회 비용이 커지기 쉽다.
- 리뷰가 그룹/하위그룹 활동 단위로 쓰이는 경우 “새 리뷰 알림”이 없으면 재방문/참여율이 떨어지고, 반대로 정책이 없으면 알림 스팸/중복이 발생한다.

<br>

## **[1-3] 가설 (Hypothesis)**

음식점 조회의 표준 쿼리(거리/페이징)와 리뷰 작성의 권한/정합성 규칙, 그리고 리뷰 이벤트 기반 알림 생성 규칙을 한 문서로 고정하면 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.

<br>

---

# **[2] 목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 검색어 저장/최근 검색어(`search helper` 도메인)
- 찜 등록/삭제/목록(회원(Member) 도메인)
- AI 추천 생성 파이프라인/학습/배치(`ai_restaurant_*`의 “생성 로직” 자체)
- 채팅 실시간/채팅 알림 트리거(채팅 도메인)
- 알림 발송 파이프라인(FCM/Email/SMS) 상세 구현(알림 도메인에서 다룸)
- 관리자용 음식점 생성/운영 백오피스 UI

<br>

---

# **[3] 설계 및 기술 자료 (Architecture and Technical Documentation)**

- API Prefix: `/api/v1` (기본, 단 일부 API는 예외가 있을 수 있음 — `API 명세서` 기준)
- 인증: `Authorization: Bearer {accessToken}`
- 모듈 경계(권장)
  - `Restaurant` 모듈: 음식점 조회/관리(내부) + 음식점 읽기 모델(AI 요약/이미지/카테고리)
  - `Review` 모듈: 리뷰 작성/조회/삭제 + 음식점 리뷰 목록
  - `Review` → `Restaurant` 단방향 의존(존재/조회), 반대 방향 유스케이스 호출 금지
- 알림 연계(고도화 범위)
  - 트리거: 리뷰 작성 성공(201) 시 “리뷰 작성 알림” 생성
  - 저장: 수신자별 `notification` row 생성(인앱 알림 단일 진실)
  - 전송: PUSH는 알림 도메인 파이프라인에서 best-effort(토큰/선호도 기반)

## **[3-1] 데이터베이스 스키마 (ERD)**

- ERD/DDL 소스: `프로젝트 정의서/ERD/SQL.sql`

**주요 테이블 요약**

| 테이블 | 설명 | 비고 |
|---|---|---|
| `restaurant` | 음식점 기본 정보 + 위치 | `location=geometry(Point,4326)`, soft delete(`deleted_at`) |
| `restaurant_address` | 주소 상세 | FK `restaurant_id -> restaurant.id` |
| `restaurant_food_category` | 음식점-카테고리 매핑 | FK `restaurant_id`, `food_category_id` |
| `restaurant_image` | 음식점-이미지 매핑 | 대표 이미지 `sort_order` |
| `image` | 업로드 이미지 메타 | Upload 도메인 연계, `status=PENDING|ACTIVE|DELETED` |
| `review` | 리뷰 | FK `restaurant_id`, `member_id`, `group_id`, `subgroup_id`, soft delete |
| `review_keyword` | 리뷰-키워드 매핑 | FK `review_id`, `keyword_id` |
| `keyword` | 키워드 사전 | enum 타입(방문목적/동행/웨이팅/긍정요소) |
| `review_image` | 리뷰-이미지 매핑 | 대표 이미지 `sort_order` |
| `notification` | (알림 도메인) 인앱 알림 | 리뷰 알림 생성 시 사용 |

**인덱스/제약(권장, DDL 미기재)**

- 음식점 조회(Geo)
  - `GIST(restaurant.location)`
  - (선택) `WHERE deleted_at is null` partial index
- 음식점 이미지
  - `restaurant_image(restaurant_id, sort_order)` (대표 이미지 선택)
- 리뷰
  - `review(restaurant_id, created_at desc, id desc)` (음식점 리뷰 목록 커서)
  - `review(member_id, created_at desc, id desc)` (마이페이지 연계)
  - (정책) “중복 리뷰 금지”가 필요하면 `UNIQUE(restaurant_id, member_id, group_id, subgroup_id)` (soft delete 고려 필요)
- 리뷰 키워드/이미지
  - `UNIQUE(review_keyword.review_id, review_keyword.keyword_id)`
  - `review_image(review_id, sort_order)`
- 알림(리뷰 알림 고도화 연계)
  - (권장) `notification(member_id, created_at, id)` 또는 `notification(member_id, id)`
  - (권장) 중복 방지를 위해 `event_key`(예: `REVIEW_CREATED:{reviewId}`) 도입 + `UNIQUE(member_id, event_key)` (알림 도메인과 합의 필요)

<br>

## **[3-2] API 명세 (API Specifications)**

- **목차:**
  - [음식점 단건 조회 (GET /api/v1/restaurants/{restaurantId})](#음식점-단건-조회)
  - [음식점 목록 조회 (GET /api/v1/restaurants)](#음식점-목록-조회)
  - [음식점 리뷰 목록 조회 (GET /api/v1/restaurants/{restaurantId}/reviews)](#음식점-리뷰-목록-조회)
  - [음식점 작성(내부) (POST /api/v1/restaurants)](#음식점-작성내부)
  - [음식점 수정(내부) (PATCH /api/v1/restaurants/{restaurantId})](#음식점-수정내부)
  - [음식점 삭제(내부) (DELETE /api/v1/restaurants/{restaurantId})](#음식점-삭제내부)
  - [리뷰 작성 (POST /api/v1/restaurants/{restaurantId}/reviews)](#리뷰-작성)
  - [리뷰 단건 조회 (GET /api/v1/reviews/{reviewId})](#리뷰-단건-조회)
  - [리뷰 삭제 (DELETE /api/v1/reviews/{reviewId})](#리뷰-삭제)
  - [리뷰 작성 알림(이벤트)](#리뷰-작성-알림이벤트)

<br>

---

### **음식점 단건 조회**

- **API 명세:**
  - `GET /api/v1/restaurants/{restaurantId}`
  - API 문서 링크: [API 명세서(3-8)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-8)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number (필수)
    - **Headers(선택):**
      - `Authorization`: string (필수) - `Bearer {accessToken}`
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.name`: string
      - `data.address`: string
      - `data.location.latitude`: number
      - `data.location.longitude`: number
      - `data.distanceMeter`: number
      - `data.foodCategories[]`: array(string)
      - `data.businessHours[]`: array(object)
      - `data.images[]`: array(object)
      - `data.isFavorite`: boolean
      - `data.recommendStat`: object
      - `data.aiSummary`: string | null
      - `data.aiFeatures`: string | null
      - `data.createdAt`: string (ISO-8601)
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      {
        "data": {
          "id": 10,
          "name": "판교 버거킹",
          "address": "경기 성남시 분당구 대왕판교로 660",
          "location": { "latitude": 37.395, "longitude": 127.11 },
          "distanceMeter": 870,
          "foodCategories": ["패스트푸드", "햄버거"],
          "businessHours": [{ "day": "MON", "open": "09:00", "close": "22:00" }],
          "images": [{ "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." }],
          "isFavorite": true,
          "recommendStat": { "recommendedCount": 78, "notRecommendedCount": 12, "positiveRatio": 87 },
          "aiSummary": "가성비가 좋고....",
          "aiFeatures": "주변 음식점 대비...",
          "createdAt": "2025-12-01T10:15:00Z",
          "updatedAt": "2026-01-12T11:20:00Z"
        }
      }
      ```
  - **처리 로직(요약):**
    1. 인증(access token) 검증
    2. `restaurant` 조회(`deleted_at is null`)
    3. 주소/카테고리/이미지/AI 요약 조합
    4. 200 반환
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 목록 조회**

- **API 명세:**
  - `GET /api/v1/restaurants`
  - API 문서 링크: [API 명세서(3-9)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-9)
- **권한:**
  - `PUBLIC` (Authorization 선택)
- **구현 상세:**
  - **요청**
    - **Query Params**
      - `latitude`: number (필수) - 위도
      - `longitude`: number (필수) - 경도
      - `cursor`: string (선택) - 커서(opaque)
      - `size`: number (선택, 기본값: 10, 제약: 1~100)
      - `category`: string (선택)
    - **Headers(선택):**
      - `Authorization`: string (선택) - `Bearer {accessToken}`
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data[]`: array
        - `id`: number
        - `name`: string
        - `address`: string
        - `distanceMeter`: number
        - `foodCategories[]`: array(string)
        - `thumbnailImage.id`: string
        - `thumbnailImage.url`: string
      - `page.nextCursor`: string
      - `page.size`: number
      - `page.hasNext`: boolean
    - 예시(JSON)
      ```json
      {
        "data": [
          {
            "id": 10,
            "name": "판교 버거킹",
            "address": "경기 성남시 분당구",
            "distanceMeter": 870,
            "foodCategories": ["패스트푸드"],
            "thumbnailImage": { "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." }
          }
        ],
        "page": { "nextCursor": "opaque...", "size": 10, "hasNext": true }
      }
      ```
  - **처리 로직(요약):**
    1. 좌표 검증(범위/형식)
    2. PostGIS 반경/거리 정렬 기반 목록 조회 + 썸네일 1장 조합
    3. 200 반환(`data + page`)
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 리뷰 목록 조회**

- **API 명세:**
  - `GET /api/v1/restaurants/{restaurantId}/reviews`
  - API 문서 링크: [API 명세서(3-10)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-10)
- **권한:**
  - `PUBLIC` (Authorization 선택)
- **명세 이슈(참고):** 성공 status가 201로 표기되어 있으나, 목록 조회는 200이 표준이다.
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number (필수)
    - **Query Params(선택):**
      - `cursor`: string (선택) - 커서(opaque)
      - `size`: number (선택, 기본값: 10, 제약: 1~100)
  - **응답**
    - status: `200` *(권장)* / `201` *(API 명세서 표기)*
    - body 스키마(요약)
      - `data[]`: array
        - `id`: number
        - `author.nickname`: string
        - `contentPreview`: string
        - `isRecommended`: boolean
        - `keywords[]`: array(string)
        - `thumbnailImage.id`: string
        - `thumbnailImage.url`: string
        - `createdAt`: string (ISO-8601)
      - `page.nextCursor`: string
      - `page.size`: number
      - `page.hasNext`: boolean
    - 예시(JSON)
      ```json
      {
        "data": [
          {
            "id": 555,
            "author": { "nickname": "user123" },
            "contentPreview": "리뷰 내용 ...",
            "isRecommended": true,
            "keywords": ["가성비", "점심"],
            "thumbnailImage": { "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." },
            "createdAt": "2026-01-12T13:10:00Z"
          }
        ],
        "page": { "nextCursor": "opaque...", "size": 10, "hasNext": true }
      }
      ```
  - **처리 로직(요약):**
    1. `restaurant` 존재 확인(`deleted_at is null`)
    2. `review` 커서 기반 조회(`restaurant_id`, `deleted_at is null`)
    3. 작성자/키워드/썸네일 조합(batch 조회)
    4. 반환(`data + page`)
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 작성(내부)**

- **API 명세:**
  - `POST /api/v1/restaurants`
  - API 문서 링크: [API 명세서(3-11)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-11)
- **권한:**
  - `USER` (내부 API이므로 `ADMIN` 전환 필요 여부는 Open Questions)
- **명세 이슈(참고):** request field 오탈자(`businissHoures`) 및 이미지 ID 타입(UUID string vs `image.id` BIGINT) 불일치.
- **구현 상세:**
  - **요청**
    - **Headers(선택):**
      - `Authorization`: string (필수) - `Bearer {accessToken}`
      - `Content-Type`: string (필수) - `application/json; charset=utf-8`
    - **Request Body**
      - content-type: `application/json`
      - 스키마(필드 정의, API 명세서 기준)
        - `name`: string (필수)
        - `address.text`: string (필수)
        - `address.sido`: string (필수)
        - `address.sigungu`: string (필수)
        - `address.postalCode`: string (필수)
        - `location.latitude`: number (필수)
        - `location.longitude`: number (필수)
        - `foodCategoryIds[]`: array(number) (선택)
        - `imageIds[]`: array(string) (선택)
        - `businessHours[]`: array(object) (선택)
      - 예시(JSON)
        ```json
        {
          "name": "판교 버거킹",
          "address": {
            "text": "경기 성남시 분당구 대왕판교로 660",
            "sido": "경기",
            "sigungu": "성남시 분당구",
            "postalCode": "13524"
          },
          "location": { "latitude": 37.395, "longitude": 127.11 },
          "foodCategoryIds": [1, 3],
          "imageIds": ["a3f1c9e0-7a9b..."],
          "businessHours": [{ "day": "MON", "open": "09:00", "close": "22:00" }]
        }
        ```
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.createdAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      { "data": { "id": 987, "createdAt": "2026-01-10T15:10:30Z" } }
      ```
  - **처리 로직(요약):**
    1. 인증/권한 확인
    2. `restaurant`/`restaurant_address` 생성 + 카테고리/이미지 매핑 저장
    3. 200 반환
- **트랜잭션 관리:** `restaurant` + 연관 매핑 생성 단일 트랜잭션
- **동시성/멱등성(필요시):** 중복 생성 방지 정책(유니크/검증) 확정 필요(Open Questions)
- **에러 코드(주요, API 명세서 기준):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 수정(내부)**

- **API 명세:**
  - `PATCH /api/v1/restaurants/{restaurantId}`
  - API 문서 링크: [API 명세서(3-12)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-12)
- **권한:**
  - `USER` (내부 API이므로 `ADMIN` 전환 필요 여부는 Open Questions)
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number (필수)
    - **Headers(선택):**
      - `Authorization`: string (필수) - `Bearer {accessToken}`
      - `Content-Type`: string (필수) - `application/json; charset=utf-8`
    - **Request Body**
      - content-type: `application/json`
      - 스키마(필드 정의, API 명세서 기준)
        - `name`: string (선택)
        - `address`: object (선택)
        - `location`: object (선택)
        - `foodCategoryIds[]`: array(number) (선택)
        - `imageIds[]`: array(string) (선택)
        - `businessHours[]`: array(object) (선택)
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.createdAt`: string (ISO-8601)
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      {
        "data": {
          "id": 987,
          "createdAt": "2026-01-10T15:10:30Z",
          "updatedAt": "2026-01-10T16:40:00Z"
        }
      }
      ```
  - **처리 로직(요약):**
    1. 인증/권한 확인
    2. `restaurant` 조회(`deleted_at is null`) 후 변경값 검증
    3. `restaurant` update + 매핑 갱신
    4. 200 반환
- **트랜잭션 관리:** `restaurant` update(+ 연관 매핑 갱신) 단일 트랜잭션
- **동시성/멱등성(필요시):** 동일 요청 반복은 멱등(마지막 값 유지)
- **에러 코드(주요, API 명세서 기준):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 삭제(내부)**

- **API 명세:**
  - `DELETE /api/v1/restaurants/{restaurantId}`
  - API 문서 링크: [API 명세서(3-13)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-13)
- **권한:**
  - `USER` (내부 API이므로 `ADMIN` 전환 필요 여부는 Open Questions)
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number (필수)
    - **Headers(선택):**
      - `Authorization`: string (필수) - `Bearer {accessToken}`
  - **응답**
    - status: `204`
    - body: 없음
  - **처리 로직(요약):**
    1. 인증/권한 확인
    2. soft delete: `deleted_at=now()`, `updated_at=now()`
    3. 204 반환
- **트랜잭션 관리:** `restaurant` update(soft delete) 단일 트랜잭션
- **동시성/멱등성(필요시):** 중복 삭제 요청은 204(멱등) vs 404 정책 확정(Open Questions)
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 작성**

- **API 명세:**
  - `POST /api/v1/restaurants/{restaurantId}/reviews`
  - API 문서 링크: [API 명세서(3-14)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-14)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청(요약):**
    - path: `restaurantId`
    - body: `groupId`, `subgroupId?`, `content?`, `isRecommended`, `keywordIds?`, `imageIds?`
  - **요청(상세, API 명세서 기준):**
    - **Path Params**
      - `restaurantId`: number (필수)
    - **Request Body**
      - content-type: `application/json`
      - 스키마(필드 정의)
        - `restaurantId`: number (선택) - path와 중복(명세 예시 기준)
        - `groupId`: number (선택)
        - `subgroupId`: number (선택)
        - `content`: string | null (선택)
        - `isRecommended`: boolean (필수)
        - `keywordIds[]`: array(number) (선택)
        - `imageIds[]`: array(string) (선택)
      - 예시(JSON)
        ```json
        {
          "restaurantId": 10,
          "groupId": 1,
          "subgroupId": 1,
          "content": "리뷰 내용 ...",
          "isRecommended": true,
          "keywordIds": [3, 7, 12],
          "imageIds": ["a3f1c9e0-7a9b...", "b92d77c4-12a2..."]
        }
        ```
  - **응답**
    - status: `201`
    - body 스키마(요약)
      - `data.id`: number
      - `data.createdAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      { "data": { "id": 987, "createdAt": "2026-01-10T15:10:30Z" } }
      ```
  - **처리 로직(고도화 포함):**
    1. 인증(access token) 검증
    2. `restaurant` 존재 확인(`deleted_at is null`)
    3. 리뷰 작성 권한 확인
       - `group_member`: `member_id=me and group_id=:groupId and deleted_at is null`
       - `subgroupId`가 있으면 `subgroup_member`: `member_id=me and subgroup_id=:subgroupId and deleted_at is null`
    4. 입력 검증(길이/배열 크기/ID 존재)
    5. `review` insert
    6. (선택) `review_keyword` bulk insert
    7. (선택) `review_image` bulk insert + `sort_order` 부여
    8. (알림 고도화) “리뷰 작성 알림” 생성
       - 조건: `subgroupId`가 존재하는 리뷰(그룹 활동 컨텍스트)만 기본 트리거(정책은 Open Questions)
       - 수신자: `subgroup_member.subgroup_id=:subgroupId and deleted_at is null`의 멤버 중 작성자 제외
       - 생성: 수신자별 `notification` row insert(알림 도메인 DB)
       - 타입: 기본 `NOTICE` (추후 `REVIEW` 타입 신설 여부는 Open Questions)
       - deepLink 예시: `/restaurants/{restaurantId}` 또는 `/restaurants/{restaurantId}?tab=reviews&reviewId={reviewId}`
       - PUSH 전송은 알림 도메인 파이프라인에서 `member_notification_preference`/`push_notification_target`를 기준으로 처리
    9. 201 반환(`data.id`, `createdAt`)
- **트랜잭션 관리:** `review` + 매핑 + (선택) `notification` 생성까지 단일 트랜잭션(권장) 또는 “커밋 후 outbox”(알림 도메인)로 분리(Open Questions)
- **동시성/멱등성(필요시):** 중복 요청 방지(멱등키/event_key)는 Open Questions로 관리
- **에러 코드(주요, API 명세서 기준):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 단건 조회**

- **API 명세:**
  - `GET /api/v1/reviews/{reviewId}`
  - API 문서 링크: [API 명세서(3-15)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-15)
- **권한:**
  - `USER`
- **명세 이슈(참고):**
  - query에 latitude/longitude/cursor/size/category 등이 포함되어 있어, 실제 단건 조회 계약과 불일치 가능성이 있다.
  - 에러 코드에 `FAVORITE_ALREADY_EXISTS`(409) 등이 포함되어 있어 정리 필요(Open Questions).
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `reviewId`: number (필수)
    - **Query Params(선택, API 명세서 기준):**
      - `latitude`: number (필수로 표기되어 있음)
      - `longitude`: number (필수로 표기되어 있음)
      - `cursor`: string (선택)
      - `size`: number (선택, 기본값: 10, 제약: 1~100)
      - `category`: string (선택)
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.restaurant.id`: number
      - `data.restaurant.name`: string
      - `data.author.id`: number
      - `data.author.nickname`: string
      - `data.content`: string | null
      - `data.isRecommended`: boolean
      - `data.keywords[]`: array(string)
      - `data.images[]`: array(object)
      - `data.createdAt`: string (ISO-8601)
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      {
        "data": {
          "id": 555,
          "restaurant": { "id": 10, "name": "판교 버거킹" },
          "author": { "id": 3, "nickname": "user123" },
          "content": "리뷰 내용 ...",
          "isRecommended": true,
          "keywords": ["가성비", "점심식사", "회전율 빠름"],
          "images": [{ "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." }],
          "createdAt": "2026-01-12T13:10:00Z",
          "updatedAt": "2026-01-12T13:10:00Z"
        }
      }
      ```
  - **처리 로직(요약):**
    1. 인증(access token) 검증
    2. `review` 조회(`deleted_at is null`)
    3. 음식점/작성자/키워드/이미지 조합
    4. 200 반환
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `FAVORITE_ALREADY_EXISTS`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 삭제**

- **API 명세:**
  - `DELETE /api/v1/reviews/{reviewId}`
  - API 문서 링크: [API 명세서(3-16)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-16)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `reviewId`: number (필수)
    - **Headers(선택):**
      - `Authorization`: string (필수) - `Bearer {accessToken}`
  - **응답**
    - status: `204`
    - body: 없음
  - **처리 로직(요약):**
    1. 인증(access token) 검증
    2. `review` 조회(`deleted_at is null`)
    3. 작성자 본인 검증(`review.member_id == me`)
    4. soft delete: `deleted_at=now()`, `updated_at=now()`
    5. 204 반환
- **트랜잭션 관리:** `review` update(soft delete) 단일 트랜잭션
- **동시성/멱등성(필요시):** 중복 삭제 요청은 204(멱등) vs 404 정책 확정(Open Questions)
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `REVIEW_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 작성 알림(이벤트)**

> 외부 Webhook이 아니라 내부 이벤트이며, “생성/조회/읽음/푸시 대상/선호도” API는 알림 도메인이 담당한다.

- **관련 API(조회/읽음/선호도/토큰):**
  - 알림 목록: [API 명세서(3-47)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-47)
  - 개별 읽음: [API 명세서(3-48)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-48)
  - 전체 읽음: [API 명세서(3-49)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-49)
  - 미읽음 개수: [API 명세서(3-50)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-50)
  - 선호도 조회/수정: [API 명세서(3-51)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-51), [API 명세서(3-52)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-52)
  - 푸시 토큰 등록: [API 명세서(3-53)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C#user-content-api-53)

<br>

## **[3-3] 도메인 에러 코드(공통 정의)**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | `errors[]` 포함 |
| `UNAUTHORIZED` | 401 | 인증 실패 | no | 공통 |
| `FORBIDDEN` | 403 | 권한 없음 | no | 공통 |
| `RESTAURANT_NOT_FOUND` | 404 | 음식점 없음/삭제됨 | no | soft delete 포함 |
| `REVIEW_NOT_FOUND` | 404 | 리뷰 없음/삭제됨 | no | soft delete 포함 |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 오류 | yes | 관측/알람 |

<br>

## **[3-4] 기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, JPA
- **Database:** PostgreSQL + PostGIS
- **Cache:** Redis(선택: 음식점 목록 캐시/쿼리 캐시)
- **Async/Queue:** Redis Streams(선택: 알림/집계 트리거 outbox가 필요하면 도입)
- **Infrastructure:** AWS(S3, CloudFront)
- **외부 연동:** Upload Domain(image), (선택) AI 서비스, (선택) Notification Domain(푸시)

<br>

---

# **[4] 이외 고려사항들 (Other Considerations)**

## **[4-1] 고려사항 체크리스트(성능/외부연동/정합성/보안)**

- **성능:**
  - 음식점 목록은 PostGIS 기반이므로 `GIST(location)` 인덱스를 전제로 한다.
  - 리뷰 목록/단건 조합은 “리뷰 N개 배치 조회 + 매핑 배치 조회” 패턴으로 고정한다(N+1 금지).
  - 리뷰 작성 알림은 수신자 수가 커질 수 있으므로 batch insert(또는 비동기 파이프라인)로 처리한다.
- **외부 연동(이미지/푸시):**
  - 이미지 URL은 Upload 도메인/CloudFront에 의존한다. `image.status=ACTIVE`만 노출할지 정책을 결정한다.
  - PUSH는 토큰 무효/만료가 필연 → 실패 관측/토큰 정리 정책은 알림 도메인에서 고정한다.
- **데이터 정합성:**
  - 리뷰 삭제는 soft delete이며, 목록/집계는 `deleted_at is null`을 항상 포함해야 한다.
  - 리뷰 작성 권한(그룹/하위그룹 멤버십) 검증을 “필수”로 고정한다.
  - 알림은 중복 생성이 쉬우므로 “event_key 기반 dedupe” 도입 여부를 결정한다(Open Questions).
- **보안:**
  - 내부 API(작성/수정/삭제)는 명세상 `USER`이나, 운영 관리자(`ADMIN`) 전환 여부를 확정해야 한다(Open Questions).
  - 입력 검증 실패는 `INVALID_REQUEST` + `errors[]`로 통일한다.

<br>

## **[4-2] 리스크 및 대응 (Risks & Mitigations)**

- **리스크:** 위치 기반 목록에서 거리 계산/정렬로 p95 악화  
  **제안:** `GIST(location)` + 반경 제한 + 커서/정렬 기준 고정  
  **관측:** p95/p99 + DB slow query -> **대응:** 인덱스/쿼리 개선 (Owner: `@Backend`, Due: `TBD`)

- **리스크:** 리뷰 권한 검증 누락으로 컨텍스트 불일치 데이터 생성  
  **제안:** `group_member/subgroup_member` 존재 검증을 작성 시 필수화  
  **관측:** 403 분포/권한 실패 로그 -> **대응:** 핫픽스(검증 강화) (Owner: `@Backend`, Due: `TBD`)

- **리스크:** 리뷰 작성 알림이 중복/누락될 수 있음(재시도/장애/동시성)  
  **제안:** `event_key` 기반 dedupe + (선택) outbox 패턴 도입(알림 도메인)  
  **관측:** 동일 리뷰에 대한 알림 중복률/누락률 -> **대응:** 파이프라인 재처리/정리 스크립트 (Owner: `@Backend`, Due: `TBD`)

<br>

---

# **[5] 테스트 (Testing)**

- **이 도메인에서 테스트해야 하는 것**
  - 음식점 목록: 좌표 검증 + cursor/size 경계값 + 거리 정렬 성능(쿼리 플랜)
  - 음식점 리뷰 목록: 커서 기반 조회 + 작성자/키워드/이미지 조합(batch) + 빈 목록 처리
  - 리뷰 작성: 멤버십 권한(그룹/하위그룹) 검증 + 저장 + 매핑 저장
  - (알림) 리뷰 작성 성공 시 수신자별 `notification` 생성(작성자 제외) + 중복 방지(event_key 정책 확정 시)
  - 리뷰 삭제: 작성자 본인 검증 + soft delete + 목록에서 제외

<br>

---

# **[6] 함께 논의하고 싶은 내용 (Open Questions)**

1) 리뷰 작성 알림을 어떤 컨텍스트에 생성할까? (`subgroupId` 있는 리뷰만 vs `groupId`까지 확장) (Owner: @Backend+PM, Due: TBD)  
2) 리뷰 알림의 `notificationType`을 무엇으로 할까? (현 스키마: `CHAT|SYSTEM|NOTICE`) → `REVIEW` 타입 신설 필요 여부 (Owner: @Backend, Due: TBD)  
3) 알림 중복 방지: `event_key` 컬럼/유니크를 도입할까, 아니면 중복 허용(단순)으로 둘까? (Owner: @Backend, Due: TBD)  
4) 알림 생성/전송 트랜잭션 경계: 리뷰 트랜잭션 내 `notification`까지 저장 vs 커밋 후 outbox(알림 도메인) (Owner: @Backend, Due: TBD)  
5) 음식점 “내부 API”의 인증이 `USER`로 표기되어 있다. `ADMIN`으로 올릴까? (Owner: @Backend, Due: TBD)  
6) 이미지 ID 타입(UUID string vs BIGINT) 불일치 해결 방안 (Owner: @Backend, Due: TBD)  
7) 음식점 리뷰 목록의 성공 status가 201로 표기되어 있다. 200으로 수정할까? (Owner: @Backend, Due: TBD)

<br>

---

# **[7] 용어 정의 (Glossary)**

- **Geo Query:** PostGIS 기반 반경 검색/거리 정렬 쿼리.
- **Context(컨텍스트):** 리뷰가 속한 그룹/하위그룹 단위 범위(`group_id`, `subgroup_id?`).
- **Soft Delete:** `deleted_at`이 null이 아닌 row는 조회에서 제외.
- **Review Created Notification:** 리뷰 작성 성공 시 수신자에게 생성되는 인앱 알림(선택적으로 PUSH 전송).

<br>

---

# **[8] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.13 | Backend Team | 문서 초안 작성 | - |
| v1.1 | 2026.01.15 | Backend Team | `API 명세서` 기준으로 API 링크/권한 정리 + 리뷰 작성 알림 생성 정책(고도화) 추가 | - |
