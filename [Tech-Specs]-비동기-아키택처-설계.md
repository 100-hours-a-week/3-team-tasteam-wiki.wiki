# 비동기 아키텍처 초안 (1) 비동기 작업 후보

## Main (우선 분리 대상)

1. 알림 발송(푸시/이메일/앱내)
   - 이벤트: `NotificationRequested`
   - 이유: 외부 벤더 의존/지연/재시도 필요, 사용자 응답 경로에서 분리

2. 리뷰 생성/수정/삭제 후속 처리
   - 이벤트: `ReviewCreated`, `ReviewUpdated`, `ReviewDeleted`
   - 이유: 검색 인덱스 갱신, 키워드/AI 분석, 알림 발송 등 다중 후속 작업

3. 회원 탈퇴 후속 처리
   - 이벤트: `MemberWithdrawn`
   - 이유: 토큰 무효화, 연관 데이터 정리/비활성화, 감사 로그 기록

4. 그룹 가입/탈퇴 후속 처리
   - 이벤트: `GroupJoined`, `GroupLeft`, `SubgroupJoined`, `SubgroupLeft`
   - 이유: 멤버 카운트 집계, 알림, 캐시 갱신

5. 검색 인덱스 갱신
   - 이벤트: `RestaurantUpdated`, `GroupUpdated`, `ReviewCreated`
   - 이유: 쓰기/조회 경로 분리 필요, 인덱스 갱신 지연 허용

## Sub (후순위 분리 대상)

1. 이미지 업로드 후속 처리
   - 이벤트: `ImageUploaded`
   - 이유: 썸네일 생성, 메타 검증, CDN 동기화

2. 채팅 메시지 저장 후 fan-out 처리
   - 이벤트: `ChatMessageCreated`
   - 이유: 읽음 상태/알림/푸시 분리, Redis Stream 소비자 처리

3. 최근 검색어/통계 집계
   - 이벤트: `SearchQueried`, `SearchClicked`
   - 이유: telemetry/추천 학습용, 사용자 응답에 영향 적음

4. 감사/운영 로그 적재
   - 이벤트: `AuditLogRequested`
   - 이유: 운영/보안 목적의 비동기 적재

5. 하위그룹 찜 집계
   - 이벤트: `SubgroupFavoriteAdded`, `SubgroupFavoriteRemoved`
   - 이유: 통계/추천 피처 업데이트용
