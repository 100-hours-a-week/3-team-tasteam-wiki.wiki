# [BE] 병목/장애 예상지점 탐색 - 요청 핫패스

이 문서는 사용자 요청이 가장 많이 타는 경로에서, 실제로 어디가 먼저 막힐 수 있는지 정리한 운영 노트다.  
핵심은 수치 점수보다 원인-신호-확인 순서를 빠르게 잡는 것이다.

## 먼저 보는 흐름

```mermaid
flowchart LR
  A["Client Request"] --> B["Controller"]
  B --> C["Service"]
  C --> D["Repository / Query"]
  C --> E["Async Executor"]
  C --> F["Redis / MQ"]
  C --> G["External I/O <br /> AI / FCM / Email / S3"]
  D --> H["RDS"]
```

## 1) 검색 경로

### 어디서 문제가 시작되나
- `SearchService.search`에서 검색 쿼리 + 썸네일/카테고리 조회 + 검색 히스토리 비동기 기록이 같이 움직인다.
- 요청량이 늘면 한 번의 API 호출이 DB 조회를 여러 갈래로 발생시킨다.

### 왜 위험한가
- 검색 메인 쿼리 자체가 무거워지면 바로 응답 지연으로 이어진다.
- 검색 히스토리 비동기 처리 큐가 밀리면, 트래픽 피크 구간에서 지연이 뒤늦게 누적된다.

### 먼저 보이는 신호
- 검색 API p95/p99가 먼저 상승한다.
- RDS active sessions, fetch/sec가 같이 오른다.
- `search_history` executor queue가 줄지 않고 계속 쌓인다.

### 확인할 메트릭
- HTTP: `http_server_requests_seconds_bucket` (검색 URI 위주 p95/p99)
- DB: `hikaricp_connections_pending`, `hikaricp_connections_active`
- DB: RDS `Active sessions`, `Fetch data (SELECT)`, `QPS`
- Async: `executor_queued_tasks{name="search_history"}`, `executor_active_threads{name="search_history"}`

### 바로 볼 코드
- `app-api/src/main/java/com/tasteam/domain/search/service/SearchService.java`
- `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
- `app-api/src/main/java/com/tasteam/domain/search/service/SearchHistoryRecorder.java`

### 짧은 대응
- 검색 쿼리와 부가 조회를 분리해서 관측한다.
- 검색 히스토리는 트래픽 급증 구간에서 샘플링 또는 배치화 검토.
- 검색 경로는 쿼리 계획과 executor 큐를 같이 본다.

---

## 2) 음식점 목록/상세 경로

### 어디서 문제가 시작되나
- `RestaurantService.getRestaurants`, `getGroupRestaurants`, `getRestaurantDetail` 경로에서
  거리 계산 쿼리, 카테고리 조회, 이미지 조회, AI 요약 조회가 연쇄적으로 실행된다.

### 왜 위험한가
- 사용자 입장에서는 한 API지만 내부에서는 조합 조회가 많아져 DB 비용이 쉽게 커진다.
- 목록 요청이 몰리면 이미지/요약 조회가 붙으면서 응답 시간 편차가 커진다.

### 먼저 보이는 신호
- 음식점 목록 API p95/p99가 빠르게 튄다.
- DB active connection이 상단에서 머문다.
- RDS temp file, sort 비용 지표가 올라간다.

### 확인할 메트릭
- HTTP: `http_server_requests_seconds_bucket` (restaurants 관련 URI)
- DB Pool: `hikaricp_connections_pending`, `hikaricp_connections_timeout_total`
- RDS: `Fetch data (SELECT)`, `Temp File (Bytes)`, `Number of active connections`

### 바로 볼 코드
- `app-api/src/main/java/com/tasteam/domain/restaurant/service/RestaurantService.java`
- `app-api/src/main/java/com/tasteam/domain/restaurant/repository/impl/RestaurantQueryRepositoryImpl.java`
- `app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantRepository.java`

### 짧은 대응
- 목록 API는 조회 단계를 분리해 병목 지점을 먼저 고정한다.
- 거리/정렬 쿼리는 실행계획으로 다시 확인한다.
- 상세 API는 조합 조회를 단계별로 끊어서 타임라인을 남긴다.

---

## 3) 채팅 경로

### 어디서 문제가 시작되나
- `ChatService`는 메시지 조회/전송 중 DB 조회와 파일 조회를 같이 처리한다.
- 실시간 전달은 Redis Stream 구독/재처리(`ChatStreamSubscriber`)가 담당한다.

### 왜 위험한가
- 채팅은 요청 수보다 이벤트 수가 더 많아진다.
- Stream pending이 누적되면 지연이 갑자기 커지고, 일부 메시지는 뒤늦게 전달된다.

### 먼저 보이는 신호
- 사용자 체감상 메시지 도착이 늦어진다.
- Redis command time 상위 명령이 치솟는다.
- Stream recover 작업이 자주 돌아도 pending이 줄지 않는다.

### 확인할 메트릭
- Redis: `Total Time Spent by Command / sec`, `Average Time Spent by Command / sec`
- Redis: `Connected/Blocked Clients`, `Network I/O`
- WebSocket: `ws_heartbeat_timeout_total`, `ws_connections_active`
- DB: `hikaricp_connections_active` (채팅 API 동시 증가 시)

### 바로 볼 코드
- `app-api/src/main/java/com/tasteam/domain/chat/service/ChatService.java`
- `app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java`
- `app-api/src/main/java/com/tasteam/domain/chat/presence/ChatRoomPresenceRegistry.java`

### 짧은 대응
- pending 메시지 누적 기준을 정하고 알람을 건다.
- Stream 소비 지연과 Redis command time을 같은 타임라인에서 본다.
- 채팅 경로는 API 지연보다 이벤트 지연을 먼저 확인한다.

---

## 4) 알림 경로

### 어디서 문제가 시작되나
- 알림 생성은 outbox에 적재되고, 스캐너가 주기적으로 읽어 MQ 발행한다.
- 소비자는 `NotificationMessageQueueConsumer`에서 처리하고 실패 시 재시도/DLQ로 보낸다.
- 발송은 `NotificationDispatcher`에서 FCM/Email/Web 채널로 분기한다.

### 왜 위험한가
- outbox backlog가 누적되면 장애가 나지 않아도 알림이 늦게 도착한다.
- 외부 채널 지연이 길어지면 소비 속도가 떨어져 retry와 DLQ가 빠르게 증가한다.

### 먼저 보이는 신호
- outbox pending이 줄지 않고 오래된 이벤트가 남는다.
- MQ consume fail 비율이 올라간다.
- FCM/Email circuit open 이벤트가 반복된다.

### 확인할 메트릭
- MQ: `mq_publish_count_total`, `mq_consume_count_total`, `mq_consume_latency_seconds`
- Analytics/Outbox: `analytics_user_activity_dispatch_retry_total`, `analytics_user_activity_dispatch_execute_total`
- DB: RDS `Transactions`, `Update data`, `Active connections`
- App: `hikaricp_connections_pending`, HTTP 5xx

### 바로 볼 코드
- `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java`
- `app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java`
- `app-api/src/main/java/com/tasteam/domain/notification/dispatch/NotificationDispatcher.java`
- `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxJdbcRepository.java`

### 짧은 대응
- outbox backlog와 oldest age를 운영 기준 지표로 둔다.
- DLQ 유입이 생기면 채널별 실패 원인부터 분리한다.
- 재시도 정책은 트래픽 피크 기준으로 다시 조정한다.

---

## 운영에서 바로 쓰는 확인 순서
1. 사용자 체감 장애부터 고정한다. 검색 지연인지, 채팅 지연인지, 알림 지연인지 먼저 나눈다.
2. 해당 경로의 HTTP p95/p99와 DB pool pending을 같이 본다.
3. 비동기 경로면 executor queue, MQ consume fail, retry 지표를 붙여 본다.
4. Redis를 쓰는 경로면 command time 상위 명령과 blocked clients를 같이 본다.
5. 외부 연동 경로면 timeout/error 비율과 circuit open 이벤트를 먼저 확인한다.

## 참고
- [Tasteam Spring Boot Statistics](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/spring-monito.json)
- [Tasteam Redis Dashboard](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/redis-monito.json)
- [Tasteam PostgreSQL RDS Dashboard](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/rds-monito.json)
