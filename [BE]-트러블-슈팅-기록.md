## 📌 목차
* [OAuth2 인증 요청 쿠키 역직렬화 실패](#oauth2-인증-요청-쿠키-역직렬화-실패)
* [BigDecimal 정밀도/스케일 트러블 슈팅](#bigdecimal-정밀도스케일-트러블-슈팅)
* [PostGIS 확장 + 검색 테이블 세팅](#postgis-확장--검색-테이블-세팅)
* [Swagger UI 로그인 리다이렉트 트러블 슈팅](#Swagger-UI-로그인-리다이렉트-트러블-슈팅)
* [SQL Init 데이터 유실 트러블 슈팅](#SQL-Init-데이터-유실-트러블-슈팅)

---

## OAuth2 인증 요청 쿠키 역직렬화 실패

* 해결 일자 : 26.01.22  
* 작성자 : devon
* 관련 커밋 : 

### 문제
`oauth2_auth_request` 쿠키를 Jackson으로 역직렬화할 때  
`Serialization failed` (또는 `Deserialization failed`) 예외가 발생했습니다.

Spring Security의 `OAuth2AuthorizationRequest`는  
Java `Serializable`을 구현한 객체이므로  
**Jackson 대신 Java 직렬화/역직렬화 방식**을 사용해야 합니다.

### 적용된 변경
`SerializationUtil`에서 Jackson `ObjectMapper`를 제거하고  
`SerializationUtils.serialize()` / `SerializationUtils.deserialize()`  
(Java 직렬화) 방식으로 교체했습니다.

이를 통해 쿠키에 저장된 바이트 배열을 안정적으로 복원할 수 있습니다.

### 주의
기존 방식(Jackson 직렬화)으로 저장된 쿠키는 더 이상 읽을 수 없습니다.  
→ 브라우저의 `oauth2_auth_request`, `redirect_uri` 쿠키 삭제 후 재시도 필요

### 참고
- `app-api/src/main/java/com/tasteam/global/utils/SerializationUtil.java`
  - `SerializationUtils` 기반 직렬화/역직렬화 구현

---

## BigDecimal 정밀도/스케일 트러블 슈팅

* 해결 일자 : 26.01.22
* 작성자 : jian
* 관련 커밋 : #20

### 문제

긍정 리뷰 비율과 같은 도메인 값에 double 타입을 사용하면서 precision, scale을 함께 지정해 스키마를 정의하려 했고, 이로 인해
scale has no meaning for SQL floating point types 오류가 발생했습니다.
DOUBLE/FLOAT 계열은 고정 소수점 개념이 없어 scale을 적용할 수 없으며, 값의 허용 범위 또한 DB 차원에서 보장되지 않는 문제가 있었습니다.

### 적용된 변경

* 비율/점수처럼 **정확한 자릿수와 범위가 중요한 값**의 타입을 double → BigDecimal로 변경
* DB 컬럼을 NUMERIC(precision, scale)로 정의하여 **도메인 허용 범위**를 스키마에서 강제

### 주의

* new BigDecimal(double) 생성자는 부동소수점 오차를 그대로 가져오므로 사용 금지
  (BigDecimal.valueOf() 또는 문자열 생성자 사용)
* 값 비교 시 equals()는 scale까지 비교하므로 사용 주의
  (의미적 값 비교는 compareTo() 사용)

### 참고

* DB는 계산이 아닌 **도메인 불변식(허용 범위) 보장** 역할만 담당
* 비율에서 퍼센트 변환은 애플리케이션 코드에서 처리

---

## PostGIS 확장 + 검색 테이블 세팅

* 해결 일자 : 26.01.22
* 작성자 : devon
* 관련 커밋 : #20

### 문제
- ERROR: type "geometry" does not exist
- ERROR: relation "restaurant" does not exist

검색 도메인에서는 PostGIS가 활성화된 PostgreSQL과 restaurant, member_serach_history 같은 테이블이 필요하지만, 
Docker Compose로 띄운 postgres:17에는 PostGIS가 기본 포함되어 있지 않고 데이터베이스가 비어 있습니다.

### 해결 절차
1. 로컬 PostgreSQL 컨테이너에 접속
   ```bash
   docker-compose -f docker-compose.local.yml exec db psql -U tasteam -d tasteam
   ```
2. PostGIS 확장 활성화
   ```sql
   CREATE EXTENSION IF NOT EXISTS postgis;
   ```
3. 테이블 생성
   - `app-api`에서 사용하는 마이그레이션(Flyway/Liquibase 또는 SQL) 명령을 실행하거나, 수동 SQL(DDL)을 먼저 적용해서 `restaurant`, `member_serach_history` 등 테이블을 생성합니다.
   - 예: `./gradlew -p app-api flywayMigrate` (프로젝트에 flyway 설정이 있는 경우)
4. 애플리케이션 재시작

### 참고
- docker-compose.local.yml의 DB는 외부 포트 5432로 노출되므로, 직접 psql로 접속하거나 DBeaver 등 툴로 접속해도 무방합니다.
- 이 과정을 README.md나 운영 문서에 기록해두면 새로운 개발자가 동일한 문제를 피할 수 있습니다.

---

## Swagger UI 로그인 리다이렉트 트러블 슈팅

* 해결 일자 : 26.01.24
* 작성자 : jian
* 관련 커밋 :

### 문제

API 서버를 **Docker로 실행**하면
`/swagger-ui/index.html` 접근 시 **즉시 `/login`으로 302 리다이렉트**되며
Swagger UI가 표시되지 않았습니다.
동일한 코드로 **로컬 실행 시에는 정상 동작**했습니다.

### 분석

* `GET /swagger-ui/index.html` 요청 **자체가 302**

  * Response Header: `Location: /login`
* Swagger OAuth2 `SecurityScheme` **없음**
* `/swagger-ui/**`, `/v3/api-docs/**` 는 `permitAll` 설정됨
* Docker 환경에서만 아래 로그 발생

  ```
  Cache miss for REQUEST dispatch to '/login'
  ```

  → Spring Security **AuthenticationEntryPoint 실행 확인**

---

## SQL Init 데이터 유실 트러블 슈팅

* 해결 일자 : 26.01.30
* 작성자 : jian
* 관련 커밋 : 

### 문제

`spring.sql.init.mode=always` 설정에도 불구하고
`data.sql` / `data-local.sql`에 정의된 초기 데이터가 애플리케이션 재시작 후 DB에 남아있지 않는 문제가 발생했습니다.

---

### 원인

`application.local.yml`에 다음 설정이 유지되고 있었습니다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: create
```

Spring Boot의 기본 실행 순서상:

1. SQL initializer (`data.sql`) 실행
2. Hibernate `ddl-auto=create` 수행

   * 기존 테이블 DROP
   * 테이블 재생성

이 순서로 인해 **방금 삽입한 seed 데이터가 Hibernate에 의해 즉시 삭제**되고 있었습니다.

즉,

> SQL init은 실행되고 있었지만,
> Hibernate가 뒤에서 스키마를 다시 만들며 데이터를 덮어쓰는 구조였습니다.

---

### 적용된 변경

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: create
    defer-datasource-initialization: true

  sql:
    init:
      mode: always
```

* `spring.jpa.defer-datasource-initialization: true` 옵션을 추가
* Hibernate의 스키마 생성이 **먼저 실행**
* 그 이후 `data.sql`이 실행되도록 순서를 조정

→ 초기 데이터가 정상적으로 DB에 유지됨

---

## 개발계 리뷰 AI 분석 미실행
```
{
  "@timestamp": "2026-02-11T02:12:07.429527032Z",
  "@version": "1",
  "message": "AI summarize timeout. requestId=6d52e9ff-8e35-4f94-9d1e-2f3c8f9b75dd, message=I/O error on POST request for \"http://localhost:8001/api/v1/llm/summarize\": finishConnect(..) failed with error(-111): Connection refused: localhost/127.0.0.1:8001",
  "logger_name": "com.tasteam.infra.ai.AiClient",
  "thread_name": "ai-analysis-1",
  "level": "ERROR",
  "level_value": 40000
}
```
```
{
  "@timestamp": "2026-02-11T02:12:07.430020097Z",
  "@version": "1",
  "message": "Summary/Sentiment AI analysis failed. restaurantId=8010",
  "logger_name": "com.tasteam.domain.restaurant.service.analysis.RestaurantReviewAnalysisService",
  "thread_name": "ai-analysis-1",
  "level": "WARN",
  "level_value": 30000,
  "stack_trace": "com.tasteam.infra.ai.exception.AiServerException: AI server timeout\n\tat com.tasteam.infra.ai.exception.AiServerException.timeout(AiServerException.java:25)\n\tat com.tasteam.infra.ai.AiClient.execute(AiClient.java:183)\n\tat com.tasteam.infra.ai.AiClient.summarize(AiClient.java:69)\n\tat com.tasteam.domain.restaurant.service.analysis.RestaurantReviewAnalysisService.executeSummaryAndSentiment(RestaurantReviewAnalysisService.java:138)\n\tat com.tasteam.domain.restaurant.service.analysis.RestaurantReviewAnalysisService.onReviewCreated(RestaurantReviewAnalysisService.java:55)\n\tat com.tasteam.domain.restaurant.service.analysis.ReviewCreatedAiAnalysisEventListener.onReviewCreated(ReviewCreatedAiAnalysisEventListener.java:21)\n\tat java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:103)\n\tat java.base/java.lang.reflect.Method.invoke(Method.java:580)\n\tat org.springframework.aop.support.AopUtils.invokeJoinpointUsingReflection(AopUtils.java:360)\n\tat org.springframework.aop.framework.ReflectiveMethodInvocation.invokeJoinpoint(ReflectiveMethodInvocation.java:196)\n\tat org.springframework.aop.framework.ReflectiveMethodInvocation.proceed(ReflectiveMethodInvocation.java:163)\n\tat org.springframework.aop.interceptor.AsyncExecutionInterceptor.lambda$invoke$0(AsyncExecutionInterceptor.java:114)\n\tat java.base/java.util.concurrent.FutureTask.run(FutureTask.java:317)\n\tat java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1144)\n\tat java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:642)\n\tat java.base/java.lang.Thread.run(Thread.java:1583)\n"
}
```