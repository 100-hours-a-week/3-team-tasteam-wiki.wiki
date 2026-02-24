# Phase 1 런북: PostgreSQL → RDS 무중단 마이그레이션 리허설

> **목적**: 같은 계정, 같은 인스턴스에서 self-hosted PostgreSQL 17 → RDS PostgreSQL로 Logical Replication 기반 무중단 마이그레이션을 연습한다.
>
> **현재 환경**: 단일 EC2(c7i.large) / PostgreSQL 17 self-hosted / Spring Boot Blue-Green(8080/8081) / Caddy reverse proxy(443)
>
> **예상 소요 시간**: 2~4시간 (데이터 양에 따라 다름)
>
> **위험도**: 리허설이므로 낮음. 단, `wal_level` 변경 시 PostgreSQL 재시작 필요 (수 초 다운타임)

---

## 전체 흐름 요약

```
[사전 준비 + 시드 데이터 + 부하 시작] → [RDS 생성] → [Publisher 설정] → [스키마 복제]
    → [Subscription 생성] → [동기화 확인] → [시퀀스 동기화]
    → [Spring Boot 전환] → [검증 (시드 300건 + 부하 데이터)] → [부하 중단] → [정리]
```

---

## Step 0. 사전 준비

### 0-1. 현재 상태 백업

마이그레이션 리허설이지만, 실수 방지를 위해 백업부터 해둔다.

```bash
# 전체 DB 덤프 (데이터 + 스키마)
sudo -u postgres pg_dump -d {YOUR_DB_NAME} -F c -f /tmp/backup_before_migration.dump
```

```bash
# 덤프 파일 크기 확인 — 데이터 규모를 미리 파악
ls -lh /tmp/backup_before_migration.dump
```

### 0-2. 현재 DB 상태 점검

```sql
-- psql 접속
sudo -u postgres psql -d {YOUR_DB_NAME}
```

```sql
-- 현재 wal_level 확인 (아마 'replica'일 것)
SHOW wal_level;
```

```sql
-- 테이블 목록 확인 (어떤 테이블이 복제 대상인지)
\dt
```

```sql
-- 시퀀스 목록 확인 (나중에 수동 동기화 필요)
SELECT sequencename FROM pg_sequences WHERE schemaname = 'public';
```

```sql
-- Large Object 사용 여부 확인 (0이면 신경 안 써도 됨)
SELECT count(*) FROM pg_largeobject_metadata;
```

```sql
-- 트리거 존재 여부 확인
SELECT tgname, tgrelid::regclass, tgenabled
FROM pg_trigger
WHERE tgisinternal = false;
```

### 0-3. Primary Key 없는 테이블 확인

> **Logical Replication은 PRIMARY KEY(또는 REPLICA IDENTITY)가 있어야 UPDATE/DELETE를 복제할 수 있다.**
> PK 없는 테이블이 있으면 복제 중 에러가 발생하므로 반드시 사전에 확인한다.

```sql
-- PK가 없는 테이블 조회
SELECT c.relname AS table_name
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = 'r' AND n.nspname = 'public'
AND c.oid NOT IN (SELECT indrelid FROM pg_index WHERE indisprimary);
```

> **PK 없는 테이블이 있으면:**
> - INSERT만 하는 테이블이면 괜찮다 (INSERT는 PK 없어도 복제됨)
> - UPDATE/DELETE가 일어나는 테이블이면 PK를 추가하거나 REPLICA IDENTITY FULL을 설정해야 한다:
> ```sql
> ALTER TABLE {TABLE_NAME} REPLICA IDENTITY FULL;
> ```

### 0-4. 디스크 용량 확인

> **현재 루트 볼륨 30GB 중 20GB(68%) 사용 중이다.**
> Logical Replication 활성화 시 WAL 파일이 추가로 쌓인다. 잔여 공간이 부족하면 PostgreSQL이 멈출 수 있다.

```bash
# 현재 디스크 사용량 확인
df -h /
```

```bash
# PostgreSQL WAL 디렉토리 크기 확인
sudo du -sh /var/lib/postgresql/17/main/pg_wal/
```

> **잔여 용량이 5GB 미만이면 마이그레이션 전에 디스크 정리 또는 EBS 볼륨 확장을 먼저 진행한다.**
> 마이그레이션 진행 중에도 주기적으로 디스크 사용량을 모니터링할 것:
> ```bash
> # 별도 터미널에서 10초마다 디스크 사용량 확인
> watch -n 10 'df -h / && sudo du -sh /var/lib/postgresql/17/main/pg_wal/'
> ```

> **체크포인트**
> - [ ] 백업 파일 생성 완료
> - [ ] wal_level 현재 값 확인: ___________
> - [ ] 테이블 목록 확인
> - [ ] 시퀀스 목록 메모
> - [ ] Large Object 개수: ___________
> - [ ] 트리거 목록 메모 (없으면 PASS)
> - [ ] PK 없는 테이블 확인: ___________ (없으면 PASS)
> - [ ] 디스크 잔여 용량: ___________GB (5GB 이상이어야 함)

### 0-5. 검증용 시드 데이터 삽입

마이그레이션 후 데이터 누락 여부를 정확히 확인하기 위해, **번호가 매겨진 리뷰 300건**을 미리 삽입한다.
전환 후 RDS에서 1~300번이 모두 존재하는지 확인하면 누락을 즉시 발견할 수 있다.

```sql
-- EC2 PostgreSQL에서 실행
sudo -u postgres psql -d {YOUR_DB_NAME}
```

> **ID 충돌 방지**: 모든 테스트 데이터는 `900001`번대 ID를 사용한다.
> 실제 서비스 데이터(IDENTITY 시퀀스 + Hibernate alloc 시퀀스)가 이 범위까지 도달할 가능성은 거의 없다.

**1단계: 테스트용 회원 생성**

```sql
-- member (id: IDENTITY, role: USER/ADMIN, status: ACTIVE/BLOCKED/WITHDRAWN)
INSERT INTO member (id, created_at, updated_at, nickname, role, status, email)
VALUES (900001, now(), now(), 'migration-test-user', 'USER', 'ACTIVE', 'migration-test@test.com');
```

**2단계: 테스트용 그룹 생성**

```sql
-- group (id: group_seq, join_type: EMAIL/PASSWORD, status: ACTIVE/INACTIVE, type: OFFICIAL/UNOFFICIAL)
INSERT INTO "group" (id, created_at, updated_at, join_type, status, type, name, address)
VALUES (900001, now(), now(), 'PASSWORD', 'ACTIVE', 'UNOFFICIAL', 'migration-test-group', '서울시 강남구 테헤란로 1');
```

**3단계: 그룹 가입 처리**

```sql
-- group_member (id: group_member_seq)
INSERT INTO group_member (id, created_at, deleted_at, group_id, member_id)
VALUES (900002, now(), NULL, 900001, 1001);
```

**4단계: 테스트용 음식점 생성**

```sql
-- restaurant (id: IDENTITY)
INSERT INTO restaurant (id, created_at, updated_at, deleted_at, name, full_address)
VALUES (900001, now(), now(), NULL, 'migration-test-restaurant', '서울시 강남구 테헤란로 1');
```

**5단계: 검증용 리뷰 300건 삽입**

```sql
-- review (id: IDENTITY, group_id → group, member_id → member, restaurant_id → restaurant)
INSERT INTO review (
  is_recommended,
  created_at,
  updated_at,
  deleted_at,
  group_id,
  member_id,
  restaurant_id,
  subgroup_id,
  content
)
SELECT
  true,
  now(),
  now(),
  NULL,
  900001,
  1001,
  900001,
  NULL,
  'migration-seed-' || gs.n
FROM generate_series(1, 300) AS gs(n);
```

**6단계: 삽입 확인**

```sql
-- 선행 데이터 확인
SELECT 'member' AS tbl, count(*) FROM member WHERE id = 900001
UNION ALL
SELECT 'group', count(*) FROM "group" WHERE id = 900001
UNION ALL
SELECT 'group_member', count(*) FROM group_member WHERE id = 900001
UNION ALL
SELECT 'restaurant', count(*) FROM restaurant WHERE id = 900001;
-- 모두 1이 나와야 함

-- 리뷰 300건 확인
SELECT count(*) FROM review WHERE content LIKE 'migration-seed-%';
-- 300이 나와야 함

-- 샘플 확인
SELECT id, content, created_at FROM review
WHERE content LIKE 'migration-seed-%'
ORDER BY id LIMIT 5;
```

> **마이그레이션 완료 후 RDS에서 검증:**
> ```sql
> -- RDS에서 실행
> SELECT count(*) FROM review WHERE content LIKE 'migration-seed-%';
> -- 300이 나와야 함
>
> -- 누락된 번호가 있는지 확인
> SELECT gs AS missing_number
> FROM generate_series(1, 300) gs
> WHERE NOT EXISTS (
>   SELECT 1 FROM review WHERE content = 'migration-seed-' || gs
> );
> -- 결과가 없으면 누락 없음
> ```

### 0-6. 부하 테스트 스크립트 준비

마이그레이션 중에도 서비스가 정상 동작하는지 확인하기 위해, **검색 70% + 리뷰 작성 30%** 비율로 지속적인 부하를 넣는다.

**스크립트 위치**: `v2/migration-load-test.js`

**실행 전 수정 필요 항목:**

| 변수 | 설명 | 수정 필요 |
|------|------|-----------|
| `ACCESS_TOKEN` | 만료 안 된 JWT 토큰 | 매 실행 시 갱신 |
| `RESTAURANT_IDS` | 존재하는 음식점 ID 목록 | 본인 DB 확인 후 수정 |
| `GROUP_ID` | 존재하는 그룹 ID | 본인 DB 확인 후 수정 |
| `SUBGROUP_ID` | 존재하는 서브그룹 ID | 본인 DB 확인 후 수정 |
| `KEYWORD_IDS` | 존재하는 키워드 ID 목록 | 본인 DB 확인 후 수정 |

**실행 방법:**

```bash
# 별도 터미널에서 실행 — 마이그레이션 전체 과정 동안 켜둔다
K6_WEB_DASHBOARD=true K6_WEB_DASHBOARD_EXPORT=k6-report-migration-1차.html k6 run migration-load-test.js
```

> **⚠️ 부하 테스트 주의사항:**
>
> 1. **토큰 만료**: ACCESS_TOKEN은 보통 30분~1시간이면 만료된다. 마이그레이션이 길어지면 중간에 갱신 필요.
>    토큰이 만료되면 401 에러가 급증하므로, k6 출력에서 `status 200` 비율이 갑자기 떨어지면 토큰 만료를 의심할 것.
>
> 2. **리뷰 작성 시 데이터 방향**: Logical Replication은 **EC2(Publisher) → RDS(Subscriber)** 단방향이다.
>    - 전환 **전**: 리뷰가 EC2 PostgreSQL에 쓰이고, RDS로 복제됨 ✅
>    - 전환 **후**: 리뷰가 RDS에 직접 쓰임. EC2에는 없음 (정상)
>    - **전환 순간**: Blue-Green 전환이므로 요청 유실은 없지만, Caddy 리로드 순간(수 ms) 동안은 연결이 끊길 수 있음
>
> 3. **EC2 리소스 부담**: c7i.large(2vCPU/4GB)에서 PostgreSQL + Spring Boot + k6 부하가 동시에 걸린다.
>    k6는 **로컬(본인 PC)에서 실행**하는 것을 권장한다. EC2에서 돌리면 CPU 경쟁이 발생하여 마이그레이션이 느려질 수 있다.
>
> 4. **부하 수준 조절**: 현재 기본 설정은 30 VU이다. EC2가 버벅이면 `options.stages`에서 target을 10~15로 줄여라.
>
> 5. **리뷰 데이터 식별**: 부하 테스트로 생성된 리뷰는 content가 `migration-test-{VU}-{ITER}-{timestamp}` 형식이다.
>    리허설 완료 후 정리할 때 아래 쿼리로 일괄 삭제 가능:
>    ```sql
>    DELETE FROM review WHERE content LIKE 'migration-test-%';
>    DELETE FROM review WHERE content LIKE 'migration-seed-%';
>    ```

> **체크포인트**
> - [ ] 검증용 시드 리뷰 300건 삽입 완료
> - [ ] migration-load-test.js 변수 수정 완료 (토큰, ID 등)
> - [ ] k6 스크립트 로컬 실행 테스트 (짧게 돌려서 2xx 나오는지 확인)

---

## Step 1. RDS 인스턴스 생성

### 1-1. AWS 콘솔에서 RDS 생성

AWS Console → RDS → Create database 순서로 진행한다.

| 항목 | 설정값 | 비고 |
|------|--------|------|
| Engine | PostgreSQL 17 | 현재 버전과 동일하게 |
| Template | Free tier 또는 Dev/Test | 리허설이므로 비용 절약 |
| DB instance class | db.t3.micro 또는 db.t4g.micro | 리허설용 최소 스펙 |
| Storage | 20GB gp3 | 리허설 충분 |
| DB instance identifier | `mydb-migration-rehearsal` | 알아보기 쉬운 이름 |
| Master username | `postgres` | 또는 원하는 이름 |
| Master password | 안전한 비밀번호 | 메모해둘 것 |
| VPC | 현재 EC2와 같은 VPC | 중요! 다르면 연결 안 됨 |
| Public access | No | 같은 VPC 내 통신이므로 불필요 |
| DB name | `{YOUR_DB_NAME}` | 현재 DB 이름과 동일하게 |

### 1-2. 파라미터 그룹 설정 (Logical Replication 활성화)

RDS는 `postgresql.conf`를 직접 수정할 수 없다. 파라미터 그룹으로 설정한다.

1. AWS Console → RDS → Parameter groups → Create parameter group
2. 설정:
   - Group family: `postgres17`
   - Group name: `pg17-logical-replication`
   - Description: `Enable logical replication for migration`
3. 생성 후 파라미터 편집:

| 파라미터 | 값 | 비고 |
|---------|---|------|
| `rds.logical_replication` | `1` | RDS 전용 파라미터. 이걸 켜면 wal_level이 logical로 설정됨 |

4. 생성한 RDS 인스턴스에 이 파라미터 그룹을 적용
   - RDS 인스턴스 선택 → 구성(Modify) → DB parameter group 변경
5. **RDS 재부팅** (파라미터 적용을 위해 필수)

### 1-3. RDS에 appuser role 생성 및 Extension 설정

현재 EC2 PostgreSQL은 `appuser` role로 테이블을 소유/접근한다. RDS에도 동일한 role이 필요하다.

```sql
-- RDS에 접속 (master user로)
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- appuser role 생성 (EC2의 Spring Boot가 사용하는 DB 유저)
CREATE ROLE appuser WITH LOGIN PASSWORD '{APPUSER_PASSWORD}';
GRANT ALL ON DATABASE {YOUR_DB_NAME} TO appuser;
```

**Extension 사전 설치 (스키마 적용 전에 반드시 해야 함):**

현재 DB는 `pg_trgm`과 `postgis` extension을 사용한다. RDS에서 스키마를 적용하기 전에 먼저 설치해야 한다.

```sql
-- RDS에서 실행 (master user로)
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS postgis;
```

> **PostGIS가 설치 안 되면:**
> RDS 인스턴스의 엔진 버전이 PostGIS를 지원하는지 확인한다.
> PostgreSQL 17에서는 기본적으로 지원하지만, 특정 마이너 버전에서 누락될 수 있다.
> ```sql
> -- 사용 가능한 extension 확인
> SELECT * FROM pg_available_extensions WHERE name IN ('postgis', 'pg_trgm');
> ```

### 1-4. Security Group 설정

RDS의 Security Group에서 EC2로부터의 인바운드를 허용해야 한다.

| Type | Port | Source | 비고 |
|------|------|--------|------|
| PostgreSQL | 5432 | EC2의 Security Group ID 또는 Private IP | EC2 → RDS 연결 허용 |

### 1-5. RDS 연결 테스트

```bash
# EC2에서 RDS로 접속 테스트
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

> `{RDS_ENDPOINT}`는 AWS 콘솔의 RDS 인스턴스 상세에서 확인한다.
> 예: `mydb-migration-rehearsal.xxxxxxxxxxxx.ap-northeast-2.rds.amazonaws.com`

```sql
-- 접속 후 logical replication 활성화 확인
SHOW wal_level;
-- 'logical'이 나와야 함
```

> **체크포인트**
> - [ ] RDS 인스턴스 생성 완료
> - [ ] 파라미터 그룹 적용 및 재부팅 완료
> - [ ] `appuser` role 생성 완료
> - [ ] `pg_trgm`, `postgis` extension 설치 완료
> - [ ] Security Group 인바운드 규칙 추가
> - [ ] EC2에서 RDS 접속 성공
> - [ ] RDS의 wal_level = logical 확인
> - [ ] RDS Endpoint 메모: ___________

---

## Step 2. Publisher 설정 (기존 EC2 PostgreSQL)

### 2-1. wal_level 변경

```bash
# 현재 wal_level 확인
sudo -u postgres psql -c "SHOW wal_level;"
```

`replica`로 되어있으면 `logical`로 변경해야 한다. **이 작업은 PostgreSQL 재시작이 필요하다.**

```bash
# postgresql.conf 위치 확인
sudo -u postgres psql -c "SHOW config_file;"
# 보통: /etc/postgresql/17/main/postgresql.conf
```

```bash
# postgresql.conf 수정
sudo vi /etc/postgresql/17/main/postgresql.conf
```

아래 항목을 찾아서 수정한다:

```ini
# 변경 전 (아마 주석 처리 되어있거나 replica로 되어있을 것)
#wal_level = replica

# 변경 후
wal_level = logical
max_replication_slots = 4
max_wal_senders = 4
```

**`listen_addresses`도 같이 변경한다** (Step 4에서 RDS가 EC2 PostgreSQL로 연결해야 하므로):

```ini
# 변경 전
listen_addresses = 'localhost'

# 변경 후 (모든 인터페이스에서 수신. 보안은 pg_hba.conf와 Security Group에서 제어)
listen_addresses = '*'
```

> **두 설정 모두 PostgreSQL 재시작이 필요하다. 여기서 한 번에 바꿔서 재시작을 1회로 줄인다.**

### 2-2. PostgreSQL 재시작

> **⚠️ 이 순간 수 초간 DB 연결이 끊긴다.**
> Spring Boot의 HikariCP가 재연결을 처리하므로 서비스 다운은 아니지만, 재시작 중 들어오는 요청은 일시적으로 에러가 날 수 있다.
> 리허설이니 편하게 진행하되, 실전에서는 트래픽이 가장 적은 시간에 한다.

```bash
# TODO: 이때 부하 넣어서 몇명이나 떨어져 나가는지 확인해보기
sudo systemctl restart postgresql
```

```bash
# 재시작 확인
sudo systemctl status postgresql
```

```sql
-- wal_level 변경 확인
sudo -u postgres psql -c "SHOW wal_level;"
-- 'logical'이 나와야 함
```

```bash
# listen_addresses 변경 확인
sudo -u postgres psql -c "SHOW listen_addresses;"
# '*'이 나와야 함
```

### 2-3. Replication용 유저 생성 (선택)

기존 postgres 유저를 써도 되지만, 보안상 별도 유저를 만드는 것이 좋다.

```sql
sudo -u postgres psql
```

```sql
-- replication 권한을 가진 유저 생성
CREATE ROLE replication_user WITH REPLICATION LOGIN PASSWORD 'your_secure_password';

-- 해당 DB의 테이블 읽기 권한 부여
GRANT USAGE ON SCHEMA public TO replication_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO replication_user;
```

### 2-4. pg_hba.conf 수정

RDS에서 EC2 PostgreSQL로 들어오는 replication 연결을 허용해야 한다.

```bash
# pg_hba.conf 위치 확인
sudo -u postgres psql -c "SHOW hba_file;"
# 보통: /etc/postgresql/17/main/pg_hba.conf
```

```bash
sudo vi /etc/postgresql/17/main/pg_hba.conf
```

파일 맨 아래에 추가:

```
# Logical replication for migration
# {RDS_SUBNET_CIDR}는 RDS가 있는 서브넷의 CIDR 블록 (예: 10.0.0.0/16 또는 VPC CIDR)
host    {YOUR_DB_NAME}    replication_user    {RDS_SUBNET_CIDR}    md5
host    replication       replication_user    {RDS_SUBNET_CIDR}    md5

host    tasteam    replication_user    10.1.0.0/16    md5
host    replication       replication_user    10.1.0.0/16    md5
```

> **RDS의 Private IP를 모를 때:**
> RDS는 DNS endpoint를 사용하고 IP가 바뀔 수 있으므로, VPC의 CIDR 블록 전체를 허용하는 것이 안전하다.
> VPC CIDR 확인: AWS Console → VPC → Your VPCs에서 확인 (예: `172.31.0.0/16`)

```bash
# 설정 리로드 (재시작 불필요)
sudo -u postgres psql -c "SELECT pg_reload_conf();"

## 예상 결과값 :t -> true
##
## sudo -u postgres psql -c "SELECT pg_reload_conf();"
##  pg_reload_conf 
## ----------------
##  t
## (1 row)
```

### 2-5. Publication 생성

```sql
sudo -u postgres psql -d {YOUR_DB_NAME}

# sudo -u postgres psql -d tasteam
```

```sql
-- 모든 테이블을 대상으로 Publication 생성
-- (Flyway 메타데이터 테이블은 제외 — RDS에서 Flyway 재실행 시 충돌 방지)
CREATE PUBLICATION migration_pub FOR ALL TABLES;
```

> **Flyway(`flyway_schema_history`) 테이블 주의:**
> `FOR ALL TABLES`는 flyway_schema_history도 포함한다. 실전에서 Flyway가 RDS에서 실행되면
> 이미 복제된 데이터와 충돌할 수 있다. 두 가지 방법 중 택일:
>
> **방법 A**: 그대로 `FOR ALL TABLES`로 복제 후, RDS 전환 완료 뒤에는 Flyway가 정상 동작함 (이미 history가 있으므로 중복 실행 안 됨)
>
> **방법 B**: 특정 테이블만 지정하여 flyway_schema_history를 제외하고, 스키마 덤프로만 옮김
> ```sql
> -- 방법 B 예시: flyway 제외하고 명시적으로 테이블 나열
> CREATE PUBLICATION migration_pub FOR TABLE table1, table2, table3;
> ```
>
> **리허설에서는 방법 A로 진행한다.** 실전에서는 팀과 논의 후 결정할 것.

```sql
```

```sql
-- Publication 확인
SELECT * FROM pg_publication;
```

```sql
-- 어떤 테이블이 포함되었는지 확인
SELECT * FROM pg_publication_tables WHERE pubname = 'migration_pub';
```

> **체크포인트**
> - [ ] wal_level = logical 변경 완료
> - [ ] listen_addresses = '*' 변경 완료
> - [ ] PostgreSQL 재시작 완료 (1회로 통합)
> - [ ] replication_user 생성 완료
> - [ ] pg_hba.conf 수정 및 리로드 완료
> - [ ] Publication 생성 완료
> - [ ] Publication에 모든 테이블 포함 확인
> - [ ] flyway_schema_history 포함 여부 확인 및 방침 결정

---

## Step 3. 스키마 복제

Logical Replication은 **데이터만 복제**한다. 스키마(테이블 구조, 인덱스, 제약조건 등)는 별도로 옮겨야 한다.

### 3-1. 스키마 덤프

```bash
# 스키마만 덤프 (데이터 없이)
# --no-owner: EC2의 role/ownership 정보 제외 (RDS에 해당 role이 없어서 에러남)
# --no-privileges: GRANT/REVOKE 문 제외 (RDS에서 권한 체계가 다름)
sudo -u postgres pg_dump -d {YOUR_DB_NAME} --schema-only --no-owner --no-privileges -f /tmp/schema.sql

sudo -u postgres pg_dump -d tasteam --schema-only --no-owner --no-privileges -f /tmp/schema.sql
```

```bash
# 덤프 내용 간단히 확인 (테이블, 인덱스 등이 들어있는지)
head -100 /tmp/schema.sql
```

**덤프 파일 후처리 (필수):**

`pg_dump`가 `\restrict` / `\unrestrict` psql 메타 커맨드를 삽입하는 경우가 있다. 이 라인이 있으면 RDS 적용 시 에러가 난다.

```bash
# \restrict / \unrestrict 라인 제거
sed -i '/^\\restrict/d; /^\\unrestrict/d' /tmp/schema.sql
```

```bash
# 제거 확인
grep -n 'restrict' /tmp/schema.sql
# 출력이 없으면 OK
```

### 3-2. RDS에 스키마 적용

```bash
# RDS에 스키마 적용
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME} -f /tmp/schema.sql
```

> **에러가 날 수 있는 부분들:**
> - `CREATE EXTENSION` 관련: Step 1-3에서 이미 설치했으면 `already exists` 경고만 나옴. 무시해도 됨.
> - `ALTER SCHEMA public OWNER TO appuser`: RDS에서는 public 스키마 owner 변경이 제한될 수 있음. 무시해도 됨.
>
> 에러가 나면 내용을 메모해두고 넘어가자. 나중에 보충할 것.

### 3-3. appuser에 테이블/시퀀스 권한 부여

`--no-owner`로 덤프했기 때문에 테이블이 `postgres`(master user) 소유로 생성된다.
Spring Boot가 `appuser`로 접속하므로 권한을 부여해야 한다.

```sql
-- RDS에서 실행 (master user로)
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- appuser에 모든 테이블/시퀀스 권한 부여
GRANT USAGE ON SCHEMA public TO appuser;
GRANT ALL ON ALL TABLES IN SCHEMA public TO appuser;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO appuser;

-- 향후 생성되는 객체에도 자동 권한 부여 (Flyway 마이그레이션 대비)
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO appuser;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO appuser;
```

### 3-4. 스키마 적용 확인

```sql
-- RDS에 접속
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- 테이블 목록 확인 (원본과 동일해야 함)
\dt
```

```sql
-- 인덱스 확인
\di
```

```sql
-- 테이블 개수 비교 (원본과 동일해야 함)
SELECT count(*) FROM information_schema.tables
WHERE table_schema = 'public' AND table_type = 'BASE TABLE';
```

> **체크포인트**
> - [ ] 스키마 덤프 파일 생성
> - [ ] `\restrict`/`\unrestrict` 라인 제거 완료
> - [ ] RDS에 스키마 적용 완료
> - [ ] appuser 권한 부여 완료
> - [ ] 에러 발생 시 내용 메모: ___________
> - [ ] 테이블 개수 일치 확인 (원본: ___ / RDS: ___)

---

## Step 4. Subscription 생성 (RDS → EC2 구독)

> **중요한 방향 확인:**
> - Publisher (데이터를 보내는 쪽) = EC2의 self-hosted PostgreSQL
> - Subscriber (데이터를 받는 쪽) = RDS
>
> RDS에서 EC2를 향해 "너 데이터 줘"라고 구독(Subscribe)을 건다.

### 4-1. EC2 Security Group에 5432 인바운드 추가

> `listen_addresses = '*'`는 Step 2-1에서 이미 변경 완료했다.
> 여기서는 **EC2 Security Group**만 확인하면 된다.

EC2의 Security Group에서 RDS로부터의 인바운드 5432를 허용해야 한다.
현재 보안 그룹에 22, 80, 443만 열려있으므로, 5432를 추가한다.

| Type | Port | Source | 비고 |
|------|------|--------|------|
| Custom TCP | 5432 | RDS의 Security Group ID | RDS → EC2 연결 허용 |

> 또는 같은 VPC 내이므로 VPC CIDR(예: `172.31.0.0/16`)을 Source로 지정해도 됨.

```bash
# listen_addresses가 '*'로 되어있는지 재확인
sudo -u postgres psql -c "SHOW listen_addresses;"
```

### 4-2. Subscription 생성

```sql
-- RDS에 접속
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- Subscription 생성
-- {EC2_PRIVATE_IP}는 EC2의 Private IP (Public IP 아님!)
CREATE SUBSCRIPTION migration_sub
  CONNECTION 'host={EC2_PRIVATE_IP} port=5432 dbname={YOUR_DB_NAME} user=replication_user password=your_secure_password'
  PUBLICATION migration_pub;
```

> **이 명령 실행 즉시 두 가지가 동시에 시작된다:**
> 1. 기존 데이터 전체 초기 복사 (Initial Sync)
> 2. 초기 복사 중에 발생하는 변경사항도 WAL로 추적

### 4-3. 연결 실패 시 트러블슈팅

Subscription 생성 시 에러가 나면 대부분 네트워크/인증 문제다:

| 에러 메시지 | 원인 | 해결 |
|------------|------|------|
| `could not connect to the publisher` | 네트워크 연결 불가 | EC2 Security Group 5432 확인, listen_addresses 확인 |
| `password authentication failed` | 인증 실패 | replication_user 비밀번호 확인, pg_hba.conf 확인 |
| `permission denied for...` | 권한 부족 | replication_user에 SELECT 권한 부여 확인 |
| `replication slot ... already exists` | 이전 시도의 잔재 | Publisher에서 `SELECT pg_drop_replication_slot('migration_sub');` |

> **체크포인트**
> - [ ] EC2 Security Group에 5432 인바운드 추가
> - [ ] listen_addresses = '*' 재확인
> - [ ] Subscription 생성 성공
> - [ ] 에러 발생 시 내용 메모: ___________

---

## Step 5. 동기화 상태 확인

### 5-1. Publisher(EC2)에서 확인

```sql
sudo -u postgres psql -d {YOUR_DB_NAME}

sudo -u postgres psql -d tasteam
```

```sql
-- Replication Slot 확인 (active = true여야 함)
SELECT slot_name, active, restart_lsn
FROM pg_replication_slots;
```

```sql
-- 복제 상태 확인
SELECT
  application_name,
  state,
  sent_lsn,
  write_lsn,
  flush_lsn,
  replay_lsn
FROM pg_stat_replication;
```

```sql
-- Replication Lag 확인 (핵심 지표!)
SELECT
  slot_name,
  confirmed_flush_lsn,
  pg_current_wal_lsn(),
  pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn) AS lag_bytes
FROM pg_replication_slots;
```

> **lag_bytes 해석:**
> - 0 또는 매우 작은 값 → 동기화 완료, 전환 가능
> - 큰 값이 계속 줄어드는 중 → 초기 동기화 진행 중, 기다리면 됨
> - 큰 값이 줄지 않음 → 문제 발생. 네트워크, 디스크 I/O 확인 필요

### 5-2. Subscriber(RDS)에서 확인

```sql
-- RDS 접속
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- 구독 상태 확인
SELECT subname, subenabled, subconninfo FROM pg_subscription;
```

```sql
-- 테이블별 동기화 상태 확인
SELECT
  srsubid,
  srrelid::regclass AS table_name,
  srsubstate
FROM pg_subscription_rel;
```

> **srsubstate 값의 의미:**
> - `i` = 초기화 중 (initial sync)
> - `d` = 데이터 복사 중
> - `s` = 동기화됨 (synced, 초기 복사 완료)
> - `r` = 정상 복제 중 (ready, 실시간 복제 진행 중) ← **이 상태가 되어야 함**

### 5-3. 데이터 정합성 확인

```sql
-- 원본(EC2)에서 각 테이블 행 수 확인
-- (원본 DB에서 실행)
SELECT schemaname, relname, n_live_tup
FROM pg_stat_user_tables
ORDER BY relname;
```

```sql
-- RDS에서 동일한 쿼리 실행 후 비교
SELECT schemaname, relname, n_live_tup
FROM pg_stat_user_tables
ORDER BY relname;
```

> **n_live_tup은 정확하지 않을 수 있다.** ANALYZE가 안 돌았으면 부정확하므로, 중요한 테이블은 직접 COUNT로 확인:

```sql
-- 중요 테이블 직접 카운트 비교 (양쪽에서 각각 실행)
SELECT 'users' AS tbl, count(*) FROM users
UNION ALL
SELECT 'orders' AS tbl, count(*) FROM orders;
-- 자기 테이블에 맞게 수정할 것
```

> **체크포인트**
> - [ ] Replication Slot active = true 확인
> - [ ] 모든 테이블 srsubstate = 'r' (ready) 확인
> - [ ] lag_bytes ≈ 0 확인
> - [ ] 주요 테이블 행 수 일치 확인

---

## Step 6. 시퀀스 동기화

> **매우 중요!** Logical Replication은 시퀀스 값을 복제하지 않는다.
> 전환 후 INSERT 시 PK 충돌이 나지 않도록, 전환 직전에 시퀀스를 수동으로 맞춰줘야 한다.

### 6-1. 현재 시퀀스 값 확인 (Publisher)

```sql
-- EC2 PostgreSQL에서 실행
sudo -u postgres psql -d {YOUR_DB_NAME}

sudo -u postgres psql -d tasteam
```

```sql
-- 모든 시퀀스의 현재 값 조회
SELECT
  sequencename,
  last_value
FROM pg_sequences
WHERE schemaname = 'public';
```

### 6-2. RDS에 시퀀스 값 적용

> **⚠️ `pg_sequences.last_value`가 아닌 실제 테이블의 `max(id)`를 기준으로 설정해야 한다.**
>
> Hibernate `allocationSize=50` 시퀀스는 nextval 한 번에 50씩 점프하지만,
> 실제 ID는 1씩 채워나간다. 앱 재시작 시 중간 구간이 건너뛰어지므로
> `last_value`와 실제 `max(id)`의 차이가 클 수 있다.
> `last_value + 1000`으로 설정하면 PK 충돌이 발생할 수 있다.

> **⚠️ 주의: RDS의 시퀀스 값은 Logical Replication으로 복제되지 않는다.**
> RDS에서 `SELECT last_value FROM some_seq;`를 하면 초기값(1)이 나온다.

```sql
-- RDS에 접속
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

#### 방법 A: RDS에서 max(id) + 1000 (권장)

> Hibernate `allocationSize=50` 시퀀스에서도 안전하다. 실제 데이터의 최대 ID를 기준으로 하므로 PK 충돌이 발생하지 않는다.
> **COALESCE(max(id), 0)**: 테이블이 비어있으면 0으로 대체하여 setval(seq, 1000)이 된다.

```sql
-- RDS에서 실행
SELECT setval('member_seq', (SELECT COALESCE(max(id), 0) FROM member) + 1000);
SELECT setval('domain_image_seq', (SELECT COALESCE(max(id), 0) FROM domain_image) + 1000);
SELECT setval('image_seq', (SELECT COALESCE(max(id), 0) FROM image) + 1000);
SELECT setval('member_oauth_account_seq', (SELECT COALESCE(max(id), 0) FROM member_oauth_account) + 1000);
SELECT setval('refresh_token_seq', (SELECT COALESCE(max(id), 0) FROM refresh_token) + 1000);
SELECT setval('restaurant_ai_results_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant_ai_results) + 1000);
SELECT setval('run_meta_id_seq', (SELECT COALESCE(max(id), 0) FROM run_meta) + 1000);
SELECT setval('member_favorite_restaurant_id_seq', (SELECT COALESCE(max(id), 0) FROM member_favorite_restaurant) + 1000);
SELECT setval('group_auth_code_seq', (SELECT COALESCE(max(id), 0) FROM group_auth_code) + 1000);
SELECT setval('group_member_seq', (SELECT COALESCE(max(id), 0) FROM group_member) + 1000);
SELECT setval('group_seq', (SELECT COALESCE(max(id), 0) FROM "group") + 1000);
SELECT setval('subgroup_member_seq', (SELECT COALESCE(max(id), 0) FROM subgroup_member) + 1000);
SELECT setval('subgroup_seq', (SELECT COALESCE(max(id), 0) FROM subgroup) + 1000);
SELECT setval('restaurant_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant) + 1000);
SELECT setval('restaurant_address_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant_address) + 1000);
SELECT setval('restaurant_food_category_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant_food_category) + 1000);
SELECT setval('restaurant_image_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant_image) + 1000);
SELECT setval('food_category_id_seq', (SELECT COALESCE(max(id), 0) FROM food_category) + 1000);
SELECT setval('review_id_seq', (SELECT COALESCE(max(id), 0) FROM review) + 1000);
SELECT setval('review_keyword_id_seq', (SELECT COALESCE(max(id), 0) FROM review_keyword) + 1000);
SELECT setval('review_image_id_seq', (SELECT COALESCE(max(id), 0) FROM review_image) + 1000);
SELECT setval('keyword_id_seq', (SELECT COALESCE(max(id), 0) FROM keyword) + 1000);
SELECT setval('member_serach_history_id_seq', (SELECT COALESCE(max(id), 0) FROM member_serach_history) + 1000);
SELECT setval('ai_restaurant_feature_id_seq', (SELECT COALESCE(max(id), 0) FROM ai_restaurant_feature) + 1000);
SELECT setval('ai_restaurant_review_analysis_id_seq', (SELECT COALESCE(max(id), 0) FROM ai_restaurant_review_analysis) + 1000);
SELECT setval('ai_restaurant_recommendation_id_seq', (SELECT COALESCE(max(id), 0) FROM ai_restaurant_recommendation) + 1000);
SELECT setval('menu_category_id_seq', (SELECT COALESCE(max(id), 0) FROM menu_category) + 1000);
SELECT setval('restaurant_schedule_override_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant_schedule_override) + 1000);
SELECT setval('restaurant_weekly_schedule_id_seq', (SELECT COALESCE(max(id), 0) FROM restaurant_weekly_schedule) + 1000);
SELECT setval('menu_id_seq', (SELECT COALESCE(max(id), 0) FROM menu) + 1000);
```

#### 방법 B: EC2(Publisher)에서 시퀀스 last_value + 1000

> EC2의 시퀀스 현재값을 뽑아서 RDS에 적용하는 방식.
> **⚠️ 주의: Hibernate `allocationSize=50` 시퀀스는 `last_value`가 실제 `max(id)`보다 낮을 수 있다. 이 경우 PK 충돌이 발생하므로 방법 A를 우선 사용할 것.**

```bash
# EC2에서 실행 → 출력된 SQL을 복사해서 RDS에서 실행
sudo -u postgres psql -d tasteam -t -A -c "
SELECT format(
  'SELECT setval(''%I'', %s);',
  sequencename,
  last_value + 1000
)
FROM pg_sequences
WHERE schemaname = 'public';
"
```

> `-t -A` 옵션: 헤더/테두리 없이 출력하여 바로 복사-붙여넣기 가능.
> last_value가 NULL인 시퀀스(데이터 없는 테이블)는 빈 값이 출력되므로 해당 줄은 건너뛴다.

**적용 후 검증:**

```sql
-- RDS에서 시퀀스 값 확인
SELECT sequencename, last_value
FROM pg_sequences
WHERE schemaname = 'public';
-- 모든 값이 해당 테이블의 max(id) + 1000 이상이어야 함
```

> **체크포인트**
> - [ ] 모든 시퀀스 목록 확인
> - [ ] RDS에 시퀀스 값 적용 완료 (방법 A 또는 B)
> - [ ] 적용 후 RDS에서 시퀀스 값 재확인

---

## Step 7. Spring Boot 전환 (Blue-Green)

기존 Blue-Green 배포 방식을 그대로 활용한다. 새 인스턴스가 처음부터 RDS를 바라보게 하면 HikariCP 커넥션 풀 문제는 없다.

### 7-1. 전환 전 최종 확인

```sql
-- EC2에서 lag 최종 확인
SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn) AS lag_bytes
FROM pg_replication_slots;
-- 0 또는 매우 작은 값이어야 함
```

### 7-2. application.yml 수정

현재 대기 중인 포트(Blue가 8080이면 Green은 8081)의 설정을 변경한다.

```yaml
# application-prod.yml (또는 해당 환경 설정 파일)
spring:
  datasource:
    url: jdbc:postgresql://{RDS_ENDPOINT}:5432/{YOUR_DB_NAME}
    username: postgres
    password: {RDS_PASSWORD}
```

### 7-3. Green 인스턴스 기동

```bash
# 대기 중인 포트에 새 설정으로 Spring Boot 기동
# (기존 배포 스크립트 활용. RDS를 바라보는 설정이 적용된 JAR)
java -jar app.jar --spring.profiles.active=prod --server.port=8081
```

```bash
# Health Check
curl http://localhost:8081/actuator/health
# {"status":"UP"}이 나와야 함
```

> **DB 연결 확인:**
> Health Check가 UP이면 HikariCP가 RDS에 정상 연결된 것이다.
> 만약 DOWN이면 RDS endpoint, 비밀번호, Security Group을 다시 확인한다.

### 7-4. 간단한 기능 테스트

Green 인스턴스에 직접 요청을 보내서 읽기/쓰기가 되는지 확인한다.

```bash
# 읽기 테스트 (API에 맞게 수정)
curl http://localhost:8081/api/health-or-any-read-endpoint
```

```bash
# 쓰기 테스트가 가능하면 (테스트 데이터 INSERT가 되는지)
# Green 인스턴스는 아직 트래픽을 받지 않으므로 안전하게 테스트 가능
```

> **⚠️ 주의:** 이 시점에서 Green(8081)이 RDS에 데이터를 쓰면, 그 데이터는 EC2 PostgreSQL(Publisher)에는 없다.
> 아직 트래픽 전환 전이므로, 쓰기 테스트는 나중에 지워도 되는 데이터로만 한다.

### 7-5. Caddy 트래픽 전환

```bash
# Caddy 설정에서 upstream을 8081로 변경
# (기존 Blue-Green 전환 방식 그대로)
```

> Caddy 설정 예시 (실제 Caddyfile 구조에 맞게 수정):

```
# 변경 전
reverse_proxy localhost:8080

# 변경 후
reverse_proxy localhost:8081
```

```bash
# Caddy 설정 리로드
sudo systemctl reload caddy
# 또는
caddy reload --config /path/to/Caddyfile
```

### 7-6. 전환 직후 모니터링

```bash
# 에러 로그 실시간 확인
tail -f /path/to/spring-boot/logs/application.log
```

```bash
# Caddy 로그 확인 (5xx 에러 없는지)
journalctl -u caddy -f
```

```bash
# Grafana 대시보드에서 확인할 것:
# - 응답 시간 변화
# - 에러율
# - DB 커넥션 수
```

### 7-7. 부하 테스트 결과 확인 및 시드 데이터 검증

> **k6가 아직 돌고 있어야 한다.** 전환 직후 k6 출력에서 에러율 변화를 확인한다.
> - 전환 순간 1~2건의 에러는 정상 (Caddy 리로드 순간)
> - 전환 후에도 에러가 지속되면 롤백 검토

```sql
-- RDS에서 실행: 시드 데이터 300건 검증
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- 시드 리뷰 300건 존재 확인
SELECT count(*) FROM review WHERE content LIKE 'migration-seed-%';
-- 300이 나와야 함
```

```sql
-- 누락된 번호 확인
SELECT gs AS missing_number
FROM generate_series(1, 300) gs
WHERE NOT EXISTS (
  SELECT 1 FROM review WHERE content = 'migration-seed-' || gs
);
-- 결과가 없으면 누락 없음
```

```sql
-- 1) 전체 건수 확인: k6의 review_requests 숫자와 동일해야 함
SELECT count(*) FROM review WHERE content LIKE 'migration-test-%';
```

```sql
-- 2) VU별 순번 검증: cnt = max_seq이면 해당 VU에서 중간 누락 없음
--    k6 review_requests 합계와 cnt 합계가 같으면 마지막 순번 누락도 없음
SELECT
  substring(content FROM 'vu(\d+)') AS vu,
  count(*) AS cnt,
  max(substring(content FROM 'vu\d+-(\d+)')::int) AS max_seq
FROM review
WHERE content LIKE 'migration-test-%'
GROUP BY vu
ORDER BY substring(content FROM 'vu(\d+)')::int;
```

> **검증 기준:**
> - `SELECT count(*)` 결과 = k6 `review_requests` → 전체 누락 없음
> - 모든 VU에서 `cnt = max_seq` → 중간 순번 빠짐 없음
> - 둘 다 통과해야 완전한 검증

### 7-8. 부하 테스트 중단

검증이 완료되면 k6를 중단한다 (Ctrl+C). k6 최종 리포트에서 아래를 확인:

- `search_requests`: 검색 요청 총 건수
- `review_requests`: 리뷰 작성 총 건수
- `http_req_failed`: 실패율 (1% 이하가 목표)
- `http_req_duration p(95)`: 95 백분위 응답 시간

> **체크포인트**
> - [ ] lag_bytes ≈ 0 최종 확인
> - [ ] Green 인스턴스 Health Check 통과
> - [ ] Caddy 트래픽 전환 완료
> - [ ] 에러 로그에 이상 없음
> - [ ] 서비스 정상 동작 확인 (웹에서 직접 접속해서 확인)
> - [ ] 시드 리뷰 300건 RDS에서 확인 (누락: ___건)
> - [ ] 부하 테스트 리뷰 RDS에 존재 확인
> - [ ] k6 최종 실패율: ___%

---

## Step 8. 전환 완료 후 정리

### 8-1. Subscription 제거 (RDS에서)

전환이 완료되고 안정적으로 운영되는 것을 확인한 후 (최소 30분 ~ 1시간), 복제를 중단한다.

```sql
-- RDS에서 실행
psql -h {RDS_ENDPOINT} -U postgres -d {YOUR_DB_NAME}
```

```sql
-- Subscription 제거
DROP SUBSCRIPTION migration_sub;
```

### 8-2. Publication 제거 (EC2에서)

```sql
-- EC2에서 실행
sudo -u postgres psql -d {YOUR_DB_NAME}
```

```sql
-- Publication 제거
DROP PUBLICATION migration_pub;
```

### 8-3. Replication Slot 정리

> **중요!** Subscription을 먼저 DROP하면 보통 Replication Slot도 같이 사라진다.
> 하지만 남아있으면 WAL이 계속 쌓여서 디스크를 먹으므로, 반드시 확인한다.

```sql
-- EC2에서 실행
SELECT slot_name, active FROM pg_replication_slots;
```

```sql
-- 남아있는 slot이 있으면 수동 제거
SELECT pg_drop_replication_slot('migration_sub');
```

### 8-4. 기존 Blue(8080) 인스턴스 종료

RDS로 전환된 것이 확인되면 기존 EC2 PostgreSQL을 바라보던 Blue 인스턴스를 종료한다.

```bash
# Blue 인스턴스 프로세스 종료 (기존 배포 스크립트 활용)
kill {BLUE_PID}
```

### 8-5. 테스트 데이터 정리

> **전환 후 RDS에 직접 쓰인 데이터는 EC2(원본)에 없다.**
> 리허설 후 self-hosted로 복원할 때 ID 충돌을 방지하려면,
> **양쪽 DB에서 테스트 데이터를 삭제**하면 원래 상태로 돌아간다.
> (테스트 데이터 외의 실서비스 데이터는 Logical Replication으로 동기화되어 있으므로 일치함)

```sql
-- 양쪽 DB(EC2 + RDS)에서 각각 실행
-- review_keyword 먼저 삭제
DELETE FROM review WHERE content LIKE 'migration-seed-%';

DELETE FROM review_keyword
WHERE review_id IN (
  SELECT id FROM review WHERE content LIKE 'migration-test-%'
);
DELETE FROM review WHERE content LIKE 'migration-test-%';
```

### 8-6. (리허설 완료 후) 리소스 정리

**리허설이므로 RDS를 삭제하여 비용을 아낀다.** 다시 EC2 PostgreSQL로 되돌리는 것도 필요하다.

```bash
# 1. .env에서 DB_URL을 localhost로 복원
# 2. deploy.sh로 새 인스턴스 기동 + Caddy 전환
# 3. AWS Console에서 RDS 인스턴스 삭제 (Create final snapshot 체크 해제 — 리허설이므로)
```

> **체크포인트**
> - [ ] Subscription 제거
> - [ ] Publication 제거
> - [ ] Replication Slot 잔존 여부 확인 및 정리
> - [ ] 기존 인스턴스 종료
> - [ ] 테스트 데이터 삭제 완료 (migration-seed-*, migration-test-*)
> - [ ] (리허설 후) RDS 삭제 및 원복

---

## 롤백 계획

어느 단계에서든 문제가 생기면 아래와 같이 롤백한다.

### 전환 전 문제 발생 시

Subscription만 DROP하면 된다. 기존 서비스에 영향 없음.

```sql
-- RDS에서 실행
DROP SUBSCRIPTION migration_sub;
```

### 전환 후 문제 발생 시

Caddy를 다시 Blue(기존) 포트로 돌린다. Blue 인스턴스가 아직 EC2 PostgreSQL을 바라보고 있으므로 즉시 복구 가능.

```bash
# Caddy를 다시 기존 포트로 전환
# reverse_proxy localhost:8080 (원래 설정으로 복원)
sudo systemctl reload caddy
```

> **⚠️ 주의:** 전환 후 RDS에 쓰인 데이터는 EC2 PostgreSQL에 없다.
> 전환 기간이 짧으면 데이터 유실이 적지만, 길어지면 역방향 동기화가 필요하다.
> 리허설에서는 이 부분까지 신경 쓸 필요 없다.

---

## 리허설 완료 후 기록할 것

| 항목 | 기록 |
|------|------|
| 총 소요 시간 | |
| 초기 동기화 시간 | |
| lag_bytes가 0이 되기까지 걸린 시간 | |
| 발생한 에러들 | |
| 스키마 적용 시 문제점 | |
| Security Group 변경 사항 | |
| 실전에서 추가로 필요한 작업 | |
| 롤백 테스트 수행 여부 | |

---

## 참고: 실전(다른 계정 마이그레이션)에서 추가로 확인할 것

이 리허설에서는 같은 VPC 안에서 했지만, 실전에서는 아래가 추가된다:

- Cross-account VPC Peering 또는 Transit Gateway 설정
- 네트워크 레이턴시가 Replication Lag에 미치는 영향
- 다른 계정의 Security Group / IAM 설정
- DNS 전환 (Cloudflare에서 새 인프라로 pointing)
- Redis 마이그레이션 (별도 작업)

