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

## Sources of Truth

- ERD/DDL: `프로젝트 정의서/ERD/SQL.sql`
- API 명세(검토/수정본): `프로젝트 정의서/API/API_명세_컨벤션_검토_수정본.md`
- API 공통 컨벤션: `프로젝트 정의서/API/API 공통 컨벤션 문서.md`
- 확정된 기술/운영 전제: `백엔드 기술 의사결정 기록 /백엔드_기술_결정_요약(확정사항).md`
- 작성 절차/완료 정의: `프로젝트 정의서/실행 계획/도메인_테크스펙_작성_실행_계획.md`

<br>

---

# A. 요약 카드(1페이지)

- 도메인 한 줄 정의: “사용자가 소속될 ‘그룹’과 ‘하위그룹’을 관리하고, 가입/탈퇴 및 운영 관리자 기능을 제공한다.”
- 범위
  - 포함: 그룹 생성 신청, 그룹 CRUD(관리자 포함), 그룹 멤버십, 하위그룹 CRUD, 하위그룹 멤버십(탈퇴), 그룹 가입(이메일/비밀번호)
  - 제외: 그룹/하위그룹에 대한 리뷰 작성/수정(Review 도메인), 채팅(채팅 도메인), 알림(알림 도메인), 회원 프로필/계정 관리(Member/Auth 도메인)
- 주요 리스크
  - 명세/ERD 불일치(이미지 ID 타입, join 검증 요청 스키마 등)로 인한 구현 해석 차이
  - 멤버십 중복/동시성(중복 가입, 중복 탈퇴) 처리 정책 미정
  - “내 그룹 조회” 응답이 그룹+하위그룹을 중첩 포함하여 성능/페이징 전략 필요

<br>

---

# B. 도메인 경계와 책임

## B.1 도메인 책임(Do)

- Group: 그룹 기본 정보(이름/주소/상태/가입 방식), 그룹의 생명주기 관리(활성/비활성/삭제)
- Group Creation Request: 그룹 생성 신청의 접수/중복 방지/상태(PENDING/APPROVED/REJECTED) 관리
- Membership
  - GroupMember: 사용자의 그룹 소속/탈퇴(soft delete)
  - SubgroupMember: 사용자의 하위그룹 소속/탈퇴(soft delete)
- Join(가입)
  - 그룹 가입: 이메일 인증 기반 또는 비밀번호 기반의 가입 처리
  - 가입 시 그룹 멤버십 생성

## B.2 도메인 비책임(Do not)

- 사용자 인증/인가, 토큰, 로그인 상태: Auth 도메인
- 회원 정보의 원천(닉네임/이메일 변경 등): Member 도메인
- 업로드(이미지 메타/저장소 키/상태 관리): Upload/Image 도메인 (`S3/CloudFront`)
- 리뷰 데이터/검색: Review/Restaurant/Search 도메인

## B.3 연관 도메인/의존성

- upstream
  - Auth: `memberId` 식별(AccessToken)
  - Upload/Image: 그룹 로고/하위그룹 썸네일(이미지 업로드 후 참조)
- downstream
  - Review: 그룹/하위그룹 리뷰 목록 조회 시 Review 도메인 데이터를 조합하거나, Review 도메인 API를 그대로 노출(구현 방식 선택)
  - Notification/Email: 이메일 인증번호 발송, 가입/승인 등 이벤트성 알림(필요 시)

## B.4 용어/상태값(필수)

- Group
  - `type`: `OFFICIAL`, `UNOFFICIAL`
  - `join_type`: `EMAIL`, `PASSWORD`
  - `status`: `ACTIVE`, `INACTIVE`
- Subgroup
  - `join_type`: `OPEN`, `PASSWORD`
  - `status`: `ACTIVE`, `INACTIVE`
- GroupRequest
  - `status`: `PENDING`, `APPROVED`, `REJECTED`
  - `request_type`: `OFFICIAL`, `UNOFFICIAL`

<br>

---

# C. 데이터 설계

## C.1 모델 개요

- ERD/DDL: `프로젝트 정의서/ERD/SQL.sql`
- 도메인 소유 테이블
  - `group`, `subgroup`
  - `group_request`
  - `group_member`, `subgroup_member`
  - `group_auth_code`(이메일 인증 기반 가입에서 사용 — 명세 보완 필요)
- 참조 테이블
  - `member`(회원 식별/권한)
  - `image`(이미지 메타, 단 현재 그룹/하위그룹 스키마와 API 명세 간 불일치 존재)

## C.2 스키마 상세(핵심 테이블)

### C.2.1 `group`

- 목적: 그룹 기본 정보/정책(가입 방식/상태)
- 핵심 컬럼
  - `id`(PK)
  - `name`
  - `type`(`OFFICIAL|UNOFFICIAL`)
  - `join_type`(`EMAIL|PASSWORD`)
  - `email_domain`(EMAIL 가입 시 사용, nullable)
  - `status`(`ACTIVE|INACTIVE`)
  - `created_at`, `updated_at`, `deleted_at`(soft delete)
  - `logo_image_url`(nullable) — API 명세의 `logoImage.id`와 불일치(아래 Open Questions 참고)
- 인덱스/제약(권장)
  - `INDEX(status, id)`(활성 그룹 조회)
  - `UNIQUE(name)`는 비권장(동명이인/동명 그룹 가능성) → 대신 `OFFICIAL` 그룹일 때만 정책적으로 제한 여부를 Open Questions에서 결정

### C.2.2 `subgroup`

- 목적: 그룹 내 하위그룹(소모임) 정의
- 핵심 컬럼
  - `id`(PK), `group_id`(FK)
  - `name`, `description`
  - `join_type`(`OPEN|PASSWORD`), `join_password`(PASSWORD일 때만, 암호화 저장)
  - `status`(`ACTIVE|INACTIVE`)
  - `created_at`, `updated_at`
  - `profile_image_url`(nullable) — 이미지 모델 불일치 참고
- 인덱스/제약(권장)
  - `INDEX(group_id, id)`
  - `UNIQUE(group_id, name)`(그룹 내 중복 하위그룹명 허용 여부 정책 결정 필요)

### C.2.3 `group_member`

- 목적: 사용자-그룹 소속 관계(탈퇴는 soft delete)
- 핵심 컬럼: `group_id`, `member_id`, `created_at`, `deleted_at`
- 인덱스/제약(권장)
  - `UNIQUE(group_id, member_id)`(중복 가입 방지)
  - `INDEX(member_id, group_id)`(내 그룹 조회)

### C.2.4 `subgroup_member`

- 목적: 사용자-하위그룹 소속 관계(탈퇴는 soft delete)
- 핵심 컬럼: `subgroup_id`, `member_id`, `created_at`, `deleted_at`
- 인덱스/제약(권장)
  - `UNIQUE(subgroup_id, member_id)`
  - `INDEX(member_id, subgroup_id)`

### C.2.5 `group_request`

- 목적: 그룹 생성 신청 접수 및 상태 관리
- 핵심 컬럼
  - `member_id`(신청자), `email`(신청 이메일), `company_name`, `address`, `detail_address`, `postal_code`
  - `request_type`, `status`, `created_at`
  - `request_result_group_id`(승인 결과 생성된 그룹 ID, nullable)
- 인덱스/제약(권장)
  - `INDEX(status, created_at)`
  - “중복 신청” 기준(권장): `UNIQUE(email, status='PENDING')`는 DB에서 직접 강제하기 어렵기 때문에, 애플리케이션 레벨에서 (email + request_type) 기준으로 PENDING 존재 여부를 확인하고 409 처리(정책 확정 필요)

### C.2.6 `group_auth_code`

- 목적: 그룹 가입 이메일 인증번호 발급/만료 관리(현재 스키마로는 이메일 매핑 불가)
- 핵심 컬럼: `group_id`, `code`, `expires_at`, `created_at`
- 명세 이슈
  - 이메일 인증은 “어떤 이메일에 대해 어떤 코드가 발급되었는지”가 필요하지만, 현재 스키마에는 `email`이 없다.
  - API도 `verify` 요청에 `email`이 없다.
- 처리 방안(선택지)
  - (A) 스키마에 `email` 추가 + `UNIQUE(group_id, email)`(활성 코드 1개) + 코드 재발급 정책 명시
  - (B) Redis(TTL)로 이메일↔코드 매핑 저장(권장) + DB는 감사 로그로만 사용(또는 미사용)

## C.3 데이터 변경/삭제 정책

- Soft delete
  - `group.deleted_at`: 운영 관리자 삭제 시 soft delete
  - `group_member.deleted_at`, `subgroup_member.deleted_at`: 탈퇴 시 soft delete
- 보관/정리
  - `group_auth_code`: 만료 후 N일 보관/정리 정책 필요(또는 Redis 전환)

<br>

---

# D. 인터페이스 계약(HTTP/API)

> 모든 API 응답/에러는 `프로젝트 정의서/API/API 공통 컨벤션 문서.md`를 따른다.

## D.1 엔드포인트 카탈로그

- Group
  - `POST /api/v1/group-creation-requests` 그룹 생성 신청
  - `GET /api/v1/groups/{groupId}` 그룹 상세 조회
  - `PATCH /api/v1/groups/{groupId}` 그룹 정보 수정(운영 관리자)
  - `DELETE /api/v1/groups/{groupId}` 그룹 삭제(운영 관리자)
  - `DELETE /api/v1/groups/{groupId}/members/me` 그룹 탈퇴(본인)
  - `GET /api/v1/groups/{groupId}/members` 그룹 멤버 조회(운영 관리자)
  - `DELETE /api/v1/groups/{groupId}/members/{userId}` 그룹 멤버 삭제(운영 관리자)
  - `GET /api/v1/groups/{groupId}/reviews` 그룹 리뷰 목록 조회
  - `GET /api/v1/me/groups` 내 그룹 조회
  - `GET /api/v1/me/groups/{groupId}/subgroups` 내 하위그룹 목록 조회
- Subgroup
  - `GET /api/v1/groups/{groupId}/subgroups` 하위그룹 목록 조회
  - `GET /api/v1/subgroups/{subgroupId}` 하위그룹 상세 조회
  - `POST /api/v1/groups/{groupId}/subgroups` 하위그룹 생성
  - `DELETE /api/v1/subgroups/{subgroupId}/members/me` 하위그룹 탈퇴(본인)
  - `GET /api/v1/subgroups/{subgroupId}/reviews` 하위그룹 리뷰 목록 조회
- Join(그룹 가입)
  - `POST /api/v1/groups/{groupId}/join/auth-email` 이메일 인증번호 발송
  - `POST /api/v1/groups/{groupId}/join/auth-email/verify` 이메일 인증번호 검증 후 가입
  - `POST /api/v1/groups/{groupId}/join/password` 비밀번호 검증 후 가입

<br>

## D.2 계약 상세

### D.2.1 `POST /api/v1/group-creation-requests` — 그룹 생성 신청

- 인증/권한: 로그인 사용자
- Request(명세)
  - body: `name`, `joinType`, `email`, `address`, `detail_address`, `postal_code`
- Response
  - 201: `data.id`, `data.status=PENDING`, `data.createdAt`
- 처리 단계(의사코드 수준)
  1. 요청 값 검증(필수/형식/길이)
  2. 신청자(`memberId`) 조회 및 상태 확인(활성)
  3. 중복 신청 확인(정책 필요: 동일 `email`/`request_type`의 PENDING 존재 시 409)
  4. `group_request` 생성(status=PENDING)
  5. `201` 반환
- DB 변경
  - writes: `group_request` insert
- 트랜잭션 경계: insert 단일 트랜잭션
- 실패 설계(권장 코드)
  - 409 `REQUEST_ALREADY_EXISTS`: 중복 신청

### D.2.2 `GET /api/v1/groups/{groupId}` — 그룹 상세 조회

- 인증/권한: 로그인 사용자
- 처리 단계
  1. `groupId` 검증
  2. `group` 조회(`deleted_at is null`)
  3. 응답 DTO 매핑
- DB 변경: 없음
- 명세 이슈/수정안
  - 응답의 `status: active`는 `status: "ACTIVE"`로 정규화
  - `logoImage.id`가 UUID로 표현되어 있으나, 현재 `image.id`는 BIGINT이고 `group` 테이블에는 imageId가 없다 → `logoImage` 스펙 확정 필요(Open Questions)

### D.2.3 `PATCH /api/v1/groups/{groupId}` — 그룹 정보 수정(운영 관리자)

- 인증/권한: 운영 관리자(`member.role=ADMIN`)
- Request(수정안)
  - body: `name?`, `logoImageId?`, `address?`, `detailAddress?`, `emailDomain?`, `status?`
- 처리 단계
  1. 권한 확인(운영 관리자)
  2. `group` 조회(soft delete 제외)
  3. 변경 필드 검증
  4. 업데이트 수행(`group.updated_at` 갱신)
  5. 204 반환
- DB 변경
  - writes: `group` update
- 트랜잭션 경계: update 단일 트랜잭션
- 명세 이슈/수정안
  - `imageIds`(복수) vs 그룹 로고(단수) 불일치 → 단수 필드로 정리 필요

### D.2.4 `DELETE /api/v1/groups/{groupId}` — 그룹 삭제(운영 관리자)

- 인증/권한: 운영 관리자
- 처리 단계
  1. 권한 확인
  2. `group` 조회
  3. soft delete 처리: `group.deleted_at = now()`
  4. (정책) 하위그룹/멤버십 처리
     - 선택지: (A) 함께 soft delete, (B) 그룹만 soft delete(하위그룹/멤버십은 조회에서 제외)
  5. 204 반환
- DB 변경: `group` update(+ 정책에 따라 다른 테이블 update)

### D.2.5 `DELETE /api/v1/groups/{groupId}/members/me` — 그룹 탈퇴(본인)

- 인증/권한: 로그인 사용자(본인)
- 처리 단계
  1. `group` 존재/상태 확인
  2. `group_member` 조회(현재 멤버인지 확인: `deleted_at is null`)
  3. 탈퇴 처리: `group_member.deleted_at = now()`
  4. (정책) 하위그룹 멤버십 처리
     - 권장: 해당 그룹의 모든 `subgroup_member`도 함께 탈퇴 처리(정책 확정 필요)
  5. 204 반환
- DB 변경: `group_member` update(+ 정책에 따라 `subgroup_member` update)
- 동시성
  - 중복 탈퇴 요청: 이미 탈퇴 상태면 409 또는 204(멱등) 중 택1(정책 확정 필요)

### D.2.6 `GET /api/v1/groups/{groupId}/members` — 그룹 멤버 조회(운영 관리자)

- 인증/권한: 운영 관리자
- Pagination: cursor 기반(`cursor`, `size`)
- 정렬/커서(권장)
  - 기본 정렬: `group_member.created_at desc, group_member.id desc`
  - nextCursor: `(created_at, id)` 기반으로 서버가 발급한 opaque 값
- 처리 단계
  1. 권한 확인
  2. `group` 존재 확인
  3. `group_member` + `member` 조인/조회(soft delete 제외)
  4. DTO 매핑 후 `data + page` 반환
- DB 변경: 없음
- 명세 이슈/수정안
  - `profileImage`: JSON 구조가 깨져 있음 → `profileImageUrl` 또는 `profileImage {id,url}`로 스펙 확정 필요

### D.2.7 `DELETE /api/v1/groups/{groupId}/members/{userId}` — 그룹 멤버 삭제(운영 관리자)

- 인증/권한: 운영 관리자
- 처리 단계
  1. 권한 확인
  2. 대상 사용자 존재 확인(`member`)
  3. `group_member` 조회 및 soft delete
  4. (정책) 하위그룹 멤버십 함께 탈퇴 처리
  5. 204 반환
- DB 변경: `group_member` update(+ 정책에 따라 `subgroup_member` update)

### D.2.8 `GET /api/v1/groups/{groupId}/reviews` — 그룹 리뷰 목록 조회

- 인증/권한: 로그인 사용자
- Pagination: cursor 기반
- 데이터 소스
  - 선택지: (A) Review 도메인 조회를 그대로 위임(권장), (B) Group 도메인에서 join/조합
- 명세 이슈
  - `createdAt`이 `Z`(UTC)로 표기됨. 시간 정책에 따라 응답 TZ 표준을 고정해야 함(품질/운영 섹션)

### D.2.9 `GET /api/v1/me/groups` — 내 그룹 조회

- 인증/권한: 로그인 사용자
- Pagination: cursor 기반
- 처리 단계(권장)
  1. `group_member`에서 `memberId`의 소속 그룹 목록 조회(soft delete 제외)
  2. `group` 로드(soft delete/INACTIVE 처리 정책)
  3. 응답에 하위그룹을 포함할지 결정
     - 명세는 `subgroups[]`를 포함(중첩) → N+1/페이징/페치 전략이 필요
- 성능 고려(권장)
  - 1차: 그룹 목록 조회(페이징)
  - 2차: 해당 그룹들의 하위그룹 요약을 별도 조회 후 in-memory join(배치 조회)

### D.2.10 `GET /api/v1/me/groups/{groupId}/subgroups` — 내 하위그룹 목록 조회

- 인증/권한: 로그인 사용자
- 의미(권장 정의)
  - “내가 가입한 subgroups 중에서 groupId에 속한 것만 조회”
- Pagination: cursor 기반
- 처리 단계
  1. `group` 존재 확인
  2. `subgroup_member`에서 `memberId`의 가입 subgroups 조회(soft delete 제외)
  3. `subgroup.group_id=groupId`로 필터
  4. DTO 반환

### D.2.11 `GET /api/v1/groups/{groupId}/subgroups` — 하위그룹 목록 조회

- 인증/권한: 로그인 사용자
- Pagination: cursor 기반
- 처리 단계
  1. `group` 존재 확인
  2. `subgroup` 목록 조회(`status=ACTIVE` 정책 여부 결정)
  3. `memberCount` 집계 방식 결정(실시간 count vs 비동기 집계)

### D.2.12 `GET /api/v1/subgroups/{subgroupId}` — 하위그룹 상세 조회

- 인증/권한: 로그인 사용자
- 처리 단계
  1. `subgroup` 조회
  2. `memberCount` 및 썸네일 매핑
  3. DTO 반환

### D.2.13 `POST /api/v1/groups/{groupId}/subgroups` — 하위그룹 생성

- 인증/권한: 로그인 사용자(그룹 멤버만 허용 여부 정책 필요), 또는 운영 관리자(정책 확정 필요)
- Request(명세)
  - `name`, `description`, `profileImageId`, `joinType`, `groupPassword`
- 처리 단계
  1. `group` 존재 확인
  2. 권한 확인(그룹 멤버인지, 운영 관리자 전용인지)
  3. 요청 값 검증(비밀번호면 hash 저장)
  4. `subgroup` 생성
  5. (정책) 생성자를 하위그룹에 자동 가입 처리(`subgroup_member` 생성) 여부 결정
  6. 응답: 201로 정리 권장(`data.id`)
- DB 변경
  - writes: `subgroup` insert (+ 정책에 따라 `subgroup_member` insert)
- 명세 이슈/수정안
  - 응답이 200으로 되어 있으나 생성은 201이 컨벤션에 맞음
  - `profileImageId`는 UUID처럼 보이나, 업로드/이미지 ID 타입 확정 필요

### D.2.14 `DELETE /api/v1/subgroups/{subgroupId}/members/me` — 하위그룹 탈퇴(본인)

- 인증/권한: 로그인 사용자
- 처리 단계
  1. `subgroup` 존재 확인
  2. `subgroup_member` 조회 후 soft delete
  3. 204 반환
- DB 변경: `subgroup_member` update
- 동시성: 중복 요청 처리 정책 확정(멱등 204 vs 409)

### D.2.15 `GET /api/v1/subgroups/{subgroupId}/reviews` — 하위그룹 리뷰 목록 조회

- 인증/권한: 로그인 사용자
- Pagination: cursor 기반
- 데이터 소스: Review 도메인 위임 권장(구현 선택)

### D.2.16 `POST /api/v1/groups/{groupId}/join/auth-email` — 이메일 인증번호 발송

- 인증/권한: 로그인 사용자
- 전제
  - 그룹의 `join_type=EMAIL`
  - (선택) 그룹의 `email_domain`과 요청 email의 도메인 일치
- 처리 단계(권장)
  1. `group` 조회 및 `join_type` 확인
  2. 이메일 형식 검증 및 도메인 제한 검증(정책)
  3. 인증 코드 생성(6자리), TTL 설정(예: 10분)
  4. 이메일 발송(외부 벤더)
  5. 저장소에 코드 저장(권장: Redis TTL)
  6. 응답: 200 + `data {expiresAt}`(id는 선택)
- 실패 설계
  - 409 `EMAIL_ALREADY_EXISTS`: TTL 내 재발송 제한(정책)

### D.2.17 `POST /api/v1/groups/{groupId}/join/auth-email/verify` — 이메일 인증번호 검증 후 가입

- 인증/권한: 로그인 사용자
- Request(수정안)
  - body: `email`, `code`
- 처리 단계(권장)
  1. `group` 조회 및 `join_type=EMAIL` 확인
  2. 저장소(예: Redis)에서 email↔code 검증(만료/횟수 제한 포함)
  3. 이미 가입한 사용자면 멱등 처리(정책) 또는 409
  4. `group_member` 생성(soft delete 복구 포함)
  5. (정책) 기본 하위그룹 자동 가입 여부 결정
  6. 201 반환(`data.verified=true`, `joinedAt`)
- DB 변경
  - writes: `group_member` insert 또는 update(복구)
- 동시성/멱등성
  - `UNIQUE(group_id, member_id)`로 중복 가입 방지 + 충돌 시 409 또는 201(멱등) 정책 결정

### D.2.18 `POST /api/v1/groups/{groupId}/join/password` — 비밀번호 검증 후 가입

- 인증/권한: 로그인 사용자
- Request(수정안)
  - body: `password`
- 처리 단계(권장)
  1. `group` 조회 및 `join_type=PASSWORD` 확인
  2. 그룹 비밀번호 저장 위치/정책 확인(현재 `group`에 비밀번호 컬럼이 없음 → Open Questions)
  3. 검증 성공 시 `group_member` 생성
  4. 201 반환

<br>

---

# E. 핵심 흐름(시퀀스 중심)

## Flow 1: 이메일 인증 기반 그룹 가입

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant BE as API
  participant R as Redis(TTL)
  participant M as Mail Vendor
  participant DB as DB

  U->>BE: POST /groups/{groupId}/join/auth-email (email)
  BE->>DB: group 조회(join_type/email_domain)
  BE->>R: SET join:{groupId}:{email}=code (TTL)
  BE->>M: 인증메일 발송(code)
  BE-->>U: 200 {expiresAt}

  U->>BE: POST /groups/{groupId}/join/auth-email/verify (email, code)
  BE->>R: GET join:{groupId}:{email} + 비교
  BE->>DB: group_member upsert(UNIQUE)
  BE-->>U: 201 {verified:true, joinedAt}
```

## Flow 2: 그룹 탈퇴(본인) + 하위그룹 동시 탈퇴(정책)

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant BE as API
  participant DB as DB

  U->>BE: DELETE /groups/{groupId}/members/me
  BE->>DB: group_member 조회(deleted_at is null)
  BE->>DB: group_member.deleted_at=now()
  opt 정책: 하위그룹도 함께 탈퇴
    BE->>DB: subgroup_member (groupId 하위) deleted_at=now()
  end
  BE-->>U: 204
```

## Flow 3: 하위그룹 생성(생성자 자동 가입 정책 포함)

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant BE as API
  participant DB as DB

  U->>BE: POST /groups/{groupId}/subgroups
  BE->>DB: group 조회
  BE->>DB: subgroup insert
  opt 정책: 생성자 자동 가입
    BE->>DB: subgroup_member insert
  end
  BE-->>U: 201 {id}
```

<br>

---

# F. 보안/컴플라이언스(도메인 관점)

- 인증: `Authorization: Bearer {accessToken}` (공통 컨벤션)
- 인가(핵심)
  - 운영 관리자 전용: 그룹 수정/삭제, 그룹 멤버 조회/삭제
  - 본인 전용: 그룹/하위그룹 탈퇴
- 이메일 인증 가입
  - 코드 TTL, 재발송 제한, 시도 횟수 제한(예: 5회) 필요
  - 이메일 도메인 제한(`group.email_domain`)을 강제할지 정책 확정 필요
- 비밀번호 가입
  - 비밀번호(또는 공유 코드) 저장은 반드시 해시(BCrypt 등)로 저장
  - 현재 ERD에 그룹 비밀번호 컬럼 없음 → 저장 위치 정책 확정 필요

<br>

---

# G. 비기능 요구(운영 품질)

- 기술 스택 전제: `백엔드 기술 의사결정 기록 /백엔드_기술_결정_요약(확정사항).md`
  - Spring Boot 3, JPA, Redis(Cache/Stream)
  - 업로드: S3/CloudFront, 이메일 벤더, FCM 존재
- 성능 목표(초안)
  - `GET /api/v1/me/groups`: p95 300ms 이하(하위그룹 중첩 포함 시 별도 합의 필요)
  - 목록 API: cursor paging, size 기본 10 / 최대 100
- 캐시(선택)
  - `GET /api/v1/groups/{groupId}`: TTL 캐시 가능(상태 변경 빈도 낮음)
- 관측성
  - 로그 키: `requestId`, `memberId`, `groupId`, `subgroupId`
  - 메트릭: 가입 성공/실패(코드 mismatch), 이메일 발송 실패율, 중복 가입(409) 비율
- 시간 정책(확정사항 반영)
  - DB 저장은 ISO timestamp, 응답은 ISO-8601로 통일
  - 응답 TZ 표준(UTC 고정 vs 서비스 TZ 고정 vs 사용자 TZ 변환)은 API 게이트웨이/프론트 정책과 함께 확정 필요

<br>

---

# H. 롤아웃/롤백

- DB 변경(이미 반영됨)
  - `group_request.request_result_group_id` 컬럼 사용(승인 결과 그룹 ID 저장)
- 추가 스키마 변경이 필요한 경우(이미지/가입 코드/제약조건 등), 도메인 릴리즈 티켓으로 분리하고 점진 배포한다.

<br>

---

# I. 결정 사항(Decision Log)

- `DEC-01` 그룹/하위그룹/가입을 단일 도메인 스펙으로 묶는다: API/ERD가 강하게 연관되어 있고, 핵심 흐름이 멤버십을 공유한다.
- `DEC-02` 이메일 인증 코드는 Redis TTL 저장을 우선 고려한다: 스키마가 email 매핑을 지원하지 않고, TTL/재발송 제한/시도 제한이 요구된다.

<br>

---

# J. 미해결 과제(Open Questions)

- `OQ-01` 그룹 생성 신청의 `joinType` 값(예: `WORK-EMAIL`)을 `group.join_type(EMAIL|PASSWORD)` 및 `group_request.request_type(OFFICIAL|UNOFFICIAL)`과 어떻게 매핑할지? / 담당 `<TBD>` / 기한 `<TBD>`
- `OQ-02` 그룹/하위그룹 이미지 모델 확정: ERD는 URL 문자열, API는 `id+url`(UUID처럼 표기) → `image.id(BIGINT)` 기반으로 갈지, URL만 노출할지? / 담당 `<TBD>` / 기한 `<TBD>`
- `OQ-03` 이메일 인증 verify 요청 스키마 확정: 현재 API는 `code`만 존재(이메일/요청ID 없음) → `{email, code}` 또는 `{verificationId, code}` 중 선택 / 담당 `<TBD>` / 기한 `<TBD>`
- `OQ-04` 그룹 비밀번호 가입 정책: 그룹 비밀번호(또는 공유 코드) 저장 위치(ERD 부재), 변경/초기화 정책 / 담당 `<TBD>` / 기한 `<TBD>`
- `OQ-05` 그룹 탈퇴 시 하위그룹 멤버십 자동 탈퇴 여부 / 담당 `<TBD>` / 기한 `<TBD>`
- `OQ-06` 하위그룹 생성 권한: 그룹 멤버 누구나 vs 그룹 관리자 vs 운영 관리자 / 담당 `<TBD>` / 기한 `<TBD>`
- `OQ-07` 멱등성 정책: 가입/탈퇴/멤버 삭제가 중복 호출될 때 204(멱등) vs 409(충돌) / 담당 `<TBD>` / 기한 `<TBD>`

<br>

---

## 변경 이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.13 | Codex | 그룹+하위그룹(+그룹가입) 도메인 테크스펙 초안 작성 | - |

