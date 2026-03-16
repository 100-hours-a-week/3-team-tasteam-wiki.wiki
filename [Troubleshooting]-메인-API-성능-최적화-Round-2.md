| 항목 | 내용 |
|---|---|
| 문서 제목 | 메인 API 성능 최적화 로그 (Round 2) |
| 문서 식별자 | AP-009-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.14 |
| 최종 수정일 | 2026.03.14 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 메인 API 성능 최적화 로그 (Round 2)

> 작성일: 2026-03-14
> 전편: [[Troubleshooting] 메인 API 성능 최적화 로그](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-API-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%A1%9C%EA%B7%B8)
> 원본 문서: `3-team-Tasteam-be/docs/troubleshooting/main-api-performance-20260314.md`
> 대상 엔드포인트: `GET /api/v1/main/home`, `GET /api/v1/main/ai-recommend`

---

## 1. 배경

1차 최적화(2026-03-09) 이후에도 운영 측정 지연이 지속됐다.

| 엔드포인트 | 응답 시간 |
|---|---|
| `GET /api/v1/main/home` | **14.897 s** |
| `GET /api/v1/main/ai-recommend` | **10.760 s** |

1차에서 처리한 항목: review 인덱스, resolveLocation N+1 제거, 섹션 병렬화, 캐시.
그럼에도 지연이 지속되어 추가 분석을 수행했다.

---

## 2. 발견된 문제

### 2.1 [CRITICAL] `@Transactional` + `CompletableFuture` — 커넥션 낭비

**환경**: `spring.threads.virtual.enabled: true` + HikariCP `maximum-pool-size: 50`

`MainService.getHome()`에 `@Transactional(readOnly=true)`가 붙어 있으면:

1. Spring AOP가 **HTTP 요청 스레드**에 Hibernate Session + HikariCP 커넥션 1개 바인딩
2. `CompletableFuture.supplyAsync(..., mainQueryExecutor)`는 **다른 virtual thread**에서 실행
3. `TransactionSynchronizationManager`는 **thread-local** → virtual thread에 트랜잭션 컨텍스트 없음
4. 각 virtual thread가 `MainDataService`의 `@Transactional`을 만나 신규 트랜잭션 생성 → 추가 커넥션 획득
5. HTTP 스레드의 커넥션은 모든 `.join()` 완료까지 **아무 쿼리도 실행하지 않고 점유만**

```
getHome() 기준 동시 커넥션 소비:
  HTTP 스레드 idle:        1개  ← 낭비
  resolveLocation:         1개
  hot/new 섹션 parallel:   2개
  cat/thumb/summary:       3개
  합계: 7개 동시
```

pool 50개에서 동시 7명 요청 → 49개 소비. 8번째 요청은 `connection-timeout: 20000ms` 대기.

**수정**: `getMain()`, `getHome()`, `getAiRecommend()` 에서 `@Transactional(readOnly = true)` 제거.
`MainDataService`와 각 Repository가 이미 자체 `@Transactional`로 트랜잭션을 관리하므로 기능 변화 없음.

---

### 2.2 [HIGH] `getAiRecommend()` AI 섹션 동기 실행

`getHome()`은 hot/new 섹션을 `CompletableFuture.supplyAsync`로 즉시 dispatch하지만,
`getAiRecommend()`는 AI 섹션을 HTTP 스레드에서 동기 실행하는 코드가 누락돼 있었다.

```java
// Before: AI 섹션이 HTTP 스레드에서 최악 5 쿼리 순차 실행 후 메타데이터 시작
List<...> aiRestaurants = fetchAiSection(location);  // 동기

// After: virtual thread에서 비동기 실행
List<...> aiRestaurants = CompletableFuture
    .supplyAsync(() -> fetchAiSection(location), mainQueryExecutor)
    .join();
```

---

### 2.3 [HIGH] `group_member.member_id` 단독 인덱스 미존재

1차 최적화에서 잔여 항목으로 기록됐던 문제.

`findFirstGroupLocationByMemberId` 쿼리의 EXPLAIN:
```text
Index Scan Backward using group_member_pkey on group_member gm
  Filter: ((deleted_at IS NULL) AND (member_id = 1370551))
  Rows Removed by Filter: 3,313
Execution Time: 1.815 ms (warm)
```

기존 unique index `(group_id, member_id)`는 `group_id`가 선행 컬럼 → `member_id` 단독 조건 사용 불가.

```sql
-- 추가된 인덱스
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_group_member_member_id_active
    ON group_member (member_id, id DESC)
    WHERE deleted_at IS NULL;
```

- `member_id` 선행: 직접 seek 가능
- `id DESC` 후행: `ORDER BY gm.id DESC LIMIT 1` index-only scan
- `WHERE deleted_at IS NULL`: 부분 인덱스로 크기 최소화

---

### 2.4 [MEDIUM] 반경 확장 전략 — 섹션당 최악 5 쿼리

`fetchWithRadiusExpansion()`이 3km → 5km → 10km → 20km를 순차 탐색.
데이터 희소 지역에서 4 반경 + random fill = **섹션당 5 DB 쿼리 순차**.

단일 최대 반경(20km) 쿼리로 교체:
- 최악: 5 쿼리 → **2 쿼리** (1 geo + 1 random fill)
- GiST geography 인덱스가 20km DWithin도 효율적으로 처리

---

### 2.5 [LOW] ST_Distance 과잉 계산

위치 기반 쿼리 3개(`findHotRestaurants`, `findNewRestaurants`, `findAiRecommendRestaurants`)가
DWithin 통과 전체 행에 ST_Distance를 계산한 후 LIMIT 20 적용.

CTE 패턴으로 상위 20개 선별 후 ST_Distance 계산:

```sql
WITH ranked AS (
  SELECT r.id, r.name, r.location
  FROM restaurant r ...
  WHERE ST_DWithin(...)
  ORDER BY ...
  LIMIT 20                           -- 먼저 20개 선별
)
SELECT id, name,
  ST_Distance(location::geography, ...) as distanceMeter  -- 20개에만 계산
FROM ranked
```

---

## 3. 변경 요약

| 파일 | 변경 내용 |
|------|-----------|
| `V202603141000__add_index_group_member_member_id.sql` (신규) | group_member 인덱스 추가 |
| `MainService.java` | @Transactional 3개 제거, getAiRecommend 비동기화 |
| `MainDataService.java` | 반경 확장 loop → 단일 최대 반경 쿼리 |
| `RestaurantRepository.java` | 3개 위치 기반 쿼리 CTE 패턴 적용 |

---

## 4. 커넥션 소비 비교

| | getHome() 기존 | getHome() 개선 | getAiRecommend() 기존 | getAiRecommend() 개선 |
|---|---|---|---|---|
| HTTP idle | 1 (낭비) | **0** | 1 (낭비) | **0** |
| resolveLocation | 1 | 1 | 1 | 1 |
| 섹션 fetch | 2 | 2 | 최악 5 (동기) | 최악 2 (비동기) |
| 메타데이터 | 3 | 3 | 3 | 3 |
| **합계** | **7** | **6** | **최악 10** | **최악 6** |
| pool 포화 동시 요청 수 | 7명 | 8명 | 5명 | 8명 |

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.14 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
