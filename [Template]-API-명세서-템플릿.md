| 항목 | 내용 |
|---|---|
| 문서 제목 | API 설계 컨벤션 / 공통 규약 가이드 |
| 문서 목적 | 본 문서는 Tasteam 서비스의 API 설계 및 구현 시 공통으로 준수해야 할 규약을 정의하여, <br> 일관된 인터페이스 제공과 유지보수 비용 절감을 목적으로 한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.07 |
| 최종 수정일 | 2026.01.07 |
| 문서 버전 | v1.0 |

---

# **[1] 공통 규약**

<!--
이 섹션에 무엇을 작성하나요?
- 프로젝트/서비스 전체에서 공통으로 적용되는 API 계약 규칙을 정리합니다.
- 각 API 상세 섹션에는 “공통 규약을 따른다”는 전제 하에, 해당 API에서 달라지는 점만 적습니다.

주의할 점
- 프론트가 그대로 구현할 수 있게 “형식/예시”를 넣습니다.
-->

## **[1-1] 기본 정보**

| 항목 | 내용 |
|---|---|
| Base URL | `<환경별 Base URL>` |
| API Prefix | `/api/v1` |
| API 문서(공통) | `[API 공통 컨벤션 문서](../../프로젝트%20정의서/API/API%20공통%20컨벤션%20문서.md)` |

## **[1-2] 인증/인가**

<!--
(선택) 프로젝트에서 사용하는 인증 방식만 남기고 나머지는 삭제합니다.
상세 규약은 “API 공통 컨벤션 문서”를 참고합니다.
-->

- **인증 방식:** `Authorization: Bearer {accessToken}`
- **권한 표기:** `PUBLIC / USER / ADMIN`
- **토큰 전달(예시, 선택)**
  - Header: `Authorization: Bearer {accessToken}`
  - Cookie: `{cookieName}={value}`

## **[1-3] 공통 Headers**

| 이름 | 필수 | 예시 | 설명 |
|---|---:|---|---|
| `Content-Type` | 선택 | `application/json; charset=utf-8` | 요청 본문이 JSON인 경우 |
| `Authorization` | 선택 | `Bearer {accessToken}` | 인증이 필요한 경우 |
| `X-Request-Id` | 선택 | `<uuid>` | 추적용(있다면) |

## **[1-4] 데이터 타입/포맷**

| 항목 | 규칙 | 예시 |
|---|---|---|
| 날짜/시간 | RFC3339 UTC 사용: `YYYY-MM-DDTHH:mm:ssZ`, 화면 표시는 클라이언트 변환 | `2026-01-15T10:00:00Z` |
| ID | 숫자형 PK는 응답에 그대로 노출 가능 (`id: number`) | `123` |
| Boolean | `true/false` | `true` |

## **[1-5] 공통 응답 포맷**

<!--
(선택) 프로젝트가 공통 래퍼를 쓰면 그 규격으로 고정합니다.
상세 규약은 “API 공통 컨벤션 문서”를 참고합니다.
-->

### 성공 응답(예시)

```json
{
  "data": {}
}
```

### 에러 응답(예시)

```json
{
  "code": "INVALID_REQUEST",
  "message": "요청 값이 올바르지 않습니다.",
  "errors": []
}
```

**에러 응답 필드(공통)**

| 필드 | 타입 | Nullable | 설명 |
|---|---|---:|---|
| `code` | string | N | 에러 코드 |
| `message` | string | N | 사용자 표시/디버깅 메시지 |
| `errors[]` | array | Y | 필드 단위 에러 목록(있다면) |

## **[1-6] 페이지네이션(선택)**

<!--
(선택) 프로젝트 표준이 있으면 한 방식으로 고정합니다.
상세 규약은 “API 공통 컨벤션 문서”를 참고합니다.
-->

- **방식:** `cursor` (기본), `page` (필요 시)
- **Query Params:** `cursor, size` 또는 `page, size`
- **응답:** `data + page(nextCursor/size/hasNext)` 또는 `data + page(page/size/totalPages/totalElements)`

## **[1-7] 에러 코드(공통)**

| HTTP Status | code | 의미(요약) |
|---:|---|---|
| 400 | `INVALID_REQUEST` | 유효성 검증 실패 |
| 401 | `UNAUTHORIZED` | 인증 필요/실패 |
| 403 | `FORBIDDEN` | 권한 없음 |
| 404 | `*_NOT_FOUND` | 리소스 없음 |
| 409 | `*_CONFLICT` / `DUPLICATE_*` | 비즈니스 충돌/중복 |
| 429 | `TOO_MANY_REQUESTS` | 요청 제한 |
| 500 | `INTERNAL_SERVER_ERROR` | 서버 오류 |

---

# **[2] API 목록**

<!--
이 섹션에 무엇을 작성하나요?
- 이 문서에서 다루는 API들을 한 번에 탐색할 수 있도록 목차를 제공합니다.
- 항목에는 “API 이름 + METHOD/PATH”를 같이 적습니다.
-->

- `<API 링크>`

---

# **[3] API 상세**

<!--
이 섹션에 무엇을 작성하나요?
- 아래 템플릿 블록을 API 개수만큼 복사해 작성합니다.
-->

## **[3-1] <API 이름> (<METHOD> <PATH>)**

<!--
이 섹션에 무엇을 작성하나요?
- 클라이언트가 바로 호출/처리할 수 있도록 계약을 명확히 적습니다.
-->

| 항목 | 내용 |
|---|---|
| 설명 | `<한 문장 설명>` |
| Method | `<GET/POST/PATCH/DELETE>` |
| Path | `<PATH>` |
| 인증 | `<PUBLIC/USER/ADMIN>` |
| Rate Limit(선택) | `<예: 10 req/min>` |
| 관련 화면/기획(선택) | `<링크>` |

### 요청(Request)

#### Path Parameters(선택)

| 이름 | 타입 | 필수 | 설명 | 예시 |
|---|---|---:|---|---|
| `<param>` | `<type>` | Y | `<설명>` | `<예시>` |

#### Query Parameters(선택)

| 이름 | 타입 | 필수 | 기본값 | 제약 | 설명 | 예시 |
|---|---|---:|---|---|---|---|
| `<param>` | `<type>` | Y/N | `<없음/값>` | `<min/max/enum/regex>` | `<설명>` | `<예시>` |

#### Headers(선택)

| 이름 | 타입 | 필수 | 설명 | 예시 |
|---|---|---:|---|---|
| `<header>` | `<type>` | Y/N | `<설명>` | `<예시>` |

#### Cookies(선택)

| 이름 | 타입 | 필수 | 설명 | 예시 |
|---|---|---:|---|---|
| `<cookie>` | `<type>` | Y/N | `<설명>` | `<예시>` |

#### Request Body(선택)

- content-type: `application/json`

| 필드 | 타입 | 필수 | 기본값 | 제약 | 설명 | 예시 |
|---|---|---:|---|---|---|---|
| `<field>` | `<type>` | Y/N | `<없음/값>` | `<min/max/enum/regex>` | `<설명>` | `<예시>` |

### 요청 예시

```
<METHOD> <PATH>
Authorization: Bearer <accessToken>
Content-Type: application/json

{}
```

### 응답(Response)

#### 성공 응답

| HTTP Status | 조건 | 비고 |
|---:|---|---|
| 200 | `<성공 조건>` | `<Response Body 포함>` |
| 201 | `<생성 성공 조건>` | `<Location 헤더 여부(선택)>` |
| 204 | `<본문 없음 성공 조건>` | `<Response Body 없음>` |

#### Response Headers(선택)

| 이름 | 값 | 설명 |
|---|---|---|
| `<header>` | `<value>` | `<설명>` |

#### Response Body(200/201인 경우)

| 필드 | 타입 | Nullable | 설명 | 예시 |
|---|---|---:|---|---|
| `data` | object | N | `<응답 데이터>` | `{}` |

```json
{
  "data": {}
}
```

### 응답 예시(에러, 선택)

```json
{
  "code": "INVALID_REQUEST",
  "message": "요청 값이 올바르지 않습니다.",
  "errors": [
    {
      "field": "email",
      "reason": "invalid format"
    }
  ]
}
```

#### 에러 응답

| HTTP Status | code | 발생 조건 |
|---:|---|---|
| 400 | `INVALID_REQUEST` | `<유효성 실패 조건>` |
| 401 | `UNAUTHORIZED` | `<인증 실패 조건>` |

---

# **[4] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| `<v1.0>` | `<YYYY.MM.DD>` | `<작성자> - <포지션>` | `<문서 초안 작성>` | `<-` |
