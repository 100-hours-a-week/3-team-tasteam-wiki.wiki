# [Troubleshooting] STG 채팅 Redis Stream 구독 이상 - BUSYGROUP 반복, 스레드 급증, Hikari 풀 이상 (2026-03-08)

## 문제 상황
- `2026-03-08 17:11 KST` 전후부터 JVM `Live Threads`가 `641 -> 2.26K`로 급증했다.
- 같은 구간에 `Direct Buffer Memory`가 `43 MiB -> 152 MiB`, `Direct Buffer Count`가 `29 -> 55` 수준으로 늘었다.
- CPU는 약 `0.12 core -> 0.5 core` 수준으로 올라갔고, `2 vCPU` 기준 `Load 1m`은 순간 `7.25`까지 치솟았다.
- `2026-03-08 17:40 KST` 이후 `Hikari Total Connections`가 `10 -> 0`으로 내려갔고, `Acquire Time`은 `10s`에 붙었다.
- 앱 로그에서는 아래 스케줄러 에러가 반복됐다.

```shell
Unexpected error occurred in scheduled task
org.springframework.data.redis.RedisSystemException: Error in execution
Caused by: io.lettuce.core.RedisBusyException: BUSYGROUP Consumer Group name already exists
```
<img width="1920" height="728" alt="스크린샷 2026-03-08 19 06 49" src="https://github.com/user-attachments/assets/e98d6eb9-d52c-4b72-b811-c59c43e4e584" />
<img width="1911" height="696" alt="스크린샷 2026-03-08 19 06 40" src="https://github.com/user-attachments/assets/aed9d1fc-48b7-4423-95eb-e9c5f7821371" />




- Heap, Old Gen, GC pause만 보면 즉시 OOM으로 무너진 패턴은 아니었다.

## 시간축
- 로그 타임스탬프는 UTC로 출력된다. `2026-03-08 08:54:37 UTC`는 `2026-03-08 17:54:37 KST`다.
- `08:11 UTC / 17:11 KST`
  - JVM thread, direct buffer, CPU, load가 계단형으로 상승했다.
- `08:40 UTC / 17:40 KST`
  - Hikari pool total connection이 줄기 시작했고 acquire time이 급등했다.
- `08:54 UTC / 17:54 KST`
  - `BUSYGROUP Consumer Group name already exists` 예외가 스케줄러 에러로 확인됐다.

## 확인된 원인 1. BUSYGROUP를 정상 케이스로 흡수하지 못함
- 채팅 구독 경로는 consumer group 생성 시 `XGROUP CREATE`를 먼저 호출한다.
- 이미 group이 있으면 Redis는 `BUSYGROUP`를 반환한다.
- 현재 코드는 예외 메시지 문자열에 `BUSYGROUP`가 들어 있으면 무시하려고 작성되어 있다.
- 실제 런타임에서는 바깥 예외가 `RedisSystemException("Error in execution")`로 감싸져 올라오고, `BUSYGROUP`는 내부 cause에 있다.
- 결과적으로 정상적으로 무시돼야 할 케이스가 스케줄러 에러로 다시 던져진다.
- 이 경로는 `30초 fixedDelay` 스케줄러에서 반복 호출된다.

관련 코드:
- `ChatStreamSubscriber.ensureGroupExists()`
  - https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java

## 확인된 원인 2. 활성 방 전체를 선구독하는 구조가 thread/direct memory 급증과 맞물림
- 앱 시작 시 `ChatStreamSubscriber.start()`가 `refreshSubscriptions()`를 바로 호출한다.
- `refreshSubscriptions()`는 `deleted_at is null`인 `chat_room` 전체 ID를 조회한다.
- 각 room마다 `container.receive(...)`로 Redis Stream subscription을 등록한다.
- `StreamMessageListenerContainer`는 executor를 별도로 넣지 않으면 기본 executor를 사용한다.
- Spring Data Redis 3.5.7 소스 기준 기본 executor는 `SimpleAsyncTaskExecutor`다.
- 이 구조에서는 room 수만큼 장기 poll task가 생길 수 있고, active room이 많으면 thread/direct buffer가 room 수에 비례해 커질 수 있다.
- `17:11 KST` 전후 지표에서 thread와 direct buffer가 동시에 계단형으로 튄 패턴은 이 구조와 잘 맞는다.

관련 코드:
- `ChatStreamSubscriber.start()`, `refreshSubscriptions()`, `registerRoomSubscription()`
  - https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java
- `ChatRoomRepository.findActiveRoomIds()`
  - https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/chat/repository/ChatRoomRepository.java
- `ChatStreamConfig.chatStreamListenerContainer()`
  - https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamConfig.java

## 보조 확인 사항
- `ChatStreamGroupNameProvider`는 앱 시작마다 랜덤 UUID를 붙여 consumer group 이름을 만든다.
- 이번 `BUSYGROUP`의 직접 원인은 아니지만, 재기동이 반복되면 Redis에 이전 group이 누적될 수 있다.
- 장기적으로는 group/consumer naming 전략도 운영 관점에서 다시 정리할 필요가 있다.

관련 코드:
- `ChatStreamGroupNameProvider`
  - https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamGroupNameProvider.java

## 추가 의심 지점
- `17:40 KST` 이후 `Hikari Total Connections = 0`, `Acquire Time = 10s`는 `BUSYGROUP`만으로는 설명되지 않는다.
- 이 구간은 별도 DB connectivity 문제이거나, 앱이 이미 자원 압박 상태에 들어간 뒤 pool 회복이 실패한 2차 증상일 가능성이 있다.
- 현재까지는 채팅 Redis Stream 구독 구조 문제는 확인됐고, Hikari 이상은 별도 로그 확인이 더 필요하다.

## 해결과정 2단계
1. 추가 기동 실패 로그를 확보했다.
2. 로그에서 공통적으로 아래 순서를 확인했다.
   - `Migration of schema "public" to version "202602101130 - create subgroup favorite restaurant" failed`
   - `Cannot resolve reference to bean 'jpaSharedEM_entityManagerFactory'`
   - `Unable to start web server`
3. 이 순서를 기준으로 보면 직접 기동 실패 원인은 Redis 스케줄러가 아니라 Flyway 마이그레이션 실패다.
4. 문제 파일을 다시 대조했다.
   - `V1__init.sql`에는 `subgroup_favorite_restaurant` 테이블이 이미 존재한다.
   - `V202602101130__create_subgroup_favorite_restaurant.sql`은 기존 테이블 위에 `UNIQUE` 2개와 `FK` 3개를 뒤늦게 추가한다.
   - `V202602101220__alter_subgroup_favorite_restaurant_soft_delete.sql`은 바로 다음 단계에서 그 `UNIQUE` 2개를 다시 내리고 최종 unique index를 `(member_id, restaurant_id, subgroup_id)` 기준으로 바꾼다.
5. STG/PROD 설정은 `baseline-on-migrate: true`, `out-of-order: true`다.
   - 늦게 추가된 `202602101130` migration이 이미 데이터가 쌓인 DB 위에서 뒤늦게 실행될 수 있다.
6. 현재 가장 유력한 실패 조건은 운영 데이터가 `202602101130`의 중간 제약을 만족하지 않는 경우다.
   - `(subgroup_id, restaurant_id)` 중복
   - `(restaurant_id, member_id)` 중복
   - `member`, `subgroup`, `restaurant` 중 하나를 참조하는 orphan 행
7. 더미 데이터 삽입 코드도 같이 확인했다.
   - `subgroup_favorite_restaurant` 삽입은 `ON CONFLICT DO NOTHING`을 사용한다.
   - 하지만 당시 unique 제약이 없었다면 충돌 자체가 발생하지 않아 중복 행이 그대로 들어갈 수 있다.
8. 정리하면 이번 추가 로그 기준 직접 장애는 Flyway다.
   - Redis `BUSYGROUP` 반복과 thread/direct memory 급증은 별도 문제이거나, 같은 시간대에 겹친 2차 증상으로 분리해서 봐야 한다.

## 인과 관계
```mermaid
flowchart LR
    A["활성 chat_room 전체 조회"] --> B["room별 Redis Stream 구독 등록"]
    B --> C["기본 SimpleAsyncTaskExecutor 사용"]
    C --> D["subscription마다 장기 poll task 생성"]
    D --> E["Live Threads / Direct Buffer 증가"]
    E --> F["CPU / Load 상승"]

    G["기존 consumer group 존재"] --> H["XGROUP CREATE 재호출"]
    H --> I["RedisSystemException wrapper"]
    I --> J["BUSYGROUP cause 누락"]
    J --> K["30초 주기 scheduled error 반복"]

    E --> L["앱 자원 압박"]
    L --> M["Hikari total 0 / acquire 10s"]

    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    class A,B,C,D,G,H,I,J,K primary
    class E,F accent
    class L,M note
```

## 다음 확인
- DB에서 활성 chat room 수 확인
  - `select count(*) from chat_room where deleted_at is null;`
- 문제 시간대 thread dump 확인
  - `StreamPollTask`, `SimpleAsyncTaskExecutor`, `lettuce`, `epoll` 관련 thread 수 확인
- `17:40 KST ~ 17:50 KST` 애플리케이션 로그 추가 확인
  - `HikariPool`
  - `Connection is not available`
  - `Failed to validate connection`
  - `PSQLException`

운영 DB 확인 SQL:

```sql
select subgroup_id, restaurant_id, count(*)
from subgroup_favorite_restaurant
group by 1, 2
having count(*) > 1;

select restaurant_id, member_id, count(*)
from subgroup_favorite_restaurant
group by 1, 2
having count(*) > 1;

select sfr.*
from subgroup_favorite_restaurant sfr
left join member m on m.id = sfr.member_id
where m.id is null;

select sfr.*
from subgroup_favorite_restaurant sfr
left join subgroup s on s.id = sfr.subgroup_id
left join restaurant r on r.id = sfr.restaurant_id
where s.id is null or r.id is null;
```

## 현재 판단
- 1차 진단에서는 채팅 Redis Stream 구독 구조와 `BUSYGROUP` 반복 예외를 주된 원인 후보로 봤다.
- 2차 로그 확보 후 직접 기동 실패 원인은 Flyway `V202602101130` 마이그레이션 실패로 좁혀졌다.
- 현재 가장 유력한 실제 데이터 원인은 `subgroup_favorite_restaurant`의 중복 행 또는 FK orphan 행이다.
- Redis `BUSYGROUP` 로그와 thread/direct memory 급증은 여전히 별도 운영 이슈로 남아 있다.
- 따라서 우선순위는 두 갈래다.
  - 기동 복구: Flyway 실패 원인이 되는 운영 데이터 정합성 확인
  - 구조 개선: room 전체 선구독 구조와 `BUSYGROUP` 예외 처리 보완

## 복구 실행 절차
### 1. 우선순위 분리
- 기동 복구는 Flyway 실패를 먼저 다룬다.
- Redis `BUSYGROUP` 반복과 thread/direct memory 급증은 기동 복구 이후 별도 후속 작업으로 분리한다.
- 같은 시간대에 겹쳤더라도, 이번 추가 로그 기준 직접 기동 실패 원인은 `V202602101130`이다.

### 2. 복구 전 고정
- 반복 재기동과 자동 재배포를 먼저 멈춘다.
- 운영 DB 스냅샷 또는 백업을 먼저 확보한다.
- `flyway_schema_history` 상태를 먼저 캡처한다.

```sql
select installed_rank, version, description, success, installed_on
from flyway_schema_history
where version in ('202602101130', '202602101220')
order by installed_rank;
```

### 3. 데이터 진단
- 먼저 현재 데이터가 최종 코드 계약을 깨는지 확인한다.
- 그 다음 `202602101130`의 중간 제약만 깨는지 확인한다.

최종 코드 계약 기준 중복:

```sql
select member_id, subgroup_id, restaurant_id, count(*)
from subgroup_favorite_restaurant
where deleted_at is null
group by 1, 2, 3
having count(*) > 1;
```

중간 migration 기준 중복:

```sql
select subgroup_id, restaurant_id, count(*)
from subgroup_favorite_restaurant
group by 1, 2
having count(*) > 1;

select restaurant_id, member_id, count(*)
from subgroup_favorite_restaurant
group by 1, 2
having count(*) > 1;
```

FK orphan 확인:

```sql
select sfr.*
from subgroup_favorite_restaurant sfr
left join member m on m.id = sfr.member_id
where m.id is null;

select sfr.*
from subgroup_favorite_restaurant sfr
left join subgroup s on s.id = sfr.subgroup_id
left join restaurant r on r.id = sfr.restaurant_id
where s.id is null or r.id is null;
```

### 4. 판정 기준
- `(member_id, subgroup_id, restaurant_id)` 중복이 있으면 현재 코드 계약 기준으로도 데이터 정리가 필요하다.
- FK orphan가 있으면 FK 추가 전에 orphan 정리가 먼저다.
- `(subgroup_id, restaurant_id)` 또는 `(restaurant_id, member_id)` 중복만 있고 최종 3컬럼 중복은 없다면, 운영 데이터를 삭제해서 `202602101130`에 억지로 맞추는 것은 위험하다.
- 이유:
  - 현재 코드와 다음 migration(`202602101220`)의 최종 계약은 `(member_id, restaurant_id, subgroup_id)` unique이기 때문이다.
  - `202602101130`의 두 `UNIQUE`는 중간 상태 제약으로 보이며, 현재 모델과 장기적으로 맞지 않는다.

### 5. 권장 복구 경로
- 권장 경로는 운영 데이터를 `202602101130`의 임시 제약에 맞추는 것이 아니라, 최종 코드 계약에 맞춰 복구하는 방식이다.
- 기준은 아래와 같다.
  - `deleted_at` 컬럼 존재
  - 최종 unique index: `(member_id, restaurant_id, subgroup_id) WHERE deleted_at IS NULL`
  - orphan 정리 후 필요한 FK 추가
- 배포 브랜치에서는 `202602101130`와 `202602101220`가 현재 운영 DB에서도 실패하지 않도록 적용 전략을 함께 정리한다.
- 선택지는 두 가지다.
  - 권장: 두 migration의 운영 적용 경로를 final contract 기준 idempotent하게 교정한 핫픽스 배포
  - 차선: 운영 DB를 final contract에 먼저 맞춘 뒤, 승인 하에 `flyway_schema_history` 정합화
- 수동 `flyway_schema_history` 조작은 최후 수단으로 본다.

### 6. 복구 후 검증
- Flyway 로그에 `Migration failed`가 더 이상 나오지 않아야 한다.
- 앱 기동 시 `entityManagerFactory` 생성 오류가 없어야 한다.
- `/actuator/health`가 `UP`이어야 한다.
- `subgroup_favorite_restaurant` 관련 중복/orphan 점검 SQL이 모두 비정상 건수 0이어야 한다.
- 기동 복구 이후에는 별도 후속으로 Redis `BUSYGROUP` 반복과 thread/direct memory 급증 문제를 다시 본다.

### 7. 후속 작업
- `subgroup_favorite_restaurant` migration 경로는 중간 제약과 최종 제약이 어긋난 상태라, 운영 재현성과 가독성 기준으로 정리할 필요가 있다.
- `out-of-order: true` 환경에서는 늦게 들어온 migration이 기존 운영 데이터에 다시 적용될 수 있으므로, 이후 migration은 중간 상태 제약보다 최종 계약 기준 idempotent SQL로 유지하는 편이 안전하다.
