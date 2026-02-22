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

## 2. 원인 분석

### 2.1 Presigned URL 사용으로 인한 만료 문제

- 채팅 메시지 응답에 포함된 이미지 URL에 다음과 같은 파라미터 존재:

```
X-Amz-Algorithm=AWS4-HMAC-SHA256
X-Amz-Credential=...
X-Amz-Date=...
X-Amz-Expires=300
X-Amz-Signature=...
```

- 이는 AWS S3 Presigned URL로, **유효기간이 있는 임시 접근 URL**
- Presigned URL은 업로드 또는 단기 다운로드 용도로만 적합
- 채팅 메시지와 같이 “과거 기록을 장기간 재조회”하는 데이터에 사용 시
    
    URL 만료 이후 이미지 접근 불가 문제 발생
    

---

### 2.2 도메인별 이미지 URL 생성 정책 불일치

### 정상 동작 (그룹/음식점 이미지)

- 그룹/음식점 이미지 조회 시:
    - DB에는 파일 식별자(storageKey, fileUuid)만 저장
    - 조회 시점에 서버에서 `buildPublicUrl(storageKey)` 방식으로
        
        **영구 접근 가능한 Public URL 생성**
        
- 결과적으로:
    - 다시 접속해도 항상 이미지 정상 표시

### 문제 발생 (채팅/프로필 이미지)

- 채팅 메시지 조회 JPQL에서 다음 컬럼 직접 사용:

```
member.profileImageUrl
```

- 해당 컬럼에는 Presigned URL이 저장되어 있었음
- ChatMessageQueryDto → ChatMessageItemResponse → FE로 그대로 전달됨
- URL 생성 정책이 “채팅 조회 경로”와 “도메인 이미지 조회 경로”에서 서로 달랐음

---

### 2.3 구조적 원인 요약

| 구분 | 그룹/음식점 이미지 | 채팅/프로필 이미지 |
| --- | --- | --- |
| URL 생성 정책 | storageKey → public URL | Presigned URL 그대로 사용 |
| URL 만료 | 없음 | 있음 |
| 다시 접속 시 | 정상 표시 | 이미지 깨짐 |

> 동일한 파일 시스템(S3)을 사용하고 있었으나,
> 
> 
> **조회 경로별 URL 생성 정책이 서로 달라 UX 차이가 발생**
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

## 4. 해결 방향

### 4.1 설계 원칙

- Presigned URL은 **업로드/임시 접근 용도에만 사용**
- 채팅 메시지, 프로필 이미지, 이미지 메시지 조회 응답에는
    
    **만료되지 않는 Public URL만 사용**
    
- URL 생성 정책을 단일화하여 도메인별 편차 제거

---

### 4.2 구조 변경 방향

### 변경 전

- JPQL 단계에서 URL 생성 또는 Presigned URL 컬럼 직접 사용
- Service 계층에서 URL 정책 변경 불가
- 조회 경로별 URL 정책 불일치

### 변경 후

- JPQL / Query DTO:
    - 원천 데이터만 조회 (id, memberId, content, createdAt 등)
        
        ```java
        @Query("""
        		select new com.tasteam.domain.chat.dto.ChatMessageQueryDto(
        			m.id,
        			m.memberId,
        			member.nickname,
        			m.content,
        			m.type,
        			m.createdAt
        		)
        		from ChatMessage m
        		left join Member member on member.id = m.memberId
        		where m.chatRoomId = :chatRoomId
        		and m.deletedAt is null
        		and (:cursorId is null or m.id < :cursorId)
        		order by m.id desc
        		""")
        ```
        
    - URL 필드 제거
- Service:
    - memberId 목록 수집
    - `fileService.getPrimaryDomainImageUrlMap(DomainType.MEMBER, memberIds)` 호출
    - fileUuid/storageKey 기반 public URL 생성
- Response DTO:
    - Service에서 생성한 public URL을 주입

> **“쿼리 DTO + FileService URL 생성 결과를 Service에서 합쳐 최종 응답 DTO 생성”**
> 

---

## 5. 적용 대상 범위

- 채팅 메시지 조회 API
- WebSocket 실시간 메시지 응답
- 이미지 메시지(File 타입 메시지) URL 생성 경로

---

## 6. 기대 효과

| 항목 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 재접속 시 이미지 표시 | ❌ 실패 | ✅ 정상 |
| URL 만료 이슈 | 발생 | 제거 |
| 도메인별 정책 | 불일치 | 통일 |
| CDN 캐시 활용 | 불가 | 가능 |
| 장기 유지보수 | 혼란 | 단순화 |

---

## 7. 회고 / 배운 점

- Presigned URL은 “임시 접근 티켓”이며,
    
    영구 데이터(채팅 기록, 프로필 이미지)에 직접 포함하면 구조적으로 문제가 발생한다.
    
- 이미지 URL 생성 정책은 도메인/기능별로 흩어지기 쉽기 때문에
    
    **단일 서비스(FileService)로 책임을 모으는 구조가 유지보수에 유리하다.**
    
- 조회 계층(JPQL/Repository)에서 표현 정책(URL 생성)을 포함시키면
    
    이후 정책 변경 시 수정 범위가 커지고, 도메인 간 일관성이 깨지기 쉽다.