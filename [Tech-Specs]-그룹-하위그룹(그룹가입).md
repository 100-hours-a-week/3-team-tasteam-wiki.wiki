| 항목 | 내용 |
|---|---|
| 문서 제목 | 그룹/하위그룹(+그룹가입) 테크 스펙 |
| 문서 목적 | 그룹/하위그룹/가입(Join) 도메인의 데이터·흐름·API·운영 정책을 “문서만 보고 개발 가능한 수준”으로 고정한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.13 |
| 문서 버전 | v1.0 |

<br>

# 그룹/하위그룹(+그룹가입) - BE 테크스펙

<br>

---

# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자 커뮤니티(그룹/하위그룹) 진입 장벽을 낮추고, 운영 관리자 관점에서 안정적으로 관리 가능한 그룹 시스템을 제공한다.
    - **핵심 결과 (Key Result) 1:** 그룹 가입(Join) 성공률 `TBD`% 이상(코드 인증/비밀번호 검증 포함)
    - **핵심 결과 (Key Result) 2:** 그룹 가입 관련 4xx/5xx 비율을 모니터링하고 급증 시 알람 운영
    - **핵심 결과 (Key Result) 3:** “내 그룹 조회” p95 `TBD`ms 목표 달성
- **문제 정의 (Problem):**
    - 그룹/하위그룹/가입 기능이 여러 도메인에 흩어지면 멤버십 정합성(중복/탈퇴/복구)이 쉽게 깨진다.
    - “내 그룹 조회”가 그룹+하위그룹을 중첩 포함하는 구조라 조회 성능/페이징 정책이 필요하다.
    - 이메일 인증/외부 벤더 연동은 장애가 기본값이므로 재시도/제한/관측이 필수다.
- **가설 (Hypothesis):** 그룹/하위그룹/가입의 책임과 데이터 변경 지점을 한 문서로 고정하고, 인증 코드/멤버십 중복/삭제 정책을 명확히 하면 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.
- **관련 자료:**
    - ERD/DDL: `프로젝트 정의서/ERD/SQL.sql`
    - API 명세(검토/수정본): `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md`
    - API 공통 컨벤션: `프로젝트 정의서/API/API 공통 컨벤션 문서.md`
    - 확정된 기술/운영 전제: `백엔드 기술 의사결정 기록 /백엔드_기술_결정_요약(확정사항).md`

---

# **목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 그룹/하위그룹에 대한 리뷰 작성/수정(Review 도메인)
- 채팅 메시지/채팅방(채팅 도메인)
- 알림 발송/설정(알림 도메인)
- 회원 계정/프로필 변경, 로그인/토큰(인증/회원 도메인)

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **데이터베이스 스키마 (ERD)**

- 도메인 책임 요약
    - Group: 그룹 자체의 상태/정책(가입 방식/상태/주소/로고)
    - Subgroup: 그룹 하위 소모임
    - Membership: 그룹/하위그룹 소속(탈퇴는 soft delete)
    - Join(가입): 이메일 인증 또는 비밀번호 검증을 통해 멤버십 생성
- **주요 테이블:**
    - `group`: 그룹 기본 정보 및 가입 정책
    - `subgroup`: 하위그룹 기본 정보 및 가입 정책
    - `group_member`: 회원의 그룹 소속(soft delete)
    - `subgroup_member`: 회원의 하위그룹 소속(soft delete)
    - `group_request`: 그룹 생성 신청
    - `group_auth_code`: 이메일 인증 코드(현재 스키마로는 email 매핑 불가 → Open Questions 참고)
- **DDL (Data Definition Language):** `프로젝트 정의서/ERD/SQL.sql`

## **API 명세 (API Specifications)**

- **목차:**
    - [그룹 생성 신청](#그룹-생성-신청)
    - [그룹 상세 조회](#그룹-상세-조회)
    - [그룹 정보 수정(운영 관리자)](#그룹-정보-수정운영-관리자)
    - [그룹 삭제(운영 관리자)](#그룹-삭제운영-관리자)
    - [그룹 탈퇴(본인)](#그룹-탈퇴본인)
    - [그룹 멤버 조회(운영 관리자)](#그룹-멤버-조회운영-관리자)
    - [그룹 멤버 삭제(운영 관리자)](#그룹-멤버-삭제운영-관리자)
    - [그룹 리뷰 목록 조회](#그룹-리뷰-목록-조회)
    - [내 그룹 조회](#내-그룹-조회)
    - [내 하위그룹 목록 조회](#내-하위그룹-목록-조회)
    - [하위그룹 목록 조회](#하위그룹-목록-조회)
    - [하위그룹 상세 조회](#하위그룹-상세-조회)
    - [하위그룹 생성](#하위그룹-생성)
    - [하위그룹 탈퇴(본인)](#하위그룹-탈퇴본인)
    - [하위그룹 리뷰 목록 조회](#하위그룹-리뷰-목록-조회)
    - [그룹 가입: 이메일 인증번호 발송](#그룹-가입-이메일-인증번호-발송)
    - [그룹 가입: 이메일 인증번호 검증 후 가입](#그룹-가입-이메일-인증번호-검증-후-가입)
    - [그룹 가입: 비밀번호 검증 후 가입](#그룹-가입-비밀번호-검증-후-가입)

---

### **그룹 생성 신청**

- **API 명세:**
    - `POST /api/v1/group-creation-requests`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 18)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Request Body):** `name`, `joinType`, `email`, `address`, `detail_address`, `postal_code`
    - **처리 로직:**
        1. 요청 값 검증(형식/길이, email 유효성)
        2. 신청자(memberId) 활성 상태 확인
        3. 중복 신청 확인(정책): 동일 `email`에 대해 `PENDING` 신청이 있으면 409(`REQUEST_ALREADY_EXISTS`)
        4. `group_request` 생성
            - `company_name = name`(명세/ERD 매핑)
            - `request_type = UNOFFICIAL`(임시 기본값, 추후 확정)
            - `status = PENDING`
        5. `201` 반환(`data.id`, `status`, `createdAt`)
    - **트랜잭션 관리:** `group_request` insert 단일 트랜잭션
    - **동시성/멱등성(필요 시):** 중복 신청은 409 처리(멱등 응답으로 바꿀지 Open Questions)

### **그룹 상세 조회**

- **API 명세:**
    - `GET /api/v1/groups/{groupId}`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 19)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **처리 로직:**
        1. `group` 조회(`deleted_at is null`)
        2. 응답 매핑(명세의 `status: active`는 `"ACTIVE"`로 정규화)
    - **트랜잭션 관리:** 없음(읽기)
    - **동시성/멱등성(필요 시):** 해당 없음

### **그룹 정보 수정(운영 관리자)**

- **API 명세:**
    - `PATCH /api/v1/groups/{groupId}`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 20)
- **권한 :**
    - 운영 관리자(`member.role=ADMIN`)
- **구현 상세 :**
    - **요청 (Request Body):** `name?`, `address?`, `detail_address?`, `emailDomain?`, `status?`, `(임시) imageIds?`
    - **처리 로직:**
        1. 운영 관리자 권한 확인
        2. `group` 조회(soft delete 제외)
        3. 변경 값 검증(길이/포맷/status enum)
        4. `group` update + `updated_at` 갱신
    - **트랜잭션 관리:** update 단일 트랜잭션, 성공 시 204
    - **동시성/멱등성(필요 시):** 동시 수정 충돌 정책(낙관락 등) 필요 시 도입(현재 ERD에는 version 컬럼 없음)

### **그룹 삭제(운영 관리자)**

- **API 명세:**
    - `DELETE /api/v1/groups/{groupId}`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 21)
- **권한 :**
    - 운영 관리자
- **구현 상세 :**
    - **처리 로직:**
        1. 운영 관리자 권한 확인
        2. `group` 조회
        3. soft delete 처리: `group.deleted_at = now()`
        4. 하위 리소스 처리 정책 적용(하위그룹/멤버십을 함께 soft delete할지 결정)
    - **트랜잭션 관리:** group update(+ 정책에 따른 추가 update) 단일 트랜잭션, 성공 시 204
    - **동시성/멱등성(필요 시):** 이미 삭제된 그룹은 404 또는 204(멱등) 정책 확정 필요

### **그룹 탈퇴(본인)**

- **API 명세:**
    - `DELETE /api/v1/groups/{groupId}/members/me`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 22)
- **권한 :**
    - 로그인 사용자(본인)
- **구현 상세 :**
    - **처리 로직:**
        1. `group` 존재 확인
        2. `group_member` 조회(`group_id`, `member_id`, `deleted_at is null`)
        3. `group_member.deleted_at = now()`로 탈퇴 처리
        4. (정책) 해당 그룹의 하위그룹 멤버십도 함께 탈퇴 처리
    - **트랜잭션 관리:** 멤버십 update(들) 단일 트랜잭션, 성공 시 204
    - **동시성/멱등성(필요 시):** 중복 탈퇴 요청에 대해 204(멱등) vs 409(충돌) 정책 확정 필요

### **그룹 멤버 조회(운영 관리자)**

- **API 명세:**
    - `GET /api/v1/groups/{groupId}/members`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 23)
- **권한 :**
    - 운영 관리자
- **구현 상세 :**
    - **요청 (Query Parameters):**
        - `cursor`(선택, opaque)
        - `size`(선택, 기본 10, 최대 100)
    - **처리 로직:**
        1. 운영 관리자 권한 확인
        2. `group` 존재 확인(`deleted_at is null`)
        3. `group_member`에서 `group_id`의 멤버를 cursor 기반으로 조회(`deleted_at is null`)
        4. `member`를 조인하여 `nickname`, `profile_image_url` 조회
        5. `data + page(nextCursor/size/hasNext)` 반환(공통 컨벤션)
    - **트랜잭션 관리:** 없음(읽기)
    - **동시성/멱등성(필요 시):** 해당 없음
    - **인덱스(권장):**
        - `group_member(group_id, created_at, id)` 또는 `group_member(group_id, id)` + 정렬 기준 확정
        - `member(id)` 기본 PK
    - **명세 이슈(문서화):**
        - API 예시의 `profileImage` JSON 형식이 깨져 있음 → 구현은 `profileImageUrl`(문자열)로 우선 제공하거나, 이미지 모델 확정 후 `profileImage {id,url}`로 정리한다.

### **그룹 멤버 삭제(운영 관리자)**

- **API 명세:**
    - `DELETE /api/v1/groups/{groupId}/members/{userId}`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 24)
- **권한 :**
    - 운영 관리자
- **구현 상세 :**
    - **처리 로직:**
        1. 운영 관리자 권한 확인
        2. `group` 존재 확인
        3. 대상 사용자(`member`) 존재 확인
        4. `group_member` 조회(`group_id`, `member_id=userId`, `deleted_at is null`)
        5. `group_member.deleted_at = now()`로 탈퇴 처리
        6. (정책) 해당 그룹의 하위그룹 멤버십도 함께 탈퇴 처리
            - `subgroup`에서 `group_id=groupId`의 `id` 목록 조회
            - `subgroup_member`에서 `member_id=userId` AND `subgroup_id in (...)`를 soft delete
        7. 204 반환
    - **트랜잭션 관리:** 멤버십 update(들) 단일 트랜잭션(원자적으로 처리)
    - **동시성/멱등성(필요 시):** 이미 탈퇴 상태면 404 또는 204(멱등) 정책 확정 필요

### **그룹 리뷰 목록 조회**

- **API 명세:**
    - `GET /api/v1/groups/{groupId}/reviews`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 25)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Query Parameters):**
        - `cursor`(선택, opaque)
        - `size`(선택, 기본 10, 최대 100)
    - **처리 로직(권장: DB 기반 직접 조회):**
        1. `group` 존재 확인
        2. `review`에서 `group_id=groupId` AND `deleted_at is null` 조건으로 cursor 기반 조회
        3. `member` 조인으로 작성자 닉네임/프로필 조회
        4. `review_keyword` + `keyword`로 키워드 목록 조회(배치 조회)
        5. 썸네일 이미지(정책): `review_image.sort_order=0` 또는 첫 번째 이미지를 선택해 `image` 조인
        6. `data + page` 반환
    - **트랜잭션 관리:** 없음(읽기)
    - **동시성/멱등성(필요 시):** 해당 없음
    - **인덱스(권장):**
        - `review(group_id, created_at, id)`(cursor 페이징)
        - `review_keyword(review_id)`, `review_image(review_id, sort_order)`
    - **시간 표기:** 응답은 ISO-8601 문자열로 통일(UTC 또는 서비스 TZ는 운영 정책으로 확정)

### **내 그룹 조회**

- **API 명세:**
    - `GET /api/v1/me/groups`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 26)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Query Parameters):**
        - `cursor`(선택, opaque)
        - `size`(선택, 기본 10, 최대 100)
    - **처리 로직(권장: 2-step 조회 + in-memory join):**
        1. `group_member`에서 `member_id=me`의 소속 그룹을 cursor 기반으로 조회(`deleted_at is null`)
        2. 해당 `group_id` 목록으로 `group`을 배치 조회(`deleted_at is null`)
        3. (명세 준수) 응답에 `subgroups[]`를 포함해야 하면
            - `subgroup`을 `group_id in (...)`로 배치 조회
            - `memberCount`는 `subgroup_member`를 `subgroup_id in (...)`로 group by 집계(soft delete 제외)
        4. 응답 DTO 조립 후 `data + page` 반환
    - **트랜잭션 관리:** 없음(읽기)
    - **성능 고려:**
        - N+1 방지를 위해 group/subgroup/memberCount를 배치로 조회한다.
        - `memberCount` 실시간 집계가 부담이면 캐시 또는 비동기 집계로 전환(선택).

### **내 하위그룹 목록 조회**

- **API 명세:**
    - `GET /api/v1/me/groups/{groupId}/subgroups`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 27)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **의미:** “내가 가입한 하위그룹 중, `groupId`에 속한 하위그룹만 조회”
    - **요청 (Query Parameters):** `cursor`(선택), `size`(선택)
    - **처리 로직:**
        1. `group` 존재 확인
        2. `subgroup_member`에서 `member_id=me`의 소속 하위그룹을 조회(`deleted_at is null`)
        3. `subgroup` 조인/필터로 `subgroup.group_id=groupId` 조건 적용
        4. `data + page` 반환

### **하위그룹 목록 조회**

- **API 명세:**
    - `GET /api/v1/groups/{groupId}/subgroups`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 28)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Query Parameters):** `cursor`(선택), `size`(선택)
    - **처리 로직:**
        1. `group` 존재 확인
        2. `subgroup`에서 `group_id=groupId` 목록을 cursor 기반으로 조회
            - 노출 정책: `status=ACTIVE`만 노출할지 확정 필요
        3. `memberCount` 집계(실시간 group by 또는 캐시/비동기 집계)
        4. `data + page` 반환

### **하위그룹 상세 조회**

- **API 명세:**
    - `GET /api/v1/subgroups/{subgroupId}`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 29)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **처리 로직:**
        1. `subgroup` 조회
        2. `memberCount` 조회(soft delete 제외)
        3. 응답 DTO 반환
    - **권한 검증:** 기본은 로그인 사용자 접근 허용(비공개 하위그룹 정책이 생기면 별도 확정)

### **하위그룹 생성**

- **API 명세:**
    - `POST /api/v1/groups/{groupId}/subgroups`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 32)
- **권한 :**
    - 정책 확정 필요(후보: 그룹 멤버, 운영 관리자)
- **구현 상세 :**
    - **요청 (Request Body):** `name`, `description`, `profileImageId`, `joinType`, `groupPassword`
    - **처리 로직:**
        1. `group` 존재 확인
        2. 권한 확인(정책)
        3. `joinType=PASSWORD`이면 `groupPassword`를 해시(BCrypt)하여 `subgroup.join_password` 저장
        4. `subgroup` insert
        5. (정책) 생성자 자동 가입 여부 결정
    - **트랜잭션 관리:** subgroup insert(+ 정책에 따른 membership insert) 단일 트랜잭션
    - **동시성/멱등성(필요 시):** `(group_id, name)` 중복 허용 여부 확정 필요

### **하위그룹 탈퇴(본인)**

- **API 명세:**
    - `DELETE /api/v1/subgroups/{subgroupId}/members/me`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 30)
- **권한 :**
    - 로그인 사용자(본인)
- **구현 상세 :**
    - **처리 로직:**
        1. `subgroup` 존재 확인
        2. `subgroup_member` 조회 후 `deleted_at=now()` 처리
        3. 204 반환
    - **트랜잭션 관리:** update 단일 트랜잭션
    - **동시성/멱등성(필요 시):** 중복 요청 정책 확정(멱등 204 vs 409)

### **하위그룹 리뷰 목록 조회**

- **API 명세:**
    - `GET /api/v1/subgroups/{subgroupId}/reviews`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 31)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Query Parameters):** `cursor`(선택), `size`(선택)
    - **처리 로직(권장: DB 기반 직접 조회):**
        1. `subgroup` 존재 확인
        2. `review`에서 `subgroup_id=subgroupId` AND `deleted_at is null` 조건으로 cursor 기반 조회
        3. `member`, `review_keyword`/`keyword`, `review_image`/`image`를 배치 조회해 응답 DTO 조립
        4. `data + page` 반환

### **그룹 가입: 이메일 인증번호 발송**

- **API 명세:**
    - `POST /api/v1/groups/{groupId}/join/auth-email`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 40)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Request Body):** `email`
    - **처리 로직:**
        1. `group` 조회 및 `join_type=EMAIL` 확인
        2. email 검증
            - 정책(권장): `email == member.email`만 허용(verify 요청에 email이 없기 때문)
            - `group.email_domain`이 있으면 도메인 일치 검증
        3. 인증 코드 생성(예: 6자리), TTL 설정(예: 10분)
        4. Redis에 저장: `group:join:email:{groupId}:{email} = code` (TTL)
        5. 이메일 벤더로 발송(실패 시 5xx)
        6. 200 반환(`data.expiresAt`)
    - **트랜잭션 관리:** 없음(외부 연동 + Redis)
    - **동시성/멱등성(필요 시):** TTL 내 재발송 제한 정책(409 `EMAIL_ALREADY_EXISTS`) 적용

### **그룹 가입: 이메일 인증번호 검증 후 가입**

- **API 명세:**
    - `POST /api/v1/groups/{groupId}/join/auth-email/verify`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 41)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Request Body):** `code` (명세 기준)
    - **처리 로직:**
        1. `group` 조회 및 `join_type=EMAIL` 확인
        2. email 결정: `member.email` 사용(발송 단계에서 동일 email 강제)
        3. Redis에서 code 조회/비교(만료/시도횟수 제한 포함)
        4. `group_member` 생성 또는 soft delete 복구
        5. 201 반환(`data.verified=true`, `joinedAt`)
    - **트랜잭션 관리:** 멤버십 upsert 단일 트랜잭션
    - **동시성/멱등성(필요 시):** `(group_id, member_id)` 유니크로 중복 가입 방지, 충돌 시 멱등 처리 여부 확정

### **그룹 가입: 비밀번호 검증 후 가입**

- **API 명세:**
    - `POST /api/v1/groups/{groupId}/join/password`
    - API 문서 링크: `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md` (섹션 42)
- **권한 :**
    - 로그인 사용자
- **구현 상세 :**
    - **요청 (Request Body):** `code` (명세 기준이나 실제 의미는 비밀번호로 해석)
    - **처리 로직:**
        1. `group` 조회 및 `join_type=PASSWORD` 확인
        2. 그룹 비밀번호 저장 위치/정책 확인(현재 ERD에 부재 → Open Questions)
        3. 검증 성공 시 `group_member` 생성 또는 복구
        4. 201 반환
    - **트랜잭션 관리:** 멤버십 upsert 단일 트랜잭션
    - **동시성/멱등성(필요 시):** `(group_id, member_id)` 유니크로 중복 가입 방지

## **기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, JPA
- **Database:** PostgreSQL (PostGIS 사용 가능성: `geometry(Point, 4326)`), 확정 필요
- **Cache:** Redis
- **Async/Queue:** Redis Streams(기본), 필요 시 Kafka
- **Infrastructure:** AWS(S3, CloudFront)
- **외부 연동:** 이메일 벤더(인증번호 발송), FCM

---

# **이외 고려사항들 (Other Considerations) (Optional)**

- **성능:**
    - `GET /api/v1/me/groups`는 그룹 목록 + 하위그룹 중첩 응답으로 N+1 위험이 있어 “배치 조회 + in-memory join”을 기본으로 한다.
    - 목록 API는 cursor 기반 pagination을 적용한다(`size` 기본 10, 최대 100).
- **데이터 정합성:**
    - 멤버십은 soft delete이므로 “재가입 시 insert vs 복구(update)”를 명시한다.
    - 중복 요청(가입/탈퇴/삭제)에 대한 멱등성 정책(204 vs 409)을 통일한다.
- **보안:**
    - 운영 관리자 API는 Role 기반으로 강제한다(`member.role=ADMIN`).
    - 이메일 인증 코드는 TTL/시도 횟수 제한/재발송 제한을 둔다(브루트포스 방지).

---

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **그룹 생성 신청 매핑 이슈:**
    - API `joinType`(예: `WORK-EMAIL`)과 DB `request_type(OFFICIAL|UNOFFICIAL)`, `group.join_type(EMAIL|PASSWORD)`의 관계를 확정해야 한다. ([관련자: @TBD])
- **그룹 비밀번호 저장 위치:**
    - `group.join_type=PASSWORD`일 때 비밀번호(또는 초대 코드)를 어디에 저장할지(ERD에 부재) 결정 필요. ([관련자: @TBD])
- **이미지 모델 정합:**
    - ERD는 URL 기반, API는 `logoImage {id,url}` 형태 → id 타입/저장 방식 확정 필요. ([관련자: @TBD])
- **멱등성/중복 처리 정책:**
    - 탈퇴/가입/멤버 삭제 API의 중복 호출 시 204(멱등) vs 409(충돌) 일관 정책 결정 필요. ([관련자: @TBD])

---

# **용어 정의 (Glossary) (Optional)**

- **Group.status**
    - `ACTIVE`: 활성
    - `INACTIVE`: 비활성
- **Group.join_type**
    - `EMAIL`: 이메일 인증 기반 가입
    - `PASSWORD`: 비밀번호/초대 코드 기반 가입
- **Subgroup.join_type**
    - `OPEN`: 공개 가입
    - `PASSWORD`: 비밀번호 가입
- **GroupRequest.status**
    - `PENDING`: 승인 대기
    - `APPROVED`: 승인
    - `REJECTED`: 반려

<br>

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.13 | Codex | 기본 템플릿 형식으로 재작성 | - |
