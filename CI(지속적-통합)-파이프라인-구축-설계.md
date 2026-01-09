# CI 파이프라인 구축 설계

## 목차

1. [CI 도입의 필요성 (Why)](#1-ci-도입의-필요성-why)
    - 1.1 [CI 도입 배경](#11-ci-도입-배경)
    - 1.2 [현재 개발 단계에서의 필요성](#12-현재-개발-단계에서의-필요성)
    - 1.3 [기대 효과](#13-기대-효과)
2. [CI 도구 선택 및 선택 이유](#2-ci-도구-선택-및-선택-이유)
    - 2.1 [선택한 CI 도구](#21-선택한-ci-도구-및-보조-도구)
    - 2.2 [GitHub Actions 선택 이유](#22-github-actions-선택-이유)
    - 2.3 [SonarCloud 선택 이유](#23-sonarcloud-선택-이유)
    - 2.4 [CI 도구 비교](#24-ci-도구-비교)
3. [CI 파이프라인 설계](#3-ci-파이프라인-설계)
    - 3.1 [전체 파이프라인 개요](#31-전체-파이프라인-개요)
    - 3.2 [파이프라인 단계 정의](#32-파이프라인-단계-정의)
    - 3.3 [브랜치 전략 및 CI 트리거 정책](#33-브랜치-전략-및-ci-트리거-정책)
4. [CI 파이프라인 구성 명세](#4-ci-파이프라인-구성-명세)
    - 4.1 [CI 설정 파일 개요](#41-ci-설정-파일-개요)
    - 4.2 [단계별 구성 요소 명세](#42-단계별-구성-요소-명세)
    - 4.3 [테스트 및 품질 기준](#43-테스트-및-품질-기준)
    - 4.4 [산출물 관리 정책](#44-산출물-관리-정책)
    - 4.5 [CI 결과 활용 방안](#45-ci-결과-활용-방안)
5. [CI 파이프라인 다이어그램](#5-ci-파이프라인-다이어그램)
    - 5.1 [전체 흐름 다이어그램](#51-전체-흐름-다이어그램-논리적-순서)
    - 5.2 [다이어그램 설명](#52-다이어그램-설명)
    - 5.3 [설계 의도](#53-설계-의도)
6. [GitHub Actions 워크플로우 예시](#6-github-actions-워크플로우-예시)
    - 6.1 [빌드 캐싱 전략](#61-빌드-캐싱-전략)
    - 6.2 [Frontend 워크플로우](#62-frontend-워크플로우)
    - 6.3 [Backend 워크플로우](#63-backend-워크플로우)
    - 6.4 [AI 워크플로우](#64-ai-워크플로우)
7. [문서 범위 및 적용 범위](#7-문서-범위-및-적용-범위)

---

## 1. CI 도입의 필요성 (Why)

### 1.1 CI 도입 배경

Stage 1에서 분석한 Big Bang 배포 방식은 **"배포 시점에 최초로 문제가 발견되는 구조"**라는 근본적 한계를 가지고 있습니다. 빌드 실패, 의존성 충돌, 환경 차이로 인한 실행 오류가 운영 서버에서 배포를 시도하는 순간에야 드러나며, 이 시점에서의 오류 대응은 다운타임 연장과 긴급 롤백으로 이어집니다.

CI는 이 문제를 **검증 시점을 앞당기는 방식**으로 해결합니다. 코드가 저장소에 푸시되는 시점마다 자동으로 빌드와 테스트를 수행함으로써, 배포 이전에 통합 오류를 탐지하고 차단할 수 있습니다.

### 1.2 현재 개발 단계에서의 필요성

MVP 단계에서는 핵심 기능 구현에 집중하며 코드 변경 빈도가 낮았습니다. 한 명이 한 기능을 완성한 뒤 다음 기능으로 넘어가는 순차적 흐름이었기 때문에, 수동 검증으로도 품질 관리가 가능했습니다.

현재는 상황이 다릅니다.

- 핵심 기능 구현이 완료되어 **단위 기능 개발이 병렬로 진행**되고 있음
- 3명의 백엔드 개발자가 각자 다른 기능을 동시에 개발·푸시하는 구조
- 코드 변경 빈도가 증가하면서 **수동 검증의 일관성을 유지하기 어려워짐**

문제는 **검증 없이 통합되는 코드가 늘어난다**는 점입니다.

- 개발자 A가 푸시한 코드가 빌드는 되지만, 개발자 B의 기능과 함께 동작할 때 오류를 일으킬 수 있음
- 각자 로컬에서는 정상 동작하지만, 통합 환경에서는 의존성 순서나 설정 차이로 실패할 수 있음
- 바쁜 일정 속에서 "일단 푸시하고 나중에 확인"하는 패턴이 반복되면 품질 기준이 흐려짐

CI는 이 문제를 **코드 푸시마다 동일한 기준으로 자동 검증을 강제**하는 방식으로 해결합니다. 개인의 주의력이나 시간 여유에 의존하지 않고, 시스템이 일관된 품질 기준을 적용합니다.

### 1.3 기대 효과

| 현재 (수동 검증) | CI 도입 후 |
| --- | --- |
| 배포 시점에 빌드 오류 발견 | 푸시 시점에 빌드 오류 차단 |
| 테스트 실행 여부가 개인 판단에 의존 | 모든 푸시에 테스트 자동 실행 |
| 보안 취약점 및 코드 스멜 방치 | SAST를 통한 실시간 보안 검증 및 기술 부채 관리 |
| 코드 스타일 불일치 누적 | 정적 분석으로 일관성 강제 |
| 오류 원인 추적에 시간 소요 | 어떤 커밋에서 문제가 발생했는지 즉시 파악 |

---

## 2. CI 도구 선택 및 선택 이유

### 2.1 선택한 CI 도구 및 보조 도구

- **CI 플랫폼**: GitHub Actions
- **SAST/코드 품질 분석**: SonarCloud

### 2.2 GitHub Actions 선택 이유

본 프로젝트는 현재 GitHub를 코드 저장소로 사용하고 있으므로, **추가 인프라 구축 없이 저장소와 CI를 직접 연계**할 수 있는 GitHub Actions를 선택하였습니다. 별도의 CI 서버(Jenkins 등)를 운영할 필요가 없어 **초기 설정 및 유지보수 비용이 낮다**는 장점도 있습니다.

또한 Pull Request 및 브랜치 보호 규칙과 자연스럽게 연동되어, **코드 병합 이전에 자동 검증이 이루어지는 구조**를 구성하기 용이합니다. YAML 기반 설정을 통해 파이프라인 구조를 명확하게 표현할 수 있어, 팀의 현재 개발 단계와 요구사항에 가장 적합한 선택이라고 판단하였습니다.

### 2.3 SonarCloud 선택 이유

단순한 Lint를 넘어선 **보안 및 품질 관리**를 위해 SonarCloud를 도입합니다.

**선택 근거:**

- **보안 내재화(Shift-Left Security)**: 코드 작성 단계에서 보안 취약점(SQL Injection, 하드코딩된 비밀번호 등)을 조기 발견
- **비용 효율성**: 본 프로젝트는 퍼블릭 저장소를 사용하므로, SonarCloud 정책에 따라 **완전 무료**로 활용 가능
- **GitHub 연동성**: Pull Request에 분석 결과가 자동으로 코멘트로 등록되어 리뷰어의 판단을 지원
- **품질 메트릭 시각화**: 코드 중복률, 복잡도, 테스트 커버리지를 종합적으로 관리하여 기술 부채 누적 방지

**SonarCloud가 Lint와 다른 점:**

- Lint는 **코드 스타일과 기본 문법 오류**를 빠르게 탐지 (10~30초)
- SonarCloud는 **보안 취약점, 버그 패턴, 코드 스멜, 테스트 커버리지**를 종합 분석 (1~3분)
- 따라서 Lint는 Fail-Fast 단계에 배치하고, SonarCloud는 품질 게이트로서 마지막에 배치

### 2.4 CI 도구 비교

| 항목 | GitHub Actions | Jenkins | GitLab CI |
| --- | --- | --- | --- |
| 저장소 연계 | GitHub와 완전 통합 | 플러그인 필요 | GitLab과 완전 통합 |
| 초기 구축 비용 | 매우 낮음 | 높음 (서버 필요) | 낮음 |
| 유지보수 부담 | 거의 없음 | 높음 (서버/플러그인 관리) | 중간 |
| 설정 방식 | YAML 기반 | Jenkinsfile (Groovy) | YAML 기반 |
| 확장성/유연성 | 중간 | 매우 높음 | 높음 |
| 프로젝트 적합성 | **높음** | 과도함 | 저장소 미사용으로 부적합 |
| 무료 한도 | 월 2,000분 | - | 월 400분 |
| 프로젝트 적합성 | $0.008 / 분 |- | 약 $29/사용자·월(연간 청구) |

### 2.5 Github Actions 요금 및 사용량 예측

추후 Public Repository를 Private Repository으로 옮기게 된다면 Github Actions의 요금이 부과되기 시작합니다.

- feature/* : 2분 x 10회/일 = 20분/일
- develop : 7분 x 5회/일 = 35분/일
- main : 7분 x 2회/일 = 14분/일
- 일간 합계: 약 69분/일
- 월간 합계: 약 1500분/월

GitHub Actions는 월 2,000분까지 무료 사용이 가능하기 때문에 현재 파이프라인 규모에서 무료 한도로 충분히 운영이 가능합니다.

<br>

본 프로젝트는 MVP 단계에 해당하므로, 복잡한 커스터마이징보다는 **빠른 도입과 명확한 구조**가 중요하다고 판단하였습니다. 이러한 기준에 가장 부합하는 도구가 GitHub Actions라고 결론지었습니다.

---

## 3. CI 파이프라인 설계

### 3.1 전체 파이프라인 개요

각 서비스는 **별도의 GitHub 저장소**를 사용하며, 저장소 단위로 독립적인 CI 파이프라인을 구성합니다. 개발자가 코드를 push 하거나 Pull Request를 생성하면, GitHub Actions 기반 CI가 자동으로 트리거됩니다.

CI 파이프라인은 다음과 같은 공통 흐름을 가집니다.

```
코드 변경 → CI 트리거 → 정적 분석(Lint) → 빌드 → 테스트 → 보안/품질 분석(SonarCloud) → 아티팩트 저장
```

본 파이프라인의 목적은 **배포 이전 단계에서 코드의 정상적인 빌드 여부와 기본 품질을 검증하는 것**이며, 실제 배포(CD)는 본 문서에서는 다루지 않습니다.

### 3.2 파이프라인 단계 정의

CI 파이프라인은 **Fail-Fast 원칙**에 따라 가장 빠르게 오류를 탐지할 수 있는 단계부터 실행하되, SonarCloud는 빌드 산출물과 테스트 결과를 필요로 하므로 마지막에 배치합니다.

**1. 정적 분석 단계(Lint)** - 1순위
- 대상: Frontend / Backend 코드
- 수행 작업: ESLint, Prettier 등 코드 스타일 검사
- 실행 시간: 약 10~30초
- 목적: 가장 빠르게 기본적인 코드 품질 문제를 탐지 (Fail-Fast)

**2. 빌드 단계** - 2순위
- 대상: Frontend, Backend, AI 서버 코드
- 수행 작업: 각 서비스별 빌드 명령 실행
- 실행 시간: 약 1~3분
- 출력: 실행 가능한 빌드 결과물

**3. 테스트 단계** - 3순위
- 대상: Backend 단위 테스트
- 수행 작업: 자동화된 테스트 실행 및 커버리지 수집
- 실행 시간: 약 30초~2분
- 목적: 기능 병합 전 기본 동작 보장

**4. 보안/품질 분석 단계(SonarCloud)** - 4순위
- 대상: 빌드 산출물 + 테스트 결과
- 수행 작업: SAST 분석, 코드 중복률 검사, 복잡도 측정, 커버리지 검증
- 실행 시간: 약 1~3분
- 목적: 보안 취약점 탐지 및 품질 메트릭 기반 Quality Gate 적용

**5. 산출물 저장 단계**
- 빌드 결과물을 GitHub Actions Artifact로 업로드
- 저장된 아티팩트는 이후 CD 단계에서 재사용 가능

**단계 순서의 설계 원칙:**
- **Fail-Fast**: 실행 시간이 짧고 실패 가능성이 높은 단계를 앞에 배치
- **의존성 고려**: SonarCloud는 빌드 산출물과 테스트 결과를 입력으로 받으므로 반드시 마지막에 배치

### 3.3 브랜치 전략 및 CI 트리거 정책

#### 브랜치 전략

브랜치 전략은 `main`, `develop`, `feature/*`, `hotfix/*` 구조를 사용합니다.

#### 브랜치 보호 규칙

- **main 브랜치**: 직접 push 금지, Pull Request를 통해서만 병합
- **develop 브랜치**: 직접 push 가능

#### CI 트리거 정책 (브랜치별 차별화)

브랜치의 목적에 따라 CI 수행 범위를 차별화하여, 개발 속도와 품질 검증의 균형을 맞춥니다.

| 트리거 이벤트 | 대상 브랜치 | CI 수행 범위 | 목적 |
| --- | --- | --- | --- |
| push | `feature/*`, `hotfix/*` | Lint + 빌드 | 개발 중 빠른 피드백 제공 (1-2분) |
| push | `develop` | Lint + 빌드 + 테스트 + SonarCloud | 통합 코드 검증 (5-8분) |
| Pull Request | `feature/*` → `develop` | Lint + 빌드 + 테스트 + SonarCloud | 기능 통합 전 품질 검증 (5-8분) |
| Pull Request | `develop` → `main` | Lint + 빌드 + 테스트 + SonarCloud | 배포 전 최종 검증 (5-8분) |
| Pull Request | `hotfix/*` → `main` | Lint + 빌드 + 테스트 + SonarCloud | 긴급 수정 후 검증 (5-8분) |

**차별화 설계 근거:**
- `feature/*` push는 개발자 작업 공간이므로 빠른 피드백(1-2분)이 우선
- `develop` push 및 모든 Pull Request는 통합/배포 지점이므로 전체 검증(5-8분) 수행
- 최종 방어선은 PR 단계에서 유지되므로, feature 단계에서 테스트/SonarCloud를 생략해도 품질은 보장됨

모든 CI 단계는 **하나라도 실패할 경우 파이프라인 전체를 실패 처리**하여, 병합 또는 이후 단계 진행을 차단합니다.

---

## 4. CI 파이프라인 구성 명세

### 4.1 CI 설정 파일 개요

각 서비스 저장소마다 GitHub Actions 워크플로우 파일을 하나 이상 구성합니다. 설정 파일의 경로는 `.github/workflows/ci.yml`이며, 워크플로우는 CI 전용으로 구성되어 배포 단계는 포함하지 않습니다.

### 4.2 단계별 구성 요소 명세

**단계 순서의 설계 원칙**

각 단계는 실행 시간과 실패 가능성, 그리고 의존성을 고려하여 다음 순서로 배치했습니다:

1. **정적 분석(Lint, 10~30초)** - 가장 빠르게 기본 오류 탐지
2. **빌드(1~3분)** - 컴파일 및 의존성 오류 탐지
3. **테스트(30초~2분)** - 기능 동작 검증 및 커버리지 수집
4. **SonarCloud(1~3분)** - 빌드 산출물과 테스트 결과를 기반으로 보안/품질 분석

이를 통해:
- **불필요한 빌드 시간 낭비 방지** - Lint 오류가 있는 코드는 빌드하지 않음
- **개발자가 더 빠르게 피드백 받음** - 평균 CI 실행 시간 단축
- **의존성 충족** - SonarCloud가 필요로 하는 빌드 결과물과 테스트 데이터 확보 후 실행

**구체적인 단계별 구성:**

**환경 설정 단계**
- GitHub-hosted Runner 사용 (Ubuntu 기반)
- 언어 및 런타임 환경 설정

**정적 분석 단계(Lint)**
- Lint 또는 코드 스타일 검사 도구 실행
- 코드 품질 문제 즉시 탐지

**빌드 단계**
- Frontend: 패키지 설치 후 빌드 명령 실행
- Backend / AI: 의존성 설치 후 애플리케이션 빌드 수행

**테스트 단계**
- Backend 단위 테스트 실행
- 테스트 커버리지 리포트 생성 (SonarCloud 입력용)

**SonarCloud 분석 단계**
- 빌드 산출물 및 테스트 커버리지 데이터를 SonarCloud에 전송
- SAST 분석, 코드 스멜 탐지, 중복률 검사 수행
- Quality Gate 기준에 따라 통과/실패 판정

모든 단계는 선행 단계가 성공한 경우에만 다음 단계로 진행됩니다.

### 4.3 테스트 및 품질 기준

Backend 테스트는 CI에서 필수적으로 수행합니다. 모든 테스트 케이스가 성공해야 하며, 테스트 또는 정적 분석 단계에서 오류가 발생할 경우 Pull Request 병합은 차단됩니다.

SonarCloud의 Quality Gate 기준은 다음과 같이 설정합니다:
- 신규 코드 커버리지: 80% 이상
- 중복률: 3% 이하
- 주요 보안 취약점: 0건
- 주요 버그: 0건

### 4.4 산출물 관리 정책

빌드가 성공한 경우, 실행 가능한 빌드 결과물을 GitHub Actions Artifact로 저장합니다. 아티팩트 보관 정책은 다음과 같습니다:

- **빌드 산출물**: 7일 보관
- **테스트 리포트**: 3일 보관

저장된 아티팩트는 이후 CD 파이프라인 또는 수동 배포 과정에서 재사용할 수 있도록 보관합니다.

### 4.5 CI 결과 활용 방안

CI 실행 결과는 GitHub Actions 웹 UI를 통해 확인할 수 있으며, Pull Request 화면에서 각 Job의 성공 또는 실패 여부를 즉시 확인할 수 있습니다.

**CI 결과 알림 체계:**

- 모든 CI 파이프라인 실행 완료 시 Discord Webhook을 통해 개발팀 채널에 결과 알림이 전송됩니다
- 알림에는 실행 결과(성공/실패), 브랜치명, 커밋 해시, 작성자 정보가 포함됩니다
- 실패 시에는 실패한 단계(Lint/빌드/테스트/SonarCloud)가 추가로 표시됩니다

**CI 실패 시 추가 조치:**

- 브랜치 보호 규칙과 연계되어 병합이 자동으로 차단됩니다
- 실패 알림을 통해 개발자가 즉시 문제를 인지하고 수정할 수 있습니다
- SonarCloud 분석 결과는 PR에 자동으로 코멘트되어 리뷰어가 품질 상태를 즉시 확인 가능합니다

이를 통해 개발자가 GitHub을 지속적으로 모니터링하지 않아도 CI 실행 결과를 실시간으로 파악할 수 있습니다.

---

## 5. CI 파이프라인 다이어그램

### 5.1 전체 흐름 다이어그램 (논리적 순서)

아래 다이어그램은 개발자가 코드를 커밋하거나 Pull Request를 생성한 이후, GitHub Actions 기반 CI 파이프라인이 동작하는 전체 흐름을 나타냅니다.

```
[Developer]
     |
     |  push / Pull Request
     v
[GitHub Repository]
     |
     |  CI Trigger (push, pull_request)
     v
[GitHub Actions Runner]
     |
     v
[환경 설정]
     |
     v
[정적 분석 단계 (Lint)]
     |\
     | \__ (실패 시) → CI 실패 → PR 병합 차단
     v
[빌드 단계]
     |\
     | \__ (실패 시) → CI 실패 → PR 병합 차단
     v
[테스트 단계]
     |\
     | \__ (실패 시) → CI 실패 → PR 병합 차단
     v
[보안/품질 분석 (SonarCloud)]
     |\
     | \__ (실패 시) → CI 실패 → PR 병합 차단
     v
[빌드 산출물 생성]
     |
     v
[GitHub Actions Artifact 저장]
     |
     v
[Discord 알림 전송]
     |
     v
CI 성공 → PR 병합 가능
```

### 5.2 다이어그램 설명

**CI 트리거 지점**
- `push`, `pull_request` 이벤트 발생 시 자동 실행

**직렬 실행 구조 (Fail-Fast + 의존성 고려)**
- Lint → 빌드 → 테스트 → SonarCloud → 산출물 저장 순서로 단계가 진행됨
- Lint, 빌드, 테스트는 실행 시간이 짧은 것부터 배치하여 빠른 피드백 제공
- SonarCloud는 빌드 산출물과 테스트 결과를 입력으로 받으므로 반드시 마지막에 실행

**실패 처리 방식**
- 어느 단계에서든 실패 발생 시 CI 전체를 실패 처리
- 후속 단계는 실행하지 않음 (시간 및 리소스 절약)

### 5.3 설계 의도

CI는 **Fail-Fast 원칙과 의존성 충족**을 동시에 고려하여 설계되었습니다.

**Fail-Fast 적용:**
- Lint(10~30초)에서 먼저 코드 품질 문제를 걸러내고
- 통과한 코드만 빌드(1~3분) 및 테스트(30초~2분) 단계로 진행합니다

**의존성 충족:**
- SonarCloud는 빌드 산출물과 테스트 커버리지 데이터를 필요로 하므로 반드시 마지막에 배치
- 이를 통해 종합적인 품질 분석이 가능하며, Quality Gate로서 최종 검증 역할 수행

**이를 통한 효과:**
- 불필요한 빌드 시간 낭비 방지 - Lint 오류가 있는 코드는 빌드하지 않음
- 개발자가 더 빠르게 피드백을 받을 수 있음 - 평균 CI 실행 시간 단축
- CI 실행 시간 단축 및 리소스 효율성 증대 - GitHub Actions 무료 시간 효율적 사용
- 보안 및 품질 메트릭 기반의 종합적인 검증 - 단순 기능 동작뿐 아니라 보안 취약점과 기술 부채까지 관리

CI는 배포 도구가 아닌 **사전 검증 게이트**로 동작하며, 코드 품질 검증이 자동화된 단일 진입 경로를 가집니다. 이를 통해 문제 코드가 메인 브랜치로 유입되는 것을 효과적으로 방지하고자 합니다.

---

## 6. GitHub Actions 워크플로우 예시

### 6.1 빌드 캐싱 전략

CI 파이프라인의 실행 속도를 개선하기 위해 각 서비스별로 빌드 캐싱을 적용합니다. 캐싱은 의존성 설치 단계에서 가장 큰 효과를 발휘하며, 반복적인 CI 실행 시 동일한 의존성을 재다운로드하지 않도록 합니다.

**캐싱 적용 대상 및 방법:**

| 서비스 | 캐싱 대상 | 캐시 키 | 예상 효과 |
| --- | --- | --- | --- |
| Frontend | node_modules | package-lock.json 해시 | 의존성 설치 시간 1~2분 → 10~20초 |
| Backend | Gradle 캐시 (.gradle, build/libs) | build.gradle 해시 | 의존성 다운로드 시간 1~3분 → 10~30초 |
| AI | pip 캐시 | requirements.txt 해시 | 패키지 설치 시간 1~2분 → 10~20초 |

**캐시 무효화 조건:**
- 의존성 파일(package-lock.json, build.gradle, requirements.txt)이 변경된 경우
- 캐시가 생성된 지 7일이 경과한 경우

**캐싱 구현 방법:**
- Frontend: `actions/setup-node@v4`의 `cache: 'npm'` 옵션 사용
- Backend: `gradle/gradle-build-action@v2`의 내장 캐싱 기능 사용
- AI: `actions/setup-python@v5`의 `cache: 'pip'` 옵션 사용

### 6.2 Frontend 워크플로우

#### 6.2.1 Feature 브랜치 워크플로우 (빠른 피드백)

<details>

<summary>Frontend Feature CI - Quick Check</summary>

```yaml
name: Frontend Feature CI - Quick Check

on:
  push:
    branches:
      - feature/**
      - hotfix/**

jobs:
  quick-check:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up runtime environment
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      # Fail-Fast: 정적 분석을 가장 먼저 실행 (10~30초)
      - name: Static analysis (Lint)
        run: npm run lint

      # 빌드 단계 (1~3분)
      - name: Build
        run: npm run build

      # Feature 브랜치에서는 테스트와 SonarCloud 생략 (빠른 피드백 우선)
         
      # CI 결과 알림
      - name: Notify CI result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Frontend Feature CI ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</details>

#### 6.2.2 Develop 및 Main 브랜치 워크플로우 (철저한 검증)

<details>

<summary>Frontend CI - Full Check</summary>

```yaml
name: Frontend CI - Full Check

on:
  push:
    branches:
      - develop
  pull_request:
    branches:
      - develop
      - main

jobs:
  full-check:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0  # SonarCloud가 전체 히스토리를 필요로 함

      - name: Set up runtime environment
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      # Fail-Fast: 정적 분석을 가장 먼저 실행 (10~30초)
      - name: Static analysis (Lint)
        run: npm run lint

      # 빌드 단계 (1~3분)
      - name: Build
        run: npm run build

      # 테스트 단계 (30초~2분) - 커버리지 리포트 생성
      - name: Run tests with coverage
        run: npm test -- --coverage

      # SonarCloud 분석 (1~3분) - 빌드와 테스트 완료 후 실행
      - name: SonarCloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=your-project-key
            -Dsonar.organization=your-organization
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info

      # 산출물 저장
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-artifact-${{ github.sha }}
          path: dist/
          retention-days: 7
      
      - name: Upload test reports
        uses: actions/upload-artifact@v4
        with:
          name: test-reports-${{ github.sha }}
          path: coverage/
          retention-days: 3
         
      # CI 결과 알림
      - name: Notify CI result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Frontend CI ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
            **Failed Step:** ${{ job.status == 'failure' && steps.*.outcome || 'N/A' }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</details>

### 6.3 Backend 워크플로우

#### 6.3.1 Feature 브랜치 워크플로우 (빠른 피드백)

<details>

<summary>Backend Feature CI - Quick Check</summary>

```yaml
name: Backend Feature CI - Quick Check

on:
  push:
    branches:
      - feature/**
      - hotfix/**

jobs:
  quick-check:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/gradle-build-action@v2

      # Fail-Fast: 정적 분석을 가장 먼저 실행
      - name: Static analysis (Checkstyle)
        run: ./gradlew checkstyleMain checkstyleTest

      # 빌드 단계
      - name: Build with Gradle
        run: ./gradlew build -x test

      # Feature 브랜치에서는 테스트와 SonarCloud 생략
         
      # CI 결과 알림
      - name: Notify CI result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Backend Feature CI ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</details>

#### 6.3.2 Develop 및 Main 브랜치 워크플로우 (철저한 검증)

<details>

<summary>Backend CI - Full Check</summary>

```yaml
name: Backend CI - Full Check

on:
  push:
    branches:
      - develop
  pull_request:
    branches:
      - develop
      - main

jobs:
  full-check:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0  # SonarCloud가 전체 히스토리를 필요로 함

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/gradle-build-action@v2

      # Fail-Fast: 정적 분석을 가장 먼저 실행
      - name: Static analysis (Checkstyle)
        run: ./gradlew checkstyleMain checkstyleTest

      # 빌드 단계
      - name: Build with Gradle
        run: ./gradlew build -x test

      # 테스트 단계 - 커버리지 리포트 생성
      - name: Run tests with coverage
        run: ./gradlew test jacocoTestReport

      # SonarCloud 분석 - 빌드와 테스트 완료 후 실행
      - name: SonarCloud Scan
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: ./gradlew sonar

      # 산출물 저장
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: build/libs/*.jar
          retention-days: 7
      
      - name: Upload test reports
        uses: actions/upload-artifact@v4
        with:
          name: backend-test-reports-${{ github.sha }}
          path: build/reports/
          retention-days: 3
         
      # CI 결과 알림
      - name: Notify CI result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "Backend CI ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</details>

### 6.4 AI 워크플로우

#### 6.4.1 Feature 브랜치 워크플로우 (빠른 피드백)

<details>

<summary>AI Feature CI - Quick Check</summary>

```yaml
name: AI Feature CI - Quick Check

on:
  push:
    branches:
      - feature/**
      - hotfix/**

jobs:
  quick-check:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install flake8 black pytest pytest-cov

      # Fail-Fast: 정적 분석을 가장 먼저 실행
      - name: Static analysis (Flake8)
        run: flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics

      - name: Code formatting check (Black)
        run: black --check .

      # 의존성 설치 확인 (빌드 단계에 해당)
      - name: Verify installation
        run: python -c "import fastapi; print('FastAPI installed successfully')"

      # Feature 브랜치에서는 테스트와 SonarCloud 생략
         
      # CI 결과 알림
      - name: Notify CI result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "AI Feature CI ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</details>

#### 6.4.2 Develop 및 Main 브랜치 워크플로우 (철저한 검증)

<details>

<summary>AI CI - Full Check</summary>

```yaml
name: AI CI - Full Check

on:
  push:
    branches:
      - develop
  pull_request:
    branches:
      - develop
      - main

jobs:
  full-check:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0  # SonarCloud가 전체 히스토리를 필요로 함

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install flake8 black pytest pytest-cov

      # Fail-Fast: 정적 분석을 가장 먼저 실행
      - name: Static analysis (Flake8)
        run: |
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics

      - name: Code formatting check (Black)
        run: black --check .

      # 의존성 설치 확인 (빌드 단계에 해당)
      - name: Verify installation
        run: python -c "import fastapi; print('FastAPI installed successfully')"

      # 테스트 단계 - 커버리지 리포트 생성
      - name: Run tests with coverage
        run: |
          pytest --cov=. --cov-report=xml --cov-report=html

      # SonarCloud 분석 - 테스트 완료 후 실행
      - name: SonarCloud Scan
        uses: SonarSource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=your-ai-project-key
            -Dsonar.organization=your-organization
            -Dsonar.python.coverage.reportPaths=coverage.xml

      # 산출물 저장
      - name: Upload dependencies list
        uses: actions/upload-artifact@v4
        with:
          name: ai-dependencies-${{ github.sha }}
          path: requirements.txt
          retention-days: 7
      
      - name: Upload test reports
        uses: actions/upload-artifact@v4
        with:
          name: ai-test-reports-${{ github.sha }}
          path: htmlcov/
          retention-days: 3
         
      # CI 결과 알림
      - name: Notify CI result to Discord
        if: always()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          title: "AI CI ${{ job.status }}"
          description: |
            **Result:** ${{ job.status }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
          color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

</details>

### 워크플로우 구성 설명

**Feature 브랜치 워크플로우:**
- **목적**: 개발 중 빠른 피드백 (1-2분)
- **트리거**: `feature/*`, `hotfix/*` 브랜치 push
- **수행 범위**: Lint + 빌드
- **생략 이유**: 테스트와 SonarCloud는 PR에서 검증하므로, 개발 속도 우선

**Develop 및 Main 브랜치 워크플로우:**
- **목적**: 통합 및 배포 전 철저한 검증 (5-8분)
- **트리거**: develop push, PR 생성
- **수행 범위**: Lint → 빌드 → 테스트 → SonarCloud → 산출물 저장
- **품질 게이트 역할**: 하나라도 실패 시 병합 차단
- **SonarCloud 배치**: 테스트 완료 후 커버리지 데이터와 빌드 산출물을 함께 분석

**각 서비스별 특징:**

**Frontend:**
- npm 캐시를 통한 빠른 의존성 설치
- ESLint로 코드 스타일 검증
- dist/ 폴더를 빌드 산출물로 저장

**Backend:**
- Gradle 캐시를 통한 빌드 성능 개선
- Checkstyle로 Java 코드 스타일 검증
- JaCoCo로 테스트 커버리지 측정
- JAR 파일을 산출물로 저장

**AI:**
- pip 캐시로 패키지 설치 시간 단축
- Flake8 + Black으로 Python 코드 품질 검증
- pytest-cov로 커버리지 측정
- Docker 이미지 빌드 없이 의존성 검증만 수행

**주요 설정 포인트:**
- `fetch-depth: 0`: SonarCloud가 커밋 히스토리를 분석하기 위해 필요
- `timeout-minutes`: 무한 대기 방지 (Feature: 10~15분, Full: 15~20분)
- `retention-days`: 스토리지 비용 관리를 위한 아티팩트 보관 기간 설정
- 캐싱을 통해 반복 실행 시 의존성 설치 시간을 80~90% 단축

---

## 7. 문서 범위 및 적용 범위

본 문서는 코드 통합 및 사전 검증 단계(CI)에 한정하여 작성되었습니다.

### 7.1 문서 범위

본 문서는 Continuous Integration(CI) 설계만을 다루며, 다음 항목은 의도적으로 포함하지 않습니다:

- Continuous Deployment(CD) 또는 배포 자동화
- 운영 환경 인프라 구성
- 성능 테스트 및 부하 테스트

CI 파이프라인의 목적은 배포 자동화가 아니라, 코드 병합 이전 단계에서 빌드 가능 여부와 기본 품질을 검증하는 것으로 한정합니다.

### 7.2 확장 가능성에 대한 전제

- CI 단계에서 생성된 빌드 산출물은 이후 CD 파이프라인 또는 수동 배포 과정에서 재사용 가능하도록 설계하였습니다
- 향후 CD를 도입할 경우, 본 CI 파이프라인을 유지한 채 배포 전용 워크플로우를 분리하여 단계적으로 확장할 수 있음을 전제로 합니다

본 문서는 위와 같은 범위를 기준으로, 현재 팀의 개발·배포 환경에서 CI가 어떤 역할을 수행하는지를 명확히 설명하는 것을 목적으로 합니다.