
항목 | 내용
-- | --
문서 제목 | 그룹–하위그룹(Group–Subgroup) 테크 스펙
문서 목적 | 그룹 및 하위그룹 도메인의 요구사항·데이터 모델·API 계약·정책을 정의하여 구현/리뷰/테스트 기준으로 활용한다.
작성 및 관리 | Backend Team
최초 작성일 | YYYY.MM.DD
최종 수정일 | YYYY.MM.DD
문서 버전 | v1.0

<h1>그룹-서브그룹(Group-Subgroup) - BE 테크스펙</h1>
<hr>
<h1>[1] 배경 (Background)</h1>
<h2>[1-1] 프로젝트 목표 (Objective)</h2>
<p>사용자가 그룹의 기본 정보를 확인하고, 음식점 카테고리별로 해당 그룹이 리뷰를 작성한 음식점 목록을 탐색한다.또한 해당 그룹의 하위그룹 목록을 확인하고,이름 기반 검색을 통해 원하는 하위그룹을 탐색할 수 있다.</p>
<ul>
<li>핵심 결과 (Key Result) 1: 그룹 상세 조회(GET /api/v1/groups/{groupId}) p95 TBDms 달성(그룹 기본 정보 + 카테고리별 음식점 목록)</li>
<li>핵심 결과 (Key Result) 2: 그룹 기준 음식점 목록 조회(GET /api/v1/groups/{groupId}/restaurants) p95 TBDms 달성(카테고리 필터 적용)</li>
<li>핵심 결과 (Key Result) 3: 하위그룹 목록 및 검색(GET /api/v1/groups/{groupId}/subgroups) p95 TBDms 달성(이름 기반 검색 포함)</li>
</ul>
<h2>[1-2] 문제 정의 (Problem)</h2>
<ul>
<li>
<p>그룹 상세 화면에서 <strong>그룹 단위 데이터</strong>와 <strong>하위그룹 단위 활동 결과</strong>가 함께 노출된다.</p>
<p>→ 책임 경계가 명확하지 않으면 도메인 복잡도가 급격히 증가한다.</p>
</li>
<li>
<p>리뷰는 항상 <strong>그룹 컨텍스트</strong>를 가지지만 실제 활동 단위는 <strong>하위그룹</strong>일 수 있다.</p>
<p>→ 이를 동일 도메인으로 단순 처리하면 권한 검증·에러 기준이 혼재된다.</p>
</li>
<li>
<p>하위그룹을 단순 컬럼이나 옵션으로 모델링할 경우 인원수 기반 정렬, 이름 검색, 하위그룹 단위 권한 확장을 안정적으로 제공하기 어렵다.</p>
</li>
<li>
<p>그룹 상태 변경(ACTIVE/INACTIVE/DELETED) 시 하위그룹·하위그룹 멤버·리뷰 노출 정책이 불명확해질 수 있다.</p>
</li>
<li>
<p>조회 중심(Group)과 활동 중심(Subgroup)을 분리하지 않으면 성능 지표(p95), 에러 지표(403/409/5xx), 운영 책임 범위를 정의하기 어렵다.</p>
</li>
</ul>
<h2>[1-3] 가설 (Hypothesis)</h2>
<p>그룹과 하위그룹을 **독립 도메인(단, 강한 관계)**으로 모델링하고 조회 중심(Group)과 참여/행위 중심(Subgroup)을 분리하면 권한·상태·성능 기준이 명확해지고, 구현/테스트/운영 안정성이 향상된다.</p>
<hr>
<h1>[2] 목표가 아닌 것 (Non-goals)</h1>
<ul>
<li>하위그룹 채팅(실시간/읽음/알림)</li>
<li>음식점 찜 등록/해제/목록</li>
<li>그룹 추천/랭킹/AI 자동 분류</li>
<li>관리자용 그룹/하위그룹 운영 백오피스</li>
<li>알림 전송 파이프라인(푸시/이메일)</li>
<li>그룹/하위그룹 탈퇴</li>
</ul>
<hr>
<h1>[3] 설계 및 기술 자료 (Architecture and Technical Documentation)</h1>
<h2>[3-1] 도메인 모델 개요</h2>
<ul>
<li>그룹–하위그룹 관계 정의
<ul>
<li><code>Group 1 : N Subgroup</code></li>
<li><code>Group 1 : N GroupMember</code></li>
<li><code>Subgroup 1 : N SubgroupMember</code></li>
</ul>
</li>
<li>핵심 식별자
<ul>
<li>Group: <code>group.id</code></li>
<li>Subgroup: <code>subgroup.id</code></li>
</ul>
</li>
<li>상태 모델 요약
<ul>
<li>Group: <code>ACTIVE | INACTIVE</code></li>
<li>Subgroup: <code>ACTIVE | INACTIVE</code></li>
</ul>
</li>
</ul>
<hr>
<h2>[3-2] 권한 및 책임 모델</h2>
<ul>
<li>그룹 레벨 권한
<ul>
<li>그룹 상세/음식점 목록: <code>PUBLIC</code></li>
<li>그룹 가입: 정책에 따라 <code>PUBLIC</code> 또는 인증 필요</li>
<li>그룹 생성: <code>ADMIN</code></li>
</ul>
</li>
<li>하위그룹 레벨 권한
<ul>
<li>하위그룹 목록 조회: 그룹 멤버</li>
<li>하위그룹 상세: 하위 그룹 멤버</li>
<li>하위그룹 참여: 그룹 멤버</li>
</ul>
</li>
<li>관리자/운영자 역할
<ul>
<li>그룹 생성
<ul>
<li>현재 정책 기준으로 그룹 생성은 관리자(ADMIN) 권한으로 제한한다.</li>
<li>향후 운영 정책 변경에 따라, 그룹 생성 권한을 사용자(USER)에게 위임하는 확장 가능성을 고려한다.</li>
</ul>
</li>
<li>그룹 비활성화(INACTIVE)
<ul>
<li>운영 정책 또는 문제 발생시 그룹을 <code>INACTIVE</code>상태로 전환할 수 있다.</li>
<li>비활성화된 그룹은 사용자 조회, 참여대상에서 제외된다.</li>
</ul>
</li>
<li>비정상 하위그룹 관리
<ul>
<li>정책 위반 또는 문제 발생 하위그룹을 <code>INACTIVE</code> 상태로 전환할 수 있다.</li>
</ul>
</li>
</ul>
</li>
<li>인증(Auth) 도메인과의 경계
<ul>
<li>인증/토큰 검증: Auth 도메인</li>
<li>그룹/하위그룹 멤버 여부 판단: 본 도메인 책임</li>
</ul>
</li>
</ul>
<hr>
<h2>[3-3] 모듈 구성</h2>
<ul>
<li>group 모듈
<ul>
<li>그룹 생성 및 기본 정보 관리</li>
<li>그룹 상태 관리(<code>ACTIVE / INACTIVE</code>)</li>
<li>그룹 가입 정책(<code>EMAIL / PASSWORD</code>) 적용</li>
<li>그룹 노출 여부 판단</li>
</ul>
</li>
<li>subgroup 모듈
<ul>
<li>하위그룹 생성 및 기본 정보 관리</li>
<li>하위그룹 상태 관리(<code>ACTIVE / INACTIVE</code>)</li>
<li>하위그룹 참여 정책(<code>FREE / PASSWORD</code>) 적용</li>
</ul>
</li>
<li>membership 모듈
<ul>
<li>그룹 멤버십 관리: <code>group_member</code></li>
<li>하위그룹 멤버십 관리: <code>subgroup_member</code></li>
<li>그룹/하위그룹 소속 여부 검증</li>
<li>중복 가입 방지 및 권한 판단 기준 제공</li>
</ul>
</li>
</ul>
<p><strong>외부 의존</strong></p>
<p>flowchart LR
subgraph Domains[&quot;Core Domains&quot;]
Group[Group Domain]
Subgroup[Subgroup Domain]
```mermaid
flowchart LR
subgraph Domains["Core Domains"]
Group[Group Domain]
Subgroup[Subgroup Domain]
Membership[Membership]
end
subgraph Auth["Auth Domain"]
    AUTH[Auth / Security]
end

subgraph Restaurant["Restaurant Context"]
    REST[Restaurant Domain]
    REVIEW[Review Domain]
end

%% Auth dependency
AUTH -->|memberId, role| Group
AUTH -->|memberId| Membership

%% Group relations
Group --> Subgroup
Group --> Membership
Subgroup --> Membership

%% Read-only dependencies
Group -->|context-based read| REST
Group -->|context-based read| REVIEW
```
<hr>
<h2>[3-4] 정책(Policy)</h2>
<ul>
<li>그룹 생성 정책
<ul>
<li>그룹 생성은 관리자(ADMIN) 권한으로만 허용한다.</li>
<li>그룹은 생성 시 가입 방식(<code>join_type</code>)을 반드시 지정해야 한다.
<ul>
<li><code>EMAIL</code> : 이메일 도메인 기반 가입</li>
<li><code>PASSWORD</code> : 비밀번호 기반 가입</li>
</ul>
</li>
<li><code>EMAIL</code> 유형 그룹 생성 시:
<ul>
<li><code>email_domain</code> 값은 필수이다.</li>
<li>가입 시 사용자의 이메일 도메인이 그룹의 <code>email_domain</code>과 일치해야 한다.</li>
<li>이메일 인증 절차를 통과하지 못한 사용자는 가입할 수 없다.</li>
</ul>
</li>
<li><code>PASSWORD</code> 유형 그룹 생성 시:
<ul>
<li>그룹 비밀번호는 필수이며, 서버에 해시 처리하여 저장한다.</li>
<li>가입 시 입력한 비밀번호 검증 성공 시에만 가입을 허용한다.</li>
</ul>
</li>
<li>그룹은 생성 직후 기본 상태를 <code>ACTIVE</code>로 가진다.</li>
<li>동일한 이름의 그룹 중복 생성은 허용하지 않는다(정책 기준, 제약 방식은 DB/애플리케이션 레벨에서 강제).</li>
</ul>
</li>
<li>하위그룹 생성 정책
<ul>
<li>하위그룹은 해당 그룹의 멤버만 생성할 수 있다.</li>
<li>하위그룹 생성 시 반드시 **참여 방식(<code>join_type</code>)**을 지정해야 한다.
<ul>
<li><code>OPEN</code> : 별도 검증 없이 즉시 참여 가능</li>
<li><code>PASSWORD</code> : 비밀번호 검증 성공 시 참여 가능</li>
</ul>
</li>
<li><code>PASSWORD</code> 유형 하위그룹 생성 시:
<ul>
<li>하위그룹 비밀번호는 필수이며, 서버에 해시 처리하여 저장한다.</li>
</ul>
</li>
<li>하위그룹은 생성 시 자동으로 <code>ACTIVE</code> 상태가 된다.</li>
<li>동일 그룹 내에서 하위그룹 이름은 중복될 수 없다.</li>
<li>비활성화(<code>INACTIVE</code>) 상태의 그룹에서는 하위그룹을 생성할 수 없다.</li>
</ul>
</li>
<li>가입/노출 정책
<ul>
<li>그룹 노출 정책
<ul>
<li><code>status=ACTIVE</code> 인 그룹만 사용자에게 노출된다.</li>
<li><code>INACTIVE</code> 그룹은 목록/검색/직접 접근 모두에서 제외된다.</li>
</ul>
</li>
<li>그룹 가입 정책
<ul>
<li>그룹의 <code>join_type</code> 에 따라 가입 방식이 결정된다.
<ul>
<li><code>EMAIL</code> : 지정된 이메일 도메인 인증 성공 시 가입 가능</li>
<li><code>PASSWORD</code> : 그룹 비밀번호 검증 성공 시 가입 가능</li>
</ul>
</li>
</ul>
</li>
<li>하위그룹 노출 정책
<ul>
<li><code>status=ACTIVE</code> 인 하위그룹만 그룹 멤버에게 노출된다.</li>
<li>그룹 멤버가 아닌 경우 하위그룹 목록/상세 접근이 불가능하다.</li>
</ul>
</li>
<li><strong>하위그룹 가입 정책</strong>
<ul>
<li>그룹 멤버만 하위그룹 가입을 시도할 수 있다.</li>
<li>하위그룹의 <code>join_type</code> 에 따라 참여 방식이 결정된다.
<ul>
<li><code>OPEN</code> : 검증 없이 즉시 참여</li>
<li><code>PASSWORD</code> : 하위그룹 비밀번호 검증 성공 시 참여</li>
</ul>
</li>
</ul>
</li>
<li><strong>공통 제한</strong>
<ul>
<li>비활성화(<code>INACTIVE</code>) 상태의 그룹/하위그룹에는 신규 가입이 불가능하다.</li>
<li>이미 가입된 멤버의 기존 소속 정보는 유지하되, 신규 활동은 제한된다.</li>
</ul>
</li>
</ul>
</li>
<li>중복 방지 정책
<ul>
<li><strong>그룹 중복 방지</strong>
<ul>
<li>동일한 이름의 그룹은 중복 생성할 수 없다.</li>
<li>그룹 이름 중복 여부는 생성 시점에 검증한다.</li>
<li>중복 기준은 <code>group.name</code> 단일 기준으로 한다.</li>
</ul>
</li>
<li><strong>하위그룹 중복 방지</strong>
<ul>
<li>동일 그룹 내에서 하위그룹 이름은 중복될 수 없다.</li>
<li>중복 기준은 <code>(group_id, subgroup.name)</code> 조합이다.</li>
<li>그룹이 다른 경우에는 동일한 하위그룹 이름을 허용한다.</li>
</ul>
</li>
<li><strong>멤버십 중복 방지</strong>
<ul>
<li>하나의 사용자는 동일 그룹에 중복 가입할 수 없다.</li>
<li>하나의 사용자는 동일 하위그룹에 중복 참여할 수 없다.</li>
<li>중복 가입/참여 요청은 멱등하게 처리하거나 오류로 응답한다(정책 고정).</li>
</ul>
</li>
</ul>
</li>
<li>삭제/비활성 정책
<ul>
<li><strong>공통 원칙</strong>
<ul>
<li>그룹 및 하위그룹은 <strong>물리 삭제를 수행하지 않는다.</strong></li>
<li>모든 삭제 개념은 <code>status</code> 기반의 <strong>소프트 비활성화(INACTIVE)</strong> 로 처리한다.</li>
</ul>
</li>
<li><strong>그룹 비활성화 정책</strong>
<ul>
<li>그룹이 <code>INACTIVE</code> 상태로 전환되면:
<ul>
<li>그룹 상세/목록/검색에서 노출되지 않는다.</li>
<li>신규 그룹 가입 및 하위그룹 생성이 불가능하다.</li>
</ul>
</li>
<li>그룹 비활성화 시, 소속된 모든 하위그룹은 자동으로 <code>INACTIVE</code> 처리된다.</li>
</ul>
</li>
<li><strong>하위그룹 비활성화 정책</strong>
<ul>
<li>하위그룹이 <code>INACTIVE</code> 상태로 전환되면:
<ul>
<li>하위그룹 목록/상세에서 노출되지 않는다.</li>
<li>신규 하위그룹 참여가 불가능하다.</li>
</ul>
</li>
<li>기존 하위그룹 멤버십 데이터는 유지한다.</li>
</ul>
</li>
<li><strong>멤버십 데이터 정책</strong>
<ul>
<li><code>group_member</code>, <code>subgroup_member</code> 데이터는 비활성화 시 삭제하지 않는다.</li>
<li>상태 변경 이후에도 이력 및 참조 목적의 조회는 가능하다.</li>
<li>활동성 판단 시에는 항상 상위 그룹/하위그룹의 <code>status=ACTIVE</code> 여부를 함께 검증한다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h2>[3-5] 생명주기 / 상태 관리</h2>
<ul>
<li>그룹 생명주기
<ul>
<li><code>ACTIVE</code> → <code>INACTIVE</code></li>
<li>그룹은 생성 직후 <code>ACTIVE</code> 상태가 된다.</li>
<li><code>INACTIVE</code> 상태의 그룹은 사용자에게 노출되지 않는다.</li>
</ul>
</li>
<li>하위그룹 생명주기
<ul>
<li><code>ACTIVE</code> → <code>INACTIVE</code></li>
<li>하위그룹은 생성 직후 <code>ACTIVE</code> 상태가 된다.</li>
<li><code>INACTIVE</code> 상태의 하위그룹은 사용자에게 노출되지 않는다.</li>
</ul>
</li>
<li>상태 전이 규칙
<ul>
<li><code>ACTIVE</code> → <code>INACTIVE</code>
<ul>
<li>관리자 또는 운영 정책에 의해 전환 가능</li>
</ul>
</li>
<li><code>INACTIVE</code> → <code>ACTIVE</code>
<ul>
<li>기본 정책상 허용하지 않는다(재활성화 불가)</li>
</ul>
</li>
<li>상위 그룹이 <code>INACTIVE</code> 인 경우:
<ul>
<li>소속된 모든 하위그룹은 자동으로 <code>INACTIVE</code> 처리된다.</li>
</ul>
</li>
<li>하위그룹의 상태는 상위 그룹의 상태를 초과할 수 없다.</li>
</ul>
</li>
<li>Soft Delete 정책
<ul>
<li>그룹 및 하위그룹은 물리 삭제하지 않는다.</li>
<li>삭제 개념은 <code>status=INACTIVE</code> 전환으로 처리한다.</li>
<li><code>INACTIVE</code> 데이터는:
<ul>
<li>사용자 조회/목록/검색 대상에서 제외된다.</li>
<li>운영 목적의 조회에서는 접근 가능하다.</li>
</ul>
</li>
<li>멤버십(<code>group_member</code>, <code>subgroup_member</code>) 데이터는 삭제하지 않는다.</li>
<li>모든 조회 쿼리는 기본적으로 <code>status=ACTIVE</code> 조건을 포함해야 한다.</li>
</ul>
</li>
</ul>
<hr>
<h2>[3-6] 핵심 Flow</h2>
<ul>
<li>그룹 생성 Flow</li>
<li>하위그룹 생성 Flow</li>
<li>그룹 가입 Flow</li>
<li>하위그룹 참여 Flow</li>
<li>예외/실패 Flow</li>
</ul>
<hr>
<h2>[3-7] 데이터베이스 스키마 (ERD)</h2>
<p><a href="https://www.erdcloud.com/d/TXZ3CApePpKwEyacT">https://www.erdcloud.com/d/TXZ3CApePpKwEyacT</a></p>
```mermaid
erDiagram
Group ||--o{ GroupMember : has
Group ||--o{ Subgroup : has
Subgroup ||--o{ SubgroupMember : has
Subgroup ||--o{ SubgroupRestaurant : bookmarks

Group ||--o{ GroupAuthCode : issues
```
<hr>
<h2>[3-8] 테이블 정의</h2>
<p><a href="https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C">https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/[ERD]-테이블-정의서</a></p>
<h3>[3-9-1] <strong>group</strong></h3>
<p><strong>역할</strong></p>
<ul>
<li>그룹 도메인의 <strong>마스터 테이블</strong></li>
<li>모든 그룹 단위 기능(가입, 하위그룹, 리뷰, 권한)의 <strong>기준 엔티티</strong></li>
</ul>
<p><strong>핵심 구현 전제</strong></p>
<ul>
<li>그룹은 항상 <code>ACTIVE / INACTIVE</code> 상태로만 관리한다.</li>
<li>사용자 대상 조회는 <code>status = 'ACTIVE'</code> 조건을 기본으로 한다.</li>
<li>그룹은 물리 삭제하지 않는다.</li>
<li>그룹은 하위그룹, 그룹 멤버, 가입 인증 코드의 <strong>상위 컨텍스트</strong>다.</li>
</ul>
<p><strong>삭제/비활성 정책</strong></p>
<ul>
<li><code>status = INACTIVE</code> 전환으로 소프트 비활성화</li>
<li>비활성화된 그룹은 사용자 조회/가입/하위그룹 생성 대상에서 제외</li>
<li>그룹이 <code>INACTIVE</code> 되면 모든 하위그룹은 자동으로 <code>INACTIVE</code></li>
</ul>
<p><strong>설계 근거</strong></p>
<ul>
<li>그룹을 기준 엔티티로 유지하여 하위 도메인 확장 시 결합도 최소화</li>
<li>상태 기반 관리로 이력 보존 및 운영 대응 용이</li>
</ul>
<p><strong>인덱스</strong></p>
<ul>
<li><code>PRIMARY KEY (id)</code></li>
<li><code>PARTIAL INDEX (status = 'ACTIVE')</code></li>
<li><code>INDEX (name)</code></li>
<li><code>GIST INDEX (location) WHERE status = 'ACTIVE'</code></li>
<li>전제
<ul>
<li>모든 사용자 대상 조회는 <code>status = 'ACTIVE'</code> 조건을 포함한다.</li>
<li>위치 기반 조회는 활성 그룹만 대상으로 한다.</li>
</ul>
</li>
</ul>
<h3>[3-7-2] <strong>group_member</strong></h3>
<p><strong>역할</strong></p>
<ul>
<li>그룹과 회원 간 <strong>N:M 관계를 해소하는 멤버십 테이블</strong></li>
<li>회원의 그룹 가입/탈퇴 이력 관리</li>
</ul>
<p><strong>핵심 구현 전제</strong></p>
<ul>
<li>동일 회원은 동일 그룹에 중복 가입할 수 없다.</li>
<li>탈퇴는 <code>deleted_at</code> 기반 소프트 삭제로 처리한다.</li>
<li>재가입 시 기존 레코드를 재사용한다.</li>
</ul>
<p><strong>삭제 정책</strong></p>
<ul>
<li>물리 삭제 지양</li>
<li>그룹 소프트 삭제 시 함께 소프트 삭제</li>
<li>이력 분석 목적의 데이터는 유지한다.</li>
</ul>
<p><strong>설계 근거</strong></p>
<ul>
<li>그룹 단위 권한, 역할 확장을 고려한 독립 멤버십 구조</li>
</ul>
<p><strong>인덱스</strong></p>
<ul>
<li><code>UNIQUE INDEX (group_id, member_id)</code></li>
<li><code>PARTIAL INDEX (group_id) WHERE deleted_at IS NULL</code></li>
<li><code>PARTIAL INDEX (member_id) WHERE deleted_at IS NULL</code></li>
<li>전제
<ul>
<li>멤버 목록 조회 및 소속 그룹 조회 모두 소프트 삭제 제외 조건을 기본으로 한다.</li>
</ul>
</li>
</ul>
<h3>[3-7-3] <strong>group_auth_code</strong></h3>
<p><strong>역할</strong></p>
<ul>
<li>그룹 가입을 위한 인증 코드 관리</li>
</ul>
<p><strong>핵심 구현 전제</strong></p>
<ul>
<li>인증 코드는 만료 시 자동 무효화된다.</li>
<li>그룹당 여러 인증 코드 발급이 가능하다.</li>
<li>인증 코드는 가입 검증 용도로만 사용된다.</li>
</ul>
<p><strong>삭제 정책</strong></p>
<ul>
<li>만료 데이터는 배치 작업으로 정리 가능</li>
</ul>
<p><strong>설계 근거</strong></p>
<ul>
<li>공식/비공식 그룹 가입 방식 확장 대응</li>
<li>비밀번호·이메일 인증과의 역할 분리</li>
</ul>
<p><strong>인덱스</strong></p>
<ul>
<li><code>UNIQUE INDEX (code)</code></li>
<li><code>INDEX (group_id, created_at DESC)</code></li>
<li><code>INDEX (expires_at)</code></li>
<li>전제
<ul>
<li>최신 코드 조회 및 만료 코드 정리가 주요 조회 패턴이다.</li>
</ul>
</li>
</ul>
<h3>[3-7-4] <strong>subgroup</strong></h3>
<p><strong>역할</strong></p>
<ul>
<li>그룹 내부 활동 단위인 <strong>하위그룹 관리 테이블</strong></li>
</ul>
<p><strong>핵심 구현 전제</strong></p>
<ul>
<li>하위그룹은 반드시 하나의 그룹에 종속된다.</li>
<li>하위그룹은 단독으로 존재할 수 없다.</li>
<li>상태는 <code>ACTIVE / INACTIVE</code> 로만 관리한다.</li>
</ul>
<p><strong>삭제/비활성 정책</strong></p>
<ul>
<li>물리 삭제 없음</li>
<li>상위 그룹이 <code>INACTIVE</code> 되면 자동으로 <code>INACTIVE</code></li>
</ul>
<p><strong>설계 근거</strong></p>
<ul>
<li>그룹 내부 커뮤니티/활동 단위 확장에 유연</li>
<li>그룹 컨텍스트를 벗어나지 않도록 강한 종속 관계 유지</li>
</ul>
<p><strong>인덱스</strong></p>
<ul>
<li><code>PARTIAL INDEX (group_id, created_at DESC) WHERE status = 'ACTIVE'</code></li>
<li><code>PARTIAL INDEX (name, created_at DESC) WHERE status = 'ACTIVE'</code></li>
<li><strong>전제</strong>
<ul>
<li>사용자 노출 대상은 항상 활성 하위그룹만 포함한다.</li>
</ul>
</li>
</ul>
<h3>[3-7-5] <strong>subgroup_member</strong></h3>
<p><strong>역할</strong></p>
<ul>
<li>하위그룹과 회원 간의 참여 관계 관리</li>
</ul>
<p><strong>핵심 구현 전제</strong></p>
<ul>
<li>하위그룹 참여는 그룹 멤버에게만 허용된다.</li>
<li>중복 참여는 허용하지 않는다.</li>
<li>탈퇴는 소프트 삭제로 처리한다.</li>
</ul>
<p><strong>삭제 정책</strong></p>
<ul>
<li>물리 삭제 지양</li>
<li>그룹/하위그룹 비활성화 시 소프트 삭제</li>
</ul>
<p><strong>설계 근거</strong></p>
<ul>
<li>하위그룹 단위 권한·활동 확장 고려</li>
<li>참여 이력 보존을 통한 운영·분석 대응</li>
</ul>
<p><strong>인덱스</strong></p>
<ul>
<li><code>UNIQUE INDEX (subgroup_id, member_id)</code></li>
<li><code>PARTIAL INDEX (subgroup_id) WHERE deleted_at IS NULL</code></li>
<li><code>PARTIAL INDEX (member_id) WHERE deleted_at IS NULL</code></li>
<li><strong>전제</strong>
<ul>
<li>참여 여부 및 참여 목록 조회 시 소프트 삭제 제외가 기본이다.</li>
</ul>
</li>
</ul>
<hr>
<h2>[3-9] API 명세 (API Specifications)</h2>
<ul>
<li>그룹 관련 API 목록</li>
<li>하위그룹 관련 API 목록</li>
<li>요청/응답 스키마</li>
<li>트랜잭션 범위</li>
<li>멱등성/동시성</li>
</ul>
<hr>
<h2>[3-10] 도메인 에러 코드 정의</h2>
<ul>
<li>그룹 관련 에러 코드</li>
<li>하위그룹 관련 에러 코드</li>
<li>권한/상태 에러 코드</li>
</ul>
<hr>
<h2>[3-11] 기술 스택 (Technology Stack)</h2>
<ul>
<li>Backend</li>
<li>Database</li>
<li>Cache</li>
<li>Async/Queue</li>
<li>External Dependency</li>
</ul>
<hr>
<h1>[4] 이외 고려사항 (Other Considerations)</h1>
<h2>[4-1] 고려사항 체크리스트</h2>
<ul>
<li>정합성</li>
<li>권한 충돌</li>
<li>성능</li>
<li>확장성</li>
<li>운영/관측성</li>
</ul>
<hr>
<h2>[4-2] 리스크 및 대응 (Risks &amp; Mitigations)</h2>
<ul>
<li>그룹–하위그룹 권한 충돌</li>
<li>대규모 그룹 확장 리스크</li>
<li>데이터 정합성 리스크</li>
</ul>
<hr>
<h1>[5] 테스트 (Testing)</h1>
<ul>
<li>정상 시나리오</li>
<li>권한 실패 시나리오</li>
<li>상태 전이 테스트</li>
<li>동시성 테스트</li>
</ul>
<hr>
<h1>[6] 함께 논의할 사항 (Open Questions)</h1>
<ul>
<li>그룹/하위그룹 멤버십 분리 여부</li>
<li>권한 위임 정책</li>
<li>삭제 범위 정책</li>
</ul>
<hr>
<h1>[7] 용어 정의 (Glossary)</h1>
<ul>
<li>Group</li>
<li>Subgroup</li>
<li>Membership</li>
<li>Role</li>
<li>Status</li>
</ul>
<hr>
<h1>[8] 변경 이력 (Change Log)</h1>

버전 | 일자 | 작성자 | 변경 내역 | 비고
-- | -- | -- | -- | --
v1.0 | 2026.01.17 | sei | 최초 작성 | -


<!-- notionvc: ff51ed43-712b-4029-b0ae-bae2146c0e64 -->