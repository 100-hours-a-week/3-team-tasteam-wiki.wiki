## 0. 공통 베이스

- Base URL: `/api/v1`
- Content-Type: `application/json; charset=utf-8`
- Auth Header: `Authorization: Bearer {accessToken}`
- 시간: ISO-8601, UTC 또는 서비스 표준 TZ(+09:00)로 통일(문서에 고정 명시)
- ID: 숫자형 PK는 응답에 그대로 노출 가능 (`id: number`)

---

# 1. HTTP Method 규약

| Method | 규약 |
| --- | --- |
| GET | 서버 상태 변경 금지, 캐시 가능(정책에 따름) |
| POST | 비멱등, 새 리소스 생성 또는 작업 생성 |
| PUT | 리소스 “전체 상태 교체” (부분 업데이트 목적 사용 금지) |
| PATCH | 전달된 필드만 변경 (JSON Merge Patch, RFC7396 해석) |
| DELETE | 리소스 제거 (Soft delete는 도메인 규칙으로 허용) |

---

# 2. 응답 포맷 표준

## 2.1 단건/비목록 응답 (200)

```json
{
"data":{}
}
```

## 2.2 생성 응답 (201)

- 원칙: 생성된 리소스의 식별자 반환

```json
{
	"data":{
		"id":123
	}
}
```

## 2.3 본문 없는 성공 (204)

- 삭제/상태변경/토큰폐기 등: `204 No Content`

---

# 3. 에러 응답 표준

## 3.1 기본 에러 포맷

```json
{
	"code":"USER_NOT_FOUND",
	"message":"User does not exist",
	"detail":{
		"userId":123
	}
}
```

## 3.2 Validation 에러 확장 포맷

- `400` + `code=INVALID_REQUEST` 고정

```json
{
"code":"INVALID_REQUEST",
"message":"Validation failed",
	"errors":[
		{"field":"email","reason":"INVALID_FORMAT"},
		{"field":"size","reason":"OUT_OF_RANGE"}
	]
}
```

## 3.3 Status vs Business Error 분리 원칙

- HTTP Status: 프로토콜/리소스 상태
- error.code: 도메인 의미

| 상황 | Status | code |
| --- | --- | --- |
| 리소스 없음 | 404 | *_NOT_FOUND |
| 권한 없음 | 403 | FORBIDDEN / *_NOT_ALLOWED |
| 인증 실패 | 401 | UNAUTHORIZED |
| 비즈니스 충돌 | 409 | *CONFLICT / DUPLICATE* |
| 검증 실패 | 400 | INVALID_REQUEST |

---

# 4. 조회 API 규약 (Pagination / Sorting / Filtering / Search)

## 4.1 Pagination

- **목록 조회 API는 반드시 Pagination 사용** (전체 반환 금지)

### 4.1.1 기본: Cursor 기반 (무한 스크롤 UI 표준)

- 본 프로젝트 UI 대부분이 무한 스크롤이므로 **기본은 Cursor 기반**을 표준으로 채택

```
GET /api/v1/reviews?cursor=...&size=10
```

규칙:

- `size`: 기본 10, 최대 100
- `cursor`: 서버가 발급한 opaque 값(클라 조작 금지)
- page 방식과 혼용 금지

### 4.1.2 Page 기반 (관리자/백오피스 등 필요 시)

```
GET /api/v1/admin/users?page=1&size=20
```

규칙:

- page는 1부터 시작
- `totalCount` 제공 여부는 API별로 문서에 명시(기본은 미제공)

## 4.2 목록 응답 포맷 표준

Cursor 기반:

```json
{
	"data":[],
	"page":{
		"nextCursor":"opaque",
		"size":10,
		"hasNext":true
	}
}
```

## 4.3 Sorting 규약

- **단일 sort만 허용**

```
GET /api/v1/reviews?sort=createdAt,desc
```

- 기본 정렬은 API 문서에 반드시 명시
- 실무적으로 Cursor 페이징과 함께 사용할 경우, 커서 기준 컬럼과 정렬 컬럼의 정합성을 보장해야 함(예: `createdAt desc, id desc`를 내부 기준으로 사용하되, 외부 파라미터는 단일만 노출)

## 4.4 Filtering 규약

- Query Param 기반, 의미가 명확한 이름 사용
- 금지: `type=1`, JSON 문자열 필터

예:

- `status=ACTIVE`
- `createdFrom=2025-01-01&createdTo=2025-01-31`
- `isDeleted=false`

## 4.5 Search 분리 기준

- 단순 조건: `GET /resources`
- 복잡 조건 조합/DSL: `POST /resources/search`

---

# 5. PUT / PATCH 규약

## 5.1 PUT (전체 교체)

- 리소스 전체 상태를 전달
- 누락 필드는 null/초기화로 간주
- 부분 수정 목적 사용 금지

## 5.2 PATCH (부분 수정)

- JSON Merge Patch 스타일
- 전달된 필드만 변경
- 필드 삭제는 `null`

예:

```json
{
	"nickname":"kim",
	"profileImageUrl":null
}
```

---

# 6. Idempotency 규약 (우선순위 낮음)

대상(원칙):

- 결제/주문/외부 연동
- “클릭 중복”이 치명적인 생성형 POST
- 본 서비스에서는: **리뷰 생성, 그룹 가입, 서브그룹 가입/생성, 이미지 업로드(선택)** 등에 적용 권장

헤더:

```
Idempotency-Key: {uuid}
```

규칙:

- 동일 키는 동일 결과 반환
- TTL 예: 24시간(문서에 명시)
- 서버에서 결과 캐싱/락 처리

---

# 7. 캐시 규약 (GET)

## 7.1 기본

- 개인화 데이터(예: `/me/**`)는:

```
Cache-Control:no-store
```

## 7.2 ETag (선택)

- 변경 없으면 `304 Not Modified`
- 단건 리소스에 우선 적용, 목록은 선택 적용

---

# 8. 비동기 작업 규약 (필요 시)

장시간 작업:

- 생성 요청: `202 Accepted`
- 상태 조회: `GET /{jobId}`

예:

```
POST /api/v1/reports
202 Accepted
Location: /api/v1/reports/{jobId}
```

---

# 9. 인증 / 보안 규약

- 외부 API: JWT/OAuth2
- Refresh Token은 DB 저장 (`auth_refresh_token`)
- 내부/외부 구분:
    - 외부: `/api/v1/**`
    - 내부: `/internal/**` (운영/배치/관리자 등)

---

# 10. 기존 설계 문서에 대한 “필수 반영 변경점”

아래는 지금까지 작성된 API들에 대해, 본 명세로 인해 **반드시 통일/수정해야 하는 항목**입니다.

## 10.1 Pagination 응답 통일

- 모든 목록 API 응답은 다음 중 하나로 통일
    - Cursor: `data + page(nextCursor,size,hasNext)`
    - Page: `data + page(page,size,totalCount?)`
- 기존에 `page: { nextCursor }`만 있던 응답은 `size, hasNext`를 포함하도록 정규화

## 10.2 Error 응답 통일

- 모든 에러는 `code, message, detail`(옵션) 형태
- Validation은 `INVALID_REQUEST + errors[]` 사용

## 10.3 PATCH 규약 적용

- 프로필 수정 등 부분 수정은 `PATCH` 유지하되, **null 삭제 semantics**를 문서에 명시

## 10.4 Idempotency-Key 적용 대상 명시

- 다음 POST에 Idempotency-Key “권장/필수” 정책을 문서에 포함
    - `POST /restaurants/{id}/reviews` (권장~필수)
    - `POST /groups/{id}/join/**` (권장)
    - `POST /groups/{id}/subgroups` (권장)
    - `POST /subgroups/{id}/members` (권장)
    - 업로드 API는 선택(중복 업로드 허용 정책에 따라)

## 10.5 Cache-Control 정책 명시

- `/me/**`: `no-store`
- 공용 조회(예: 식당 상세): ETag 선택 적용 가능

---

# 11. (권고) 표준 엔벨로프/필드 네이밍

- 필드 네이밍: `camelCase` 고정
- boolean: `isXxx`
- 시간: `createdAt`, `updatedAt`, `deletedAt`, `joinedAt`, `leftAt`
- 리스트: 복수형 키 사용 (`imageUrls`, `subgroups`)