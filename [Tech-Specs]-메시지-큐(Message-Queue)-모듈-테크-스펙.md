| 항목 | 내용 |
|---|---|
| 문서 제목 | 메시지 큐(Message Queue) 모듈 테크 스펙 |
| 문서 목적 | 메시지 큐 모듈의 경계, 구성 요소, 실행 흐름, 확장 전략(Redis Stream -> Kafka)을 정의한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.02.14 |
| 최종 수정일 | 2026.02.28 |
| 문서 버전 | v0.2 |

<br>

# 메시지 큐(Message Queue) - 테크 스펙

---

# **[1] 배경 (Background)**

## **[1-1] 목표 (Objective)**

- 애플리케이션 계층이 특정 MQ 인프라 구현에 직접 결합되지 않도록 추상 경계를 고정한다.
- 초기에는 Redis Stream 기반 구현을 붙이고, 이후 Kafka로 전환/병행 가능하도록 모듈 구조를 선행한다.
- 모듈 계약(Producer/Consumer/Message/Subscription)을 팀 공통 언어로 문서화한다.

## **[1-2] 현재 상태 (As-Is)**

- `MessageQueueProducer`, `MessageQueueConsumer` 인터페이스와 메시지/구독 계약이 준비되어 있다.
- `tasteam.message-queue.provider` 값에 따라 구현체가 선택된다.
  - `none`은 NoOp 구현으로 안전하게 동작한다.
  - `redis-stream`은 Producer/Consumer 구현이 반영되어 발행/구독이 가능하다.
  - `kafka`는 현재 `Unsupported*` 구현으로 명시적 예외를 반환한다.
- 현재 사용 중인 토픽(구현 기준)
  - `domain.user.activity` (사용자 이벤트 수집)
  - `domain.group.member-joined` (그룹 가입 이벤트)
  - `evt.notification.v1` / `evt.notification.v1.dlq` (알림 비동기 파이프라인)

> Note:
> - `tasteam.message-queue.enabled` 프로퍼티는 존재하지만, 현재 구현에서는 provider 분기(`provider != none`)가 실질적인 ON/OFF 역할을 한다.

---

# **[2] 모듈 구성 (Module Structure)**

## **[2-1] 패키지 구성**

- 경로: `app-api/src/main/java/com/tasteam/infra/messagequeue`
- 핵심 파일
  - 계약: `MessageQueueProducer`, `MessageQueueConsumer`, `MessageQueueMessageHandler`
  - 데이터 계약: `MessageQueueMessage`, `MessageQueueSubscription`
  - 설정: `MessageQueueConfig`, `MessageQueueProperties`, `MessageQueueProviderType`
  - 구현체: `NoOp*`, `RedisStream*`, `Unsupported*`

## **[2-2] 아키텍처 다이어그램**

```mermaid
flowchart LR
    A["Application Services"] --> B["MessageQueueProducer (Interface)"]
    C["Application Consumers"] --> D["MessageQueueConsumer (Interface)"]

    E["MessageQueueConfig"] --> F["Provider Selection"]
    F -->|"none"| G["NoOpMessageQueueProducer/Consumer"]
    F -->|"redis-stream"| H["RedisStreamMessageQueueProducer/Consumer"]
    F -->|"kafka"| I["UnsupportedMessageQueueProducer/Consumer"]

    B --> E
    D --> E
    J["MessageQueueMessage / MessageQueueSubscription"] --> B
    J --> D

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class C layerClient;
class A layerService;
class B,D,E,F,G,H,I,J layerData;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

## **[2-3] 계약 다이어그램**

```mermaid
classDiagram
    class MessageQueueProducer {
      +publish(message)
      +publish(topic, key, payload)
    }

    class MessageQueueConsumer {
      +subscribe(subscription, handler)
      +unsubscribe(subscription)
    }

    class MessageQueueMessageHandler {
      +handle(message)
    }

    class MessageQueueMessage {
      +topic
      +key
      +payload
      +headers
      +occurredAt
      +messageId
    }

    class MessageQueueSubscription {
      +topic
      +consumerGroup
      +consumerName
    }

    MessageQueueConsumer --> MessageQueueMessageHandler
    MessageQueueProducer --> MessageQueueMessage
    MessageQueueConsumer --> MessageQueueSubscription
```

---

# **[3] 실행 흐름 (Runtime Flow)**

## **[3-1] 설정 기반 구현체 선택**

핵심 분기:
- `tasteam.message-queue.provider=none` -> NoOp Producer/Consumer
- `tasteam.message-queue.provider=redis-stream` -> Redis Stream Producer/Consumer
- `tasteam.message-queue.provider=kafka` -> Unsupported Producer/Consumer (예외)

```mermaid
sequenceDiagram
    autonumber
    participant Boot as Spring Boot
    participant Props as MessageQueueProperties
    participant Config as MessageQueueConfig
    participant Bean as MQ Bean

    Boot->>Props: bind(tasteam.message-queue.*)
    Boot->>Config: create producer/consumer bean
    Config->>Props: providerType()
    alt provider = none
      Config-->>Bean: NoOp Producer/Consumer
    else provider = redis-stream
      Config-->>Bean: RedisStream Producer/Consumer
    else provider = kafka
      Config-->>Bean: Unsupported Producer/Consumer
    end
```

## **[3-2] 메시지 발행/소비 개념 흐름**

```mermaid
flowchart LR
    A["Domain Event/UseCase"] --> B["MessageQueueProducer.publish(...)"]
    B --> C["Provider Implementation"]
    C --> D["MQ Infra (Redis Stream/Kafka)"]
    D --> E["Provider Consumer"]
    E --> F["MessageQueueMessageHandler.handle(...)"]
    F --> G["Application Logic"]

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class A,C layerApi;
class E,F layerService;
class B,D layerData;
class G layerExternal;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

---

# **[4] 설정 계약 (Configuration Contract)**

`application.yml`

- `tasteam.message-queue.provider` (`none` | `redis-stream` | `kafka`)
- `tasteam.message-queue.topic-prefix`
- `tasteam.message-queue.default-consumer-group`
- `tasteam.message-queue.poll-timeout-millis`
- `tasteam.message-queue.max-retries`

운영 기본값은 `provider=none`으로 두고, 구현체가 준비된 환경에서만 provider를 활성화한다.

---

# **[5] 확장 전략 (Redis Stream -> Kafka)**

## **[5-1] 확장 원칙**

- 애플리케이션은 인터페이스만 의존하고 구현체를 직접 참조하지 않는다.
- provider별 구현 추가는 `MessageQueueConfig`의 선택 분기와 구현체 클래스 추가로 한정한다.
- 메시지 계약(`MessageQueueMessage`, `MessageQueueSubscription`)은 하위 호환을 우선한다.

## **[5-2] 단계**

1. Redis Stream Producer/Consumer 구현 추가
2. 통합 테스트 추가(발행/구독/재시도)
3. Kafka Producer/Consumer 구현 추가
4. provider 전환 검증(동일 애플리케이션 코드로 설정만 변경)

---

# **[6] 운영 추적 (Observability)**

## **[6-1] 추적 이력 저장소**

- 테이블: `message_queue_trace_log`
- 목적:
  - 이벤트 생성/처리 여부를 로그가 아닌 데이터로 조회 가능
  - 운영 중 장애/누락 구간 식별

## **[6-2] 운영 조회 API**

- 경로: `GET /api/v1/admin/mq-traces`
- 권한: `ADMIN`

