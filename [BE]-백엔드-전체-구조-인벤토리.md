# 백엔드 전체 구조 인벤토리

상위 문서: [Backend Workspace](Backend-Workspace)

## 1. 목적과 집계 기준

- 대상 저장소: `3-team-Tasteam-be`
- 작성 방식: 현재 워크트리 스냅샷을 기준으로 정리한 정적 구조 인벤토리
- 스캔 범위: `app-api/src/main/java`, `app-api/src/test/java`, `app-api/src/testFixtures/java`, `app-api/src/main/resources`, `app-api/src/test/resources`
- 타입 수는 선언 기준이다. 같은 파일 안의 중첩 `class`, `record`, `enum`, `interface`, `@interface`도 각각 집계한다.
- 사용자가 요청한 전체 클래스 수는 `class + record + enum` 합계로 먼저 제시하고, `interface + @interface`는 별도 참고 수치로 분리한다.

### 1-1. 현재 스냅샷 핵심 수치

| 구분 | Java 파일 수 | class/record/enum | 전체 타입 선언 |
| --- | --- | --- | --- |
| main | 970 | 936 | 1085 |
| test | 210 | 418 | 429 |
| fixture | 16 | 16 | 16 |
| 합계 | 1196 | 1370 | 1530 |

### 1-2. 선언 종류별 집계

| 선언 종류 | 개수 |
| --- | --- |
| class | 915 |
| record | 378 |
| enum | 77 |
| interface | 138 |
| @interface | 22 |

### 1-3. 설정 계약 범위

- 애플리케이션 설정은 `app-api/src/main/resources/application*.yml`과 `config/`, `monitoring/`, `docker/`에 분산되어 있다.
- DB 스키마 변경은 `app-api/src/main/resources/db/migration`과 `src/main/java/db/migration`의 Java migration이 함께 책임진다.
- 테스트 설정은 `app-api/src/test/resources/application-test.yml`과 `com.tasteam.config` 테스트 구성 클래스가 함께 정의한다.

## 2. 전체 백엔드 루트 트리

### 2-1. 루트 트리

```text
3-team-Tasteam-be/
├── app-api/
│   ├── src/
│   ├── build.gradle
│   └── Dockerfile
├── config/
│   ├── checkstyle/
│   ├── formatter/
│   └── kafka-connect/
├── deploy/
│   └── codedeploy/
├── docker/
│   ├── grafana/
│   ├── kafka-connect/
│   ├── postgis/
│   ├── prometheus/
│   └── tempo/
├── docs/
│   ├── convention/
│   ├── policy/
│   ├── spec/
│   ├── test/
│   ├── troubleshooting/
│   ├── grafana-dashboard-spec.md
│   ├── issue-automation.md
│   ├── metrics-tech-spec.md
│   └── README.md
├── gradle/
│   ├── flyway/
│   └── wrapper/
├── monitoring/
│   ├── alloy/
│   ├── grafana/
│   ├── loki/
│   ├── prometheus/
│   ├── tempo/
│   └── README.md
├── scripts/
│   ├── bootstrap/
│   └── troubleshooting/
├── build.gradle
├── CLAUDE.md
├── docker-compose.kafka.yml
├── docker-compose.local-monitoring.yml
├── docker-compose.local.yml
├── gradlew
├── gradlew.bat
├── package-lock.json
├── package.json
└── settings.gradle
```

### 2-2. 구조 관계도

```mermaid
flowchart LR
    Api["ApiApplication"] --> Batch["batch/*"]
    Api --> Domain["domain/*"]
    Api --> Global["global/*"]
    Api --> Infra["infra/*"]
    Domain --> Controller["controller/docs"]
    Domain --> Service["service/policy/validator"]
    Domain --> Persistence["entity/repository"]
    Infra --> Resources["resources/static/db/templates"]
    Test["src/test/java"] --> Domain
    Fixture["src/testFixtures/java"] --> Test
```

### 2-3. 요청 흐름

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as controller
    participant Service as service
    participant Repository as repository
    participant Infra as infra/global
    participant Resource as db/resources

    Client->>Controller: HTTP/WS request
    Controller->>Service: Request DTO 전달
    Service->>Repository: Entity 조회/저장
    Service->>Infra: Redis/S3/MQ/Webhook/AI 호출
    Repository->>Resource: SQL/Flyway/Static 설정 반영
    Infra-->>Service: 외부 연동 결과 반환
    Service-->>Controller: Response DTO 조립
    Controller-->>Client: 응답 반환
```

## 3. `app-api/src/main/java` 전체 패키지 트리

```text
java/
├── com/
│   └── tasteam/
│       ├── batch/
│       │   ├── ai/
│       │   │   ├── comparison/
│       │   │   │   ├── broker/
│       │   │   │   │   └── SyncRestaurantComparisonJobBroker.java [class SyncRestaurantComparisonJobBroker]
│       │   │   │   ├── config/
│       │   │   │   │   ├── RestaurantComparisonBatchConfig.java [class RestaurantComparisonBatchConfig]
│       │   │   │   │   └── RestaurantComparisonBatchProperties.java [class RestaurantComparisonBatchProperties]
│       │   │   │   ├── runner/
│       │   │   │   │   └── RestaurantComparisonBatchRunner.java [class RestaurantComparisonBatchRunner]
│       │   │   │   ├── service/
│       │   │   │   │   └── RestaurantComparisonJobProducer.java [class RestaurantComparisonJobProducer]
│       │   │   │   └── worker/
│       │   │   │       └── RestaurantComparisonJobWorker.java [class RestaurantComparisonJobWorker]
│       │   │   ├── event/
│       │   │   │   └── BatchExecutionFinishedEvent.java [record BatchExecutionFinishedEvent]
│       │   │   ├── report/
│       │   │   │   ├── BatchReportDiscordMessageFactory.java [class BatchReportDiscordMessageFactory, class TypeCount]
│       │   │   │   └── BatchReportWebhookEventListener.java [class BatchReportWebhookEventListener]
│       │   │   ├── review/
│       │   │   │   ├── broker/
│       │   │   │   │   └── SyncReviewAnalysisJobBroker.java [class SyncReviewAnalysisJobBroker]
│       │   │   │   ├── config/
│       │   │   │   │   ├── ReviewAnalysisBatchConfig.java [class ReviewAnalysisBatchConfig]
│       │   │   │   │   └── ReviewAnalysisBatchProperties.java [class ReviewAnalysisBatchProperties]
│       │   │   │   ├── runner/
│       │   │   │   │   ├── AnalysisRunResult.java [interface AnalysisRunResult, record Success, record Failure]
│       │   │   │   │   ├── ReviewAnalysisBatchRunner.java [class ReviewAnalysisBatchRunner]
│       │   │   │   │   └── ReviewAnalysisRunner.java [class ReviewAnalysisRunner]
│       │   │   │   ├── service/
│       │   │   │   │   └── ReviewAnalysisJobProducer.java [class ReviewAnalysisJobProducer]
│       │   │   │   └── worker/
│       │   │   │       └── ReviewAnalysisJobWorker.java [class ReviewAnalysisJobWorker]
│       │   │   ├── scheduler/
│       │   │   │   ├── DailyAiBatchScheduler.java [class DailyAiBatchScheduler]
│       │   │   │   └── WeeklyRestaurantComparisonScheduler.java [class WeeklyRestaurantComparisonScheduler]
│       │   │   ├── service/
│       │   │   │   ├── AiBatchFinishService.java [class AiBatchFinishService, record Counts]
│       │   │   │   ├── AiJobBroker.java [interface AiJobBroker]
│       │   │   │   ├── AiJobClaimService.java [class AiJobClaimService]
│       │   │   │   └── UnclosedAiJobStatusCorrectionService.java [class UnclosedAiJobStatusCorrectionService, record CorrectionResult]
│       │   │   └── vector/
│       │   │       ├── broker/
│       │   │       │   └── SyncVectorUploadJobBroker.java [class SyncVectorUploadJobBroker]
│       │   │       ├── config/
│       │   │       │   ├── VectorUploadBatchConfig.java [class VectorUploadBatchConfig]
│       │   │       │   └── VectorUploadBatchProperties.java [class VectorUploadBatchProperties]
│       │   │       ├── runner/
│       │   │       │   ├── VectorUploadBatchRunner.java [class VectorUploadBatchRunner]
│       │   │       │   ├── VectorUploadInvokeResult.java [interface VectorUploadInvokeResult, record Success, record Failure]
│       │   │       │   ├── VectorUploadRunner.java [class VectorUploadRunner]
│       │   │       │   └── VectorUploadRunResult.java [interface VectorUploadRunResult, record Success, record DataMissing, record InvokeFailed, record SyncSkipped]
│       │   │       ├── service/
│       │   │       │   ├── VectorUploadDataLoadService.java [class VectorUploadDataLoadService, record RestaurantWithReviews]
│       │   │       │   ├── VectorUploadEpochSyncService.java [class VectorUploadEpochSyncService]
│       │   │       │   └── VectorUploadJobProducer.java [class VectorUploadJobProducer]
│       │   │       └── worker/
│       │   │           └── VectorUploadJobWorker.java [class VectorUploadJobWorker]
│       │   ├── analytics/
│       │   │   └── scheduler/
│       │   │       ├── RawDataExportScheduler.java [class RawDataExportScheduler]
│       │   │       └── UserActivityS3SuccessMarkerScheduler.java [class UserActivityS3SuccessMarkerScheduler]
│       │   ├── dummy/
│       │   │   ├── repository/
│       │   │   │   └── DummyDataJdbcRepository.java [class DummyDataJdbcRepository]
│       │   │   ├── service/
│       │   │   │   └── DummyDataSeedService.java [class DummyDataSeedService, class SeedCancelledException, record GroupSeedResult, class DummySeedStepException, class LongIdBuffer]
│       │   │   └── DummySeedJobTracker.java [class DummySeedJobTracker, enum Status]
│       │   ├── image/
│       │   │   └── optimization/
│       │   │       ├── entity/
│       │   │       │   ├── ImageOptimizationJob.java [class ImageOptimizationJob]
│       │   │       │   └── OptimizationJobStatus.java [enum OptimizationJobStatus]
│       │   │       ├── repository/
│       │   │       │   └── ImageOptimizationJobRepository.java [interface ImageOptimizationJobRepository]
│       │   │       ├── scheduler/
│       │   │       │   └── ImageOptimizationScheduler.java [class ImageOptimizationScheduler]
│       │   │       └── service/
│       │   │           └── ImageOptimizationService.java [class ImageOptimizationService, enum OptimizationOutcome, record OptimizationResult]
│       │   └── recommendation/
│       │       └── runner/
│       │           └── RecommendationImportBatchRunner.java [class RecommendationImportBatchRunner]
│       ├── domain/
│       │   ├── admin/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── AdminAnnouncementControllerDocs.java [interface AdminAnnouncementControllerDocs]
│       │   │   │   │   ├── AdminAuthControllerDocs.java [interface AdminAuthControllerDocs]
│       │   │   │   │   ├── AdminDummyControllerDocs.java [interface AdminDummyControllerDocs]
│       │   │   │   │   ├── AdminFoodCategoryControllerDocs.java [interface AdminFoodCategoryControllerDocs]
│       │   │   │   │   ├── AdminGeocodingControllerDocs.java [interface AdminGeocodingControllerDocs]
│       │   │   │   │   ├── AdminGroupControllerDocs.java [interface AdminGroupControllerDocs]
│       │   │   │   │   ├── AdminJobControllerDocs.java [interface AdminJobControllerDocs]
│       │   │   │   │   ├── AdminMenuControllerDocs.java [interface AdminMenuControllerDocs]
│       │   │   │   │   ├── AdminPromotionControllerDocs.java [interface AdminPromotionControllerDocs]
│       │   │   │   │   ├── AdminRawDataExportControllerDocs.java [interface AdminRawDataExportControllerDocs]
│       │   │   │   │   ├── AdminRecommendationImportControllerDocs.java [interface AdminRecommendationImportControllerDocs]
│       │   │   │   │   ├── AdminReportControllerDocs.java [interface AdminReportControllerDocs]
│       │   │   │   │   ├── AdminRestaurantControllerDocs.java [interface AdminRestaurantControllerDocs]
│       │   │   │   │   ├── AdminReviewControllerDocs.java [interface AdminReviewControllerDocs]
│       │   │   │   │   └── AdminScheduleControllerDocs.java [interface AdminScheduleControllerDocs]
│       │   │   │   ├── AdminAnnouncementController.java [class AdminAnnouncementController]
│       │   │   │   ├── AdminAuthController.java [class AdminAuthController]
│       │   │   │   ├── AdminDummyController.java [class AdminDummyController]
│       │   │   │   ├── AdminFoodCategoryController.java [class AdminFoodCategoryController]
│       │   │   │   ├── AdminGeocodingController.java [class AdminGeocodingController]
│       │   │   │   ├── AdminGroupController.java [class AdminGroupController]
│       │   │   │   ├── AdminJobController.java [class AdminJobController]
│       │   │   │   ├── AdminMenuController.java [class AdminMenuController]
│       │   │   │   ├── AdminPromotionController.java [class AdminPromotionController]
│       │   │   │   ├── AdminRawDataExportController.java [class AdminRawDataExportController]
│       │   │   │   ├── AdminRecommendationImportController.java [class AdminRecommendationImportController]
│       │   │   │   ├── AdminReportController.java [class AdminReportController]
│       │   │   │   ├── AdminRestaurantController.java [class AdminRestaurantController]
│       │   │   │   ├── AdminReviewController.java [class AdminReviewController]
│       │   │   │   ├── AdminScheduleController.java [class AdminScheduleController]
│       │   │   │   └── AdminSpaFallbackController.java [class AdminSpaFallbackController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── AdminAnnouncementCreateRequest.java [record AdminAnnouncementCreateRequest]
│       │   │   │   │   ├── AdminAnnouncementUpdateRequest.java [record AdminAnnouncementUpdateRequest]
│       │   │   │   │   ├── AdminDummySeedRequest.java [record AdminDummySeedRequest]
│       │   │   │   │   ├── AdminFoodCategoryCreateRequest.java [record AdminFoodCategoryCreateRequest]
│       │   │   │   │   ├── AdminGroupCreateRequest.java [record AdminGroupCreateRequest]
│       │   │   │   │   ├── AdminLoginRequest.java [record AdminLoginRequest]
│       │   │   │   │   ├── AdminPromotionCreateRequest.java [record AdminPromotionCreateRequest]
│       │   │   │   │   ├── AdminPromotionUpdateRequest.java [record AdminPromotionUpdateRequest]
│       │   │   │   │   ├── AdminRawDataExportRequest.java [record AdminRawDataExportRequest]
│       │   │   │   │   ├── AdminRecommendationImportRequest.java [record AdminRecommendationImportRequest]
│       │   │   │   │   ├── AdminReportStatusUpdateRequest.java [record AdminReportStatusUpdateRequest]
│       │   │   │   │   ├── AdminRestaurantCreateRequest.java [record AdminRestaurantCreateRequest]
│       │   │   │   │   ├── AdminRestaurantSearchCondition.java [record AdminRestaurantSearchCondition]
│       │   │   │   │   └── AdminRestaurantUpdateRequest.java [record AdminRestaurantUpdateRequest]
│       │   │   │   └── response/
│       │   │   │       ├── AdminAnnouncementDetailResponse.java [record AdminAnnouncementDetailResponse]
│       │   │   │       ├── AdminAnnouncementListItem.java [record AdminAnnouncementListItem]
│       │   │   │       ├── AdminCleanupPendingImageResponse.java [record AdminCleanupPendingImageResponse]
│       │   │   │       ├── AdminDataCountResponse.java [record AdminDataCountResponse]
│       │   │   │       ├── AdminDummySeedResponse.java [record AdminDummySeedResponse]
│       │   │   │       ├── AdminGeocodingResponse.java [record AdminGeocodingResponse]
│       │   │   │       ├── AdminGroupListItem.java [record AdminGroupListItem]
│       │   │   │       ├── AdminJobResponse.java [record AdminJobResponse]
│       │   │   │       ├── AdminLoginResponse.java [record AdminLoginResponse]
│       │   │   │       ├── AdminPendingJobResponse.java [record AdminPendingJobResponse]
│       │   │   │       ├── AdminPromotionDetailResponse.java [record AdminPromotionDetailResponse]
│       │   │   │       ├── AdminPromotionListItem.java [record AdminPromotionListItem]
│       │   │   │       ├── AdminRawDataExportAcceptedResponse.java [record AdminRawDataExportAcceptedResponse]
│       │   │   │       ├── AdminReportDetailResponse.java [record AdminReportDetailResponse]
│       │   │   │       ├── AdminReportListItem.java [record AdminReportListItem]
│       │   │   │       ├── AdminRestaurantDetailResponse.java [record AdminRestaurantDetailResponse, record FoodCategoryInfo]
│       │   │   │       ├── AdminRestaurantListItem.java [record AdminRestaurantListItem]
│       │   │   │       ├── AdminReviewListItem.java [record AdminReviewListItem]
│       │   │   │       ├── AdminUnoptimizedImageResponse.java [record AdminUnoptimizedImageResponse]
│       │   │   │       └── DummySeedStatusResponse.java [record DummySeedStatusResponse]
│       │   │   ├── policy/
│       │   │   │   └── AdminAuthPolicy.java [class AdminAuthPolicy]
│       │   │   └── service/
│       │   │       ├── AdminAnnouncementService.java [class AdminAnnouncementService]
│       │   │       ├── AdminGroupService.java [class AdminGroupService]
│       │   │       ├── AdminPromotionService.java [class AdminPromotionService]
│       │   │       ├── AdminReportService.java [class AdminReportService]
│       │   │       ├── AdminRestaurantService.java [class AdminRestaurantService]
│       │   │       └── AdminReviewService.java [class AdminReviewService]
│       │   ├── analytics/
│       │   │   ├── api/
│       │   │   │   ├── ActivityEvent.java [record ActivityEvent]
│       │   │   │   ├── ActivityEventMapper.java [interface ActivityEventMapper]
│       │   │   │   └── ActivitySink.java [interface ActivitySink]
│       │   │   ├── application/
│       │   │   │   ├── mapper/
│       │   │   │   │   ├── GroupMemberJoinedActivityEventMapper.java [class GroupMemberJoinedActivityEventMapper]
│       │   │   │   │   └── ReviewCreatedActivityEventMapper.java [class ReviewCreatedActivityEventMapper]
│       │   │   │   ├── ActivityDomainEventListener.java [class ActivityDomainEventListener]
│       │   │   │   ├── ActivityEventMapperRegistry.java [class ActivityEventMapperRegistry]
│       │   │   │   └── ActivityEventOrchestrator.java [class ActivityEventOrchestrator]
│       │   │   ├── config/
│       │   │   │   └── AnalyticsProperties.java [class AnalyticsProperties]
│       │   │   ├── dispatch/
│       │   │   │   ├── AnalyticsDispatchConfig.java [class AnalyticsDispatchConfig]
│       │   │   │   ├── AnalyticsDispatchProperties.java [class AnalyticsDispatchProperties, class Retry, class Circuit]
│       │   │   │   ├── UserActivityDispatchCircuitBreaker.java [class UserActivityDispatchCircuitBreaker]
│       │   │   │   ├── UserActivityDispatchOutboxDispatcher.java [class UserActivityDispatchOutboxDispatcher]
│       │   │   │   ├── UserActivityDispatchOutboxEntry.java [record UserActivityDispatchOutboxEntry]
│       │   │   │   ├── UserActivityDispatchOutboxJdbcRepository.java [class UserActivityDispatchOutboxJdbcRepository]
│       │   │   │   ├── UserActivityDispatchOutboxMetricsCollector.java [class UserActivityDispatchOutboxMetricsCollector]
│       │   │   │   ├── UserActivityDispatchOutboxService.java [class UserActivityDispatchOutboxService]
│       │   │   │   ├── UserActivityDispatchOutboxStatus.java [enum UserActivityDispatchOutboxStatus]
│       │   │   │   ├── UserActivityDispatchOutboxSummary.java [record UserActivityDispatchOutboxSummary]
│       │   │   │   ├── UserActivityDispatchResult.java [record UserActivityDispatchResult]
│       │   │   │   ├── UserActivityDispatchSink.java [interface UserActivityDispatchSink]
│       │   │   │   ├── UserActivityDispatchSinkRegistry.java [class UserActivityDispatchSinkRegistry]
│       │   │   │   └── UserActivityDispatchTarget.java [enum UserActivityDispatchTarget]
│       │   │   ├── export/
│       │   │   │   ├── CsvRowConsumer.java [interface CsvRowConsumer]
│       │   │   │   ├── RawDataExportAsyncLauncher.java [class RawDataExportAsyncLauncher]
│       │   │   │   ├── RawDataExportCommand.java [record RawDataExportCommand]
│       │   │   │   ├── RawDataExportItemResult.java [record RawDataExportItemResult]
│       │   │   │   ├── RawDataExportResult.java [record RawDataExportResult]
│       │   │   │   ├── RawDataExportRuntimeDiagnostics.java [interface RawDataExportRuntimeDiagnostics]
│       │   │   │   ├── RawDataExportRuntimeDiagnosticsLogger.java [class RawDataExportRuntimeDiagnosticsLogger]
│       │   │   │   ├── RawDataExportService.java [interface RawDataExportService]
│       │   │   │   ├── RawDataExportServiceImpl.java [class RawDataExportServiceImpl, record CsvPayload]
│       │   │   │   ├── RawDataExportSourceJdbcRepository.java [class RawDataExportSourceJdbcRepository]
│       │   │   │   └── RawDataType.java [enum RawDataType]
│       │   │   ├── ingest/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ClientActivityIngestControllerDocs.java [interface ClientActivityIngestControllerDocs]
│       │   │   │   ├── dto/
│       │   │   │   │   ├── request/
│       │   │   │   │   │   ├── ClientActivityEventItemRequest.java [record ClientActivityEventItemRequest]
│       │   │   │   │   │   └── ClientActivityEventsIngestRequest.java [record ClientActivityEventsIngestRequest]
│       │   │   │   │   └── response/
│       │   │   │   │       └── ClientActivityEventsIngestResponse.java [record ClientActivityEventsIngestResponse]
│       │   │   │   ├── AnalyticsIngestConfig.java [class AnalyticsIngestConfig]
│       │   │   │   ├── AnalyticsIngestProperties.java [class AnalyticsIngestProperties, class RateLimit]
│       │   │   │   ├── ClientActivityIngestController.java [class ClientActivityIngestController]
│       │   │   │   ├── ClientActivityIngestRateLimiter.java [class ClientActivityIngestRateLimiter, record WindowCounter]
│       │   │   │   └── ClientActivityIngestService.java [class ClientActivityIngestService]
│       │   │   ├── persistence/
│       │   │   │   ├── UserActivityEventEntity.java [class UserActivityEventEntity]
│       │   │   │   ├── UserActivityEventJdbcRepository.java [class UserActivityEventJdbcRepository]
│       │   │   │   ├── UserActivityEventStoreService.java [class UserActivityEventStoreService]
│       │   │   │   └── UserActivityStoredHook.java [interface UserActivityStoredHook]
│       │   │   └── resilience/
│       │   │       ├── UserActivityReplayMetricsCollector.java [class UserActivityReplayMetricsCollector]
│       │   │       ├── UserActivityReplayResult.java [record UserActivityReplayResult]
│       │   │       ├── UserActivityReplayRunner.java [class UserActivityReplayRunner]
│       │   │       ├── UserActivityReplayService.java [class UserActivityReplayService]
│       │   │       ├── UserActivitySourceOutboxEntry.java [record UserActivitySourceOutboxEntry]
│       │   │       ├── UserActivitySourceOutboxJdbcRepository.java [class UserActivitySourceOutboxJdbcRepository]
│       │   │       ├── UserActivitySourceOutboxMetricsCollector.java [class UserActivitySourceOutboxMetricsCollector]
│       │   │       ├── UserActivitySourceOutboxService.java [class UserActivitySourceOutboxService]
│       │   │       ├── UserActivitySourceOutboxStatus.java [enum UserActivitySourceOutboxStatus]
│       │   │       └── UserActivitySourceOutboxSummary.java [record UserActivitySourceOutboxSummary]
│       │   ├── announcement/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── AnnouncementControllerDocs.java [interface AnnouncementControllerDocs]
│       │   │   │   └── AnnouncementController.java [class AnnouncementController]
│       │   │   ├── dto/
│       │   │   │   └── response/
│       │   │   │       ├── AnnouncementDetailResponse.java [record AnnouncementDetailResponse]
│       │   │   │       └── AnnouncementListResponse.java [record AnnouncementListResponse]
│       │   │   ├── entity/
│       │   │   │   └── Announcement.java [class Announcement]
│       │   │   ├── repository/
│       │   │   │   └── AnnouncementRepository.java [interface AnnouncementRepository]
│       │   │   └── service/
│       │   │       └── AnnouncementService.java [class AnnouncementService]
│       │   ├── auth/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── AuthApiDocs.java [interface AuthApiDocs]
│       │   │   │   └── AuthController.java [class AuthController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── TestAuthTokenRequest.java [record TestAuthTokenRequest]
│       │   │   │   └── response/
│       │   │   │       ├── RefreshTokenResponse.java [record RefreshTokenResponse]
│       │   │   │       └── TestAuthTokenResponse.java [record TestAuthTokenResponse]
│       │   │   ├── entity/
│       │   │   │   └── RefreshToken.java [class RefreshToken]
│       │   │   ├── repository/
│       │   │   │   └── RefreshTokenRepository.java [interface RefreshTokenRepository]
│       │   │   ├── service/
│       │   │   │   ├── TestAuthTokenService.java [class TestAuthTokenService, record TestTokenResult]
│       │   │   │   └── TokenRefreshService.java [class TokenRefreshService, record TokenPair]
│       │   │   └── store/
│       │   │       └── JpaRefreshTokenStore.java [class JpaRefreshTokenStore]
│       │   ├── batch/
│       │   │   ├── dto/
│       │   │   │   ├── JobStatusCount.java [record JobStatusCount]
│       │   │   │   └── JobTypeStatusCount.java [record JobTypeStatusCount]
│       │   │   ├── entity/
│       │   │   │   ├── AiJob.java [class AiJob]
│       │   │   │   ├── AiJobStatus.java [enum AiJobStatus]
│       │   │   │   ├── AiJobType.java [enum AiJobType]
│       │   │   │   ├── BatchExecution.java [class BatchExecution]
│       │   │   │   ├── BatchExecutionStatus.java [enum BatchExecutionStatus]
│       │   │   │   └── BatchType.java [enum BatchType]
│       │   │   └── repository/
│       │   │       ├── AiJobRepository.java [interface AiJobRepository]
│       │   │       └── BatchExecutionRepository.java [interface BatchExecutionRepository]
│       │   ├── chat/
│       │   │   ├── config/
│       │   │   │   ├── ChatStreamProperties.java [record ChatStreamProperties]
│       │   │   │   ├── ChatWebSocketAuthInterceptor.java [class ChatWebSocketAuthInterceptor]
│       │   │   │   ├── ChatWebSocketConfig.java [class ChatWebSocketConfig]
│       │   │   │   ├── ChatWebSocketHeartbeatConfig.java [class ChatWebSocketHeartbeatConfig]
│       │   │   │   └── ChatWebSocketHeartbeatProperties.java [record ChatWebSocketHeartbeatProperties]
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ChatControllerDocs.java [interface ChatControllerDocs]
│       │   │   │   └── ChatController.java [class ChatController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── ChatMessageFileRequest.java [record ChatMessageFileRequest]
│       │   │   │   │   ├── ChatMessageListRequest.java [record ChatMessageListRequest]
│       │   │   │   │   ├── ChatMessageSendRequest.java [record ChatMessageSendRequest]
│       │   │   │   │   └── ChatReadCursorUpdateRequest.java [record ChatReadCursorUpdateRequest]
│       │   │   │   ├── response/
│       │   │   │   │   ├── ChatMessageFileItemResponse.java [record ChatMessageFileItemResponse]
│       │   │   │   │   ├── ChatMessageItemResponse.java [record ChatMessageItemResponse]
│       │   │   │   │   ├── ChatMessageListResponse.java [record ChatMessageListResponse, record Meta, record Page]
│       │   │   │   │   ├── ChatMessageSendResponse.java [record ChatMessageSendResponse]
│       │   │   │   │   └── ChatReadCursorUpdateResponse.java [record ChatReadCursorUpdateResponse]
│       │   │   │   ├── ChatMessageCursor.java [record ChatMessageCursor]
│       │   │   │   ├── ChatMessageQueryDto.java [record ChatMessageQueryDto]
│       │   │   │   └── ChatRoomMemberSnapshot.java [record ChatRoomMemberSnapshot]
│       │   │   ├── entity/
│       │   │   │   ├── ChatMessage.java [class ChatMessage]
│       │   │   │   ├── ChatMessageFile.java [class ChatMessageFile]
│       │   │   │   ├── ChatRoom.java [class ChatRoom]
│       │   │   │   └── ChatRoomMember.java [class ChatRoomMember]
│       │   │   ├── event/
│       │   │   │   ├── ChatMessageSentEvent.java [record ChatMessageSentEvent]
│       │   │   │   └── SubgroupMemberJoinedSystemMessageListener.java [class SubgroupMemberJoinedSystemMessageListener]
│       │   │   ├── presence/
│       │   │   │   └── ChatRoomPresenceRegistry.java [class ChatRoomPresenceRegistry]
│       │   │   ├── repository/
│       │   │   │   ├── ChatMessageFileRepository.java [interface ChatMessageFileRepository]
│       │   │   │   ├── ChatMessageRepository.java [interface ChatMessageRepository]
│       │   │   │   ├── ChatRoomMemberRepository.java [interface ChatRoomMemberRepository]
│       │   │   │   └── ChatRoomRepository.java [interface ChatRoomRepository]
│       │   │   ├── service/
│       │   │   │   └── ChatService.java [class ChatService]
│       │   │   ├── stream/
│       │   │   │   ├── ChatStreamConfig.java [class ChatStreamConfig]
│       │   │   │   ├── ChatStreamGroupNameProvider.java [class ChatStreamGroupNameProvider]
│       │   │   │   ├── ChatStreamKeyResolver.java [class ChatStreamKeyResolver]
│       │   │   │   ├── ChatStreamPayload.java [record ChatStreamPayload]
│       │   │   │   ├── ChatStreamPublisher.java [class ChatStreamPublisher]
│       │   │   │   └── ChatStreamSubscriber.java [class ChatStreamSubscriber, enum EnsureGroupResult]
│       │   │   ├── type/
│       │   │   │   ├── ChatMessageFileType.java [enum ChatMessageFileType]
│       │   │   │   ├── ChatMessageListMode.java [enum ChatMessageListMode]
│       │   │   │   └── ChatMessageType.java [enum ChatMessageType]
│       │   │   └── ws/
│       │   │       ├── ChatMessageWsController.java [class ChatMessageWsController]
│       │   │       ├── ChatRoomPresenceListener.java [class ChatRoomPresenceListener]
│       │   │       ├── ChatRoomSubscriptionListener.java [class ChatRoomSubscriptionListener]
│       │   │       ├── ChatWebSocketObservabilityListener.java [class ChatWebSocketObservabilityListener, enum DisconnectReason]
│       │   │       └── WebSocketMetricsCollector.java [class WebSocketMetricsCollector]
│       │   ├── common/
│       │   │   ├── repository/
│       │   │   │   ├── QueryDslOrderUtil.java [class QueryDslOrderUtil]
│       │   │   │   └── QueryDslSupport.java [class QueryDslSupport]
│       │   │   ├── BaseCreatedAtEntity.java [class BaseCreatedAtEntity]
│       │   │   └── BaseTimeEntity.java [class BaseTimeEntity]
│       │   ├── favorite/
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── FavoriteCreateRequest.java [record FavoriteCreateRequest]
│       │   │   │   ├── response/
│       │   │   │   │   ├── FavoriteCreateResponse.java [record FavoriteCreateResponse]
│       │   │   │   │   ├── FavoritePageTargetsResponse.java [record FavoritePageTargetsResponse, record MyFavoriteTarget, record SubgroupFavoriteTarget]
│       │   │   │   │   ├── FavoriteRestaurantItem.java [record FavoriteRestaurantItem]
│       │   │   │   │   ├── RestaurantFavoriteTargetItem.java [record RestaurantFavoriteTargetItem]
│       │   │   │   │   ├── RestaurantFavoriteTargetsResponse.java [record RestaurantFavoriteTargetsResponse]
│       │   │   │   │   └── SubgroupFavoriteRestaurantItem.java [record SubgroupFavoriteRestaurantItem]
│       │   │   │   ├── FavoriteCountBySubgroupDto.java [record FavoriteCountBySubgroupDto]
│       │   │   │   ├── FavoriteCursor.java [record FavoriteCursor]
│       │   │   │   ├── FavoriteRestaurantQueryDto.java [record FavoriteRestaurantQueryDto]
│       │   │   │   ├── FavoriteSubgroupTargetRow.java [record FavoriteSubgroupTargetRow]
│       │   │   │   ├── SubgroupFavoriteCursor.java [record SubgroupFavoriteCursor]
│       │   │   │   └── SubgroupFavoriteRestaurantQueryDto.java [record SubgroupFavoriteRestaurantQueryDto]
│       │   │   ├── entity/
│       │   │   │   ├── MemberFavoriteRestaurant.java [class MemberFavoriteRestaurant]
│       │   │   │   └── SubgroupFavoriteRestaurant.java [class SubgroupFavoriteRestaurant]
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   ├── MemberFavoriteRestaurantQueryRepositoryImpl.java [class MemberFavoriteRestaurantQueryRepositoryImpl]
│       │   │   │   │   └── SubgroupFavoriteRestaurantQueryRepositoryImpl.java [class SubgroupFavoriteRestaurantQueryRepositoryImpl]
│       │   │   │   ├── MemberFavoriteRestaurantQueryRepository.java [interface MemberFavoriteRestaurantQueryRepository]
│       │   │   │   ├── MemberFavoriteRestaurantRepository.java [interface MemberFavoriteRestaurantRepository]
│       │   │   │   ├── SubgroupFavoriteRestaurantQueryRepository.java [interface SubgroupFavoriteRestaurantQueryRepository]
│       │   │   │   └── SubgroupFavoriteRestaurantRepository.java [interface SubgroupFavoriteRestaurantRepository]
│       │   │   ├── service/
│       │   │   │   ├── FavoriteAssembler.java [class FavoriteAssembler]
│       │   │   │   └── FavoriteService.java [class FavoriteService]
│       │   │   └── type/
│       │   │       ├── FavoriteState.java [enum FavoriteState]
│       │   │       └── FavoriteTargetType.java [enum FavoriteTargetType]
│       │   ├── file/
│       │   │   ├── config/
│       │   │   │   ├── FileCleanupProperties.java [class FileCleanupProperties]
│       │   │   │   └── FileUploadPolicyProperties.java [class FileUploadPolicyProperties]
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── schema/
│       │   │   │   │   │   └── FileSwaggerSuccessResponses.java [class FileSwaggerSuccessResponses, class PresignedUploadSuccessResponse, class DomainImageLinkSuccessResponse, class ImageDetailSuccessResponse, class ImageUrlSuccessResponse, class ImageSummarySuccessResponse]
│       │   │   │   │   └── FileControllerDocs.java [interface FileControllerDocs]
│       │   │   │   └── FileController.java [class FileController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── DomainImageLinkRequest.java [record DomainImageLinkRequest]
│       │   │   │   │   ├── ImageSummaryRequest.java [record ImageSummaryRequest]
│       │   │   │   │   ├── PresignedUploadFileRequest.java [record PresignedUploadFileRequest]
│       │   │   │   │   └── PresignedUploadRequest.java [record PresignedUploadRequest]
│       │   │   │   └── response/
│       │   │   │       ├── DomainImageItem.java [record DomainImageItem]
│       │   │   │       ├── DomainImageLinkResponse.java [record DomainImageLinkResponse]
│       │   │   │       ├── ImageDetailResponse.java [record ImageDetailResponse]
│       │   │   │       ├── ImageSummaryItem.java [record ImageSummaryItem]
│       │   │   │       ├── ImageSummaryResponse.java [record ImageSummaryResponse]
│       │   │   │       ├── ImageUrlResponse.java [record ImageUrlResponse]
│       │   │   │       ├── LinkedDomainResponse.java [record LinkedDomainResponse]
│       │   │   │       ├── PresignedUploadItem.java [record PresignedUploadItem]
│       │   │   │       └── PresignedUploadResponse.java [record PresignedUploadResponse]
│       │   │   ├── entity/
│       │   │   │   ├── DomainImage.java [class DomainImage]
│       │   │   │   ├── DomainType.java [enum DomainType]
│       │   │   │   ├── FilePurpose.java [enum FilePurpose]
│       │   │   │   ├── Image.java [class Image]
│       │   │   │   └── ImageStatus.java [enum ImageStatus]
│       │   │   ├── repository/
│       │   │   │   ├── DomainImageRepository.java [interface DomainImageRepository]
│       │   │   │   └── ImageRepository.java [interface ImageRepository]
│       │   │   ├── scheduler/
│       │   │   │   └── FileCleanupScheduler.java [class FileCleanupScheduler]
│       │   │   ├── service/
│       │   │   │   ├── DomainImageLinker.java [class DomainImageLinker]
│       │   │   │   └── FileService.java [class FileService]
│       │   │   └── validation/
│       │   │       ├── AllowedContentType.java [@interface AllowedContentType]
│       │   │       ├── AllowedContentTypeValidator.java [class AllowedContentTypeValidator]
│       │   │       ├── UploadFileSize.java [@interface UploadFileSize]
│       │   │       └── UploadFileSizeValidator.java [class UploadFileSizeValidator]
│       │   ├── group/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── GroupControllerDocs.java [interface GroupControllerDocs]
│       │   │   │   └── GroupController.java [class GroupController]
│       │   │   ├── dto/
│       │   │   │   ├── GroupCreateRequest.java [record GroupCreateRequest, record Location]
│       │   │   │   ├── GroupCreateResponse.java [record GroupCreateResponse]
│       │   │   │   ├── GroupEmailAuthenticationRequest.java [record GroupEmailAuthenticationRequest]
│       │   │   │   ├── GroupEmailAuthenticationResponse.java [record GroupEmailAuthenticationResponse]
│       │   │   │   ├── GroupEmailVerificationRequest.java [record GroupEmailVerificationRequest]
│       │   │   │   ├── GroupEmailVerificationResponse.java [record GroupEmailVerificationResponse]
│       │   │   │   ├── GroupGetResponse.java [record GroupGetResponse, record GroupData]
│       │   │   │   ├── GroupMemberListItem.java [record GroupMemberListItem]
│       │   │   │   ├── GroupMemberListResponse.java [record GroupMemberListResponse, record PageInfo]
│       │   │   │   ├── GroupPasswordAuthenticationRequest.java [record GroupPasswordAuthenticationRequest]
│       │   │   │   ├── GroupPasswordAuthenticationResponse.java [record GroupPasswordAuthenticationResponse]
│       │   │   │   └── GroupUpdateRequest.java [record GroupUpdateRequest]
│       │   │   ├── entity/
│       │   │   │   ├── Group.java [class Group]
│       │   │   │   ├── GroupAuthCode.java [class GroupAuthCode]
│       │   │   │   └── GroupMember.java [class GroupMember]
│       │   │   ├── event/
│       │   │   │   ├── GroupEventPublisher.java [class GroupEventPublisher]
│       │   │   │   ├── GroupMemberJoinedEvent.java [record GroupMemberJoinedEvent]
│       │   │   │   ├── GroupRequestReviewedEvent.java [record GroupRequestReviewedEvent, enum ReviewResult]
│       │   │   │   └── GroupRequestSubmittedEvent.java [record GroupRequestSubmittedEvent]
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── GroupQueryRepositoryImpl.java [class GroupQueryRepositoryImpl]
│       │   │   │   ├── projection/
│       │   │   │   │   ├── GroupLocationProjection.java [interface GroupLocationProjection]
│       │   │   │   │   └── GroupMemberCountProjection.java [interface GroupMemberCountProjection]
│       │   │   │   ├── GroupAuthCodeRepository.java [interface GroupAuthCodeRepository]
│       │   │   │   ├── GroupMemberRepository.java [interface GroupMemberRepository]
│       │   │   │   ├── GroupQueryRepository.java [interface GroupQueryRepository]
│       │   │   │   └── GroupRepository.java [interface GroupRepository]
│       │   │   ├── service/
│       │   │   │   ├── GroupAuthService.java [class GroupAuthService]
│       │   │   │   ├── GroupCreateService.java [class GroupCreateService]
│       │   │   │   ├── GroupFacade.java [class GroupFacade]
│       │   │   │   ├── GroupImageService.java [class GroupImageService]
│       │   │   │   ├── GroupInviteTokenService.java [class GroupInviteTokenService, record InviteToken, record InviteClaims]
│       │   │   │   └── GroupService.java [class GroupService]
│       │   │   └── type/
│       │   │       ├── GroupJoinType.java [enum GroupJoinType]
│       │   │       ├── GroupStatus.java [enum GroupStatus]
│       │   │       └── GroupType.java [enum GroupType]
│       │   ├── location/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── GeocodeControllerDocs.java [interface GeocodeControllerDocs]
│       │   │   │   └── GeocodeController.java [class GeocodeController]
│       │   │   ├── dto/
│       │   │   │   └── response/
│       │   │   │       └── ReverseGeocodeResponse.java [record ReverseGeocodeResponse]
│       │   │   └── service/
│       │   │       └── GeocodeService.java [class GeocodeService]
│       │   ├── main/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── MainControllerDocs.java [interface MainControllerDocs]
│       │   │   │   └── MainController.java [class MainController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── MainPageRequest.java [record MainPageRequest]
│       │   │   │   └── response/
│       │   │   │       ├── AiRecommendResponse.java [record AiRecommendResponse, record Section, record SectionItem]
│       │   │   │       ├── HomePageResponse.java [record HomePageResponse, record Section, record SectionItem]
│       │   │   │       └── MainPageResponse.java [record MainPageResponse, record Banners, record BannerItem, record Section, record SectionItem]
│       │   │   └── service/
│       │   │       ├── LocationContext.java [record LocationContext]
│       │   │       ├── MainDataService.java [class MainDataService, interface LocationQuery, interface NoLocationQuery]
│       │   │       └── MainService.java [class MainService]
│       │   ├── member/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── MemberControllerDocs.java [interface MemberControllerDocs]
│       │   │   │   └── MemberController.java [class MemberController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── MemberProfileUpdateRequest.java [record MemberProfileUpdateRequest]
│       │   │   │   └── response/
│       │   │   │       ├── GroupRequestPreviewResponse.java [record GroupRequestPreviewResponse]
│       │   │   │       ├── MemberGroupDetailSummaryResponse.java [record MemberGroupDetailSummaryResponse]
│       │   │   │       ├── MemberGroupDetailSummaryRow.java [record MemberGroupDetailSummaryRow]
│       │   │   │       ├── MemberGroupSummaryResponse.java [record MemberGroupSummaryResponse]
│       │   │   │       ├── MemberGroupSummaryRow.java [record MemberGroupSummaryRow]
│       │   │   │       ├── MemberMeResponse.java [record MemberMeResponse]
│       │   │   │       ├── MemberPreviewResponse.java [record MemberPreviewResponse]
│       │   │   │       ├── MemberSubgroupDetailSummaryResponse.java [record MemberSubgroupDetailSummaryResponse]
│       │   │   │       ├── MemberSubgroupDetailSummaryRow.java [record MemberSubgroupDetailSummaryRow]
│       │   │   │       ├── MemberSubgroupSummaryResponse.java [record MemberSubgroupSummaryResponse]
│       │   │   │       ├── MemberSubgroupSummaryRow.java [record MemberSubgroupSummaryRow]
│       │   │   │       ├── MemberSummaryResponse.java [record MemberSummaryResponse]
│       │   │   │       └── ReviewSummaryResponse.java [record ReviewSummaryResponse]
│       │   │   ├── entity/
│       │   │   │   ├── oauth/
│       │   │   │   │   └── MemberOAuthAccount.java [class MemberOAuthAccount]
│       │   │   │   ├── Member.java [class Member]
│       │   │   │   ├── MemberRole.java [enum MemberRole]
│       │   │   │   └── MemberStatus.java [enum MemberStatus]
│       │   │   ├── event/
│       │   │   │   └── MemberRegisteredEvent.java [record MemberRegisteredEvent]
│       │   │   ├── repository/
│       │   │   │   ├── MemberOAuthAccountRepository.java [interface MemberOAuthAccountRepository]
│       │   │   │   └── MemberRepository.java [interface MemberRepository]
│       │   │   └── service/
│       │   │       └── MemberService.java [class MemberService]
│       │   ├── notification/
│       │   │   ├── consumer/
│       │   │   │   ├── ConsumedNotificationEventJdbcRepository.java [class ConsumedNotificationEventJdbcRepository]
│       │   │   │   ├── NotificationDlqPublisher.java [class NotificationDlqPublisher]
│       │   │   │   ├── NotificationMessageProcessor.java [class NotificationMessageProcessor]
│       │   │   │   └── NotificationMessageQueueConsumer.java [class NotificationMessageQueueConsumer]
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── AdminNotificationControllerDocs.java [interface AdminNotificationControllerDocs]
│       │   │   │   │   └── NotificationControllerDocs.java [interface NotificationControllerDocs]
│       │   │   │   ├── AdminNotificationController.java [class AdminNotificationController]
│       │   │   │   └── NotificationController.java [class NotificationController]
│       │   │   ├── dispatch/
│       │   │   │   ├── EmailCircuitBreaker.java [class EmailCircuitBreaker]
│       │   │   │   ├── FcmCircuitBreaker.java [class FcmCircuitBreaker]
│       │   │   │   └── NotificationDispatcher.java [class NotificationDispatcher]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── AdminBroadcastAllRequest.java [record AdminBroadcastAllRequest]
│       │   │   │   │   ├── AdminBroadcastEmailRequest.java [record AdminBroadcastEmailRequest]
│       │   │   │   │   ├── AdminBroadcastPushRequest.java [record AdminBroadcastPushRequest]
│       │   │   │   │   ├── AdminPushNotificationRequest.java [record AdminPushNotificationRequest]
│       │   │   │   │   ├── NotificationPreferenceUpdateRequest.java [record NotificationPreferenceUpdateRequest, record NotificationPreferenceItem]
│       │   │   │   │   └── PushNotificationTargetRegisterRequest.java [record PushNotificationTargetRegisterRequest]
│       │   │   │   └── response/
│       │   │   │       ├── AdminBroadcastResultResponse.java [record AdminBroadcastResultResponse]
│       │   │   │       ├── AdminPushNotificationResponse.java [record AdminPushNotificationResponse]
│       │   │   │       ├── NotificationPreferenceResponse.java [record NotificationPreferenceResponse]
│       │   │   │       ├── NotificationResponse.java [record NotificationResponse]
│       │   │   │       └── UnreadCountResponse.java [record UnreadCountResponse]
│       │   │   ├── entity/
│       │   │   │   ├── MemberNotificationPreference.java [class MemberNotificationPreference]
│       │   │   │   ├── Notification.java [class Notification]
│       │   │   │   ├── NotificationChannel.java [enum NotificationChannel]
│       │   │   │   ├── NotificationType.java [enum NotificationType]
│       │   │   │   └── PushNotificationTarget.java [class PushNotificationTarget]
│       │   │   ├── event/
│       │   │   │   ├── AdminBroadcastNotificationEventListener.java [class AdminBroadcastNotificationEventListener]
│       │   │   │   ├── AdminBroadcastRequestedEvent.java [record AdminBroadcastRequestedEvent]
│       │   │   │   ├── ChatNotificationEventListener.java [class ChatNotificationEventListener]
│       │   │   │   ├── ChatNotificationMetricsCollector.java [class ChatNotificationMetricsCollector]
│       │   │   │   ├── NotificationDomainEventListener.java [class NotificationDomainEventListener]
│       │   │   │   └── NotificationEventListener.java [class NotificationEventListener]
│       │   │   ├── outbox/
│       │   │   │   ├── NotificationOutboxEntry.java [record NotificationOutboxEntry]
│       │   │   │   ├── NotificationOutboxJdbcRepository.java [class NotificationOutboxJdbcRepository]
│       │   │   │   ├── NotificationOutboxMetricsCollector.java [class NotificationOutboxMetricsCollector]
│       │   │   │   ├── NotificationOutboxScanner.java [class NotificationOutboxScanner]
│       │   │   │   ├── NotificationOutboxService.java [class NotificationOutboxService]
│       │   │   │   ├── NotificationOutboxStatus.java [enum NotificationOutboxStatus]
│       │   │   │   └── NotificationOutboxSummary.java [record NotificationOutboxSummary]
│       │   │   ├── payload/
│       │   │   │   └── NotificationRequestedPayload.java [record NotificationRequestedPayload]
│       │   │   ├── repository/
│       │   │   │   ├── NotificationPreferenceRepository.java [interface NotificationPreferenceRepository]
│       │   │   │   ├── NotificationRepository.java [interface NotificationRepository]
│       │   │   │   └── PushNotificationTargetRepository.java [interface PushNotificationTargetRepository]
│       │   │   └── service/
│       │   │       ├── FcmPushService.java [class FcmPushService]
│       │   │       ├── NotificationBroadcastService.java [class NotificationBroadcastService]
│       │   │       ├── NotificationPreferenceService.java [class NotificationPreferenceService]
│       │   │       └── NotificationService.java [class NotificationService]
│       │   ├── promotion/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── PromotionControllerDocs.java [interface PromotionControllerDocs]
│       │   │   │   └── PromotionController.java [class PromotionController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── PromotionSearchRequest.java [record PromotionSearchRequest]
│       │   │   │   ├── response/
│       │   │   │   │   ├── PromotionDetailResponse.java [record PromotionDetailResponse]
│       │   │   │   │   ├── PromotionSummaryResponse.java [record PromotionSummaryResponse]
│       │   │   │   │   └── SplashPromotionResponse.java [record SplashPromotionResponse]
│       │   │   │   ├── PromotionDetailDto.java [record PromotionDetailDto]
│       │   │   │   ├── PromotionSummaryDto.java [record PromotionSummaryDto]
│       │   │   │   └── SplashPromotionDto.java [record SplashPromotionDto]
│       │   │   ├── entity/
│       │   │   │   ├── AssetType.java [enum AssetType]
│       │   │   │   ├── DisplayChannel.java [enum DisplayChannel]
│       │   │   │   ├── DisplayStatus.java [enum DisplayStatus]
│       │   │   │   ├── Promotion.java [class Promotion]
│       │   │   │   ├── PromotionAsset.java [class PromotionAsset]
│       │   │   │   ├── PromotionDisplay.java [class PromotionDisplay]
│       │   │   │   ├── PromotionStatus.java [enum PromotionStatus]
│       │   │   │   └── PublishStatus.java [enum PublishStatus]
│       │   │   ├── repository/
│       │   │   │   ├── PromotionAssetRepository.java [interface PromotionAssetRepository]
│       │   │   │   ├── PromotionDisplayRepository.java [interface PromotionDisplayRepository]
│       │   │   │   ├── PromotionQueryRepository.java [interface PromotionQueryRepository]
│       │   │   │   ├── PromotionQueryRepositoryImpl.java [class PromotionQueryRepositoryImpl]
│       │   │   │   └── PromotionRepository.java [interface PromotionRepository]
│       │   │   └── service/
│       │   │       └── PromotionService.java [class PromotionService]
│       │   ├── recommendation/
│       │   │   ├── entity/
│       │   │   │   ├── RestaurantRecommendationImportCheckpoint.java [class RestaurantRecommendationImportCheckpoint]
│       │   │   │   ├── RestaurantRecommendationModel.java [class RestaurantRecommendationModel]
│       │   │   │   └── RestaurantRecommendationModelStatus.java [enum RestaurantRecommendationModelStatus]
│       │   │   ├── exception/
│       │   │   │   └── RecommendationBusinessException.java [class RecommendationBusinessException]
│       │   │   ├── importer/
│       │   │   │   ├── config/
│       │   │   │   │   ├── RecommendationImportPollingConfig.java [class RecommendationImportPollingConfig]
│       │   │   │   │   └── RecommendationImportPollingProperties.java [class RecommendationImportPollingProperties]
│       │   │   │   ├── DefaultRecommendationResultCsvReader.java [class DefaultRecommendationResultCsvReader]
│       │   │   │   ├── ParsedRecommendationCsvRow.java [record ParsedRecommendationCsvRow]
│       │   │   │   ├── RecommendationImportRowValidator.java [class RecommendationImportRowValidator]
│       │   │   │   ├── RecommendationResultCsvReader.java [interface RecommendationResultCsvReader]
│       │   │   │   ├── RecommendationResultImportFacade.java [interface RecommendationResultImportFacade]
│       │   │   │   ├── RecommendationResultImportFacadeCommand.java [record RecommendationResultImportFacadeCommand]
│       │   │   │   ├── RecommendationResultImportFacadeImpl.java [class RecommendationResultImportFacadeImpl, enum FailureType, record FailureClassification]
│       │   │   │   ├── RecommendationResultImportRequest.java [record RecommendationResultImportRequest]
│       │   │   │   ├── RecommendationResultImportResult.java [record RecommendationResultImportResult]
│       │   │   │   ├── RecommendationResultImportService.java [interface RecommendationResultImportService]
│       │   │   │   ├── RecommendationResultImportServiceImpl.java [class RecommendationResultImportServiceImpl, class ImportAccumulator]
│       │   │   │   ├── RecommendationResultObjectReader.java [interface RecommendationResultObjectReader]
│       │   │   │   ├── RecommendationResultS3Target.java [record RecommendationResultS3Target]
│       │   │   │   ├── S3RecommendationResultObjectReader.java [class S3RecommendationResultObjectReader, record S3Location]
│       │   │   │   └── S3RecommendationResultPollingService.java [class S3RecommendationResultPollingService, class RecommendationBatchFolderState, record S3Location]
│       │   │   ├── persistence/
│       │   │   │   ├── RestaurantRecommendationJdbcRepository.java [class RestaurantRecommendationJdbcRepository]
│       │   │   │   └── RestaurantRecommendationRow.java [record RestaurantRecommendationRow]
│       │   │   └── repository/
│       │   │       ├── RestaurantRecommendationImportCheckpointRepository.java [interface RestaurantRecommendationImportCheckpointRepository]
│       │   │       └── RestaurantRecommendationModelRepository.java [interface RestaurantRecommendationModelRepository]
│       │   ├── report/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ReportControllerDocs.java [interface ReportControllerDocs]
│       │   │   │   └── ReportController.java [class ReportController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── ReportCreateRequest.java [record ReportCreateRequest]
│       │   │   │   └── response/
│       │   │   │       ├── ReportCreateResponse.java [record ReportCreateResponse]
│       │   │   │       └── ReportListItem.java [record ReportListItem]
│       │   │   ├── entity/
│       │   │   │   ├── Report.java [class Report]
│       │   │   │   ├── ReportCategory.java [enum ReportCategory]
│       │   │   │   └── ReportStatus.java [enum ReportStatus]
│       │   │   ├── repository/
│       │   │   │   └── ReportRepository.java [interface ReportRepository]
│       │   │   └── service/
│       │   │       └── ReportService.java [class ReportService]
│       │   ├── restaurant/
│       │   │   ├── config/
│       │   │   │   └── GeometryConfig.java [class GeometryConfig]
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── FoodCategoryControllerDocs.java [interface FoodCategoryControllerDocs]
│       │   │   │   │   ├── MenuControllerDocs.java [interface MenuControllerDocs]
│       │   │   │   │   └── RestaurantControllerDocs.java [interface RestaurantControllerDocs]
│       │   │   │   ├── FoodCategoryController.java [class FoodCategoryController]
│       │   │   │   ├── MenuController.java [class MenuController]
│       │   │   │   └── RestaurantController.java [class RestaurantController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── DayOfWeekJsonDeserializer.java [class DayOfWeekJsonDeserializer]
│       │   │   │   │   ├── MenuBulkCreateRequest.java [record MenuBulkCreateRequest]
│       │   │   │   │   ├── MenuCategoryCreateRequest.java [record MenuCategoryCreateRequest]
│       │   │   │   │   ├── MenuCreateRequest.java [record MenuCreateRequest]
│       │   │   │   │   ├── NearbyRestaurantQueryParams.java [record NearbyRestaurantQueryParams]
│       │   │   │   │   ├── RestaurantCreateRequest.java [record RestaurantCreateRequest]
│       │   │   │   │   ├── RestaurantReviewListRequest.java [record RestaurantReviewListRequest]
│       │   │   │   │   ├── RestaurantUpdateRequest.java [record RestaurantUpdateRequest]
│       │   │   │   │   ├── ReviewResponse.java [record ReviewResponse, record AuthorResponse, record ReviewImageResponse]
│       │   │   │   │   └── WeeklyScheduleRequest.java [record WeeklyScheduleRequest]
│       │   │   │   ├── response/
│       │   │   │   │   ├── AiCategoryComparisonResponse.java [record AiCategoryComparisonResponse]
│       │   │   │   │   ├── AiCategorySummaryResponse.java [record AiCategorySummaryResponse]
│       │   │   │   │   ├── AiEvidenceResponse.java [record AiEvidenceResponse]
│       │   │   │   │   ├── BusinessHourWeekItem.java [record BusinessHourWeekItem]
│       │   │   │   │   ├── CursorPageResponse.java [record CursorPageResponse, record Pagination]
│       │   │   │   │   ├── FoodCategoryResponse.java [record FoodCategoryResponse]
│       │   │   │   │   ├── MenuCategoryResponse.java [record MenuCategoryResponse]
│       │   │   │   │   ├── MenuItemResponse.java [record MenuItemResponse]
│       │   │   │   │   ├── RestaurantAiComparisonResponse.java [record RestaurantAiComparisonResponse]
│       │   │   │   │   ├── RestaurantAiDetailsResponse.java [record RestaurantAiDetailsResponse]
│       │   │   │   │   ├── RestaurantAiSentimentResponse.java [record RestaurantAiSentimentResponse]
│       │   │   │   │   ├── RestaurantAiSummaryResponse.java [record RestaurantAiSummaryResponse]
│       │   │   │   │   ├── RestaurantCreateResponse.java [record RestaurantCreateResponse]
│       │   │   │   │   ├── RestaurantDetailResponse.java [record RestaurantDetailResponse]
│       │   │   │   │   ├── RestaurantImageDto.java [record RestaurantImageDto]
│       │   │   │   │   ├── RestaurantListItem.java [record RestaurantListItem]
│       │   │   │   │   ├── RestaurantListResponse.java [record RestaurantListResponse, record RestaurantSummaryResponse, record RestaurantImageResponse]
│       │   │   │   │   ├── RestaurantMenuResponse.java [record RestaurantMenuResponse]
│       │   │   │   │   └── RestaurantUpdateResponse.java [record RestaurantUpdateResponse]
│       │   │   │   ├── FoodCategoryCode.java [enum FoodCategoryCode]
│       │   │   │   ├── GeocodingResult.java [record GeocodingResult]
│       │   │   │   ├── GroupRestaurantSearchCondition.java [record GroupRestaurantSearchCondition]
│       │   │   │   ├── NearbyRestaurantSearchCondition.java [record NearbyRestaurantSearchCondition]
│       │   │   │   ├── RestaurantAiCategoryComparison.java [record RestaurantAiCategoryComparison]
│       │   │   │   ├── RestaurantAiCategorySummary.java [record RestaurantAiCategorySummary]
│       │   │   │   ├── RestaurantAiComparison.java [record RestaurantAiComparison]
│       │   │   │   ├── RestaurantAiDetails.java [record RestaurantAiDetails]
│       │   │   │   ├── RestaurantAiEvidence.java [record RestaurantAiEvidence]
│       │   │   │   ├── RestaurantAiSentiment.java [record RestaurantAiSentiment]
│       │   │   │   ├── RestaurantAiSummary.java [record RestaurantAiSummary]
│       │   │   │   ├── RestaurantCursor.java [record RestaurantCursor]
│       │   │   │   ├── RestaurantDistanceQueryDto.java [record RestaurantDistanceQueryDto]
│       │   │   │   └── RestaurantSearchCondition.java [interface RestaurantSearchCondition]
│       │   │   ├── entity/
│       │   │   │   ├── FoodCategory.java [class FoodCategory]
│       │   │   │   ├── Menu.java [class Menu]
│       │   │   │   ├── MenuCategory.java [class MenuCategory]
│       │   │   │   ├── Restaurant.java [class Restaurant]
│       │   │   │   ├── RestaurantAddress.java [class RestaurantAddress]
│       │   │   │   ├── RestaurantComparison.java [class RestaurantComparison]
│       │   │   │   ├── RestaurantFoodCategory.java [class RestaurantFoodCategory]
│       │   │   │   ├── RestaurantReviewSentiment.java [class RestaurantReviewSentiment]
│       │   │   │   ├── RestaurantReviewSummary.java [class RestaurantReviewSummary]
│       │   │   │   ├── RestaurantScheduleOverride.java [class RestaurantScheduleOverride]
│       │   │   │   └── RestaurantWeeklySchedule.java [class RestaurantWeeklySchedule]
│       │   │   ├── event/
│       │   │   │   ├── RestaurantCreatedEvent.java [record RestaurantCreatedEvent]
│       │   │   │   └── RestaurantEventPublisher.java [class RestaurantEventPublisher]
│       │   │   ├── geocoding/
│       │   │   │   ├── NaverGeocodingClient.java [class NaverGeocodingClient, record NaverGeocodeResponse, record Address, record AddressElement]
│       │   │   │   ├── NaverGeocodingErrorCode.java [enum NaverGeocodingErrorCode]
│       │   │   │   ├── NaverMapsClientConfig.java [class NaverMapsClientConfig]
│       │   │   │   ├── NaverMapsConfig.java [class NaverMapsConfig]
│       │   │   │   └── NaverMapsProperties.java [class NaverMapsProperties]
│       │   │   ├── policy/
│       │   │   │   └── RestaurantSearchPolicy.java [class RestaurantSearchPolicy]
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── RestaurantQueryRepositoryImpl.java [class RestaurantQueryRepositoryImpl]
│       │   │   │   ├── projection/
│       │   │   │   │   ├── MainRestaurantDistanceProjection.java [interface MainRestaurantDistanceProjection]
│       │   │   │   │   └── RestaurantCategoryProjection.java [interface RestaurantCategoryProjection]
│       │   │   │   ├── FoodCategoryRepository.java [interface FoodCategoryRepository]
│       │   │   │   ├── MenuCategoryRepository.java [interface MenuCategoryRepository]
│       │   │   │   ├── MenuRepository.java [interface MenuRepository]
│       │   │   │   ├── RestaurantAddressRepository.java [interface RestaurantAddressRepository]
│       │   │   │   ├── RestaurantComparisonRepository.java [interface RestaurantComparisonRepository]
│       │   │   │   ├── RestaurantFoodCategoryRepository.java [interface RestaurantFoodCategoryRepository]
│       │   │   │   ├── RestaurantQueryRepository.java [interface RestaurantQueryRepository]
│       │   │   │   ├── RestaurantRepository.java [interface RestaurantRepository]
│       │   │   │   ├── RestaurantReviewSentimentRepository.java [interface RestaurantReviewSentimentRepository]
│       │   │   │   ├── RestaurantReviewSummaryRepository.java [interface RestaurantReviewSummaryRepository]
│       │   │   │   ├── RestaurantScheduleOverrideRepository.java [interface RestaurantScheduleOverrideRepository]
│       │   │   │   └── RestaurantWeeklyScheduleRepository.java [interface RestaurantWeeklyScheduleRepository]
│       │   │   ├── service/
│       │   │   │   ├── analysis/
│       │   │   │   │   ├── AnalysisLock.java [interface AnalysisLock]
│       │   │   │   │   ├── ComparisonAnalysisTriggerPolicy.java [class ComparisonAnalysisTriggerPolicy]
│       │   │   │   │   ├── InMemoryAnalysisLock.java [class InMemoryAnalysisLock]
│       │   │   │   │   ├── RatioConverter.java [class RatioConverter]
│       │   │   │   │   ├── RestaurantAnalysisFacade.java [class RestaurantAnalysisFacade]
│       │   │   │   │   ├── RestaurantReviewAnalysisPolicyProperties.java [class RestaurantReviewAnalysisPolicyProperties]
│       │   │   │   │   ├── RestaurantReviewAnalysisService.java [class RestaurantReviewAnalysisService]
│       │   │   │   │   ├── RestaurantReviewAnalysisSnapshotService.java [class RestaurantReviewAnalysisSnapshotService]
│       │   │   │   │   ├── RestaurantReviewAnalysisStateService.java [class RestaurantReviewAnalysisStateService]
│       │   │   │   │   ├── ReviewCreatedAiAnalysisEventListener.java [class ReviewCreatedAiAnalysisEventListener]
│       │   │   │   │   └── SummarySentimentAnalysisTriggerPolicy.java [class SummarySentimentAnalysisTriggerPolicy]
│       │   │   │   ├── CursorQueryResult.java [record CursorQueryResult]
│       │   │   │   ├── FoodCategoryService.java [class FoodCategoryService]
│       │   │   │   ├── MenuService.java [class MenuService]
│       │   │   │   ├── RestaurantAiSummaryJsonSupport.java [class RestaurantAiSummaryJsonSupport]
│       │   │   │   ├── RestaurantAiSummaryService.java [class RestaurantAiSummaryService]
│       │   │   │   ├── RestaurantDetailAssembler.java [class RestaurantDetailAssembler]
│       │   │   │   ├── RestaurantImageService.java [class RestaurantImageService, record RestaurantPrimaryImage]
│       │   │   │   ├── RestaurantReadService.java [class RestaurantReadService, record RestaurantReadResult]
│       │   │   │   ├── RestaurantScheduleService.java [class RestaurantScheduleService]
│       │   │   │   ├── RestaurantService.java [class RestaurantService]
│       │   │   │   └── ReviewListResult.java [record ReviewListResult]
│       │   │   ├── support/
│       │   │   │   └── GeoUtils.java [class GeoUtils]
│       │   │   ├── type/
│       │   │   │   ├── AiReviewCategory.java [enum AiReviewCategory]
│       │   │   │   ├── AnalysisStatus.java [enum AnalysisStatus]
│       │   │   │   ├── DayOfWeekCode.java [enum DayOfWeekCode]
│       │   │   │   └── ScheduleSource.java [enum ScheduleSource]
│       │   │   └── validator/
│       │   │       ├── GroupRestaurantSearchConditionValidator.java [class GroupRestaurantSearchConditionValidator]
│       │   │       └── RestaurantFoodCategoryValidator.java [class RestaurantFoodCategoryValidator]
│       │   ├── review/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ReviewControllerDocs.java [interface ReviewControllerDocs]
│       │   │   │   └── ReviewController.java [class ReviewController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── ReviewCreateRequest.java [record ReviewCreateRequest]
│       │   │   │   ├── response/
│       │   │   │   │   ├── ReviewCreateResponse.java [record ReviewCreateResponse]
│       │   │   │   │   ├── ReviewDetailResponse.java [record ReviewDetailResponse, record RestaurantResponse, record AuthorResponse, record ReviewImageResponse]
│       │   │   │   │   └── ReviewKeywordItemResponse.java [record ReviewKeywordItemResponse]
│       │   │   │   ├── RestaurantReviewSearchCondition.java [record RestaurantReviewSearchCondition]
│       │   │   │   ├── ReviewCursor.java [record ReviewCursor]
│       │   │   │   ├── ReviewDetailQueryDto.java [record ReviewDetailQueryDto]
│       │   │   │   ├── ReviewMemberQueryDto.java [record ReviewMemberQueryDto]
│       │   │   │   ├── ReviewQueryDto.java [record ReviewQueryDto]
│       │   │   │   └── ReviewSummaryQueryDto.java [record ReviewSummaryQueryDto, record ReviewImageQueryDto]
│       │   │   ├── entity/
│       │   │   │   ├── Keyword.java [class Keyword]
│       │   │   │   ├── KeywordType.java [enum KeywordType]
│       │   │   │   ├── Review.java [class Review]
│       │   │   │   └── ReviewKeyword.java [class ReviewKeyword]
│       │   │   ├── event/
│       │   │   │   ├── ReviewCreatedEvent.java [record ReviewCreatedEvent]
│       │   │   │   └── ReviewEventPublisher.java [class ReviewEventPublisher]
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── ReviewQueryRepositoryImpl.java [class ReviewQueryRepositoryImpl]
│       │   │   │   ├── projection/
│       │   │   │   │   └── ReviewKeywordProjection.java [interface ReviewKeywordProjection]
│       │   │   │   ├── KeywordRepository.java [interface KeywordRepository]
│       │   │   │   ├── ReviewKeywordRepository.java [interface ReviewKeywordRepository]
│       │   │   │   ├── ReviewQueryRepository.java [interface ReviewQueryRepository]
│       │   │   │   └── ReviewRepository.java [interface ReviewRepository]
│       │   │   └── service/
│       │   │       └── ReviewService.java [class ReviewService]
│       │   ├── search/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── RecentSearchControllerDocs.java [interface RecentSearchControllerDocs]
│       │   │   │   │   └── SearchControllerDocs.java [interface SearchControllerDocs]
│       │   │   │   ├── RecentSearchController.java [class RecentSearchController]
│       │   │   │   └── SearchController.java [class SearchController]
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── SearchRequest.java [record SearchRequest]
│       │   │   │   ├── response/
│       │   │   │   │   ├── RecentSearchItem.java [record RecentSearchItem]
│       │   │   │   │   ├── SearchGroupSummary.java [record SearchGroupSummary]
│       │   │   │   │   ├── SearchResponse.java [record SearchResponse]
│       │   │   │   │   └── SearchRestaurantItem.java [record SearchRestaurantItem]
│       │   │   │   ├── SearchCursor.java [record SearchCursor]
│       │   │   │   └── SearchRestaurantCursorRow.java [record SearchRestaurantCursorRow]
│       │   │   ├── entity/
│       │   │   │   └── MemberSearchHistory.java [class MemberSearchHistory]
│       │   │   ├── event/
│       │   │   │   ├── SearchCompletedEvent.java [record SearchCompletedEvent]
│       │   │   │   ├── SearchEventPublisher.java [class SearchEventPublisher]
│       │   │   │   └── SearchHistoryEventListener.java [class SearchHistoryEventListener]
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   ├── MemberSearchHistoryQueryRepositoryImpl.java [class MemberSearchHistoryQueryRepositoryImpl]
│       │   │   │   │   └── SearchQueryRepositoryImpl.java [class SearchQueryRepositoryImpl]
│       │   │   │   ├── MemberSearchHistoryQueryRepository.java [interface MemberSearchHistoryQueryRepository]
│       │   │   │   ├── MemberSearchHistoryRepository.java [interface MemberSearchHistoryRepository]
│       │   │   │   ├── SearchQueryProperties.java [class SearchQueryProperties]
│       │   │   │   ├── SearchQueryRepository.java [interface SearchQueryRepository]
│       │   │   │   └── SearchQueryStrategy.java [enum SearchQueryStrategy]
│       │   │   └── service/
│       │   │       ├── SearchDataService.java [class SearchDataService, record GroupData, record RestaurantPageData]
│       │   │       └── SearchService.java [class SearchService]
│       │   ├── subgroup/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── SubgroupControllerDocs.java [interface SubgroupControllerDocs]
│       │   │   │   └── SubgroupController.java [class SubgroupController]
│       │   │   ├── dto/
│       │   │   │   ├── SubgroupChatRoomResponse.java [record SubgroupChatRoomResponse]
│       │   │   │   ├── SubgroupCreateRequest.java [class SubgroupCreateRequest]
│       │   │   │   ├── SubgroupCreateResponse.java [record SubgroupCreateResponse, record SubgroupCreateData]
│       │   │   │   ├── SubgroupDetailResponse.java [record SubgroupDetailResponse, record SubgroupDetail]
│       │   │   │   ├── SubgroupJoinRequest.java [class SubgroupJoinRequest]
│       │   │   │   ├── SubgroupJoinResponse.java [record SubgroupJoinResponse, record JoinData]
│       │   │   │   ├── SubgroupListItem.java [class SubgroupListItem]
│       │   │   │   ├── SubgroupListResponse.java [record SubgroupListResponse, record PageInfo]
│       │   │   │   ├── SubgroupMemberCountCursor.java [record SubgroupMemberCountCursor]
│       │   │   │   ├── SubgroupMemberListItem.java [record SubgroupMemberListItem]
│       │   │   │   ├── SubgroupNameCursor.java [record SubgroupNameCursor]
│       │   │   │   └── SubgroupUpdateRequest.java [class SubgroupUpdateRequest]
│       │   │   ├── entity/
│       │   │   │   ├── Subgroup.java [class Subgroup]
│       │   │   │   └── SubgroupMember.java [class SubgroupMember]
│       │   │   ├── event/
│       │   │   │   ├── SubgroupEventPublisher.java [class SubgroupEventPublisher]
│       │   │   │   └── SubgroupMemberJoinedEvent.java [record SubgroupMemberJoinedEvent]
│       │   │   ├── repository/
│       │   │   │   ├── SubgroupMemberRepository.java [interface SubgroupMemberRepository]
│       │   │   │   └── SubgroupRepository.java [interface SubgroupRepository]
│       │   │   ├── service/
│       │   │   │   ├── SubgroupCommandService.java [class SubgroupCommandService]
│       │   │   │   ├── SubgroupFacade.java [class SubgroupFacade]
│       │   │   │   ├── SubgroupQueryService.java [class SubgroupQueryService]
│       │   │   │   └── SubgroupService.java [class SubgroupService]
│       │   │   └── type/
│       │   │       ├── SubgroupJoinType.java [enum SubgroupJoinType]
│       │   │       └── SubgroupStatus.java [enum SubgroupStatus]
│       │   └── test/
│       │       ├── controller/
│       │       │   ├── docs/
│       │       │   │   ├── TestAuthControllerDocs.java [interface TestAuthControllerDocs]
│       │       │   │   └── WebhookTestControllerDocs.java [interface WebhookTestControllerDocs]
│       │       │   ├── TestAuthController.java [class TestAuthController]
│       │       │   └── WebhookTestController.java [class WebhookTestController]
│       │       └── dto/
│       │           └── DevMemberResponse.java [record DevMemberResponse]
│       ├── global/
│       │   ├── aop/
│       │   │   ├── AiAnalysisPerformanceAspect.java [class AiAnalysisPerformanceAspect]
│       │   │   ├── ApiLoggingAspect.java [class ApiLoggingAspect]
│       │   │   ├── ApiMetricsAspect.java [class ApiMetricsAspect]
│       │   │   ├── AsyncPipelineMetricsAspect.java [class AsyncPipelineMetricsAspect]
│       │   │   ├── ExceptionLoggingAspect.java [class ExceptionLoggingAspect]
│       │   │   ├── MessageQueueMetricsAspect.java [class MessageQueueMetricsAspect]
│       │   │   ├── ObservedAsyncPipeline.java [@interface ObservedAsyncPipeline]
│       │   │   ├── ObservedExecutor.java [@interface ObservedExecutor]
│       │   │   ├── ObservedMqDlq.java [@interface ObservedMqDlq]
│       │   │   ├── ObservedMqProcess.java [@interface ObservedMqProcess]
│       │   │   ├── ObservedOutbox.java [@interface ObservedOutbox]
│       │   │   ├── ServicePerformanceAspect.java [class ServicePerformanceAspect]
│       │   │   ├── TransactionalQueryLoggingAspect.java [class TransactionalQueryLoggingAspect]
│       │   │   ├── TransactionMetricsAspect.java [class TransactionMetricsAspect]
│       │   │   ├── TransactionTracingAspect.java [class TransactionTracingAspect]
│       │   │   └── WebhookExceptionAspect.java [class WebhookExceptionAspect]
│       │   ├── config/
│       │   │   ├── AiAsyncConfig.java [class AiAsyncConfig]
│       │   │   ├── AsyncConfig.java [class AsyncConfig]
│       │   │   ├── DatabaseConfig.java [class DatabaseConfig]
│       │   │   ├── DomainProperties.java [class DomainProperties]
│       │   │   ├── EnvPresenceLogger.java [class EnvPresenceLogger]
│       │   │   ├── JpaAuditingConfig.java [class JpaAuditingConfig]
│       │   │   ├── LocalCacheConfig.java [class LocalCacheConfig]
│       │   │   ├── LocalCacheProperties.java [class LocalCacheProperties, class Caffeine, class CacheTtl]
│       │   │   ├── LocalCachingConfigurer.java [class LocalCachingConfigurer]
│       │   │   ├── QueryDslConfig.java [class QueryDslConfig]
│       │   │   ├── RedisConfig.java [class RedisConfig]
│       │   │   ├── RedisProperties.java [class RedisProperties]
│       │   │   ├── SchedulingConfig.java [class SchedulingConfig]
│       │   │   ├── SpatialFunctionContributor.java [class SpatialFunctionContributor]
│       │   │   └── WebMvcConfig.java [class WebMvcConfig]
│       │   ├── diagnostics/
│       │   │   └── ApplicationLifecycleDiagnosticsLogger.java [class ApplicationLifecycleDiagnosticsLogger]
│       │   ├── dto/
│       │   │   ├── api/
│       │   │   │   ├── ErrorResponse.java [class ErrorResponse]
│       │   │   │   ├── FieldErrorResponse.java [class FieldErrorResponse]
│       │   │   │   └── SuccessResponse.java [class SuccessResponse]
│       │   │   └── pagination/
│       │   │       ├── CursorPageResponse.java [record CursorPageResponse]
│       │   │       ├── CursorPagination.java [record CursorPagination]
│       │   │       ├── OffsetPageResponse.java [record OffsetPageResponse]
│       │   │       └── OffsetPagination.java [record OffsetPagination]
│       │   ├── exception/
│       │   │   ├── business/
│       │   │   │   └── BusinessException.java [class BusinessException]
│       │   │   ├── code/
│       │   │   │   ├── AnalyticsErrorCode.java [enum AnalyticsErrorCode]
│       │   │   │   ├── AuthErrorCode.java [enum AuthErrorCode]
│       │   │   │   ├── ChatErrorCode.java [enum ChatErrorCode]
│       │   │   │   ├── CommonErrorCode.java [enum CommonErrorCode]
│       │   │   │   ├── FavoriteErrorCode.java [enum FavoriteErrorCode]
│       │   │   │   ├── FileErrorCode.java [enum FileErrorCode]
│       │   │   │   ├── GroupErrorCode.java [enum GroupErrorCode]
│       │   │   │   ├── MemberErrorCode.java [enum MemberErrorCode]
│       │   │   │   ├── NotificationErrorCode.java [enum NotificationErrorCode]
│       │   │   │   ├── PromotionErrorCode.java [enum PromotionErrorCode]
│       │   │   │   ├── RecommendationErrorCode.java [enum RecommendationErrorCode]
│       │   │   │   ├── ReportErrorCode.java [enum ReportErrorCode]
│       │   │   │   ├── RestaurantErrorCode.java [enum RestaurantErrorCode]
│       │   │   │   ├── ReviewErrorCode.java [enum ReviewErrorCode]
│       │   │   │   ├── SearchErrorCode.java [enum SearchErrorCode]
│       │   │   │   └── SubgroupErrorCode.java [enum SubgroupErrorCode]
│       │   │   ├── external/
│       │   │   │   └── ExternalServiceException.java [class ExternalServiceException]
│       │   │   ├── handler/
│       │   │   │   └── GlobalExceptionHandler.java [class GlobalExceptionHandler]
│       │   │   ├── ErrorCode.java [interface ErrorCode]
│       │   │   └── README.md [non-java-file]
│       │   ├── filter/
│       │   │   └── TraceIdFilter.java [class TraceIdFilter]
│       │   ├── health/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── HealthCheckApiDocs.java [interface HealthCheckApiDocs]
│       │   │   │   └── HealthCheckController.java [class HealthCheckController]
│       │   │   └── dto/
│       │   │       └── response/
│       │   │           ├── HealthCheckResponse.java [record HealthCheckResponse]
│       │   │           └── HealthComponentStatus.java [record HealthComponentStatus]
│       │   ├── metrics/
│       │   │   ├── LocalCacheMetricsBinder.java [class LocalCacheMetricsBinder, record CacheMetadata, record CacheMetricsProbe]
│       │   │   ├── MetricLabelPolicy.java [class MetricLabelPolicy]
│       │   │   ├── ThreadPoolExecutorMetricsSupport.java [class ThreadPoolExecutorMetricsSupport]
│       │   │   └── ThreadPoolMetricsBeanPostProcessor.java [class ThreadPoolMetricsBeanPostProcessor]
│       │   ├── ratelimit/
│       │   │   ├── ClientIpResolver.java [class ClientIpResolver]
│       │   │   ├── RateLimitConfig.java [class RateLimitConfig]
│       │   │   ├── RateLimitKeyFactory.java [class RateLimitKeyFactory]
│       │   │   ├── RateLimitPolicy.java [class RateLimitPolicy, class FixedWindow]
│       │   │   ├── RateLimitReason.java [enum RateLimitReason]
│       │   │   ├── RateLimitRequest.java [record RateLimitRequest]
│       │   │   ├── RateLimitResult.java [record RateLimitResult]
│       │   │   └── RedisRateLimiter.java [class RedisRateLimiter]
│       │   ├── security/
│       │   │   ├── common/
│       │   │   │   ├── constants/
│       │   │   │   │   ├── ApiEndpoints.java [class ApiEndpoints]
│       │   │   │   │   ├── ApiEndpointSecurityPolicy.java [class ApiEndpointSecurityPolicy, record EndpointPermission]
│       │   │   │   │   └── SecurityConstants.java [class SecurityConstants]
│       │   │   │   ├── logout/
│       │   │   │   │   └── LogoutAction.java [interface LogoutAction]
│       │   │   │   └── util/
│       │   │   │       ├── NicknameGenerator.java [class NicknameGenerator]
│       │   │   │       ├── RedirectUriValidator.java [class RedirectUriValidator]
│       │   │   │       └── SecurityResponseSender.java [class SecurityResponseSender]
│       │   │   ├── config/
│       │   │   │   ├── properties/
│       │   │   │   │   ├── CorsProperties.java [class CorsProperties]
│       │   │   │   │   └── SecurityCookieProperties.java [class SecurityCookieProperties]
│       │   │   │   ├── CorsConfig.java [class CorsConfig]
│       │   │   │   ├── PasswordEncoderConfig.java [class PasswordEncoderConfig]
│       │   │   │   └── SecurityConfig.java [class SecurityConfig]
│       │   │   ├── exception/
│       │   │   │   ├── filter/
│       │   │   │   │   └── FilterChainExceptionFilter.java [class FilterChainExceptionFilter]
│       │   │   │   ├── handler/
│       │   │   │   │   ├── CustomAccessDeniedHandler.java [class CustomAccessDeniedHandler]
│       │   │   │   │   └── CustomAuthenticationEntryPoint.java [class CustomAuthenticationEntryPoint]
│       │   │   │   ├── model/
│       │   │   │   │   ├── CustomAccessDeniedException.java [class CustomAccessDeniedException]
│       │   │   │   │   └── CustomAuthenticationException.java [class CustomAuthenticationException]
│       │   │   │   └── notifier/
│       │   │   │       └── SecurityErrorNotifier.java [class SecurityErrorNotifier]
│       │   │   ├── jwt/
│       │   │   │   ├── annotation/
│       │   │   │   │   ├── CurrentUser.java [@interface CurrentUser]
│       │   │   │   │   └── RefreshToken.java [@interface RefreshToken]
│       │   │   │   ├── common/
│       │   │   │   │   ├── JwtCookieConstants.java [class JwtCookieConstants]
│       │   │   │   │   ├── JwtTokenConstants.java [class JwtTokenConstants]
│       │   │   │   │   └── RefreshTokenHasher.java [class RefreshTokenHasher]
│       │   │   │   ├── config/
│       │   │   │   │   ├── JwtSecurityConfig.java [class JwtSecurityConfig]
│       │   │   │   │   └── WebResolverConfig.java [class WebResolverConfig]
│       │   │   │   ├── filter/
│       │   │   │   │   └── JwtAuthenticationFilter.java [class JwtAuthenticationFilter]
│       │   │   │   ├── logout/
│       │   │   │   │   └── JwtRefreshTokenLogoutAction.java [class JwtRefreshTokenLogoutAction]
│       │   │   │   ├── properties/
│       │   │   │   │   └── JwtProperties.java [class JwtProperties]
│       │   │   │   ├── provider/
│       │   │   │   │   ├── JwtCookieProvider.java [class JwtCookieProvider]
│       │   │   │   │   └── JwtTokenProvider.java [class JwtTokenProvider]
│       │   │   │   ├── repository/
│       │   │   │   │   └── RefreshTokenStore.java [interface RefreshTokenStore]
│       │   │   │   └── resolver/
│       │   │   │       ├── CurrentUserArgumentResolver.java [class CurrentUserArgumentResolver]
│       │   │   │       └── RefreshTokenArgumentResolver.java [class RefreshTokenArgumentResolver]
│       │   │   ├── logout/
│       │   │   │   ├── filter/
│       │   │   │   │   └── CustomLogoutFilter.java [class CustomLogoutFilter]
│       │   │   │   └── handler/
│       │   │   │       └── LogoutHandler.java [class LogoutHandler]
│       │   │   ├── oauth/
│       │   │   │   ├── common/
│       │   │   │   │   └── OAuth2CookieConstants.java [class OAuth2CookieConstants]
│       │   │   │   ├── config/
│       │   │   │   │   └── OAuth2SecurityConfig.java [class OAuth2SecurityConfig]
│       │   │   │   ├── cookie/
│       │   │   │   │   └── OAuth2CookieProvider.java [class OAuth2CookieProvider]
│       │   │   │   ├── dto/
│       │   │   │   │   └── CustomOAuthUserDetails.java [class CustomOAuthUserDetails]
│       │   │   │   ├── handler/
│       │   │   │   │   ├── OAuthLoginFailureHandler.java [class OAuthLoginFailureHandler]
│       │   │   │   │   └── OAuthLoginSuccessHandler.java [class OAuthLoginSuccessHandler]
│       │   │   │   ├── provider/
│       │   │   │   │   ├── GithubUserInfo.java [class GithubUserInfo]
│       │   │   │   │   ├── GoogleUserInfo.java [class GoogleUserInfo]
│       │   │   │   │   ├── KakaoUserInfo.java [class KakaoUserInfo]
│       │   │   │   │   ├── OAuthUserInfo.java [interface OAuthUserInfo]
│       │   │   │   │   └── OAuthUserInfoFactory.java [class OAuthUserInfoFactory]
│       │   │   │   ├── repository/
│       │   │   │   │   └── HttpCookieOAuth2AuthorizationRequestRepository.java [class HttpCookieOAuth2AuthorizationRequestRepository]
│       │   │   │   └── service/
│       │   │   │       └── OAuthLoginService.java [class OAuthLoginService]
│       │   │   └── user/
│       │   │       ├── dto/
│       │   │       │   ├── CustomUserDetails.java [class CustomUserDetails]
│       │   │       │   └── UserAccount.java [record UserAccount]
│       │   │       └── repository/
│       │   │           ├── impl/
│       │   │           │   └── UserPersistenceAdapter.java [class UserPersistenceAdapter]
│       │   │           └── UserRepositoryPort.java [interface UserRepositoryPort]
│       │   ├── swagger/
│       │   │   ├── annotation/
│       │   │   │   ├── CustomErrorResponseDescription.java [@interface CustomErrorResponseDescription]
│       │   │   │   └── SwaggerTagOrder.java [@interface SwaggerTagOrder]
│       │   │   ├── config/
│       │   │   │   └── SwaggerConfig.java [class SwaggerConfig]
│       │   │   └── error/
│       │   │       └── code/
│       │   │           ├── auth/
│       │   │           │   └── AuthSwaggerErrorResponseDescription.java [enum AuthSwaggerErrorResponseDescription]
│       │   │           ├── file/
│       │   │           │   └── FileSwaggerErrorResponseDescription.java [enum FileSwaggerErrorResponseDescription]
│       │   │           ├── group/
│       │   │           │   └── GroupSwaggerErrorResponseDescription.java [enum GroupSwaggerErrorResponseDescription]
│       │   │           ├── member/
│       │   │           │   └── MemberSwaggerErrorResponseDescription.java [enum MemberSwaggerErrorResponseDescription]
│       │   │           ├── notification/
│       │   │           │   └── NotificationSwaggerErrorResponseDescription.java [enum NotificationSwaggerErrorResponseDescription]
│       │   │           ├── restaurant/
│       │   │           │   └── RestaurantSwaggerErrorResponseDescription.java [enum RestaurantSwaggerErrorResponseDescription]
│       │   │           ├── subgroup/
│       │   │           │   └── SubgroupSwaggerErrorResponseDescription.java [enum SubgroupSwaggerErrorResponseDescription]
│       │   │           └── SwaggerErrorResponseDescription.java [interface SwaggerErrorResponseDescription]
│       │   ├── utils/
│       │   │   ├── CursorCodec.java [class CursorCodec]
│       │   │   ├── CursorPageBuilder.java [class CursorPageBuilder, record Page]
│       │   │   ├── JsonNodePatchUtils.java [class JsonNodePatchUtils]
│       │   │   ├── PaginationParamUtils.java [class PaginationParamUtils]
│       │   │   └── SerializationUtil.java [class SerializationUtil]
│       │   └── validation/
│       │       ├── KeywordSecurityPolicy.java [class KeywordSecurityPolicy]
│       │       ├── SafeKeyword.java [@interface SafeKeyword]
│       │       ├── SafeKeywordValidator.java [class SafeKeywordValidator]
│       │       └── ValidationPatterns.java [class ValidationPatterns]
│       ├── infra/
│       │   ├── ai/
│       │   │   ├── dto/
│       │   │   │   ├── AiComparisonBatchRequest.java [record AiComparisonBatchRequest, record RestaurantIdItem]
│       │   │   │   ├── AiComparisonBatchResponse.java [record AiComparisonBatchResponse]
│       │   │   │   ├── AiComparisonRequest.java [record AiComparisonRequest]
│       │   │   │   ├── AiDebugInfo.java [record AiDebugInfo]
│       │   │   │   ├── AiErrorResponse.java [record AiErrorResponse]
│       │   │   │   ├── AiReviewModel.java [record AiReviewModel]
│       │   │   │   ├── AiSentimentAnalysisDisplayResponse.java [record AiSentimentAnalysisDisplayResponse]
│       │   │   │   ├── AiSentimentAnalysisResponse.java [record AiSentimentAnalysisResponse]
│       │   │   │   ├── AiSentimentBatchRequest.java [record AiSentimentBatchRequest, record RestaurantSentimentRequest]
│       │   │   │   ├── AiSentimentBatchResponse.java [record AiSentimentBatchResponse]
│       │   │   │   ├── AiSentimentRequest.java [record AiSentimentRequest, record ReviewContent]
│       │   │   │   ├── AiStrengthsRequest.java [record AiStrengthsRequest]
│       │   │   │   ├── AiStrengthsResponse.java [record AiStrengthsResponse, record StrengthItem]
│       │   │   │   ├── AiSummaryBatchRequest.java [record AiSummaryBatchRequest, record AiSummaryBatchItem]
│       │   │   │   ├── AiSummaryBatchResponse.java [record AiSummaryBatchResponse]
│       │   │   │   ├── AiSummaryDisplayResponse.java [record AiSummaryDisplayResponse, record CategorySummary, record Evidence]
│       │   │   │   ├── AiSummaryRequest.java [record AiSummaryRequest]
│       │   │   │   ├── AiSummaryResponse.java [record AiSummaryResponse]
│       │   │   │   ├── AiVectorDeleteBatchRequest.java [record AiVectorDeleteBatchRequest]
│       │   │   │   ├── AiVectorDeleteBatchResponse.java [record AiVectorDeleteBatchResponse, record DeleteResult]
│       │   │   │   ├── AiVectorDeleteRequest.java [record AiVectorDeleteRequest]
│       │   │   │   ├── AiVectorDeleteResponse.java [record AiVectorDeleteResponse]
│       │   │   │   ├── AiVectorSearchRequest.java [record AiVectorSearchRequest]
│       │   │   │   ├── AiVectorSearchResponse.java [record AiVectorSearchResponse, record SearchResult]
│       │   │   │   ├── AiVectorUploadRequest.java [record AiVectorUploadRequest, record ReviewPayload, record RestaurantPayload]
│       │   │   │   ├── AiVectorUploadResponse.java [record AiVectorUploadResponse]
│       │   │   │   ├── AiVectorUpsertRequest.java [record AiVectorUpsertRequest]
│       │   │   │   └── AiVectorUpsertResponse.java [record AiVectorUpsertResponse, record UpsertResult]
│       │   │   ├── exception/
│       │   │   │   ├── AiBusinessException.java [class AiBusinessException]
│       │   │   │   ├── AiErrorCode.java [enum AiErrorCode]
│       │   │   │   └── AiServerException.java [class AiServerException]
│       │   │   ├── AiClient.java [class AiClient]
│       │   │   ├── AiClientConfig.java [class AiClientConfig]
│       │   │   └── AiClientProperties.java [class AiClientProperties]
│       │   ├── analytics/
│       │   │   ├── posthog/
│       │   │   │   ├── PosthogCaptureRequest.java [record PosthogCaptureRequest]
│       │   │   │   ├── PosthogClient.java [class PosthogClient]
│       │   │   │   ├── PosthogConfig.java [class PosthogConfig]
│       │   │   │   ├── PosthogProperties.java [class PosthogProperties]
│       │   │   │   ├── PosthogSink.java [class PosthogSink]
│       │   │   │   └── UserActivityDispatchOutboxEnqueueHook.java [class UserActivityDispatchOutboxEnqueueHook]
│       │   │   └── UserActivityDispatchScheduler.java [class UserActivityDispatchScheduler]
│       │   ├── email/
│       │   │   ├── log/
│       │   │   │   └── LoggingEmailSender.java [class LoggingEmailSender]
│       │   │   ├── ses/
│       │   │   │   ├── SesEmailConfig.java [class SesEmailConfig]
│       │   │   │   └── SesEmailSender.java [class SesEmailSender]
│       │   │   ├── EmailNotificationProperties.java [class EmailNotificationProperties, class Ses]
│       │   │   └── EmailSender.java [interface EmailSender]
│       │   ├── firebase/
│       │   │   ├── FirebaseConfig.java [class FirebaseConfig]
│       │   │   └── FirebaseProperties.java [class FirebaseProperties]
│       │   ├── flyway/
│       │   │   └── FlywayConfig.java [class FlywayConfig]
│       │   ├── geocode/
│       │   │   ├── dto/
│       │   │   │   └── NominatimReverseResponse.java [record NominatimReverseResponse, record NominatimAddress]
│       │   │   └── NominatimClient.java [class NominatimClient]
│       │   ├── messagequeue/
│       │   │   ├── docs/
│       │   │   │   └── UserActivityOutboxAdminControllerDocs.java [interface UserActivityOutboxAdminControllerDocs]
│       │   │   ├── exception/
│       │   │   │   ├── MessageQueueConsumeException.java [class MessageQueueConsumeException]
│       │   │   │   ├── MessageQueueNonRetryableException.java [class MessageQueueNonRetryableException]
│       │   │   │   ├── MessageQueueOperationException.java [class MessageQueueOperationException]
│       │   │   │   └── MessageQueuePublishException.java [class MessageQueuePublishException]
│       │   │   ├── serialization/
│       │   │   │   ├── JsonQueueMessageSerializer.java [class JsonQueueMessageSerializer]
│       │   │   │   ├── QueueMessageEnvelope.java [record QueueMessageEnvelope]
│       │   │   │   └── QueueMessageSerializer.java [interface QueueMessageSerializer]
│       │   │   ├── trace/
│       │   │   │   ├── docs/
│       │   │   │   │   └── MessageQueueTraceAdminControllerDocs.java [interface MessageQueueTraceAdminControllerDocs]
│       │   │   │   ├── MessageQueueTraceAdminController.java [class MessageQueueTraceAdminController]
│       │   │   │   ├── MessageQueueTraceLog.java [class MessageQueueTraceLog]
│       │   │   │   ├── MessageQueueTraceLogRepository.java [interface MessageQueueTraceLogRepository]
│       │   │   │   ├── MessageQueueTraceLogResponse.java [record MessageQueueTraceLogResponse]
│       │   │   │   ├── MessageQueueTraceService.java [class MessageQueueTraceService]
│       │   │   │   └── MessageQueueTraceStage.java [enum MessageQueueTraceStage]
│       │   │   ├── DefaultMessageBrokerReceiver.java [class DefaultMessageBrokerReceiver]
│       │   │   ├── DefaultMessageBrokerSender.java [class DefaultMessageBrokerSender]
│       │   │   ├── DefaultQueueEventPublisher.java [class DefaultQueueEventPublisher]
│       │   │   ├── DefaultQueueEventSubscriber.java [class DefaultQueueEventSubscriber]
│       │   │   ├── DefaultTopicNamingPolicy.java [class DefaultTopicNamingPolicy]
│       │   │   ├── GroupMemberJoinedMessagePayload.java [record GroupMemberJoinedMessagePayload]
│       │   │   ├── GroupMemberJoinedMessageQueuePublisher.java [class GroupMemberJoinedMessageQueuePublisher]
│       │   │   ├── KafkaMessageQueueConfig.java [class KafkaMessageQueueConfig]
│       │   │   ├── KafkaMessageQueueProperties.java [class KafkaMessageQueueProperties, class ProducerProperties, class ConsumerProperties, class RetryProperties, class NotificationProperties, class UserActivityS3IngestProperties]
│       │   │   ├── KafkaPublishSupport.java [class KafkaPublishSupport]
│       │   │   ├── MessageBrokerReceiver.java [interface MessageBrokerReceiver]
│       │   │   ├── MessageBrokerSender.java [interface MessageBrokerSender]
│       │   │   ├── MessageQueueConfig.java [class MessageQueueConfig]
│       │   │   ├── MessageQueueConsumer.java [interface MessageQueueConsumer]
│       │   │   ├── MessageQueueProducer.java [interface MessageQueueProducer]
│       │   │   ├── MessageQueueProperties.java [class MessageQueueProperties]
│       │   │   ├── MessageQueueProviderType.java [enum MessageQueueProviderType]
│       │   │   ├── MessageQueueStreamContainerConfig.java [class MessageQueueStreamContainerConfig]
│       │   │   ├── MessageQueueSubscription.java [record MessageQueueSubscription]
│       │   │   ├── NoOpMessageQueueConsumer.java [class NoOpMessageQueueConsumer]
│       │   │   ├── NoOpMessageQueueProducer.java [class NoOpMessageQueueProducer]
│       │   │   ├── NotificationMessageQueueConsumerRegistrar.java [class NotificationMessageQueueConsumerRegistrar]
│       │   │   ├── QueueEventHeaders.java [record QueueEventHeaders, class Builder]
│       │   │   ├── QueueEventPublisher.java [interface QueueEventPublisher]
│       │   │   ├── QueueEventSubscriber.java [interface QueueEventSubscriber]
│       │   │   ├── QueueMessage.java [record QueueMessage]
│       │   │   ├── QueueMessageHandler.java [interface QueueMessageHandler]
│       │   │   ├── QueueTopic.java [enum QueueTopic]
│       │   │   ├── RedisStreamMessageQueueConsumer.java [class RedisStreamMessageQueueConsumer]
│       │   │   ├── RedisStreamMessageQueueProducer.java [class RedisStreamMessageQueueProducer]
│       │   │   ├── SearchCompletedMessagePayload.java [record SearchCompletedMessagePayload]
│       │   │   ├── SearchCompletedMessageQueuePublisher.java [class SearchCompletedMessageQueuePublisher]
│       │   │   ├── TopicExpressions.java [class TopicExpressions]
│       │   │   ├── TopicNamingPolicy.java [interface TopicNamingPolicy]
│       │   │   ├── TopicSet.java [record TopicSet]
│       │   │   ├── TracingMessageQueueConsumer.java [class TracingMessageQueueConsumer]
│       │   │   ├── TracingMessageQueueProducer.java [class TracingMessageQueueProducer]
│       │   │   ├── UnsupportedMessageQueueConsumer.java [class UnsupportedMessageQueueConsumer]
│       │   │   ├── UnsupportedMessageQueueProducer.java [class UnsupportedMessageQueueProducer]
│       │   │   ├── UserActivityOutboxAdminController.java [class UserActivityOutboxAdminController]
│       │   │   ├── UserActivityOutboxSummaryResponse.java [record UserActivityOutboxSummaryResponse]
│       │   │   ├── UserActivityReplayResponse.java [record UserActivityReplayResponse]
│       │   │   ├── UserActivityReplayScheduler.java [class UserActivityReplayScheduler]
│       │   │   ├── UserActivityS3Event.java [record UserActivityS3Event]
│       │   │   ├── UserActivityS3SinkPublisher.java [class UserActivityS3SinkPublisher]
│       │   │   └── UserActivitySourceOutboxSink.java [class UserActivitySourceOutboxSink]
│       │   ├── messaging/
│       │   │   └── ChatEventPublisher.java [class ChatEventPublisher]
│       │   ├── redis/
│       │   │   ├── README.md [non-java-file]
│       │   │   ├── RedisClient.java [interface RedisClient]
│       │   │   └── RedisClientImpl.java [class RedisClientImpl]
│       │   ├── storage/
│       │   │   ├── dummy/
│       │   │   │   └── DummyStorageClient.java [class DummyStorageClient]
│       │   │   ├── s3/
│       │   │   │   ├── policy/
│       │   │   │   │   ├── S3PresignPolicy.java [record S3PresignPolicy]
│       │   │   │   │   └── S3PresignPolicyBuilder.java [class S3PresignPolicyBuilder]
│       │   │   │   ├── S3StorageClient.java [class S3StorageClient]
│       │   │   │   └── S3StorageConfig.java [class S3StorageConfig]
│       │   │   ├── PresignedPostRequest.java [record PresignedPostRequest]
│       │   │   ├── PresignedPostResponse.java [record PresignedPostResponse]
│       │   │   ├── PresignedUrlCacheService.java [class PresignedUrlCacheService]
│       │   │   ├── StorageClient.java [interface StorageClient]
│       │   │   └── StorageProperties.java [class StorageProperties]
│       │   └── webhook/
│       │       ├── discord/
│       │       │   ├── BatchReportDiscordWebhookClient.java [class BatchReportDiscordWebhookClient]
│       │       │   ├── DiscordMessage.java [record DiscordMessage, record Embed, record Field, record Footer]
│       │       │   ├── DiscordWebhookClient.java [class DiscordWebhookClient]
│       │       │   └── DiscordWebhookConfig.java [class DiscordWebhookConfig]
│       │       ├── event/
│       │       │   ├── ErrorContext.java [record ErrorContext]
│       │       │   └── ErrorOccurredEvent.java [record ErrorOccurredEvent]
│       │       ├── exception/
│       │       │   └── WebhookException.java [class WebhookException]
│       │       ├── template/
│       │       │   ├── BusinessExceptionTemplate.java [class BusinessExceptionTemplate]
│       │       │   ├── SystemExceptionTemplate.java [class SystemExceptionTemplate]
│       │       │   └── WebhookMessageTemplate.java [interface WebhookMessageTemplate]
│       │       ├── WebhookClient.java [interface WebhookClient]
│       │       ├── WebhookErrorEventListener.java [class WebhookErrorEventListener]
│       │       ├── WebhookErrorEventPublisher.java [class WebhookErrorEventPublisher]
│       │       ├── WebhookMessage.java [record WebhookMessage]
│       │       └── WebhookProperties.java [class WebhookProperties, class DiscordProperties, class SlackProperties, class RetryProperties, class FilterProperties]
│       └── ApiApplication.java [class ApiApplication]
└── db/
    └── migration/
        └── R__sync_enum_check_constraints.java [class R__sync_enum_check_constraints]
```

## 4. `app-api/src/test/java` 전체 테스트 패키지 트리

```text
java/
└── com/
    └── tasteam/
        ├── architecture/
        │   └── ArchitectureRulesTest.java [class ArchitectureRulesTest, class LombokConstructorRule, class QualifiedInterfaceInjectionRule]
        ├── batch/
        │   ├── ai/
        │   │   └── report/
        │   │       └── BatchReportWebhookEventListenerTest.java [class BatchReportWebhookEventListenerTest]
        │   ├── analytics/
        │   │   └── scheduler/
        │   │       └── UserActivityS3SuccessMarkerSchedulerTest.java [class UserActivityS3SuccessMarkerSchedulerTest]
        │   ├── dummy/
        │   │   ├── repository/
        │   │   │   └── DummyDataJdbcRepositoryTest.java [class DummyDataJdbcRepositoryTest]
        │   │   └── service/
        │   │       ├── DummyDataSeedServiceLoadtestAccountTest.java [class DummyDataSeedServiceLoadtestAccountTest]
        │   │       └── DummyDataSeedServiceValidationTest.java [class DummyDataSeedServiceValidationTest]
        │   └── recommendation/
        │       └── runner/
        │           └── RecommendationImportBatchRunnerTest.java [class RecommendationImportBatchRunnerTest]
        ├── config/
        │   ├── annotation/
        │   │   ├── ControllerWebMvcTest.java [@interface ControllerWebMvcTest]
        │   │   ├── EnableSqlLogging.java [@interface EnableSqlLogging, class SqlLoggingExtension]
        │   │   ├── IntegrationTest.java [@interface IntegrationTest]
        │   │   ├── JobIntegrationTest.java [@interface JobIntegrationTest]
        │   │   ├── MessageQueueFlowTest.java [@interface MessageQueueFlowTest]
        │   │   ├── PerformanceTest.java [@interface PerformanceTest]
        │   │   ├── RepositoryJpaTest.java [@interface RepositoryJpaTest]
        │   │   ├── ServiceIntegrationTest.java [@interface ServiceIntegrationTest]
        │   │   ├── UnitTest.java [@interface UnitTest]
        │   │   └── WithCustomMockUser.java [@interface WithCustomMockUser]
        │   ├── fake/
        │   │   ├── FakeEmailSender.java [class FakeEmailSender, record SentEmail]
        │   │   ├── FakeJwtTokenProvider.java [class FakeJwtTokenProvider]
        │   │   ├── FakeNaverGeocodingClient.java [class FakeNaverGeocodingClient]
        │   │   ├── FakeOAuth2Provider.java [class FakeOAuth2Provider, class Builder]
        │   │   └── FakeRestaurantEventPublisher.java [class FakeRestaurantEventPublisher]
        │   ├── BaseAdminControllerWebMvcTest.java [class BaseAdminControllerWebMvcTest]
        │   ├── BaseControllerWebMvcTest.java [class BaseControllerWebMvcTest]
        │   ├── EmbeddedRedisConfig.java [class EmbeddedRedisConfig]
        │   ├── JpaAuditingConflictTest.java [class JpaAuditingConflictTest]
        │   ├── JpaAuditingTestConfig.java [class JpaAuditingTestConfig, class TestClock]
        │   ├── QueryDslRepositoryTestConfig.java [class QueryDslRepositoryTestConfig]
        │   ├── SqlLoggingControl.java [class SqlLoggingControl]
        │   ├── TestcontainersConfiguration.java [class TestcontainersConfiguration]
        │   ├── TestCurrentUserContext.java [class TestCurrentUserContext]
        │   ├── TestSecurityConfig.java [class TestSecurityConfig]
        │   ├── TestStorageConfiguration.java [class TestStorageConfiguration, class FakeStorageClient]
        │   └── WithCustomMockUserSecurityContextFactory.java [class WithCustomMockUserSecurityContextFactory]
        ├── domain/
        │   ├── admin/
        │   │   ├── controller/
        │   │   │   ├── AdminAnnouncementControllerTest.java [class AdminAnnouncementControllerTest, class GetAnnouncements, class GetAnnouncement, class CreateAnnouncement, class UpdateAnnouncement, class DeleteAnnouncement]
        │   │   │   ├── AdminAuthControllerTest.java [class AdminAuthControllerTest, class Login]
        │   │   │   ├── AdminDummyControllerTest.java [class AdminDummyControllerTest, class Seed, class SeedStatus, class Count, class DeleteDummy]
        │   │   │   ├── AdminFoodCategoryControllerTest.java [class AdminFoodCategoryControllerTest, class CreateFoodCategory]
        │   │   │   ├── AdminGeocodingControllerTest.java [class AdminGeocodingControllerTest, class Geocode]
        │   │   │   ├── AdminGroupControllerTest.java [class AdminGroupControllerTest, class GetGroups, class CreateGroup]
        │   │   │   ├── AdminJobControllerTest.java [class AdminJobControllerTest, class DiscoverOptimizationTargets, class GetPendingOptimizationJobs, class RunOptimization, class DeleteOptimizationJobs, class GetCleanupPendingImages, class RunImageCleanup]
        │   │   │   ├── AdminMenuControllerTest.java [class AdminMenuControllerTest, class GetMenus, class CreateCategory, class CreateMenu, class CreateMenusBulk]
        │   │   │   ├── AdminPromotionControllerTest.java [class AdminPromotionControllerTest, class GetPromotions, class GetPromotion, class CreatePromotion, class UpdatePromotion, class DeletePromotion]
        │   │   │   ├── AdminReportControllerTest.java [class AdminReportControllerTest, class GetReports, class GetReportDetail, class UpdateStatus]
        │   │   │   ├── AdminRestaurantControllerTest.java [class AdminRestaurantControllerTest, class GetRestaurants, class GetRestaurant, class CreateRestaurant, class UpdateRestaurant, class DeleteRestaurant]
        │   │   │   ├── AdminReviewControllerTest.java [class AdminReviewControllerTest, class GetReviews, class DeleteReview]
        │   │   │   ├── AdminScheduleControllerTest.java [class AdminScheduleControllerTest, class GetSchedules, class CreateSchedules]
        │   │   │   └── AdminSpaFallbackControllerTest.java [class AdminSpaFallbackControllerTest, class AdminSpaRoutes, class AdminPageRoutes]
        │   │   ├── dto/
        │   │   │   └── request/
        │   │   │       └── AdminPromotionCreateRequestValidationTest.java [class AdminPromotionCreateRequestValidationTest]
        │   │   ├── policy/
        │   │   │   └── AdminAuthPolicyTest.java [class AdminAuthPolicyTest, class ValidateAdmin]
        │   │   └── service/
        │   │       ├── AdminGroupImageIntegrationTest.java [class AdminGroupImageIntegrationTest, class CreateGroupWithImage, class GetGroupsWithImage]
        │   │       └── AdminRestaurantServiceIntegrationTest.java [class AdminRestaurantServiceIntegrationTest, class CreateRestaurant, class GetRestaurantDetail, class UpdateRestaurant, class DeleteRestaurant]
        │   ├── analytics/
        │   │   ├── application/
        │   │   │   ├── mapper/
        │   │   │   │   ├── GroupMemberJoinedActivityEventMapperTest.java [class GroupMemberJoinedActivityEventMapperTest]
        │   │   │   │   └── ReviewCreatedActivityEventMapperTest.java [class ReviewCreatedActivityEventMapperTest]
        │   │   │   ├── ActivityEventMapperRegistryTest.java [class ActivityEventMapperRegistryTest, record SampleEvent, record UnknownEvent, class SampleEventMapper]
        │   │   │   └── ActivityEventOrchestratorTest.java [class ActivityEventOrchestratorTest, record SampleEvent, record UnknownEvent, class SampleEventMapper]
        │   │   ├── dispatch/
        │   │   │   ├── UserActivityDispatchCircuitBreakerTest.java [class UserActivityDispatchCircuitBreakerTest, class MutableClock]
        │   │   │   ├── UserActivityDispatchOutboxDispatcherTest.java [class UserActivityDispatchOutboxDispatcherTest, class MutableClock]
        │   │   │   └── UserActivityDispatchOutboxMetricsCollectorTest.java [class UserActivityDispatchOutboxMetricsCollectorTest]
        │   │   ├── export/
        │   │   │   ├── RawDataExportServiceImplTest.java [class RawDataExportServiceImplTest]
        │   │   │   └── RawDataExportServiceIntegrationTest.java [class RawDataExportServiceIntegrationTest]
        │   │   ├── ingest/
        │   │   │   ├── ClientActivityIngestControllerTest.java [class ClientActivityIngestControllerTest]
        │   │   │   ├── ClientActivityIngestControllerWebMvcTest.java [class ClientActivityIngestControllerWebMvcTest]
        │   │   │   ├── ClientActivityIngestRateLimiterTest.java [class ClientActivityIngestRateLimiterTest, class MutableClock]
        │   │   │   └── ClientActivityIngestServiceTest.java [class ClientActivityIngestServiceTest]
        │   │   ├── persistence/
        │   │   │   ├── UserActivityEventJdbcRepositoryTest.java [class UserActivityEventJdbcRepositoryTest]
        │   │   │   └── UserActivityEventStoreServiceTest.java [class UserActivityEventStoreServiceTest]
        │   │   └── resilience/
        │   │       ├── UserActivityReplayRunnerTest.java [class UserActivityReplayRunnerTest]
        │   │       ├── UserActivityReplayServiceTest.java [class UserActivityReplayServiceTest]
        │   │       └── UserActivitySourceOutboxMetricsCollectorTest.java [class UserActivitySourceOutboxMetricsCollectorTest]
        │   ├── announcement/
        │   │   └── controller/
        │   │       └── AnnouncementControllerTest.java [class AnnouncementControllerTest, class GetAnnouncementList, class GetAnnouncementDetail]
        │   ├── auth/
        │   │   ├── controller/
        │   │   │   └── AuthControllerTest.java [class AuthControllerTest, class RefreshToken]
        │   │   ├── entity/
        │   │   │   └── RefreshTokenTest.java [class RefreshTokenTest, class IssueToken, class TokenStateTransition, class TokenExpiration]
        │   │   ├── repository/
        │   │   │   └── RefreshTokenRepositoryTest.java [class RefreshTokenRepositoryTest]
        │   │   └── service/
        │   │       ├── TestAuthTokenServiceTest.java [class TestAuthTokenServiceTest]
        │   │       ├── TokenRefreshServiceConcurrencyPerformanceTest.java [class TokenRefreshServiceConcurrencyPerformanceTest]
        │   │       └── TokenRefreshServiceIntegrationTest.java [class TokenRefreshServiceIntegrationTest, class RefreshTokens]
        │   ├── chat/
        │   │   ├── controller/
        │   │   │   └── ChatControllerTest.java [class ChatControllerTest, class GetMessages, class SendMessage, class UpdateReadCursor]
        │   │   └── stream/
        │   │       ├── ChatStreamKeyResolverTest.java [class ChatStreamKeyResolverTest]
        │   │       └── ChatStreamPublisherTest.java [class ChatStreamPublisherTest]
        │   ├── favorite/
        │   │   ├── entity/
        │   │   │   ├── MemberFavoriteRestaurantTest.java [class MemberFavoriteRestaurantTest, class FavoriteLifecycle]
        │   │   │   └── SubgroupFavoriteRestaurantTest.java [class SubgroupFavoriteRestaurantTest]
        │   │   ├── repository/
        │   │   │   ├── MemberFavoriteRestaurantRepositoryTest.java [class MemberFavoriteRestaurantRepositoryTest]
        │   │   │   └── SubgroupFavoriteRestaurantRepositoryTest.java [class SubgroupFavoriteRestaurantRepositoryTest]
        │   │   └── service/
        │   │       ├── FavoriteConcurrencyPerformanceTest.java [class FavoriteConcurrencyPerformanceTest]
        │   │       ├── FavoriteRestaurantImageIntegrationTest.java [class FavoriteRestaurantImageIntegrationTest, class GetMyFavoriteRestaurants]
        │   │       └── FavoriteServiceIntegrationTest.java [class FavoriteServiceIntegrationTest]
        │   ├── file/
        │   │   ├── controller/
        │   │   │   └── FileControllerTest.java [class FileControllerTest, class CreatePresignedUploads, class LinkDomainImage, class GetImageDetail, class GetImageUrl, class GetImageSummary]
        │   │   ├── entity/
        │   │   │   ├── DomainImageTest.java [class DomainImageTest, class CreateDomainImage, class ChangeSortOrder]
        │   │   │   └── ImageTest.java [class ImageTest, class CreateImage, class ImageStatusTransition]
        │   │   ├── repository/
        │   │   │   ├── DomainImageRepositoryTest.java [class DomainImageRepositoryTest]
        │   │   │   └── ImageRepositoryTest.java [class ImageRepositoryTest]
        │   │   └── service/
        │   │       ├── FileServiceIntegrationTest.java [class FileServiceIntegrationTest, class CreatePresignedUploads, class LinkDomainImage, class ReplaceAndClearDomainImage, class GetImageUrl, class CleanupImages]
        │   │       └── GroupSubgroupImageActivationIntegrationTest.java [class GroupSubgroupImageActivationIntegrationTest, class GroupImageActivation, class SubgroupImageActivation]
        │   ├── group/
        │   │   ├── controller/
        │   │   │   ├── GroupControllerTest.java [class GroupControllerTest, class CreateGroup, class GetGroup, class UpdateGroup, class DeleteGroup, class WithdrawGroup, class GetGroupSubgroups, class CreateSubgroup, class JoinSubgroup, class UpdateSubgroup, class SendEmailVerification, class AuthenticateByEmail, class AuthenticateByPassword, class GetGroupMembers, class DeleteGroupMember, class GetGroupReviews, class GetGroupReviewRestaurants]
        │   │   │   └── GroupSubgroupApiSmokeIntegrationTest.java [class GroupSubgroupApiSmokeIntegrationTest]
        │   │   ├── entity/
        │   │   │   └── GroupMemberTest.java [class GroupMemberTest, class GroupMemberLifecycle]
        │   │   ├── repository/
        │   │   │   ├── GroupMemberRepositoryTest.java [class GroupMemberRepositoryTest]
        │   │   │   └── GroupQueryRepositoryTest.java [class GroupQueryRepositoryTest]
        │   │   ├── service/
        │   │   │   ├── GroupAuthServiceRateLimitTest.java [class GroupAuthServiceRateLimitTest]
        │   │   │   ├── GroupEmailRateLimitIntegrationTest.java [class GroupEmailRateLimitIntegrationTest, class MinuteLimit, class DailyLimit, interface ThrowingAction]
        │   │   │   └── GroupServiceIntegrationTest.java [class GroupFacadeIntegrationTest, class CreateGroup, class GetGroup, class UpdateGroup, class SendEmailVerification, class AuthenticateByEmail, class AuthenticateByPassword, class WithdrawGroup, class GetGroupMembers]
        │   │   └── type/
        │   │       └── GroupTypeTest.java [class GroupTypeTest]
        │   ├── location/
        │   │   └── controller/
        │   │       └── GeocodeControllerTest.java [class GeocodeControllerTest]
        │   ├── main/
        │   │   ├── controller/
        │   │   │   └── MainControllerTest.java [class MainControllerTest, class GetMain, class GetHome, class GetAiRecommend]
        │   │   └── service/
        │   │       └── MainServiceIntegrationTest.java [class MainServiceIntegrationTest, class GetMainPage, class GetHomePage, class GetAiRecommend]
        │   ├── member/
        │   │   ├── controller/
        │   │   │   └── MemberControllerTest.java [class MemberControllerTest, class GetMyMemberInfo, class GetMyGroupSummaries, class GetMySubgroups, class UpdateMyProfile, class GetMyReviews, class GetMyFavoriteRestaurants, class Withdraw, class MyFavoriteCommands, class FavoriteTargets]
        │   │   ├── entity/
        │   │   │   └── MemberTest.java [class MemberTest, class CreateMember, class UpdateMember, class MemberStatusTransition, class MemberActivity]
        │   │   ├── repository/
        │   │   │   ├── MemberOAuthAccountRepositoryTest.java [class MemberOAuthAccountRepositoryTest]
        │   │   │   └── MemberRepositoryTest.java [class MemberRepositoryTest]
        │   │   └── service/
        │   │       └── MemberProfileImageIntegrationTest.java [class MemberProfileImageIntegrationTest]
        │   ├── notification/
        │   │   ├── consumer/
        │   │   │   └── NotificationMessageQueueConsumerTest.java [class NotificationMessageQueueConsumerTest]
        │   │   ├── controller/
        │   │   │   ├── AdminNotificationControllerTest.java [class AdminNotificationControllerTest, class SendTestPush, class BroadcastPush, class BroadcastEmail]
        │   │   │   └── NotificationControllerTest.java [class NotificationControllerTest, class GetNotifications, class GetPreferences]
        │   │   ├── event/
        │   │   │   └── NotificationEventListenerTest.java [class NotificationEventListenerTest]
        │   │   ├── outbox/
        │   │   │   └── NotificationOutboxMetricsCollectorTest.java [class NotificationOutboxMetricsCollectorTest]
        │   │   └── service/
        │   │       └── NotificationServiceIntegrationTest.java [class NotificationServiceIntegrationTest, class CreateNotification, class GetNotifications, class MarkAsRead, class MarkAllAsRead, class GetUnreadCount, class NotificationScenario]
        │   ├── promotion/
        │   │   ├── controller/
        │   │   │   └── PromotionControllerTest.java [class PromotionControllerTest, class GetPromotionList, class GetPromotionDetail]
        │   │   ├── entity/
        │   │   │   ├── DisplayStatusTest.java [class DisplayStatusTest, class CalculateStatus]
        │   │   │   ├── PromotionStatusTest.java [class PromotionStatusTest, class CalculateStatus]
        │   │   │   └── PromotionTest.java [class PromotionTest, class CreatePromotion, class GetPromotionStatus, class DeletePromotion]
        │   │   └── repository/
        │   │       └── PromotionQueryRepositoryTest.java [class PromotionQueryRepositoryTest]
        │   ├── recommendation/
        │   │   ├── exception/
        │   │   │   └── RecommendationBusinessExceptionTest.java [class RecommendationBusinessExceptionTest]
        │   │   └── importer/
        │   │       ├── DefaultRecommendationResultCsvReaderTest.java [class DefaultRecommendationResultCsvReaderTest]
        │   │       ├── RecommendationImportRowValidatorTest.java [class RecommendationImportRowValidatorTest]
        │   │       ├── RecommendationResultImportFacadeCommandTest.java [class RecommendationResultImportFacadeCommandTest]
        │   │       ├── RecommendationResultImportFacadeImplTest.java [class RecommendationResultImportFacadeImplTest]
        │   │       ├── RecommendationResultImportRequestTest.java [class RecommendationResultImportRequestTest]
        │   │       ├── RecommendationResultImportServiceImplTest.java [class RecommendationResultImportServiceImplTest]
        │   │       ├── S3RecommendationResultObjectReaderTest.java [class S3RecommendationResultObjectReaderTest]
        │   │       └── S3RecommendationResultPollingServiceTest.java [class S3RecommendationResultPollingServiceTest]
        │   ├── report/
        │   │   └── controller/
        │   │       └── ReportControllerTest.java [class ReportControllerTest, class Submit, class GetMyReports]
        │   ├── restaurant/
        │   │   ├── controller/
        │   │   │   ├── FoodCategoryControllerTest.java [class FoodCategoryControllerTest]
        │   │   │   ├── MenuControllerTest.java [class MenuControllerTest, class GetRestaurantMenus]
        │   │   │   └── RestaurantControllerTest.java [class RestaurantControllerTest, class GetRestaurants, class GetRestaurant, class GetRestaurantReviews, class CreateReview]
        │   │   ├── dto/
        │   │   │   └── request/
        │   │   │       └── WeeklyScheduleRequestTest.java [class WeeklyScheduleRequestTest]
        │   │   └── service/
        │   │       ├── analysis/
        │   │       │   ├── ComparisonAnalysisTriggerPolicyTest.java [class ComparisonAnalysisTriggerPolicyTest]
        │   │       │   ├── InMemoryAnalysisLockTest.java [class InMemoryAnalysisLockTest]
        │   │       │   ├── RestaurantReviewCreatedAiAnalysisServiceTest.java [class RestaurantReviewCreatedAiAnalysisServiceTest]
        │   │       │   ├── ReviewCreatedAiAnalysisEventListenerTest.java [class ReviewCreatedAiAnalysisEventListenerTest]
        │   │       │   └── SummarySentimentAnalysisTriggerPolicyTest.java [class SummarySentimentAnalysisTriggerPolicyTest]
        │   │       ├── MenuServiceIntegrationTest.java [class MenuServiceIntegrationTest, class CreateMenuCategory, class CreateMenu, class CreateMenuBulk, class GetRestaurantMenus]
        │   │       ├── RestaurantAiSummaryServiceTest.java [class RestaurantAiSummaryServiceTest]
        │   │       ├── RestaurantScheduleServiceIntegrationTest.java [class RestaurantScheduleServiceIntegrationTest, class CreateWeeklySchedules]
        │   │       └── RestaurantServiceIntegrationTest.java [class RestaurantServiceIntegrationTest, class CreateRestaurant, class GetRestaurantDetail, class UpdateRestaurant, class DeleteRestaurant]
        │   ├── review/
        │   │   ├── controller/
        │   │   │   └── ReviewControllerTest.java [class ReviewControllerTest, class GetReviewKeywords, class GetReview, class DeleteReview]
        │   │   ├── entity/
        │   │   │   ├── KeywordTest.java [class KeywordTest, class CreateKeyword]
        │   │   │   └── ReviewKeywordTest.java [class ReviewKeywordTest, class CreateReviewKeyword]
        │   │   ├── event/
        │   │   │   └── ReviewEventPublisherTest.java [class ReviewEventPublisherTest]
        │   │   ├── repository/
        │   │   │   ├── ReviewKeywordRepositoryTest.java [class ReviewKeywordRepositoryTest]
        │   │   │   ├── ReviewQueryRepositoryTest.java [class ReviewQueryRepositoryTest]
        │   │   │   └── ReviewRepositoryTest.java [class ReviewRepositoryTest]
        │   │   └── service/
        │   │       ├── ReviewImageDeletionIntegrationTest.java [class ReviewImageDeletionIntegrationTest, class DeleteReviewImages]
        │   │       └── ReviewServiceIntegrationTest.java [class ReviewServiceIntegrationTest, class CreateReview, class GetReviewDetail, class DeleteReview]
        │   ├── search/
        │   │   ├── controller/
        │   │   │   ├── RecentSearchControllerTest.java [class RecentSearchControllerTest, class GetRecentSearches, class DeleteRecentSearch]
        │   │   │   └── SearchControllerTest.java [class SearchControllerTest, class Search]
        │   │   ├── entity/
        │   │   │   └── MemberSearchHistoryTest.java [class MemberSearchHistoryTest, class CreateSearchHistory, class SearchHistoryActivity]
        │   │   ├── event/
        │   │   │   └── SearchHistoryEventListenerTest.java [class SearchHistoryEventListenerTest]
        │   │   ├── repository/
        │   │   │   ├── MemberSearchHistoryQueryRepositoryTest.java [class MemberSearchHistoryQueryRepositoryTest]
        │   │   │   ├── MemberSearchHistoryRepositoryTest.java [class MemberSearchHistoryRepositoryTest]
        │   │   │   └── SearchQueryRepositoryTest.java [class SearchQueryRepositoryTest]
        │   │   └── service/
        │   │       ├── SearchServiceConcurrencyIntegrationTest.java [class SearchServiceConcurrencyIntegrationTest, class MultipleUsersWithDifferentKeywords, class SingleUserWithSameKeyword, class MultipleUsersWithSameKeyword]
        │   │       └── SearchServiceIntegrationTest.java [class SearchServiceIntegrationTest, class Search, class GetRecentSearches, class DeleteRecentSearch]
        │   ├── subgroup/
        │   │   ├── controller/
        │   │   │   └── SubgroupControllerTest.java [class SubgroupControllerTest, class GetSubgroupReviews, class GetSubgroupMembers, class GetSubgroup, class WithdrawSubgroup]
        │   │   ├── entity/
        │   │   │   ├── SubgroupMemberTest.java [class SubgroupMemberTest, class SubgroupMemberLifecycle]
        │   │   │   └── SubgroupTest.java [class SubgroupTest, class MemberCount, class DeleteSubgroup]
        │   │   ├── repository/
        │   │   │   └── SubgroupMemberRepositoryTest.java [class SubgroupMemberRepositoryTest]
        │   │   └── service/
        │   │       └── SubgroupServiceIntegrationTest.java [class SubgroupFacadeIntegrationTest, class CreateSubgroup, class JoinSubgroup, class WithdrawSubgroup, class UpdateSubgroup, class GetSubgroupList, class GetSubgroupDetail, class GetSubgroupMembers]
        │   └── test/
        │       └── controller/
        │           └── WebhookTestControllerTest.java [class WebhookTestControllerTest, class ErrorEndpoints, class GetDevMember]
        ├── global/
        │   ├── aop/
        │   │   └── AsyncPipelineMetricsAspectTest.java [class AsyncPipelineMetricsAspectTest, class ObservedTarget]
        │   ├── health/
        │   │   └── controller/
        │   │       └── HealthCheckControllerTest.java [class HealthCheckControllerTest]
        │   ├── metrics/
        │   │   ├── LocalCacheMetricsBinderTest.java [class LocalCacheMetricsBinderTest]
        │   │   ├── MetricLabelPolicyTest.java [class MetricLabelPolicyTest]
        │   │   └── ThreadPoolExecutorMetricsSupportTest.java [class ThreadPoolExecutorMetricsSupportTest]
        │   ├── ratelimit/
        │   │   ├── RateLimitKeyFactoryTest.java [class RateLimitKeyFactoryTest]
        │   │   └── RedisRateLimiterTest.java [class RedisRateLimiterTest]
        │   └── security/
        │       ├── exception/
        │       │   └── handler/
        │       │       ├── CustomAccessDeniedHandlerTest.java [class CustomAccessDeniedHandlerTest]
        │       │       └── CustomAuthenticationEntryPointTest.java [class CustomAuthenticationEntryPointTest]
        │       └── oauth/
        │           └── service/
        │               └── OAuthLoginServiceIntegrationTest.java [class OAuthLoginServiceIntegrationTest, class OAuthLogin]
        ├── infra/
        │   ├── analytics/
        │   │   └── posthog/
        │   │       └── PosthogClientTest.java [class PosthogClientTest]
        │   ├── messagequeue/
        │   │   ├── serialization/
        │   │   │   └── JsonQueueMessageSerializerTest.java [class JsonQueueMessageSerializerTest]
        │   │   ├── trace/
        │   │   │   ├── MessageQueueTraceAdminControllerTest.java [class MessageQueueTraceAdminControllerTest, class FindRecent]
        │   │   │   └── MessageQueueTraceServiceTest.java [class MessageQueueTraceServiceTest]
        │   │   ├── DefaultQueueEventPublisherTest.java [class DefaultQueueEventPublisherTest, record SamplePayload]
        │   │   ├── DefaultQueueEventSubscriberTest.java [class DefaultQueueEventSubscriberTest]
        │   │   ├── DefaultTopicNamingPolicyTest.java [class DefaultTopicNamingPolicyTest]
        │   │   ├── GroupMemberJoinedMessageQueuePublisherTest.java [class GroupMemberJoinedMessageQueuePublisherTest]
        │   │   ├── KafkaMessageQueueConfigTest.java [class KafkaMessageQueueConfigTest]
        │   │   ├── KafkaMessageQueuePropertiesBindingTest.java [class KafkaMessageQueuePropertiesBindingTest]
        │   │   ├── KafkaPublishSupportTest.java [class KafkaPublishSupportTest]
        │   │   ├── MessageQueueConfigTest.java [class MessageQueueConfigTest]
        │   │   ├── MessageQueueProviderTypeTest.java [class MessageQueueProviderTypeTest]
        │   │   ├── NotificationMessageQueueConsumerRegistrarTest.java [class NotificationMessageQueueConsumerRegistrarTest]
        │   │   ├── NotificationMessageQueueFlowIntegrationTest.java [class NotificationMessageQueueFlowIntegrationTest, class TestConfig]
        │   │   ├── QueueMessageTest.java [class QueueMessageTest]
        │   │   ├── RedisStreamMessageQueueConsumerTest.java [class RedisStreamMessageQueueConsumerTest]
        │   │   ├── RedisStreamMessageQueueProducerTest.java [class RedisStreamMessageQueueProducerTest]
        │   │   ├── SearchCompletedMessageQueuePublisherTest.java [class SearchCompletedMessageQueuePublisherTest]
        │   │   ├── TopicExpressionsTest.java [class TopicExpressionsTest]
        │   │   ├── TracingMessageQueueConsumerTest.java [class TracingMessageQueueConsumerTest]
        │   │   ├── TracingMessageQueueProducerTest.java [class TracingMessageQueueProducerTest]
        │   │   ├── UserActivityOutboxAdminControllerTest.java [class UserActivityOutboxAdminControllerTest]
        │   │   ├── UserActivityOutboxAdminControllerWebMvcTest.java [class UserActivityOutboxAdminControllerWebMvcTest, class GetSummary, class Replay]
        │   │   ├── UserActivityReplaySchedulerTest.java [class UserActivityReplaySchedulerTest]
        │   │   ├── UserActivityS3SinkPublisherFlowTest.java [class UserActivityS3SinkPublisherFlowTest, class TestConfig]
        │   │   ├── UserActivityS3SinkPublisherTest.java [class UserActivityS3SinkPublisherTest]
        │   │   └── UserActivitySourceOutboxSinkTest.java [class UserActivitySourceOutboxSinkTest]
        │   └── webhook/
        │       ├── WebhookErrorEventListenerTest.java [class WebhookErrorEventListenerTest]
        │       └── WebhookErrorEventPublisherTest.java [class WebhookErrorEventPublisherTest]
        └── TestApiApplication.java [class TestApiApplication]
```

## 5. `app-api/src/testFixtures/java` 전체 fixture 트리

```text
java/
└── com/
    └── tasteam/
        └── fixture/
            ├── AdminGroupRequestFixture.java [class AdminGroupRequestFixture]
            ├── GroupAuthCodeFixture.java [class GroupAuthCodeFixture]
            ├── GroupFixture.java [class GroupFixture]
            ├── GroupMemberFixture.java [class GroupMemberFixture]
            ├── GroupRequestFixture.java [class GroupRequestFixture]
            ├── ImageFixture.java [class ImageFixture]
            ├── MainPageRequestFixture.java [class MainPageRequestFixture]
            ├── MemberFixture.java [class MemberFixture]
            ├── MemberRequestFixture.java [class MemberRequestFixture]
            ├── MemberSearchHistoryFixture.java [class MemberSearchHistoryFixture]
            ├── RestaurantRequestFixture.java [class RestaurantRequestFixture]
            ├── ReviewRequestFixture.java [class ReviewRequestFixture]
            ├── SearchRequestFixture.java [class SearchRequestFixture]
            ├── SubgroupFixture.java [class SubgroupFixture]
            ├── SubgroupMemberFixture.java [class SubgroupMemberFixture]
            └── SubgroupRequestFixture.java [class SubgroupRequestFixture]
```

## 6. `app-api/src/main/resources` 및 `src/test/resources` 전체 트리

### 6-1. main resources

```text
resources/
├── db/
│   └── migration/
│       ├── V1__init.sql
│       ├── V202602010900__fix_member_search_history_duplicates.sql
│       ├── V202602060900__create_member_search_history.sql
│       ├── V202602070900__add_unique_index_member_search_history.sql
│       ├── V202602081030__add_hybrid_indexes_restaurant.sql
│       ├── V202602090948__cleanup_member_search_history_duplicates.sql
│       ├── V202602091000__alter_group_auth_code_code_length.sql
│       ├── V202602091130__enable_postgis.sql
│       ├── V202602091232__create_image_optimization_job.sql
│       ├── V202602091935__redefine_ai_restaurant_analysis_snapshot.sql
│       ├── V202602101000__create_notification_tables.sql
│       ├── V202602101130__create_subgroup_favorite_restaurant.sql
│       ├── V202602101220__alter_subgroup_favorite_restaurant_soft_delete.sql
│       ├── V202602111000__create_chat_tables.sql
│       ├── V202602111200__add_device_id_to_push_notification_target.sql
│       ├── V202602121745__add_positive_negative_ratio_to_ai_review_analysis.sql
│       ├── V202602121900__create_image_and_domain_image_tables.sql
│       ├── V202602121930__backfill_chat_rooms_for_subgroups.sql
│       ├── V202602151900__create_message_queue_trace_log.sql
│       ├── V202602181100__create_user_activity_event_tables.sql
│       ├── V202602211000__add_restaurant_review_vector_fields.sql
│       ├── V202602211001__create_batch_execution_table.sql
│       ├── V202602211002__create_ai_job_table.sql
│       ├── V202602211003__create_ai_analysis_result_tables.sql
│       ├── V202602211004__alter_restaurant_review_sentiment_ratio_to_smallint.sql
│       ├── V202602211005__rename_restaurant_review_sentiment_ratio_to_percent.sql
│       ├── V202602241000__rename_restaurant_comparison_analysis_to_restaurant_comparison.sql
│       ├── V202602241001__drop_ai_restaurant_comparison.sql
│       ├── V202602241002__restaurant_review_analysis_one_row_per_restaurant.sql
│       ├── V202602241003__drop_ai_restaurant_review_analysis.sql
│       ├── V202602241004__drop_ai_restaurant_recommendation.sql
│       ├── V202602241200__add_file_uuid_to_chat_message_file.sql
│       ├── V202602241210__add_domain_image_id_to_chat_message_file.sql
│       ├── V202602241220__update_image_purpose_check_constraint.sql
│       ├── V202602251200__update_image_purpose_check_add_chat_image.sql
│       ├── V202602270900__add_event_id_to_notification.sql
│       ├── V202602270901__create_notification_outbox.sql
│       ├── V202602270902__create_consumed_notification_event.sql
│       ├── V202602280001__create_report_table.sql
│       ├── V202602281000__fix_subgroup_seq_start_value.sql
│       ├── V202603021100__create_restaurant_recommendation_tables.sql
│       ├── V202603031000__add_splash_asset_type_to_promotion_asset.sql
│       ├── V202603071200__align_user_activity_dispatch_outbox_schema.sql
│       ├── V202603081000__add_gin_trgm_index_group.sql
│       ├── V202603081200__create_recommendation_import_checkpoint_table.sql
│       ├── V202603091000__add_index_review_restaurant_id.sql
│       └── V202603101100__add_search_experiment_read_model.sql
├── META-INF/
│   └── services/
│       └── org.hibernate.boot.model.FunctionContributor
├── redis/
│   └── lua/
│       └── mail_rate_limit.lua
├── static/
│   └── admin/
│       ├── css/
│       │   └── admin.css
│       ├── js/
│       │   ├── views/
│       │   │   ├── announcement-form.view.js
│       │   │   ├── announcements.view.js
│       │   │   ├── dashboard.view.js
│       │   │   ├── dummy.view.js
│       │   │   ├── groups.view.js
│       │   │   ├── jobs.view.js
│       │   │   ├── login.view.js
│       │   │   ├── not-found.view.js
│       │   │   ├── notifications.view.js
│       │   │   ├── promotion-edit.view.js
│       │   │   ├── promotion-form.view.js
│       │   │   ├── promotions.view.js
│       │   │   ├── reports.view.js
│       │   │   ├── restaurant-edit.view.js
│       │   │   ├── restaurant-form.view.js
│       │   │   ├── restaurant-menu.view.js
│       │   │   ├── restaurants.view.js
│       │   │   └── reviews.view.js
│       │   ├── admin-app.js
│       │   ├── admin-layout.js
│       │   ├── admin-router.js
│       │   ├── admin-utils.js
│       │   ├── api.js
│       │   ├── auth.js
│       │   ├── image-optimizer.js
│       │   ├── promotion-image-editor.js
│       │   └── reports.js
│       └── index.html
├── templates/
│   └── email/
│       ├── _fragments.html
│       ├── _layout.html
│       ├── group-join-verification.html
│       ├── group-request-approved.html
│       ├── group-request-rejected.html
│       └── member-welcome.html
├── application.dev.yml
├── application.local.yml
├── application.prod.yml
├── application.stg.yml
├── application.yml
├── data.sql
└── logback-spring.xml
```

### 6-2. test resources

```text
resources/
├── db/
│   └── init-extensions.sql
└── application-test.yml
```

## 7. 선언 수/패키지 수/리소스 수 요약 표

| 영역 | 파일 수 | 패키지/디렉터리 수 | class/record/enum | 전체 타입 선언 |
| --- | --- | --- | --- | --- |
| main java | 970 | 299 | 936 | 1085 |
| test java | 210 | 88 | 418 | 429 |
| fixture java | 16 | 1 | 16 | 16 |
| main resources | 91 | 9 | - | - |
| test resources | 2 | 2 | - | - |

## 8. 자동 분석

### 8-1. 과밀 패키지

| 패키지 | 파일 수 |
| --- | --- |
| com.tasteam.infra.messagequeue | 46 |
| com.tasteam.infra.ai.dto | 28 |
| com.tasteam.domain.admin.dto.response | 20 |
| com.tasteam.domain.restaurant.dto.response | 19 |
| com.tasteam.domain.admin.controller | 16 |
| com.tasteam.global.aop | 16 |
| com.tasteam.global.exception.code | 16 |
| com.tasteam.domain.admin.controller.docs | 15 |
| com.tasteam.domain.recommendation.importer | 15 |
| com.tasteam.global.config | 15 |
| com.tasteam.domain.admin.dto.request | 14 |
| com.tasteam.domain.analytics.dispatch | 14 |
| com.tasteam.domain.restaurant.dto | 14 |
| com.tasteam.domain.member.dto.response | 13 |
| com.tasteam.domain.group.dto | 12 |

### 8-2. DTO 집중 도메인

| 도메인 | DTO 파일 수 | request | response |
| --- | --- | --- | --- |
| restaurant | 43 | 10 | 19 |
| admin | 34 | 14 | 20 |
| member | 14 | 1 | 13 |
| favorite | 13 | 1 | 6 |
| file | 13 | 4 | 9 |
| chat | 12 | 4 | 5 |
| group | 12 | 0 | 0 |
| subgroup | 12 | 0 | 0 |
| notification | 11 | 6 | 5 |
| review | 10 | 1 | 3 |
| promotion | 7 | 1 | 3 |
| search | 7 | 1 | 4 |
| main | 4 | 1 | 3 |
| auth | 3 | 1 | 2 |
| report | 3 | 1 | 2 |
| announcement | 2 | 0 | 2 |
| batch | 2 | 0 | 0 |
| location | 1 | 0 | 1 |
| test | 1 | 0 | 0 |

### 8-3. `controller` / `controller.docs` 이중 관리 영역

| 패키지 | controller 파일 | docs 파일 |
| --- | --- | --- |
| com.tasteam.domain.admin.controller | 16 | 15 |
| com.tasteam.domain.restaurant.controller | 3 | 3 |
| com.tasteam.domain.notification.controller | 2 | 2 |
| com.tasteam.domain.search.controller | 2 | 2 |
| com.tasteam.domain.test.controller | 2 | 2 |
| com.tasteam.domain.announcement.controller | 1 | 1 |
| com.tasteam.domain.auth.controller | 1 | 1 |
| com.tasteam.domain.chat.controller | 1 | 1 |
| com.tasteam.domain.file.controller | 1 | 1 |
| com.tasteam.domain.group.controller | 1 | 1 |
| com.tasteam.domain.location.controller | 1 | 1 |
| com.tasteam.domain.main.controller | 1 | 1 |
| com.tasteam.domain.member.controller | 1 | 1 |
| com.tasteam.domain.promotion.controller | 1 | 1 |
| com.tasteam.domain.report.controller | 1 | 1 |
| com.tasteam.domain.review.controller | 1 | 1 |
| com.tasteam.domain.subgroup.controller | 1 | 1 |
| com.tasteam.global.health.controller | 1 | 1 |

### 8-4. `infra` / `global` hotspot

| 패키지 | 파일 수 |
| --- | --- |
| com.tasteam.infra.messagequeue | 46 |
| com.tasteam.infra.ai.dto | 28 |
| com.tasteam.global.aop | 16 |
| com.tasteam.global.exception.code | 16 |
| com.tasteam.global.config | 15 |

### 8-5. 메인 대비 테스트 밀도

| 영역 | main 파일 | test 파일 | 비율 |
| --- | --- | --- | --- |
| domain.batch | 10 | 0 | 0.00 |
| domain.common | 4 | 0 | 0.00 |
| global | 148 | 10 | 0.07 |
| domain.chat | 45 | 3 | 0.07 |
| domain.report | 10 | 1 | 0.10 |
| domain.restaurant | 113 | 13 | 0.12 |
| domain.notification | 48 | 6 | 0.12 |
| batch | 45 | 6 | 0.13 |
| domain.announcement | 7 | 1 | 0.14 |
| domain.subgroup | 26 | 5 | 0.19 |
| domain.test | 5 | 1 | 0.20 |
| infra | 140 | 30 | 0.21 |
| domain.member | 24 | 5 | 0.21 |
| domain.file | 32 | 7 | 0.22 |
| domain.promotion | 23 | 5 | 0.22 |
| domain.main | 9 | 2 | 0.22 |
| domain.group | 37 | 9 | 0.24 |
| domain.admin | 72 | 18 | 0.25 |
| domain.location | 4 | 1 | 0.25 |
| domain.favorite | 25 | 7 | 0.28 |

### 8-6. 리소스 hotspot

| 디렉터리 | 파일 수 |
| --- | --- |
| db/migration | 47 |
| static/admin/js/views | 18 |
| static/admin/js | 9 |
| . | 7 |
| templates/email | 6 |
| META-INF/services | 1 |
| redis/lua | 1 |
| static/admin | 1 |
| static/admin/css | 1 |

## 9. 리팩토링 후보 목록

- `infra.messagequeue` 분리 우선순위 높음: 현재 46개 파일이 producer/consumer/config/admin/trace/serialization 책임을 함께 가진다.
- `domain.admin.dto`와 `domain.restaurant.dto` 재조정 필요: `admin` DTO 34개, `restaurant` DTO 43개로 응답/요청 모델이 집중돼 있다.
- `controller`와 `controller.docs` 이중 관리 통합 검토: 현재 docs 병행 패키지 예시는 `com.tasteam.domain.admin.controller, com.tasteam.domain.restaurant.controller, com.tasteam.domain.notification.controller, com.tasteam.domain.search.controller, com.tasteam.domain.test.controller` 이다.
- `src/main/resources/static/admin` 분리 검토: 정적 어드민 자산이 29개 파일로 누적돼 애플리케이션 코드와 배포 관심사가 섞여 있다.
- 메인 대비 테스트 밀도가 낮은 영역 보강 필요: domain.batch(0/10, ratio=0.0), domain.common(0/4, ratio=0.0), global(10/148, ratio=0.07), domain.chat(3/45, ratio=0.07), domain.report(1/10, ratio=0.1).
- `global` 횡단 관심사 재배치 검토: 예외 코드와 AOP가 별도 하위 패키지로 나뉘어 있지만 규모가 커져 공통 모듈화 기준이 필요하다.

### 9-1. 리뷰 체크리스트

- 새 패키지나 파일이 추가되면 이 문서를 현재 구조 기준으로 갱신했는가
- `main/test/testFixtures/resources` 네 축 중 누락된 루트가 없는가
- `controller`와 `controller.docs` 이중 관리 영역을 줄일 수 있는지 검토했는가
- `infra.messagequeue`, `domain.admin.dto`, `domain.restaurant.dto`의 책임 분리를 검토했는가
- `static/admin`이 계속 `app-api` 안에 있어야 하는지 배포 관점에서 재검토했는가
