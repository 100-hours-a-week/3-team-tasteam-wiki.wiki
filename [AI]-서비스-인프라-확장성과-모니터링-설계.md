# 프로덕션 인프라 구조 및 모니터링

## 목차
1. [개요](#개요)
2. [현재 구현된 서빙 인프라](#현재-구현된-서빙-인프라)
3. [현재 구현된 모니터링 도구](#현재-구현된-모니터링-도구)
4. [관련 문서](#관련-문서)

---

## 개요

본 문서는 현재 구현된 레스토랑 리뷰 분석 API 서비스의 서빙 인프라 구조와 모니터링 도구를 설명합니다.

### 서비스 특성

- **서비스 유형**: 실시간 LLM 기반 텍스트 분석 API
- **주요 워크로드**: 
  - 감성 분석 (대표 벡터 TOP-K 방식)
  - 리뷰 요약 (RAG 패턴, aspect 기반 요약)
  - 강점 추출 (구조화된 파이프라인: Step A~H)
  - 이미지 검색 (Query Expansion 지원)
- **리소스 집약적**: GPU 메모리 14GB+ 필요 (Qwen2.5-7B-Instruct)
- **최적화 기법**:
  - 대표 벡터 TOP-K 방식: 토큰 사용량 60-80% 감소, 처리 시간 50-70% 단축
  - 우선순위 큐 (Prefill 비용 기반): 작은 요청 TTFT 30-40% 개선, SLA 준수율 85% → 92% 향상
  - 동적 배치 크기: 리뷰 길이 기반 자동 조정
  - 세마포어 제한: OOM 방지

---

## 현재 구현된 서빙 인프라

### 1. 전체 아키텍처

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Client Layer (API Consumer)                      │
│                    (HTTP/REST API 요청 및 응답)                          │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  RunPod Pod (상시 GPU 서버)                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Presentation Layer                                              │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  FastAPI Application (src/api/)                           │ │  │
│  │  │  ┌────────────────────────────────────────────────────┐ │ │  │
│  │  │  │  API Routers (src/api/routers/)                     │ │ │  │
│  │  │  │  ├── sentiment.py    (감성 분석 엔드포인트)         │ │ │  │
│  │  │  │  ├── llm.py          (LLM 요약/강점 추출)           │ │ │  │
│  │  │  │  └── vector.py       (벡터 검색/관리)               │ │ │  │
│  │  │  └────────────────────────────────────────────────────┘ │ │  │
│  │  │  ┌────────────────────────────────────────────────────┐ │ │  │
│  │  │  │  Dependencies (src/api/dependencies.py)            │ │ │  │
│  │  │  │  - get_llm_utils()      (LLMUtils 싱글톤)          │ │ │  │
│  │  │  │  - get_sentiment_analyzer() (SentimentAnalyzer)    │ │ │  │
│  │  │  │  - get_vector_search()  (VectorSearch)             │ │ │  │
│  │  │  │  - get_encoder()        (SentenceTransformer)      │ │ │  │
│  │  │  │  - get_qdrant_client()  (QdrantClient)             │ │ │  │
│  │  │  └────────────────────────────────────────────────────┘ │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  Domain/Service Layer                                    │ │  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │ │  │
│  │  │  │ Sentiment    │  │ Vector       │  │ LLM          │    │ │  │
│  │  │  │ Analysis     │  │ Search       │  │ Utils        │    │ │  │
│  │  │  │ Module       │  │ Module       │  │ Module       │    │ │  │
│  │  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘    │ │  │
│  │  │         │                  │                  │            │ │  │
│  │  │         └──────────────────┴──────────────────┘            │ │  │
│  │  │                    │                                         │ │  │
│  │  │                    ▼                                         │ │  │
│  │  │         ┌─────────────────────┐                            │ │  │
│  │  │         │ Review Utils Module  │                            │ │  │
│  │  │         └─────────────────────┘                            │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  vLLM (로컬)                                              │ │  │
│  │  │  - Qwen2.5-7B-Instruct 모델 로드                        │ │  │
│  │  │  - Continuous Batching 자동 활용                         │ │  │
│  │  │  - 네트워크 오버헤드 없음                                 │ │  │
│  │  │  - 항상 메모리에 로드 (Cold Start 없음)                   │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Sentence     │    │   Qdrant     │    │  외부 Watchdog│
│  Transformer  │    │  (Vector DB) │    │  스크립트     │
│  (Embedding)  │    │  on-disk     │    │  - GPU 모니터링│
│               │    │  (MMAP 기반) │    │  - 자동 종료   │
│  jhgan/ko-    │    │              │    │  - RunPod API │
│  sbert-       │    │              │    │    제어       │
│  multitask    │    │              │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
```

### 2. RunPod Pod 환경

**구성:**
- **플랫폼**: RunPod Pod (상시 GPU 서버)
- **GPU 인스턴스**: RTX 3090, A100 등 (GPU 메모리 14GB+ 필요)
- **컨테이너**: Docker 컨테이너 기반 배포
- **네트워크**: Pod 내부에서 모든 서비스 실행 (네트워크 오버헤드 없음)

**특징:**
- **로컬 vLLM**: Pod 내부에서 vLLM 직접 실행
- **Cold Start 없음**: 모델이 항상 메모리에 로드
- **Continuous Batching**: vLLM의 자동 배치 처리 활용
- **비용 최적화**: 외부 Watchdog 스크립트로 유휴 시 자동 종료

### 3. FastAPI 애플리케이션

**구성:**
- **프레임워크**: FastAPI
- **포트**: 8001
- **API 엔드포인트**:
  - `/api/v1/sentiment/analyze` - 감성 분석
  - `/api/v1/sentiment/analyze/batch` - 배치 감성 분석
  - `/api/v1/llm/summarize` - 리뷰 요약
  - `/api/v1/llm/summarize/batch` - 배치 리뷰 요약
  - `/api/v1/llm/extract/strengths` - 강점 추출 (구조화된 파이프라인: Step A~H)
  - `/api/v1/vector/search/similar` - 유사 리뷰 검색
  - `/api/v1/vector/reviews/upsert` - 리뷰 Upsert
  - `/api/v1/vector/upload` - 벡터 데이터 업로드

**의존성 주입:**
- `get_llm_utils()`: LLMUtils 싱글톤
- `get_sentiment_analyzer()`: SentimentAnalyzer 팩토리
- `get_vector_search()`: VectorSearch 팩토리
- `get_encoder()`: SentenceTransformer 싱글톤
- `get_qdrant_client()`: QdrantClient 싱글톤

### 4. 로컬 vLLM

**구성:**
- **모델**: Qwen2.5-7B-Instruct
- **엔진**: vLLM (로컬 실행)
- **배치 처리**: Continuous Batching 자동 활용
- **동적 배치 크기**: 리뷰 길이 기반 자동 조정
- **세마포어**: 동시 처리 배치 수 제한 (OOM 방지)
- **우선순위 큐**: Prefill 비용 기반 태스크 스케줄링 (SLA 보호)
  - Prefill 비용은 입력 토큰 수로 정확히 예측 가능
  - Shortest Job First (SJF) 알고리즘 적용
  - 작은 요청 우선 처리로 SLA 보호
  - TTFT 30-40% 개선 (2.5초 → 1.8초)
  - SLA 준수율 85% → 92% 향상

**특징:**
- **네트워크 오버헤드 없음**: Pod 내부에서 직접 실행
- **Cold Start 없음**: 모델이 항상 메모리에 로드
- **높은 처리량**: Continuous Batching으로 처리량 향상
- **대표 벡터 TOP-K 방식**: 감성 분석, 요약, 강점 추출에서 컨텍스트 크기 최적화
  - 레스토랑의 대표 벡터 주위에서 TOP-K 리뷰 검색 (기본값: 20개)
  - 토큰 사용량 60-80% 감소
  - 처리 시간 50-70% 단축

### 5. SentenceTransformer (임베딩)

**구성:**
- **모델**: jhgan/ko-sbert-multitask
- **용도**: 텍스트 벡터 인코딩
- **최적화**: GPU 사용, FP16 양자화

### 6. Qdrant (벡터 데이터베이스)

**구성:**
- **모드**: on-disk (MMAP 기반)
- **용도**: 벡터 검색 및 저장
- **컬렉션**:
  - `reviews_collection`: 리뷰 벡터 저장
  - `restaurant_vectors`: 레스토랑 대표 벡터 저장 (대표 벡터 TOP-K 방식에서 사용)

**특징:**
- **MMAP 기반**: OS 레벨 페이지 캐시 활용
- **메모리 효율성**: RAM 사용 최소화
- **영속성**: 디스크에 데이터 저장
- **비용 최적화**: 별도 서버 프로세스 불필요
- **대표 벡터 활용**: 
  - 레스토랑의 모든 리뷰 임베딩의 가중 평균으로 대표 벡터 계산
  - 대표 벡터 주위에서 TOP-K 리뷰 검색으로 관련성 높은 리뷰만 선택
  - 감성 분석, 요약, 강점 추출에서 컨텍스트 크기 최적화

### 7. 외부 Watchdog 스크립트

**구성:**
- **스크립트**: `scripts/watchdog.py`
- **기능**:
  - GPU 사용률 모니터링 (pynvml 기반)
  - 최근 요청 기록 확인
  - 유휴 시 RunPod API를 통한 Pod 자동 종료

**특징:**
- **비용 최적화**: 유휴 시간 비용 절감
- **외부 실행**: Pod 외부에서 실행 가능
- **RunPod API 연동**: RunPod API를 통한 Pod 제어

---

## 현재 구현된 모니터링 도구

### 1. MetricsCollector

**구성:**
- **모듈**: `src/metrics_collector.py`
- **저장소**: SQLite (`metrics.db`) + 로그 파일 (`logs/`)

**수집 메트릭:**

#### 1.1. 기본 분석 메트릭 (`analysis_metrics` 테이블)
- `restaurant_id`: 레스토랑 ID
- `analysis_type`: 분석 타입 (sentiment, summary, strength_extraction, image_search)
- `processing_time_ms`: 처리 시간 (밀리초)
- `tokens_used`: 사용된 토큰 수
- `batch_size`: 배치 크기
- `cache_hit`: 캐시 히트 여부
- `error_count`: 에러 개수
- `warning_count`: 경고 개수

**최적화 효과 추적:**
- 대표 벡터 TOP-K 방식으로 토큰 사용량 60-80% 감소 추적
- 처리 시간 50-70% 단축 추적

#### 1.2. vLLM 상세 메트릭 (`vllm_metrics` 테이블)
- `prefill_time_ms`: Prefill 단계 소요 시간 (밀리초)
- `decode_time_ms`: Decode 단계 소요 시간 (밀리초)
- `total_time_ms`: 전체 처리 시간 (밀리초)
- `n_tokens`: 생성된 토큰 수
- `tpot_ms`: Time Per Output Token (밀리초)
- `tps`: Tokens Per Second
- `ttft_ms`: Time To First Token (밀리초)

**우선순위 큐 효과 추적:**
- Prefill 비용 기반 우선순위 큐로 작은 요청 TTFT 30-40% 개선 추적
- SLA 준수율 85% → 92% 향상 추적

**Goodput 추적:**
- `GoodputTracker` 통합: SLA (TTFT < 2초) 기반 실제 처리량 측정
- `throughput_tps`: 전체 처리량
- `goodput_tps`: SLA 만족 처리량
- `sla_compliance_rate`: SLA 준수율

**로그 파일:**
- JSON 형식으로 메트릭 저장
- 구조화된 로거 (`StructuredLogger`) 사용

### 2. GPUMonitor

**구성:**
- **모듈**: `scripts/gpu_monitor.py`
- **라이브러리**: pynvml (NVIDIA GPU 모니터링)

**수집 메트릭:**
- `gpu_utilization_percent`: GPU 사용률 (%)
- `gpu_memory_used_bytes`: GPU 메모리 사용량 (바이트)
- `gpu_memory_total_bytes`: GPU 메모리 총량 (바이트)
- `gpu_temperature_celsius`: GPU 온도 (섭씨)

**특징:**
- **pynvml 기반**: Python API로 직접 GPU 메트릭 수집
- **nvidia-smi 대비**: 프로세스 생성 오버헤드 없음
- **실시간 조회**: 필요 시 즉시 메트릭 조회 가능
- **Watchdog 연동**: GPU 사용률 기반 자동 종료 지원

**참고:**
- 자세한 내용은 [GPUMONITOR_NVIDIA-SMI.md](../GPUMONITOR_NVIDIA-SMI.md)를 참조하세요.

### 3. 로그 파일

**구성:**
- **디렉토리**: `logs/`
- **형식**: JSON 형식 (구조화된 로거)
- **내용**: 메트릭 데이터, 에러 로그, 경고 로그

**특징:**
- **구조화된 로깅**: JSON 형식으로 파싱 용이
- **중앙 집중화**: 모든 로그를 한 곳에서 관리

### 4. SQLite 데이터베이스

**구성:**
- **파일**: `metrics.db`
- **테이블**:
  - `analysis_metrics`: 기본 분석 메트릭
  - `vllm_metrics`: vLLM 상세 메트릭

**특징:**
- **경량 데이터베이스**: 별도 서버 불필요
- **로컬 저장**: Pod 내부에 저장
- **쿼리 지원**: SQL 쿼리로 메트릭 조회 및 집계 가능

---

## 인프라 개선 방안

### 1. 수평 확장 전략

**현재 상태:**
- 단일 인스턴스 기반 아키텍처 (RunPod Pod)
- 로드 밸런싱 및 분산 처리 전략 없음
- Qdrant가 단일 인스턴스로 운영 (on-disk 모드)

**예상 문제:**
- 단일 장애점 (SPOF: Single Point of Failure)
- 트래픽 증가 시 확장 불가
- Qdrant 단일 노드 제한

**개선방안:**
1. **로드 밸런서 + 다중 인스턴스**
   - Nginx/HAProxy를 통한 로드 밸런싱
   - 여러 RunPod Pod 인스턴스 운영

2. **Qdrant 클러스터 모드**
   - Qdrant를 클러스터 모드로 전환
   - 복제본(Replica) 설정으로 고가용성 보장
   - 샤딩(Sharding)으로 수평 확장

3. **서비스 분리 (마이크로서비스)**
   - 감성 분석 서비스
   - 벡터 검색 서비스
   - LLM 추론 서비스
   - 각 서비스별 독립적 확장

**예상 효과:**
- 고가용성 달성
- 수평 확장 가능
- 장애 격리

---

### 2. Health Check 강화

**현재 상태:**
- ✅ 기본적인 `/health` 엔드포인트 존재
- ❌ 실제 서비스 상태(DB 연결, GPU 상태, 메모리 사용량 등) 확인 불가

**예상 문제:**
- Kubernetes Liveness/Readiness Probe가 정확한 상태 확인 불가
- 장애 상황 조기 감지 불가
- 자동 복구(Health Check 기반 재시작) 불가

**개선방안:**
1. **상세 Health Check 엔드포인트**
   ```python
   @app.get("/health")
   async def health_check():
       checks = {
           "status": "healthy",
           "timestamp": datetime.utcnow().isoformat(),
           "checks": {
               "qdrant": await check_qdrant_connection(),
               "gpu": check_gpu_availability(),
               "memory": check_memory_usage(),
               "disk": check_disk_space(),
               "vllm": check_vllm_health()
           }
       }
       
       # 모든 체크가 정상이면 200, 하나라도 실패하면 503
       if all(checks["checks"].values()):
           return checks
       else:
           raise HTTPException(status_code=503, detail=checks)
   ```

2. **Liveness vs Readiness 분리**
   - `/health/live`: 서비스가 살아있는지 확인 (간단한 체크)
   - `/health/ready`: 서비스가 요청을 처리할 준비가 되었는지 확인 (상세 체크)

3. **GPUMonitor 연동**
   - GPU 사용률, 메모리 사용량 확인
   - GPU 장애 시 Health Check 실패

**예상 효과:**
- 정확한 서비스 상태 모니터링
- 자동 장애 복구
- 운영 효율성 향상

---

### 3. Graceful Shutdown

**현재 상태:**
- ✅ 기본적인 `lifespan` 컨텍스트 매니저 구현됨
- ❌ 진행 중인 작업 완료 대기 로직 없음
- ❌ vLLM 리소스 정리 로직 부재

**예상 문제:**
- 재배포 시 진행 중인 요청 손실
- 메모리 누수 가능성
- 데이터 일관성 문제

**개선방안:**
1. **Graceful Shutdown 구현**
   ```python
   import signal
   import asyncio
   
   shutdown_event = asyncio.Event()
   
   def signal_handler(sig, frame):
       logger.info("Shutdown signal received, starting graceful shutdown...")
       shutdown_event.set()
   
   signal.signal(signal.SIGINT, signal_handler)
   signal.signal(signal.SIGTERM, signal_handler)
   
   @asynccontextmanager
   async def lifespan(app: FastAPI):
       # 시작 시 초기화
       logger.info("Application starting...")
       yield
       # 종료 시 정리
       logger.info("Application shutting down...")
       await cleanup_resources()
   ```

2. **진행 중 작업 완료 대기**
   - 종료 신호 수신 시 새 요청 거부
   - 진행 중인 작업 완료 대기 (최대 대기 시간 설정)
   - vLLM 리소스 정리

3. **Health Check 연동**
   - Shutdown 시작 시 Health Check가 503 반환하여 로드 밸런서가 트래픽 차단

**예상 효과:**
- 데이터 손실 방지
- 부드러운 재배포
- 리소스 정리 보장

---

### 4. 백업 및 복구 전략

**현재 상태:**
- Qdrant 데이터 백업 자동화 없음
- 복구 절차 문서화 없음

**예상 문제:**
- 데이터 손실 시 복구 불가
- 장애 발생 시 서비스 중단

**개선방안:**
1. **정기 백업 자동화**
   ```bash
   # Qdrant 스냅샷 생성 (cron job)
   0 2 * * * qdrant snapshot create --collection reviews_collection
   ```

2. **백업 검증**
   - 백업 파일 무결성 검증
   - 주기적으로 복구 테스트 수행

3. **백업 스토리지**
   - S3, GCS 등 클라우드 스토리지에 백업 저장
   - 지역별 백업 복제

4. **Disaster Recovery 계획**
   - RTO (Recovery Time Objective) 정의
   - RPO (Recovery Point Objective) 정의
   - 복구 절차 문서화 및 테스트

**예상 효과:**
- 데이터 손실 방지
- 빠른 장애 복구
- 비즈니스 연속성 보장

---

### 5. 모니터링 확장 (Prometheus/Grafana)

**현재 상태:**
- ✅ MetricsCollector (SQLite + 로그 파일) 구현됨
- ✅ GPUMonitor (pynvml 기반) 구현됨
- ✅ GoodputTracker (SLA 기반) 구현됨
- ❌ Prometheus 통합 미구현
- ❌ Grafana 대시보드 미구현
- ❌ 실시간 메트릭 시각화 미구현

**예상 문제:**
- 실시간 메트릭 모니터링 불가
- 메트릭 시각화 어려움
- 자동 알림 불가

**개선방안:**
1. **Prometheus 통합**
   - 현재 `MetricsCollector`를 Prometheus 메트릭으로 노출
   - `/metrics` 엔드포인트 추가
   ```python
   from prometheus_client import Counter, Histogram, Gauge
   from prometheus_fastapi_instrumentator import Instrumentator
   
   request_count = Counter('requests_total', 'Total requests', ['method', 'endpoint'])
   request_duration = Histogram('request_duration_seconds', 'Request duration')
   gpu_usage = Gauge('gpu_usage_percent', 'GPU usage percentage')
   
   Instrumentator().instrument(app).expose(app)
   ```

2. **GPUMonitor 연동**
   - GPUMonitor 메트릭을 Prometheus로 노출
   - GPU 사용률, 메모리 사용량 자동 수집

3. **Grafana 대시보드**
   - 실시간 메트릭 시각화
   - 알람 설정 (임계값 초과 시 알림)

**예상 효과:**
- 실시간 메트릭 모니터링 가능
- 메트릭 시각화 가능
- 자동 알림 가능
- 성능 최적화 방향 명확화

---

## 관련 문서

- [ARCHITECTURE.md](ARCHITECTURE.md): 모듈화 아키텍처 상세
- [LLM_SERVICE_DESIGN.md](LLM_SERVICE_DESIGN.md): LLM 서비스 설계 상세
- [RAG_ARCHITECTURE.md](RAG_ARCHITECTURE.md): RAG 아키텍처 상세
- [API_SPECIFICATION.md](API_SPECIFICATION.md): API 인터페이스 명세
- [FINAL_ARCHITECTURE.md](FINAL_ARCHITECTURE.md): 통합 아키텍처 개요
- [EXTERNAL_SYSTEM_INTEGRATION.md](EXTERNAL_SYSTEM_INTEGRATION.md): 외부 시스템 통합 설계
- [RUNPOD_POD_VLLM_GUIDE.md](../RUNPOD_POD_VLLM_GUIDE.md): RunPod Pod + vLLM 가이드
- [GPUMONITOR_NVIDIA-SMI.md](../GPUMONITOR_NVIDIA-SMI.md): GPU 모니터링 상세
- [VLLM_PERFORMANCE_MEASUREMENT.md](../VLLM_PERFORMANCE_MEASUREMENT.md): vLLM 성능 측정
- [METRICS.md](../METRICS.md): 메트릭 수집 상세
