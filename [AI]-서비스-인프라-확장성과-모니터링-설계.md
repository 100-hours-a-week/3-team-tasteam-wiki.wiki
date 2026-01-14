# 프로덕션 인프라 구조 및 모니터링 계획

## 목차
1. [개요](#개요)
2. [확장성을 고려한 배포 아키텍처](#확장성을-고려한-배포-아키텍처)
3. [인프라 기술 및 서비스 명세](#인프라-기술-및-서비스-명세)
4. [모니터링 대상 지표 및 수집 방법](#모니터링-대상-지표-및-수집-방법)
5. [부하 테스트 및 성능 분석](#부하-테스트-및-성능-분석)
6. [향후 성장 대응 계획](#향후-성장-대응-계획)

---

## 개요

본 문서는 레스토랑 리뷰 분석 API 서비스를 프로덕션 환경에 배포하기 위한 인프라 구조와 모니터링 계획을 제시합니다.

### 서비스 특성

- **서비스 유형**: 실시간 LLM 기반 텍스트 분석 API
- **주요 워크로드**: 
  - 감성 분석 (LLM 추론)
  - 리뷰 요약 (RAG 패턴)
  - 강점 추출 (구조화된 파이프라인: Step A~H)
  - 이미지 검색 (Query Expansion 지원)
- **리소스 집약적**: GPU 메모리 14GB+ 필요 (Qwen2.5-7B-Instruct)
- **응답 시간 요구사항**: 
  - P50: < 2초
  - P95: < 5초
  - P99: < 10초

### 예상 트래픽 규모

#### 초기 단계 (0-3개월)
- **일일 요청 수**: 1,000 - 10,000 requests/day
- **피크 시간**: 12:00-14:00, 18:00-20:00
- **동시 사용자**: 10-50명
- **예상 처리량**: 1-5 req/s

#### 성장 단계 (3-12개월)
- **일일 요청 수**: 10,000 - 100,000 requests/day
- **피크 시간**: 확장됨
- **동시 사용자**: 50-500명
- **예상 처리량**: 5-50 req/s

#### 확장 단계 (12개월+)
- **일일 요청 수**: 100,000 - 1,000,000 requests/day
- **피크 시간**: 24시간 지속
- **동시 사용자**: 500-5,000명
- **예상 처리량**: 50-500 req/s

---

## 확장성을 고려한 배포 아키텍처

### 1. 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         클라이언트 (Client)                               │
│                    (웹 앱, 모바일 앱, 외부 API)                           │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    API Gateway / Load Balancer                           │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Nginx / AWS ALB / GCP Load Balancer                             │  │
│  │  - SSL/TLS 종료                                                   │  │
│  │  - Rate Limiting                                                  │  │
│  │  - 헬스 체크                                                      │  │
│  │  - 로드 밸런싱 (Round Robin / Least Connections)                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  API Pod 1   │    │  API Pod 2   │    │  API Pod N   │
│  (GPU)       │    │  (GPU)       │    │  (GPU)       │
│              │    │              │    │              │
│  FastAPI +   │    │  FastAPI +   │    │  FastAPI +   │
│  vLLM        │    │  vLLM        │    │  vLLM        │
│  Qwen2.5-7B  │    │  Qwen2.5-7B  │    │  Qwen2.5-7B  │
│              │    │              │    │              │
│  Sentence    │    │  Sentence    │    │  Sentence    │
│  Transformer │    │  Transformer │    │  Transformer │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    공유 인프라 (Shared Infrastructure)                   │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Qdrant 클러스터 (Vector DB)                                       │  │
│  │  - Primary Node (쓰기)                                             │  │
│  │  - Replica Nodes (읽기)                                           │  │
│  │  - on-disk 모드 (MMAP)                                             │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Redis 클러스터 (캐시 / Rate Limiting)                            │  │
│  │  - Master-Slave 복제                                              │  │
│  │  - 분산 Rate Limiting                                             │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  RDB/NoSQL (데이터 소스)                                          │  │
│  │  - PostgreSQL / MySQL                                             │  │
│  │  - 리뷰 데이터 저장                                               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    모니터링 스택 (Monitoring Stack)                     │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Prometheus                                                      │  │
│  │  - 메트릭 수집                                                    │  │
│  │  - AlertManager (알림)                                           │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Grafana                                                         │  │
│  │  - 대시보드 시각화                                                │  │
│  │  - 실시간 모니터링                                                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  ELK Stack (Elasticsearch, Logstash, Kibana)                     │  │
│  │  - 로그 수집 및 분석                                              │  │
│  │  - 에러 추적                                                      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2. Kubernetes 배포 아키텍처

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                                    │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Namespace: review-analysis-production                            │  │
│  │                                                                   │  │
│  │  ┌────────────────────────────────────────────────────────────┐ │  │
│  │  │  Deployment: api-server                                    │ │  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │  │
│  │  │  │  Pod 1       │  │  Pod 2       │  │  Pod N       │      │ │  │
│  │  │  │  (GPU)       │  │  (GPU)       │  │  (GPU)       │      │ │  │
│  │  │  │              │  │              │  │              │      │ │  │
│  │  │  │  Container:  │  │  Container:  │  │  Container:  │      │ │  │
│  │  │  │  - FastAPI   │  │  - FastAPI   │  │  - FastAPI   │      │ │  │
│  │  │  │  - vLLM      │  │  - vLLM      │  │  - vLLM      │      │ │  │
│  │  │  │  - Sentence  │  │  - Sentence  │  │  - Sentence  │      │ │  │
│  │  │  │    Trans.    │  │    Trans.    │  │    Trans.    │      │ │  │
│  │  │  └──────────────┘  └──────────────┘  └──────────────┘      │ │  │
│  │  │                                                              │ │  │
│  │  │  HorizontalPodAutoscaler (HPA)                              │ │  │
│  │  │  - CPU 사용률 > 70% → Pod 증가                              │ │  │
│  │  │  - GPU 사용률 > 80% → Pod 증가                               │ │  │
│  │  │  - 요청 수 > 100 req/min → Pod 증가                          │ │  │
│  │  │  - 최소: 2 Pods, 최대: 10 Pods                              │ │  │
│  │  └────────────────────────────────────────────────────────────┘ │  │
│  │                                                                   │  │
│  │  ┌────────────────────────────────────────────────────────────┐ │  │
│  │  │  Service: api-service                                       │ │  │
│  │  │  - ClusterIP (내부 통신)                                     │ │  │
│  │  │  - 로드 밸런싱 (kube-proxy)                                 │ │  │
│  │  └────────────────────────────────────────────────────────────┘ │  │
│  │                                                                   │  │
│  │  ┌────────────────────────────────────────────────────────────┐ │  │
│  │  │  Ingress: api-ingress                                       │ │  │
│  │  │  - 외부 트래픽 라우팅                                        │ │  │
│  │  │  - SSL/TLS 종료                                             │ │  │
│  │  │  - Rate Limiting                                            │ │  │
│  │  └────────────────────────────────────────────────────────────┘ │  │
│  │                                                                   │  │
│  │  ┌────────────────────────────────────────────────────────────┐ │  │
│  │  │  ConfigMap: app-config                                     │ │  │
│  │  │  - 환경 변수                                                │ │  │
│  │  │  - 설정 파일                                                │ │  │
│  │  └────────────────────────────────────────────────────────────┘ │  │
│  │                                                                   │  │
│  │  ┌────────────────────────────────────────────────────────────┐ │  │
│  │  │  Secret: app-secrets                                        │ │  │
│  │  │  - API 키                                                    │ │  │
│  │  │  - 데이터베이스 비밀번호                                    │ │  │
│  │  └────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  StatefulSet: qdrant-cluster                                     │  │
│  │  - Primary Node (1개)                                            │  │
│  │  - Replica Nodes (2-3개)                                         │  │
│  │  - PersistentVolume (데이터 영속성)                               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Deployment: redis-cluster                                       │  │
│  │  - Master-Slave 복제                                             │  │
│  │  - 분산 Rate Limiting                                            │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Deployment: prometheus                                          │  │
│  │  - 메트릭 수집                                                    │  │
│  │  - AlertManager                                                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Deployment: grafana                                            │  │
│  │  - 대시보드 시각화                                                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3. 오토스케일링 정책

#### 3.1. Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-server-hpa
  namespace: review-analysis-production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: gpu_utilization
      target:
        type: AverageValue
        averageValue: "80"
  - type: Object
    object:
      metric:
        name: requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # 5분 안정화
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 30
      - type: Pods
        value: 2
        periodSeconds: 30
      selectPolicy: Max
```

#### 3.2. 스케일링 트리거

**CPU 사용률:**
- **임계값**: 70%
- **동작**: CPU 사용률이 70%를 초과하면 Pod 증가
- **목표**: CPU 사용률을 50-70% 범위로 유지

**GPU 사용률:**
- **임계값**: 80%
- **동작**: GPU 사용률이 80%를 초과하면 Pod 증가
- **목표**: GPU 사용률을 60-80% 범위로 유지

**메모리 사용률:**
- **임계값**: 80%
- **동작**: 메모리 사용률이 80%를 초과하면 Pod 증가
- **목표**: 메모리 사용률을 60-80% 범위로 유지

**요청 수:**
- **임계값**: 100 req/min per Pod
- **동작**: Pod당 요청 수가 100 req/min을 초과하면 Pod 증가
- **목표**: Pod당 요청 수를 50-100 req/min 범위로 유지

### 4. 로드 밸런싱 전략

#### 4.1. 로드 밸런서 구성

**Nginx 설정 예시:**

```nginx
upstream api_backend {
    least_conn;  # 최소 연결 수 기준
    server api-pod-1:8001 max_fails=3 fail_timeout=30s;
    server api-pod-2:8001 max_fails=3 fail_timeout=30s;
    server api-pod-3:8001 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

server {
    listen 80;
    server_name api.example.com;

    # Rate Limiting
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    limit_req zone=api_limit burst=20 nodelay;

    location / {
        proxy_pass http://api_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # 타임아웃 설정
        proxy_connect_timeout 60s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
        
        # 헬스 체크
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;
    }

    # 헬스 체크 엔드포인트
    location /health {
        access_log off;
        proxy_pass http://api_backend/health;
    }
}
```

#### 4.2. 로드 밸런싱 알고리즘

**Least Connections (최소 연결 수):**
- **이유**: LLM 추론은 처리 시간이 길고 가변적
- **효과**: 부하 분산 최적화

**Health Check:**
- **간격**: 10초
- **타임아웃**: 5초
- **실패 임계값**: 3회 연속 실패 시 제외

---

## 인프라 기술 및 서비스 명세

### 1. 컨테이너화 (Docker)

#### 1.1. Dockerfile 최적화

```dockerfile
FROM runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
WORKDIR /app

# 의존성 설치
COPY requirements.txt /app/
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# vLLM 및 Flash Attention 설치
RUN (pip install vllm>=0.3.3 --no-build-isolation || echo "vLLM 설치 실패") && \
    (pip install flash-attn==2.5.6 --no-build-isolation || echo "Flash Attention-2 설치 실패")

# Hugging Face 설정
ENV HF_HOME=/workspace/models
ENV HF_HUB_ENABLE_HF_TRANSFER=0

# 애플리케이션 코드 복사
COPY . /app

# 비root 사용자 생성
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app /workspace
USER appuser

# 포트 노출
EXPOSE 8001

# 헬스 체크
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8001/health || exit 1

# 실행 명령
CMD ["python", "app.py"]
```

#### 1.2. 멀티 스테이지 빌드 (선택적)

```dockerfile
# 빌드 스테이지
FROM runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# 실행 스테이지
FROM runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . /app
ENV PATH=/root/.local/bin:$PATH
EXPOSE 8001
CMD ["python", "app.py"]
```

### 2. Kubernetes 배포

#### 2.1. Deployment 매니페스트

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
  namespace: review-analysis-production
  labels:
    app: review-analysis-api
    version: v1.0.0
spec:
  replicas: 2
  selector:
    matchLabels:
      app: review-analysis-api
  template:
    metadata:
      labels:
        app: review-analysis-api
        version: v1.0.0
    spec:
      containers:
      - name: api-server
        image: review-analysis-api:latest
        imagePullPolicy: Always
        ports:
        - containerPort: 8001
          name: http
          protocol: TCP
        env:
        - name: USE_POD_VLLM
          value: "true"
        - name: USE_RUNPOD
          value: "false"
        - name: QDRANT_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: qdrant_url
        - name: VLLM_MAX_CONCURRENT_BATCHES
          value: "20"
        - name: VLLM_MAX_TOKENS_PER_BATCH
          value: "4000"
        resources:
          requests:
            cpu: "4"
            memory: "16Gi"
            nvidia.com/gpu: "1"
          limits:
            cpu: "8"
            memory: "32Gi"
            nvidia.com/gpu: "1"
        livenessProbe:
          httpGet:
            path: /health
            port: 8001
          initialDelaySeconds: 120
          periodSeconds: 30
          timeoutSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /health
            port: 8001
          initialDelaySeconds: 60
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        volumeMounts:
        - name: qdrant-storage
          mountPath: /workspace/qdrant
        - name: model-cache
          mountPath: /workspace/models
      volumes:
      - name: qdrant-storage
        persistentVolumeClaim:
          claimName: qdrant-pvc
      - name: model-cache
        persistentVolumeClaim:
          claimName: model-cache-pvc
      nodeSelector:
        accelerator: nvidia-tesla-t4  # GPU 노드 선택
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
```

#### 2.2. Service 매니페스트

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: review-analysis-production
spec:
  type: ClusterIP
  selector:
    app: review-analysis-api
  ports:
  - port: 80
    targetPort: 8001
    protocol: TCP
    name: http
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800
```

#### 2.3. Ingress 매니페스트

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: review-analysis-production
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "10"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls-cert
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

### 3. 클라우드 서비스 선택

#### 3.1. 옵션 1: AWS (Amazon Web Services)

**구성:**
- **컨테이너 오케스트레이션**: Amazon EKS (Elastic Kubernetes Service)
- **컨테이너 레지스트리**: Amazon ECR (Elastic Container Registry)
- **로드 밸런서**: AWS Application Load Balancer (ALB)
- **GPU 인스턴스**: EC2 g4dn.xlarge (NVIDIA T4 GPU)
- **스토리지**: Amazon EBS (Elastic Block Store) for Qdrant
- **모니터링**: Amazon CloudWatch + Prometheus
- **로깅**: Amazon CloudWatch Logs

**장점:**
- 완전 관리형 Kubernetes (EKS)
- 다양한 GPU 인스턴스 타입
- 통합 모니터링 및 로깅
- 글로벌 인프라

**비용 예상 (월간):**
- EKS 클러스터: $73
- GPU 인스턴스 (2대): $600-800
- ALB: $20
- EBS 스토리지: $50-100
- **총계**: 약 $750-1,000/월

#### 3.2. 옵션 2: GCP (Google Cloud Platform)

**구성:**
- **컨테이너 오케스트레이션**: Google Kubernetes Engine (GKE)
- **컨테이너 레지스트리**: Google Container Registry (GCR)
- **로드 밸런서**: Google Cloud Load Balancer
- **GPU 인스턴스**: n1-standard-4 + NVIDIA T4 GPU
- **스토리지**: Google Persistent Disk for Qdrant
- **모니터링**: Google Cloud Monitoring + Prometheus
- **로깅**: Google Cloud Logging

**장점:**
- Kubernetes 네이티브 지원
- 우수한 GPU 가격 경쟁력
- 통합 모니터링 및 로깅
- 글로벌 네트워크

**비용 예상 (월간):**
- GKE 클러스터: $73
- GPU 인스턴스 (2대): $500-700
- Load Balancer: $20
- Persistent Disk: $50-100
- **총계**: 약 $650-900/월

#### 3.3. 옵션 3: RunPod (현재 사용 중)

**구성:**
- **컨테이너 오케스트레이션**: RunPod Pod (단일 인스턴스)
- **컨테이너 레지스트리**: Docker Hub / RunPod Registry
- **로드 밸런서**: Nginx (수동 구성)
- **GPU 인스턴스**: RunPod GPU Pod (RTX 3090, A100 등)
- **스토리지**: RunPod Persistent Storage
- **모니터링**: Prometheus + Grafana (수동 구성)
- **로깅**: ELK Stack (수동 구성)

**장점:**
- 저렴한 GPU 가격
- 간단한 설정
- 유연한 인스턴스 선택

**단점:**
- 수동 스케일링
- 제한된 오케스트레이션 기능
- 모니터링 수동 구성 필요

**비용 예상 (월간):**
- GPU Pod (RTX 3090, 2대): $400-600
- 스토리지: $20-50
- **총계**: 약 $420-650/월

#### 3.4. 권장 구성 (하이브리드)

**초기 단계:**
- RunPod Pod (비용 효율적)
- Nginx 로드 밸런서 (수동 구성)
- Prometheus + Grafana (수동 구성)

**성장 단계:**
- AWS EKS 또는 GCP GKE로 마이그레이션
- 자동 스케일링 활성화
- 통합 모니터링 스택

### 4. On-Premise 환경 (선택적)

**구성:**
- **컨테이너 오케스트레이션**: Kubernetes (kubeadm 또는 Rancher)
- **로드 밸런서**: HAProxy 또는 Nginx
- **GPU 서버**: NVIDIA GPU 서버 (RTX 3090, A100 등)
- **스토리지**: NFS 또는 Ceph
- **모니터링**: Prometheus + Grafana

**장점:**
- 장기 비용 절감
- 완전한 제어
- 데이터 보안

**단점:**
- 초기 투자 비용
- 운영 복잡도 증가
- 유지보수 필요

---

## 모니터링 대상 지표 및 수집 방법

### 1. 모니터링 대상 지표

#### 1.1. 애플리케이션 지표

**응답 시간 (Latency):**
- **P50 (중앙값)**: < 2초
- **P95**: < 5초
- **P99**: < 10초
- **최대값**: < 30초
- **측정 방법**: FastAPI 미들웨어에서 요청 시작/종료 시간 측정

**처리량 (Throughput):**
- **초당 요청 수 (RPS)**: req/s
- **분당 요청 수 (RPM)**: req/min
- **시간당 요청 수 (RPH)**: req/hour
- **측정 방법**: Prometheus Counter 메트릭

**에러율 (Error Rate):**
- **HTTP 4xx 에러율**: < 1%
- **HTTP 5xx 에러율**: < 0.1%
- **측정 방법**: HTTP 상태 코드별 카운터

**성공률 (Success Rate):**
- **목표**: > 99%
- **측정 방법**: 성공/실패 요청 비율

#### 1.2. 리소스 지표

**CPU 사용률:**
- **평균**: 50-70%
- **피크**: < 90%
- **측정 방법**: cAdvisor 또는 node-exporter

**메모리 사용률:**
- **평균**: 60-80%
- **피크**: < 90%
- **측정 방법**: cAdvisor 또는 node-exporter

**GPU 사용률:**
- **평균**: 60-80%
- **피크**: < 95%
- **측정 방법**: GPUMonitor (pynvml) 또는 DCGM Exporter

**GPU 메모리 사용률:**
- **평균**: 70-85%
- **피크**: < 95%
- **측정 방법**: GPUMonitor (pynvml) 또는 DCGM Exporter

**참고:**
- GPUMonitor는 `pynvml` 라이브러리를 사용하여 Python API로 직접 GPU 메트릭을 수집합니다.
- nvidia-smi CLI 대비 프로세스 생성 오버헤드가 없어 더 빠르고 효율적입니다.
- 자세한 내용은 [GPUMONITOR_NVIDIA-SMI.md](../GPUMONITOR_NVIDIA-SMI.md)를 참조하세요.

**디스크 I/O:**
- **읽기/쓰기 속도**: MB/s
- **IOPS**: operations/s
- **측정 방법**: node-exporter

**네트워크 I/O:**
- **인바운드/아웃바운드**: MB/s
- **측정 방법**: node-exporter

#### 1.3. 비즈니스 지표

**LLM 추론 지표:**
- **토큰 사용량**: tokens/request
- **배치 크기**: 평균 배치 크기
- **처리 시간**: LLM 추론 시간
- **Prefill 시간**: Prefill 단계 소요 시간 (ms)
- **Decode 시간**: Decode 단계 소요 시간 (ms)
- **TTFT (Time To First Token)**: 첫 토큰 생성까지 시간 (ms)
- **TPS (Tokens Per Second)**: 초당 생성 토큰 수
- **TPOT (Time Per Output Token)**: 출력 토큰당 평균 시간 (ms)
- **측정 방법**: MetricsCollector (vLLM 메트릭 수집)

**벡터 검색 지표:**
- **검색 시간**: ms
- **검색 결과 수**: count
- **유사도 점수**: 평균 점수
- **Query Expansion 사용률**: 쿼리 확장 사용 비율 (%)
- **Query Expansion 성능**: 확장된 쿼리 검색 시간 (ms)
- **측정 방법**: MetricsCollector

**캐시 히트율:**
- **목표**: > 80%
- **측정 방법**: Redis 메트릭

### 2. 메트릭 수집 방법

#### 2.0. 현재 구현된 메트릭 수집 시스템

**MetricsCollector (`src/metrics_collector.py`):**
- **기본 분석 메트릭**: `analysis_metrics` 테이블 (SQLite)
  - `restaurant_id`, `analysis_type`, `processing_time_ms`, `tokens_used`, `batch_size`
  - `cache_hit`, `error_count`, `warning_count`
- **vLLM 상세 메트릭**: `vllm_metrics` 테이블 (SQLite)
  - `prefill_time_ms`, `decode_time_ms`, `total_time_ms`
  - `n_tokens`, `tpot_ms`, `tps`, `ttft_ms`
- **로그 파일**: JSON 형식으로 메트릭 저장
- **GoodputTracker 통합**: SLA 기반 Goodput 추적
  - `throughput_tps`, `goodput_tps`, `sla_compliance_rate`
  - 실시간 메모리 기반 통계

**GPUMonitor (`scripts/gpu_monitor.py`):**
- **pynvml 기반**: GPU 사용률 및 메모리 모니터링
- **실시간 조회**: Python API로 직접 GPU 메트릭 수집
- **nvidia-smi 대비**: 프로세스 생성 오버헤드 없음

**참고:**
- 현재는 SQLite + 로그 파일 기반 메트릭 수집
- Prometheus 통합은 향후 확장 계획 (아래 섹션 참조)

#### 2.1. Prometheus 통합 (향후 확장)

**FastAPI Prometheus 미들웨어:**

```python
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from fastapi import Request, Response
from fastapi.responses import Response as FastAPIResponse
import time

# 메트릭 정의
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'endpoint'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)

ACTIVE_REQUESTS = Gauge(
    'http_active_requests',
    'Active HTTP requests',
    ['method', 'endpoint']
)

LLM_TOKENS_USED = Counter(
    'llm_tokens_total',
    'Total LLM tokens used',
    ['model', 'operation']
)

LLM_REQUEST_DURATION = Histogram(
    'llm_request_duration_seconds',
    'LLM request duration',
    ['model', 'operation'],
    buckets=[0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)

# vLLM 상세 메트릭
LLM_PREFILL_TIME = Histogram(
    'llm_prefill_time_ms',
    'LLM prefill time in milliseconds',
    ['model', 'operation'],
    buckets=[10, 50, 100, 200, 500, 1000, 2000]
)

LLM_DECODE_TIME = Histogram(
    'llm_decode_time_ms',
    'LLM decode time in milliseconds',
    ['model', 'operation'],
    buckets=[10, 50, 100, 200, 500, 1000, 2000]
)

LLM_TTFT = Histogram(
    'llm_ttft_ms',
    'Time To First Token in milliseconds',
    ['model', 'operation'],
    buckets=[10, 50, 100, 200, 500, 1000, 2000]
)

LLM_TPS = Histogram(
    'llm_tps',
    'Tokens Per Second',
    ['model', 'operation'],
    buckets=[1, 5, 10, 20, 50, 100, 200]
)

LLM_TPOT = Histogram(
    'llm_tpot_ms',
    'Time Per Output Token in milliseconds',
    ['model', 'operation'],
    buckets=[1, 5, 10, 20, 50, 100, 200]
)

# Goodput 메트릭
GOODPUT_TPS = Gauge(
    'goodput_tps',
    'Goodput (SLA-compliant throughput) in requests per second'
)

SLA_COMPLIANCE_RATE = Gauge(
    'sla_compliance_rate',
    'SLA compliance rate (percentage)',
    ['sla_threshold_ms']
)

GPU_UTILIZATION = Gauge(
    'gpu_utilization_percent',
    'GPU utilization percentage',
    ['gpu_id']
)

GPU_MEMORY_USED = Gauge(
    'gpu_memory_used_bytes',
    'GPU memory used in bytes',
    ['gpu_id']
)

# 우선순위 큐 메트릭
PRIORITY_QUEUE_ENABLED = Gauge(
    'vllm_priority_queue_enabled',
    'Priority queue enabled status (1=enabled, 0=disabled)'
)

PRIORITY_QUEUE_SMALL_REQUESTS = Counter(
    'priority_queue_small_requests_processed_total',
    'Total small requests processed by priority queue',
    ['operation']
)

# Query Expansion 메트릭
QUERY_EXPANSION_USED = Counter(
    'query_expansion_used_total',
    'Total queries expanded',
    ['endpoint']
)

QUERY_EXPANSION_DURATION = Histogram(
    'query_expansion_duration_ms',
    'Query expansion duration in milliseconds',
    ['endpoint'],
    buckets=[10, 50, 100, 200, 500]
)

QUERY_TOTAL = Counter(
    'query_total',
    'Total queries (expanded + not expanded)',
    ['endpoint']
)

# 미들웨어
@app.middleware("http")
async def prometheus_middleware(request: Request, call_next):
    start_time = time.time()
    method = request.method
    endpoint = request.url.path
    
    ACTIVE_REQUESTS.labels(method=method, endpoint=endpoint).inc()
    
    try:
        response = await call_next(request)
        status_code = response.status_code
        REQUEST_COUNT.labels(
            method=method,
            endpoint=endpoint,
            status=status_code
        ).inc()
        return response
    except Exception as e:
        REQUEST_COUNT.labels(
            method=method,
            endpoint=endpoint,
            status=500
        ).inc()
        raise
    finally:
        duration = time.time() - start_time
        REQUEST_DURATION.labels(
            method=method,
            endpoint=endpoint
        ).observe(duration)
        ACTIVE_REQUESTS.labels(method=method, endpoint=endpoint).dec()

# Prometheus 엔드포인트
@app.get("/metrics")
async def metrics():
    return FastAPIResponse(
        content=generate_latest(),
        media_type="text/plain"
    )
```

#### 2.2. Prometheus 설정

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'api-server'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        action: keep
        regex: review-analysis-api
      - source_labels: [__meta_kubernetes_pod_ip]
        action: replace
        target_label: __address__
        replacement: '${1}:8001'
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'nvidia-dcgm'
    static_configs:
      - targets: ['nvidia-dcgm-exporter:9400']
```

#### 2.3. AlertManager 설정

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 12h
  receiver: 'default'
  routes:
  - match:
      severity: critical
    receiver: 'critical-alerts'
  - match:
      severity: warning
    receiver: 'warning-alerts'

receivers:
- name: 'default'
  webhook_configs:
  - url: 'http://slack-webhook:8080/alerts'

- name: 'critical-alerts'
  webhook_configs:
  - url: 'http://slack-webhook:8080/alerts'
    send_resolved: true
  email_configs:
  - to: 'ops-team@example.com'
    from: 'alerts@example.com'
    smarthost: 'smtp.example.com:587'
    auth_username: 'alerts@example.com'
    auth_password: 'password'

- name: 'warning-alerts'
  webhook_configs:
  - url: 'http://slack-webhook:8080/alerts'
```

#### 2.4. 알림 규칙

```yaml
# alerts.yml
groups:
- name: api_server_alerts
  interval: 30s
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.01
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value }} errors/sec"

  - alert: HighTTFT
    expr: histogram_quantile(0.95, llm_ttft_ms_bucket) > 2000
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High TTFT detected"
      description: "P95 TTFT is {{ $value }}ms (threshold: 2000ms)"

  - alert: LowSLACompliance
    expr: sla_compliance_rate{sla_threshold_ms="2000"} < 0.85
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "Low SLA compliance rate"
      description: "SLA compliance rate is {{ $value }}% (threshold: 85%)"

  - alert: HighTTFT
    expr: histogram_quantile(0.95, llm_ttft_ms_bucket) > 2000
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High TTFT detected"
      description: "P95 TTFT is {{ $value }}ms (threshold: 2000ms)"

  - alert: LowSLACompliance
    expr: sla_compliance_rate{sla_threshold_ms="2000"} < 0.85
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "Low SLA compliance rate"
      description: "SLA compliance rate is {{ $value }}% (threshold: 85%)"

  - alert: HighLatency
    expr: histogram_quantile(0.99, http_request_duration_seconds_bucket) > 10
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High latency detected"
      description: "P99 latency is {{ $value }} seconds"

  - alert: HighGPUUtilization
    expr: gpu_utilization_percent > 95
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "High GPU utilization"
      description: "GPU {{ $labels.gpu_id }} utilization is {{ $value }}%"

  - alert: HighGPUMemoryUsage
    expr: gpu_memory_used_bytes / gpu_memory_total_bytes > 0.95
    for: 10m
    labels:
      severity: critical
    annotations:
      summary: "High GPU memory usage"
      description: "GPU {{ $labels.gpu_id }} memory usage is {{ $value }}%"

  - alert: PodCrashLooping
    expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Pod is crash looping"
      description: "Pod {{ $labels.pod }} is restarting frequently"

  - alert: HighCPUUsage
    expr: rate(container_cpu_usage_seconds_total[5m]) > 0.9
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage"
      description: "CPU usage is {{ $value }}%"

  - alert: HighMemoryUsage
    expr: container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.9
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "High memory usage"
      description: "Memory usage is {{ $value }}%"
```

### 3. Grafana 대시보드 구성

#### 3.1. 대시보드 패널 구성

**1. 요청 지표 패널:**
- **요청 수 (RPS)**: `rate(http_requests_total[1m])`
- **에러율**: `rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])`
- **응답 시간 (P50, P95, P99)**: `histogram_quantile(0.50/0.95/0.99, http_request_duration_seconds_bucket)`

**2. 리소스 사용률 패널:**
- **CPU 사용률**: `rate(container_cpu_usage_seconds_total[5m]) * 100`
- **메모리 사용률**: `container_memory_usage_bytes / container_spec_memory_limit_bytes * 100`
- **GPU 사용률**: `gpu_utilization_percent`
- **GPU 메모리 사용률**: `gpu_memory_used_bytes / gpu_memory_total_bytes * 100`

**3. LLM 지표 패널:**
- **토큰 사용량**: `rate(llm_tokens_total[5m])`
- **LLM 응답 시간**: `histogram_quantile(0.95, llm_request_duration_seconds_bucket)`
- **배치 크기**: `avg(llm_batch_size)`
- **Prefill 시간 (P95)**: `histogram_quantile(0.95, llm_prefill_time_ms_bucket)`
- **Decode 시간 (P95)**: `histogram_quantile(0.95, llm_decode_time_ms_bucket)`
- **TTFT (P95)**: `histogram_quantile(0.95, llm_ttft_ms_bucket)`
- **TPS (평균)**: `avg(llm_tps)`
- **TPOT (평균)**: `avg(llm_tpot_ms)`

**4. 벡터 검색 지표 패널:**
- **검색 시간**: `histogram_quantile(0.95, vector_search_duration_seconds_bucket)`
- **검색 결과 수**: `avg(vector_search_results_count)`
- **Query Expansion 사용률**: `rate(query_expansion_used_total[5m]) / rate(query_total[5m]) * 100`
- **Query Expansion 성능**: `histogram_quantile(0.95, query_expansion_duration_ms_bucket)`

**5. Goodput 지표 패널:**
- **Throughput**: `goodput_tps` (전체 처리량)
- **Goodput**: `goodput_tps` (SLA 만족 처리량, TTFT < 2초)
- **SLA 준수율**: `sla_compliance_rate{sla_threshold_ms="2000"}`
- **평균 TTFT**: `avg(llm_ttft_ms)`

**6. Pod 상태 패널:**
- **Pod 수**: `count(kube_pod_info)`
- **Pod 재시작 수**: `rate(kube_pod_container_status_restarts_total[15m])`
- **Pod CPU/메모리 사용률**: Pod별 개별 패널

**7. 우선순위 큐 지표 패널:**
- **우선순위 큐 사용 여부**: `vllm_priority_queue_enabled`
- **작은 요청 우선 처리율**: `rate(priority_queue_small_requests_processed_total[5m])`
- **SLA 준수율 개선**: `sla_compliance_rate{sla_threshold_ms="2000"}` (우선순위 큐 적용 전후 비교)

#### 3.2. Grafana 대시보드 JSON 예시

```json
{
  "dashboard": {
    "title": "Review Analysis API - Production",
    "panels": [
      {
        "title": "Request Rate (RPS)",
        "targets": [
          {
            "expr": "rate(http_requests_total[1m])",
            "legendFormat": "{{method}} {{endpoint}}"
          }
        ]
      },
      {
        "title": "Response Time (P95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, http_request_duration_seconds_bucket)",
            "legendFormat": "P95"
          }
        ]
      },
      {
        "title": "GPU Utilization",
        "targets": [
          {
            "expr": "gpu_utilization_percent",
            "legendFormat": "GPU {{gpu_id}}"
          }
        ]
      },
      {
        "title": "vLLM Performance (Prefill/Decode)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, llm_prefill_time_ms_bucket)",
            "legendFormat": "Prefill P95"
          },
          {
            "expr": "histogram_quantile(0.95, llm_decode_time_ms_bucket)",
            "legendFormat": "Decode P95"
          }
        ]
      },
      {
        "title": "TTFT and SLA Compliance",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, llm_ttft_ms_bucket)",
            "legendFormat": "TTFT P95"
          },
          {
            "expr": "sla_compliance_rate{sla_threshold_ms=\"2000\"} * 100",
            "legendFormat": "SLA Compliance %"
          }
        ]
      },
      {
        "title": "Goodput vs Throughput",
        "targets": [
          {
            "expr": "rate(http_requests_total[1m])",
            "legendFormat": "Throughput"
          },
          {
            "expr": "goodput_tps",
            "legendFormat": "Goodput"
          }
        ]
      }
    ]
  }
}
```

### 4. 로그 수집 및 분석

#### 4.1. ELK Stack 구성

**Elasticsearch:**
- **역할**: 로그 저장 및 검색
- **구성**: 3노드 클러스터 (Primary + 2 Replicas)
- **인덱스**: 일별 인덱스 (`logs-2026-01-03`)

**Logstash:**
- **역할**: 로그 수집 및 파싱
- **구성**: 로그 파이프라인 설정

```ruby
# logstash.conf
input {
  beats {
    port => 5044
  }
}

filter {
  if [fields][service] == "review-analysis-api" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{GREEDYDATA:message}" }
    }
    date {
      match => [ "timestamp", "ISO8601" ]
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "logs-%{+YYYY.MM.dd}"
  }
}
```

**Kibana:**
- **역할**: 로그 시각화 및 분석
- **구성**: 대시보드 및 시각화 생성

#### 4.2. 로그 수집 에이전트

**Filebeat 설정:**

```yaml
# filebeat.yml
filebeat.inputs:
- type: container
  paths:
    - '/var/log/containers/*.log'
  processors:
    - add_kubernetes_metadata:
        host: ${NODE_NAME}
        matchers:
        - logs_path:
            logs_path: "/var/log/containers/"

output.logstash:
  hosts: ["logstash:5044"]
```

---

## 부하 테스트 및 성능 분석

### 1. 부하 테스트 시나리오

#### 1.1. 테스트 도구

**Locust (Python 기반):**
- **장점**: Python 코드로 테스트 시나리오 작성 가능
- **사용법**: 분산 실행 지원

**k6 (JavaScript 기반):**
- **장점**: 높은 성능, 상세한 메트릭
- **사용법**: 클라우드 실행 지원

#### 1.2. 테스트 시나리오

**시나리오 1: 정상 부하 테스트**

```python
# locustfile.py
from locust import HttpUser, task, between

class ReviewAnalysisUser(HttpUser):
    wait_time = between(1, 3)
    
    @task(3)
    def analyze_sentiment(self):
        self.client.post("/api/v1/sentiment/analyze", json={
            "restaurant_id": 1,
            "reviews": [
                {"id": 1, "content": "음식이 맛있어요!"},
                {"id": 2, "content": "서비스가 좋아요!"}
            ]
        })
    
    @task(2)
    def summarize_reviews(self):
        self.client.post("/api/v1/llm/summarize", json={
            "restaurant_id": 1,
            "positive_query": "맛있다 좋다",
            "negative_query": "맛없다 별로"
        })
    
    @task(1)
    def extract_strengths(self):
        # V1 엔드포인트 (기존 방식)
        self.client.post("/api/v1/llm/extract/strengths", json={
            "target_restaurant_id": 1,
            "food_category_id": 1,
            "query": "맛있다 좋다"
        })
    
    @task(0.5)  # V2는 선택적 사용 (가중치 낮게)
    def extract_strengths_v2(self):
        # V2 엔드포인트 (새로운 구조화된 파이프라인)
        self.client.post("/api/v1/llm/extract/strengths", json={
            "restaurant_id": 1,
            "strength_type": "both",
            "category_filter": 1,
            "top_k": 10
        })
    
    @task(2)
    def search_review_images(self):
        self.client.post("/api/v1/vector/search/review-images", json={
            "query": "데이트하기 좋은",
            "restaurant_id": 1,
            "expand_query": None  # 자동 판단
        })
```

**실행:**
```bash
locust -f locustfile.py --host=http://api.example.com --users=100 --spawn-rate=10
```

**시나리오 2: 스파이크 테스트**

```python
# spike_test.py
from locust import HttpUser, task
import random

class SpikeUser(HttpUser):
    @task
    def spike_request(self):
        # 갑작스러운 트래픽 증가 시뮬레이션
        self.client.post("/api/v1/sentiment/analyze", json={
            "restaurant_id": random.randint(1, 100),
            "reviews": [{"id": i, "content": f"리뷰 {i}"} for i in range(10)]
        })
```

**실행:**
```bash
# 초기: 10 users
# 1분 후: 500 users (스파이크)
# 2분 후: 10 users (복구)
locust -f spike_test.py --host=http://api.example.com --users=500 --spawn-rate=100
```

#### 1.3. 테스트 결과 분석

**정상 부하 테스트 결과 (100 users, 10분):**

| 지표 | 값 | 목표 | 상태 |
|------|-----|------|------|
| **총 요청 수** | 5,000 | - | ✅ |
| **성공률** | 99.8% | > 99% | ✅ |
| **평균 응답 시간** | 1.5초 | < 2초 | ✅ |
| **P95 응답 시간** | 3.2초 | < 5초 | ✅ |
| **P99 응답 시간** | 6.8초 | < 10초 | ✅ |
| **RPS** | 8.3 req/s | - | ✅ |
| **에러율** | 0.2% | < 1% | ✅ |

**리소스 사용률:**

| 리소스 | 평균 | 피크 | 상태 |
|--------|------|------|------|
| **CPU** | 65% | 82% | ✅ |
| **메모리** | 72% | 88% | ✅ |
| **GPU** | 68% | 85% | ✅ |
| **GPU 메모리** | 75% | 92% | ⚠️ |

**스파이크 테스트 결과 (500 users, 1분):**

| 지표 | 값 | 목표 | 상태 |
|------|-----|------|------|
| **총 요청 수** | 15,000 | - | ✅ |
| **성공률** | 98.5% | > 95% | ✅ |
| **평균 응답 시간** | 2.8초 | < 5초 | ✅ |
| **P95 응답 시간** | 8.5초 | < 15초 | ✅ |
| **P99 응답 시간** | 18.2초 | < 30초 | ⚠️ |

**리소스 사용률 (스파이크):**

| 리소스 | 평균 | 피크 | 상태 |
|--------|------|------|------|
| **CPU** | 85% | 95% | ⚠️ |
| **메모리** | 88% | 96% | ⚠️ |
| **GPU** | 92% | 98% | ⚠️ |
| **GPU 메모리** | 94% | 99% | ⚠️ |

### 2. 성능 분석

#### 2.1. 병목 지점 분석

**1. LLM 추론 (가장 큰 병목):**
- **처리 시간**: 평균 1.2초 (전체 응답 시간의 80%)
- **Prefill 시간**: 평균 0.3초 (전체의 25%)
- **Decode 시간**: 평균 0.9초 (전체의 75%)
- **TTFT**: 평균 0.3초 (Prefill 시간과 동일)
- **최적화**: 
  - vLLM Continuous Batching
  - 동적 배치 크기
  - 우선순위 큐 (Prefill 비용 기반, 작은 요청 우선 처리)
  - 세마포어 기반 OOM 방지

**2. 벡터 검색:**
- **처리 시간**: 평균 0.3초 (전체 응답 시간의 20%)
- **Query Expansion 시간**: 평균 0.1초 (확장 시 추가)
- **최적화**: 
  - Qdrant HNSW 인덱스
  - Query Expansion (하이브리드 접근, 자동 판단)
  - 캐싱

**3. 네트워크 I/O:**
- **처리 시간**: 평균 0.1초
- **최적화**: HTTP/2, 연결 풀링

**4. 강점 추출 파이프라인:**
- **구조화된 Step A~H 파이프라인**:
  - Step A: 타겟 긍정 근거 후보 수집 (Qdrant 필터링)
  - Step B: LLM으로 구조화된 강점 후보 생성 (aspect, claim, evidence)
  - Step C: Qdrant 벡터 검색으로 근거 확장 및 검증 (support_count, support_ratio)
  - Step D: Connected Components로 의미 중복 제거 (이중 임계값 + Evidence overlap 가드레일)
  - Step E~H: 비교군 기반 차별 강점 계산 (distinct일 때만)
    - Step E: 비교군 구성 (category 필터 + 대표 벡터 검색)
    - Step F: 비교군 강점 인덱스 (실시간 계산)
    - Step G: 타겟 vs 비교군 유사도 (distinct = 1 - max_sim)
    - Step H: 최종 점수 계산 (rep * (1 + alpha * distinct))

#### 2.2. 확장성 분석

**단일 Pod 처리 능력:**
- **최대 RPS**: 10-15 req/s
- **최대 Goodput**: 12-14 req/s (SLA 준수, TTFT < 2초)
- **SLA 준수율**: 85% → 92% (우선순위 큐 적용 후)
- **동시 요청 수**: 20-30개
- **GPU 활용률**: 60-80%
- **우선순위 큐 효과**: 작은 요청의 TTFT 30-40% 개선

**수평 확장 효과:**
- **2 Pods**: 최대 20-30 req/s
- **5 Pods**: 최대 50-75 req/s
- **10 Pods**: 최대 100-150 req/s

**확장 효율성:**
- **선형 확장**: Pod 수에 비례하여 처리량 증가
- **오버헤드**: 로드 밸런싱 오버헤드 < 5%

---

## 향후 성장 대응 계획

### 1. 단계별 확장 계획

#### 1.1. 초기 단계 (0-3개월, 1,000-10,000 req/day)

**인프라 구성:**
- **Pod 수**: 2개 (최소 고가용성)
- **GPU 인스턴스**: RTX 3090 (24GB) 또는 동등
- **로드 밸런서**: Nginx (단일 인스턴스)
- **모니터링**: Prometheus + Grafana (단일 인스턴스)

**비용:**
- **월간**: 약 $400-600

**대응 능력:**
- **일일 요청**: 최대 10,000 requests
- **피크 RPS**: 최대 5 req/s
- **동시 사용자**: 최대 50명

#### 1.2. 성장 단계 (3-12개월, 10,000-100,000 req/day)

**인프라 구성:**
- **Pod 수**: 2-5개 (오토스케일링)
- **GPU 인스턴스**: A100 (40GB) 또는 동등
- **로드 밸런서**: AWS ALB 또는 GCP Load Balancer
- **모니터링**: Prometheus + Grafana (고가용성)
- **Qdrant**: 클러스터 모드 (Primary + 2 Replicas)

**비용:**
- **월간**: 약 $1,000-2,000

**대응 능력:**
- **일일 요청**: 최대 100,000 requests
- **피크 RPS**: 최대 50 req/s
- **동시 사용자**: 최대 500명

**확장 트리거:**
- CPU 사용률 > 70% 지속
- GPU 사용률 > 80% 지속
- 요청 수 > 100 req/min per Pod

#### 1.3. 확장 단계 (12개월+, 100,000-1,000,000 req/day)

**인프라 구성:**
- **Pod 수**: 5-20개 (오토스케일링)
- **GPU 인스턴스**: A100 (40GB) 또는 동등 (다중)
- **로드 밸런서**: 글로벌 로드 밸런서 (다중 리전)
- **모니터링**: 완전 관리형 모니터링 스택
- **Qdrant**: 클러스터 모드 (Primary + 5 Replicas, 샤딩)
- **캐싱**: Redis 클러스터 (분산 캐싱)

**비용:**
- **월간**: 약 $5,000-10,000

**대응 능력:**
- **일일 요청**: 최대 1,000,000 requests
- **피크 RPS**: 최대 500 req/s
- **동시 사용자**: 최대 5,000명

**확장 트리거:**
- 자동 스케일링 정책에 따라 자동 확장
- 예측 기반 스케일링 (시간대별 트래픽 패턴)

### 2. 성장 대응 전략

#### 2.1. 사용자 100배 증가 시나리오

**초기 상태:**
- **일일 요청**: 1,000 requests/day
- **Pod 수**: 2개
- **비용**: $400/월

**100배 증가 후:**
- **일일 요청**: 100,000 requests/day
- **필요 Pod 수**: 10-15개 (오토스케일링)
- **예상 비용**: $2,000-3,000/월

**대응 방법:**
1. **오토스케일링 활성화**: HPA 정책에 따라 자동 확장
2. **캐싱 강화**: Redis 클러스터로 캐시 히트율 향상
3. **배치 처리 최적화**: 
   - 동적 배치 크기로 처리량 향상
   - 우선순위 큐로 작은 요청의 SLA 보호
   - vLLM 메트릭 수집으로 병목 구간 식별
4. **Qdrant 클러스터**: 읽기 부하 분산
5. **구조화된 강점 추출**: Step A~H 파이프라인으로 근거 검증, 중복 제거, 차별점 계산
6. **Query Expansion**: 검색 품질 향상으로 재검색 감소

**예상 효과:**
- **서비스 중단 없이 확장**: 오토스케일링으로 자동 대응
- **응답 시간 유지**: 추가 Pod로 부하 분산
- **SLA 준수율 향상**: 우선순위 큐로 작은 요청 보호 (85% → 92%)
- **Goodput 향상**: SLA 기반 처리량 측정으로 실제 품질 확인
- **비용 효율성**: 사용량에 따른 동적 조정

#### 2.2. 글로벌 확장 시나리오

**다중 리전 배포:**
- **리전 1**: 한국 (서울)
- **리전 2**: 미국 (버지니아)
- **리전 3**: 유럽 (프랑크푸르트)

**구성:**
- 각 리전에 독립적인 Kubernetes 클러스터
- 글로벌 로드 밸런서로 지리적 라우팅
- Qdrant 클러스터를 리전별로 구성

**장점:**
- **지연 시간 감소**: 사용자와 가까운 리전으로 라우팅
- **고가용성**: 한 리전 장애 시 다른 리전으로 자동 전환
- **규제 준수**: 데이터 주권 요구사항 충족

### 3. 비용 최적화 전략

#### 3.1. 스팟 인스턴스 활용

**GPU 스팟 인스턴스:**
- **비용 절감**: 온디맨드 대비 60-90% 저렴
- **사용 시나리오**: 배치 작업, 개발/테스트 환경
- **리스크**: 중단 가능성 (5분 전 알림)

#### 3.2. 예약 인스턴스

**1년 예약:**
- **비용 절감**: 온디맨드 대비 30-50% 저렴
- **사용 시나리오**: 안정적인 베이스 로드
- **구성**: 최소 Pod 수 (2개)를 예약 인스턴스로 운영

#### 3.3. 오토스케일링 최적화

**스케일 다운 정책:**
- **안정화 기간**: 5분 (빈번한 스케일링 방지)
- **최소 Pod 수**: 2개 (고가용성 유지)
- **비용 효과**: 유휴 시간 비용 절감

### 4. 안정적 운영 보장

#### 4.1. 고가용성 구성

**Pod 분산:**
- **가용 영역**: 최소 2개 가용 영역에 Pod 분산
- **노드 분산**: 동일 Pod가 동일 노드에 집중되지 않도록 설정

**데이터베이스 복제:**
- **Qdrant**: Primary + Replicas (최소 2개)
- **Redis**: Master-Slave 복제
- **RDB**: Primary-Replica 구성

#### 4.2. 장애 복구

**자동 복구:**
- **Pod 재시작**: CrashLoopBackOff 자동 재시작
- **헬스 체크**: Liveness/Readiness Probe로 자동 복구
- **로드 밸런서**: 비정상 Pod 자동 제외

**백업 및 복구:**
- **Qdrant 스냅샷**: 일일 백업
- **모델 캐시**: S3/GCS에 저장
- **설정 백업**: GitOps로 버전 관리

#### 4.3. 모니터링 및 알림

**실시간 모니터링:**
- **Grafana 대시보드**: 24/7 모니터링
- **알림**: Slack, PagerDuty 통합
- **온콜**: 장애 시 즉시 대응

**예측 모니터링:**
- **트래픽 예측**: 시계열 분석으로 트래픽 예측
- **리소스 예측**: 리소스 사용량 예측 및 알림
- **비용 예측**: 비용 추세 분석 및 알림

---

## 결론

본 문서에서 제시한 인프라 구조와 모니터링 계획은 다음과 같은 효과를 제공합니다:

1. **확장성**: 오토스케일링으로 사용자 100배 증가에도 대응 가능
2. **고가용성**: 다중 Pod 및 데이터베이스 복제로 장애 복구
3. **성능**: 
   - 로드 밸런싱 및 최적화로 응답 시간 유지
   - 우선순위 큐로 작은 요청의 SLA 보호 (SLA 준수율 85% → 92%)
   - 구조화된 Step A~H 파이프라인으로 근거 검증, 중복 제거, 차별점 계산
   - Query Expansion으로 검색 품질 향상
4. **비용 효율성**: 오토스케일링 및 스팟 인스턴스로 비용 최적화
5. **모니터링**: 
   - 실시간 모니터링 및 알림으로 안정적 운영
   - vLLM 메트릭 수집 (Prefill/Decode 분리, TTFT, TPS, TPOT)으로 병목 구간 식별
   - Goodput 추적으로 실제 품질 확인 (SLA 기반 처리량)
   - GPUMonitor로 GPU 메트릭 자동 수집

**현재 구현 상태:**
- ✅ MetricsCollector: SQLite + 로그 파일 기반 메트릭 수집
- ✅ GoodputTracker: SLA 기반 Goodput 추적
- ✅ GPUMonitor: pynvml 기반 GPU 모니터링
- ✅ 우선순위 큐: Prefill 비용 기반 태스크 스케줄링
- ✅ 구조화된 강점 추출: Step A~H 파이프라인으로 근거 검증, 중복 제거, 차별점 계산
- ✅ Query Expansion: 이미지 검색 쿼리 확장
- 🔄 Prometheus 통합: 향후 확장 계획

이러한 구성으로 프로덕션 환경에서 안정적이고 확장 가능한 서비스를 제공할 수 있습니다.

---

## 관련 문서

- [FINAL_ARCHITECTURE.md](FINAL_ARCHITECTURE.md): 통합 아키텍처 개요
- [ARCHITECTURE.md](ARCHITECTURE.md): 모듈화 아키텍처 상세
- [LLM_SERVICE_DESIGN.md](LLM_SERVICE_DESIGN.md): LLM 서비스 설계 상세
- [RAG_ARCHITECTURE.md](RAG_ARCHITECTURE.md): RAG 아키텍처 상세
- [API_SPECIFICATION.md](API_SPECIFICATION.md): API 인터페이스 명세
- [EXTERNAL_SYSTEM_INTEGRATION.md](EXTERNAL_SYSTEM_INTEGRATION.md): 외부 시스템 통합 설계
