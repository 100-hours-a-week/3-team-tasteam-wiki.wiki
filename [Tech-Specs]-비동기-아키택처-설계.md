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
