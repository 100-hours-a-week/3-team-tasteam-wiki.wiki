| 항목 | 내용 |
|---|---|
| 문서 제목 | 채팅(Chat) 테크 스펙 |
| 문서 목적 | 채팅 메시지 조회/전송/읽음 커서 갱신의 데이터·흐름·API·운영 정책을 “문서만 보고 개발 가능한 수준”으로 고정한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.13 |
| 문서 버전 | v1.0 |

<br>

# 채팅(Chat) - BE 테크스펙

<br>

---

# **배경 (Background)**

### 프로젝트 목표 (Objective)

서브그룹(Subgroup) 단위의 채팅을 제공하여, 그룹 활동의 실시간 커뮤니케이션을 가능하게 한다.

- **핵심 결과 (Key Result) 1:** 채팅 메시지 목록 조회 p95 `TBD`ms 달성
- **핵심 결과 (Key Result) 2:** 메시지 전송 5xx 비율 `TBD`% 이하
- **핵심 결과 (Key Result) 3:** 읽음 커서 갱신 실패/권한 거부(403) 급증 알람 운영

### 문제 정의 (Problem)

- 채팅은 트래픽/동시성이 높아 “목록 페이징, 인덱스, 권한”이 명확하지 않으면 성능/정합성 문제가 발생한다.
- 메시지 전송은 중복 요청(재시도/네트워크 이슈)로 인해 중복 메시지가 쌓일 수 있다.
- 읽음 커서 정책(단조 증가/유효 범위/권한)이 불명확하면 클라이언트와 서버 간 해석 차이가 커진다.

### 가설 (Hypothesis)

채팅방 접근 권한(멤버십)과 메시지 조회/전송/읽음 갱신의 DB 변경 지점을 고정하면, 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.

### 관련 자료

- [ERD/DDL](프로젝트 정의서/ERD/SQL.sql)
- [API 명세(검토/수정본)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)
- [API 공통 컨벤션](프로젝트 정의서/API/API%20공통%20컨벤션%20문서.md)
- [확정된 기술/운영 전제](백엔드%20기술%20의사결정%20기록%20/백엔드_기술_결정_요약(확정사항).md)

<br>

---

# **목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 채팅방 생성/삭제/초대/강퇴(채팅방 운영 관리 기능)
- 실시간 전송(WebSocket/SSE) 및 타이핑 인디케이터
- 메시지 수정/삭제(soft delete UI 포함)
- 멀티미디어(이미지/파일) 전송의 “업로드 플로우”(요청/응답 포맷은 Open Questions로 관리)
- 멤버 차단/신고, 금칙어 필터링

<br>

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **모듈 구성(구현 단서)**

- HTTP 레이어
  - Public API: 메시지 목록 조회, 메시지 전송, 읽음 커서 갱신
- Application 레이어(유스케이스)
  - 메시지 목록 조회 유스케이스: 권한 확인(채팅방 멤버) → 커서 기반 조회 → 응답 매핑
  - 메시지 전송 유스케이스: 권한 확인 → 요청 검증 → 메시지 저장 → (옵션) 첨부 파일 저장 → 응답 반환
  - 읽음 커서 갱신 유스케이스: 권한 확인 → lastReadMessageId 유효성/단조 증가 검증 → `chat_room_member` 업데이트
- Persistence 레이어
  - ChatRoom/ChatRoomMember/ChatMessage/ChatMessageFile에 대한 조회·저장 책임 분리
  - 커서 조회를 위한 인덱스/쿼리 패턴 고정
- External/Infra
  - 인증: `Authorization: Bearer {accessToken}` (Spring Security)
  - (추후) 업로드: 이미지/파일 업로드 도메인 연동

## **의존성 관계(Dependency Graph)**

```mermaid
flowchart LR
  subgraph ChatDomain["Chat Domain"]
    ApiLayer["HTTP API Layer"]
    UseCaseLayer["Use-case Layer"]
    Db[(DB: chat_room<br/>chat_room_member<br/>chat_message<br/>chat_message_file)]
  end

  AuthDomain["Auth Domain<br/>AccessToken"]
  MemberDomain["Member Domain<br/>member profile"]
  SubgroupDomain["Subgroup Domain<br/>subgroup/subgroup_member"]
  UploadDomain["Image/Upload Domain<br/>S3/CloudFront"]

  ApiLayer --> UseCaseLayer
  UseCaseLayer --> Db
  ApiLayer --> AuthDomain
  UseCaseLayer --> MemberDomain
  UseCaseLayer --> SubgroupDomain
  UseCaseLayer --> UploadDomain
```

<br>

## **데이터베이스 스키마 (ERD)**

- ERD 소스: `프로젝트 정의서/ERD/SQL.sql`

### 주요 테이블 요약

- `chat_room`: 서브그룹 단위 채팅방(현재 모델상 `subgroup_id`로 1:1 연결)
- `chat_room_member`: 채팅방 참여자 + 읽음 커서(`last_read_message_id`)
- `chat_message`: 메시지 본문/타입/작성자(시스템 메시지의 경우 `member_id`가 null 가능)
- `chat_message_file`: 메시지 첨부 파일(현재는 `IMAGE`만)

### 테이블별 핵심 컬럼/정책

| 테이블 | 목적 | 주요 컬럼 | 제약/정합성 | 삭제 정책 |
|---|---|---|---|---|
| `chat_room` | 채팅방(서브그룹 연결) | `id`, `subgroup_id`, `created_at`, `deleted_at` | FK: `subgroup_id -> subgroup.id` | soft delete(`deleted_at`) |
| `chat_room_member` | 참여자/읽음 커서 | `member_id`, `chat_room_id`, `last_read_message_id`, `updated_at`, `deleted_at` | FK: `member_id -> member.id`, `chat_room_id -> chat_room.id` | soft delete(`deleted_at`) |
| `chat_message` | 메시지 | `chat_room_id`, `member_id?`, `type`, `content?`, `created_at`, `deleted_at` | FK: `chat_room_id -> chat_room.id`, `member_id -> member.id(Nullable)` | soft delete(`deleted_at`) |
| `chat_message_file` | 첨부 파일 | `chat_message_id`, `file_type`, `file_url`, `deleted_at` | FK: `chat_message_id -> chat_message.id` | soft delete(`deleted_at`) |

### 인덱스/제약(권장)

> `SQL.sql`에는 인덱스/유니크 제약이 거의 정의되어 있지 않으므로, 구현/성능을 위해 아래를 “권장 마이그레이션”으로 명시한다.

- `chat_room(subgroup_id)` : 서브그룹 → 채팅방 매핑 조회(내부에서 필요)
- `chat_room_member(chat_room_id, deleted_at, id)` 또는 `chat_room_member(chat_room_id, member_id, deleted_at)`
  - 채팅방 멤버십 조회(권한 체크) 및 목록용
- `UNIQUE(chat_room_member.chat_room_id, chat_room_member.member_id)` (단, soft delete 복구 정책에 따라 partial unique 또는 애플리케이션 체크로 조정)
- `chat_message(chat_room_id, id)` (기본: `id desc` 커서 페이징)
- `chat_message_file(chat_message_id, deleted_at)` (메시지 상세 구성 시 조인)

<br>

---

## **API 명세 (API Specifications)**

- **목차:**
  - [채팅 메시지 목록 조회](#채팅-메시지-목록-조회)
  - [메시지 전송](#메시지-전송)
  - [마지막으로 읽은 메시지 ID 저장](#마지막으로-읽은-메시지-id-저장)

<br>

---

### **[채팅 메시지 목록 조회]**

**API 명세:** `GET /api/v1/chat-rooms/{chatRoomId}/messages`  
**API 문서 링크:** [API 명세(섹션 43)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자 + 채팅방 멤버(`chat_room_member.deleted_at is null`)

**요청**
- path: `chatRoomId: number`
- query: `cursor?: string`, `size?: number`(기본 10, 최대 100)

**처리 로직**
1. 인증/인가: access token 검증
2. `chat_room` 존재 확인(`deleted_at is null`)
3. 채팅방 멤버십 확인: `chat_room_member` 존재(`chat_room_id`, `member_id`, `deleted_at is null`) 아니면 403
4. 메시지 조회(커서 기반)
   - 기본 정렬: `chat_message.id desc`
   - 기본 필터: `chat_room_id = :chatRoomId` AND `deleted_at is null`
   - cursor가 있으면 `chat_message.id < :cursorMessageId` 형태로 다음 페이지(오래된 메시지) 조회(구현에서 cursor 인코딩/디코딩)
5. 응답 매핑
   - `memberNickname`, `memberProfileImageUrl`은 `member` 조인으로 조회
   - `messageType`은 `chat_message.type` 매핑(`TEXT|FILE|SYSTEM`)

**트랜잭션 관리:** 없음(읽기)  
**동시성/멱등성:** 읽기 API(해당 없음)

**인덱스(권장):** `chat_message(chat_room_id, id)`  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `CHAT_ROOM_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[메시지 전송]**

**API 명세:** `POST /api/v1/chat-rooms/{chatRoomId}/messages`  
**API 문서 링크:** [API 명세(섹션 44)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자 + 채팅방 멤버

**요청**
- path: `chatRoomId: number`
- body
  - `messageType: "TEXT" | "FILE" | "SYSTEM"` (현재 명세 예시는 `TEXT`)
  - `content: string` (TEXT일 때 필수, 최대 500)

**처리 로직**
1. 인증/인가: access token 검증
2. `chat_room` 존재 확인(`deleted_at is null`)
3. 채팅방 멤버십 확인(403)
4. 요청 검증
   - `messageType=TEXT`이면 `content` 필수(공백/길이 제한)
   - `messageType=FILE`/`SYSTEM`은 Open Questions로 정책 확정 전까지 400 처리 또는 비노출(정책 결정 필요)
5. `chat_message` insert
   - `chat_room_id = :chatRoomId`
   - `member_id = :currentMemberId` (SYSTEM 메시지는 null 가능)
   - `type = :messageType`
   - `content = :content`
6. 201 반환(명세의 `data.id`, `messageType`, `content`, `image`, `createdAt`)
   - `image`는 현재 명세에서 null 또는 추후 구조 확정 필요

**트랜잭션 관리:** `chat_message` insert 단일 트랜잭션(+ 첨부 파일 insert가 추가되면 동일 트랜잭션)  
**동시성/멱등성:** 중복 전송 방지 정책 필요(클라이언트 재시도/네트워크 이슈). 기본은 “중복 메시지 허용”이며, 필요 시 `Idempotency-Key` 또는 `clientMessageId` 도입을 Open Questions로 관리한다.

**인덱스(권장):** `chat_message(chat_room_id, id)`  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `CHAT_ROOM_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **[마지막으로 읽은 메시지 ID 저장]**

**API 명세:** `PATCH /api/v1/chat-rooms/{chatRoomId}/read-cursor`  
**API 문서 링크:** [API 명세(섹션 45)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자 + 채팅방 멤버

**요청**
- path: `chatRoomId: number`
- body: `lastReadMessageId: number`

**처리 로직**
1. 인증/인가: access token 검증
2. `chat_room` 존재 확인(`deleted_at is null`)
3. 채팅방 멤버십 확인(403)
4. `lastReadMessageId` 검증
   - 해당 `chatRoomId`의 메시지인지 확인(아니면 400 또는 404 정책 확정 필요)
   - 단조 증가 정책: 기존 `chat_room_member.last_read_message_id`보다 작으면 “기존 값 유지” 또는 409 처리(정책 확정 필요)
5. `chat_room_member` 업데이트
   - `last_read_message_id = GREATEST(current, :lastReadMessageId)` (단조 증가를 DB/앱 레벨에서 보장)
   - `updated_at = now()`
6. 200 반환(명세의 `roomId`, `memberId`, `lastReadMessageId`, `updatedAt`)

**트랜잭션 관리:** `chat_room_member` update 단일 트랜잭션  
**동시성/멱등성:** 동일/더 작은 `lastReadMessageId` 요청은 멱등하게 처리(GREATEST 정책) 권장

**인덱스(권장):** `UNIQUE(chat_room_id, member_id)`  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `CHAT_ROOM_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

---

# **이외 고려사항들 (Other Considerations)**

- **성능:**
  - 채팅 메시지 목록은 `chat_message(chat_room_id, id)` 인덱스를 전제로 한다.
  - `member` 조인은 목록에서 N+1이 발생하지 않도록 단건 조인 또는 in-query로 해결한다.
- **안정성/운영:**
  - Rate limit: 채팅 전송(`POST`)은 사용자 단위로 제한(예: 5~20 req/s) 필요 시 적용
  - 로그: `memberId`, `chatRoomId`, `messageId`, `requestId/traceId`를 핵심 키로 남긴다.
  - 알람: 403/404 급증(권한/존재 체크 실패), 5xx 급증(전송/조회/갱신)을 분리해 관측한다.
- **데이터 정합성:**
  - soft delete된 채팅방/멤버십/메시지는 조회/권한 체크에서 제외한다.
  - `SYSTEM` 메시지의 생성 주체(memberId null) 허용 여부/생성 주체는 Open Questions로 관리한다.
- **보안:**
  - 메시지 `content`에 대한 XSS는 클라이언트 렌더링 정책과 함께 정의(서버는 길이/금칙어 등 최소 검증).
  - 프로필 이미지 URL은 외부 노출 가능 범위를 확정한다(기본: 공개 URL).

<br>

---

# **함께 논의하고 싶은 내용 (Open Questions)**

1) 커서(cursor) 포맷을 무엇으로 고정할까? (`id` 기반 plain vs base64 encoding) (Owner: @Backend, Due: TBD)  
2) 메시지 목록의 기본 정렬을 무엇으로 고정할까? (`id desc` vs `id asc`) + nextCursor 의미(과거/미래) (Owner: @Backend, Due: TBD)  
3) 메시지 전송 중복(재시도) 방지 정책이 필요한가? 필요하다면 `Idempotency-Key`/`clientMessageId`를 도입할까? (Owner: @Backend, Due: TBD)  
4) `FILE` 메시지의 계약을 어떻게 정의할까?
   - 업로드 도메인 연동: `imageId` 기반 조합 vs `fileUrl` 직접 전달
   - 응답의 `image` 필드 구조(`null | {id,url,width,height}` 등) (Owner: @Backend, Due: TBD)
5) 읽음 커서 갱신 정책: “작아지는 값” 요청을 200(유지)로 멱등 처리할지, 409로 막을지 (Owner: @Backend, Due: TBD)

<br>

---

# **용어 정의 (Glossary)**

- **ChatRoom(채팅방):** 서브그룹 단위의 채팅 공간. 현재 ERD 기준으로 `chat_room.subgroup_id`와 연결된다.
- **ChatRoomMember(채팅방 멤버):** 채팅방에 참여하는 사용자. `last_read_message_id`로 읽음 커서를 관리한다.
- **Read Cursor(읽음 커서):** 사용자가 마지막으로 읽은 메시지의 식별자(`last_read_message_id`).
- **MessageType(메시지 타입):** `TEXT | FILE | SYSTEM` (`chat_message.type`).

<br>

---

## 변경 이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.13 | Backend Team | 채팅(Chat) 테크스펙 초안 작성 | - |
