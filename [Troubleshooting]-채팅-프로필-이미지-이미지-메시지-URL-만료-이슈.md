---

# 채팅 이미지 만료 이슈 – 내용 정정본

## 1. 문제 개요

### 1.1 현상

- 채팅 화면에서 프로필 이미지 및 이미지 메시지가 **처음 접속 시에는 정상 표시됨**
- 일정 시간이 지난 후(수 분 ~ 수십 분) 채팅방에 다시 접속하면
    
    **기존 메시지의 프로필 이미지/이미지 메시지가 표시되지 않음**
    
- 브라우저 Network 탭 확인 시 이미지 요청이 403 Forbidden 발생

### 1.2 영향 범위

- 채팅 메시지 목록 조회 API
- WebSocket 실시간 메시지 수신 시 포함되는 프로필 이미지 URL
- 이미지 메시지(파일 타입 메시지) 렌더링

---

## 2. 원인 분석 (정정)

### 2.1 Presigned URL 사용으로 인한 만료 문제 (정정)

- 채팅 메시지 응답에 포함된 이미지 URL에는 Presigned GET URL 파라미터가 포함됨

```
X-Amz-Algorithm=AWS4-HMAC-SHA256
X-Amz-Credential=...
X-Amz-Date=...
X-Amz-Expires=300
X-Amz-Signature=...
```

- 이는 **AWS S3 Presigned GET URL**로, 유효기간이 있는 임시 접근 URL
- 기존 문서에서는 “채팅/프로필 이미지는 Public URL로 내려간다”고 가정했으나,
    
    실제로는 `STORAGE_ACCESS_MODE` 설정에 따라 URL 생성 로직이 분기되고 있었음
    
- 현재 운영 환경에서는 `STORAGE_ACCESS_MODE=presigned` 설정으로 인해
    
    채팅 메시지 및 프로필 이미지 URL이 **항상 Presigned GET URL로 반환되고 있었음**
    
- Presigned URL 만료 이후에는 기존 메시지의 이미지 접근이 불가능해지며 403 발생

---

### 2.2 도메인별 이미지 URL 생성 정책 불일치 (정정)

### 정상 동작 (그룹/음식점 이미지)

- 그룹/음식점 이미지 조회 시:
    - DB에는 파일 식별자(storageKey, fileUuid)만 저장
    - 조회 시점에 서버에서 URL 생성 로직을 거쳐 반환
    - 다만, 이 역시 **Public URL로 고정된 구조가 아니라**
        
        `STORAGE_ACCESS_MODE` 설정에 따라 Presigned/Public URL이 분기됨
        

### 문제 발생 (채팅/프로필 이미지)

- 채팅 메시지 조회 JPQL에서 다음 컬럼 직접 사용:

```
member.profileImageUrl
```

- 해당 컬럼 값 또한 `STORAGE_ACCESS_MODE=presigned` 설정 하에서
    
    Presigned GET URL이 저장·반환되고 있었음
    
- 결과적으로 채팅 조회 경로에서는
    
    Presigned URL이 만료되면 이미지 접근이 불가능해지는 구조
    

---

### 2.3 구조적 원인 요약 (정정)

| 구분 | 그룹/음식점 이미지 | 채팅/프로필 이미지 |
| --- | --- | --- |
| URL 생성 정책 | `STORAGE_ACCESS_MODE`에 따라 Presigned/Public 분기 | 동일 |
| URL 만료 | Presigned 모드 시 발생 | Presigned 모드 시 발생 |
| 다시 접속 시 | Presigned 재발급으로 정상 표시 | Presigned 재발급으로 정상 표시 |
| 근본 원인 | 접근 정책이 도메인 특성과 맞지 않음 | 동일 |

> 동일한 파일 시스템(S3)을 사용하고 있으며,
> 
> 
> **문제의 본질은 “채팅 도메인에 Presigned 접근 정책을 그대로 적용한 구조적 설계 오류”였다.**
> 

---

## 3. 문제 발생 코드 경로 (정정 없음)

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
    ...
""")
```

- Presigned URL이 저장된 `member.profileImageUrl` 컬럼을 직접 사용

### 3.2 채팅 서비스 응답 생성

```
.map(item ->newChatMessageItemResponse(
item.id(),
item.memberId(),
item.memberNickname(),
item.memberProfileImageUrl(),// Presigned URL 그대로 전달
item.content(),
item.messageType(),
item.createdAt()
))
```

---

## 4. 해결 방향 (정정)

### 4.1 설계 원칙 (정정)

- Presigned URL은 업로드/단기 다운로드 용도로 적합
- 채팅 메시지, 프로필 이미지, 이미지 메시지 조회 응답에는
    
    **도메인 특성에 맞는 접근 정책(영구 접근 또는 재발급 구조)을 사용해야 함**
    
- 단, Public URL 사용 시에는 **S3 버킷 퍼블릭 오픈 또는 CDN 구성 등 인프라 전제 조건이 충족되어야 함**

---

## 5. 기대 효과 / 6. 회고

(기존 내용 그대로 사용 가능 – 사실 오류 없음)

---

### ✔ 핵심적으로 고친 포인트 요약

- ❌ “우리는 Public URL로 내려가고 있다”
- ✅ “`STORAGE_ACCESS_MODE=presigned` 때문에 실제로는 계속 Presigned GET URL이 내려가고 있었다”
- ❌ “재접속 시에도 이미지가 깨진다”
- ✅ “재접속 시 새 Presigned URL이 발급되어 일시적으로 정상처럼 보였을 뿐이다”
- ❌ “Public URL로 바꾸면 바로 해결”
- ✅ “Public URL은 S3 퍼블릭 오픈/CloudFront 전제 없으면 즉시 403”