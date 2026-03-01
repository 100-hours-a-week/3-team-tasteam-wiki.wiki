# AWS SES 연동 설정 요청

## 요약 (해야 할 일)

| # | 작업 | 담당 |
|---|------|------|
| 1 | SES 콘솔에서 `tasteam.kr` 도메인 Verified Identity 등록 | DevOps |
| 2 | 등록 후 발급되는 DKIM CNAME 레코드 3개 DNS 추가 | DevOps |
| 3 | SES Production Access 신청 (Sandbox 해제) | DevOps |
| 4 | Dev ECS Task Role에 `ses:SendEmail`, `ses:SendRawEmail` 정책 추가 | DevOps |
| 5 | Prod IAM 권한 방식 결정 — 기존 S3 유저에 SES 권한 추가(A) vs 전용 유저 신규 생성(B) | DevOps (결정 후 공유) |
| 6 | Dev / Prod 환경변수 주입 (`NOTIFICATION_EMAIL_PROVIDER`, `NOTIFICATION_EMAIL_SES_REGION`, `NOTIFICATION_EMAIL_SES_FROM_ADDRESS`, 키) | DevOps |

---

## 개요

그룹 참여 인증 코드 등 이메일 발송 기능을 위해 AWS Simple Email Service(SES)를 연동합니다.
현재 코드는 완료되어 있으며, 아래 AWS 콘솔 설정과 환경변수 주입이 필요합니다.

---

## 1. AWS SES 설정 (콘솔)

### 1-1. 리전

`ap-northeast-2` (서울) — 기존 S3와 동일 리전 사용

### 1-2. 발신자 도메인 Verified Identity 등록

SES에서 메일을 발송하려면 발신자 주소가 속한 도메인을 검증해야 합니다.

**요청:** `tasteam.kr` 도메인을 SES Verified Identity로 등록

등록 경로: `SES 콘솔 → Verified identities → Create identity → Domain`

등록 후 제공되는 DKIM CNAME 레코드 3개를 DNS에 추가해야 합니다.

| 구분 | 값 |
|------|----|
| Identity 유형 | Domain |
| 도메인 | `tasteam.kr` |
| DKIM 서명 | Easy DKIM (RSA 2048) 권장 |

> DNS 레코드 추가가 완료되면 SES 콘솔에서 Verified 상태가 됩니다.

### 1-3. 발신자 이메일 주소

발신자로 사용할 주소: **`no-reply@tasteam.kr`**

도메인 검증이 완료되면 해당 도메인의 모든 주소를 발신자로 사용할 수 있으므로 별도 이메일 등록은 불필요합니다.

### 1-4. Sandbox → Production 전환

SES 신규 계정은 Sandbox 상태로, **검증된 이메일 주소로만** 발송이 가능합니다.
실사용을 위해 Production 전환이 필요합니다.

**요청:** SES Production Access 신청

신청 경로: `SES 콘솔 → Account dashboard → Request production access`

신청 시 작성 내용 (참고):

```
Use case: 팀 식사 추천 서비스 그룹 가입 인증 코드 발송
Send type: Transactional
Expected volume: 일 최대 1,000건 이하
Bounce/Complaint handling: SNS 토픽 연동 예정
```

---

## 2. IAM 권한

### Dev 환경 (ECS Task Role)

기존 ECS Task Role에 아래 인라인 정책 추가 요청:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SesEmailSend",
      "Effect": "Allow",
      "Action": [
        "ses:SendEmail",
        "ses:SendRawEmail"
      ],
      "Resource": "*"
    }
  ]
}
```

> Dev 환경은 IAM Role을 사용하므로 별도 Access Key 불필요합니다.

### Prod 환경

현재 Prod는 static key 방식을 사용하고 있습니다.
아래 두 가지 중 선택해주세요:

**옵션 A. 기존 S3용 IAM 유저에 SES 권한 추가 (간단)**

현재 `STORAGE_ACCESS_KEY`로 사용 중인 IAM 유저에 위 SES 정책을 추가합니다.
이 경우 `EMAIL_ACCESS_KEY` / `EMAIL_SECRET_KEY`는 `STORAGE_ACCESS_KEY` / `STORAGE_SECRET_KEY`와 동일한 값을 사용합니다.

**옵션 B. SES 전용 IAM 유저 신규 생성 (최소 권한 원칙)**

`tasteam-ses-sender` 같은 별도 IAM 유저를 생성하고 SES 권한만 부여합니다.
이 경우 별도 Access Key 발급 후 아래 환경변수에 주입합니다.

---

## 3. 환경변수

### Dev 환경 (`.env` 또는 ECS Task Definition)

```env
NOTIFICATION_EMAIL_PROVIDER=ses
NOTIFICATION_EMAIL_SES_REGION=ap-northeast-2
NOTIFICATION_EMAIL_SES_FROM_ADDRESS=no-reply@tasteam.kr
# IAM Role 사용 → 키 불필요, 아래 두 줄 생략 가능
# NOTIFICATION_EMAIL_SES_ACCESS_KEY=<IAM_ACCESS_KEY>
# NOTIFICATION_EMAIL_SES_SECRET_KEY=<IAM_SECRET_KEY>
```

### Prod 환경 (`.env` 또는 ECS Task Definition)

```env
NOTIFICATION_EMAIL_PROVIDER=ses
NOTIFICATION_EMAIL_SES_REGION=ap-northeast-2
NOTIFICATION_EMAIL_SES_FROM_ADDRESS=no-reply@tasteam.kr
# 옵션 A 선택 시: STORAGE_ACCESS_KEY와 동일한 값
# 옵션 B 선택 시: SES 전용 IAM 유저 키
NOTIFICATION_EMAIL_SES_ACCESS_KEY=<IAM_ACCESS_KEY>
NOTIFICATION_EMAIL_SES_SECRET_KEY=<IAM_SECRET_KEY>
```

### 로컬 개발 환경 (개발자 참고)

로컬에서는 SES를 사용하지 않고 콘솔 로그로 대체됩니다. (`NOTIFICATION_EMAIL_PROVIDER` 미설정 시 자동)
SES를 로컬에서 직접 테스트하려면 `.env.local`에 위 Prod 환경변수와 동일하게 입력하세요.

---

## 4. 적용 확인

설정 완료 후 애플리케이션 기동 로그에서 아래 내용 확인:

```
=== Email Configuration ===
provider     : ses
region       : ap-northeast-2
from-address : no-reply@tasteam.kr
accessKey    : (not set - DefaultChain 사용)   ← IAM Role 방식
secretKey    : (not set - DefaultChain 사용)
===========================
```

또는 static key 방식:

```
=== Email Configuration ===
provider     : ses
region       : ap-northeast-2
from-address : no-reply@tasteam.kr
accessKey    : AKIA****
secretKey    : ****
===========================
```

---

## 5. 요청 우선순위 체크리스트

- [ ] `tasteam.kr` 도메인 SES Verified Identity 등록 및 DNS CNAME 추가
- [ ] SES Production Access 신청
- [ ] Dev ECS Task Role에 SES 정책 추가
- [ ] Prod IAM 권한 방식 결정 (옵션 A or B) 및 처리
- [ ] Dev / Prod 환경변수 주입
