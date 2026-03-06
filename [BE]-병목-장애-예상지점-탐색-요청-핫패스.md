# [BE] 병목/장애 예상지점 탐색 - 요청 핫패스

## 범위
- `domain/search`
- `domain/restaurant`
- `domain/chat`
- `domain/notification`

## 핫패스 맵
- 검색: `SearchController -> SearchService -> SearchQueryRepositoryImpl + FileService + RestaurantFoodCategoryRepository`
- 음식점 목록/상세: `RestaurantController -> RestaurantService -> RestaurantQueryRepositoryImpl + RestaurantImageService + RestaurantAiSummaryService`
- 채팅: `ChatController -> ChatService -> ChatMessageRepository + FileService + ChatStreamPublisher`
- 알림: `NotificationMessageQueueConsumer -> NotificationDispatcher -> NotificationService/FcmPushService/EmailSender`

## 후보 목록

### BTL-REQ-001
1. BTL-ID: `BTL-REQ-001`
2. 경로(Controller→Service→Repo/Infra): `SearchController -> SearchService.search -> SearchQueryRepositoryImpl.searchRestaurantsByKeyword`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/search/service/SearchService.java`, `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS QPS`, `RDS Fetch data (SELECT)`, `RDS Active sessions`, `RDS Number of active connections`, `hikaricp.connections.pending`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-REQ-002
1. BTL-ID: `BTL-REQ-002`
2. 경로(Controller→Service→Repo/Infra): `RestaurantController -> RestaurantService.getRestaurants/getGroupRestaurants -> RestaurantQueryRepositoryImpl + RestaurantImageService + RestaurantAiSummaryService`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/service/RestaurantService.java`, `app-api/src/main/java/com/tasteam/domain/restaurant/repository/impl/RestaurantQueryRepositoryImpl.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Fetch data (SELECT)`, `RDS Temp File (Bytes)`, `RDS Active sessions`, `RDS Number of active connections`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-REQ-003
1. BTL-ID: `BTL-REQ-003`
2. 경로(Controller→Service→Repo/Infra): `ChatController -> ChatService.getMessages/sendMessage -> ChatMessageRepository + FileService + ChatStreamPublisher`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB+Cache`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/chat/service/ChatService.java`, `app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamPublisher.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Number of active connections`, `RDS QPS`, `Redis Total Commands / sec`, `Redis Average Time Spent by Command / sec`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-REQ-004
1. BTL-ID: `BTL-REQ-004`
2. 경로(Controller→Service→Repo/Infra): `NotificationMessageQueueConsumer.handleMessage -> NotificationDispatcher.dispatch -> NotificationService/FcmPushService/EmailSender`
3. 병목 유형(DB/Txn/Async/Cache/IO): `IO`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java`, `app-api/src/main/java/com/tasteam/domain/notification/dispatch/NotificationDispatcher.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `RDS Number of active connections`, `Redis Total Commands / sec`, `Redis Network I/O`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `3`
9. 우선순위 점수: `36`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

## 후순위 백로그
- `admin` 영역 조회/집계 API
- `batch` 영역 장시간 작업 경로
- `dummy` 데이터 시드 경로
