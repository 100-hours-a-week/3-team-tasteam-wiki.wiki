# 1. CD란?

CD란 두가지 의미가 존재

- Continuous Delivery(지속적 전달)
    - 코드 변경사항이 프로덕션 배포 가능한 상태까지 자동화
    - 최종 프로덕션 배포는 수동 승인 후 진행
    - "언제는 배포할 수 있는 상태를 유지"
- Continuous Deployment(지속적 배포)
    - Continuous Delivery + 프로덕션 배포까지 완전 자동화
    - 모든 테스트 통과 시 자동으로 프로덕션 반영
    - 커밋하면 곧바로 사용자에게 도달

```java
[Continuous Delivery]
Code → Build → Test → Staging → [수동 승인] → Production

[Continuous Deployment]
Code → Build → Test → Staging → Production (전부 자동)
```

# 2. CD 파이프라인

CI → Artifact 저장 → Staging 배포 → Smoke Test → Production 배포

---

# 3. CD 도입의 필요성

## 3.1 CI를 도입한 후 현재 상황

MVP단계에서 수작업 배포를 진행하고 있습니다. 그런데 다음과 같은 문제로 현재 배포 프로세스의 한계를 경험했습니다.

- CI 도입 후 코드 품질이 보장되면서 배포 신뢰도가 높아짐
    - 검증된 코드가 프로덕션까지 도달하는데 지연이 발생
    - 배포 가능한 코드가 인프라 인원의 병목으로 배포되지 못하는 현상이 발생
- 따라서 수작업 배포 비용이 증가함
    - 배포 1회당 소요 시간: 평균 15분
    - 주간 배포 빈도: CI 도입 전 예상 2회 → 10회
    - 월간 배포에 소요되는 예상 시간: 2시간 30분
- 이때 배포 실패 시 소요되는 시간은 얼마나 증가할 지 모름

## 3.2 CD를 도입한 이유

- 빅뱅 수작업 배포에서 배포시간이 오래걸림 10분
- 롤백 복잡했음
    - git revert하고 pull 받아서 테스트
- 휴먼 에러 발생 가능성이 높음

## 3.3 CD가 가져다주는 가치

- 속도: 배포 시간 단축
    - 얼마나 줄어드는데? 비교 표가 필요
- 신뢰성 : 동일한 프로세스의 반복 실행
    - 왜 신뢰가 생기는데?
- 추적정 : 누가, 언제, 무엇을 배포했는지 기록 가능
- 빠른 롤백 : 문제 발생 시 즉시 이전 버전으로
    - 어떻게 롤백하는데?
    - 그럼 수동배포때는 왜 안됐는데?
- 작은 배포 단위: 위험 분산
    - 그럼 수동배포 때는?

## 3.4 CD 도입 배경 및 해결점

- **비즈니스 요구사항의 변화 해결 및 리드타임 단축**
    - MVP 검증 완료 → 실사용자 피드백 기반 빠른 개선 필요
    - 커뮤니티 플랫폼 특성상 사용자 요청사항에 대한 빠른 대응 필요
    - 경쟁 서비스 대비 기능 출시 속도가 경쟁력
- **기술적 성숙도 달성**
    - CI 파이프라인 안정화로 자동화된 품질 검증 체계 확립
    - 테스트 커버리지 확보로 배포 신뢰도 향상
- **조직 생산성 향상 목표**
    - 배포 작업에서 인프라 담당자 리소스가 절약 → 기능 개발에 집중
    - 작은 변경사항도 즉시 반영 가능
    - 야간/주말 배포 부담 해소

## 3.5 CD 도입 후 개선 목표

### CD + 빅뱅 배포

- 배포 자동화로 인적 오류 제거
- 배포 리드 타임: 이용자가 없는 새벽 고정시간까지 대기시간 → 15분 이내
- 배포 빈도: 주 1-2회 → 일 3-5회 가능
- 하지만 다운타임이 존재하므로 배포 시간대가 제약됨

---

# 4. Delivery vs. Deployment

## 4.1 배포 전략 선택: Continuous Deployment

저희 테이스팀은 빠른 배포와 개발 병목 최소화를 위해 Continuous Deployment(지속적 배포) 전략을 채택했습니다.

`main` 브랜치에 코드가 병합되면 별도의 수동 개입 없이 운영 환경까지 자동 배포됩니다.

## 4.2 채택 근거

1. 개발 효율 극대화: MVP 개발 이후 빠른 기능 추가와 핫픽스를 위해 승인 절차를 줄이고 개발 속도를 높이는게 유리하다고 판단했습니다.
2. PR 리뷰의 역할 확장: `main` 브랜치로의 PR 시 최소 2인 이상의 리뷰 승인을 필수로 설정하였습니다. 이는 Continuous Delivery에서 요구하는 '관리자의 최종 승인' 역할을 대체합니다.
코드 레벨에서 이미 배포 적합성 판단을 마칩니다.

## 4.3 CD 전략 유지를 위한 안전장치

Deployment 전략은 자동으로 Production서버에 배포되므로 안전장치가 필요합니다.

- 테스트 자동화: CI 단계에서 단위/통합 테스트를 강제하여 결함 있는 코드의 병합을 차단합니다. [CI링크]
- Staging 기반 배포 검증: 배포 직전 Develop 서버를 Staging 서버로 이용해 Smoke Test를 수행하여 인프라 및 환경 문제를 점검합니다.
- 즉각적인 롤백 체계: Github Actions의 각 Run에서 생성된 아티팩트를 활용합니다. 배포 장애 발생 시, 이미 빌드 및 검증이 완료된 이전 안정화 버전의 아티팩트를 즉시 재배포함으로써 빌드 시간 없이 5분 내외로 서비스를 복구합니다.

## 4.4 향후 로드맵

추후 서비스 규모가 확장되어 인프라가 복잡해지거나(K8s 도입 등), 기능 개발이 마무리되는 시점에 배포 통제가 필요해지는 시점에는 Continuous Delivery 방식으로 전환을 고려하고있습니다.

상세한 내용은 해당 문서 하단에 따로 작성했습니다.

[argo CD 이동]

---

# 5. Staging 서버 운영 전략

## 5.1 Staging 서버

현재 MVP 출시 후 실사용자가 유입됨에 따라, Production 환경의 안정성을 최우선으로 합니다. **Production 환경의 무결성**은 서비스 신뢰도와 직결되는 핵심 요소가 되었습니다. 따라서 모든 코드는 운영 서버와 동일한 아키텍처에서 검증된 후 배포되어야 합니다. 현재 예산 절감을 위해 **하나의 인스턴스를 평상시에는 Dev 서버로, 배포 시에는 Staging 서버로 전환**하여 운영합니다.

## 5.2 환경 구성 및 역할

| **환경** | **브랜치** | **역할** | **비고** |
| --- | --- | --- | --- |
| **Production** | `main` | 실제 서비스 운영 | 엄격한 검증 후 배포 |
| **Dev / Staging** | `develop` | 평상시: 개발 서버 / 배포 전: Staging 서버 | 배포 사이클에 따라 모드 전환 |

## 5.3 Staging의 필요성 및 장단점

### 5.3.1 필요성

- 운영 환경과의 동질성: 로컬 개발 환경에서 발견하기 어려운 인프라 설정(Network, 환경변수 등) 오류를 배포 전에 차단합니다.
- Smoke Test 수행: 서비스의 주요 로직이 실제 운영 DB와 유사한 환경에서 정상 작동하는지 최종 확인합니다.
- 배포 리스크 최소화: 사용자 유입이 있기 때문에 서비스 중단 및 런타임 에러를 방지합니다.

### 5.3.2 장점

- 환경일치: Production과 동일한 사양/설정의 서버에서 테스트하므로 서비스 중단 확률이 낮아집니다.
- QA 신뢰도: 실제 배포될 코드만을 대상으로 테스트하므로 결과에 대한 확신을 가질 수 있습니다.

### 5.3.3 단점 및 극복 방안 (Trade-off)

**Staging 단계의 단점**

- 비용 증가

    서버 운영, 데이터 복제, 유지보수 등 추가적인 비용이 발생합니다. 하지만 저희는 Develop 서버를 Staging으로 이용하기 때문에 추가적인 비용은 발생하지 않습니다.

- 시간 소요(리드 타임 증가)

    배포에 시간이 Staging을 테스트하고 검증하는 과정으로 배포 시간이 길어지고 리드타임이 증가할 수 있습니다.

    그렇지만 실사용자를 받고있는 상황에서 서비스 중단 리스크가 시간 소요보다 훨씬 크다고 판단했습니다.

    또한 핵심 기능 위주의 **Smoke Test**로 검증 시간을 최적화합니다.


**Develop을 Staging으로 사용했을 때의 단점**

- 개발 중단

    Develop 브랜치에서 main 브랜치로 PR이 진행되고 merge 직후까지 개발 서버 사용이 힘들어집니다.

    - 저희는 소규모 단위로 3명의 풀스택 인원이 각자 QA를 담당합니다.  단위 기능을 개발한 뒤 Production에 배포할 때에는 모든 인원이 에러나 롤백에 대비해야하기 때문에 개발 서버로 사용이 힘들어도 문제가 없습니다.
- 데이터 관리의 어려움

    데이터베이스 상태를 점검하고, Staging과 Develop의 스키마를 분리해 해결합니다.

### 5.3.3 Staging 스펙

- 상세
    - main은 prod에 배포, develop은 dev에 배포.
    - github environments 기능 활용하여 환경 별로 다른 변수와 시크릿 활용
    - prod와 dev는 서로 다른 aws 서브넷 사용
    - dev에서도 prod와 같은 아키텍처를 갖지만 구성 인스턴스의 스펙을 저렴하게
    - 예시로 vcpu 수는 같고 메모리의 크기는 두 배 차이나는 인스턴스를 비교해보겠습니다.
        - prod는 c7i-flex.large 단일 인스턴스이고 dev는 t3.small이라고 가정할 때
        - 서울(ap-northeast-2) 리전, Linux/Unix **온디맨드** 기준으로 **`c7i-flex.large`**는 시간당 $0.0958, **`t3.small`**은 시간당 $0.0260
            - 0.0260/0.0958 = 약 27%
            - dev 환경의 운영 비용은 prod의 약 1/4

---

# 6. 무중단 배포

## 6.1 무중단 배포 도입 배경

현재 테이스팀 서비스에서는 1 ~ 2분의 다운타임이 발생합니다. 프론트는 React와 Caddy를 이용해 정적배포를 진행하고있고, FastAPI는 모델 요청을 미리 DB에 저장해놓기 때문에 중단배포를 진행해도 무관합니다. 하지만 SpringBoot Backend 서버에서 문제가 발생합니다.

- 비즈니스 신뢰도 및 이탈율
MVP 단계에서 많은 테스트를 진행했지만 실제로 어떤 상황이 발생할지 예상할 수 없습니다.실시간 사용자가 몰리는 상황(점심시간, 저녁시간)에서 결함이 발생하게 되어 핫픽스를 진행하게 된다면 다운타임의 1~2분은 치명적이라고 생각됩니다.
이는 초기 서비스 단계에서 사용자 이탈의 직접적인 원인이 되기 때문입니다.
- 운영의 제약

    치명적인 서비스 중단 시간을 피하기 위해서 트래픽이 적은 새벽 시간대에만 배포해야 하는 제약이 생긴다면, 빠른 피드백 반영과 핫픽스 대응을 목표로하는 테이스팀의 목적과 달라지게됩니다.

- 롤백 시간 감소

    무중단 배포를 사용하게되면 최소 2대이상의 애플리케이션을 구동하게되고 운영을 진행하면서 각자의 방법으로 빠르게 이전 버전으로 롤백할 수 있게됩니다.


따라서 짧은 시간이지만 초기 결함이 많이 생기고 빠른 피드백과 핫픽스 대응을 위해 무중단 배포를 도입하려고합니다.

## 6.2 배포 방식 비교

| **전략** | **다운타임** | **롤백 속도** | **리소스** | **복잡도** |
| --- | --- | --- | --- | --- |
| **Rolling** | 없음 | 중간 | 중간 | 중간 |
| **Blue-Green** | 없음 | 즉시 | 높음 | 중간 |
| **Canary** | 없음 | 빠름 | 중간 | 높음 |

### 6.2.1 Rolling 배포

Rolling 배포는 인스턴스를 순차적으로 하나씩 새 버전으로 교체하는 방식입니다.

**장점:**

- 추가 인프라 비용이 적음 (기존 리소스 활용)
- 점진적 배포로 문제 조기 발견 가능
- 구현 복잡도가 상대적으로 낮음

**단점:**

- 배포 중 v1과 v2가 공존 → API 호환성 관리 필요
- 롤백 시 역순으로 다시 배포해야 함 (시간 소요)
- 배포 완료까지 시간이 오래 걸림
- 배포 중 트래픽 불균형 발생 가능

### 6.2.2 Blue-Green 배포

현재 환경(Blue)와 동일한 새 환경(Green)을 구성 후, 트래픽을 한 번에 전환

**장점:**

- 즉시 롤백 가능 (트래픽만 다시 Blue로 전환)
- 배포 전 새 환경을 충분히 테스트 가능
- v1/v2 공존 문제 없음 (한 번에 전환)

**단점:**

- 인프라 비용 2배 (동일한 환경을 2세트 유지)
- 데이터베이스 스키마 변경 시 복잡해짐
- 환경 구성의 동기화 관리 필요

### 6.2.3 Canary 배포

새 버전을 소수의 인스턴스에만 먼저 배포하고, 트래픽을 점진적으로 이동

**장점:**

- 실제 트래픽으로 새 버전 검증 가능
- 문제 발생 시 영향 범위가 작음 (일부 사용자만)
- A/B 테스트와 결합 가능

**단점:**

- 구현 복잡도가 높음 (트래픽 분배, 메트릭 수집, 자동 판단 로직)
- 정교한 모니터링 시스템 필요
- 트래픽이 적은 서비스에서는 유의미한 검증이 어려움

## 6.3 Blue-Green 배포 선택

현재의 인프라 사양과 서비스 특성을 고려했을 때, 포트 스위칭을 이용한 Blue-Green 배포가 가장 간단한 구현으로 확실한 무중단 배포 방식이라고 판단했습니다.

### 6.3.1 선택 배경: 자원의 효율성과 안전성

저희가 사용 중인 c7i-flex.large(4GB RAM) 인스턴스는 한 대의 서버 내에서 두 개의 SpringBoot 애플리케이션을 동시에 운용하기 충분한 성능을 보유하고있습니다.

- 성능적 근거

    Spring Boot 애플리케이션 1개 구동 시 기본 1.4GB, 최대 부하 시에도 2.0GB의 메모리만 점유합니다.

    - 서버 전체 메모리가 4GB이므로, Blue(운영 중)와 Green(배포 중) 두 개의 인스턴스를 동시에 띄워도 약 1.9GB(65%) 수준에서 안정적인 스위칭이 가능합니다.
    - 실제 부하 테스트 결과, 동시 접속자 1,200명까지 수용했음에도 최대 2.5GB로, 메모리가 남는 모습을 보여줬습니다.

**메모리 사용량 및 결과 요약**

| 작업 | 메모리 요구량 | 비고 |
| --- | --- | --- |
| Spring Boot (운영) | ~512MB | JVM Heap + Metaspace |
| Spring Boot (운영) | ~512MB | JVM Heap + Metaspace |
| FastAPI (운영) | ~200MB | Python 프로세스(간헐적) |
| Caddy | ~50MB | 정적 파일 서빙 |
| MySQL | ~200MB | MySQL 데몬 |
| 시스템 예약 | ~500MB | OS, SSH 등 |
| **유휴 총 필요 메모리** | **~1.9GB** |  |
| 빌드 작업 | 메모리 요구량 | 비고 |
| Gradle 빌드 등 | ~1.2GB | 컴파일, 테스트, JAR 생성 |
| **빌드 진행 시 필요 메모리** | **~3.2GB** | 유휴 + 빌드 |
| 부하테스트 | 메모리 요구량 | 비고 |
| 1,000명 | ~600GB |  |
| **부하테스트 시 필요 메모리** | **~2.5GB** | 유휴 + 부하테스트 |

<details>
<summary>SpringBoot 서버 2대 부하테스트 내용</summary>
<div markdown="1">


- SpringBoot 서버 2대 부하테스트 내용


    | 항목 | 값 |
    | --- | --- |
    | 도구 | k6 |
    | 테스트 환경 | Docker 컨테이너 (3.5GB 메모리 제한) |
    | 구성 | Spring Boot * 2 + Nginx + MySQL + FastAPI |
    | 읽기:쓰기 비율 | 8:2 (리뷰 서비스 예상 패턴 반영) |
    | 쓰기 요청 페이로드 | 1.5MB (평균 음식 사진 용량 기준) |
    | 테스트 시간 | 6분 |
    | 최대 VUs | 1,000명 |

     
     <img width="1840" height="1191" alt="스크린샷 2026-01-12 16 38 54" src="https://github.com/user-attachments/assets/6e1ac386-9aa4-4489-8cd4-c8917151c788" />


    유휴상태 메모리: 1.1GB (+ 500MB 시스템)

    1,200명 부하 유지 메모리: 1.7GB (+ 500MB 시스템)

</div>
</details>

결과: SpringBoot 서버 2대(Blue-운영중, Green-배포중) 유지하면서 1,200명의 부하를 넣게되면 2.5G의 메모리를 사용하게 됩니다. 이건 c7i.-flex.large(4GB)의 35%의 메모리 여유분을 가질 수 있습니다.

### 6.3.2 Blue-Green의 단점 및 극복 방안

**메모리 부족**

- **단점:** 배포 시 Blue/Green 버전 동시 구동으로 인한 메모리 부족(OOM) 가능성.
- **현재 상황:** 현재 **c7i-flex.large(4GB)** 환경에서 Spring 부트 앱은 피크 시에도 2GB를 점유합니다. 두 버전을 합쳐도 **2.5GB** 수준으로, OS 및 기타 프로세스를 위한 1.5GB의 여유 공간이 존재합니다.

**DB 스키마 불일치**

- **단점:** 신구 버전 간 DB 스키마 불일치로 인한 에러 발생.
- **현재 상황:** 현재 초기 서비스 단계에서는 DB 구조를 변경하는 경우보다 **신규 컬럼 추가나 기능 확장** 중심의 배포가 대다수입니다. 그런 상황이 생기게되면 새벽에 임시점검을 진행합니다.

**스크립트 작성**

- **단점:** 포트 충돌 및 세션 불일치로 인한 사용자 경험 저하.
- **현재 상황:** 한 대의 인스턴스 내에서 8080/8081 포트를 스위칭하는 쉘 스크립트를 이용하고, 추후 Docker 컨테이너 기반으로 운영할 경우 포트 충돌 리스크를 원천적으로 격리할 수 있습니다.

**세션 문제**

- **단점:** 두 개의 애플리케이션이 실행되기 때문에 세션문제가 발생.
- **현재 상황:** 현재 테이스팀은 OAuth를 이용한 **JWT(JSON Web Token) 기반의 Stateless 인증** 방식을 채택하고 있습니다. 서버에 세션을 저장하지 않으므로, Blue에서 Green으로 트래픽이 전환되어도 사용자는 재로그인 없이 서비스를 그대로 이용할 수 있습니다.

**스크립트 공수**

- **단점:** CI/CD 파이프라인 및 무중단 스크립트 구축 공수 부담.
- **현재상황:** 초기에 파이프라인을 구축하는 비용은 발생하지만, 이를 통해 얻는 '안전한 롤백'과 '낮 시간대 자유로운 핫픽스'의 가치가 훨씬 큽니다. 1~2분의 다운타임 동안 발생하는 사용자 이탈 비용과 운영진의 심리적 부담을 고려할 때, 무중단 배포 도입은 반드시 필요한 투자입니다.

---

# 7. 롤백 전략

저희 테이스팀은 장애 발생 시 '선 복구, 후 원인 파악' 원칙을 준수합니다.

결함이 발견된다면 신규 빌드 과정 없이, 가장 최근에 검증이 완료된 아티팩트를 재사용하여 5분 이내에 서비스를 정상화하는 것을 목표로합니다. 롤백 여부는 즉각적인 대응을 위해 담당자 1인 이상이 판단하에 조치를 취한 후 보고 체계를 권장합니다.

## 7.1 아티팩트 재배포 방식 사용

현재 별도의 컨테이너 환경(Docker)을 운용하지 않으므로, GitHub Actions 실행 시 생성된 아티팩트를 활용하여 롤백을 수행합니다.

- 보관 정책
    - 이유: Github Free 계정의 저장 공간(500MB)을 효율적으로 사용하기 위해 아티팩트 보관 주기를 7일로 설정했습니다. 이는 기능 단위의 잦은 배포가 일어나는 현재 프로젝트 단계에서 최신 안정 버전을 확보하기에 충분한 기간입니다.
    - 추후 계획: 배포 주기가 길어지고 프로젝트가 안정화되는 시점에는 보관 주기를 늘릴 계획입니다.
- 신뢰성
    - 이유: 롤백 시 사용하는 아티팩트는 이미 이전 배포에서 검증이 완료된 결과물이므로, 복구 과정에서 발생할 수 있는 변수를 최소화합니다.
    - 추후 계획: 도커 도입하게된다면 이미지 저장소로 옮길 계획입니다.

## 7.2 롤백 프로세스

1. 장애 탐지: Smoke Test 및 통합 테스트 단계에서 미처 발견되지 못한 결함이 운영 환경에서 탐지되는 경우
2. 롤백 결정: 담당자 간 즉각적인 소통 후 롤백 결정
3. 실행: GitHub Actions 워크플로우를 통해 이전에 성공한 Run의 아티팩트를 Production 서버에 즉시 재배포
4. 사후 분석: 서비스 복구 완료 후, 원인이 된 코드를 분석하고 Hotfix를 통해 근본적인 문제 해결

## 7.3 롤백 워크플로우

<details>
<summary>Backend 롤백 워크플로우</summary>
<div markdown="1">

```
name: Backend Rollback

on:
  workflow_dispatch:
    inputs:
      run_id:
        description: '롤백할 과거 성공한 CI Run ID (Actions 목록에서 확인)'
        required: true
        type: string
      artifact_sha:
        description: '롤백할 아티팩트의 SHA 값 (예: backend-jar-뒤의 문자열)'
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      # 1. 특정 Run ID로부터 기존 CI에서 저장한 아티팩트 다운로드
      - name: Download Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-jar-${{ github.event.inputs.artifact_sha }}
          run-id: ${{ github.event.inputs.run_id }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          path: ./rollback-temp

      # 2. 서버로 안정화된 JAR 전송
      - name: Transfer Stabilized JAR to Production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          source: "./rollback-temp/*.jar"
          target: "/home/${{ secrets.PROD_USERNAME }}/backend"
          strip_components: 1 # ./rollback-temp 폴더 구조 제외하고 파일만 전송

      # 3. 무중단 배포 스크립트 실행 (단순 재시작 대신 Blue-Green 로직 호출)
      - name: Execute Blue-Green Rollback
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          script: |
            # 전송된 JAR 파일 확인
            JAR_NAME=$(ls -t /home/${{ secrets.PROD_USERNAME }}/backend/temp/*.jar | head -1)
            DEPLOY_SCRIPT="/home/${{ secrets.PROD_USERNAME }}/deploy/deploy.sh"
            
            # 스크립트 실행 권한 부여 및 무중단 롤백 진행
            chmod +x $DEPLOY_SCRIPT
            $DEPLOY_SCRIPT $JAR_NAME

      # 4. 롤백 결과 알림 (Discord 알림 활용)
      - name: Notify Rollback Result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Backend Rollback ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Rollback Run ID:** ${{ github.event.inputs.run_id }}
            **Artifact SHA:** ${{ github.event.inputs.artifact_sha }}
            **Executor:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</div>
</details>

<details>
<summary>Frontend 롤백 워크플로우</summary>
<div markdown="1">

```
name: Frontend Rollback

on:
  workflow_dispatch:
    inputs:
      run_id:
        description: '롤백할 과거 성공한 CI Run ID'
        required: true
        type: string
      artifact_name:
        description: '롤백할 아티팩트 이름 (예: frontend-dist-sha값)'
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      # 1. 특정 Run ID로부터 빌드된 정적 파일(dist.zip 등) 다운로드
      - name: Download Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ github.event.inputs.artifact_name }}
          run-id: ${{ github.event.inputs.run_id }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          path: ./rollback-temp

      # 2. 서버의 임시 디렉토리로 정적 파일 전송
      - name: Transfer Static Files to Production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          source: "./rollback-temp/*"
          target: "/home/${{ secrets.PROD_USERNAME }}/frontend-rollback"
          strip_components: 1

      # 3. 정적 파일 교체 및 웹 서버 반영
      - name: Switch Frontend Files
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          script: |
            # 1. 운영 경로와 백업 경로 설정
            WEB_ROOT="/var/www/frontend" # 실제 서비스 중인 경로
            TEMP_DIR="/home/${{ secrets.PROD_USERNAME }}/frontend-rollback"
            
            # 2. 기존 파일 백업 (선택 사항) 및 교체
            # sudo가 필요한 경우를 대비해 sudo 권한이 필요할 수 있습니다.
            sudo rm -rf $WEB_ROOT/*
            sudo cp -r $TEMP_DIR/* $WEB_ROOT/
            
            # 3. 웹 서버 캐시 초기화 또는 재시작 (Caddy/Nginx)
            # Caddy의 경우 정적 파일 변경은 즉시 반영되지만, 안전을 위해 reload 할 수 있습니다.
            sudo caddy reload --config /etc/caddy/Caddyfile
            
            # 4. 임시 파일 삭제
            rm -rf $TEMP_DIR/*
            echo "Frontend rollback to ${{ github.event.inputs.artifact_name }} completed."

      # 4. 결과 알림
      - name: Notify Rollback Result
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Frontend Rollback ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Target Artifact:** ${{ github.event.inputs.artifact_name }}
            **Executor:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</div>
</details>

<details>
<summary>AI 롤백 워크플로우</summary>
<div markdown="1">

```
name: FastAPI Rollback

on:
  workflow_dispatch:
    inputs:
      run_id:
        description: '롤백할 과거 성공한 CI Run ID'
        required: true
        type: string
      artifact_sha:
        description: '롤백할 아티팩트 SHA'
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      # 1. 과거 아티팩트 다운로드
      - name: Download Past Artifact
        uses: actions/download-artifact@v4
        with:
          name: fastapi-app-${{ github.event.inputs.artifact_sha }}
          run_id: ${{ github.event.inputs.run_id }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          path: ./rollback-temp

      # 2. 서버로 전송
      - name: Transfer Past Code to Production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          source: "./rollback-temp/*"
          target: "/home/${{ secrets.PROD_USERNAME }}/ai"
          strip_components: 1

      # 3. 프로세스 재시작 (단순 덮어쓰기 및 재실행)
      - name: Restart FastAPI Application
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          script: |
            cd /home/${{ secrets.PROD_USERNAME }}/ai
            
            # 1. 기존 FastAPI 프로세스 종료 (포트 8000 기준)
            echo "Stopping existing FastAPI process..."
            fuser -k 8000/tcp || true
            
            # 2. 의존성 재설치 (롤백 버전의 환경 유지)
            source venv/bin/activate
            pip install -r requirements.txt
            
            # 3. 새 프로세스 실행
            echo "Starting FastAPI with rolled back version..."
            nohup uvicorn main:app --host 0.0.0.0 --port 8000 > nohup.out 2>&1 &
            
            # 4. 간단한 확인
            sleep 3
            if ps -ef | grep -v grep | grep uvicorn > /dev/null
            then
              echo "FastAPI Rollback Success!"
            else
              echo "FastAPI Rollback Failed!"
              exit 1
            fi

      # 4. 결과 알림
      - name: Notify Rollback Result
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "FastAPI Rollback ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Artifact:** ${{ github.event.inputs.artifact_sha }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</div>
</details>

---

# 8. CD 파이프라인 다이어그램

```
[Developer]
      |
      | 1. PR 생성 (to develop / main)
      v
[GitHub Actions CI: Full-Check]
      |
      |--- [환경 설정 / 빌드 / 테스트 / 정적 분석]
      |\\
      | \\__(실패 시) PR 병합 차단 및 피드백
      |
      v
[Artifact 저장 (7일)]
      |
      | 2. PR 승인 및 Merge (to main)
      |
      v
[CD Step 1: Staging 배포] <-----+ (저장된 Artifact 사용)
      |  (Dev 서버를 Staging 모드로 전환)
      v
[Smoke Test & QA (자동/수동)]
      |\\
      | \\__(결함 발견 시) 배포 중단 및 Hotfix
      v
[CD Step 2: Production 배포] <-----+ (저장된 Artifact 사용)
      |  (실제 운영 서버 반영)
      |
      v
[배포 완료 및 모니터링]
      |\\
      | \\__(장애 발생 시) [Rollback 워크플로우] 가동
      v
    [성공]
```

---

# 9. 워크플로우

**백엔드 워크플로우**

- jar 파일을 전송
- 무중단 스크립트 실행

<details>
<summary>Backend 워크플로우</summary>
<div markdown="1">

```
name: Backend CD - Production Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # 1. 빌드 산출물 다운로드 (CI 단계에서 업로드한 파일)
      - name: Download Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: ./deploy-temp

      # 2. 운영 서버로 JAR 전송
      - name: Transfer JAR to Production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          source: "./deploy-temp/*.jar"
          target: "/home/${{ secrets.PROD_USERNAME }}//backend/temp" # 임시 폴더로 전송
          strip_components: 1

      # 3. 무중단 배포 스크립트 실행 (핵심 수정 부분)
      - name: Execute Blue-Green Deployment
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          script: |
            # JAR 파일명 추출 및 경로 설정
            JAR_NAME=$(ls -t /home/${{ secrets.PROD_USERNAME }}/backend/temp/*.jar | head -1)
            DEPLOY_SCRIPT="/home/${{ secrets.PROD_USERNAME }}/deploy/deploy.sh"
            
            # 스크립트 실행 권한 부여
            chmod +x $DEPLOY_SCRIPT
            
            # 무중단 배포 스크립트 호출 (신규 JAR 경로를 인자로 전달)
            # 예: ./deploy.sh /home/ubuntu/backend/temp/app-v1.jar
            $DEPLOY_SCRIPT $JAR_NAME

      # 4. 배포 결과 알림 (Discord)
      - name: Notify Deployment Result
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Backend Deployment ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** main
            **Commit:** ${{ github.sha }}
            **Environment:** Production
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</div>
</details>
<br>

**프론트엔드 워크플로우**

- frontend의 dist 폴더를 전송
- 파일을 하나씩 복사하는게 아닌 mv를 이용한 원자적 교체(Atomic Swap)를 진행

<details>
<summary>Front 워크플로우</summary>
<div markdown="1">

```
name: Frontend CD - Production Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # 1. 빌드 산출물(dist) 다운로드
      - name: Download Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: frontend-dist-${{ github.sha }}
          path: ./dist

      # 2. 운영 서버로 dist 폴더 전송
      - name: Transfer Dist to Production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          source: "./dist/*"
          target: "/home/${{ secrets.PROD_USERNAME }}/frontend/temp" # 임시 폴더
          strip_components: 1

      # 3. 정적 파일 교체 스크립트 실행
      - name: Atomic Swap Static Files
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          script: |
            FRONTEND_DIR="/home/${{ secrets.PROD_USERNAME }}/frontend"
            
            # 기존 dist가 있다면 백업(이름 변경)하고 새 dist를 배치
            rm -rf $FRONTEND_DIR/dist_old
            [ -d "$FRONTEND_DIR/dist" ] && mv $FRONTEND_DIR/dist $FRONTEND_DIR/dist_old
            
            mv $FRONTEND_DIR/temp $FRONTEND_DIR/dist
            
            # Caddy 설정이 dist 폴더를 보고 있다면 별도 reload 없이 즉시 반영됨
            echo "React 배포가 완료되었습니다."

      # 4. 결과 알림 (Discord)
      - name: Notify
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Frontend Deployment ${{ job.status }}"
```

</div>
</details>
<br>

**AI 워크플로우**

- Python은 소스 코드 자체를 실행하기 때문에 CI에서 결과파일만 Artifact에 저장하고있음
- 따라서 CD에서도 직접 코드 전송

<details>
<summary>AI 워크플로우</summary>
<div markdown="1">

```
name: AI CD - Production Deploy

on:
  push:
    branches:
      - main  # main 브랜치에 코드가 합쳐질 때 실행

jobs:
  deploy:
    runs-on: ubuntu-latest
    # CI가 성공했을 때만 실행되도록 하려면 아래 주석을 해제하고 CI 워크플로우 이름을 적으세요
    # needs: full-check 

    steps:
      # 1. 최신 소스 코드 가져오기
      - name: Checkout source code
        uses: actions/checkout@v4

      # 2. 운영 서버로 소스 전송 (최적화 버전)
      - name: Transfer Source to Production
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          source: "./*"
          target: "/home/${{ secrets.PROD_USERNAME }}/fastapi-app"
          rm: true  # 전송 전 target 폴더의 기존 파일들을 삭제하여 찌꺼기 방지
          strip_components: 0
          # 운영 환경에 필요 없는 파일은 제외하여 전송 속도 향상
          exclude: |
            .git
            .github
            tests
            .pytest_cache
            htmlcov
            .gitignore
            *.pyc
            __pycache__

      # 3. 서버 내에서 프로세스 재시작
      - name: Restart FastAPI Application
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_KEY }}
          port: ${{ secrets.PROD_PORT || 22 }}
          script: |
            cd /home/${{ secrets.PROD_USERNAME }}/fastapi-app
            
            # 1. 기존 프로세스 종료 (8000 포트 점유 중인 앱 확인)
            OLD_PID=$(lsof -t -i :8000)
            if [ ! -z "$OLD_PID" ]; then
                echo "기존 FastAPI 프로세스(PID: $OLD_PID)를 종료합니다."
                kill -15 $OLD_PID
                sleep 2
            fi
            
            # 2. 가상환경 활성화 및 의존성 업데이트
            # 서버에 venv가 이미 설치되어 있다고 가정합니다.
            if [ -d "venv" ]; then
                source venv/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
            else
                echo "가상환경(venv)을 찾을 수 없습니다. 서버 설정을 확인하세요."
                exit 1
            fi
            
            # 3. 서비스 실행 (백그라운드)
            # main:app 부분은 실제 진입점 파일명에 맞춰 수정하세요.
            nohup uvicorn main:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &
            
            echo "FastAPI 배포 및 재시작이 완료되었습니다."

      # 4. 배포 결과 알림 (Discord)
      - name: Notify Deployment Result
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "AI(FastAPI) Deployment ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** main
            **Commit:** ${{ github.sha }}
            **Environment:** Production
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</div>
</details>

---

# 10. 기타 고려사항

## 추후 변경사항 및 도입 시점

- kubernetese 도입 시 argoCD같은 CD 툴 사용
- jenkins 도입
