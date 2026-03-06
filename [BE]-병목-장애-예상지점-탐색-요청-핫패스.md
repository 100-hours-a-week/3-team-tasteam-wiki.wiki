# [BE] 요청 경로 병목/장애 예상 지점 노트

## 이 문서가 하는 일
- 사용자 요청이 많이 몰리는 경로에서 어디가 먼저 느려지는지 정리한다.
- 장애가 났을 때 바로 확인할 지표와 로그 위치를 같이 묶어둔다.
- 점수표보다 원인과 신호를 먼저 본다.

## 요청 흐름

```mermaid
flowchart LR
  A["클라이언트 요청"] --> B["Controller"]
  B --> C["Service"]
  C --> D["Repository"]
  C --> E["Async Executor"]
  C --> F["Redis / MQ"]
  C --> G["외부 연동 <br /> AI / FCM / Email / S3"]
  D --> H["RDS"]
```

## 검색 API

- 문제 지점:
  - 검색 본문 조회와 부가 조회가 같이 묶여 있다.
  - 검색 히스토리 기록은 비동기 큐를 추가로 사용한다.
- 왜 느려지나:
  - 검색 쿼리가 무거워지면 응답 시간이 바로 올라간다.
  - 피크 시간대에는 비동기 큐 적체가 누적되어 지연이 뒤늦게 커진다.
- 먼저 보이는 신호:
  - 검색 API p95, p99 상승
  - DB active sessions, fetch 증가
  - search_history 큐 길이 증가
- 확인할 지표:
  - `http_server_requests_seconds_bucket` (검색 URI 중심)
  - `hikaricp_connections_pending`, `hikaricp_connections_active`
  - RDS `Active sessions`, `Fetch data (SELECT)`, `QPS`
  - `executor_queued_tasks{name="search_history"}`
- 코드 위치:
  - `app-api/src/main/java/com/tasteam/domain/search/service/SearchService.java`
  - `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
  - `app-api/src/main/java/com/tasteam/domain/search/service/SearchHistoryRecorder.java`
- 짧은 대응:
  - 메인 검색 쿼리와 부가 조회를 분리 측정한다.
  - 검색 히스토리는 피크 구간에서 샘플링 또는 배치화를 검토한다.

## 음식점 목록/상세 API

- 문제 지점:
  - 거리 계산, 카테고리, 이미지, AI 요약이 한 요청에서 연쇄 조회된다.
- 왜 느려지나:
  - 사용자 1요청 대비 내부 DB 조회 갈래가 많아지면 병목이 빠르게 커진다.
  - 정렬/거리 계산 비용이 높으면 DB 부하가 길게 남는다.
- 먼저 보이는 신호:
  - 음식점 목록 API p95, p99 급등
  - Hikari pending 증가
  - RDS temp file, sort 비용 증가
- 확인할 지표:
  - `http_server_requests_seconds_bucket` (restaurants URI)
  - `hikaricp_connections_pending`, `hikaricp_connections_timeout_total`
  - RDS `Fetch data (SELECT)`, `Temp File (Bytes)`, `Number of active connections`
- 코드 위치:
  - `app-api/src/main/java/com/tasteam/domain/restaurant/service/RestaurantService.java`
  - `app-api/src/main/java/com/tasteam/domain/restaurant/repository/impl/RestaurantQueryRepositoryImpl.java`
  - `app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantRepository.java`
- 짧은 대응:
  - 목록 API 단계별 소요 시간을 먼저 쪼개서 기록한다.
  - 거리/정렬 쿼리는 실행계획으로 재검증한다.

## 채팅 경로

- 문제 지점:
  - 메시지 조회/전송 경로에서 DB 조회와 파일 조회가 동시에 일어난다.
  - 실시간 전달은 Redis Stream 구독, pending 복구 로직을 탄다.
- 왜 느려지나:
  - API 트래픽보다 이벤트량이 커지면 Stream 처리 지연이 먼저 커진다.
  - pending이 누적되면 실시간 전달이 아닌 지연 전달 형태가 된다.
- 먼저 보이는 신호:
  - 메시지 도착 지연 체감
  - Redis command duration 상위 명령 급등
  - recover 작업 후에도 pending이 줄지 않음
- 확인할 지표:
  - Redis `Average Time Spent by Command / sec`
  - Redis `Total Time Spent by Command / sec`
  - Redis `Connected/Blocked Clients`, `Network I/O`
  - `ws_heartbeat_timeout_total`, `ws_connections_active`
- 코드 위치:
  - `app-api/src/main/java/com/tasteam/domain/chat/service/ChatService.java`
  - `app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java`
  - `app-api/src/main/java/com/tasteam/domain/chat/presence/ChatRoomPresenceRegistry.java`
- 짧은 대응:
  - pending 길이와 소비 지연을 같은 화면에서 본다.
  - 채팅은 HTTP 지연보다 이벤트 지연을 우선 판단한다.

## 알림 경로

- 문제 지점:
  - outbox 적재 -> 스캐너 발행 -> MQ 소비 -> 채널 발송 흐름이 길다.
  - 실패 시 재시도와 DLQ로 넘어가며 지연이 누적된다.
- 왜 느려지나:
  - outbox backlog가 쌓이면 장애가 없어도 전달 시간이 늦어진다.
  - 외부 채널(FCM/Email) 지연이 소비 속도를 낮춰 fail, retry를 키운다.
- 먼저 보이는 신호:
  - outbox pending, oldest age 증가
  - MQ consume fail 증가
  - circuit open 이벤트 반복
- 확인할 지표:
  - `mq_publish_count_total`, `mq_consume_count_total`, `mq_consume_latency_seconds`
  - `analytics_user_activity_dispatch_retry_total`
  - `analytics_user_activity_dispatch_execute_total`
  - RDS `Transactions`, `Update data`, `Active connections`
- 코드 위치:
  - `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java`
  - `app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java`
  - `app-api/src/main/java/com/tasteam/domain/notification/dispatch/NotificationDispatcher.java`
  - `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxJdbcRepository.java`
- 짧은 대응:
  - backlog와 oldest age를 운영 알람 기준으로 둔다.
  - DLQ 증가 시 채널별 실패 원인을 먼저 분리한다.

## 실제 장애 대응 순서
1. 어떤 기능이 느린지 먼저 고정한다. 검색, 음식점, 채팅, 알림 중 하나로 좁힌다.
2. 해당 API의 p95, p99와 DB pool pending을 같이 본다.
3. 비동기 경로면 executor queue, MQ fail, retry 지표를 바로 붙여 본다.
4. Redis 경로면 blocked clients와 command duration 상위 항목을 같이 본다.
5. 외부 연동 경로면 timeout, error, circuit open 이벤트를 먼저 확인한다.

## 같이 보는 대시보드
- `3-team-Tasteam-cloud/monitoring/spring-monito.json`
- `3-team-Tasteam-cloud/monitoring/redis-monito.json`
- `3-team-Tasteam-cloud/monitoring/rds-monito.json`
