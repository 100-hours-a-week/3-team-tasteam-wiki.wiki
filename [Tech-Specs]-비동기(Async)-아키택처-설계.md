| 항목 | 내용 |
|---|---|
| 문서 제목 | 비동기 아키텍처 테크 스펙 |
| 문서 목적 | 비동기 처리 설계를 통해 구현/리뷰/테스트까지 가능한 기준을 고정한다 |
| 작성 및 관리 | Backend |
| 최초 작성일 | 2026.01.17 |
| 최종 수정일 | 2026.01.17 |
| 문서 버전 | v1.0 |

# 비동기 아키텍처 - BE 테크스펙

---

# **[1] 배경**

## **[1-1] 프로젝트 목표**

사용자 응답 경로에서 비동기 처리 대상 작업을 분리해 응답 지연과 실패 전파를 줄이고, 중복/유실/순서 문제를 멱등성으로 흡수한다.

- **핵심 결과 (Key Result) 1:** 사용자 응답 경로 p95 지연 300ms 이하 유지
- **핵심 결과 (Key Result) 2:** consumer lag 1,000 미만(5분 지속 기준) 유지
- **핵심 결과 (Key Result) 3:** DLQ 적재율 급증(일 기준) 0회 유지

<br>

## **[1-2] 문제 정의**

- 외부 벤더(푸시/이메일)와 같은 지연/재시도가 필요한 작업이 동기 경로에 포함되어 응답 지연이 발생한다.
- 후속 처리(알림/집계/캐시 갱신)가 API 트랜잭션에 결합되어 장애가 사용자 경험에 바로 영향을 준다.
- 중복 요청/재시도/순서 뒤바뀜에 대한 통합 정책이 없어 데이터 정합성 리스크가 있다.

<br>

## **[1-3] 가설**

Outbox + Inbox 기반 비동기 아키텍처와 재시도/DLQ 정책을 적용하면, 응답 지연과 외부 장애 전파가 감소하고 중복/유실 리스크를 안정적으로 제어할 수 있다.

<br>

---

# **[2] 목표가 아닌 것**

**이번 작업에서 다루지 않는 내용:**

- 트랜잭셔널 메시징(2PC/XA)
    - 운영 복잡도와 성능 비용이 커서 현 규모에는 부적합
- CDC 기반 이벤트 발행
    - 스키마/이벤트 의미 재구성 비용이 높아 초기 범위에서 제외
- Kafka EOS(Exactly-once) 보장
    - 특정 브로커 종속성과 운영 난이도로 인해 현 단계 미적용

---

# **[3] 설계 및 기술 자료**

## **[3-1] 비동기 작업 후보**

**Main**

1. 알림 발송(푸시/이메일/앱내)
   - 이벤트: `NotificationRequested`
   - 이유: 외부 벤더 의존/지연/재시도 필요, 사용자 응답 경로에서 분리

2. 리뷰 생성/수정/삭제 후속 처리
   - 이벤트: `ReviewCreated`, `ReviewUpdated`, `ReviewDeleted`
   - 이유: 알림 발송/간단 집계 등 즉시 처리에 불필요한 후속 작업 분리

3. 회원 탈퇴 후속 처리
   - 이벤트: `MemberWithdrawn`
   - 이유: 토큰 무효화, 연관 데이터 정리/비활성화

4. 그룹 가입/탈퇴 후속 처리
   - 이벤트: `GroupJoined`, `GroupLeft`, `SubgroupJoined`, `SubgroupLeft`
   - 이유: 멤버 카운트 집계, 알림, 캐시 갱신

**Sub**

1. 이미지 업로드 후속 처리
   - 이벤트: `ImageUploaded`
   - 이유: 썸네일 생성, 메타 검증, CDN 동기화

2. 채팅 메시지 저장 후 fan-out 처리
   - 이벤트: `ChatMessageCreated`
   - 이유: 읽음 상태/알림/푸시 분리, Redis Stream 소비자 처리

3. 하위그룹 찜 집계
   - 이벤트: `SubgroupFavoriteAdded`, `SubgroupFavoriteRemoved`
   - 이유: 간단 통계/추천 피처 업데이트용

4. 그룹 생성 신청 후속 처리
   - 이벤트: `GroupRequestSubmitted`, `GroupRequestReviewed`
   - 이유: 운영자 알림/신청 결과 통지 분리

<br>

## **[3-2] 이벤트 성격 정리(멱등성/순서 기준)**

| 이벤트 | 중복 처리(멱등) | 순서 필요 | 비고 |
|---|---|---|---|
| `NotificationRequested` | 필요 | 불필요 | `messageId` 단위 중복 제거, 벤더 실패 시 재시도 큐 필요 |
| `ReviewCreated` | 필요 | 필요(리뷰 단위) | 동일 `reviewId` 기준 최신 상태만 반영 |
| `ReviewUpdated` | 필요 | 필요(리뷰 단위) | 업데이트 순서 역전 시 덮어쓰기 위험 |
| `ReviewDeleted` | 필요 | 필요(리뷰 단위) | 삭제 최종 상태 보장 필요 |
| `MemberWithdrawn` | 필요 | 필요(회원 단위) | 탈퇴 이후 후속 처리만 허용 |
| `GroupJoined` | 필요 | 필요(회원/그룹 단위) | 가입/탈퇴 순서 보장, 중복 가입 무시 |
| `GroupLeft` | 필요 | 필요(회원/그룹 단위) | 중복 탈퇴는 noop |
| `SubgroupJoined` | 필요 | 필요(회원/하위그룹 단위) | 가입/탈퇴 순서 보장 |
| `SubgroupLeft` | 필요 | 필요(회원/하위그룹 단위) | 중복 탈퇴는 noop |
| `ImageUploaded` | 필요 | 불필요 | 썸네일/메타 생성은 재시도 가능 |
| `ChatMessageCreated` | 필요 | 필요(채팅방 단위) | 메시지 순서 보장 필요 |
| `SubgroupFavoriteAdded` | 필요 | 필요(회원/하위그룹 단위) | 추가/삭제 순서 보장 |
| `SubgroupFavoriteRemoved` | 필요 | 필요(회원/하위그룹 단위) | 중복 삭제는 noop |
| `GroupRequestSubmitted` | 필요 | 필요(신청 단위) | 리뷰 이전 제출 이벤트 도착 보장 |
| `GroupRequestReviewed` | 필요 | 필요(신청 단위) | 승인/반려 1회 보장 |

<br>

## **[3-3] 아키텍처 핵심 정책(Outbox + Inbox)**

- Outbox Pattern으로 DB 트랜잭션과 이벤트 발행을 원자적으로 묶는다.
- 모든 이벤트에 `eventId`를 부여하고 Consumer는 `consumed_event` 테이블에 기록해 중복 처리를 차단한다.
- Broker는 at-least-once로 운용하며 중복 처리는 멱등성 정책으로 흡수한다.

**eventId 발급 방식**

- 형식: `evt_{domain}_{timestamp}_{UUID}`
  - 예: `evt_review_20260201T123456Z_6f8c2c3a`
- 발급 시점: 도메인 트랜잭션 내에서 생성 후 `outbox_event.event_id`에 저장
- 권장: 순서 중요 이벤트는 ULID, 그 외는 UUIDv7

**전체 흐름(요약)**

1. 도메인 트랜잭션에서 비즈니스 데이터 변경 + `outbox_event` insert
2. Outbox Publisher가 미발행 이벤트를 MQ로 publish
3. Consumer는 처리 전 `consumed_event`에 `eventId` 삽입 시도
4. 삽입 성공 시 업무 처리, 실패(중복) 시 skip
5. 처리 실패 시 재시도, 임계 실패는 DLQ로 이동

```mermaid
flowchart TD
  A[API/서비스 요청] --> B{DB 트랜잭션}
  B --> C[도메인 데이터 저장]
  B --> D[outbox_event 저장 eventId type payload]
  B --> E[트랜잭션 커밋]

  E --> F[Outbox 발행자 1초 주기 배치 100]
  F --> G[outbox_event 조회 status NEW]
  G --> H[메시지 큐 발행 main stream topic]
  H --> I[outbox_event 상태 SENT]

  H --> J[Consumer 처리]
  J --> K{Inbox consumed_event 삽입 시도}
  K -->|중복| L[ACK/스킵]
  K -->|최초| M[비즈니스 후속 처리]

  M --> N{성공 여부}
  N -->|성공| O[ACK]
  N -->|실패| P[retryCount + 1]

  P --> Q{retryCount <= 3?}
  Q -->|Yes| R[Retry 큐로 재발행 지수 백오프 1s 5s 60s]
  Q -->|No| S[DLQ로 이동]

  R --> J

  S --> T[DLQ 분석/알림/리플레이]

  subgraph 모니터링 알람
    U[lag 실패율 DLQ 적재량]
    V[알람 lag 1000 5분 or 지연 2분]
  end
  J --> U
  U --> V

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class C,E layerClient;
class A layerApi;
class J,L,M,U,V layerService;
class D,F,G,H,I,O,P layerData;
class R,S,T layerExternal;
class B,K,N,Q layerDecision;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

<br>

## **[3-4] 데이터 구조 및 저장 정책**

**테이블**

- `outbox_event`
  - `event_id`(PK), `event_type`, `aggregate_id`, `payload(JSON)`, `status`, `created_at`, `published_at`
- `consumed_event`
  - `event_id`(PK), `consumer_name`, `processed_at`

**payload 정책**

- 공통 메타: `event_id`, `event_type`, `aggregate_id`, `created_at`
- 이벤트별 payload는 JSON 컬럼 사용
- payload 최대 크기: 256KB (초과 시 외부 스토리지 참조로 분리)
- `schemaVersion` 필드 포함, 필드 추가는 호환, 삭제는 2주 디프리케이션 후 제거

```json
{
  "eventId": "evt_20240201_000001",
  "eventType": "ReviewCreated",
  "aggregateId": "review_12345",
  "occurredAt": "2026-02-01T12:34:56+09:00",
  "payload": {
    "reviewId": 12345,
    "memberId": 10,
    "restaurantId": 55,
    "groupId": 7,
    "content": "맛있어요",
    "isRecommended": true
  }
}
```

<br>

## **[3-5] 재시도/DLQ 정책**

- 재시도 횟수: 최대 3회(최초 포함 4회)
- 백오프: `1s -> 5s -> 60s`
- DLQ 이동 기준: `retryCount > MAX` 또는 스키마 불일치/필수 데이터 누락

**DLQ 활용**

- 실패 원인 분석, 수동 재처리(리플레이), 품질 모니터링
- 반복 실패 메시지는 자동 분류/알림

<br>

## **[3-6] 모니터링/알람 정책**

- 모니터링 지표: consumer lag, 처리 실패율, DLQ 적재량
- 알람 기준
  - `lag >= 1,000`이 5분 지속 또는 처리 지연 `>= 2분`
  - 실패율 급증, DLQ 적재량 급증

<br>

## **[3-7] 보안/PII 정책**

- PII 최소화: 이벤트 payload에는 식별 가능한 개인정보 최소 포함
- 토큰화: 필요 시 식별자는 토큰/해시로 대체
- 암호화: 전송 구간 TLS, 저장 시 암호화(브로커/스토리지 기준)
- 로깅: 로그에는 PII 마스킹, 원문 저장 금지
- 접근 제어: 토픽/큐 권한 분리, 최소 권한 원칙

<br>

## **[3-8] 브로커 전환 기준 및 운영 기준**

- Redis Streams -> Kafka 전환 임계치
  - Redis 메모리 사용률 70% 이상이 24시간 지속
  - consumer lag 10,000 이상 또는 처리 지연 10분 이상
  - 메시지 보관 요구가 24시간 이상으로 확대

- Outbox 스캐너: 주기 1초, 배치 크기 100건(필요 시 500 확장)
- `consumed_event` 보관: 30일(1일 1회 배치 정리)
- `outbox_event` 보관: SENT 기준 14일(1일 1회 배치 정리)
- 이벤트 파티셔닝 기준: 엔티티 단위 키(`reviewId`, `chatRoomId`, `memberId`, `groupId`)

<br>

## **[3-9] 대안 전략(참고)**

- 트랜잭셔널 메시징(2PC/XA): 강한 일관성 vs 성능 저하
- CDC 기반 발행: 코드 변경 최소화 vs 이벤트 의미 재구성 비용
- Exactly-once(Kafka EOS): 정확성 강화 vs 운영 난이도 증가
- Dedup Store: Consumer 단순화 vs 저장소 장애 리스크

<br>

---

# **[4] 이외 고려사항들**

## **[4-1] 고려사항 체크리스트(성능/외부연동/정합성/보안)**

- **성능:**
    - Outbox 스캐너 주기 1초/배치 100건 기준으로 피크 시에도 lag 누적이 없는지 부하 테스트 수행
    - 핫 파티션 발생 가능 이벤트에 대해 파티션 키 분산 전략 검토
- **외부 연동 안정성:**
    - 알림 벤더 호출 실패 시 재시도(1s/5s/60s) 및 DLQ 격리
    - DLQ 적재 메시지에 대한 수동 리플레이 프로세스 운영
- **데이터 정합성:**
    - `eventId` 기반 멱등 처리(Consumer `consumed_event` UNIQUE) + 재시도 정책 준수
    - 엔티티 단위 키로 순서 보장 파티셔닝 적용
- **보안:**
    - payload PII 최소화, 로그 마스킹, 토픽 ACL 최소 권한 적용
    - 브로커/스토리지 전송 및 저장 암호화 적용

<br>

## **[4-2] 리스크 및 대응**

- **리스크:** 특정 엔티티 키 집중으로 핫 파티션이 발생할 수 있음  
  **제안:** 파티션 키 분산 또는 핫 키 별도 처리 큐 분리  
  **관측:** 특정 파티션 lag 급증 -> **대응:** 파티션 증설/키 분산(Owner: `@backend`, Due: `2026.02.01`)

- **리스크:** 재시도 폭주로 retry 큐가 병목이 될 수 있음  
  **제안:** retry 큐 소비자 분리 및 지수 백오프 준수  
  **관측:** retry 큐 적재량 급증 -> **대응:** retry consumer 스케일 아웃/임계치 조정(Owner: `@backend`, Due: `2026.02.01`)

<br>

---

# **[5] 테스트**

- **공통 테스트 규약 링크**
    - 공통 테스트 컨벤션 문서 참조

- **이 도메인에서 테스트해야 하는 것**
    - `eventId` 중복 발생 시 consumer 멱등 처리
    - 엔티티 단위 순서 보장(Review/Chat/Group 단위)
    - retry -> DLQ 이동 조건 및 알람 동작
    - outbox 발행 실패 후 재처리 시 누락 없이 재발행
    - schemaVersion 변경 시 구버전 consumer 호환

- **테스트에 필요한 준비물(추가해야 하는 것)**
    - 테스트 데이터: `outbox_event`, `consumed_event` 기본 시드
    - 테스트 더블: MQ broker(로컬 Redis Streams), 외부 알림 벤더 stub
    - 테스트 유틸: 고정 `eventId` 생성기/시간 제어

- **핵심 시나리오**
    1. Given 동일 이벤트 재발행, When consumer 처리, Then 중복 스킵
    2. Given 처리 실패 3회, When 재시도 초과, Then DLQ 이동
    3. Given ReviewUpdated/ReviewDeleted 역순 도착, When 처리, Then 최종 상태 일치

- **예외/경계 케이스**
    - payload 256KB 초과
    - schemaVersion 누락/불일치
    - retryCount 조작/음수

<br>

---

# **[6] 함께 논의하고 싶은 내용**

- 없음

<br>

---

# **[7] 용어 정의**

- **Outbox Pattern:** DB 트랜잭션 내 이벤트를 저장하고 별도 발행자로 publish하는 패턴
- **Inbox Pattern:** consumer가 처리 이력을 저장해 중복 처리를 차단하는 패턴
- **DLQ:** 반복 실패 메시지를 격리하는 큐/토픽
- **eventId:** 이벤트 멱등성 키
- **schemaVersion:** 이벤트 payload 스키마 버전
- **lag:** 브로커 소비 지연 정도

<br>

---

# **[8] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.17 | devon.woo - BE | 문서 초안 작성 | - |
