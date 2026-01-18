| 항목 | 내용 |
|---|---|
| 문서 제목 | 코드 스타일 컨벤션 |
| 문서 목적 | 본 문서는 코드 스타일 컨벤션을 정의하여 코드 품질과 일관성을 유지하기 위한 문서이다 |
| 작성 및 관리 | BackendTeam |
| 최초 작성일 | 2026.01.18 |
| 최종 수정일 | 2026.01.18 |
| 문서 버전 | v1.0 |

<br>

# Spring Style Guide

> Type: GUIDE
>
> 이 문서는 현재 프로젝트에서 사용 중인 Spring 관련 코드/테스트 컨벤션을 한 곳에 모아 참고할 수 있도록 정리합니다.  
> 각 항목은 기존 컨벤션 문서(ENTITY, Validation, Test 레이어 등)를 참조해 요약한 것이며, 필요하다면 링크된 원문을 따라가 상세 규칙을 확인하세요.

## 1. Code Formatting (Spotless)

해당 프로젝트는 **Spotless**를 통해 코드 포맷을 검사합니다.

- Eclipse 포매터 기반으로 동작
- 메인 모듈 루트 디렉토리의 `naver-eclipse-formatter.xml` 파일을 사용하도록 구성한다
- 네이버 캠퍼스 핵데이 Java 코딩 컨벤션 기반

### 1.1 Import 순서 규칙

1. static
2. java
3. javax
4. org
5. net
6. com
7. ...

IntelliJ Import Order 설정값(예시):

```
#;java;javax;org;net;com;;
```

### 1.2 Gradle 명령어

| 명령어 | 설명 |
| --- | --- |
| `./gradlew spotlessCheck` | 커밋 전 코드 포맷 검사 |
| `./gradlew spotlessApply` | 커밋 전 코드 포맷 적용 |

### 1.3 IntelliJ IDE 설정

IDE 수준에서 코드 포맷 파일을 적용하여 포매팅을 자동화할 수 있습니다.

> ⚠️ 주의: IntelliJ는 자체 포매터 엔진을 사용하므로 추가 설정이 필요합니다.

1. 플러그인 설치
   - `Adapter for Eclipse Code Formatter` 설치 및 활성화
2. 포매팅 파일 지정
   - `naver-eclipse-formatter.xml` 파일 경로 지정
3. Import 순서 설정
   - Import 순서 설정에 `#;java;javax;org;net;com;;` 입력

## 2. Naming & Layering

### DTO (요청/응답/조회) 규칙

- **기본 원칙**
  - DTO는 기본적으로 **Java `record`**로 작성한다
  - DTO에 비즈니스 로직을 넣지 않는다 (필요 시 “정규화/변환” 정도만 허용)

- **요청(Request) DTO**
  - **의미**: HTTP 입력(RequestBody/QueryParam)을 “서비스가 이해할 수 있는 형태”로 담는 DTO
  - **네이밍**: `{Domain}{UseCase}Request`
  - **배치(패키지)**: `application.<context>.dto.request`
  - **예시**
    - `PostCreateRequest`
    - `CommentCreateRequest`
    - `PageSortRequest` (공통 페이징/정렬 요청)

- **응답(Response) DTO**
  - **의미**: 컨트롤러가 내려주는 최종 응답 바디(계약)를 담는 DTO
  - **네이밍**: `{Domain}{UseCase}Response`
  - **배치(패키지)**: `application.<context>.dto.response`
  - **예시**
    - `PostSummaryResponse`
    - `CommentResponse`
    - `PageResponse<T>` (공통 페이징 응답)

- **조회용 모델(QueryDto / Condition)**
  - **핵심 구분**
    - `*Condition` = “조회 조건(입력)”
    - `*QueryDto` = “조회 결과(출력/Projection)”
  - **Condition (조회 조건 / 필터 입력)**
    - **언제?** Repository(특히 QueryDSL) 조회 시 “검색 조건 묶음”이 필요할 때
    - **역할**: keyword, memberId, tags 같은 **필터 파라미터**를 한 덩어리로 전달 + (선택) 정규화/기본값 제공
    - **네이밍**: `{Domain}{UseCase}Condition`
    - **배치(패키지)**: `domain.<context>.dto`
    - **예시**
      - `PostSearchCondition`
      - `CommentSearchCondition`
      - `MemberSearchCondition`
  - **QueryDto (조회 결과 / Projection 출력)**
    - **언제?** “엔티티를 그대로 들고 오기엔 무겁거나”, “조인/집계 등으로 필요한 필드만 뽑아” 내려야 할 때
    - **역할**: QueryDSL/JPQL 등 조회 결과를 담는 **Projection DTO** (필요 필드만)
    - **네이밍**: `{Domain}{UseCase}QueryDto`
    - **배치(패키지)**: `domain.<context>.dto`
    - **예시**
      - `PostSummaryQueryDto`
      - `CommentQueryDto`
      - `MemberProfileQueryDto`

  - **Do / Don’t**
    - Do: “검색 필터 묶음”은 `*Condition`으로 만든다 (파라미터가 2개 이상이거나 확장 가능성이 높을 때)
    - Do: “조회 결과 DTO(Projection)”는 `*QueryDto`로 만든다 (필요 필드만 담고, 엔티티와 1:1일 필요 없음)
    - Don’t: 조회 조건 DTO를 `*QueryDto`로 이름 짓지 않는다
    - Don’t: 조회 결과를 `*Condition`으로 이름 짓지 않는다

- **Query Repository (QueryDSL 기반 조회 전용)**
  - **의미**: `*Condition`을 입력으로 받아 QueryDSL로 조회하고 `*QueryDto`를 반환하는 “조회 전용 Repository”
  - **인터페이스 배치(패키지)**: `domain.<context>.repository`
  - **구현 배치(패키지)**: `domain.<context>.repository.impl`
  - **네이밍(권장)**: `*QueryRepository`(interface) + `*RepositoryImpl`(impl)
  - **예시**
    - `PostQueryRepository` + `PostRepositoryImpl`
    - `CommentQueryRepository` + `CommentRepositoryImpl`

- **권장 흐름(가독성 기준)**
  - Controller: `*Request`를 받고 → Service 호출
  - Repository: `*Condition` + `Pageable`을 받고 → `*QueryDto`(또는 Entity) 반환
  - Service/Controller: `*QueryDto`를 `*Response`로 변환해 최종 계약을 고정
  - 예: `PostSearchCondition` → `PostSummaryQueryDto` → `PostSummaryResponse`

- **변환 메서드 네이밍(from/of/to)**
  - **언제 필요한가**
    - 같은 변환이 여러 곳에서 반복될 때 (중복 매핑 제거)
    - 생성 규칙/기본값/파생값이 있어 “그냥 생성”으로 의도가 흐려질 때
  - **권장 위치**
    - Request DTO: `toXxx()` (예: `toPageable()`, `toCommand()`)
    - Response DTO: `fromXxx(...)` 또는 `of(...)` (예: `fromDto(dto)`, `of(entity)`)
    - Condition DTO: `of(...)`, `empty()` 같은 정적 팩토리로 “정규화/기본값”을 캡슐화
  - **규칙**
    - `toXxx()`는 “반환 타입”을 이름에 포함한다 (`toPageable`, `toResponse`, `toCommand`)
    - `fromXxx(...)`는 “입력 타입”을 이름에 포함한다 (`fromDto`, `fromEntity`)
    - 한 가지 대표 생성 방식이면 `of(...)`를 사용한다
  - **예시(2~3개)**
    - `PageSortRequest.toPageable()`
    - `PostSummaryResponse.fromDto(PostSummaryQueryDto dto)`
    - `PostSearchCondition.of(keyword, memberId, tags)` / `PostSearchCondition.empty()`

### Entity & Domain classes

- **핵심 원칙**
  - Setter 금지: 상태 변경은 “의미 있는 메서드”로만 한다 (`changeXxx`, `deactivate`, `withdraw` 등)
  - 생성 통제: 외부에서 `new`/builder 직접 호출을 막고, 정적 팩토리(`create`)로만 생성한다
  - 검증은 “생성/변경 시점”에 즉시 수행한다

- **클래스 기본 템플릿(예시)**

```java
@Entity
@Getter
@Builder(access = AccessLevel.PROTECTED)
@AllArgsConstructor(access = AccessLevel.PROTECTED)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Table(name = "snake_case_table_name")
public class Post extends BaseTimeEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "title", nullable = false, length = 100)
    private String title;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private PostStatus status;

    public static Post create(String title) {
        validateCreate(title);
        return Post.builder()
                .title(title)
                .status(PostStatus.ACTIVE)
                .build();
    }

    public void changeTitle(String newTitle) {
        validateChangeTitle(newTitle);
        this.title = newTitle;
    }

    private static void validateCreate(String title) { /* ... */ }
    private static void validateChangeTitle(String title) { /* ... */ }
}
```

- **필드/매핑 규칙**
  - `@Table(name = "...")`, `@Column(name = "...")`은 **snake_case**를 사용한다
  - ID: `GenerationType.IDENTITY`를 기본으로 한다
  - Enum: `@Enumerated(EnumType.STRING)`를 사용한다
  - 시간 타입: `Instant`를 기본으로 한다
  - `created_at`/`updated_at`은 개별 엔티티에 직접 두기보다 `BaseTimeEntity`(또는 팀 표준 베이스 엔티티)로 공통 관리한다

- **메서드 네이밍(권장)**
  - 생성: `create(...)`
  - 변경: `changeXxx(...)`
  - 상태 전이: `activate()`, `deactivate()`, `withdraw()`처럼 “동사”
  - 질의: `isActive()`, `isDeleted()`처럼 `is*`

- **코드 순서(권장)**
  1. 필드 선언 (ID → 일반 컬럼 → Enum → 시간)
  2. 정적 팩토리(`create`)
  3. 공개 비즈니스 메서드
  4. private 검증/헬퍼 메서드


### Validator vs Policy

- **핵심 구분(한 줄)**
  - Validator = “요청이 시스템에 들어오기 전에 유효한가?”
  - Policy = “비즈니스적으로 허용되는 행동인가?”

- **배치(패키지)**
  - Validator: `application.<context>.validator`
  - Policy: `domain.<context>.policy`

- **네이밍**
  - Validator 클래스: `*Validator`
  - Policy 클래스: `*Policy`
  - Validator 메서드: `validate(...)`
  - Policy 메서드(권장)
    - 금지/허용을 ‘검증’하는 경우: `validateCan[Action](...)`
    - 조건 판단이 필요한 경우: `should[Action](...)`

- **Service 호출 순서(권장)**
  1. Validator로 입력값/존재성/형식 등을 먼저 검증한다
  2. Policy로 도메인 규칙(행위 가능 여부)을 검증한다
  3. Entity는 불변식(자기 방어)을 유지한다

- **예시(2~3개)**
  - Validator
    - `SignupValidator.validate(SignupRequest request)`
    - `PostCreateValidator.validate(PostCreateRequest request)`
  - Policy
    - `PostLikePolicy.validateCanLike(Post post, Member member)`
    - `ViewCountPolicy.shouldCount(Long postId, ViewContext context)`

- **Do / Don’t**
  - Do: “형식/필수/범위/존재성(중복, 존재 여부)”은 Validator로 둔다
  - Do: “소유권/상태 전이/한도/금지 규칙”은 Policy로 둔다
  - Don’t: Validator에 ‘비즈니스 룰’을 넣지 않는다
  - Don’t: Policy에서 Request DTO를 직접 받지 않는다 (가능하면 Entity/값 객체/원시 타입 기준)


### Security & Infrastructure naming

- **규칙**
  - Spring Security “기본 제공 컴포넌트”를 확장/구현해서 커스터마이징하면 `Custom` 접두어를 붙인다
  - 완전히 새로 만든 필터/핸들러라면 “하는 일”이 드러나는 기능명으로 짓는다

- **네이밍 패턴**
  - 기존 클래스 확장: `Custom` + `<원본 클래스/역할>`
    - 예: `CustomLoginAuthenticationFilter`
    - 예: `CustomAuthenticationEntryPoint`
    - 예: `CustomAccessDeniedHandler`
  - 신규 구현(기능명): `<기능><역할>`
    - 예: `FilterChainExceptionFilter` (체인 전역 예외 처리)
    - 예: `LoginSuccessHandler`, `LoginFailureHandler`
    - 예: `LogoutHandler`

- **Do / Don’t**
  - Do: “기존 Spring Security 타입을 건드렸는지”로 `Custom` 여부를 결정한다
  - Do: 신규 타입은 “언제/무슨 상황에/무엇을 하는지”를 이름으로 설명한다
  - Don’t: 모든 보안 컴포넌트에 무조건 `Custom`을 붙이지 않는다


### API contracts: pagination

- **목표**
  - 모든 API가 “같은 규칙/같은 형태”로 페이징과 정렬을 제공하도록 표준화한다

- **구성 요소**
  - 요청: `PageSortRequest` (page/size/sort)
  - 상수: `PaginationConstants` (기본 page/size/sort)
  - 응답: `PageResponse<T>` (공통 페이지 응답)

- **레이어 책임**
  - Controller
    - `PageSortRequest`를 받아 `toPageable()`로 변환한다
    - Service는 웹 요청 DTO를 모르도록 `Pageable`만 전달한다
  - Service
    - `Pageable` 기반으로 조회만 수행한다 (변환 책임 없음)
  - Repository
    - `Pageable` 기반으로 실제 조회/정렬을 수행한다

- **응답 스키마(필드 고정)**
  - `items`, `page`, `size`, `totalElements`, `totalPages`만 제공한다
  - `hasNext`, `hasPrevious` 등은 클라이언트가 계산한다

- **Do / Don’t**
  - Do: 페이징 응답은 도메인별 `XxxListResponse`를 새로 만들기보다 `PageResponse<T>`를 우선 사용한다
  - Do: 변환은 Controller에서 끝낸다 (`PageSortRequest` → `Pageable`)
  - Don’t: Service가 `PageSortRequest` 같은 웹 요청 DTO에 직접 의존하지 않는다


## 3. Testing Layers & Responsibilities

### Layer role matrix

- **Integration 테스트 (`@IntegrationTest`, `@IntegrationSecurityTest`)**
  - **목표**: 전체 플로우가 “실제 운영과 유사한 컨텍스트”에서 동작하는지 검증
  - **검증 대상**
    - Controller → Service → Repository → DB → (테스트용) Security/인프라까지 연결된 흐름
    - 트랜잭션 commit 이후 DB 상태 변화(soft delete, 카운트 증가/감소 등)
  - **검증하지 않는 것**
    - HTTP 계약의 모든 세부 필드(그건 WebMvc 테스트가 담당)
    - 모든 비즈니스 분기/경계값(대표 케이스 위주)
  - **테스트 형태(권장)**: Given(데이터 저장) / When(MockMvc 호출) / Then(상태 코드 + 핵심 필드 + DB 상태)

- **Controller WebMvc 테스트 (`@ControllerWebMvcTest`)**
  - **목표**: HTTP 계약(Request/Response/Validation/예외 매핑)을 문서화하고 고정
  - **검증 대상**
    - 요청 매핑(경로/메서드), 바인딩(PathVariable/Param/Body), Validation(400), 예외 응답 매핑
    - 공통 응답 래퍼(`ApiResponse`) 구조와 상태 코드(200/201/204/400/401/403/404 등)
  - **검증하지 않는 것**
    - 서비스/도메인 비즈니스 로직(서비스는 Mock/Stub)
    - JPA 매핑/쿼리/트랜잭션 동작
  - **테스트 형태(권장)**: Given(Service Mock) / When(MockMvc) / Then(status + jsonPath로 핵심 계약 검증)

- **Service 단위 테스트 (`@UnitTest`)**
  - **목표**: “서비스의 오케스트레이션/분기/예외”를 빠르게 검증
  - **검증 대상**
    - 협력자 호출 순서/조건(Repository, Policy, 외부 클라이언트 등)
    - 분기/예외 흐름(CustomException, ErrorCode 등)
    - 계산/조합 로직(조회 결과를 Response로 감싸는 로직 등)
  - **검증하지 않는 것**
    - HTTP/Validation/예외 매핑(컨트롤러 테스트)
    - JPA 매핑/쿼리 정확성(리포지토리 테스트)
    - 실제 보안 필터/설정(통합 테스트)
  - **테스트 형태(권장)**: `@Mock` + `@InjectMocks` + Given/When/Then + `verify(...)`는 “의미 있는 부작용”만

- **Repository 테스트 (`@RepositoryJpaTest`)**
  - **목표**: JPA 매핑/쿼리/카운터 쿼리가 실제 DB에서 기대대로 동작하는지 검증
  - **검증 대상**
    - save/find 매핑, 연관관계, soft delete 조건, 커스텀 조회/삭제 메서드
    - `increment*`/`decrement*` 같은 `@Modifying` 쿼리의 row count + 실제 값 반영
  - **검증하지 않는 것**
    - 서비스 분기/정책/권한 등 비즈니스 규칙
    - HTTP 계약
  - **테스트 형태(권장)**: Given(데이터 저장) / When(쿼리 1회) / Then(결과/부작용 검증)

### Fixture usage across layers

- **공통 규칙**
  - Fixture는 “유효한 기본 상태 + 반복 제거”가 목적이다 (비즈니스 규칙은 넣지 않는다)
  - Fixture는 공용 소스셋(`src/testFixtures/java`)에 둔다
  - 네이밍은 `대상 + Fixture`로 고정한다
    - 예: `PostFixture`, `MemberFixture`, `PostRequestFixture`, `PostQueryDtoFixture`

- **레이어별 사용 규칙**
  - Domain 테스트
    - SUT 엔티티는 가급적 실제 `create(...)`로 생성한다
    - 협력 엔티티만 Fixture로 만든다
  - Repository 테스트
    - 저장 전 엔티티는 Fixture로 만든다 (`create(...)` 위주)
    - 조회 결과는 “DB에서 실제로 나온 값”으로 검증한다
  - Service 단위 테스트
    - Given 단계에서 Request/Entity Fixture를 적극 사용한다
    - Then 단계에서 Response는 핵심 필드를 직접 assert한다
  - Controller WebMvc 테스트
    - Request DTO는 Fixture로 만들고, Response는 `jsonPath`로 계약을 검증한다
  - Integration 테스트
    - Given은 Fixture + 실제 Repository 저장, When은 MockMvc 호출, Then은 DB 상태를 실제 조회로 검증한다


<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.18 | BackendTeam | 문서 초안 작성 | - |
