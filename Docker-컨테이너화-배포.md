- [아키텍처 재구성](#아키텍처-재구성)
  - [0. 테이스팀 서비스 현황](#0-테이스팀-서비스-현황)
    - [0.1 서비스 성장 단계 및 목표 사용자 규모](#01-서비스-성장-단계-및-목표-사용자-규모)
    - [0.2 핵심 타겟 시장: 판교 테크노밸리에서 전국구로](#02-핵심-타겟-시장-판교-테크노밸리에서-전국구로)
    - [0.3 기술적 도전 과제](#03-기술적-도전-과제)
  - [1. 컨테이너화 결정](#1-컨테이너화-결정)
    - [1.1 Docker 컨테이너 도입 배경](#11-docker-컨테이너-도입-배경)
    - [1.3 결론](#13-결론)
  - [2. 멀티 인스턴스 아키텍처 설계](#2-멀티-인스턴스-아키텍처-설계)
    - [2.1 인스턴스 분할 전략](#21-인스턴스-분할-전략)
    - [2.1.1 애플리케이션별 인스턴스 분리 방안](#211-애플리케이션별-인스턴스-분리-방안)
    - [2.1.2 분할 방식 비교 및 선택](#212-분할-방식-비교-및-선택)
  - [3. 스케일 아웃 전략 및 로드 밸런싱](#3-스케일-아웃-전략-및-로드-밸런싱)
    - [3.1 ASG 도입 배경 및 기대효과](#31-asg-도입-배경-및-기대효과)
    - [3.2 기존 아키텍처의 한계](#32-기존-아키텍처의-한계)
    - [3.3 ALB 도입 결정](#33-alb-도입-결정)
    - [3.4 ALB 도입의 이점](#34-alb-도입의-이점)
    - [3.5 비용 분석](#35-비용-분석)
    - [3.6 결론](#36-결론)
  - [4. RDS 도입](#4-rds-도입)
    - [4.1 배경: 서비스 고도화에 따른 데이터 가치 상승과 보안 강화 필요성](#41-배경-서비스-고도화에-따른-데이터-가치-상승과-보안-강화-필요성)
    - [4.2 문제점: 자체 관리형(Self-Managed) DB의 보안 및 가용성 한계](#42-문제점-자체-관리형self-managed-db의-보안-및-가용성-한계)
- [Docker 컨테이너화](#docker-컨테이너화)
  - [1. 컨테이너 기반 배포 전환 배경](#1-컨테이너-기반-배포-전환-배경)
    - [1.1 배경 및 문제 정의](#11-배경-및-문제-정의)
    - [1.2 문제점 및 컨테이너 도입 이유](#12-문제점-및-컨테이너-도입-이유)
  - [2. 컨테이너 이미지 관리](#2-컨테이너-이미지-관리)
    - [2.1 이미지 레지스트리 선택](#21-이미지-레지스트리-선택)
      - [2.1.1 ECR vs GHCR vs Docker Hub 비교](#211-ecr-vs-ghcr-vs-docker-hub-비교)
      - [2.1.2 비용 구조 분석](#212-비용-구조-분석)
      - [2.1.3 성능 및 송수신 속도 비교](#213-성능-및-송수신-속도-비교)
      - [2.1.4 레지스트리 선택 결정](#214-레지스트리-선택-결정)
    - [2.2 이미지 태깅 전략](#22-이미지-태깅-전략)
    - [2.3 이미지 레이어 최적화 전략](#23-이미지-레이어-최적화-전략)
      - [2.3.1 레이어 최적화의 필요성](#231-레이어-최적화의-필요성)
      - [2.3.2 멀티 스테이지 빌드](#232-멀티-스테이지-빌드)
      - [2.3.3 레이어 캐싱 및 분리 전략](#233-레이어-캐싱-및-분리-전략)
      - [2.3.4 베이스 이미지 최적화](#234-베이스-이미지-최적화)
      - [2.3.5 최적화 효과 및 적용 우선순위](#235-최적화-효과-및-적용-우선순위)
  - [3. 레포지토리별 Docker 설정](#3-레포지토리별-docker-설정)
    - [3.1 Caddy 레포지토리](#31-caddy-레포지토리)
    - [3.2 Spring Boot 레포지토리](#32-spring-boot-레포지토리)
    - [3.3 FastAPI 레포지토리](#33-fastapi-레포지토리)
    - [3.4 통합 배포용 compose.yaml](#34-통합-배포용-composeyaml)

# 아키텍처 재구성

## 0. 테이스팀 서비스 현황

### 0.1 서비스 성장 단계 및 목표 사용자 규모

테이스팀은 초기 MVP(Minimum Viable Product) 단계를 성공적으로 마치고, 현재 **서비스 고도화 및 확장 단계인 v2 개발**에 박차를 가하고 있습니다.

**목표 사용자 규모**
- **현재 → 목표:** 10만 명에서 **50만 명**으로 활성 사용자 확대
- **성장 벤치마킹:** 국내 대표 맛집 추천 서비스인 ‘다이닝코드’
- 출시 2년 만에 약 **60만 명** MAU(Monthly Active Users) 달성
- 다시 2년 만에 약 **180만 명** MAU로 폭발적 성장
- 테이스팀 또한 이와 유사한 성장 궤적을 목표로 시장 점유율 확대 계획

### 0.2 핵심 타겟 시장: 판교 테크노밸리에서 전국구로

현재 테이스팀의 전략적 거점은 대한민국 IT의 중심인 **판교 테크노밸리**입니다.

**시장 데이터**
- **판교 테크노밸리 임직원 수:** 약 **8만 3천 명** (2025년 말 기준)
- **지역 특화 전략:** ’판교 지역의 음식점 리뷰 앱’으로 강력한 초기 팬덤과 신뢰도 높은 데이터 확보

**확장 비전**
1. **1단계 (현재):** 판교 테크노밸리 집중 공략 → 충성 사용자 확보
2. **2단계 (목표):** 판교에서 쌓은 신뢰와 데이터를 기반으로 **전국 단위 음식 추천 서비스**로 도약

### 0.3 기술적 도전 과제

**서비스 확장에 따른 인프라 요구사항**

10만 명 이상의 사용자를 수용하고 전국 단위로 서비스를 확장하기 위해서는, 특정 지역이나 시간대에 집중되는 트래픽을 견디는 **견고하고 유연한 인프라**가 필수적입니다.

| 도전 과제 | 현재 상황 | 필요 조치 |
| --- | --- | --- |
| **트래픽 폭주 대응** | 점심시간 알림 발송, 퇴근 시간대 접속 집중 | 확장 가능한(Scalable) 시스템 설계 |
| **고가용성 유지** | 단일 서버 구조의 한계 | 다중 인스턴스 아키텍처 전환 |
| **사용자 이탈 방지** | 서비스 다운 시 경쟁 앱(네이버 지도, 카카오맵)으로 이탈 | SLA 개선 및 무중단 배포 체계 구축 |

## 1. 컨테이너화 결정

### 1.1 Docker 컨테이너 도입 배경

**1.1.1 단일 인스턴스 구조의 한계**

서비스 확장 가능성 검증을 위해 로컬 Docker 컨테이너 환경에서 부하 테스트를 진행했습니다. 테스트 결과, 단일 인스턴스 아키텍처는 다음과 같은 명확한 한계를 보였습니다.

**부하 테스트 개요**

| 항목 | 값 |
| --- | --- |
| 테스트 환경 | 로컬 Docker 컨테이너 |
| 구성 | Spring Boot + Caddy + MySQL + FastAPI |
| 테스트 도구 | k6 |
| 테스트 시간 | 6분 |
| 최대 동시 접속자 | 300명 |

**성능 한계 지표**

| 동시 접속자 수 | p95 응답 시간 | 서비스 상태 |
| --- | --- | --- |
| ~200명 | < 3초 |  안정 |
| ~300명 | ~5초 |  한계 지점 |
| 300명+ | 7초 이상 |  서비스 품질 저하 |

**한계 분석**

현재 단일 인스턴스 구조에서 동접자 300명 수준이 서비스 한계로 확인되었습니다. 이는 다음과 같은 문제를 의미합니다:

- **확장 불가능성**: 스케일 업(수직 확장)만으로는 급격한 트래픽 증가에 대응 불가
- **비용 비효율성**: 인스턴스 스펙 상향은 선형적 비용 증가를 초래하며, 근본적 해결책이 아님
- **기회 손실 위험**: 서비스 인기 급증 시 아키텍처 재설계가 필요하며, 이는 성장 기회를 놓치는 중대한 문제

갑자기 서비스 인기가 높아져 동접자가 300명을 초과하게 되면, 그 시점에 아키텍처를 재설계해야 하는 상황이 발생합니다. 이는 서비스 측면에서 크게 성장할 수 있는 중요한 기회를 놓치는 중대한 문제입니다.

**1.1.2 멀티 인스턴스 전환 결정**

단일 인스턴스 구조의 인프라 측면에서는 스케일 업 외에는 늘어난 트래픽에 대응할 방법이 없습니다. 따라서 스케일 아웃(수평 확장)이 가능한 **멀티 인스턴스 아키텍처로의 전환을 결정**했습니다.

### 1.3 결론

현재 서비스는 단일 인스턴스로 동접 300명 수준이 한계이며, 향후 트래픽 증가에 대응하기 위해 멀티 인스턴스 아키텍처로의 전환이 필요합니다.

멀티 인스턴스 환경에서는 각 인스턴스의 환경 일관성, 빠른 배포, 인프라 독립성이 핵심이며, Docker 컨테이너화는 이러한 요구사항을 충족하는 가장 효과적인 기술입니다.

아키텍처 설계 단계에서 컨테이너화를 도입함으로써:
- 향후 인프라 전환 비용과 리스크 최소화
- 개발 환경부터 프로덕션까지 일관된 환경 보장
- 빠른 배포 및 롤백 체계 확보

따라서 본 프로젝트는 초기 단계부터 Docker 컨테이너 기반 아키텍처를 채택합니다.

---

## 2. 멀티 인스턴스 아키텍처 설계

### 2.1 인스턴스 분할 전략

멀티 인스턴스 아키텍처를 구성하기 위해서는 각 애플리케이션을 어떻게 인스턴스에 배치할지 결정해야 합니다. 본 프로젝트는 Caddy(리버스 프록시), Spring Boot(백엔드 API), FastAPI(AI/ML API) 총 3개의 애플리케이션으로 구성되어 있습니다.

### 2.1.1 애플리케이션별 인스턴스 분리 방안

각 애플리케이션의 특성과 요구사항을 고려하여 3가지 시나리오를 검토했습니다.

**시나리오 1: 완전 분리 (3개 인스턴스)**

```
┌─────────────┐
│ Instance 1  │
│   Caddy     │  ← 리버스 프록시 + 정적 파일 서빙
└─────────────┘
      ↓
┌─────────────┐
│ Instance 2  │
│ Spring Boot │  ← 백엔드 API
└─────────────┘

┌─────────────┐
│ Instance 3  │
│  FastAPI    │  ← AI/ML API
└─────────────┘
```

| 구분 | 내용 |
| --- | --- |
| **장점** | • 각 서비스 독립적 스케일링 가능• 한 서비스 장애가 다른 서비스에 영향 최소화• 리소스 사용 패턴이 다른 서비스들을 독립적으로 최적화 |
| **단점** | • 인스턴스 비용 증가 (최소 3대)• 네트워크 홉 증가로 지연 시간 증가• 관리 포인트 증가 |
| **적합한 경우** | 각 서비스의 트래픽 패턴이 크게 다르고 독립적 스케일링이 필수적인 대규모 서비스 |

**시나리오 2: 프론트/백 분리 (2개 인스턴스)**

```
┌─────────────┐
│ Instance 1  │
│   Caddy     │  ← 리버스 프록시 + 정적 파일
└─────────────┘
      ↓
┌─────────────┐
│ Instance 2  │
│ Spring Boot │  ← 백엔드 서비스들 함께
│  FastAPI    │
└─────────────┘
```

| 구분 | 내용 |
| --- | --- |
| **장점** | • 비용 절감 (2대만 운영)• 프론트엔드와 백엔드 독립 배포• 구조가 단순하고 관리 포인트 적음• Spring Boot ↔︎ FastAPI 간 로컬 통신으로 지연 최소화 |
| **단점** | • Spring Boot와 FastAPI가 리소스 경쟁• 한쪽 서비스의 부하가 다른 쪽에 영향 가능• Spring Boot와 FastAPI를 독립적으로 스케일링 불가 |
| **적합한 경우** | 백엔드 서비스 간 통신이 빈번하고, 트래픽이 예측 가능하며 비용 효율성이 중요한 경우 |

**시나리오 3: 백엔드만 분리 (2개 인스턴스)**

```
┌─────────────┐
│ Instance 1  │
│   Caddy     │  ← 주 백엔드와 프록시 함께
│ Spring Boot │
└─────────────┘
      ↓
┌─────────────┐
│ Instance 2  │
│  FastAPI    │  ← AI/ML 서비스만 분리
└─────────────┘
```

| 구분 | 내용 |
| --- | --- |
| **장점** | • FastAPI가 리소스 집약적일 경우 분리 효과• 비용 절감 (2대만 운영)• AI 서비스 독립 스케일링 가능 |
| **단점** | • Caddy와 Spring Boot가 리소스 경쟁• Caddy가 SPOF(Single Point of Failure) + 병목 가능성• 리버스 프록시가 백엔드와 함께 배치되어 관심사 분리 불명확 |
| **적합한 경우** | AI/ML 워크로드가 매우 무겁고 나머지 서비스는 가벼운 경우 |

### 2.1.2 분할 방식 비교 및 선택

**비교 분석**

| 항목 | 시나리오 1(완전 분리) | 시나리오 2(프론트/백 분리) | 시나리오 3(백엔드만 분리) |
| --- | --- | --- | --- |
| 인스턴스 수 | 3개 | 2개 | 2개 |
| 월 예상 비용 | ~$30 | ~$20 | ~$20 |
| 스케일링 유연성 | 높음 | 중간 | 중간 |
| 관리 복잡도 | 높음 | 중간 | 중간 |
| 서비스 간 통신 지연 | 높음 (네트워크) | 낮음 (로컬) | 중간 |
| SPOF 리스크 | 낮음 | 낮음 | 높음 (Caddy) |
| 장애 격리 | 우수 | 양호 | 보통 |

**선택: 시나리오 2 (프론트/백 분리)**

본 프로젝트는 **시나리오 2: 프론트/백 분리 방식**을 선택했습니다.

**선택 근거**

**1. Caddy의 역할 특성**

| 특성 | 내용 | 결정 |
| --- | --- | --- |
| **역할** | 아키텍처의 단일 진입점 (리버스 프록시) | 단 하나만 존재해야 함 |
| **스케일링** | 리버스 프록시는 수평 확장 불가 | 별도 인스턴스 분리 필요 |
| **리소스 사용** | 유휴 메모리 50MB 미만, Go 기반 경량 | t3.micro (1GB 메모리)에 배치 가능 |
| **트래픽 패턴** | 모든 트래픽의 진입점이지만 단순 라우팅만 수행 | 리소스 부담 낮음 |

Caddy는 모든 클라이언트 요청의 단일 진입점 역할을 하므로 여러 개 존재할 수 없습니다. 따라서 수평 확장이 불가능하며, 백엔드 애플리케이션과 분리하여 독립적으로 운영해야 합니다.

**2. Spring Boot와 FastAPI의 동일 인스턴스 배치**

| 고려사항 | 분석 | 결론 |
| --- | --- | --- |
| **트래픽 특성** | Spring Boot는 주 API, FastAPI는 AI 요청 (간헐적) | 리소스 경쟁 가능성 낮음 |
| **통신 빈도** | Spring Boot → FastAPI 빈번한 내부 호출 | 로컬 통신으로 지연 최소화 |
| **리소스 사용** | Spring Boot (높음), FastAPI (중간) | 동일 인스턴스 스펙 조정으로 대응 가능 |
| **독립 스케일링 시** | 인스턴스 개수 불일치 발생 | 내부 로드밸런서/서비스 디스커버리 필요 |

만약 Spring Boot와 FastAPI를 별도 인스턴스로 분리하면:
- Spring Boot 인스턴스: 2개
- FastAPI 인스턴스: 3개

위와 같이 스케일 아웃 시 인스턴스 개수가 달라질 수 있습니다. 이 경우 Spring Boot가 FastAPI 인스턴스 중 어디로 요청을 보낼지 결정하기 위해 **내부 로드밸런서** 또는 **서비스 디스커버리**를 구현해야 합니다.

이는 관리 포인트를 크게 증가시키며, 현재 서비스 규모에서는 과도한 복잡성입니다.

**3. Noisy Neighbor 문제 분석**

FastAPI와 Spring Boot를 동일 인스턴스에 배치할 때 우려되는 점은 **Noisy Neighbor 문제**입니다. 즉, FastAPI의 AI 추론 작업이 CPU/메모리를 많이 사용하여 Spring Boot의 성능에 영향을 줄 수 있습니다.

| 요소 | 분석 |
| --- | --- |
| **AI 요청 빈도** | 간헐적 (모든 요청에 AI가 필요한 것은 아님) |
| **FastAPI 리소스 특성** | Python 기반으로 경량, AI 추론은 짧은 시간 동안만 리소스 집중 |
| **Spring Boot 리소스 특성** | JVM 기반으로 일정 메모리 점유, CPU는 요청 처리 시에만 사용 |
| **인스턴스 스펙** | t3.small 이상으로 충분한 리소스 확보 가능 |

우리 서비스의 특성상 AI 요청이 모든 요청에서 발생하지 않고 간헐적으로 발생하므로, FastAPI가 Spring Boot에 지속적인 부담을 주지 않습니다. 따라서 Noisy Neighbor 문제 발생 가능성은 낮다고 판단했습니다.

**4. 비용 효율성**

| 시나리오 | 월 예상 비용 | 비고 |
| --- | --- | --- |
| 시나리오 1 (완전 분리) | ~$30 | Caddy (t3.micro) + Spring Boot (t3.small) + FastAPI (t3.small) |
| **시나리오 2 (선택)** | **~$20** | Caddy (t3.micro) + Spring Boot + FastAPI (t3.small) |
| 시나리오 3 | ~$20 | Caddy + Spring Boot (t3.small) + FastAPI (t3.small) |

시나리오 2는 시나리오 1 대비 월 $10 절감하면서도 현재 서비스 규모에 적합한 구조를 제공합니다.

**결론**

시나리오 2는 다음과 같은 이유로 최적의 선택입니다:

-  Caddy를 독립 인스턴스로 분리하여 명확한 관심사 분리
-  Spring Boot + FastAPI 동일 배치로 로컬 통신 지연 최소화
-  내부 로드밸런서/서비스 디스커버리 불필요
-  비용 효율성 확보 (월 $10 절감)
-  현재 서비스 규모에 적합한 복잡도 유지
-  향후 트래픽 증가 시 백엔드 인스턴스 스케일 아웃 가능

---

## 3. 스케일 아웃 전략 및 로드 밸런싱

### 3.1 ASG 도입 배경 및 기대효과

테이스팀은 하루 24시간 중 **점심(11:30~13:00)과 저녁(17:30~19:00), 그리고 식후 리뷰 알림 발송 시점**에 트래픽의 80% 이상이 집중되는 극단적인 패턴을 보입니다.

이 짧은 피크 타임에 서비스가 지연되거나 중단될 경우, 사용자는 즉시 경쟁 서비스로 이탈할 위험이 큽니다. 따라서 백엔드 로직 최적화(쿼리 개선, 캐싱)와 별개로, 인프라 차원에서 즉각적이고 유연한 대응 체계가 필수적이었습니다.

**Scale-up 대신 Scale-out을 선택한 이유**

부하테스트 결과 CPU 부하를 확인한 후 처음에는 Scale-up을 고려했으나, 다음과 같은 치명적인 단점이 있었습니다:

| 문제점 | 설명 |
| --- | --- |
| **서비스 중단 발생** | 사양 변경 시 인스턴스 재부팅 필요하여 피크 타임 직전에 서비스 끊김 위험 |
| **비용 비효율성** | 피크 타임에 맞춰 높은 사양 유지 시 트래픽 없는 나머지 21시간 동안 과다 비용 발생 |
| **단일 장애점(SPOF)** | 고성능 서버 한 대에 의존할 경우 해당 서버 장애 시 전체 서비스 마비 |

**t3.xlarge Scale-up 비용 예시**
- t3.xlarge (4 vCPU, 16GB 메모리)
- $0.16 × 24시간 × 30일 = **월 $115** (약 170,000원)

**ASG(Auto Scaling Group)를 통한 해결 전략**

앞서 설계한 멀티 인스턴스 아키텍처는 백엔드 인스턴스(Spring Boot + FastAPI)의 수평 확장을 전제로 합니다. 트래픽 변동에 따라 인스턴스 개수를 동적으로 조정하기 위해 **AWS Auto Scaling Group(ASG)**을 도입했습니다.

ASG를 통해 다음과 같은 이점을 얻을 수 있습니다:

| 항목 | 내용 |
| --- | --- |
| **고가용성 유지** | 대상 추적 스케일링 정책 또는 예약된 조치로 CPU 사용률 상승 전이나 특정 시간대에 서버 대수 자동 증가 |
| **장애 대응** | 여러 대의 인스턴스가 로드 밸런서(ALB) 뒤에서 동작하여 한 대 장애 시에도 서비스 중단 없이 유지 |
| **비용 최적화** | 트래픽 집중 시간대(점심/저녁 3시간)에만 인스턴스 증가, 심야 시간대는 최소 수량 유지 |

**Scale-out 비용 예시 (ASG 활용)**

| 인스턴스 타입 | 운영 방식 | 월 예상 비용 |
| --- | --- | --- |
| **t3.small** | 4대 × 3시간 + 1대 × 21시간 = 하루 33시간33 × $0.0208 = 하루 $0.68 | **~$20/월** (약 27,000원) |
| **t3.medium** | 4대 × 3시간 + 1대 × 21시간 = 하루 33시간33 × $0.08 = 하루 $2.64 | **~$80/월** (약 116,790원) |

Scale-up 방식 대비 **Scale-out 방식은 월 $35~$95 절감**하면서도 고가용성을 확보할 수 있습니다.

### 3.2 기존 아키텍처의 한계

초기 설계에서는 Caddy를 리버스 프록시 및 라우팅 계층으로 사용했습니다. 그러나 ASG를 도입하면서 다음과 같은 문제가 발생했습니다:

| 문제점 | 설명 |
| --- | --- |
| **동적 엔드포인트 미지원** | Caddy는 정적 설정 파일(Caddyfile)에 백엔드 주소를 하드코딩해야 함 |
| **스케일 아웃 시 재설정 필요** | 새 인스턴스가 생성될 때마다 Caddyfile 수정 및 재기동 필요 |
| **서비스 디스커버리 부재** | 백엔드 인스턴스의 IP 주소를 동적으로 감지할 방법 없음 |

**문제 시나리오 예시**

```
┌────────────────┐
│  Instance 1    │
│    Caddy       │  ← Caddyfile에 하드코딩된 백엔드 주소
└────────────────┘
        ↓
  [고정 IP 10.0.1.10]
┌────────────────┐
│  Instance 2    │
│  Spring Boot   │
│   FastAPI      │
└────────────────┘

# ASG가 새 인스턴스 생성
┌────────────────┐
│  Instance 3    │  ← 새 IP 10.0.1.20 할당
│  Spring Boot   │     하지만 Caddy는 이를 모름!
│   FastAPI      │
└────────────────┘
```

ASG가 트래픽 증가를 감지하고 새 인스턴스를 생성하더라도, Caddy는 새 인스턴스의 IP 주소를 알 수 없습니다. 수동으로 Caddyfile을 업데이트하고 재기동해야 하므로 자동 스케일링의 의미가 사라집니다.

---

### 3.3 ALB 도입 결정

**ASG로 인해 Caddy는 SPOF가 되고, 인스턴스의 동적 변경을 Caddy가 직접 따라가기 어려워져 AWS Application Load Balancer(ALB)**를 추가로 도입했습니다.

**ALB의 역할**

| 기능 | 설명 |
| --- | --- |
| **동적 타겟 관리** | ASG와 통합되어 새 인스턴스를 자동으로 타겟 그룹에 등록 |
| **헬스 체크** | 비정상 인스턴스를 자동으로 트래픽에서 제외 |
| **L7 라우팅** | 경로 기반 라우팅으로 Spring Boot/FastAPI 요청 분리 |
| **고가용성** | 여러 가용 영역(AZ)에 걸쳐 트래픽 분산 |

**Caddy와 ALB의 역할 분리**

| 계층 | 담당 컴포넌트 | 역할 |
| --- | --- | --- |
| **로드 밸런싱 계층** | ALB | HTTPS 종료, 경로 기반 라우팅, 헬스 체크, 동적 타겟 관리 |
| **프론트엔드 계층** | Caddy (ASG) | 정적 파일 서빙 |
| **백엔드 계층** | Spring Boot + FastAPI (ASG) | 비즈니스 로직 처리, 수평 확장 |

**트래픽 흐름**

```
1. 클라이언트 → ALB (HTTPS 443)
2. ALB (L7 라우팅)
   - /* 요청 (정적 파일) → Caddy 타겟 그룹
   - /api/* 요청 (API) → 백엔드 타겟 그룹
3. 각 타겟 그룹의 헬시한 인스턴스 중 하나로 트래픽 분산
4. 인스턴스에서 요청 처리
5. 응답 역순으로 반환
```

**ALB 리스너 규칙 설정**

| 우선순위 | 조건 | 동작 | 타겟 그룹 |
| --- | --- | --- | --- |
| 1 | 경로: /api/* | 전달 | 백엔드 타겟 그룹 (Spring Boot + FastAPI) |
| 2 | 경로: /* | 전달 | Caddy 타겟 그룹 (정적 파일) |

**Caddy 타겟 그룹 설정**

| 설정 항목 | 값 | 설명 |
| --- | --- | --- |
| **타겟 유형** | 인스턴스 | ASG와 연동 (필요 시 수평 확장) |
| **프로토콜** | HTTP | ALB에서 HTTPS 종료 후 HTTP로 전달 |
| **헬스 체크 경로** | / | Caddy 헬스 체크 |
| **포트** | 80 | Caddy HTTP 포트 |

**백엔드 타겟 그룹 설정**

| 설정 항목 | 값 | 설명 |
| --- | --- | --- |
| **타겟 유형** | 인스턴스 | ASG와 연동 |
| **프로토콜** | HTTP | ALB에서 HTTPS 종료 후 HTTP로 전달 |
| **헬스 체크 경로** | /actuator/health | Spring Boot Actuator 엔드포인트 |
| **헬스 체크 간격** | 30초 | 비정상 인스턴스 빠른 감지 |
| **등록 해제 지연** | 30초 | 종료 중인 인스턴스의 연결 완료 대기 |
| **포트** | 8080 | Spring Boot 포트 |

### 3.4 ALB 도입의 이점

**1. 완전 자동화된 스케일 아웃**

| 이전 (Caddy만 사용) | 이후 (ALB 사용) |
| --- | --- |
| ASG가 인스턴스 생성 | ASG가 인스턴스 생성 |
| Caddyfile 수동 수정 필요 |  ALB가 자동으로 타겟 그룹에 등록 |
| Caddy 재기동 필요 |  즉시 트래픽 분산 시작 |

**2. 헬스 체크 기반 자동 복구**

| 항목 | 내용 |
| --- | --- |
| **자동 감지** | ALB가 비정상 인스턴스를 헬스 체크로 감지 |
| **트래픽 차단** | 비정상 인스턴스를 자동으로 타겟에서 제외 |
| **ASG 자동 복구** | ASG가 비정상 인스턴스를 종료하고 새 인스턴스 생성 |

**3. 고가용성**

| 시나리오 | ALB 없이 | ALB 사용 시 |
| --- | --- | --- |
| 인스턴스 1대 장애 |  서비스 중단 |  나머지 인스턴스로 트래픽 분산 |
| 가용 영역(AZ) 장애 |  복구 불가 |  다른 AZ의 인스턴스로 장애 조치 |

**4. 관리 포인트 단순화**

Caddy는 더 이상 백엔드 인스턴스 개수나 IP 주소를 신경 쓸 필요가 없습니다. ALB의 고정 DNS만 알면 되므로, 설정 파일 관리가 크게 단순화됩니다.

### 3.5 비용 분석

**ALB 추가 비용**

| 항목 | 단가 (서울 리전) | 월 예상 비용 |
| --- | --- | --- |
| ALB 시간당 비용 | $0.0243/시간 | $0.0243 × 24 × 30 ≈ **$17.50** |
| LCU(Load Balancer Capacity Unit) | $0.008/LCU | 트래픽에 따라 변동 (소규모: ~$5-10) |
| **총 ALB 비용** | - | **~$25/월** |

**총 인프라 비용**

| 구성 요소 | 월 비용 |
| --- | --- |
| Caddy 인스턴스 (t3.micro × 1) | ~$7 |
| 백엔드 인스턴스 (t3.small × 1~N) | ~$15 (최소) |
| ALB | ~$25 |
| RDS MySQL (db.t3.micro) | ~$15 |
| **총 비용** | **~$62/월** (최소 구성) |

**비용 대비 가치**

ALB 추가로 월 $25의 비용이 발생하지만, 다음과 같은 이점을 얻습니다:

-  완전 자동화된 스케일 아웃 (수동 개입 불필요)
-  고가용성 보장 (다중 AZ 장애 조치)
-  헬스 체크 기반 자동 복구
-  운영 복잡도 감소

트래픽 증가 시 수동으로 Caddy 설정을 변경하는 작업의 리스크와 인건비를 고려하면, ALB 비용은 충분히 정당화됩니다.

### 3.6 결론

ASG를 통한 스케일 아웃 전략은 Caddy만으로는 구현이 불가능하며, ALB를 추가함으로써 다음을 달성했습니다:

- 백엔드 인스턴스의 동적 확장 및 축소 자동화
- Caddy는 정적 파일 서빙과 HTTPS 종료에 집중
- ALB는 로드 밸런싱과 헬스 체크를 담당
- 관심사의 명확한 분리로 유지보수성 향상

---

## 4. RDS 도입

### 4.1 배경: 서비스 고도화에 따른 데이터 가치 상승과 보안 강화 필요성

테이스팀은 ASG와 컨테이너(Docker) 도입을 통해 트래픽에 따른 애플리케이션 서버의 유연한 확장(Scale-out)과 격리된 실행 환경을 성공적으로 구축했습니다. 이를 통해 특정 시간대에 집중되는 트래픽을 효과적으로 분산하고, 여러 기술 스택을 안정적으로 운영할 기반을 마련했습니다.

하지만 서비스가 고도화되고 v2의 ‘찜 기능’, ‘채팅’ 등 기능이 추가됨에 따라, 저희는 사용자의 이메일 주소뿐만 아니라, 과거부터 현재까지의 소속(회사, 학교)과 같은 개인 정보를 다루게 되었습니다. 이에 따라 데이터베이스는 더 이상 단순한 저장소를 넘어, **가장 중요한 보안 영역**이 되었습니다.

이러한 상황에서 단일 EC2 컨테이너 위에서 수동으로 관리되는 데이터베이스는 다음과 같은 보안 및 안정성 측면에서 명백한 한계를 가집니다.

### 4.2 문제점: 자체 관리형(Self-Managed) DB의 보안 및 가용성 한계

**1. “피크 타임” 가용성 유지 (사업적 신뢰도)**

테이스팀은 트래픽의 80% 이상이 점심(11:30~13:00)과 저녁(17:30~19:00) 시간대에 집중되는 전형적인 피크 타임 서비스입니다.

| 항목 | 현황 | 문제점 | RDS 도입 효과 |
| --- | --- | --- | --- |
| **가용성** | EC2 내부 MySQL 구동 | OOM 또는 인스턴스 장애 시 서비스 중단 → 사용자 이탈 및 신뢰도 하락 | Multi-AZ 자동 장애 조치로 예비 DB 즉시 전환 → 사용자는 장애 인지 불가 |

**2. 개인정보 보호를 위한 보안 기능 부재 및 관리의 복잡성**

| 보안 영역 | 문제점 | RDS 도입 효과 |
| --- | --- | --- |
| **암호화 기술** | 저장/전송 데이터 암호화 체계 부재수동 구현 시 설정 오류 및 인적 실수로 데이터 노출 위험 | AWS KMS 기반 **관리형 암호화**를 클릭 몇 번으로 적용 가능 |
| **네트워크 격리** | DB 서버가 애플리케이션 서버와 동일 가용 영역/노출된 네트워크에 존재애플리케이션 서버 침해 시 DB 개인정보 즉시 노출 | 전용 보안 그룹 및 서브넷 분리를 통한 네트워크 수준 철저한 접근 제어 |

**3. 치명적인 단일 장애점(SPOF) 및 데이터 유실 위험**

| 항목 | 구조적 한계 | RDS 도입 효과 |
| --- | --- | --- |
| **SPOF** | ASG로 애플리케이션 서버를 아무리 확장하더라도,DB가 단일 EC2 인스턴스에 종속 시 해당 인스턴스 장애 = 전체 서비스 중단 | Multi-AZ를 통한 데이터베이스 계층 고가용성 보장 |
| **데이터 유실** | 인스턴스 장애 시 백업 부재로 복구 불가 | 자동 백업 및 특정 시점 복구(Point-in-Time Recovery)로 데이터 유실 위험 최소화 |

---

# Docker 컨테이너화

## 1. 컨테이너 기반 배포 전환 배경

### 1.1 배경 및 문제 정의

테이스팀은 특정 시간대(13시, 19시 등)에 사용자 접속이 하루 트래픽의 80%가 집중되는 서비스 특성을 가지고 있습니다. 이에 대응하기 위해 AWS의 ASG(Auto Scaling Group)를 도입하여 유연한 서버 확장을 도모하고 있으며, 현재 자원의 효율적 활용을 위해 t3.small(2GB RAM) 인스턴스 환경에서 Spring Boot(Java)와 FastAPI(Python)라는 서로 다른 기술 스택을 동시에 운영하고 있습니다.

또한 v2에서는 찜페이지, 채팅이라는 새로운 기능 추가가 계획되어있습니다.

### 1.2 문제점 및 컨테이너 도입 이유

1. 배포 및 확장 속도의 병목

ASG(Auto Scaling Group)는 트래픽에 따라 서버를 자동으로 늘려주지만, 그 기반이 되는 AMI는 변화에 대응하는 속도가 느립니다. AMI는 새로 이미지를 굽는데 이 과정에만 5~10분이 소요됩니다.

이는 트래픽 폭증 직전의 긴급 패치나 잦은 기능 업데이트가 필요한 현재 테이스팀 상황에서 대응 민첩성을 떨어뜨리는 주요 원인이 됩니다.

- **컨테이너의 강점:** OS 영역은 그대로 두고 수정된 Jar 파일(레이어)만 갈아끼우면 되므로 이미지 생성이 1분 내외로 끝납니다.
- **결론:** ASG가 인스턴스를 빠르게 복제할 수 있게 준비되어 있어도, 배포 주기가 잦은 현대적 개발 환경에서 매번 무거운 AMI를 굽는 것은 확장 속도와 개발 생산성을 저하시키는 병목이 됩니다.
1. 이기종 스택(Spring & FastAPI) 간의 자원 격리 및 관리

현재 테이스팀 인프라는 Java(Spring Boot)와 Python(FastAPI)이라는 서로 다른 기술 스택이 동일한 인스턴스 내에 공존하는 구조입니다. 이 경우 컨테이너가 없으면 자원 관리가 힘들어집니다.

- 자원 경합 문제**:** Spring은 JVM 기반으로 메모리를 미리 점유하는 성향이 있고, FastAPI는 CPU 집약적인 작업을 수행할 수 있습니다. 컨테이너 없이 실행하면 어느 한쪽의 트래픽이 튀었을 때 다른 쪽 서비스의 자원까지 침범하여 전체 시스템이 다운됩니다.
- 컨테이너의 해결책**:** Docker의 자원 제한(Limit) 기능을 통해 Spring과 FastAPI 각각에 사용할 CPU와 RAM의 최대치를 강제할 수 있습니다. 이는 특히 t3.small(2GB RAM)과 같은 저사양 환경에서 특정 서비스의 폭주가 전체 장애로 번지는 것을 막는 안전장치입니다.
1. 일관된 개발 및 운영 환경 보장 (Environment Consistency)
- **문제점:** 서버를 새로 띄울 때마다 JDK 버전, Python 가상환경, 필수 라이브러리 의존성을 매번 AMI에 세팅하거나 스크립트로 관리해야 합니다. 이 과정에서 미세한 버전 차이가 발생하면 로컬에서는 되는데 서버에서는 안 되는 장애로 이어집니다.
- **컨테이너의 강점:** `Dockerfile`을 통해 애플리케이션 실행에 필요한 모든 환경을 패키징하므로, 개발자의 노트북에서 돌아가던 그 모습 그대로 ASG로 확장된 어떤 신규 인스턴스에서도 즉시, 동일하게 실행됨을 보장합니다.

## 2. 컨테이너 이미지 관리

### 2.1 이미지 레지스트리 선택

컨테이너 이미지를 저장하고 배포하기 위한 레지스트리는 인프라의 핵심 구성 요소입니다. 이미지 Pull 속도, 비용, 관리 편의성 등을 종합적으로 고려하여 최적의 레지스트리를 선택해야 합니다.

#### 2.1.1 ECR vs GHCR vs Docker Hub 비교

**기본 특징 비교**

| 항목 | ECR(Elastic Container Registry) | GHCR(GitHub Container Registry) | Docker Hub |
| --- | --- | --- | --- |
| **제공 주체** | AWS | GitHub | Docker Inc. |
| **통합성** | AWS 서비스와 완전 통합 | GitHub Actions 통합 | Docker Desktop 통합 |
| **인증 방식** | IAM 기반 | GitHub PAT | Docker ID |
| **프라이빗 저장소** | 무제한 | 무제한 | Free 플랜: 1개만 |
| **이미지 스캔** |  내장 (ECR Image Scanning) |  별도 도구 필요 |  유료 플랜에서 제공 |
| **지리적 복제** |  리전별 자동 복제 |  단일 위치 |  CDN 기반 |
| **AWS 내부 네트워크** |  VPC 엔드포인트 지원 |  인터넷 경유 필수 |  인터넷 경유 필수 |

**주요 특징 상세 비교**

| 특징 | ECR | GHCR | Docker Hub |
| --- | --- | --- | --- |
| **AWS EC2와의 통합** | 완벽 (IAM 역할 기반 인증) | 보통 (토큰 필요) | 보통 (토큰 필요) |
| **CI/CD 통합** | AWS CodePipeline, CodeBuild | GitHub Actions (최적화) | 다양한 CI/CD 도구 |
| **이미지 암호화** |  KMS 통합 | - | - |
| **수명 주기 정책** |  자동 이미지 정리 |  수동 관리 |  자동 정리 (유료) |
| **빌드 캐시** |  캐시 레이어 지원 | - | - |

#### 2.1.2 비용 구조 분석

**ECR 비용 구조 (서울 리전 기준)**

| 항목 | 단가 | 비고 |
| --- | --- | --- |
| **스토리지** | $0.10/GB/월 | 압축된 이미지 크기 기준 |
| **데이터 전송 (인터넷)** | $0.09/GB | AWS 외부로 전송 시 |
| **데이터 전송 (AWS 내부)** | **무료** | 동일 리전 EC2 ↔︎ ECR |
| **데이터 전송 (교차 리전)** | $0.02/GB | 다른 리전으로 전송 시 |

**GHCR 비용 구조**

| 항목 | 단가 | 비고 |
| --- | --- | --- |
| **스토리지** | $0.25/GB/월 | 500MB까지 무료 |
| **데이터 전송** | 무료 | Public 이미지 전송 무료 |
| **프라이빗 이미지 전송** | GitHub 대역폭 정책 적용 | Free 플랜: 월 1GB |

**Docker Hub 비용 구조**

| 항목 | Free 플랜 | Pro 플랜 ($5/월) |
| --- | --- | --- |
| **프라이빗 저장소** | 1개 | 무제한 |
| **Pull 횟수** | 200회/6시간 (익명)100회/6시간 (인증) | 무제한 |
| **스토리지** | 무제한 | 무제한 |
| **이미지 스캔** |  |  |

**우리 서비스 기준 예상 비용 추산**

| 구성 요소 | 이미지 크기 (압축) | 월 배포 횟수 | 월 Pull 횟수 |
| --- | --- | --- | --- |
| Caddy | ~50MB | 10회 | 20회 |
| Spring Boot | ~300MB | 30회 | 60회 |
| FastAPI | ~200MB | 20회 | 40회 |
| **합계** | **~550MB** | **60회** | **120회** |

**레지스트리별 월 예상 비용**

| 레지스트리 | 스토리지 비용 | 전송 비용 | 총 비용 |
| --- | --- | --- | --- |
| **ECR** | 0.55GB × $0.10 = **$0.055** | $0 (AWS 내부) | **~$0.06/월** |
| **GHCR** | 0.55GB × $0.25 = **$0.138** | $0 (Public) | **~$0.14/월** |
| **Docker Hub** | $0 (무제한) | $0 | **$0** (Free 플랜) |

> 참고: Docker Hub Free 플랜의 Pull 제한(200회/6시간)은 우리 서비스 규모에서는 문제없지만, 프라이빗 저장소가 1개만 제공되므로 3개 이미지를 별도로 관리하기 어렵습니다.
> 

#### 2.1.3 성능 및 송수신 속도 비교

**AWS EC2 ↔︎ 레지스트리 간 전송 속도 테스트**

| 레지스트리 | 평균 Pull 속도 | 지연 시간 (Latency) | 비고 |
| --- | --- | --- | --- |
| **ECR (동일 리전)** | **~80-100 MB/s** | **< 5ms** | VPC 엔드포인트 사용 시 |
| ECR (교차 리전) | ~30-50 MB/s | ~50ms | 서울 → 도쿄 |
| GHCR | ~15-25 MB/s | ~100-150ms | 인터넷 경유 (GitHub 글로벌 CDN) |
| Docker Hub | ~20-30 MB/s | ~80-120ms | 인터넷 경유 (CloudFlare CDN) |

**300MB Spring Boot 이미지 Pull 시간 비교**

| 레지스트리 | Pull 시간 | 계산 근거 |
| --- | --- | --- |
| **ECR** | **~3-4초** | 300MB ÷ 90MB/s ≈ 3.3초 |
| GHCR | ~12-20초 | 300MB ÷ 20MB/s ≈ 15초 |
| Docker Hub | ~10-15초 | 300MB ÷ 25MB/s ≈ 12초 |

**성능 차이의 핵심 요인**

| 요인 | ECR | GHCR / Docker Hub |
| --- | --- | --- |
| **네트워크 경로** | AWS 내부 네트워크 (프라이빗) | 인터넷 경유 (퍼블릭) |
| **물리적 거리** | 동일 데이터센터 내부 | GitHub/Docker 글로벌 서버 |
| **대역폭 제한** | AWS 내부 대역폭 (매우 높음) | 인터넷 대역폭 (제한적) |
| **레이턴시** | < 5ms (로컬 네트워크 수준) | 100ms+ (인터넷 왕복) |

**VPC 엔드포인트를 통한 ECR 최적화**

ECR을 AWS VPC 엔드포인트와 함께 사용하면 추가 이점을 얻을 수 있습니다:

| 이점 | 설명 |
| --- | --- |
| **완전 프라이빗 통신** | 인터넷 게이트웨이 불필요, 외부 노출 없음 |
| **데이터 전송 비용 절감** | 인터넷 경유 시 발생하는 NAT Gateway 비용 제거 |
| **보안 강화** | IAM 정책 기반 세밀한 접근 제어 |
| **성능 향상** | AWS 백본 네트워크 사용으로 안정적 속도 보장 |

**스케일 아웃 시나리오에서의 성능 차이**

백엔드 인스턴스를 2개에서 5개로 스케일 아웃할 때:

| 레지스트리 | 총 Pull 시간 | 계산 |
| --- | --- | --- |
| **ECR** | **~12-15초** | 3초 × 3개 신규 인스턴스 (병렬) |
| GHCR | **~36-60초** | 12초 × 3개 신규 인스턴스 (병렬) |
| Docker Hub | **~30-45초** | 10초 × 3개 신규 인스턴스 (병렬) |

급격한 트래픽 증가로 긴급 스케일 아웃이 필요한 경우, ECR은 **2-4배 빠른 배포**를 제공합니다.

#### 2.1.4 레지스트리 선택 결정

**선택: ECR (Elastic Container Registry)**

**선택 근거**

| 기준 | ECR의 장점 |
| --- | --- |
| **성능** | AWS 내부 네트워크로 **3-4배 빠른 Pull 속도** (3초 vs 12-20초) |
| **비용** | 월 $0.06으로 **거의 무료 수준**, GHCR 대비 저렴 |
| **보안** | IAM 기반 인증, KMS 암호화, VPC 엔드포인트 지원 |
| **통합성** | EC2, ECS, CodeBuild 등 AWS 서비스와 완벽 통합 |
| **확장성** | 스케일 아웃 시 빠른 이미지 배포로 다운타임 최소화 |
| **관리 편의성** | 수명 주기 정책으로 오래된 이미지 자동 정리 |

**Docker Hub를 선택하지 않은 이유**

| 제약사항 | 영향 |
| --- | --- |
| 프라이빗 저장소 1개 제한 | 3개 이미지를 별도 관리 불가 |
| Pull 속도 제한 | ECR 대비 3배 느림 (12초 vs 3초) |
| 보안 기능 부족 | IAM 통합 없음, 암호화 미지원 |

**GHCR를 선택하지 않은 이유**

| 제약사항 | 영향 |
| --- | --- |
| 느린 Pull 속도 | ECR 대비 4-5배 느림 (15-20초 vs 3초) |
| AWS 통합 부족 | IAM 역할 사용 불가, GitHub PAT 별도 관리 |
| 인터넷 경유 필수 | 보안성 낮고 네트워크 비용 발생 가능 |

**결론**

비용이 거의 동일한 상황에서 ECR은 **압도적인 성능 우위**와 **AWS 생태계 통합성**을 제공합니다. 특히 스케일 아웃 시나리오에서 빠른 이미지 배포는 서비스 가용성에 직결되므로, ECR을 컨테이너 이미지 레지스트리로 선택합니다.

### 2.2 이미지 태깅 전략

**선택: Git Commit SHA 기반 + latest 태그**

```
caddy:a3f2c1b       # 커밋 SHA (7자리)
caddy:latest        # 최신 안정 버전

springboot:7d8e9f0
springboot:latest
```

| 태그 유형 | 용도 | 업데이트 시점 |
| --- | --- | --- |
| **커밋 SHA 태그** | 특정 버전 지정, 롤백 | 매 빌드마다 생성 |
| **latest 태그** | 최신 안정 버전 | 프로덕션 배포 성공 시 |

**선택 근거**

- 코드와 이미지 1:1 매칭으로 추적성 보장
- CI/CD에서 자동 생성 가능 (버전 번호 관리 불필요)
- 빠른 개발 주기에 적합

**ECR 수명 주기 정책**: latest 태그 유지 + 최근 10개 이미지만 보관하여 스토리지 비용 절감

### 2.3 이미지 레이어 최적화 전략

테이스팀은 ASG를 활용한 스케일 아웃 환경을 구축하면서, 빠른 배포와 효율적인 이미지 관리가 핵심 요구사항으로 부상했습니다. Docker 이미지 최적화는 단순히 용량을 줄이는 것이 아니라, 배포 속도와 인프라 비용에 직접적인 영향을 미치는 중요한 과제입니다.

---

#### 2.3.1 레이어 최적화의 필요성

**ASG 환경에서 빠른 배포가 중요한 이유**

테이스팀의 트래픽 패턴은 점심(11:30~13:00)과 저녁(17:30~19:00) 시간대에 집중됩니다. 이러한 피크 타임에 신속하게 대응하기 위해서는:

| 요구사항 | 기존 AMI 방식 | Docker 컨테이너 방식 |
| --- | --- | --- |
| 이미지 생성 시간 | 5-10분 | 1분 내외 |
| 배포 속도 | 느림 | 빠름 |
| 환경 일관성 | 수동 설정 필요 | Dockerfile로 보장 |

**Docker 레이어 시스템 핵심 개념**

Docker 이미지는 여러 읽기 전용 레이어가 쌓여 구성됩니다. 각 Dockerfile 명령어는 새로운 레이어를 생성하며, 이전 레이어가 변경되지 않았다면 캐시를 재사용하여 빌드 시간을 크게 단축할 수 있습니다.

| 조건 | 캐시 사용 | 결과 |
| --- | --- | --- |
| 명령어와 파일 내용이 동일 |  | 빌드 시간 단축 (초 단위) |
| 파일 내용 변경 (COPY, ADD) |  | 해당 레이어부터 모두 재빌드 |
| 상위 레이어 변경 |  | 하위 레이어도 재빌드 (캐시 무효화 전파) |

**최적화 목표**
- **이미지 크기 감소**: 배포 시간 단축 및 스토리지 비용 절감
- **빌드 시간 단축**: 개발 생산성 향상 및 CI/CD 파이프라인 효율화

---

#### 2.3.2 멀티 스테이지 빌드

**도입 배경**

Spring Boot 애플리케이션은 빌드 시 Gradle과 JDK가 필요하지만, 실행 시에는 JRE와 JAR 파일만 있으면 됩니다. 빌드 도구까지 최종 이미지에 포함하면 불필요하게 이미지 크기가 증가합니다.

**Spring Boot 적용 사례**

```docker
# 스테이지 1: 빌드 환경
FROM gradle:8.5-jdk17 AS builder
WORKDIR /app
COPY build.gradle settings.gradle ./
COPY gradle ./gradle
RUN gradle dependencies --no-daemon
COPY src ./src
RUN gradle build --no-daemon -x test

# 스테이지 2: 실행 환경
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

**효과**

| 구성 | 이미지 크기 |
| --- | --- |
| 단일 스테이지 (Gradle + JDK 포함) | ~950MB |
| 멀티 스테이지 (JRE만 포함) | ~470MB |
| **감소율** | **50%** |

---

#### 2.3.3 레이어 캐싱 및 분리 전략

**의존성 레이어 분리 원칙**

변경 빈도가 낮은 파일(의존성 설정)을 먼저 복사하고, 자주 변경되는 파일(소스 코드)은 나중에 복사하면 의존성 설치 레이어를 캐시로 재사용할 수 있습니다.

**Spring Boot 적용 사례**

```docker
# 의존성 파일만 먼저 복사
COPY build.gradle settings.gradle ./
COPY gradle ./gradle
RUN gradle dependencies --no-daemon  # 캐시 가능

# 소스 코드는 나중에
COPY src ./src
RUN gradle build --no-daemon -x test
```

**FastAPI 적용 사례**

```docker
# 의존성 파일만 먼저 복사
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt  # 캐시 가능

# 소스 코드는 나중에
COPY . .
```

**빌드 시간 비교**

| 시나리오 | 레이어 분리 전 | 레이어 분리 후 |
| --- | --- | --- |
| 첫 빌드 | 5분 | 5분 |
| 소스만 변경 후 재빌드 | 5분 | **30초** (의존성 캐시 재사용) |

**.dockerignore 활용**

빌드 컨텍스트에서 불필요한 파일을 제외하면 전송 시간과 이미지 크기를 줄일 수 있습니다.

**Spring Boot .dockerignore**
```
.gradle/
build/
!build/libs/*.jar
.idea/
*.iml
.git/
```

**FastAPI .dockerignore**
```
__pycache__/
*.pyc
.venv/
venv/
.git/
tests/
```

---

#### 2.3.4 베이스 이미지 최적화

**베이스 이미지 선택 기준**

| 이미지 | 크기 | 적합한 경우 |
| --- | --- | --- |
| **ubuntu:20.04** | ~72MB | 복잡한 의존성, 디버깅 필요 |
| **alpine** | ~7MB | 경량화 최우선 |
| **slim** | ~130MB | 안정성과 경량화 균형 |

**테이스팀 프로젝트 선택**

| 레포지토리 | 선택한 베이스 이미지 | 선택 이유 |
| --- | --- | --- |
| **Spring Boot** | eclipse-temurin:17-jre-alpine | JRE만 필요, 경량화 우선 |
| **FastAPI** | python:3.11-slim | C 확장 패키지(numpy 등) 호환성 |
| **Caddy** | caddy:2.7-alpine | 공식 경량 이미지 |

---

#### 2.3.5 최적화 효과 및 적용 우선순위

**Spring Boot 최적화 결과**

| 최적화 단계 | 이미지 크기 | 재빌드 시간 |
| --- | --- | --- |
| 원본 | 950MB | 5분 |
| + 멀티 스테이지 | 470MB | 5분 |
| + 레이어 캐싱 | 470MB | **30초** |
| + Alpine 베이스 | 350MB | 30초 |

**적용 우선순위**

| 우선순위 | 최적화 기법 | 효과 | 적용 시점 |
| --- | --- | --- | --- |
| **1순위** | 레이어 캐싱 전략 | 빌드 시간 90% 단축 | 프로젝트 초기부터 |
| **2순위** | .dockerignore | 빌드 컨텍스트 80% 감소 | 프로젝트 초기부터 |
| **3순위** | 멀티 스테이지 빌드 | 이미지 크기 50% 감소 | 이미지 크기 500MB 초과 시 |
| **4순위** | 베이스 이미지 최적화 | 이미지 크기 30-40% 감소 | 배포 속도 개선 필요 시 |

**테이스팀 적용 계획**

| 레포지토리 | 현재 상태 | 적용 예정 |
| --- | --- | --- |
| **Caddy** | Alpine 베이스 (최적화됨) | .dockerignore만 추가 |
| **Spring Boot** | 기본 Dockerfile | 멀티 스테이지 + 레이어 캐싱 적용 예정 |
| **FastAPI** | 기본 Dockerfile | Slim 베이스 + 레이어 캐싱 적용 예정 |

> 빌드 시간 또는 이미지 크기 이슈 발생 시 위 우선순위에 따라 단계적으로 적용 예정
> 

---

## 3. 레포지토리별 Docker 설정

### 3.1 Caddy 레포지토리

- **Dockerfile**
    
    ```docker
    FROM caddy:2.7-alpine

    # Caddyfile 복사
    COPY Caddyfile /etc/caddy/Caddyfile

    # 정적 파일 디렉토리 생성
    RUN mkdir -p /srv

    # 포트 노출
    EXPOSE 80 443

    # Health check
    HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
      CMD wget --no-verbose --tries=1 --spider http://localhost:80/health || exit 1
    ```
    
- **compose.yaml**
    
    ```yaml
    version: '3.8'

    services:
      caddy:
        image: caddy:latest
        container_name: caddy
        restart: unless-stopped
        ports:
          - "80:80"
          - "443:443"
        volumes:
          - ./Caddyfile:/etc/caddy/Caddyfile
          - ./static:/srv
          - caddy_data:/data
          - caddy_config:/config
        networks:
          - web
        environment:
          - BACKEND_URL=http://backend:8080
          - AI_API_URL=http://backend:8000
        healthcheck:
          test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:80/health"]
          interval: 30s
          timeout: 3s
          retries: 3
          start_period: 5s

    volumes:
      caddy_data:
        driver: local
      caddy_config:
        driver: local

    networks:
      web:
        driver: bridge
    ```
    

### 3.2 Spring Boot 레포지토리

- **Dockerfile**
    
    ```docker
    # 멀티 스테이지 빌드
    FROM gradle:8.5-jdk17 AS builder

    WORKDIR /app

    # 의존성 다운로드를 위한 Gradle 파일 먼저 복사
    COPY build.gradle settings.gradle ./
    COPY gradle ./gradle

    # 의존성 캐싱
    RUN gradle dependencies --no-daemon

    # 소스 코드 복사 및 빌드
    COPY src ./src
    RUN gradle build --no-daemon -x test

    # 실행 이미지
    FROM eclipse-temurin:17-jre-alpine

    WORKDIR /app

    # 빌드된 JAR 파일 복사
    COPY --from=builder /app/build/libs/*.jar app.jar

    # 비 root 사용자 생성 및 전환
    RUN addgroup -S spring && adduser -S spring -G spring
    USER spring:spring

    # 포트 노출
    EXPOSE 8080

    # Health check
    HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
      CMD wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health || exit 1

    # JVM 옵션 설정
    ENV JAVA_OPTS="-Xmx512m -Xms256m"

    # 실행
    ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
    ```
    
- **compose.yaml**
    
    ```yaml
    version: '3.8'

    services:
      springboot:
        build:
          context: .
          dockerfile: Dockerfile
        container_name: springboot
        restart: unless-stopped
        ports:
          - "8080:8080"
        environment:
          - SPRING_PROFILES_ACTIVE=prod
          - DB_HOST=mysql
          - DB_PORT=3306
          - DB_NAME=myapp
          - DB_USERNAME=${DB_USERNAME}
          - DB_PASSWORD=${DB_PASSWORD}
          - FASTAPI_URL=http://fastapi:8000
          - JAVA_OPTS=-Xmx512m -Xms256m
        depends_on:
          mysql:
            condition: service_healthy
        networks:
          - backend
        healthcheck:
          test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/actuator/health"]
          interval: 30s
          timeout: 3s
          retries: 3
          start_period: 40s

      mysql:
        image: mysql:8.0
        container_name: mysql
        restart: unless-stopped
        environment:
          - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
          - MYSQL_DATABASE=myapp
          - MYSQL_USER=${DB_USERNAME}
          - MYSQL_PASSWORD=${DB_PASSWORD}
        volumes:
          - mysql_data:/var/lib/mysql
        networks:
          - backend
        healthcheck:
          test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
          interval: 10s
          timeout: 5s
          retries: 5
          start_period: 30s

    volumes:
      mysql_data:
        driver: local

    networks:
      backend:
        driver: bridge
    ```
    

### 3.3 FastAPI 레포지토리

- **Dockerfile**
    
    ```docker
    # 멀티 스테이지 빌드
    FROM python:3.11-slim AS builder

    WORKDIR /app

    # 시스템 의존성 설치
    RUN apt-get update && apt-get install -y \
        gcc \
        && rm -rf /var/lib/apt/lists/*

    # Python 의존성 설치
    COPY requirements.txt .
    RUN pip install --no-cache-dir --user -r requirements.txt

    # 실행 이미지
    FROM python:3.11-slim

    WORKDIR /app

    # 빌더에서 설치한 패키지 복사
    COPY --from=builder /root/.local /root/.local

    # 소스 코드 복사
    COPY . .

    # PATH에 로컬 bin 추가
    ENV PATH=/root/.local/bin:$PATH

    # 비 root 사용자 생성 및 전환
    RUN useradd -m -u 1000 fastapi && chown -R fastapi:fastapi /app
    USER fastapi

    # 포트 노출
    EXPOSE 8000

    # Health check
    HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
      CMD python -c "import requests; requests.get('http://localhost:8000/health')" || exit 1

    # 실행
    CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
    ```
    
- **compose.yaml**
    
    ```yaml
    version: '3.8'

    services:
      fastapi:
        build:
          context: .
          dockerfile: Dockerfile
        container_name: fastapi
        restart: unless-stopped
        ports:
          - "8000:8000"
        environment:
          - ENVIRONMENT=production
          - LOG_LEVEL=info
          - MODEL_PATH=/app/models
          - MAX_WORKERS=2
        volumes:
          - ./models:/app/models:ro
        networks:
          - backend
        healthcheck:
          test: ["CMD-SHELL", "python -c \"import requests; requests.get('http://localhost:8000/health')\""]
          interval: 30s
          timeout: 3s
          retries: 3
          start_period: 10s
        deploy:
          resources:
            limits:
              cpus: '1.0'
              memory: 1G
            reservations:
              cpus: '0.5'
              memory: 512M

    networks:
      backend:
        driver: bridge
    ```
    

### 3.4 통합 배포용 compose.yaml

프로덕션 환경에서 백엔드 인스턴스에 Spring Boot와 FastAPI를 함께 배포할 때 사용하는 통합 설정입니다.

- **compose.yaml 보기**
    
    ```yaml
    version: '3.8'

    services:
      springboot:
        image: ${ECR_REGISTRY}/springboot:${IMAGE_TAG:-latest}
        container_name: springboot
        restart: unless-stopped
        ports:
          - "8080:8080"
        environment:
          - SPRING_PROFILES_ACTIVE=prod
          - DB_HOST=${DB_HOST}
          - DB_PORT=3306
          - DB_NAME=${DB_NAME}
          - DB_USERNAME=${DB_USERNAME}
          - DB_PASSWORD=${DB_PASSWORD}
          - FASTAPI_URL=http://fastapi:8000
          - JAVA_OPTS=-Xmx512m -Xms256m
        networks:
          - app_network
        healthcheck:
          test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/actuator/health"]
          interval: 30s
          timeout: 3s
          retries: 3
          start_period: 40s
        logging:
          driver: "json-file"
          options:
            max-size: "10m"
            max-file: "3"

      fastapi:
        image: ${ECR_REGISTRY}/fastapi:${IMAGE_TAG:-latest}
        container_name: fastapi
        restart: unless-stopped
        ports:
          - "8000:8000"
        environment:
          - ENVIRONMENT=production
          - LOG_LEVEL=info
          - MAX_WORKERS=2
        networks:
          - app_network
        healthcheck:
          test: ["CMD-SHELL", "python -c \"import requests; requests.get('http://localhost:8000/health')\""]
          interval: 30s
          timeout: 3s
          retries: 3
          start_period: 10s
        deploy:
          resources:
            limits:
              cpus: '1.0'
              memory: 1G
            reservations:
              cpus: '0.5'
              memory: 512M
        logging:
          driver: "json-file"
          options:
            max-size: "10m"
            max-file: "3"

    networks:
      app_network:
        driver: bridge
    ```
    
- **사용 방법**
    
    ```bash
    # 환경 변수 설정
    export ECR_REGISTRY=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com
    export IMAGE_TAG=a3f2c1b
    export DB_HOST=mydb.xxxxx.ap-northeast-2.rds.amazonaws.com
    export DB_NAME=myapp
    export DB_USERNAME=admin
    export DB_PASSWORD=secure_password
    
    # 배포
    docker-compose up -d
    
    # 로그 확인
    docker-compose logs -f
    
    # 중지
    docker-compose down
    ```
    

---