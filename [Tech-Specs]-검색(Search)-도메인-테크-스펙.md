| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색(Search) 테크 스펙 |
| 문서 목적 | 통합 검색(`keyword` 기반 그룹/음식점/기타 섹션) API의 데이터/흐름/운영 정책을 “문서만 보고 개발 가능한 수준”으로 고정한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.14 |
| 최종 수정일 | 2026.01.15 |
| 문서 버전 | v1.1 |

<br>

# 검색(Search) - BE 테크스펙

<br>

---

# **[1] 배경 (Background)**

## **[1-1] 프로젝트 목표 (Objective)**

사용자가 키워드를 입력하면 “그룹/음식점/추천” 등 관련된 대상이 빠르게 묶여서 돌아오는 통합 검색 경험을 제공하고, 추후 search engine/추천/자동완성 고도화를 통해 검색 품질을 강화하며 정렬·페이징·캐싱 정책으로 p95를 관리한다.

- **핵심 결과 (Key Result) 1:** `/api/v1/search` 응답 p95 `TBD`ms 이하 유지 (거리/캐싱 고려)
- **핵심 결과 (Key Result) 2:** 검색 쿼리당 5xx 비율 `TBD`% 이하 + `TOO_MANY_REQUESTS` 발생 시 알람
- **핵심 결과 (Key Result) 3:** sections(Hot/AI 추천 등)의 결과 누락률 `<1%` (로그/모니터링으로 추적)

<br>

## **[1-2] 문제 정의 (Problem)**

- 검색에는 음식점 + 그룹 + AI 추천처럼 복수 도메인이 포함되어 있는데, 응답이 느리거나 일관되지 않으면 UX가 크게 떨어진다.
- 키워드/커서/페이지를 해석하는 로직이 명문화되어 있지 않으면 클라이언트와 서버 간 차이가 생기고, 멱등/캐싱 정책이 불명확하다.
- 예상보다 트래픽이 많아지면 PostGIS 거리 계산/복합 조인에서 병목이 생기고, sections별 결과 조합도 무거워져 500이 증가할 수 있다.

<br>

## **[1-3] 가설 (Hypothesis)**

검색 결과를 “검색 인덱스(키워드 → 그룹/음식점 매핑) + 방어 인프라(Cursor+rate limit+cache) + 검색 telemetry(쿼리/클릭) 수집”으로 나누어 정리하면 p95/에러/운영 알람뿐 아니라 향후 recommendation/analytics 고도화도 가능하다.

<br>

## **[1-4] 관련 자료**

- [ERD/DDL](프로젝트 정의서/ERD/SQL.sql)
- [API 명세(검색)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md#6)
- [API 공통 컨벤션](프로젝트 정의서/API/API%20공통%20컨벤션%20문서.md)

<br>

---

# **[2] 목표가 아닌 것 (Non-goals)**

- **이번 작업은 MVP 검색 API**를 중심으로 하고, 아래의 고도화/추천/자동완성은 **추후 단계에서 Search 도메인의 확장 항목**으로 다룬다.
  - 이유: 통합 검색 API를 먼저 안정화한 뒤 `search_index`/AI/Autocomplete 등을 순차 확장
- 추후 확장 시 고려될 내용:
-  - 검색 엔진(Elasticsearch, vector store 등)을 활용한 추천 키워드/자동완성/패턴 분석
-  - 사용자별 search telemetry 저장(쿼리+result+click) → personalization/analytics
-  - 검색 결과 품질 평가(정답률, click-through) → AI/ML 학습 파이프라인
- 결과 랭킹 개선(랭킹 점수, 순위 조정)
  - Ranking은 리뷰/음식점/그룹 도메인 책임이며, 검색은 이미 정렬된 결과 조회
- 최근 검색어(히스토리)의 “고도화”
  - 이유: MVP에서는 “검색 결과 제공”이 우선이며, 최근 검색어는 보조 기능으로 포함하되 추천/자동완성/개인화까지 확장하는 고도화는 다음 단계로 둔다.

<br>

---

# **[3] 설계 및 기술 자료 (Architecture and Technical Documentation)**

## **[3-1] 모듈 구성**

- HTTP 레이어
  - Public API: 통합 검색, 최근 검색어 조회/삭제
- Application 레이어(유스케이스)
  - 통합 검색 유스케이스
    - 입력 검증 → (best effort) 최근 검색어 upsert → 검색 인덱스 조회 → 결과 enrichment(썸네일/거리 등) → sections 조합 → 응답
  - 최근 검색어 조회 유스케이스
    - `member_serach_history` cursor 조회
  - 최근 검색어 삭제 유스케이스
    - `member_serach_history` soft delete(멱등)
  - 검색 telemetry 수집(확장 포인트)
    - query/click 이벤트 저장 → personalization/자동완성/sections 학습에 활용
- Persistence/Infra
  - Search Index Client(예: Elasticsearch/DB read model)
  - Cache(예: Redis)
  - Telemetry Store(DB/Stream)

<br>

## **[3-2] 의존성 관계(Dependency Graph)**

```mermaid
flowchart LR
  subgraph SearchDomain["Search Domain"]
    ApiLayer["HTTP API Layer"]
    SearchUC["Search Use-cases"]
    HistoryUC["Recent Search Use-cases"]
    Telemetry["Telemetry Writer"]
  end

  AuthDomain["Auth Domain<br/>AccessToken"]
  SearchIndex["Search Index<br/>Elasticsearch or DB read model"]
  Cache[(Redis Cache)]
  CoreDb[(DB: restaurant/group/image/review)]
  HistoryDb[(DB: member_serach_history)]
  TelemetryStore["Telemetry Store<br/>DB table or Stream"]

  ApiLayer --> SearchUC
  ApiLayer --> HistoryUC

  ApiLayer --> AuthDomain

  SearchUC --> SearchIndex
  SearchUC --> Cache
  SearchUC --> CoreDb
  SearchUC --> Telemetry

  HistoryUC --> HistoryDb
  Telemetry --> TelemetryStore
```

<br>

## **[3-3] 데이터베이스 스키마 (ERD)**

- ERD 소스: `프로젝트 정의서/ERD/SQL.sql`

### 주요 테이블 요약

| 테이블 | 설명 | 비고 |
|---|---|---|
| `restaurant` | 음식점 기본 정보+위치 | `location` PostGIS geometry(Point,4326) + soft delete |
| `group` | 그룹/하위그룹 정보 | `status`, `join_type` 등 |
| `restaurant_image`/`image` | 음식점 썸네일 | `sort_order=0`인 row를 기본 썸네일으로 사용 |
| `review` + `review_keyword` | 리뷰/키워드(검색어 연관성) | `keyword` matching/AI `recommendStat` 포함 |
| `member_serach_history` | 최근 검색어(히스토리) | 회원별 keyword + updated_at + count |

### 관계 요약

| From 테이블 | From 컬럼 | 관계 | To 테이블 | To 컬럼 | 삭제 정책 | 비고 |
|---|---|---|---|---|---|---|
| `review` | `restaurant_id` | `N:1` | `restaurant` | `id` | `RESTRICT` | 리뷰 기반 추천/section 데이터 |
| `restaurant_image` | `restaurant_id` | `N:1` | `restaurant` | `id` | `CASCADE` | 썸네일 데이터 |
| `member_serach_history` | `member_id` | `N:1` | `member` | `id` | `RESTRICT` | `member_id=me`로만 접근 |

### 추가 인덱스/제약(권장)

- `GIST(restaurant.location)` 및 `restaurant(deleted_at)` (거리 기반 filter)
- `restaurant(name)`/`group(name)` FULLTEXT/GIN 인덱스(검색 키워드 매핑)
- `review(keyword)` + `review(updated_at)` cursor for recommend stats
- (선택) `search_index` 테이블/alien index: `keyword`, `entity_type`, `entity_id` + `score` (별도 도메인/검색 인프라에서 생성)
- 최근 검색어(보조)
  - `UNIQUE(member_serach_history.member_id, member_serach_history.keyword)`
  - `member_serach_history(member_id, updated_at desc, id desc)` (최근 검색어 조회 커서)
  - `member_serach_history(member_id, deleted_at)` partial index (soft delete 필터)

<br>

## **[3-4] API 명세 (API Specifications)**

- **목차:**
  - [통합 검색](#통합-검색)
  - [최근 검색어 조회](#최근-검색어-조회)
  - [최근 검색어 삭제](#최근-검색어-삭제)

<br>

---

### **[최근 검색어 조회]**

**API 명세:** `GET /api/v1/me/recent-searches`  
**API 문서 링크:** [API 명세(섹션 7)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md#7)  
**권한:** 로그인 사용자

**요청**
- query: `cursor?: string`, `size?: number`(default 10, max 100)

**처리 로직**
1. 인증/인가
2. `member_serach_history`에서 `member_id=me` + `deleted_at is null` 기준 커서 조회
3. 200 반환(`data + page`)

**트랜잭션 관리:** 없음(읽기)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `INTERNAL_SERVER_ERROR`(500)

<br>

---

### **[최근 검색어 삭제]**

**API 명세:** `DELETE /api/v1/me/recent-searches/{id}`  
**API 문서 링크:** [API 명세(섹션 8)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md#8)  
**권한:** 로그인 사용자

**처리 로직**
1. 인증/인가
2. `member_serach_history`에서 `id={id} AND member_id=me AND deleted_at is null` 조회
3. soft delete: `deleted_at=now()`, `updated_at=now()`
4. 204 반환

**트랜잭션 관리:** 단일 update 트랜잭션  
**동시성/멱등성:** 이미 삭제된 경우 204(멱등) 또는 404 중 표준 확정(Open Questions)  
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RECENT_SEARCH_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

---

### **[통합 검색]**

**API 명세:** `GET /api/v1/search`  
**API 문서 링크:** [API 명세(섹션 6)](프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md)  
**권한:** 로그인 사용자

**요청**
- query
  - `keyword: string` (필수, trimmed, length 1~64)
  - `cursor?: string` (base64 of `updated_at|entityId`)
  - `size?: number` (default 10, max 100)
  - (선택) `focus?: enum(group, restaurant, ai)` (추후 확장)

**처리 로직**
1. 인증/인가
2. 입력 검증 (keyword non-empty, size range)
3. (best effort) 최근 검색어 기록
   - `member_serach_history` upsert: `(member_id, keyword)` 기준으로 `count++`, `updated_at=now()`
   - 실패해도 검색 응답은 성공해야 한다(검색 결과 UX 우선)
4. 검색 SDK/서비스 호출(예: search_index/Elasticsearch)
5. 결과를 sections 단위로 재조합
   - `groups`: 가입 가능한 그룹 목록 (`group.status=ACTIVE`, pagination)
   - `restaurants.items`: 거리/키워드 기준 클러스터 + `restaurant_image.sort_order=0`)
   - `sections[]`: `HOT`, `AI_RECOMMEND`, `SPONSORED` 등, `items` + `title`
6. Cursor page 정보 구성(`nextCursor`, `size`, `hasNext`)
7. 200 반환(`data` structure matching API 예시)

**트랜잭션 관리:** 없음(읽기, read-only search index)
**동시성/멱등성:** key=keyword cursor ensures idempotent pagination (retry same cursor -> same page)
**에러 코드(주요):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

---

## **[4] 도메인 에러/메트릭**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | errors[] 포함 |
| `UNAUTHORIZED` | 401 | 인증 실패 | no | bearer token invalid |
| `TOO_MANY_REQUESTS` | 429 | rate limit 초과 | yes | backoff + 지수 재시도 |
| `RECENT_SEARCH_NOT_FOUND` | 404 | 최근 검색어 없음 | no | 삭제 대상 없음/본인 아님 |
| `INTERNAL_SERVER_ERROR` | 500 | 검색 처리 실패 | yes | alert/지표 |

메트릭
- `search.query.latency` (p95)
- `search.too_many_requests` (count)
- `search.sections.empty` (count per section)
- `search.telemetry.events` (count of persisted queries/clicks for later ML)

<br>

---

## **[5] 기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, WebFlux (non-blocking search)
- **Search Index:** PostgreSQL + PostGIS + (선택) Elasticsearch/Kafka
- **Cache:** Redis(검색어 결과 캐시)
- **Infra:** AWS
- **External/Async:** Search Indexer Worker(예: Kafka → Elasticsearch)

<br>

---

# **[6] 실행 흐름(Flow)**

- Client `GET /api/v1/search?keyword=...` → API layer
- 인증/Rate limit → (best effort) 최근 검색어 upsert → Search service (Postgres/Elasticsearch) → Post-processing (sections, images)
- Cursor + page metadata 생성 → Respond `data + page`
- Rate limit exceed → 429 + alert
  - 최근 검색어 조회/삭제는 별도 API로 제공: `GET /api/v1/me/recent-searches`, `DELETE /api/v1/me/recent-searches/{id}`

<br>

---

# **[7] 이외 고려사항들 (Other Considerations)**

- **성능:** cursor+size defaults (10) enforced, pre-warm cache for trending keywords, GIST 인덱스 & `search_index` read replica
- **데이터 정합성:** search_index는 batch/stream으로 update(자료 부족 시 fallback to DB)
- **보안:** keyword logs masked when sensitive, rate limit per member
- **운영:** sections 비활성화/feature flag(Hot/AI), fallback to `restaurants` only when AI read fails
- **분석/추천 활용:** 검색 쿼리/클릭 telemetry를 `search_telemetry` 테이블/stream에 기록하여 (1) rate limit/abuse 탐지, (2) sections/AI 추천 학습/자동완성에 활용

<br>

---

# **[8] 리스크 및 대응 (Risks & Mitigations)**

- **검색 실패 리스크:** external search index stale → fallback to DB queries + alert
- **Rate limit 리스크:** burst 대처 → leaky bucket + 429 지표
- **Sections 구성 리스크:** AI/HOT 결과 누락 → sections empty metric & dashboard

<br>

---

# **[9] 함께 논의하고 싶은 내용 (Open Questions)**

1. sections(`HOT`, `AI_RECOMMEND`, `SPONSORED`)을 어디서/어떤 기준으로 생성할까? (Owner: @Backend+PM, Due: TBD)  
2. Cursor 포맷(base64(`updated_at|entityId`) vs plain) 중 어느 쪽을 고정할까? (Owner: @Backend, Due: TBD)  
3. Search index 주기: 실시간(event-driven) vs 일괄(batch) 업데이트 중 무엇을 채택할까? (Owner: @Backend+Infra, Due: TBD)  
4. 검색 telemetry(쿼리/클릭)를 어느 저장소에 얼마나 보관하고, personalization/자동완성/sections 학습에 어떻게 연결할까? (Owner: @Backend+Data, Due: TBD)

<br>

---

# **[10] 용어 정의 (Glossary)**

- **Sections:** `groups`, `restaurants`, `Hot/AI` 같은 테마별 결과 묶음  
- **Cursor Pagination:** `cursor` string for `updated_at|entityId` unlimited scroll  
- **Search Index:** `keyword` → entity mapping store(read model)  
- **Rate Limit:** `search/hr/member` threshold (default 60 req/hour)

<br>

<br>

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| `v1.1` | 2026.01.15 | Backend Team | 검색 중심 스펙 정리 | - |
