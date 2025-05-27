# Schedule (일정) 도메인

## 📝 [노션 페이지 바로가기](https://www.notion.so/Schedule-1e1e6294970680409ef4e7ac383a1816)

# **배경 (Background)**

- **프로젝트 목표 (Objective):** 모임 내의 모임원이라면 누구든 원하는 일정을 생성할 수 있습니다.
- **문제 정의 (Problem):**
    - 모두의 입맛에 맞게 모임의 주제를 정하기 어렵다.
    - 모임장이 모임원도 관리하고 모임의 일정도 관리해야하는 상황이 올 수 있다.
- **가설 (Hypothesis):**
    - 모임장은 모임 자체만 관리하며, 상세 일정은 누구나 생성할 수 있어 모임장의 부담을 덜 수 있습니다.
    - 다양한 일정을 생성하며 모임을 활성화할 수 있습니다.

# **목표가 아닌 것 (Non-goals) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

- 일정 내용 자동 생성: 모임 정보 자동 생성과는 별개로 일정 내용은 자동으로 생성되거나 추천해주지 않습니다.
- 일정 상태는 3가지: 일정에는 다양한 상태들이 존재할 수 있지만 본 서비스에서는 진행 전, 진행완료, 취소됨 총 3가지만 논하고 있습니다.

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

![image.png](attachment:dc9c616e-1b29-4a8f-bde4-c1425c69d3ee:image.png)

- `group_schedules`: 일정 기본 정보 (일정명, 일정 내용, 진행 장소, 참여 인원 수, 시작일)

```sql
CREATE TABLE schedules (
    id BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '일정 식별 ID',

    owner_id BIGINT NOT NULL COMMENT '일정 생성자 ID',
    group_id BIGINT NOT NULL COMMENT '소속 모임 ID',

    title VARCHAR(30) NOT NULL COMMENT '일정명',
    description VARCHAR(255) NOT NULL COMMENT '일정 상세 소개',
    address VARCHAR(100) COMMENT '일정 진행 장소',

    current_user_count INT NOT NULL DEFAULT 1 COMMENT '현재 참여 인원 수',
    
    status ENUM('RECRUITING', 'CLOSED', 'CANCELED') NOT NULL DEFAULT 'RECRUITING' COMMENT '현재 일정 상태',
    
    start_at DATETIME NOT NULL COMMENT '일정 시작 일시',

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성일시',
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '업데이트일시',
    deleted_at DATETIME COMMENT '일정 취소 일시',

    CONSTRAINT fk_group_schedules_users FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_group_schedules_groups FOREIGN KEY (group_id) REFERENCES groups_table(id) ON DELETE CASCADE,

    KEY idx_group_id_status_start_at (group_id, status, start_at)
);

```

## 주요 API 목록

1. `POST /api/v1/schedules` - 일정 생성
2. `PUT /api/v2/schedules/{schedules_id}` - 일정 수정
3. `PATCH /api/v1/schedules/{schedules_id}` - 일정 삭제 (취소)
4. `GET /api/v1/schedules/{schedules_id}` - 일정 상세 조회
5. `GET /api/v1/groups/{groupId}/schedules` - 모임의 일정 list 조회

---

### **일정 생성 API**

### API 명세

- **엔드포인트:** `POST /api/v1/schedules`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

1. JWT 검증
2. 입력값 검증
3. groupId 검증
4. 모임원인지 검증
5. 일정 생성

### 동작 방식 상세

### JWT 검증 과정은 생략합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 일정을 생성합니다.

- **요청 (Request Body):** 모임 id, 일정 제목, 일정 설명, 일정 진행 주소, 상세 주소, 시작 시간
    
    ```json
    {
        "groupId": 2,
        "title": "일정명",
        "description": "API 설계에 대해 학습할 예정입니다.",
        "address": "카카오테크 부트캠프 교육장",
        "addressDetail": "RYON 3",
        "startAt": "2025-04-25T20:00"
    }
    ```
    
- **처리 로직:**
    1. 모임 정보 생성 요청
    2. 로그인한 사용자인지 확인
    3. 입력값 검증
        - title
            - NotBlank
            - Min(2), Max(30)
        - description
            - NotBlank
            - Min(2), Max(255)
        - address
            - NotBlank
        - startAt
            - NotNull
            - 과거 일정을 기록하고 싶은 사용자의 니즈를 반영하여 과거 일정도 생성 가능
    4. groupId 검증
        - 404 Not Found - 모임을 찾을 수 없을 경우
        - 409 Conflict - 해체된 모임인 경우
    5. 모임원인지 검증
        - 404 Not Found - 모임원이 아닌 경우
    6. 일정 생성 완료 및 반환
        
        ```json
        {
            "code": 201,
            "message": "리소스가 성공적으로 생성되었습니다.",
            "data": {
                "id": 2,
                "title": "일정명",
                "startAt": "2025-04-25 20:00",
                "address": "카카오테크 부트캠프 교육장, RYON 3",
                "ownerId": 4,
                "createdAt": "2025-05-05 18:11",
                "description": "API 설계에 대해 학습할 예정입니다.",
                "group": {
                    "groupId": 3,
                    "name": "12코딩하는 스터디 모임",
                    "currentUser": 1
                }
            }
        }
        ```
        

---

### **일정 수정 API**

### API 명세

- **엔드포인트:** `PATCH /api/v1/schedules/{scheduleId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

1. JWT 검증
2. 입력값 검증
3. scheduleId 검증
4. 일정장인지 검증
5. 일정 수정 완료

### 동작 방식 상세

### JWT 검증 과정은 생략합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 일정을 수정합니다.

- **요청 (Request Body):** 모임 id, 일정 제목, 일정 설명, 일정 진행 주소, 상세 주소, 시작 시간
    
    ```json
    {
        "title": "일정명",
        "description": "API 설계에 대해 학습할 예정입니다.",
        "address": "카카오테크 부트캠프 교육장",
        "addressDetail": "RYON 3",
        "startAt": "2025-04-25 20:00"
    }
    ```
    
- **처리 로직:**
    1. 일정 정보 수정 요청
    2. 로그인한 사용자인지 확인
    3. 입력값 검증 → 유효하지 않을 시 400 Bad Request
        - title
            - NotBlank
            - Min(2), Max(30)
        - description
            - NotBlank
            - Min(2), Max(255)
        - address
            - NotBlank
        - startAt
            - NotNull
            - 과거 일정을 기록하고 싶은 사용자의 니즈를 반영하여 과거 일정도 생성 가능
    4. scheduleId 검증
        - 404 Not Found - 일정이 없는 경우
        - 409 Conflict - 일정이 취소된 경우
        - 409 Conflict - 일정이 이미 종료된 경우
    5. 일정장인지 검증
        - 403 Forbidden - 일정장이 아닌 경우
    6. 일정 수정 완료 및 반환
        
        ```json
        {
            "code": 200,
            "message": "요청이 성공적으로 처리되었습니다.",
            "data": {
        	      "id": 1,
        	      "title": "일정명",
        	      "address": "카카오테크 부트캠프 교육장, RYON 3",
        	      "ownerName": "glenn",
        	      "description": "API 설계에 대해 학습할 예정입니다.",
        	      "startAt": "2025-04-25 20:00",
                      "createdAt": "2025-05-05 18:07",
        	    }
        }
        ```
        

---

### **일정 삭제 (취소) API**

### API 명세

- **엔드포인트:**  `DELETE /api/v1/schedules/{scheduleId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

1. JWT 검증
2. scheduleId 검증
3. 일정장인지 검증
4. 일정 삭제

### 동작 방식 상세

### JWT 검증 과정은 생략합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 일정을 생성합니다.

- **요청 (Request Body):** X
- **처리 로직:**
    1. 일정 삭제(취소) 요청
    2. scheduleId 검증
        - 404 Not Found - 일정이 없는 경우
        - 409 Conflict - 일정이 이미 취소된 경우
        - 409 Conflict - 일정이 이미 종료된 경우
    3. 일정장인지 검증
        - 403 Forbidden - 일정장이 아닌 경우
    4. 일정 상태값 변경
        - status = CANCELED
        - deleted_at = now
    5. 일정 삭제(취소) 완료 및 반환
        
        ```json
        {
            "code": 204,
            "message": "성공적으로 처리되었습니다.",
            "data": null
        }
        ```
        

---

### **일정 상세 조회 API**

### API 명세

- **엔드포인트:**  `GET /api/v1/schedules/{scheduleId}`
- **권한:** 누구나 가능

### 동작 방식 요약

1. scheduleId 검증
2. 일정 상세 반환

### 동작 방식 상세

### 일정을 조회하는 로직을 바로 실행합니다.

- **요청 (Request Body):** X
- **처리 로직:**
    1. scheduleId 검증
        - 404 Not Found - 일정을 찾을 수 없을 경우
        - 409 Conflict - 취소된 일정인 경우
    2. 일정 조회 완료 및 반환
        
        ```json
        {
            "code": 200,
            "message": "요청이 성공적으로 처리되었습니다.",
            "data": {
                "id": 1,
                "title": "일정명",
                "description": "API 설계에 대해 학습할 예정입니다.",
                "address": "카카오테크 부트캠프 교육장, RYAN 3",
                "ownerName": "glenn",
                "startAt": "2025-04-25 20:00",
                "createdAt": "2025-05-05 18:07",
                "group": {
                    "groupId": 2,
                    "name": "12코딩하는 스터디 모임",
                    "currentUserCount": 3,
                    "maxUserCount": 10
                },
                "participants": [
                    {
                        "id": 7,
                        "user": {
                            "userId": 5,
                            "nickname": "lillian",
                            "profileImage": "https://example.com/profiles/12.jpg"
                        },
                        "status": "PENDING"
                    }
                ]
            }
        }
        ```
        
        → 일정 참여자 list는 해당 API에서만 사용되므로 API를 분리하지 않고 합 번에 반환되도록 하였습니다.
        

---

### **모임의 일정 list 조회 API**

### API 명세

- **엔드포인트:** `POST /api/v1/{groupId}/schedules?page=0&size=10&sort=startAt&direction=desc`
- **권한:** 누구나 가능

### 동작 방식 요약

1. groupId 검증
2. 모임의 일정 list 반환

### 동작 방식 상세

### 비즈니스 로직을 수행하여 일정 list를 반환합니다.

- **요청 (Request Body):** X
- **처리 로직:**
    1. groupId 검증
        - 404 Not Found - 모임이 존재하지 않는 경우
        - 409 Conflict - 해체된 모임인 경우
    2. 모임의 일정 list 반환
        - 조건
            - 취소된 일정은 제외
        - 순서
            - startAt을 기준으로 반환
            - desc 정렬
    3. 일정 list 조회 완료 및 반환
        
        ```json
        {
            "code": 200,
            "message": "요청이 성공적으로 처리되었습니다.",
            "data": {
                "schedules": [
                    {
                        "id": 2,
                        "title": "일정명1212",
                        "address": "카카오테크 부트캠프 교육장, RYON 3",
                        "description": "API 설계에 대해 학습할 예정입니다.!!!",
                        "scheduleStatus": "RECRUITING",
                        "currentUserCount": 1,
                        "ownerName": "glenn",
                        "startAt": "2025-05-04 20:00"
                    },
                    {
                        "id": 3,
                        "title": "일정명1212",
                        "address": "카카오테크 부트캠프 교육장, RYON 3",
                        "description": "API 설계에 대해 학습할 예정입니다.!!!",
                        "scheduleStatus": "RECRUITING",
                        "currentUserCount": 1,
                        "ownerName": "glenn",
                        "startAt": "2025-05-04 20:00"
                    },
                    {
                        "id": 4,
                        "title": "일정명1212",
                        "address": "카카오테크 부트캠프 교육장, RYON 3",
                        "description": "API 설계에 대해 학습할 예정입니다.!!!",
                        "scheduleStatus": "RECRUITING",
                        "currentUserCount": 1,
                        "ownerName": "glenn",
                        "startAt": "2025-05-04 20:00"
                    }
                ],
                "totalPages": 1,
                "totalElements": 3,
                "pageNumber": 0,
                "isLast": true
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

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

- **권한 검증**:
    - 일정 참여는 모임원만 가능
- **페이징 및 성능**:
    - 오프셋 기반 페이징 적용

---

# **용어 정의 (Glossary) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

- **일정 상태 (Schedule Status):**
    - `RECRUTING`: 모집중
    - `CLOSED`: 종료됨
    - `CANCELED`: 취소됨