# Big Bang 방식 & 수작업 배포 설계

## 1. 서비스 개요 및 인프라 선택

### 1.1 클라우드 서비스 도입 배경

저희 프로젝트는 클라우드 서비스를 이용해 애플리케이션을 배포, 운영합니다.

클라우드를 선택한 주요 이유는 다음과 같습니다:

- 서버 구매를 위한 초기 비용 절감 (사용한 만큼만 과금)
- 다양한 관리형 서비스를 활용한 트래픽 대응
- 인프라 구축 및 장애 대응에 필요한 시간 절약
- 높은 가용성 확보 용이

### 1.2 클라우드 서비스 선택

**AWS 선택 이유 (백엔드, 프론트엔드, 데이터베이스)**

- 6개월 간 $200 크레딧 제공 (Azure는 30일 $200, GCP는 추후 AI서버로 활용)
- 100만원의 AWS 인프라 지원금 활용 가능
- 풍부한 레퍼런스 및 커뮤니티

### 1.3 인스턴스 선택 및 구성

| 인스턴스 | vCPU | RAM | 특징 | 월 비용 | 크레딧 사용 가능 여부 |
| --- | --- | --- | --- | --- | --- |
| **t3.small** | 2 | 2GB | 범용, 버스트 가능 | $18.72 | 가능 |
| **t3.medium** | 2 | 4GB | 범용, 버스트 가능 | $37.44 | 불가능 |
| **c7i-flex.large** | 2 | 4GB | 컴퓨팅 최적화 | $68.95 | 가능 |
| **m7i-flex.large** | 2 | 8GB | 범용 균형형 | $84.75 | 가능 |

t3.small을 사용해 gradle과 react vite를 build하게 되면 OOM 발성가능성이 매우 높습니다.

그래서 프리티어 사용가능한 인스턴스 중 **c7i-flex.large**를 선택했습니다.

**1.3.1 사용량 예상 시나리오**

| 작업 | 메모리 요구량 | 비고 |
| --- | --- | --- |
| Spring Boot (운영) | ~800MB | JVM Heap + Metaspace |
| FastAPI (운영) | ~300MB | Python 프로세스 |
| Nginx | ~50MB | 정적 파일 서빙 |
| 시스템 예약 | ~200MB | OS, SSH 등 |
| **Gradle 빌드** | **~1.2GB** | **컴파일, 테스트, JAR 생성** |
| **총 필요 메모리** | **~2.5GB** | **여유분 고려 시 4GB 필수** |

물론 SpringBoot와 FastAPI 프로세스를 종료 후 build를 하는 방법도 있지만 다운타임을 최소화하기 위해서는

프로세스를 종료하지않고 build 해야된다고 판단했고, 최소 2.5GB 이상의 메모리가 필요하다고 생각했습니다.

**1.3.2 크레딧 활용**

6개월 간 총 $200 의 크레딧을 활용할 수 있습니다. 그래서 먼저 프리티어 인스턴스를 찾아보았습니다.

총 4개의 프리티어 인스턴스를 지원했고 1GB의 t3.micro와 8GB의 m7i-flex.large를 제외한 t3.small 인스턴스와 c7i-flex.large를 비교해보았습니다.

| 인스턴스 | 개수 | 월 비용 | 가격 비교 | 주 비용 | 가격비교 |
| --- | --- | --- | --- | --- | --- |
| **t3.small** | 2대 | $37.44 |  | $9.36 |  |
| **c7i-flex.large** | 1대 | $68.95 | $31.51(84%) 비쌈 | $17.24 | $7.88(84%) 비쌈 |

c7i-flex.large를 사용하게 된다면 2대의 t3.small 인스턴스보다 약 $31.51(84%)/월 비싸집니다. 현재 BigBang배포 아키텍처는 초반 약 1~2주간 운영할 계획이므로 약 $8/주 비용이 추가됩니다.

**결론**

약 $8는 2개의 인스턴스를 관리해야된다는 관리포인트를 줄일 수 있는 비용으로 합리적이라고 생각해 c7i-flex.large 1대를 선택했습니다.

## 2. Big Bang 배포 도입 배경 및 분석

### 2.1 Big Bang 배포란?

Big Bang 배포는 **여러 기능이나 변경사항을 한꺼번에 운영 환경에 배포하는 방식**으로, **모든 변경이 동시에 적용되며 이전 버전은 완전히 대체**됩니다.

### 2.2 도입 배경

현재 테이스팀 프로젝트는 MVP(Minimum Viable Product) 단계로 다음과 같은 상황입니다:

- CI/CD 자동화 환경 미구축
- 팀원들이 작은 기능 단위가 아닌 여러 변경사항을 모아서 배포
- 빠른 피드백 수집 및 반영이 우선 목표
- 서비스 초기 단계로 트래픽이 적음 (일일 배포 약 1~2회)

### 2.3 Big Bang 배포의 장점

**1. 단순한 구조**

- 복잡한 인프라나 CI/CD 파이프라인 불필요
- 초기 설계 및 구축 비용 없음

**2. 빠른 시작**

- 즉시 배포 가능한 환경
- 학습 곡선 최소화

**3. 명확한 버전 관리**

- 이전 버전 완전 대체로 버전 혼동 없음

### 2.4 Big Bang 배포의 한계 및 문제점

**1. 서비스 다운타임 발생**

- 배포 시 서버 중단 필수
- 예상 다운타임: **약 5~10분**
- 사용자 경험 저하 및 비즈니스 손실 가능성

**2. 인적 오류 위험**

- 수작업 진행으로 실수 가능성 높음
- 명령어 오타, 순서 오류 등 발생 가능
- 일관성 유지 어려움

**3. 리소스 제약**

- **저사양 EC2에서 빌드 시 OOM(Out Of Memory) 발생 가능**
- 서버 리소스 전체를 빌드에 사용하여 다른 작업 불가

**4. 롤백의 복잡성**

- 문제 발생 시 이전 버전으로 복구 어려움
- 수동 rollback 프로세스 필요
- 데이터베이스 변경사항 롤백 복잡

**5. 확장성 문제**

- 추후 기능 단위 배포 방식의 전환 어려움
- 다중 서버 환경으로 확장 시 복잡도 급증

**정량적 분석:**

- 현재 일일 배포: 1~2회
- 배포당 평균 소요 시간: 5~10분
- 배포당 다운타임: 5~7분

## 3. 현재 시스템 아키텍처

### 3.1 BigBang 배포 아키텍처 다이어그램

<img width="553" height="488" alt="스크린샷 2026-01-06 10 11 42" src="https://github.com/user-attachments/assets/083b304c-7c5c-4348-8842-89e0ca5dcb99" />


### 3.2 Public subnet 배치 이유

**3.2.1 배치 결정 배경**

1. 빠른 배포 및 개발
    - Bastion Host, NAT Gateway 등 추가 인프라 설계 및 구축 시간 절약
    - SSH 직접 접속으로 디버깅 및 배포 작업 간소화
    - 초기 MVP 단계에서 속도 우선
    
2. 비용 효율성
    - NAT Gateway 비용 절약
    - Bastion Host 인스턴스 비용 절약 ($18~/월, t3.small 기준)
    - 총 $18~/월 절감

1. 팀 규모 및 서비스 특성
    - 소규모 팀, 소규모 인프라 관리 인원(2명) 으로 빠른 인프라 구축 부담
    - MVP 단계로 사용자 트래픽 제한적

**3.2.2 보안 고려사항**

민감 데이터 현황

| 데이터 유형 | 저장 위치 | 민감도 | 비고 |
| --- | --- | --- | --- |
| 로그인 정보 | OAuth 제공자 | 낮음 | Kakao OAuth 사용 |
| 사용자 개인정보 | RDS (MySQL) | **높음** | 이메일 |

현재 민감정보는 OAuth가 제공하는 이메일만 존재합니다.

**3.2.3 적용 중인 보안 조치**

1. Security Group 관리
    - SSH (22번 포트):
        - 팀원 고정 IP만 허용
    - HTTP/HTTPS (80, 443):
        - 전체 허용
    - 애플리케이션, 데이터베이스 포트 (8080, 8000, 3306):
        - VPC 내부 애플리케이션만 SecurityGroup에 등록
2. SSH 보안 강화
    - root 로그인 금지
    - 로그인 시도 횟수 제한
    

**3.2.4 향후 계획**

1. CloudWatch Log로 ssh 접속 기록 수집
2. 애플리케이션 인스턴스 Private으로 이전
3. RDS 도입
4. SSH 보안 강화
    1. root 계정 사용하지 않기
    2. 인증 시도 제한
5. MVP 배포 이후 빠른 Private Subnet 이전 작업 진행

### 3.3 Nginx 사용 이유

**1. SSL/TLS 인증서 관리**

- Big Bang 배포 단계에서도 HTTPS 통신 필요
- Let's Encrypt와의 통합 용이

**2. React 정적 파일 서빙**

- 프로덕션 환경에 최적화된 정적 파일 제공
- 효율적인 캐싱 정책 설정 가능

**3. 리버스 프록시 기능**

- 한 인스턴스에서 Spring(8080), FastAPI(8000) 동시 운영
- 도메인 기반 라우팅 (`/api` → Spring, `/ai` → FastAPI)

**대안 도구 비교**

| 기능 | serve | Nginx | Caddy |
| --- | --- | --- | --- |
| 캐싱 제어 | 제한적 | 상세 설정 | 기본 제공 |
| TLS 관리 | 어려움 | 수동 설정 | 자동 |
| 리버스 프록시 | 불가 | 가능 | 가능 |
| 학습 곡선 | 낮음 | 중간 | 낮음 |
| 레퍼런스 | 적음 | 많음 | 적음 |

**결론:** Nginx는 리버스 프록시와 세밀한 설정이 필요한 환경에서 가장 적합하며, 풍부한 레퍼런스로 문제 해결이 용이합니다.

### 3.3 FastAPI 사용이유

현재 AI 기능은 백엔드(Spring Boot)와 별도로 **FastAPI 서버**를 EC2 내에 구성하여 운영하고 있습니다.

**"왜 Spring Boot에서 Gemini API를 직접 호출하지 않는가?"**

Spring Boot에서 HTTP Client로 Gemini API를 호출하는 것도 가능합니다. 하지만 FastAPI 별도 구성하는 것이 시간적으로 더 빠르다고 판단했고 선택했습니다:

**팀 간 병렬 작업 효율성**

| 구분 | Spring에서 직접 호출 | FastAPI 별도 서버 |
| --- | --- | --- |
| AI 팀 작업 | Backend 코드 이해 필요 | Python으로 독립적으로 작업 가능 |
| Backend 팀 작업 | AI 로직 추가 공수 발생 | 기존 설계 진행 |
| 클라우드 팀 작업 | - | FastAPI 준비 |
| 배포 의존성 | Backend 배포 시 AI 영향 | 독립적 배포 가능 |
| 개발 속도 | 직렬적 (Sequential) | 병렬적 (Parallel) |
| 예상 시간 | 2~3일 | 1일 |

**결론**

Spring Boot에서 Service를 Interface로 설계하고 구현체를 교체하는 방식도 가능하지만, 추가 공수는 동일하게 발생합니다.

FastAPI를 별도로 구성하면:

- AI 팀과 Backend 팀이 병렬적으로 작업 가능
- 클라우드 팀이 배포를 담당하여 개발 속도 향상
- 추후 AI 제공자 변경 시 Backend 영향 최소화

따라서 현재 팀 구조와 프로젝트 일정을 고려할 때
FastAPI 별도 구성이 가장 효율적인 선택이라고 판단했습니다.

## 4. 배포 프로세스 설계

### 4.1 담당자 역할 분담

| 역할 | 담당자 | 주요 책임 |
| --- | --- | --- |
| 배포 총괄 | sei.jang (장윤서) / 풀스택 | 전체 배포 프로세스 조율 및 최종 확인 |
| FE 배포 | devon.woo (우승화) / 풀스택 | React 빌드 및 Nginx 재시작 |
| BE 배포 | jian.lee (이가연) / 풀스택 | JAR 빌드 및 Spring 서버 실행 |
| AI 배포 | jayvi.oh (오진수) / AI | FastAPI 서버 재시작 |
| 인프라 관리 | clay.kim (김선준) / 클라우드marcus.chae (채범수) / 클라우드 | 배포 스크립트 검증 및 인프라 모니터링 |

### **4.2 배포 절차 플로우차트**

| **단계** | **작업 내용** | **명령어** |
| --- | --- | --- |
| 1 | SSH 접속 | `ssh ec2-user@<IP>` |
| 2 | 배포 스크립트 실행 | `bash <실행 파일>.sh` |
| 3 | Git pull | `git checkout main`
`git pull origin main` |
| 4 | BE/FE/AI 빌드 | `./gradlew clean build -x test` 등 |
| 5 | BE/AI 서버 중단 | `kill -15 "$PID"`  |
| 6 | FE nginx 재시작 | `sudo systemctl restart nginx` |
| 7 | 서버 상태 확인 | `lsof -ti :"$APP_PORT"` |
| 8 | 서버 문제 발생 시
log 확인 | `tail -n -f 50 ~/logs/backend.log` 등 |

### 4.3 단계별 상세 명령어

4.3.1 프론트엔드 배포 스크립트

```bash
#!/bin/bash
set -e

# ===== 설정 =====
NGINX_CONF="/etc/nginx/sites-available/default"  # 또는 실제 설정 파일 경로
BUILD_DIR="$HOME/frontend/build"
DEPLOY_DIR="/var/www/html"  # Nginx가 서빙하는 디렉토리

cd ~/frontend

echo "===== 프론트엔드 배포 시작 ====="

echo "[1/4] git pull"
git checkout main
git pull origin main

echo "[2/4] npm install & build"
npm install
npm run build

echo "[3/4] 빌드 파일 배포"
# 새 빌드 파일 복사
sudo rm -rf "$DEPLOY_DIR"/*
sudo cp -r "$BUILD_DIR"/* "$DEPLOY_DIR"/
sudo chown -R www-data:www-data "$DEPLOY_DIR"  # Nginx 유저 권한 설정

echo "[4/4] Nginx 재시작"
sudo nginx -t  # 설정 파일 문법 검사
if [ $? -eq 0 ]; then
    sudo systemctl reload nginx  # 또는 sudo systemctl restart nginx
    echo "Nginx 재시작 완료"
else
    echo "Nginx 설정 오류 발생"
    exit 1
fi

echo "===== 배포 완료 ====="
echo "배포 경로: $DEPLOY_DIR"
```

4.3.2 백엔드 배포 스크립트

```bash
#!/bin/bash
set -e

# ===== 설정 =====
APP_PORT="8080"
LOG_DIR="$HOME/logs"

cd ~/backend

echo "===== 배포 시작 ====="

echo "[1/5] git pull"
git checkout main
git pull origin main

echo "[2/5] build"
./gradlew clean build -x test

echo "[3/5] kill current process"
PID=$(lsof -ti :"$APP_PORT" || true)

if [ -n "$PID" ]; then
  kill -15 "$PID"

  for i in {1..30}; do
    if lsof -ti :"$APP_PORT" >/dev/null 2>&1; then
      sleep 1
    else
      break
    fi
  done
else
  echo "실행 중인 프로세스 없음"
fi

echo "[4/5] run new process"
mkdir -p "$LOG_DIR"

nohup java -jar build/libs/*-SNAPSHOT.jar \
  --spring.profiles.active=prod \
  > "$LOG_DIR/backend.log" 2>&1 &
  
echo "[5/5] wait for port $APP_PORT"

for i in {1..30}; do
  if lsof -ti :"$APP_PORT" >/dev/null 2>&1; then
    echo "서버 정상 기동 (port $APP_PORT)"
    exit 0
  else
    echo "서버 기동 대기 중... ($i)"
    sleep 1
  fi
done

echo "서버 기동 실패 (port $APP_PORT 열리지 않음)"
echo "로그 확인: $LOG_DIR/backend.log"
exit 1
```

4.3.3 AI 배포 스크립트

```bash
#!/bin/bash
set -e

cd ~/ai-server

echo "===== AI 서버 배포 시작 ====="

echo "[1/4] git pull"
git checkout main
git pull origin main

echo "[2/4] 가상환경 및 패키지 설치"
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

echo "[3/4] 기존 프로세스 종료"
PID=$(lsof -ti :8000 || true)
if [ -n "$PID" ]; then
    kill -15 "$PID"
    sleep 2
fi

echo "[4/4] FastAPI 서버 실행"
nohup python main.py > logs/ai-server.log 2>&1 &

echo "===== 배포 완료 ====="
echo "AI 서버 실행 중 (port 8000)"
```

### 4.4 배포 체크리스트

| 순번 | 항목 | 체크 | 비고 |
| --- | --- | --- | --- |
| 1 | Git Pull 정상 수행 | ✅ | Conflict 발생 시 해결 |
| 2 | 환경변수 변경 사항 확인 | ✅ | `.env` 파일 업데이트 |
| 3 | 서드파티 API 연동 변경 확인 | ✅ | 키 값, 엔드포인트 확인 |
| 4 | 빌드 성공 확인 | ✅ | 에러 로그 없음 |
| 5 | 이전 프로세스 종료 확인 | ✅ | `lsof -ti :PORT` |
| 6 | 포트 충돌 확인 | ✅ | 8080, 8000, 80/443 |
| 7 | 신규 프로세스 기동 확인 | ✅ | PID 및 로그 확인 |
| 8 | 헬스 체크 성공 | ✅ | `/api/health` 등 |

---

## 5. 배포 시나리오 및 운영

### 5.1 배포 타이밍 전략

**권장 배포 시간:**

- 평일: 00시 ~ 02시 (사용자 트래픽 최소 시간대)
- 주말: 14시 ~ 16시 (팀원 대응 가능 시간)

**긴급 배포:**

- 보안 패치, 치명적 버그 수정

### 5.2 예상 소요 시간 및 다운타임

| 단계 | 예상 소요 시간 | 누적 시간 |
| --- | --- | --- |
| Git Pull | 10초 | 10초 |
| 빌드 (FE) | 1~2분 | 2분 10초 |
| 빌드 (BE) | 2~3분 | 5분 10초 |
| AI 패키지 설치 | 30초 | 5분 40초 |
| 프로세스 재시작 | 30초 | 6분 10초 |
| 헬스 체크 | 1~2분 | **7~8분** |

**실제 다운타임:** 프로세스 종료 ~ 헬스 체크 완료 (약 **5~7분**)

### 5.4 문제 발생 시 롤백 절차

5.4.1 코드 롤백 (Git)

```bash
# 1. 현재 커밋 확인
git log --oneline -n 5

# 2. 이전 커밋으로 롤백
git checkout <이전_커밋_해시>

# 또는 브랜치 상태로 복구
git reset --hard origin/main

# 3. 재배포 스크립트 실행
bash deploy.sh
```

## 6. 수작업 vs 자동화 배포 비교

### 6.1 수작업 배포 (현재 방식)

**정의:** 개발자가 SSH 접속 후 직접 명령어를 실행하여 배포하는 방식

**장점:**

- 초기 인프라 설정 없이 즉시 시작 가능
- 빠른 서비스 런칭
- 추가 도구 학습 불필요
- 각 단계 확인 가능

**단점:**

- 사람의 실수 가능성 높음 (오타, 순서 오류)
- 시간 소요가 큼 (6~10분)
- 여러 서버 배포 시 일관성 유지 어려움
- 롤백 프로세스 복잡
- 배포 이력 관리 어려움
- 다운타임 필수 발생

### 6.2 자동화 배포 (CI/CD)

**정의:** GitHub Actions, Jenkins 등 CI/CD 도구를 활용해 코드 푸시 시 자동으로 배포

**장점:**

- 사람의 실수 최소화
- 일관된 배포 프로세스
- 빠른 배포 속도 (자동 테스트 + 배포)
- 롤백 간편 (이전 버전으로 자동 복구)
- Blue-Green, Canary 등 무중단 배포 가능
- 배포 이력 자동 기록

**단점:**

- 초기 학습 곡선 필요
- CI/CD 파이프라인 구축 시간 소요
- 파이프라인이 복잡해질 수 있음
- 추가 인프라 비용 (Jenkins 서버 등)

## 7. 결론 및 향후 계획

### 7.1 Big Bang 배포

현재 MVP 단계에서는 Big Bang 배포가 적합하다고 판단합니다.

- 일일 배포 1~2회로 빈도가 낮음
- 사용자 트래픽이 적어 다운타임 영향 제한적
- CI/CD 구축 시간 절약하여 기능 개발에 집중 가능

### 7.2 향후 계획

**7.2.1 전환 시점**

다음 상황 발생 시 자동화 배포로 전환 고려:

- 초기 세팅이 끝난 이후 단위기능 배포가 시작된 시점 (다운타임 누적)
- **사용자 50명 이상** (다운타임 민감도 증가)
- **다중 서버 환경 전환** (수작업 복잡도 급증)
- **배포 실수로 인한 장애 발생**

**7.2.2 향후 계획**

1. CI/CD 도입
2. 무중단 배포 도입
3. 애플리케이션 EC2 Private Subnet 이전
4. EC2 MySQL을 RDS로 마이그레이션
5. AI 서버를 GCP로 이전

### 7.3 로드맵

| 시기 - 1월 | 목표 | 예상 공수 |
| --- | --- | --- |
| 1주차 | Big Bang 수작업 배포 안정화 | - |
| 1주차 | 배포 스크립트 통합 및 모니터링 | 2일 |
| 1주차 | GitHub Actions CI 도입 (자동 테스트) | 1일 |
| 1주차 | CD 파이프라인 구축 시작 | 1일 |
| 2주차 | 무중단 배포 전환 | 3일 |

---

**GCP 선택 이유 (AI 서버)**

AI 추론용 GPU 서버는 비용 효율성을 고려하여 GCP를 선택했습니다.

| 클라우드 서비스 | 인스턴스 | CPU / 메모리 / GPU | 시간당 요금 | 월 요금 |
| --- | --- | --- | --- | --- |
| AWS | g4dn.xlarge | 4vCPU / 16GB / T4 GPU | $0.647 | 672,906원 / $465.84 |
| GCP | n1-standard-4 / T4 | 4vCPU / 15GB / T4 GPU | $0.38 | 395,215원 / $273.6 |

**GCP 선택 근거:**

- AWS 대비 약 41% 저렴한 비용
- GPU 인스턴스에 대한 AWS 프리티어 미지원
- 90일 간 사용 가능한 $300 크레딧 제공 (Azure는 30일 $200)
- 프로젝트 기간(3월까지)에 적합한 크레딧 정책