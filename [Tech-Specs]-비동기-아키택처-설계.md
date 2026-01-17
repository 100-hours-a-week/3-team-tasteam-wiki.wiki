# 비동기 아키텍처 초안 (1) 비동기 작업 후보

소/중규모 운영 기준으로, 사용자 응답 경로에서 분리할 필요가 큰 작업만 추린다.

## Main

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

## Sub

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

---

# 이벤트 성격 정리

멱등성과 순서 보장은 대부분 필요하지만, **순서 기준(엔티티 단위)과 중복 처리 전략**이 다르다.

| 이벤트 | 중복 처리(멱등) | 순서 필요 | 비고 |
|---|---|---|---|
| `NotificationRequested` | 필요 | 불필요 | `messageId` 단위 중복 제거, 벤더 실패 시 재시도 큐 필요 |
| `ReviewCreated` | 필요 | 필요(리뷰 단위) | 동일 `reviewId` 기준 최신 상태만 반영 |
| `ReviewUpdated` | 필요 | 필요(리뷰 단위) | 업데이트 순서가 뒤바뀌면 최신 필드 덮어쓰기 위험 |
| `ReviewDeleted` | 필요 | 필요(리뷰 단위) | 삭제는 최종 상태 보장 필요 |
| `MemberWithdrawn` | 필요 | 필요(회원 단위) | 탈퇴 이후 후속 처리만 허용, 재가입 플로우와 충돌 방지 |
| `GroupJoined` | 필요 | 필요(회원/그룹 단위) | 가입/탈퇴 순서 보장, 중복 가입 무시 |
| `GroupLeft` | 필요 | 필요(회원/그룹 단위) | 중복 탈퇴는 noop 처리 |
| `SubgroupJoined` | 필요 | 필요(회원/하위그룹 단위) | 가입/탈퇴 순서 보장 |
| `SubgroupLeft` | 필요 | 필요(회원/하위그룹 단위) | 중복 탈퇴는 noop 처리 |
| `ImageUploaded` | 필요 | 불필요 | 썸네일/메타 생성은 재시도 가능 |
| `ChatMessageCreated` | 필요 | 필요(채팅방 단위) | 메시지 순서 보장 필요, 동일 메시지 중복 방지 |
| `SubgroupFavoriteAdded` | 필요 | 필요(회원/하위그룹 단위) | 추가/삭제 순서 보장 |
| `SubgroupFavoriteRemoved` | 필요 | 필요(회원/하위그룹 단위) | 중복 삭제는 noop 처리 |
| `GroupRequestSubmitted` | 필요 | 필요(신청 단위) | 리뷰(승인/반려) 이전에 제출 이벤트 도착 보장 |
| `GroupRequestReviewed` | 필요 | 필요(신청 단위) | 중복 처리 방지, 승인/반려 1회 보장 |

---

# MQ/비동기에서 신경써야 할 점

- **멱등성 키 설계:** `eventId`/`messageId`/도메인 키 조합으로 중복 소비 방지
- **순서 보장 범위:** 엔티티 단위(예: `reviewId`, `chatRoomId`)로 파티셔닝/컨슈머 라우팅
- **재시도 정책:** 즉시 재시도 횟수/백오프, 실패 시 DLQ로 이동 기준 명확화
- **가시성/모니터링:** 처리 지연(lag), 실패율, DLQ 적재량 모니터링
- **처리 시간 제한:** 장기 작업은 워커 분리, 타임아웃/서킷브레이커 적용
- **중복/유실 대비:** at-least-once 기준에서 중복 허용 설계, 유실 검증 로깅

---

# DLQ/재시도 정책(구현 방식)

## DLQ 구성

- DLQ는 **별도 큐/토픽**으로 분리한다.
- 목적: 실패 메시지를 본 큐에서 격리해 원인 분석/재처리/알림을 수행한다.

## 재시도 흐름

1. Consumer 처리 실패
2. 메시지에 `retryCount` 증가
3. `retryCount < MAX`이면 retry 큐로 재발행(또는 지연 후 재처리)
4. `retryCount >= MAX`이면 DLQ로 이동

## 재시도 횟수 제한 방식

- 메시지 헤더/메타에 `retryCount`를 저장
- Consumer가 실패 시 `retryCount + 1`로 재발행
- MAX 초과 시 DLQ로 라우팅

## Redis Streams 예시(개념)

- `stream:main` → 처리 실패 시 `stream:retry`로 이동(`retryCount++`)
- `stream:retry`에서 지연 재처리(스케줄러/워커)
- `retryCount` 초과 시 `stream:dlq`로 이동

## Kafka 예시(개념)

- `topic.main` → 실패 시 `topic.retry`로 재발행(`retryCount++`)
- `topic.retry` 소비 실패가 반복되면 `topic.dlq`로 이동

---

# 비동기 아키텍처 설계(Outbox + eventId + Consumer DB 멱등성)

## 핵심 아이디어

- **Outbox Pattern**으로 DB 트랜잭션과 이벤트 발행을 원자적으로 묶는다.
- **eventId**를 모든 이벤트에 부여하고, Consumer가 **소비 이력 테이블**에 기록해 중복 처리를 차단한다.
- Broker는 **at-least-once**로 운용하고, 중복 처리를 멱등성으로 흡수한다.
- Consumer 측 `consumed_event` 방식은 **Inbox Pattern**으로 간주한다.

## 현재 적용/운영 방식(소/중규모 기준)

- **멱등성:** `eventId` 기반으로 `consumed_event`(Inbox) UNIQUE 처리, 중복 소비는 skip
- **재처리 메커니즘:** `retryCount` 증가 방식으로 retry 큐 운영, MAX 초과 시 DLQ 이동
- **큐/토픽 모니터링:** consumer lag/처리 실패율/DLQ 적재량을 모니터링 대상 지표로 설정
- **DLQ:** 별도 큐/토픽으로 분리해 원인 분석 및 수동/자동 재처리
- **메시지 유실 방지:** Outbox로 발행 유실 방지 + at-least-once 소비 + 중복 허용 설계
- **알람 정책:** 실패율 급증, DLQ 적재량 급증, lag 임계치 초과 시 알람

## 전체 흐름(요약)

1. 도메인 트랜잭션에서 비즈니스 데이터 변경 + `outbox_event` insert
2. Outbox Publisher가 미발행 이벤트를 MQ로 publish
3. Consumer는 처리 전 `consumed_event`에 `eventId` 삽입 시도
4. 삽입 성공 시 업무 처리, 실패(중복) 시 skip
5. 처리 실패 시 재시도, 임계 실패는 DLQ로 이동

## Mermaid(Sequence)

```mermaid
sequenceDiagram
  participant API as API/서비스
  participant DB as 애플리케이션 DB
  participant OB as Outbox 발행자
  participant MQ as 메시지 큐
  participant C as 컨슈머

  API->>DB: 트랜잭션 시작
  API->>DB: 도메인 데이터 저장
  API->>DB: outbox_event 저장(eventId, type, payload)
  API->>DB: 트랜잭션 커밋

  OB->>DB: 미발행 이벤트 조회(status=NEW)
  OB->>MQ: 이벤트 발행(eventId, payload)
  OB->>DB: outbox_event 상태 SENT로 변경

  MQ->>C: 이벤트 전달
  C->>DB: consumed_event 삽입(eventId)
  alt 최초 처리
    C->>DB: 비즈니스 후속 처리
    C->>MQ: ack
  else 중복 이벤트
    C->>MQ: ack(스킵)
  end
```

## 데이터 구조(요약)

- `outbox_event`
  - `event_id`(PK), `event_type`, `aggregate_id`, `payload(JSON)`, `status`, `created_at`, `published_at`
- `consumed_event`
  - `event_id`(PK), `consumer_name`, `processed_at`

### 이벤트 데이터 저장 방식

- **저장소:** RDB 테이블(Outbox) 사용
- **payload:** 이벤트별 스키마가 다르므로 JSON 컬럼으로 저장
- **공통 메타:** `event_id`, `event_type`, `aggregate_id`, `created_at` 등은 고정 필드로 관리
- **NoSQL 필요 여부:** 현재 규모에서는 불필요, 대규모 스트림/장기 보관 시점에 검토

예시 payload(JSON)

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

## 멱등성 정책

- **Producer:** 동일 비즈니스 요청 재시도 시 동일 `eventId` 재사용 또는 중복 감지
- **Consumer:** `eventId` 기반 중복 차단(UNIQUE) + 실패 재시도
- **업무 처리:** side-effect 테이블에 `eventId` 보관해 재처리 방어

## 운영 포인트

- Outbox 스캐너 주기/배치 크기 조정(피크 시에도 지연이 누적되지 않도록)
- `outbox_event` 재처리 정책(미발행 이벤트 재전송)
- `consumed_event` 보관 기간/정리 정책(성능 고려)

---

# Queue 정리 (Redis Streams ↔ Kafka)

## 공통 기능(동일하게 제공)

- 비동기 메시지 발행/구독(Pub/Sub)
- 소비자 그룹 기반 병렬 처리
- 메시지 재처리(ack 기반 처리 실패 시 재시도)
- 확장 가능한 컨슈머 수평 확장
- 지연/버퍼링을 통한 피크 흡수

## 차이점(핵심 비교)

- Redis Streams
  - 장점: 운영 단순, 낮은 초기 비용, Redis 기반으로 빠른 응답/간단한 구조
  - 한계: 장기 보관/대용량 로그에 불리, 클러스터링/스토리지 확장 한계
  - 적합: 소/중규모 트래픽, 짧은 메시지 보관, 단일 서비스 중심

- Kafka
  - 장점: 대용량/장기 보관, 높은 처리량, 파티션 기반 확장성
  - 한계: 운영 복잡, 초기 인프라 비용 높음, 클러스터 관리 필요
  - 적합: 다수 서비스 구독, 대규모 이벤트 스트림, 데이터 파이프라인 확장

## Redis Streams → Kafka 전환 시점(섹션별 기준)

1. **트래픽 증가**
   - Redis consumer lag가 지속적으로 증가(피크 이후에도 backlog 누적)
   - 단일 인스턴스 Redis 메모리 사용률이 임계치 근접

2. **메시지 보관 요구 증가**
   - 이벤트 재처리 범위가 “수시간~수일” 단위로 확장 필요
   - audit/telemetry 등 장기 보관 요구 발생

3. **멀티 서비스 구독 증가**
   - 동일 이벤트를 2개 이상 서비스에서 안정적으로 소비
   - 서비스 간 소비 속도 차이로 Redis 처리 병목 발생

4. **운영/관측 요구 증가**
   - topic별 처리량/lag 모니터링과 리플레이가 필수
   - 장애 복구 시 재처리 범위를 명확히 관리해야 함
