# ScheduleParticipant (일정 참여자) 도메인

## 📝 [노션 페이지 바로가기](https://www.notion.so/Schedule-1e1e6294970680409ef4e7ac383a1816)

# **배경 (Background)**

- **문제 정의 (Problem):**
    - 일정에 누가 참여하는지 몰라 하나하나 확인해야하는 번거로움
- **가설 (Hypothesis):**
    - 일정 내 참여자의 상태를 반환하여 한 눈에 관리할 수 있다.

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

![Screenshot 2025-04-27 at 12.12.51 PM.png](attachment:c06a8169-5fd7-457f-822d-d524f5a83f77:Screenshot_2025-04-27_at_12.12.51_PM.png)

- `schedule_participants`: 일정 참여자 테이블
    - 모임에서 일정이 생성되면 모임원이 모두 해당 테이블에 들어간다.

```sql
CREATE TABLE schedule_participants (
    id BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '일정 참여자 고유 ID',

    schedule_id BIGINT NOT NULL COMMENT '일정 ID',
    user_id BIGINT NOT NULL COMMENT '사용자 ID',

    status ENUM('PENDING', 'ACCEPTED', 'REJECTED') NOT NULL DEFAULT 'PENDING' COMMENT '일정 참석 여부',
    
    joined_at DATETIME                                     COMMENT '생성일시',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성일시',
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '업데이트일시',

    CONSTRAINT fk_schedule_participants_schedules FOREIGN KEY (schedule_id) REFERENCES schedules(id) ON DELETE CASCADE,
    CONSTRAINT fk_schedule_participants_users FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,

    KEY idx_user_id_status (user_id, status)
);

```

## 주요 API 목록

1. `POST /api/schedules/{scheduleId}/participants` - 일정 참/불참 선택
2. `GET /api/schedule/me` - 나의 일정 list 조회

---

### **일정 참/불참 선택 API**

### API 명세

- **엔드포인트:**  `POST /api/schedules/{scheduleId}/participants`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

1. JWT 검증
2. scheduleId 검증
3. 상태값 검증 (중복 선택 불가)
4. 일정 참/불참 선택

### 동작 방식 상세

### JWT 검증 과정은 생략합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 일정 참/불참을 결정합니다.

- **요청 (Request Body):** X
- **처리 로직:**
    1. 일정 참여/불참여 요청
    2. scheduleId 검증
        - 404 Not Found - 일정에 초대된 사용자가 아닌 경우 (모임원이 아닌 경우)
        - 409 Conflict - 일정이 이미 종료된 경우
        - 일정이 취소된 경우는 일정 상세에 진입이 안 되므로 제외합니다.
    3. 상태값 검증
        - 409 Conflict - 이미 참석을 눌렀는데, 또 참석을 누른 경우
        - 409 Conflict - 이미 불참을 눌렀는데, 또 불참을 누른 경우
    4. 일정 상태값 변경
        - status = ACCEPTED/REJECTED
        - joined_at = now
    5. 일정 참/불참 선택 완료 및 반환
        
        ```json
        {
            "code": 204,
            "message": "성공적으로 처리되었습니다.",
            "data": null
        }
        ```
        
- **API 명세:**
    - `POST /api/groups/information`
- **권한 :**
    - 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세 :**
    - **요청 (Request Body):** 모임명, 모임 목표, 모임 카테고리, 기간, 지역, 학습 계획 생성 여부
    - **처리 로직:**
        1. 모임 정보 생성 요청
        2. 로그인한 사용자인지 확인 후 받은 정보들을 AI 서버로 전송
        3. AI가 생성한 모임 정보들을 반환 (모임명, 한 줄 소개, 상세 소개, 태그, 학습계획(선택))

---

### **나의 일정 list 조회 API**

### API 명세

- **엔드포인트:**  `GET /api/schedule/me`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)

### 동작 방식 요약

1. JWT 검증
2. userId 검증
3. 일정 조회

### 동작 방식 상세

### JWT 검증 과정 및 헤더에서 userId를 꺼내는 과정은 생략합니다.

### 검증 통과 후 비즈니스 로직을 수행하여 일정을 조회합니다.

- **요청 (Request Body):** X
- **처리 로직:**
    1. 나의 일정 list 조회 요청
    2. userId 꺼내기 (@AuthenticationPrincipal)
    3. userId 검증
        - 404 Not Found - 사용자가 존재하지 않을 경우
        - 409 Conflict - 탈퇴한 사용자인 경우
    4. 3가지 경우로 일정 list 반환
        1. notResponded → 참여 가능한 일정
            1. 일정 종료전
            2. 일정 참여 미선택
        2. respondedOngoing → 예정된 일정
            1. 일정 종료전
            2. 일정 참여 선택
        3. respondedCompleted → 종료된 일정
            1. 일정 종료 후
            2. 일정 참여 선택
    5. 일정 삭제(취소) 완료 및 반환
        
        ```json
        {
            "code": 200,
            "message": "요청이 성공적으로 처리되었습니다.",
            "data": {
                "notResponded": [
                    {
                        "schedules": {
                            "id": 6,
                            "groupName": "12코딩하는 스터디 모임",
                            "title": "일정명1212",
                            "address": "카카오테크 부트캠프 교육장, RYON 3",
                            "currentUserCount": 1,
                            "ownerName": "glenn",
                            "startDate": "2025-05-25",
                            "status": "PENDING"
                        }
                    }
                ],
                "respondedOngoing": [
                    {
                        "schedule": {
                            "scheduleId": 5,
                            "groupName": "12코딩하는 스터디 모임",
                            "title": "일정명1212",
                            "address": "카카오테크 부트캠프 교육장, RYON 3",
                            "currentUserCount": 1,
                            "ownerName": "glenn",
                            "startDate": "2025-05-25",
                            "status": "ACCEPTED"
                        }
                    }
                ],
                "respondedCompleted": [
                    {
                        "schedule": {
                            "scheduleId": 4,
                            "groupName": "12코딩하는 스터디 모임",
                            "title": "일정명1212",
                            "address": "카카오테크 부트캠프 교육장, RYON 3",
                            "currentUserCount": 1,
                            "ownerName": "glenn",
                            "startDate": "2025-05-04",
                            "status": "ACCEPTED"
                        }
                    }
                ]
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
    - 일정 신청은 모임원만 가능
- **페이징 및 성능**:
    - 오프셋 기반 페이징 적용

# **용어 정의 (Glossary) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

- **일정 참여 상태 (Schedule Participant Status):**
    - `PENDING`: 응답X (대기중)
    - `ACCEPTED`: 참석
    - `REJECTED`: 불참