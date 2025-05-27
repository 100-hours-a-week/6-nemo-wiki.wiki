# User(회원) 도메인

## 📝 [노션 페이지 바로가기](https://www.notion.so/User-1e1e6294970680f48970da7f7cafef2f)

# **배경 (Background)**

- **프로젝트 목표 (Objective):** 로그인/회원가입 기능을 구현하고 내 정보를 관리할 수 있다.
    - **핵심 결과 (Key Result) 1:** 카카오 간편 로그인을 통해 불편함을 최소화합니다.
    - **핵심 결과 (Key Result) 2:** 모임/일정에 대한 알림들을 카카오톡으로 받을 수 있습니다.
- **가설 (Hypothesis):**
    - 개인화된 서비스를 제공함으로써 모임에 대한 일정 관리를 더욱 쉽게 할 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

- 간편 로그인은 카카오톡으로만 가능합니다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트를 어떻게 구현할 것인지 구체적인 기술 계획을 담습니다.
- API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
- 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## **데이터베이스 스키마 (ERD)**

- 모임 관련 주요 테이블 및 관계 정의합니다.

![image.png](attachment:36214f90-ebc2-4910-9d51-122a682bfc54:image.png)

## 테이블 상세

- `users`: 회원 정보 (이메일, 닉네임, 프로필 이미지, 가입일, 가입 경로)

![image.png](attachment:f01deb15-4808-41a3-8539-cbb2e58e1c97:cb2ed91e-ecca-4647-acd2-6c086c4967c0.png)

```sql
CREATE TABLE users (
    id                  BIGINT              AUTO_INCREMENT PRIMARY KEY             COMMENT '회원 식별 ID',
    provider            VARCHAR(20)      NOT NULL                               COMMENT 'OAuth 제공자',
    provider_id         VARCHAR(50)      NOT NULL                               COMMENT 'OAuth ID',
    email               VARCHAR(255)     NOT NULL                               COMMENT '회원 이메일',
    nickname            VARCHAR(30)      NOT NULL                               COMMENT '회원 닉네임',
    profile_image_url   VARCHAR(512)     NOT NULL                               COMMENT '프로필 이미지',
		status              ENUM('ACTIVE', 'WITHDRAWN') NOT NULL DEFAULT 'ACTIVE'   COMMENT '상태',
    created_at          DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP     COMMENT '가입일',
    updated_at          TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP
																									ON UPDATE CURRENT_TIMESTAMP   COMMENT '업데이트일',
		deleted_at          DATETIME                  DEFAULT CURRENT_TIMESTAMP 
																										ON UPDATE CURRENT_TIMESTAMP COMMENT '탈퇴일',
																						
	  UNIQUE KEY idx_user_email (email)
)
```

`user_tokens`: 회원 토큰

![image.png](attachment:860ca06b-58f6-454c-b85c-e15bd35b23f5:image.png)

```sql
CREATE TABLE user_tokens (
    id                BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '토큰 식별 ID',

    user_id           BIGINT          NOT NULL COMMENT '회원 ID',
    provider          VARCHAR(20)     NOT NULL COMMENT '회원 로그인 경로',
    refresh_token     VARCHAR(255)    NOT NULL COMMENT 'Refresh 토큰',
    device_info       VARCHAR(255)    NOT NULL COMMENT 'OS 정보',
    is_revoked        BOOLEAN         NOT NULL COMMENT '토큰 유효성 / 로그인 or 로그아웃',
    expires_at        DATETIME        NOT NULL COMMENT 'Refresh 토큰 만료시각',
    created_at        TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성일',
    updated_at        TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '업데이트일시',

    UNIQUE KEY idx_refresh_token (refresh_token),
    KEY        idx_expires_at (expires_at),
    KEY        idx_user_id (user_id),

    CONSTRAINT fk_users_tokens_user_id
        FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE
);
```

## 주요 API 목록

1. `POST /auth/kakao/callback?code=인가코드` - 로그인
2. `POST /api/v1/auth/token/refresh` - access token 재발행
3. `PUT /api/v2/users/profile-image/me` - 프로필 이미지 변경
4. `GET /api/v2/users/{userId}/mypage` - 마이페이지 조회
5. `DELETE /api/v2/users/logout` - 로그아웃

---

## **로그인 API**

### API 명세

- **엔드포인트:** `POST /auth/kakao/callback?code=인가코드`
- **request:** code (인가 코드)
- **권한:** 없음.
- **Content-Type:** `application/json`

### 동작 방식 요약

- 카카오 로그인 성공
- 카카오에서 보낸 응답 확인
    - code 파라미터 반환 시 service logic 수행
    - error 파라미터 반환 시 `KAKAO_AUTH_ERROR` 예외 반환
- code로 카카오에 access/refresh token 요청
- access token으로 카카오에 userInfo 요청
- user 조회
    - 비회원일 경우 DB 저장 후 불러오기
    - 회원일 경우 바로 불러오기
- 서비스 내 access/refresh token 생성
    - refresh token은 httpOnly cookie에 저장
- OAuth 로그인 완료 후 프론트엔드로 리디렉션

### 동작 방식 상세

프론트로부터 요청 (Request Body) 받음

```json
{
  "name": "프론트엔드 마스터 스터디",
  "goal": "React와 TypeScript를 활용한 웹 프론트엔드 개발 역량 향상",
  "category": "IT_DEVELOPMENT",
  "period": "3개월",
  "isPlanCreated": true
}
```

### **1. 카카오에서 보낸 응답 확인**

- 클라이언트가 카카오 로그인을 시도하면, 카카오는 `redirect_uri`로 인가 코드 or 에러를 쿼리파라미터로 포함시켜 리디렉션한다.
- Controller에서는 다음을 먼저 수행한다:
    - `error` 파라미터가 있으면 `KAKAO_AUTH_ERROR` 예외 반환
    - `code` 파라미터가 없으면 `CODE_MISSING` 예외 반환
- 인가 코드가 존재하는 경우에만 service 로직으로 넘긴다.

---

### **2. Service: loginWithKakao(code)**

→ 전체 로그인 로직의 핵심. 다음 7단계로 구성됨.

---

### **(1) 인가코드로 카카오에 access/refresh token 요청하기**

- 카카오의 인증 서버(`https://kauth.kakao.com/oauth/token`)에 인가 코드를 전달하고 access token, refresh token을 요청한다.
- 이 과정에서 발생 가능한 에러는 다음과 같이 매핑한다:
    - 400 Bad Request → `INVALID_CODE`: 잘못된 인가 코드
    - 401 Unauthorized → `INVALID_CLIENT`: 잘못된 client_id
    - 500 Internal Server Error → `CONNECTION_ERROR`: 카카오 서버 문제

---

### **(2) access token으로 카카오에 userInfo 요청**

- 받은 access token으로 카카오 사용자 정보 API(`https://kapi.kakao.com/v2/user/me`)에 요청을 보낸다.
- 여기서도 동일하게 에러 매핑을 수행한다:
    - 400 → `INVALID_CODE`: 만료되거나 잘못된 토큰
    - 401 → `INVALID_CLIENT`: 클라이언트 인증 실패
    - 500 → `CONNECTION_ERROR`

---

### **(3) User가 회원인지 비회원인지 확인**

- 응답받은 카카오 사용자 정보를 바탕으로 기존 사용자인지 확인한다.
- `provider`, `providerId` 기준으로 기존 유저 존재 여부 확인
    - 이미 DB에 존재하면 해당 유저를 반환한다.
    - 존재하지 않으면 DB에 저장한 뒤 반환한다.
        - `EMAIL` 없는 경우 → `INVALID_USER_RESPONSE` 에러 발생
        - `NICKNAME` 없는 경우 → `INVALID_USER_RESPONSE` 에러 발생
        - `profileImageUrl`:
            - 기본 이미지면 그대로 사용
            - 존재하면 S3에 업로드
                - 경로: `users/%d/profile_%s.jpg`
                - 실패 시 `S3_UPLOAD_FAILED` 예외 발생

---

### **(4) 서비스 내 access token 생성**

- 자체 JWT access token 생성
    - JwtProvider의 createToken 호출
        - claims에 userId 추가
        - Date (현재 시간), validity(유효 시간)를 합쳐서 expiry(만료 시간) 생성
        - HS256으로 서명 secretKey는 Base64 인코딩
- access token 만료 시간 = `90000` → 15분

---

### **(5) 서비스 내 refresh token 생성**

- 자체 JWT refresh token 생성
    - 위의 방식과 동일, 유효시간만 변경
- refresh token 유효기간 = `604800000` → 7일

---

### (6) Refresh Token 쿠키로 저장

- HttpOnly 쿠키로 리프레시 토큰 전달

---

### **(7) OAuth 로그인 완료 후 프론트엔드로 리디렉션**

- redirect → `https://dev.nemo.ai.kr/login`
- 응답 (Response Body):
    
    ```json
    Cookie: refresh_token
     
    {
      "code":200,
      "message":"요청이 성공적으로 처리되었습니다.",
      "data": {
                "accessToken":"eyJhbG~~",
                "user": {
                         "userId":10,
                         "nickname":"김대훈",
                         "profileImageUrl": "http://k.kakaocdn.net/dn/cG019Z/btsglODq6UY/t6V40gWSbFCInMHAvFjKf1/img_640x640.jpg"
                        }
              }
    }
    ```
    

---

### **access token 재발행 API**

### API 명세

- **엔드포인트:** `POST /api/v1/auth/token/refresh`
- **request:** cookie ( refresh token )
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 전달된 refresh token의 유효성 검증
- access token 재생성
- 프론트엔드에 반환

### 동작 방식 상세

- 전달된 refresh token의 유효성 검증 
→형식, 서명, 만료 여부, DB 내 존재 여부 확인
    - 유효한 경우:
        - 새 access token 생성
        - access token 만료 시간과 함께 반환
    - 유효하지 않은 경우
        1. refresh token이 없음
            - `400 Bad Request` 예외 발생
            - 클라이언트는 재로그인 유도 필요
        2. refresh token이 만료되었거나 위조된 경우(is_revoked = true):
            - `401 Unauthorized` 예외 발생
            - 클라이언트는 재로그인 유도 필요
- access token 재생성
- 프론트엔드에 반환
    - 응답:
        
        ```json
        {
            "code": 200,
            "message": "요청이 성공적으로 처리되었습니다.",
            "data": {
                "accessToken": "eyJhbGciOiJIUzI1NiJ4eH5hztag----",
                "accessTokenExpiresIn": 90000
            }
        }
        ```
        

---

### **사용자 프로필 이미지 변경 API**

### API 명세

- **엔드포인트:** `PUT /api/v2/users/profile-image/me`
- **request:** header: access token, body: 변경할 image url
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- access token 유효성 검사
- userId 검증
- 이미지 S3에 저장
- DB에 저장 후 프론트엔드에 반환

### 동작 방식 상세

- Access Token가 만료되었는지 확인
    
    ### **JwtAuthenticationFilter (필터)**
    
    - `Authorization` 헤더에서 토큰 추출 (`resolveToken`)
    - `token == null` → 필터 통과는 시키되, 인증 없이 진행 (`SecurityContext`에 아무것도 안 넣음)
    - `token != null` → 검증 (`validateToken`)
        - 서명 유효성, 만료 체크, blacklist 여부 등
        - 실패 시 인증 없이 통과 or 예외 발생
    - 성공 시 `SecurityContextHolder`에 `Authentication` 설정
    - 만료됐을 경우 `401 Unauthorized` 예외 발생
- @AuthenticationPrincipal 로 UserId 가져오기
- 해당 사용자 ID로 DB에서 사용자 실제 존재하는지 탈퇴
    - 존재하지 않을 경우 `404 Not Found` 예외 발생
    - 탈퇴했을 경우 `403 Forbidden` 예외 발생
- 전달받은 `profileImageUrl`을 S3에 저장
    - 실패 시 500 error → 이미지 업로드에 실패했습니다.
- 저장한`profileImageUrl`을 DB에 갱신
    - 기존 이미지가 있을 경우 덮어씀
- 변경된 프로필 이미지 정보 저장 후 프론트엔드에 반환
    - 응답 :
        
        ```json
        {
          "code": 200,
          "message": "프로필 이미지가 성공적으로 변경되었습니다.",
          "data": {
            "userId": 10,
            "profileImageUrl": "https://storage.googleapis.com/my-bucket/profile/user123.jpg"
          }
        }
        ```
        

---

### **마이페이지 조회 API**

### API 명세

- **엔드포인트:** `GET /api/v2/users/{userId}/mypage`
- **request:** header: access token
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- access token 유효성 검사
- userId 검증
- 회원 정보 조회 및 프론트엔드에 반환

### 동작 방식 상세

- Access Token가 만료되었는지 확인
    - 위와 동일
- @AuthenticationPrincipal 로 UserId 가져오기
- 해당 사용자 ID로 DB에서 사용자 실제 존재하는지 탈퇴
    - 존재하지 않을 경우 `404 Not Found` 예외 발생
    - 탈퇴했을 경우 `403 Forbidden` 예외 발생
- 요청된 `{userId}`와 토큰의 userId가 일치하는지 검증
    - 불일치 시 `403 Forbidden` 반환
- 해당 사용자 정보 조회
    - 기본 프로필 정보 (이메일, 닉네임, 프로필 이미지, 가입 날짜)
- 회원정보 프론트엔드에 반환
    - 응답 :
        
        ```json
        {
          "code": 200,
          "message": "요청이 성공적으로 처리되었습니다.",
          "data": {
            "userId": 10,
            "NickName": "daniel",
            "profileImageUrl": "https://storage.googleapis.com/my-bucket/profile/user123.jpg"
          }
        }
        ```
        

---

### **로그아웃 API**

### API 명세

- **엔드포인트:** `DELETE /api/v2/users/logout`
- **request:** header: access token
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- access token 유효성 검사
- userId 검증
- access Token 무효화
- refresh token 삭제 및 isRevoked = true

### 동작 방식 상세

- Access Token가 만료되었는지 확인
    - 위와 동일
- @AuthenticationPrincipal 로 UserId 가져오기
- 해당 사용자 ID로 DB에서 사용자 실제 존재하는지 탈퇴
    - 존재하지 않을 경우 `404 Not Found` 예외 발생
    - 탈퇴했을 경우 `403 Forbidden` 예외 발생
- **Access Token 블랙리스트 등록 (Redis 사용 시)**
    - Redis에 `accessToken` 값을 key로 하여 저장
    - TTL(Time To Live)은 토큰의 남은 만료 시간만큼 설정
- **관련 Refresh Token 무효화**
    - DB 일 경우
        - `revoked=true` 처리
    - Redis일 경우
        - `userId` 기준으로 저장된 Refresh Token을 찾아 삭제
- **프론트엔드에 응답 반환**
    - 응답
    
    ```json
    {
      "code": 200,
      "message": "요청이 성공적으로 처리되었습니다.",
      "data": null
    }
    ```
    

---

## **사용 기술 (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

- **Backend**: Java 21 / Spring Boot 3.4.5, Spring Security
- **Database**: MySQL 8.0.36 / (redis)
- Cache: Redis → 추후 토큰 관리
- **Storage**: AWS S3 (사용자 프로필 이미지 저장)

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

- **권한 검증**:
    - 카카오 로그인을 성공해야 인가 코드 발급 가능.

# **용어 정의 (Glossary) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

- 회원 상태 (User Status)
    - `ACTIVE`: 활성화
    - `WITHDRAWN`: 탈퇴