| 항목 | 내용 |
|---|---|
| 문서 제목 | 비동기 테스트 미커밋 데이터 조회 문제 |
| 문서 목적 | 검색 API 병렬 조회를 `CompletableFuture.supplyAsync`로 분리한 뒤, `@Transactional` 통합 테스트에서 저장 직후 데이터가 조회되지 않던 문제를 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.08 |
| 최종 수정일 | 2026.03.08 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# 비동기 테스트 미커밋 데이터 조회 문제

검색 API 병렬 조회를 `CompletableFuture.supplyAsync`로 분리한 뒤, `@Transactional` 통합 테스트에서 저장 직후 데이터가 조회되지 않던 문제를 기록한다.

## 문제 상황

`SearchService`가 group 조회와 restaurant 조회를 `CompletableFuture.supplyAsync`로 병렬 실행하도록 리팩터링한 후, 통합 테스트에서 검색 결과가 빈 값으로 반환됐다.

```
AssertionError: expected: [3] but was: [0]
```

테스트는 `@Transactional` 로 래핑되어 있었고, 데이터를 `save` 한 뒤 검색 API를 호출하는 구조였다.

## 원인 분석

Spring의 `@Transactional` 테스트는 트랜잭션을 시작한 뒤 테스트 메서드를 실행하고, 종료 시 롤백한다.
이때 테스트 스레드의 트랜잭션은 `TransactionSynchronizationManager` 의 `ThreadLocal` 에 바인딩된다.

`CompletableFuture.supplyAsync(task, executor)` 는 기본적으로 별도 스레드에서 태스크를 실행한다.

- 별도 스레드는 테스트 트랜잭션의 `ThreadLocal` 컨텍스트를 공유하지 않는다.
- `SearchDataService` 의 `fetchGroups`, `fetchRestaurants` 는 각각 `@Transactional(readOnly = true)` 로 선언되어 있어 새 트랜잭션을 시작한다.
- 새 트랜잭션은 아직 커밋되지 않은 테스트 트랜잭션의 데이터를 읽지 못한다. PostgreSQL 기본 격리 수준은 `READ COMMITTED` 다.

결과적으로 테스트에서 저장한 데이터가 미커밋 상태이므로 병렬 스레드에서 조회 시 빈 결과가 반환됐다.

## 해결 방법

테스트 환경에서는 `searchQueryExecutor` 빈을 동기 Executor (`Runnable::run`) 로 교체한다.
`Runnable::run` 은 태스크를 현재 스레드에서 직접 실행하므로 테스트 트랜잭션의 `ThreadLocal` 컨텍스트를 그대로 이어받는다.

프로덕션 빈에 `@ConditionalOnMissingBean` 적용 (`AsyncConfig.java:38-42`)

```java
@Bean(name = "searchQueryExecutor")
@ConditionalOnMissingBean(name = "searchQueryExecutor")
public Executor searchQueryExecutor() {
    return new TaskExecutorAdapter(
        java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor());
}
```

테스트 전용 동기 Executor 등록 (`TestStorageConfiguration.java:26-29`)

```java
@Bean(name = "searchQueryExecutor")
Executor searchQueryExecutor() {
    return Runnable::run;
}
```

`@TestConfiguration` 과 `@Profile("test")` 로 선언된 `TestStorageConfiguration` 이 `searchQueryExecutor` 를 먼저 등록하면, 프로덕션 `AsyncConfig` 의 `@ConditionalOnMissingBean` 조건에 의해 가상 스레드 Executor는 등록되지 않는다.

## 데이터 흐름 비교

```mermaid
flowchart TB
    subgraph Before["수정 전"]
        A["테스트 트랜잭션 <br /> 스레드 A"] --> B["save(restaurant) <br /> 미커밋"]
        B --> C["supplyAsync(fetchGroups) <br /> 스레드 B"]
        B --> D["supplyAsync(fetchRestaurants) <br /> 스레드 C"]
        C --> E["새 트랜잭션 <br /> 미커밋 데이터 조회 불가"]
        D --> F["새 트랜잭션 <br /> 미커밋 데이터 조회 불가"]
        E --> G["결과: 빈 리스트"]
        F --> G
    end

    subgraph After["수정 후"]
        H["테스트 트랜잭션 <br /> 스레드 A"] --> I["save(restaurant) <br /> 미커밋"]
        I --> J["supplyAsync(fetchGroups, Runnable::run) <br /> 스레드 A"]
        I --> K["supplyAsync(fetchRestaurants, Runnable::run) <br /> 스레드 A"]
        J --> L["같은 트랜잭션 공유"]
        K --> M["같은 트랜잭션 공유"]
        L --> N["결과: 정상 조회"]
        M --> N
    end

    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    class A,B,C,D,H,I,J,K primary
    class E,F,L,M note
    class G,N accent
```

## 주의 사항

- `Runnable::run` Executor는 비동기 병렬 실행의 이점을 제거한다. 테스트 전용으로만 사용해야 한다.
- 실제로 병렬 성능이 필요한 통합 테스트라면 `@Transactional` 을 제거하고 `@BeforeEach`, `@AfterEach` 에서 명시적으로 커밋과 정리를 수행해야 한다.
- 이 패턴(`@ConditionalOnMissingBean` + 테스트 오버라이드)은 Executor 외에 `Clock`, `IdGenerator` 같은 인프라 빈을 테스트에서 교체할 때도 동일하게 적용할 수 있다.

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.08 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
