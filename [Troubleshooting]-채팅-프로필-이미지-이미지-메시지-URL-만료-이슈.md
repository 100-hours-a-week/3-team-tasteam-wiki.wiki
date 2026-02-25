# 채팅 이미지 만료/접근 실패 이슈 – 수정 반영 버전

## 1. 문제 개요

### 1.1 현상

- 채팅 화면에서 프로필 이미지 및 이미지 메시지가 **처음 접속 시에는 정상 표시됨**
- 일정 시간이 지난 후(수 분 ~ 수십 분) 채팅방에 다시 접속하면
    
    **기존 메시지의 프로필 이미지/이미지 메시지가 표시되지 않음**
    
- 브라우저 Network 탭 확인 시 이미지 요청이 **403 Forbidden**

### 1.2 영향 범위

- 채팅 메시지 목록 조회 API
- WebSocket 실시간 메시지 수신 응답
- 이미지 메시지(파일 타입 메시지) 렌더링

---

## 2. 실제 원인 분석 (정정)

### 2.1 Presigned GET URL 만료로 인한 접근 실패

- 채팅 메시지 응답에 포함된 이미지 URL에 다음과 같은 파라미터 존재:

```
X-Amz-Algorithm=AWS4-HMAC-SHA256
X-Amz-Credential=...
X-Amz-Date=...
X-Amz-Expires=300
X-Amz-Signature=...
```

- 이는 AWS S3 Presigned GET URL이며, **유효기간이 있는 임시 다운로드 URL**
- 현재 시스템은 `STORAGE_ACCESS_MODE=presigned` 설정으로 인해
    
    채팅 메시지 조회 시에도 **항상 Presigned URL을 내려주고 있었음**
    
- Presigned URL 만료 이후, 과거 메시지의 이미지 접근 시 403 발생

---

### 2.2 “고쳐진 것처럼 보였던” 착시의 원인

- 채팅방 재입장 시:
    - 메시지 목록 조회 API가 다시 호출됨
    - 이때 Presigned URL이 새로 발급되어 **이미지가 다시 보이는 것처럼 보였음**
- 하지만:
    - 일정 시간 경과 후 동일 현상 반복 발생
    - 구조적으로 문제는 전혀 해결되지 않은 상태

---

### 2.3 Public URL 전환 시 실패한 이유 (버킷 퍼블릭 미오픈)

- 원래 의도:
    - 채팅/프로필 이미지는 **Public URL(영구 접근 가능 URL)** 로 내려보내기
- 실제 문제:
    - S3 버킷이 Public Read 권한이 없는 상태
    - Public URL 방식으로 반환 시 **즉시 403 발생**
- 결과:
    - “Public URL로 바꾸면 해결될 줄 알았으나, 인프라 설정이 받쳐주지 않아 실패”

---

### 2.4 구조적 원인 요약

| 구분 | 현재 구조 |
| --- | --- |
| URL 생성 기준 | `STORAGE_ACCESS_MODE` 환경 변수에 따라 분기 |
| 채팅 이미지 URL | Presigned GET URL |
| 재접속 시 동작 | 새 Presigned URL 발급 → 정상 표시 |
| 일정 시간 후 | Presigned 만료 → 403 발생 |
| Public URL 전환 | 버킷 퍼블릭 미오픈 → 403 발생 |

> 문제의 본질은 “프리사인드 URL 사용” 자체가 아니라
> 
> 
> **채팅 도메인에 적합하지 않은 접근 정책을 그대로 사용하고 있던 구조 설계 문제**였다.
> 

---

## 3. 문제 발생 코드 경로

### 3.1 채팅 메시지 조회 JPQL

```
@Query("""
    select new com.tasteam.domain.chat.dto.ChatMessageQueryDto(
        m.id,
        m.memberId,
        member.nickname,
        member.profileImageUrl,
        m.content,
        m.type,
        m.createdAt
    )
    from ChatMessage m
    left join Member member on member.id = m.memberId
""")
```

- `member.profileImageUrl` 자체가 Presigned URL 컬럼
- 조회 시점에 URL 재생성 로직이 아닌,
    
    **이미 만료 개념이 있는 값을 그대로 응답으로 사용**
    

---

### 3.2 URL 생성 로직의 실제 분기 구조

```
if (storageProperties.isPresignedAccess()) {
returnbuildPresignedGetUrl(storageKey);
}
returnbuildPublicUrl(storageKey);
```

- 개발자는 Public URL로 내려간다고 인지하고 있었으나
    
    실제 운영 환경에서는 `STORAGE_ACCESS_MODE=presigned`로 설정되어
    
    **항상 Presigned GET URL 경로만 타고 있었음**
    

---

## 4. 해결 방향 (현실 반영)

### 4.1 설계 원칙 (유지)

- Presigned URL: 업로드 / 단기 다운로드 용도
- 채팅 메시지 / 프로필 이미지 / 과거 기록 조회:
    - **만료되지 않는 접근 방식 필요**

---

### 4.2 현실적인 개선 전략 (2안 중 택1)

### ✅ 안 A (권장 – 운영 구조에 맞음)

**채팅/프로필 이미지는 전용 Presigned GET 재발급 API 사용**

- 채팅 메시지 응답에는:
    - fileUuid / storageKey만 전달
- 프론트:
    - 화면 렌더링 시 Presigned GET URL 요청
- 장점:
    - S3 퍼블릭 미오픈 유지 가능 (보안 유지)
    - 만료 문제 구조적으로 해결
- 단점:
    - 이미지 로딩 시 API 호출 추가

---

### ✅ 안 B (정석 – 인프라 가능 시)

**S3 버킷 Public Read + CloudFront 적용 → Public URL 고정**

- S3 or CDN을 Public Read로 설정
- FileService는 Public URL만 반환
- 장점:
    - 가장 단순한 구조
    - 캐싱/CDN 최적화 가능
- 단점:
    - 보안 정책, 인프라 팀 협의 필요

---

## 5. 적용 대상 범위

- 채팅 메시지 조회 API
- WebSocket 실시간 메시지 응답
- 이미지 메시지(File 타입 메시지) URL 생성 정책
- 프로필 이미지 URL 생성 정책

---

## 6. 기대 효과

| 항목 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 재접속 시 이미지 표시 | ❌ 실패 | ✅ 정상 |
| Presigned 만료 이슈 | 반복 발생 | 제거 |
| URL 정책 인지 | 혼동 | 명확 |
| 인프라 제약 반영 | ❌ 무시 | ✅ 반영 |
| 구조 안정성 | 낮음 | 높음 |

---

## 7. 회고 / 배운 점 (간단 요약)

- “Public URL로 준다”는 **코드만 보고 믿으면 안 되고, 실제 런타임 설정(`STORAGE_ACCESS_MODE`)까지 봐야 한다.**
- Presigned URL은 채팅 로그 같은 **과거 데이터 조회 UX와 구조적으로 맞지 않는다.**
- 파일 접근 정책은 **도메인 특성 + 인프라 정책을 함께 고려해서 설계해야 한다.**
- “겉으로 고쳐진 것처럼 보이는 현상”은 구조적 문제를 가리기 쉽다 → 재현 조건으로 반드시 검증해야 한다.