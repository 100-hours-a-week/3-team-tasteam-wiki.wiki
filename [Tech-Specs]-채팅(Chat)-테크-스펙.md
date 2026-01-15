| 항목 | 내용 |
|---|---|
| 문서 제목 | 채팅(Chat) 테크 스펙 |
| 문서 목적 | 채팅 메시지 조회/전송 및 읽음 커서 갱신 기능의 요구사항·데이터 모델·API 계약·처리 흐름·운영 기준을 <br> 정의하여 구현/리뷰/테스트 기준으로 활용한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.15 |
| 문서 버전 | v1.2 |

<br>

# 채팅(Chat) - BE 테크스펙

---

# **[1] 배경 (Background)**

## **[1-1] 프로젝트 목표 (Objective)**

서브그룹(Subgroup) 단위의 채팅을 제공하여, 그룹 활동의 실시간 커뮤니케이션을 가능하게 한다.

- **핵심 결과 (Key Result) 1:** 채팅 메시지 목록 조회 p95 `TBD`ms 달성
- **핵심 결과 (Key Result) 2:** 메시지 전송 5xx 비율 `TBD`% 이하
- **핵심 결과 (Key Result) 3:** 읽음 커서 갱신 실패/권한 거부(403) 급증 알람 운영

<br>

## **[1-2] 문제 정의 (Problem)**

- 채팅은 트래픽/동시성이 높아 “목록 페이징, 인덱스, 권한”이 명확하지 않으면 성능/정합성 문제가 발생한다.
- 메시지 전송은 중복 요청(재시도/네트워크 이슈)로 인해 중복 메시지가 쌓일 수 있다.
- 읽음 커서 정책(단조 증가/유효 범위/권한)이 불명확하면 클라이언트와 서버 간 해석 차이가 커진다.

<br>

## **[1-3] 가설 (Hypothesis)**

채팅방 접근 권한(멤버십)과 메시지 조회/전송/읽음 갱신의 DB 변경 지점을 고정하면, 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.

<br>

## **[1-4] 관련 자료**

- [ERD/DDL](프로젝트%20정의서/ERD/SQL.sql)
- [API 명세서](API%20명세서/API_명세서.md)
- [API 인터페이스 공통 규약](API%20명세서/규약/API인터페이스%20공통%20규약.md)
- [확정된 기술/운영 전제](백엔드%20기술%20의사결정%20기록%20/백엔드_기술_결정_요약(확정사항).md)

---

# **[2] 목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 채팅방 생성/삭제/초대/강퇴(채팅방 운영 관리 기능)
- 실시간 전송(WebSocket/SSE) 및 타이핑 인디케이터
- 메시지 수정/삭제(soft delete UI 포함)
- 멀티미디어(이미지/파일) 전송의 “업로드 플로우”(요청/응답 포맷은 Open Questions로 관리)
- 멤버 차단/신고, 금칙어 필터링

<br>

---

# **[3] 설계 및 기술 자료 (Architecture and Technical Documentation)**

- 인증: `Authorization: Bearer {accessToken}`
- API Prefix: `/api/v1` (기본, 단 채팅 API는 `API 명세서` 기준으로 prefix 예외: `/chat-rooms/...`)
- 소유(Owner) 테이블: `chat_room`, `chat_room_member`, `chat_message`, `chat_message_file`
- 의존(검증/조합) 테이블: `member`, `subgroup`, `subgroup_member`

## **[3-1] 데이터베이스 스키마 (ERD)**

- ERD/DDL 소스: `프로젝트 정의서/ERD/SQL.sql`

**주요 테이블 요약**

| 테이블 | 설명 | 비고 |
|---|---|---|
| `chat_room` | 채팅방(서브그룹 단위) | FK `subgroup_id -> subgroup.id`, soft delete(`deleted_at`) |
| `chat_room_member` | 채팅방 참여자 + 읽음 커서 | FK `chat_room_id -> chat_room.id`, `member_id -> member.id`, soft delete(`deleted_at`) |
| `chat_message` | 채팅 메시지 | FK `chat_room_id -> chat_room.id`, `member_id -> member.id(NULL 가능)`, soft delete(`deleted_at`) |
| `chat_message_file` | 메시지 첨부 파일 | FK `chat_message_id -> chat_message.id`, soft delete(`deleted_at`) |

**관계 요약**

| From 테이블 | From 컬럼 | 관계 | To 테이블 | To 컬럼 | 삭제 정책 | 비고 |
|---|---|---|---|---|---|---|
| `chat_room` | `subgroup_id` | `N:1` | `subgroup` | `id` | `RESTRICT(기본)` | DDL에 `ON DELETE` 미기재 |
| `chat_room_member` | `chat_room_id` | `N:1` | `chat_room` | `id` | `RESTRICT(기본)` | DDL에 `ON DELETE` 미기재 |
| `chat_room_member` | `member_id` | `N:1` | `member` | `id` | `RESTRICT(기본)` | DDL에 `ON DELETE` 미기재 |
| `chat_message` | `chat_room_id` | `N:1` | `chat_room` | `id` | `RESTRICT(기본)` | DDL에 `ON DELETE` 미기재 |
| `chat_message` | `member_id` | `N:1` | `member` | `id` | `RESTRICT(기본)` | DDL에 `ON DELETE` 미기재 |
| `chat_message_file` | `chat_message_id` | `N:1` | `chat_message` | `id` | `RESTRICT(기본)` | DDL에 `ON DELETE` 미기재 |

**테이블 정의서**

#### `chat_room`

| 컬럼 | 타입 | Nullable | 키 | 기본값 | 인덱스/제약 | 설명 |
|---|---|---|---|---|---|---|
| `id` | `BIGINT` | N | PK | `SEQUENCE` | `PK_CHAT_ROOM` | 식별자 |
| `subgroup_id` | `BIGINT` | N | FK | - | `FK_subgroup_TO_chat_room_1 -> subgroup.id` | 서브그룹 ID |
| `created_at` | `TIMESTAMP` | N | - | - | - | 생성 시각 |
| `deleted_at` | `TIMESTAMP` | Y | - | - | - | soft delete 시각 |

#### `chat_room_member`

| 컬럼 | 타입 | Nullable | 키 | 기본값 | 인덱스/제약 | 설명 |
|---|---|---|---|---|---|---|
| `id` | `BIGINT` | N | PK | `SEQUENCE` | `PK_CHAT_ROOM_MEMBER` | 식별자 |
| `member_id` | `BIGINT` | N | FK | - | `FK_member_TO_chat_room_member_1 -> member.id` | 참여자(회원) |
| `chat_room_id` | `BIGINT` | N | FK | - | `FK_chat_room_TO_chat_room_member_1 -> chat_room.id` | 채팅방 |
| `last_read_message_id` | `BIGINT` | Y | - | - | - | 마지막으로 읽은 메시지 ID(논리 참조, FK 없음) |
| `created_at` | `TIMESTAMP` | N | - | - | - | 생성 시각 |
| `updated_at` | `TIMESTAMP` | N | - | - | - | 수정 시각 |
| `deleted_at` | `TIMESTAMP` | Y | - | - | - | soft delete 시각 |

#### `chat_message`

| 컬럼 | 타입 | Nullable | 키 | 기본값 | 인덱스/제약 | 설명 |
|---|---|---|---|---|---|---|
| `id` | `BIGINT` | N | PK | `SEQUENCE` | `PK_CHAT_MESSAGE` | 식별자 |
| `chat_room_id` | `BIGINT` | N | FK | - | `FK_chat_room_TO_chat_message_1 -> chat_room.id` | 채팅방 |
| `member_id` | `BIGINT` | Y | FK | - | `FK_member_TO_chat_message_1 -> member.id` | 작성자(시스템 메시지는 NULL 가능) |
| `type` | `VARCHAR(20)` | N | - | - | enum `TEXT|FILE|SYSTEM` | 메시지 타입(DB) |
| `content` | `VARCHAR(500)` | Y | - | - | - | 메시지 본문(TEXT인 경우 사용) |
| `created_at` | `TIMESTAMP` | N | - | - | - | 생성 시각 |
| `deleted_at` | `TIMESTAMP` | Y | - | - | - | soft delete 시각 |

#### `chat_message_file`

| 컬럼 | 타입 | Nullable | 키 | 기본값 | 인덱스/제약 | 설명 |
|---|---|---|---|---|---|---|
| `id` | `BIGINT` | N | PK | `SEQUENCE` | `PK_CHAT_MESSAGE_FILE` | 식별자 |
| `chat_message_id` | `BIGINT` | N | FK | - | `FK_chat_message_TO_chat_message_file_1 -> chat_message.id` | 대상 메시지 |
| `file_type` | `VARCHAR(20)` | N | - | - | enum `IMAGE` | 파일 타입 |
| `file_url` | `VARCHAR(500)` | N | - | - | - | 파일 URL |
| `created_at` | `TIMESTAMP` | N | - | - | - | 생성 시각 |
| `deleted_at` | `TIMESTAMP` | Y | - | - | - | soft delete 시각 |

**인덱스/제약(권장, DDL 미기재)**

> `SQL.sql`에는 별도 INDEX/UNIQUE 정의가 거의 없으므로, 아래는 성능/정합성 관점의 “권장 마이그레이션”이다.

- `chat_room(subgroup_id)`
- `chat_room_member(chat_room_id, member_id)` + (정책에 따라) `UNIQUE(chat_room_id, member_id)`
- `chat_message(chat_room_id, id)` (커서 페이지네이션)
- `chat_message_file(chat_message_id)`

**ERD(Mermaid)**

```mermaid
erDiagram
  subgroup ||--o{ chat_room : "has"
  chat_room ||--o{ chat_room_member : "has"
  member ||--o{ chat_room_member : "joins"
  chat_room ||--o{ chat_message : "has"
  member ||--o{ chat_message : "writes"
  chat_message ||--o{ chat_message_file : "has"
```

<br>

## **[3-2] API 명세 (API Specifications)**

- **목차:**
  - [채팅 메시지 목록 조회 (GET /chat-rooms/{chatRoomId}/messages)](#채팅-메시지-목록-조회)
  - [메시지 전송 (POST /chat-rooms/{chatRoomId}/messages)](#메시지-전송)
  - [마지막으로 읽은 메세지 아이디 갱신 (PATCH /chat-rooms/{chatRoomId}/read-cursor)](#마지막으로-읽은-메세지-아이디-갱신)

<br>

---

### **채팅 메시지 목록 조회**

- **API 명세:**
  - `GET /chat-rooms/{chatRoomId}/messages`
  - API 문서 링크: [API 명세서(3-44)](API%20명세서/API_명세서.md#api-44)
- **권한:**
  - `USER` + 채팅방 멤버(`chat_room_member.deleted_at is null`)
- **구현 상세 :**
  - **요청**
    - **Path Params**
      - `chatRoomId`: number (필수) - 채팅방 ID
    - **Query Params (선택):**
      - `cursor`: string (선택, 기본값: 없음) - 다음 페이지 조회용 커서(서버 발급 opaque 권장)
      - `size`: number (선택, 기본값: `10`, 제약: `1~100`) - 페이지 크기
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data[]`: array
        - `id`: number
        - `memberId`: number
        - `memberNickname`: string
        - `memberProfileImageUrl`: string
        - `content`: string | null
        - `messageType`: string
        - `createdAt`: string (ISO-8601)
      - `page`: object
        - `nextCursor`: string
        - `size`: number
        - `hasNext`: boolean
    - 예시(JSON): `API 명세서(3-44)`의 200 응답 예시 참조
  - **처리 로직:**
    1. 인증(access token) 검증
    2. `chat_room` 존재 확인(`deleted_at is null`), 없으면 404(`CHAT_ROOM_NOT_FOUND`)
    3. 채팅방 멤버십 확인: `chat_room_member` 존재(`chat_room_id`, `member_id`, `deleted_at is null`), 없으면 403(`FORBIDDEN`)
    4. 메시지 조회(커서 기반)
       - 기본 정렬: `chat_message.id desc`
       - 기본 필터: `chat_room_id = :chatRoomId` AND `deleted_at is null`
       - cursor가 있으면 `chat_message.id < :cursorMessageId` 형태로 다음 페이지(과거 메시지) 조회(커서 인코딩/디코딩 정책은 Open Questions)
    5. 응답 매핑
       - `memberNickname`, `memberProfileImageUrl`은 `member` 조인(또는 배치 조회)로 구성
  - **트랜잭션 관리:** read-only(또는 트랜잭션 생략)
  - **동시성/멱등성(필요시):** 조회 API는 멱등
  - **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `FORBIDDEN`(403), `CHAT_ROOM_NOT_FOUND`(404), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **메시지 전송**

- **API 명세:**
  - `POST /chat-rooms/{chatRoomId}/messages`
  - API 문서 링크: [API 명세서(3-45)](API%20명세서/API_명세서.md#api-45)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `chatRoomId`: number (필수) - 채팅방 ID
    - **Request Body**
      - content-type: `application/json`
      - 스키마(요약)
        - `messageType`: string (선택, 기본값: `TEXT`) - 메시지 타입
        - `content`: string (선택, 제약: `max 500`) - `messageType=TEXT`일 때 필수
      - 예시(JSON): `API 명세서(3-45)`의 요청 예시 참조
  - **응답**
    - status: `201`
    - body 스키마(요약)
      - `data.id`: number
      - `data.messageType`: string
      - `data.content`: string | null
      - `data.image`: null
      - `data.createdAt`: string (ISO-8601)
    - 예시(JSON): `API 명세서(3-45)`의 201 응답 예시 참조
  - **처리 로직:**
    1. 인증(access token) 검증
    2. `chat_room` 존재 확인(`deleted_at is null`), 없으면 404
    3. (권장) 채팅방 멤버십 확인: `chat_room_member` 존재(`chat_room_id`, `member_id`, `deleted_at is null`)
    4. 요청 검증
       - `messageType=TEXT`이면 `content` 필수 + 길이(<=500) 검증
       - 그 외 타입/첨부 계약은 Open Questions로 관리
    5. `chat_message` insert
       - `chat_room_id = :chatRoomId`
       - `member_id = :currentMemberId`
       - `type` 매핑(예: `TEXT -> TEXT`, 그 외 타입은 Open Questions)
       - `content` 저장(TEXT인 경우)
    6. 201 응답 반환
  - **트랜잭션 관리:** `chat_message` 단일 트랜잭션
  - **동시성/멱등성(필요시):** 중복 전송 방지 정책은 Open Questions(기본은 중복 허용)
  - **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `CHAT_ROOM_NOT_FOUND`(404), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **마지막으로 읽은 메세지 아이디 갱신**

- **API 명세:**
  - `PATCH /chat-rooms/{chatRoomId}/read-cursor`
  - API 문서 링크: [API 명세서(3-46)](API%20명세서/API_명세서.md#api-46)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `chatRoomId`: number (필수) - 채팅방 ID
    - **Request Body**
      - content-type: `application/json`
      - 스키마(요약)
        - `lastReadMessageId`: number (필수, 제약: `>= 1`) - 마지막으로 읽은 메시지 ID
      - 예시(JSON): `API 명세서(3-46)`의 요청 예시 참조
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.roomId`: number
      - `data.memberId`: number
      - `data.lastReadMessageId`: number
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON): `API 명세서(3-46)`의 200 응답 예시 참조
  - **처리 로직:**
    1. 인증(access token) 검증
    2. `chat_room` 존재 확인(`deleted_at is null`), 없으면 404
    3. (권장) 채팅방 멤버십 확인: `chat_room_member` 존재(`chat_room_id`, `member_id`, `deleted_at is null`)
    4. `lastReadMessageId` 검증
       - (권장) 해당 `chatRoomId`의 메시지인지 확인(`chat_message.chat_room_id = :chatRoomId`)
       - 단조 증가 정책: 기존 `chat_room_member.last_read_message_id`보다 작은 값은 무시(GREATEST) 또는 409 처리(정책 확정 필요)
    5. `chat_room_member` 업데이트
       - `last_read_message_id = GREATEST(current, :lastReadMessageId)` (단조 증가)
       - `updated_at = now()`
    6. 200 응답 반환
  - **트랜잭션 관리:** `chat_room_member` update 단일 트랜잭션
  - **동시성/멱등성(필요시):** 동일/더 작은 `lastReadMessageId` 요청은 멱등 처리(GREATEST) 권장
  - **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `CHAT_ROOM_NOT_FOUND`(404), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

## **[3-3] 도메인 에러 코드(공통 정의)**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | 공통 포맷(명세서 [1-4]) |
| `UNAUTHORIZED` | 401 | 인증 실패 | no | API 명세서/공통 |
| `FORBIDDEN` | 403 | 권한 없음 | no | API 명세서/공통 |
| `CHAT_ROOM_NOT_FOUND` | 404 | 채팅방 없음/삭제됨 | no | API 명세서 |
| `TOO_MANY_REQUESTS` | 429 | 요청 과다 | yes | rate limit |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 오류 | yes | 관측/알람 |

<br>

## **[3-4] 기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, JPA
- **Database:** PostgreSQL
- **Cache:** Redis
- **Async/Queue:** Redis Streams(기본), 필요 시 Kafka
- **Infrastructure:** AWS(S3, CloudFront)
- **외부 연동:** (선택) Upload 도메인(이미지/파일)

<br>

---

# **[4] 이외 고려사항들 (Other Considerations)**

## **[4-1] 고려사항 체크리스트(성능/외부연동/정합성/보안)**

- **성능:**
  - 메시지 목록은 커서 기반 페이징을 기본으로 하며, `size` 기본 10 / 최대 100으로 제한한다.
  - 목록 응답의 작성자 정보 조인으로 N+1이 발생하지 않도록, 단일 조인 또는 배치 조회 중 하나로 구현 방식을 고정한다.
  - 권장 인덱스: `chat_message(chat_room_id, id)` 및 멤버십 확인용 `chat_room_member(chat_room_id, member_id)`
- **외부 연동(업로드/푸시 등):**
  - 파일 전송/첨부 계약은 Open Questions로 관리한다.
- **데이터 정합성:**
  - soft delete된 채팅방/멤버십/메시지는 조회/권한 체크에서 제외한다.
  - 읽음 커서는 단조 증가(GREATEST 또는 조건부 업데이트)로 “뒤로 가는 업데이트”를 방지한다.
- **보안:**
  - 로그/모니터링에는 토큰/민감정보를 남기지 않고, `memberId`, `chatRoomId`, `messageId`, `requestId/traceId`만 키로 남긴다.
  - `content`는 길이 제한/공백 검증 등 최소 검증을 서버에서 수행한다(렌더링 XSS 정책은 클라이언트와 합의 필요).

<br>

---

## **[4-2] 리스크 및 대응 (Risks & Mitigations)**

- **리스크:** `chat_room_member`에 `(chat_room_id, member_id)` 유니크가 없으면 중복 row로 인해 권한/읽음 커서가 꼬일 수 있다.  
  **제안:** 유니크 제약(또는 애플리케이션 레벨 upsert 정책)으로 단일 row를 보장한다.  
  **관측:** 중복 데이터 탐지 쿼리 + 403/404 분포 모니터링 -> **대응:** 마이그레이션/정리 스크립트 실행 (Owner: `@Backend`, Due: `TBD`)

- **리스크:** 메시지 목록 조회에서 작성자 정보 조합 시 N+1이 발생하면 p95가 쉽게 무너진다.  
  **제안:** 단일 조인 쿼리 또는 배치 조회로 구현을 고정하고, 인덱스/쿼리 플랜을 검증한다.  
  **관측:** p95/p99 + DB slow query 로그 -> **대응:** 인덱스 추가/쿼리 개선 (Owner: `@Backend`, Due: `TBD`)

- **리스크:** 읽음 커서 동시 갱신에서 단조 증가 정책이 없으면 “커서가 뒤로 이동”할 수 있다.  
  **제안:** `GREATEST` 기반 업데이트 또는 조건부 업데이트로 단조 증가를 보장한다.  
  **관측:** `last_read_message_id` 감소 탐지(로그/지표) -> **대응:** 핫픽스(조건부 업데이트) (Owner: `@Backend`, Due: `TBD`)

<br>

---

# **[5] 테스트 (Testing)**

- **공통 테스트 규약 링크**
  - (추가 예정) 프로젝트 테스트 컨벤션 문서

- **이 도메인에서 테스트해야 하는 것**
  - 권한: 채팅방 멤버가 아닌 사용자의 403
  - 페이징: 커서/size 경계값(1, 100, 초과 시 400) + nextCursor/hasNext 동작
  - 전송: `TEXT` 메시지 정상 저장/반환 + 길이 500 초과/공백 content 검증
  - 읽음 커서: 단조 증가(GREATEST) 동작 + 잘못된 chatRoomId/messageId 조합 처리
  - soft delete: 삭제된 `chat_room`/`chat_message`가 조회에서 제외되는지

- **테스트에 필요한 준비물(추가해야 하는 것)**
  - 테스트 데이터(seed): `member`, `subgroup`, `chat_room`, `chat_room_member`, `chat_message`
  - 테스트 유틸: 로그인 컨텍스트 세팅(토큰/인증) + 메시지/룸 생성 빌더

<br>

---

# **[6] 함께 논의하고 싶은 내용 (Open Questions)**

- 질문: 채팅 API가 `/api/v1` prefix 예외로 유지되는가? (`/api/v1/chat-rooms/...` vs `/chat-rooms/...`)  
  배경/제약: `API 명세서`의 API Prefix 기본값과 채팅 엔드포인트 표기 불일치 가능성  
  대안: (A) 예외 유지 (B) `/api/v1`로 통일 + 클라 수정  
  결정 필요일: `TBD` / 관련자: `@Backend`

- 질문: 커서(cursor) 포맷을 무엇으로 고정할까? (`id` 기반 plain vs base64 encoding)  
  배경/제약: 클라이언트 조작 방지 및 페이지네이션 정합성  
  대안: `plain(id)` / `opaque(base64+sign)`  
  결정 필요일: `TBD` / 관련자: `@Backend`

- 질문: 메시지 전송에서 `messageType`/`content` 필수 규칙을 어떻게 고정할까?  
  배경/제약: `API 명세서(3-45)`의 필수 표기가 N이지만, TEXT 메시지는 content 필수로 보임  
  대안: (A) `messageType` 기본 TEXT + content 필수 (B) 타입별 조건부 필수 (C) 스펙 표기 수정  
  결정 필요일: `TBD` / 관련자: `@Backend`

- 질문: 파일/이미지 메시지의 계약을 어떻게 정의할까?
  - 업로드 도메인 연동: `imageId` 기반 조합 vs `fileUrl` 직접 전달
  - 응답의 `image` 필드 구조(`null | [{id,url,width,height}]` 등)
  결정 필요일: `TBD` / 관련자: `@Backend`

- 질문: 읽음 커서 갱신 정책에서 “작아지는 값” 요청을 200(유지)로 멱등 처리할지, 409로 막을지  
  배경/제약: 동시 갱신/역순 요청 처리  
  결정 필요일: `TBD` / 관련자: `@Backend`

<br>

---

# **[7] 용어 정의 (Glossary)**

- **ChatRoom(채팅방):** 서브그룹 단위의 채팅 공간. ERD 기준 `chat_room.subgroup_id`로 `subgroup`와 연결된다.
- **ChatRoomMember(채팅방 멤버):** 채팅방에 참여하는 사용자. `last_read_message_id`로 읽음 커서를 관리한다.
- **Read Cursor(읽음 커서):** 사용자가 마지막으로 읽은 메시지의 식별자(`last_read_message_id`).
- **MessageType(메시지 타입):** DB 기준 `TEXT | FILE | SYSTEM` (`chat_message.type`).

<br>

---

# **[8] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.01.13 | Backend Team | 채팅(Chat) 테크스펙 초안 작성 | - |
| v1.2 | 2026.01.15 | Backend Team | 템플릿([1]~[8]) 구조 정렬 + `API 명세서` 기준으로 API 링크/경로 반영 | - |
