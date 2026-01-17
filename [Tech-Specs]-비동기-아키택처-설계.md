# 비동기 아키텍처 초안 (1) 비동기 작업 후보

소/중규모 운영 기준으로, 사용자 응답 경로에서 분리할 필요가 큰 작업만 추린다.

## Main

1. 알림 발송(푸시/이메일/앱내)
   - 이벤트: `NotificationRequested`
   - 이유: 외부 벤더 의존/지연/재시도 필요, 사용자 응답 경로에서 분리

2. 리뷰 생성/수정/삭제 후속 처리
   - 이벤트: `ReviewCreated`, `ReviewUpdated`, `ReviewDeleted`
   - 이유: 알림 발송/간단 집계 등 즉시 처리에 불필요한 후속 작업 분리

3. 회원 탈퇴 후속 처리
   - 이벤트: `MemberWithdrawn`
   - 이유: 토큰 무효화, 연관 데이터 정리/비활성화

4. 그룹 가입/탈퇴 후속 처리
   - 이벤트: `GroupJoined`, `GroupLeft`, `SubgroupJoined`, `SubgroupLeft`
   - 이유: 멤버 카운트 집계, 알림, 캐시 갱신

## Sub

1. 이미지 업로드 후속 처리
   - 이벤트: `ImageUploaded`
   - 이유: 썸네일 생성, 메타 검증, CDN 동기화

2. 채팅 메시지 저장 후 fan-out 처리
   - 이벤트: `ChatMessageCreated`
   - 이유: 읽음 상태/알림/푸시 분리, Redis Stream 소비자 처리

3. 하위그룹 찜 집계
   - 이벤트: `SubgroupFavoriteAdded`, `SubgroupFavoriteRemoved`
   - 이유: 간단 통계/추천 피처 업데이트용

4. 그룹 생성 신청 후속 처리
   - 이벤트: `GroupRequestSubmitted`, `GroupRequestReviewed`
   - 이유: 운영자 알림/신청 결과 통지 분리

---

# 이벤트 성격 정리

| 이벤트 | 보상 트랜잭션 | 중복 처리(멱등) | 순서 필요 | 비고 |
|---|---|---|---|---|
| `NotificationRequested` | 불필요 | 필요 | 불필요 | messageId 기반 중복 방지 |
| `ReviewCreated` | 불필요 | 필요 | 필요(리뷰 단위) | 같은 리뷰 ID 기준 정렬 |
| `ReviewUpdated` | 불필요 | 필요 | 필요(리뷰 단위) | 최신 상태만 반영 |
| `ReviewDeleted` | 불필요 | 필요 | 필요(리뷰 단위) | 삭제 이벤트가 최신이어야 함 |
| `MemberWithdrawn` | 불필요 | 필요 | 필요(회원 단위) | 탈퇴 이후 후속 처리만 허용 |
| `GroupJoined` | 불필요 | 필요 | 필요(회원/그룹 단위) | 가입/탈퇴 순서 보장 필요 |
| `GroupLeft` | 불필요 | 필요 | 필요(회원/그룹 단위) | 중복 탈퇴는 무시 |
| `SubgroupJoined` | 불필요 | 필요 | 필요(회원/하위그룹 단위) | 가입/탈퇴 순서 보장 필요 |
| `SubgroupLeft` | 불필요 | 필요 | 필요(회원/하위그룹 단위) | 중복 탈퇴는 무시 |
| `ImageUploaded` | 불필요 | 필요 | 불필요 | 썸네일 생성은 재시도 가능 |
| `ChatMessageCreated` | 불필요 | 필요 | 필요(채팅방 단위) | 메시지 순서 보장 필요 |
| `SubgroupFavoriteAdded` | 불필요 | 필요 | 필요(회원/하위그룹 단위) | 추가/삭제 순서 보장 필요 |
| `SubgroupFavoriteRemoved` | 불필요 | 필요 | 필요(회원/하위그룹 단위) | 중복 삭제는 무시 |
| `GroupRequestSubmitted` | 불필요 | 필요 | 필요(신청 단위) | 승인/반려 전에 제출 발생 |
| `GroupRequestReviewed` | 불필요 | 필요 | 필요(신청 단위) | 중복 처리 방지 필요 |

---

# Queue 정리 (Redis Streams ↔ Kafka)

## 공통 기능(동일하게 제공)

- 비동기 메시지 발행/구독(Pub/Sub)
- 소비자 그룹 기반 병렬 처리
- 메시지 재처리(ack 기반 처리 실패 시 재시도)
- 확장 가능한 컨슈머 수평 확장
- 지연/버퍼링을 통한 피크 흡수

## 차이점(핵심 비교)

- Redis Streams
  - 장점: 운영 단순, 낮은 초기 비용, Redis 기반으로 빠른 응답/간단한 구조
  - 한계: 장기 보관/대용량 로그에 불리, 클러스터링/스토리지 확장 한계
  - 적합: 소/중규모 트래픽, 짧은 메시지 보관, 단일 서비스 중심

- Kafka
  - 장점: 대용량/장기 보관, 높은 처리량, 파티션 기반 확장성
  - 한계: 운영 복잡, 초기 인프라 비용 높음, 클러스터 관리 필요
  - 적합: 다수 서비스 구독, 대규모 이벤트 스트림, 데이터 파이프라인 확장

## Redis Streams → Kafka 전환 시점(섹션별 기준)

1. **트래픽 증가**
   - Redis consumer lag가 지속적으로 증가(피크 이후에도 backlog 누적)
   - 단일 인스턴스 Redis 메모리 사용률이 임계치 근접

2. **메시지 보관 요구 증가**
   - 이벤트 재처리 범위가 “수시간~수일” 단위로 확장 필요
   - audit/telemetry 등 장기 보관 요구 발생

3. **멀티 서비스 구독 증가**
   - 동일 이벤트를 2개 이상 서비스에서 안정적으로 소비
   - 서비스 간 소비 속도 차이로 Redis 처리 병목 발생

4. **운영/관측 요구 증가**
   - topic별 처리량/lag 모니터링과 리플레이가 필수
   - 장애 복구 시 재처리 범위를 명확히 관리해야 함
