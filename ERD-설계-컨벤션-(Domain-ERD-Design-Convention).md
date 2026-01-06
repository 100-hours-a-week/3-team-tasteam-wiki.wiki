## 문서 개요

본 문서는 서비스 전반의 **ERD(Entity Relationship Diagram) 설계 컨벤션**을 정의한다.  
ERD 및 물리 스키마 설계 시 팀이 따르는 **기술적·구조적 의사결정 기준**을 명확히 하는 것을 목적으로 한다.

| 항목 | 내용 |
|---|---|
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.06 |
| 최종 수정일 | 2026.01.06 |
| 문서 버전 | v1.0 |

---

## 2. ERD 설계의 기본 원칙

### [설계 철학]
- ERD는 **비즈니스 개념을 구조로 표현하는 도구**이다.
- 테이블은 데이터 저장소가 아니라 **도메인 개체(Entity)** 이다.
- 관계는 기술적 편의가 아니라 **업무 의미**를 가져야 한다.

### [기본 원칙]
- 테이블은 하나의 책임만 가진다.
- 관계는 최소화하되, 의미가 분명해야 한다.
- ERD는 반드시 **도메인 단위로 구획**한다.
- 예외는 허용하지만, 반드시 문서로 남긴다.

---

## 3. 네이밍 컨벤션

### 3.1 테이블 네이밍

#### [설계 결정]
- 테이블 이름은 **단수형(Singular)** 을 사용한다.
- 테이블 이름은 **snake_case**를 사용한다.

#### [결정 이유]
- 테이블은 “집합”이 아니라 **개체(Entity)** 를 표현한다.
- 단수형은 도메인 모델, API, 코드 네이밍과 자연스럽게 연결된다.
- snake_case는 DB 레벨에서 가장 가독성과 일관성이 높다.

#### [적용 규칙]
- 단수형(Singular) 사용
- snake_case 사용
- PascalCase 사용 금지
- 의미 없는 접두/접미사 금지  
  (tbl_, info_, data_ 등)

#### [테이블 성격별 권장 패턴]

**엔티티**
- member
- group
- subgroup
- restaurant
- review

**조인 / 관계**
- group_member
- subgroup_member
- chat_room_member

**이벤트 / 요청**
- group_requests  
- 이벤트 성격이 명확한 경우 아래와 같이 구체화한다.
  - group_creation_request
  - group_join_request

---

### 3.2 컬럼 네이밍

#### [설계 결정]
- 컬럼명은 **의미 + 역할** 중심으로 작성한다.
- 축약어 사용을 지양한다.

#### [결정 이유]
- 컬럼은 ERD와 테이블 정의서를 오가며 가장 많이 읽히는 요소다.
- 축약어는 초기에 편하지만, 시간이 지날수록 해석 비용을 증가시킨다.

#### [표준 규칙]

| 유형 | 규칙 | 예시 |
|---|---|---|
| PK | id | id |
| FK | {참조테이블}_id | member_id |
| 시간 | {행위}_at | created_at, joined_at |
| 상태 | status | ACTIVE |
| 타입 | {개념}_type | message_type |

---

### 3.3 User vs Member

#### [설계 결정]
- 사용자 식별 엔티티 및 용어는 **User가 아닌 Member**를 사용한다.

#### [결정 이유]
- Spring Security 등 프레임워크의 User 개념과 충돌 방지
- “회원”이라는 도메인 개념을 더 명확히 표현

---

## 4. 키(PK) 설계 규약

### 4.1 PK 생성 전략

#### [합의사항]
- Id(PK)는 기본적으로 **SEQUENCE 전략**을 사용한다.
- AUTO_INCREMENT는 사용하지 않는다.

#### [결정 이유]
- 배치 Insert 시 AUTO_INCREMENT는 충돌 및 성능 이슈가 발생할 수 있다.
- PostgreSQL 마이그레이션 가능성을 고려한다.
- ID의 연속성은 비즈니스적으로 중요하지 않다.

> **ID는 순서가 아니라 식별자이다.**

---

### 4.2 PK 타입

#### [설계 결정]
- 기본 PK 타입은 **BIGINT 단일 PK**로 통일한다.

#### [예외]
- 외부 시스템 또는 클라이언트에서 생성되는 식별자
  - 예: device.id
  - VARCHAR(64) UUID 허용

---

### 4.3 관계(매핑) 테이블 PK

#### [설계 결정]
- 관계 테이블은 **복합 PK를 우선적으로 고려**한다.

#### [단일 PK + UNIQUE를 허용하는 경우]
- 컬럼 확장 가능성이 높은 경우
- 관계 자체가 독립적인 생명주기를 가지는 경우
- JPA 복합키 구현 복잡도로 인한 생산성 저하 우려

#### [As-Is]
- 다수 관계 테이블이 단일 PK(id) 구조
- 대신 (a_id, b_id) 복합 UNIQUE 적용을 권장한다.

---

## 5. FK 및 참조 무결성 규약

### 5.1 FK 컬럼 규칙

- FK 컬럼은 `{참조테이블}_id` 네이밍을 사용한다.
- FK 컬럼 타입은 참조 대상 PK 타입과 반드시 동일해야 한다.

---

### 5.2 물리 FK 제약 정책

#### [As-Is]
- 현재 스키마에는 물리 FK 제약이 존재하지 않는다.

#### [설계 결정]
- 본 프로젝트는 **물리 FK를 사용하지 않는다.**

#### [결정 이유]
- FK로 인한 운영/배포 리스크 감소
- 배치 및 데이터 마이그레이션 유연성 확보
- 애플리케이션 레벨에서 무결성 제어 가능

#### [대신 강제하는 규칙]
- 모든 FK 컬럼은 인덱스 검토 필수
- 관계 테이블은 반드시 아래 중 하나 적용
  - (a_id, b_id) 복합 UNIQUE
  - (a_id, b_id) 복합 인덱스

> FK를 제거한 것이 아니라 **책임을 이동**시킨 것이다.

---

## 6. 타입 / 시간 컬럼 / 공통 컬럼 규약

### 6.1 시간 타입

#### [합의사항]
- DATETIME 사용 금지
- TIMESTAMP로 통일

#### [표준 시간 컬럼]
- created_at
- updated_at (필요한 경우만)
- deleted_at (소프트 삭제)
- joined_at, left_at
- read_at

---

### 6.2 updated_at 정책

#### [설계 결정]
- 모든 테이블에 updated_at을 강제하지 않는다.
- **변경 가능한 엔티티에만 사용**한다.

#### [권장 대상]
- member, group, subgroup, restaurant, review
- restaurant_tag, review_keyword
- ai_restaurant_feature, ai_restaurant_review_analysis

#### [불필요 대상]
- *_member
- 로그 / 이력 / 블랙리스트 테이블

---

### 6.3 소프트 삭제 정책

#### [설계 결정]
- 소프트 삭제는 `deleted_at TIMESTAMP NULL` 패턴을 사용한다.
- is_deleted BOOLEAN 패턴은 지양한다.

#### [예외]
- 예외 사용 시 반드시 사유를 문서에 기록한다.

---

## 7. ENUM / 코드값 설계 규약

### 7.1 목표 원칙

#### [설계 결정]
- DB ENUM 대신 **VARCHAR + 코드 관리** 방식을 지향한다.

#### [결정 이유]
- 마이그레이션 비용 최소화
- 확장성 확보
- 애플리케이션 레벨 명시적 검증 가능

---

### 7.2 As-Is 정합성 문제
- ENUM과 VARCHAR ENUM 표현이 혼재되어 있다.

---

### 7.3 운영 규약

- 신규 설계는 VARCHAR + 코드 방식 적용
- 기존 ENUM 컬럼은 단계적으로 전환
- ENUM 값은 대문자 토큰으로 통일
- 동일 개념은 시스템 전체에서 하나의 방식만 사용

---

## 8. 인덱스 / UNIQUE 제약 가이드

### 8.1 기본 원칙
- 조회 패턴 기반 설계
- 테이블 정의서 상단에 주요 조회 패턴 명시

#### [관계 테이블]
- 중복 방지를 위해 복합 UNIQUE 우선
  - (member_id, restaurant_id)
  - (subgroup_id, restaurant_id)

---

### 8.2 정렬 / 최근순 조회
- WHERE subgroup_id = ?
- ORDER BY created_at DESC

→ (subgroup_id, created_at DESC) 인덱스 고려

---

## 9. ERD 작성 표기 규약

- ERD는 도메인 영역 단위로 구획한다.
- PK, FK, UNIQUE, INDEX를 시각적으로 구분한다.
- deleted_at 존재 시 Soft Delete 라벨을 표시한다.
- 관계 테이블은 A_B 형태로 표현한다.
- joined_at, left_at 존재 시 이력 관계로 분류한다.

---

## 10. 스키마 품질 점검 (As-Is 기준)

### 10.1 DDL 오류
- subgroup_favorite_restaurant.deleted_at  
  TIMRSTAMP → TIMESTAMP

### 10.2 PK NOT NULL 위반
- ai_restaurant_recommendation
- ai_restaurant_feature
- batch_execution_history

### 10.3 소프트 삭제 혼재
- member_recent_search: is_deleted 사용
- id, id2 컬럼 동시 존재

### 10.4 ENUM 정책 혼재
- ENUM / VARCHAR ENUM 표현 혼재

### 10.5 네이밍 불일치
- chat_message_read.user_id → member_id 권장



