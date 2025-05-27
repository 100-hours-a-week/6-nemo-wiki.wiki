# Group(모임) 도메인

## 📝 [노션 페이지 바로가기](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949)

# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자가 관심 있는 주제로 모임을 쉽게 생성하고 참여할 수 있도록 하여, 플랫폼 내 지속적인 활동과 커뮤니티 형성을 유도한다.
    - **핵심 결과 (Key Result) 1:** 신규 모임 생성 수 월 30건 이상 달성
- **문제 정의 (Problem):**
    - 모임원 이탈 시 모임이 사라지거나 새로 뽑아야하는 번거로움
    - 단순히 어떤 주제에 대해서 스터디하고 싶은데, 구체적인 계획을 세우기 어렵고 귀찮음
- **가설 (Hypothesis):**
    - 모임 생성 시 학습 계획을 AI가 선택적으로 제공해주고, 모임이 지속적으로 노출되어 유연한 모임원 모집이 가능하다.

# **목표가 아닌 것 (Non-goals) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

- **모임 내 게시글/댓글/실시간 채팅 기능**: 커뮤니티 기능은 없습니다.
- **모임장 위임 권한**: 모임장 위임 기능은 포함하지 않습니다.
- 태그 기반 검색: 모임이 가지고 있는 태그를 기반한 검색은 불가능합니다.
- 모임 공유하기는 카카오톡 공유가 아닌 링크 복사로만 진행됩니다.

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

![image.png](attachment:9b1bd36a-75b1-45d0-829f-40bba469d50a:image.png)

- `groups_table`: 모임 기본 정보 (모임명, 모임 한 줄 소개, 상세 소개, 카테고리, 주요 활동 지역, 대표 사진, 인원 등)

![image.png](attachment:ac551d30-35e9-4155-955e-ae3244640912:image.png)

```sql
CREATE TABLE groups_table (
    id                          BIGINT           AUTO_INCREMENT PRIMARY KEY COMMENT '모임 고유 ID',
    owner_id                    BIGINT           NOT NULL                   COMMENT '모임장 회원 ID',
    name                        VARCHAR(64)      NOT NULL                   COMMENT '모임 이름',
    summary                     VARCHAR(100)     NOT NULL                   COMMENT '모임 한 줄 소개',
    description                 TEXT             NOT NULL                   COMMENT '모임 상세 소개',
    plan                        TEXT             NOT NULL                   COMMENT '학습 계획',
    category                    VARCHAR(30)      NOT NULL                   COMMENT '모임 카테고리 (예: 개발, 스터디, 운동 등)',
    location                    VARCHAR(100)     NOT NULL                   COMMENT '활동 지역 (ex. 판교, 서울, 온라인)',
    image_url                   VARCHAR(512)     NOT NULL                   COMMENT '모임 대표 사진',
    completed_schedule_total    INT              NOT NULL DEFAULT 1         COMMENT '진행완료된 일정 수',
    current_user_count          INT              NOT NULL DEFAULT 1         COMMENT '현재 참여 인원 수',
    max_user_count              INT              NOT NULL DEFAULT 100       COMMENT '모임 최대 인원 수',
    status                      VARCHAR(10)      NOT NULL DEFAULT 'ACTIVE'  COMMENT '현재 모임 상태',
    created_at                  TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성일',
    updated_at                  TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '업데이트일',
    deleted_at                  DATETIME                                   COMMENT '해체일',

    CONSTRAINT fk_groups_user FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE CASCADE,

    KEY idx_status_category_created_at (status, category, created_at),
    KEY idx_status_created_at_owner_id (status, created_at, owner_id)
)

```

- `group_tags`: 모임 - 태그 다대다 관계 매핑

![image.png](attachment:8cfb8ad2-158f-4efc-a17c-a14bc36b44a3:41c63f4b-24ed-4a8a-a384-4ae7fe048d11.png)

```sql
CREATE TABLE group_tags (
    id          BIGINT AUTO_INCREMENT   PRIMARY KEY     COMMENT '그룹-태그 연결 ID',
    group_id    BIGINT NOT NULL                         COMMENT '모임 ID',
    tag_id      BIGINT NOT NULL                         COMMENT '태그 ID',
   
    KEY idx_group_tags_group_id (group_id),   
   
    CONSTRAINT fk_group_tags_group      FOREIGN KEY (group_id) REFERENCES groups_table(id),
    CONSTRAINT fk_group_tags_tag        FOREIGN KEY (tag_id)   REFERENCES tags(id)
);
```

- `tags`: 해시태그 목록 (AI가 생성해주는 태그, 사용자가 직접 정의 가능)

![image.png](attachment:1f5ff772-010f-46d3-8f44-93412350a2d3:0e259f08-d143-45ce-9743-e6a3ade41fc8.png)

```sql
CREATE TABLE tags (
    id              BIGINT              AUTO_INCREMENT PRIMARY KEY  COMMENT '해시태그 고유 ID',
    name            VARCHAR(20)      NOT NULL                    COMMENT '태그명'
    INDEX idx_name (name)
)
```

## 주요 API 목록

1. `POST /api/v1/groups/ai-generate` - [[모임 상세 정보 생성 (AI가 생성)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
2. `POST /api/v1/groups` - [[모임 생성](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
3. `PUT /api/v2/groups/{group_id}` - [[모임 수정](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
4. `PATCH /api/v2/groups/{group_id}` - [모임 해체 (`status` 변경)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
5. `PATCH /api/v2/groups/{group_id}/images` - [[모임 대표 이미지 수정](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
6. `GET /api/v1/groups?category=개발&sort=createdAt,desc&cursor=abcd1234&size=10` - [[카테고리별 모임 list 조회](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
7. `GET /api/v1/groups?keyword=프론트엔드 개&sort=createdAt,desc&cursor=abcd1234&size=10` - [[모임 검색 list 조회](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)
8. `GET /api/v1/groups/{group_id}` - [[모임 상세 조회](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)](https://www.notion.so/Group-1e0e6294970680569201e6dddadba949?pvs=21)

---

## **모임 정보 생성 API**

### API 명세

- **엔드포인트:** `POST /api/v1/groups/ai-generate`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 클라이언트가 모임 기본 정보를 입력 후 모임 정보(한 줄 소개, 상세 소개, 태그) 생성 요청
- Spring Security의 JWT 필터가 헤더에 있는 access token 토큰을 검증한다.
    - 유효하지 않으면 요청은 거부되며 `403` error가 반환된다.
- 인증이 통과되면, 컨트롤러가 `@Valid`를 통해 요청 바디 필드의 유효성을 검증한다.
    - 필드가 누락되었거나 잘못된 경우는 `400 BAD REQUEST`로 응답된다.
- 검증에 성공하면, Service 계층에서 AI 서버에 Spring MVC를 통해 모임 생성을 요청한다.
    - 이때 AI 서버가 4xx 또는 5xx 상태 코드를 반환하면 각각 `INVALID_REQUEST`, `AI_SERVER_CONNECTION_FAILED` 예외로 처리된다.
    - 이외의 예기치 못한 에러는 `INTERNAL_SERVER_ERROR`로 처리된다.
- 프론트엔드에 반환

### 동작 방식 상세

프론트로부터 요청 (Request Body) 받음

```json
{
  "name": "백엔드 스터디",
  "goal": "스프링 마스터하기",
  "category": "개발/IT",
  "location": "서울 강남",
  "period": "1개월 이하",
  "maxUserCount": 10,
  "isPlanCreated": true
}
```

### 1. **액세스 토큰 인증 (Spring Security + JWT)**

- **실행 시점**: 컨트롤러 진입 **전에**, Spring Security Filter Chain 단계
- **사용 기술**: Spring Security + JWT
- **구현 방식**:
    - `JwtAuthenticationFilter`가 요청의 `Authorization: Bearer {TOKEN}` 헤더에서 토큰 추출
    - JWT의 서명 및 만료 여부 검증
        - 서명 검증: 서버가 가진 비밀 키로 JWT 서명 검증
        - 만료 검증: JWT 내의 exp(expiration) 클레임 확인
    - 유효한 경우:
        - 토큰에서 사용자 식별자 (userId) 추출
        - DB에서 사용자 정보 조회 또는 토큰에서 직접 권한 정보 추출
        - 사용자 정보를 담은 `Authentication` 객체 생성 (`UsernamePasswordAuthenticationToken`)
        - `SecurityContextHolder`에 저장 → 이후 어디서든 `@AuthenticationPrincipal`로 접근 가능
    - **실패한 경우**:
        - 다음과 같은 예외 발생:
            - `401 UNAUTHORIZED` - 토큰이 유효하지 않은 경우
                
                ```json
                {
                    "code": "INVALID_TOKEN",
                    "message": "유효하지 않은 토큰입니다."
                }
                ```
                
            - `403 Forbidden` - 탈퇴한 회원이 요청한 경우
                
                ```json
                {
                    "code": "NO_PERMISSION",
                    "message": "접근 권한이 없습니다.",
                    "data": null
                }
                ```
                
            - `404 Not Found` - 회원이 없는 경우
                
                ```json
                {
                    "code": "USER_NOT_FOUND",
                    "message": "사용자를 찾을 수 없습니다.",
                    "data": null
                }
                ```
                

### 2. **유효성 검증 (요청 바디 검증)**

- **실행 시점**: 컨트롤러 메서드 진입 직후, 파라미터 바인딩 단계
- **사용 기술**: `@Valid`, Bean Validation (Jakarta Validation)
- **검사 대상**: `GroupCreateRequest` DTO 필드

### 필수값 및 형식 검증 예시:

- `name`: `@NotBlank`, `@Size(min=1, max=64)`
- `goal`: `@NotBlank`, `@Size(min=1, max=255)`
- `category`: `@NotNull` + Enum 매핑
- `period`, `isPlanCreated`: 각각 `@NotBlank`, `@NotNull`
- **실패한 경우**:
    - 표준 에러 메시지 형식으로 응답 (`400 BAD REQUEST`)
    
    ```json
    {
        "code": "INVALID_REQUEST",
        "message": "입력값이 유효하지 않습니다.",
        "data": null
    }
    ```
    

### 3. **AI 서버에 요청 전송 (Spring MVC 사용)**

- **실행 시점**: 유효성 검증을 모두 통과한 이후 Service 계층에서
- **구현 클래스**: `AiGroupGenerateClient` (Service)

### 처리 흐름:

1. `restTemplate`를 통해 `POST /ai/v1/groups/information` 요청
    
    ```json
    {
      "name": "SB 모임",
      "goal": "스스로 웹사이트를 제작할 수 있다.",
      "category": "IT/개발",
      "period": "1개월 이하",
      "isPlanCreated": True
    }
    ```
    
2. JSON 요청 본문으로 `GroupAiGenerateRequest` 전달
3. `GroupAiGenerateResponse` 수신 후 반환
    
    ```json
    {
      "code": 200,
      "message": "모임 정보 생성 완료".
      "data": {
                      "name": "SB 모임",
                      "summary": "Spring boot를 개발할 수 있다."
                      "description": "안녕하세요 Spring boot를 학습하는 SB 모임입니다~~~....",
                      "tags": [ "Java", "비전공자 환영", "온라인스터디", "기초부터" ]
                      "plan": ~~~~~~~
                  }
    ```
    

---

### 4. AI **응답 예외 처리**

- **상황 예시**:
    - 응답 JSON 파싱 실패
    - 응답 형식이 기대와 다름
- **처리**:
    - 로그: `AI 서버 응답 오류: ${e.getMessage()}`
    - 예외: `CustomException(AI_SERVER_CONNECTION_FAILED)`

---

### 6. **기타 예외 처리 (`Exception`)**

- **상황 예시**:
    - 서버 타임아웃
    - NullPointerException, 네트워크 오류 등
- **처리**:
    - 로그: `AI 모임 정보 생성 중 오류 발생: ${e.getMessage()}`
    - 예외: `CustomException(INTERNAL_SERVER_ERROR)` → `500 INTERNAL_SERVER_ERROR`

### 응답 (Response Body) 받아서 프론트에 넘김

```json
{
    "code": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "name": "백엔드 스터디",
        "goal": "스프링 마스터하기",
        "category": "개발/IT",
        "location": "서울 강남",
        "period": "1개월 이하",
        "maxUserCount": 10,
        "isPlanCreated": true,
        "summary": "스프링 마스터를 목표로 하는 백엔드 스터디",
        "description": "백엔드 스터디는 스프링 프레임워크를 깊이 있게 학습하고 숙달하는 것을 목표로 합니다. 단기간에 스프링 실력을 향상시키고 싶은 분들에게 좋은 기회가 될 것입니다.\n    - 스프링의 기본 개념 및 핵심 기능 학습\n    - 실제 프로젝트를 통한 실습 및 적용\n    - 코드 리뷰 및 질의응답을 통한 상호 학습\n    - 스터디 그룹 내 협력 및 네트워킹",
        "tags": [
            "백엔드",
            "스터디",
            "스프링",
            "프레임워크",
            "프로젝트"
        ],
        "plan": "Step 1: 스프링 프레임워크 핵심 개념 학습\n    - 스프링의 IoC/DI, AOP 개념을 학습하고 예제 코드를 통해 이해도를 높입니다.\n    - 스프링 Bean 설정 및 관리 방법을 학습합니다.\n    - 학습 내용에 대한 질의응답 및 토론 시간을 갖습니다.\nStep 2: 스프링 MVC를 활용한 웹 애플리케이션 개발\n    - 스프링 MVC의 동작 방식과 구성 요소를 학습합니다.\n    - 간단한 게시판 또는 To-Do 애플리케이션을 직접 개발하며 실습합니다.\n    - 코드 리뷰를 통해 개선점을 찾고 공유합니다.\nStep 3: 스프링 부트 기반 프로젝트 구축 및 배포\n    - 스프링 부트의 장점과 사용법을 학습하고 실제 프로젝트에 적용합니다.\n    - 스프링 부트를 사용하여 웹 애플리케이션을 구축하고 배포합니다.\n    - 프로젝트 발표 및 피드백 시간을 갖습니다."
    }
}
```

---

## **모임 생성 API**

### API 명세

- **엔드포인트:** `POST /api/v1/groups`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 클라이언트가 토큰과 함께 모임 생성을 요청
- Spring Security의 JWT 필터가 먼저 토큰을 검증합니다.
- 검증에 성공하면 userId 검증 (미존재 or 탈퇴)
- 인증이 통과되면, 컨트롤러에서 요청 바디의 유효성을 검증합니다.
- 카테고리가 유효한지 검증합니다.
- 검증 통과 후 비즈니스 로직을 수행하여 모임을 생성합니다.
- 태그가 이미 존재하는지 확인합니다.
- 모임 - 태그 테이블에 추가합니다.
- URI (location)을 만들고 응답 헤더에 넣어 반환합니다.

### 동작 방식 상세

프론트로부터 요청 (Request Body) 받음

```json
{
  "name": "SB 모임",
  "summary": "Spring boot를 개발할 수 있다."
  "description": "안녕하세요 Spring boot를 학습하는 SB 모임입니다~~~....",
  "category": "개발",
  "location": "판교",
  "maxUserCount": 50,
  "imageUrl": "image.jpg",
  "tags": [ "Java", "비전공자 환영", "온라인스터디", "기초부터" ]
  "plan": ~~~
}
```

### 동작 방식 상세

### 1. **액세스 토큰 인증 (Spring Security + JWT)**

- **실행 시점**: 컨트롤러 진입 전, Security Filter Chain 단계
- **사용 기술**: Spring Security + JWT
- **처리 흐름**:
    - JWT 토큰 추출 및 검증
    - 토큰이 유효하면 사용자 정보를 SecurityContextHolder에 저장
    - 실패 시 401 UNAUTHORIZED 응답 반환

### 2. UserId 추출 및 검증 **(@AuthentificationPrincipal)**

- **실행 시점**: 컨트롤러 진입 시
- **처리 흐름**:
    - SecurityContextHolder에 저장되어있는 userId 호출
    - userId가 존재하는지 검증
        - 탈퇴한 유저일 경우 `403 Forbidden`
        - 비회원일 경우 `404 Not Found`

### 3. **유효성 검증 (요청 바디 검증)**

- **실행 시점**: 컨트롤러 메서드 진입 시
- **사용 기술**: Bean Validation (Jakarta Validation)
- **검증 항목**:
    - name: 필수, 1~64자 (모임명)
    - summary: 필수, 1~255자 (한 줄 소개)
    - description: 필수, 1~1000자 (상세 설명)
    - category: 필수, 유효한 카테고리 값
        - 카테고리 값에 없으면 400 error (`*INVALID_CATEGORY*`)
    - location: 필수, 2~50자 (위치)
    - maxUser: 필수, 최소 2명 이상 최대 100명 이하
    - tags: 필수, 최소 1개 최대 10개의 태그
- **실패 처리**: 400 BAD_REQUEST 응답, 필드별 오류 메시지 포함

### 4. 비즈니스 로직 수행

- **실행 시점**: 유효성 검증 통과 후
- **처리 단계**:
    1. 모임 엔티티 생성
        - 모임명, 모임 한 줄 소개, 상세소개, 카테고리, 위치, 최대인원, 이미지
            - 모임장이 설정한 내용
        - 모임장(리더)
            - 요청한 사용자의 Nickname
        - currentUserCount
            - 0
    2. addCurrentUserCoun() 실행
        - 모임의 현재 인원에 +1
        - 역할: Leader
    3. 트랜잭션 내에서 모임 및 관련 정보 저장
    4. 태그 처리 (기존 태그 조회 또는 새 태그 생성)
        - 기존에 존재하는 태그
            - 그룹 - 태그 관계 설정
        - 존재하지 않는 태그
            - 생성 후 그룹-태그 관계 설정
    5. 응답 데이터 구성 및 반환

### 5. 모임원 테이블에 추가

- **주요 처리**:
    - 모임장을 추가 → 역할은 LEADER, 상태값은 ACTIVE로 설정

### 응답 (Response Body) 받아서 프론트에 넘김

```json
}
  "id": 123,
  "name": "프론트엔드 마스터 스터디",
  "summary": "3개월 동안 React와 TypeScript 마스터하기",
  "description": "React와 TypeScript를 함께 배우는 스터디로, 기초부터 고급 기술까지 체계적으로 학습합니다.",
  "category": "IT_DEVELOPMENT",
  "location": "서울시 강남구",
  "currentUser": 1,
  "maxUser": 10,
  "tags": ["React", "TypeScript", "프론트엔드", "웹개발"],
  "imageUrl": "https://example.com/images/frontend-study.jpg",
  "plan": "1주차: React 기초와 컴포넌트 개념 학습\n2주차: TypeScript 기초 문법과 타입 시스템..."
}
```

### 응답 헤더

- `Location: /api/v1/groups/{groupId}` - 생성된 모임의 리소스 위치

### 데이터베이스 영향

- **groups_table**: 모임 정보 저장
- **tags**: 신규 태그 저장 (기존 태그는 재사용)
- **group_tags**: 모임과 태그 간 관계 저장

### 성능 고려사항

- 태그 처리의 트랜잭션 격리 수준 설정
- 대용량 요청 시 태그 조회를 위한 캐싱 전략 적용
- 이미지 URL 유효성은 비동기로 처리하여 응답 지연 방지

---

### **모임 수정 API**

### API 명세

- **엔드포인트:** `PUT /api/v2/groups/{group_id}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

1. 클라이언트가 모임 정보 수정 요청
2. Spring Security의 JWT 필터가 먼저 토큰을 검증합니다.
    - 401 Unauthorized - 토큰이 유효하지 않을 경우
3. 검증에 성공하면 groupId 검증 (해체된 모임인지?)
    - 404 Not Found - group이 존재하지 않는 경우
    - 409 Conflict - 이미 해체된 group인 경우
4. 검증에 성공하면 userId 검증 (미존재 or 탈퇴 or 모임장인지)
    - 404 Not Found - User가 존재하지 않는 경우
    - 409 Conflict - 탈퇴한 User인 경우
    - 403 Forbidden - 모임장이 아닌 경우
5. 인증이 통과되면, 컨트롤러에서 요청 바디의 유효성을 검증합니다.
    - 400 Bad Request - @Valid 통과 못할 시
6. 검증 통과 후 비즈니스 로직을 수행하여 모임을 수정합니다.

### 동작 방식 상세

### 1~5번 과정은 모임 생성과 동일합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 모임을 수정합니다.

- **실행 시점**: 유효성 검증 통과 후
- **처리 단계**:
    1. groupId를 바탕으로 Group group 가져오기
    2. group에 setter를 활용하여 변경하기
        1. `Group` 엔티티가 **영속 상태이므로 save 불필요**

---

### **모임 해체 API**

### API 명세

- **엔드포인트:** `DELETE /api/v2/groups/{group_id}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)

### 동작 방식 요약

- 클라이언트가 모임 정보 수정 요청
- Spring Security의 JWT 필터가 먼저 토큰을 검증합니다.
    - 401 Unauthorized - 토큰이 유효하지 않을 경우
- 검증에 성공하면 groupId 검증 (해체된 모임인지?)
    - 404 Not Found - group이 존재하지 않는 경우
    - 409 Conflict - 이미 해체된 group인 경우
- 검증에 성공하면 userId 검증 (미존재 or 탈퇴 or 모임장인지)
    - 404 Not Found - User가 존재하지 않는 경우
    - 409 Conflict - 탈퇴한 User인 경우
    - 403 Forbidden - 모임장이 아닌 경우
- 인증이 통과되면, 컨트롤러에서 요청 바디의 유효성을 검증합니다.
    - 400 Bad Request - @Valid 통과 못할 시
- 검증 통과 후 비즈니스 로직을 수행하여 모임을 해체합니다.

### 동작 방식 상세

### 1~5번 과정은 모임 생성과 동일합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 모임을 해체합니다.

- **실행 시점**: 유효성 검증 통과 후
- **처리 단계:**
    1. 액세스 토큰 인증
        - 상단의 내용과 동일
    2. 모임 존재 여부 확인
        - 모임을 찾을 수 없는 경우 ( `404 Not Found` )
            
            ```json
            {
                "code": 404,
                "message": "모임을 찾을 수 없습니다.",
                "data": null
            }
            ```
            
        - 이미 해체된 모임인 경우 ( `409 Conflict` )
            
            ```json
            {
                "code": 409,
                "message": "해체된 모임입니다.",
                "data": null
            }
            ```
            
    3. 모임장 권한 확인
        - 모임장이 아닌 경우
            
            ```json
            {
                "code": 403,
                "message": "모임장만 해체할 수 있습니다.",
                "data": null
            }
            ```
            
    4. groups 테이블의 상태(status)를 DISBANDED로 변경
    5. 해체된 모임과 연관된 모임원들 및 일정 참여자는 WITHDRAWN 상태로 변경, 일정은 CANCELED

---

### **모임 대표 이미지 수정 API**

### API 명세

- **엔드포인트:** `PATCH /api/v2/groups/{group_id}/images`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Request Body):** 파일 데이터 (form-data)

### 동작 방식 요약

1. 클라이언트가 모임 정보 수정 요청
2. 액세스 토큰 인증
    - 위와 동일합니다.
3. 모임 존재 여부 확인
    - 위와 동일합니다.
4. 모임장 권한 확인
    - 위와 동일합니다.
5. 파일 유효성 검사 (이미지 타입, 크기) (null 가능)
    - 가능한 확장자
        - PNG
        - GIF
        - WEBP
        - SVG
        - BMP
        - JPG
        - JPEG
    - 가능한 크기
        - 10MB
6. 서버(S3)에 이미지 업로드
    - `groups/profile_%s%s` UUID, extension
7. 업로드한 파일 URL을 groups 테이블 `image_url` 필드에 저장

### 동작 방식 상세

### 1~5번 과정은 모임 생성과 동일합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 모임을 해체합니다.

- **실행 시점**: 유효성 검증 통과 후
- **처리 단계:**
    1. **이미지 유효성 검사**
        - 입력된 Base64 문자열의 MIME 타입 파싱
        - 허용 확장자 목록:
            - `.png`, `.gif`, `.webp`, `.svg`, `.bmp`, `.jpg`, `.jpeg`
        - 용량 제한 검사 (최대 10MB 이하) - base64 인코딩시 33% 증가
    2. **이미지 업로드 처리**
        - UUID 기반 파일명 생성 (`groups/profile_%s%s`)
        - 저장 경로: `groups/profile_6ad2c...ae.jpg`
        - AWS S3에 업로드
    3. **DB 반영**
        - 업로드된 이미지의 URL을 해당 모임의 `groups.profile_image_url` 필드에 저장

---

### **카테고리별 모임 list 조회 API**

### API 명세

- **엔드포인트:**
    - `GET /api/v1/groups?&sort=createdAt&page=0&size=10`
    - `GET /api/v1/groups?category=개발&sort=createdAt&page=0&size=10`
- **권한:** 누구나 가능
- **요청 (Request Query Parameter):** keyword, sort, page, size

### 동작 방식

1. Query 파라미터 유효성 검사
    - category가 null 일 경우 전체 list 출력
2. 카테고리 필터링 후 생성일(createdAt) 기준 정렬
    - 해체된 모임은 제외
3. 오프셋 기반 페이지네이션 적용하여 응답
4. 모임 요약 카드 리스트 반환
    
    ```json
    {
        "code": 200,
        "message": "요청이 성공적으로 처리되었습니다.",
        "data": {
            "groups": [
                {
                    "id": 14,
                    "name": "12코딩하는 스터디 모임",
                    "summary": "자바와 스프링 공부하는 모임입니다.",
                    "location": "서울시 강남구",
                    "currentUserCount": 2,
                    "maxUserCount": 10,
                    "category": "IT/개발",
                    "imageUrl": "https://example.com/group-image.jpg",
                    "tags": [
                        "자바",
                        "스프링",
                        "코딩",
                        "스터디11"
                    ]
                },
                {
                    "id": 13,
                    "name": "12코딩하는 스터디 모임",
                    "summary": "자바와 스프링 공부하는 모임입니다.",
                    "location": "서울시 강남구",
                    "currentUserCount": 2,
                    "maxUserCount": 10,
                    "category": "IT/개발",
                    "imageUrl": "https://example.com/group-image.jpg",
                    "tags": [
                        "자바",
                        "스프링",
                        "코딩",
                        "스터디11"
                    ]
                }
            ],
            "totalPages": 2,
            "totalElements": 4,
            "pageNumber": 0,
            "isLast": false
        }
    }
    ```
    

---

### **모임 검색 list 조회 API**

### API 명세

- **엔드포인트:**
    - `GET api/v1/groups/search?
    keyword=12&sort=createdAt&page=0&size=10`
- **권한:** 누구나 가능
- **요청 (Request Query Parameter):** keyword, sort, page, size

### 동작 방식

1. keyword 유효성 검사
    - 빈 문자열이면 에러 (1글자 이상 작성 필수)
2. 모임명(name), 한 줄 소개(summary), 상세 소개 중 keyword 포함된 데이터 검색
    - v1에서는 모임명, 한 줄 소개만 해당
3. createdAt 기준 정렬 및 오프셋 페이지네이션 적용
    - 해체된 모임은 list에서 제외
4. 검색 결과 리스트 반환
    
    ```json
    {
        "code": 200,
        "message": "요청이 성공적으로 처리되었습니다.",
        "data": {
            "groups": [
                {
                    "id": 14,
                    "name": "12코딩하는 스터디 모임",
                    "summary": "자바와 스프링 공부하는 모임입니다.",
                    "location": "서울시 강남구",
                    "currentUserCount": 2,
                    "maxUserCount": 10,
                    "category": "IT/개발",
                    "imageUrl": "https://example.com/group-image.jpg",
                    "tags": [
                        "자바",
                        "스프링",
                        "코딩",
                        "스터디11"
                    ]
                },
                {
                    "id": 13,
                    "name": "12코딩하는 스터디 모임",
                    "summary": "자바와 스프링 공부하는 모임입니다.",
                    "location": "서울시 강남구",
                    "currentUserCount": 2,
                    "maxUserCount": 10,
                    "category": "IT/개발",
                    "imageUrl": "https://example.com/group-image.jpg",
                    "tags": [
                        "자바",
                        "스프링",
                        "코딩",
                        "스터디11"
                    ]
                }
            ],
            "totalPages": 2,
            "totalElements": 4,
            "pageNumber": 0,
            "isLast": false
        }
    }
    ```
    

### 성능 개선

- N-gram 테이블 or ElasticSearch
    - 배경: 현재 Like 로 키워드 검색 중 ( %데이터% )
    - DB 쿼리 조회 성능 및 API 성능 측정 후 문제를 느끼면 개선할 예정입니다.

---

### **모임 상세 조회 API**

### API 명세

- **엔드포인트:** `GET /api/v1/groups/{group_id}`
- **권한:** 누구나 가능

### 동작 방식 요약

- 클라이언트가 모임 상세 페이지 진입
- groupId 유효성 검증
    - 404 Not Found - 모임이 존재하지 않는 경우
    - 409 Conflict - 이미 해체된 모임인 경우

### 동작 방식 상세

### 검증 통과 후 모임 정보를 조회합니다.

- **실행 시점**: 유효성 검증 통과 후
- **처리 단계:**
    1. groupId 유효성 검증
        - 404 Not Found - 모임이 존재하지 않는 경우
        - 409 Conflict - 이미 해체된 모임인 경우
    2. 응답
    
    ```json
    {
        "code": 200,
        "message": "요청이 성공적으로 처리되었습니다.",
        "data": {
            "ownerName": "glenn",
            "name": "12코딩하는 스터디 모임",
            "summary": "자바와 스프링 공부하는 모임입니다.",
            "description": "매주 수요일마다 만나서 자바와 스프링 부트 관련 주제를 학습하고 프로젝트를 진행합니다. 초보자부터 중급자까지 모두 환영합니다.",
            "category": "IT_DEVELOPMENT",
            "location": "서울시 강남구",
            "currentUserCount": 1,
            "maxUserCount": 10,
            "imageUrl": "https://example.com/group-image.jpg",
            "tags": [
                "자바",
                "스프링",
                "코딩",
                "스터디11"
            ],
            "plan": "{Strp:1 = 매주 수요일 저녁 7시}"
        }
    }
    ```
    

---

## **사용 기술 (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

- **Backend**: Java 21 / Spring Boot 3.4.5
- **Database**: MySQL 8.0.36
- Cache: Redis
- **Storage**: AWS S3 (대표 이미지 저장)
- SSE: 실시간 모임 인원 증가/감소

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

- **권한 검증**:
    - 모임 생성은 로그인 사용자만 가능
    - 모임 수정, 해체, 이미지 수정은 모임장만 가능
- **페이징 및 성능**:
    - 오프셋 기반 페이징 적용
        - 추후 중복 조회 문제 발생시 커서 기반으로 전환 예정
    - 정렬 조건에 따른 인덱스 튜닝 (created_at, category)

# **용어 정의 (Glossary)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

- 모임 상태 (Group Status)
    - `ACTIVE`: 운영중
    - `DISBANDED`: 해체됨
- **모임 카테고리 종류 (Group category):**
    - `PET`: 반려동물
    - `SPORTS`: 스포츠
    - `READING_DISCUSSION`: 독서/토론
    - `CULTURE_ART`: 문화/예술
    - `LANGUAGE_FOREIGN`: 외국/언어
    - `GAMES_ENTERTAINMENT`: 게임/오락
    - `MUSIC_INSTRUMENT`: 음악/악기
    - `IT_DEVELOPMENT`: IT/개발
    - `CAREER_EMPLOYMENT`: 취업/커리어
    - `ECONOMY_FINANCE`: 경제/금융
    - `SOCIAL_NETWORKING`: 친목/사교
    - `ETC`: 기타
- **주요 활동 지역:** 모임이 주로 모이는 지역을 말합니다. (ex - 판교, 성수)