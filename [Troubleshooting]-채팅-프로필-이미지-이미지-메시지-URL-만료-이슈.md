---

# 채팅 이미지 만료/접근 실패 이슈 트러블슈팅 

## 1. 문제 개요

### 1.1 현상

- 채팅 화면에서 프로필 이미지 및 이미지 메시지가 **처음 접속 시에는 정상 표시됨**
- 일정 시간이 지난 후(수 분 ~ 수십 분) 채팅방에 다시 접속하면
    
    **기존 메시지의 프로필 이미지/이미지 메시지가 표시되지 않음**
    
- 브라우저 Network 탭 확인 시 이미지 요청이 **403 Forbidden 발생**

### 1.2 영향 범위

- 채팅 메시지 목록 조회 API
- WebSocket 실시간 메시지 수신 시 포함되는 프로필 이미지 URL
- 이미지 메시지(파일 타입 메시지) 렌더링

---

## 2. 원인 분석

### 2.1 Presigned GET URL 사용으로 인한 만료 문제

- 채팅 메시지 응답에 포함된 이미지 URL에 다음과 같은 파라미터가 포함되어 있었음:

```
X-Amz-Algorithm=AWS4-HMAC-SHA256
X-Amz-Credential=...
X-Amz-Date=...
X-Amz-Expires=300
X-Amz-Signature=...
```

- 이는 AWS S3 Presigned GET URL로, **유효기간이 있는 임시 접근 URL**
- 기존 인식과 달리, 채팅/프로필 이미지 URL은 Public URL이 아니라
    
    `STORAGE_ACCESS_MODE` 설정에 따라 Presigned URL 또는 Public URL로 분기되는 구조였음
    
- 현재 운영 환경에서는 `STORAGE_ACCESS_MODE=presigned`로 설정되어 있어
    
    채팅 메시지 조회 시 **항상 Presigned GET URL이 내려가고 있었음**
    
- Presigned URL 만료 이후에는 과거 메시지의 이미지 접근이 불가능해지며 403 발생

---

### 2.2 “문제가 고쳐진 것처럼 보였던” 원인

- 채팅방에 재입장할 때마다 메시지 목록 조회 API가 다시 호출됨
- 이 과정에서 Presigned GET URL이 새로 발급되어
    
    **일시적으로 이미지가 다시 정상 표시되는 현상이 발생**
    
- 그러나 일정 시간이 지나 Presigned URL이 만료되면
    
    동일한 문제가 다시 반복적으로 발생하는 구조였음
    

---

### 2.3 Public URL 전환 시 즉시 실패한 이유

- 원래 의도:
    - 채팅/프로필 이미지는 **만료되지 않는 Public URL로 제공**
- 실제 상황:
    - S3 버킷이 Public Read 권한이 없는 상태
    - Public URL 방식으로 반환 시 즉시 403 Forbidden 발생
- 즉, 애플리케이션 설계와 인프라 보안 정책 간 전제가 맞지 않아
    
    Public URL 방식으로는 바로 전환할 수 없는 상태였음
    

---

### 2.4 구조적 원인 요약

| 구분 | 현재 구조 |
| --- | --- |
| URL 생성 기준 | `STORAGE_ACCESS_MODE` 환경 변수에 따라 Presigned/Public 분기 |
| 채팅/프로필 이미지 URL | Presigned GET URL |
| 재접속 시 동작 | Presigned GET URL 재발급으로 일시적 정상 |
| 일정 시간 후 | Presigned 만료 → 403 |
| Public URL 전환 | S3 퍼블릭 미오픈으로 즉시 403 |

> 문제의 본질은 Presigned URL 사용 자체가 아니라,
> 
> 
> **채팅 도메인의 특성과 맞지 않는 접근 정책을 그대로 적용한 구조적 설계 오류**였다.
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

- `member.profileImageUrl` 컬럼 자체가
    
    Presigned GET URL이 저장되는 구조였음
    
- 조회 시점에 URL을 재생성하는 구조가 아니라
    
    **만료 개념이 있는 값을 그대로 응답에 포함하는 구조**
    

---

### 3.2 채팅 서비스 응답 생성

```
.map(item ->newChatMessageItemResponse(
item.id(),
item.memberId(),
item.memberNickname(),
item.memberProfileImageUrl(),// Presigned GET URL 그대로 전달
item.content(),
item.messageType(),
item.createdAt()
))
```

- 서비스 계층에서 URL 정책을 제어할 수 없고
    
    조회된 값을 그대로 응답 DTO에 전달하고 있었음
    

---

## 4. 해결 방향

### 4.1 설계 원칙

- Presigned URL은 업로드 및 단기 다운로드 용도로만 사용한다.
- 채팅 메시지, 프로필 이미지, 이미지 메시지와 같이
    
    “과거 기록을 반복 조회하는 도메인”에는
    
    만료되지 않는 접근 방식 또는 재발급 구조를 사용한다.
    
- 파일 접근 정책은 애플리케이션 코드뿐 아니라
    
    S3 버킷 퍼블릭 설정, CDN 구성 등 인프라 전제 조건까지 포함해 설계한다.
    

---

### 4.2 구조 변경 방향

### 변경 전

- URL 생성 정책이 `STORAGE_ACCESS_MODE` 설정에 암묵적으로 종속됨
- JPQL 단계에서 URL 컬럼을 직접 조회
- 서비스 계층에서 접근 정책을 제어하기 어려운 구조

### 변경 후 (방향)

- JPQL / Query DTO:
    - URL이 아닌 원천 데이터(fileUuid, storageKey 등)만 조회
- Service:
    - 도메인 특성(채팅/프로필)에 맞는 URL 생성 정책을 명시적으로 적용
- Response DTO:
    - Service에서 생성한 URL을 주입하여 응답

---

## 5. 적용 대상 범위

- 채팅 메시지 조회 API
- WebSocket 실시간 메시지 응답
- 이미지 메시지(File 타입 메시지) URL 생성 경로
- 프로필 이미지 URL 생성 정책

---

## 6. 기대 효과

| 항목 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 재접속 시 이미지 표시 | Presigned 만료로 403 발생 | 접근 정책 정비로 정상 표시 |
| URL 정책 인식 | 환경 변수에 암묵 의존 | 도메인 기준으로 명시화 |
| 운영 환경 반영 | 코드 기준 판단 | 인프라 설정까지 포함한 설계 |
| UX 안정성 | 시간 경과 시 이미지 깨짐 | 시간 경과와 무관하게 안정적 |
| 유지보수성 | 정책 파편화 | 정책 일원화 |
- 시간 경과에 따라 이미지가 깨지는 UX 문제가 제거된다.
- 환경 변수 설정 변경으로 인해 동작이 달라지는 문제를 사전에 방지할 수 있다.
- 채팅/프로필 이미지 접근 정책이 명확해져 유지보수와 운영 안정성이 개선된다.

---

## 7. 회고 / 배운 점

- “Public URL을 내려준다”는 인식은 코드만 보고 판단한 착각이었고,
    
    실제 동작은 `STORAGE_ACCESS_MODE` 환경 변수 설정에 의해 결정되고 있었다.
    
- Presigned URL은 임시 접근을 위한 수단이므로,
    
    채팅 로그와 같이 과거 데이터를 반복 조회하는 도메인에는 구조적으로 부적합하다.
    
- 애플리케이션 레벨의 설계만으로는 파일 접근 정책을 완결할 수 없으며,
    
    인프라 보안 정책(S3 퍼블릭 오픈 여부, CDN 구성 등)을 함께 고려해야 한다.
    
- 재접속 시 “정상 동작하는 것처럼 보이는 현상”은
    
    구조적 문제가 해결되었다는 증거가 아니며,
    
    시간 경과 후 재현 여부까지 확인하는 검증이 필요하다.
    
- 파일 접근 정책은 도메인 특성과 보안 요구사항을 함께 고려해
    
    단일한 원칙으로 정리해두는 것이 장기 유지보수에 유리하다.
    

---