# GroupParticipants (모임원) 도메인

## 📝 [노션 페이지 바로가기](https://www.notion.so/GroupParticipants-1e1e6294970680ef8227f184408f8d47)

# **배경 (Backround)**

- **프로젝트 목표 (Objective):** 사용자별 가입한 모임을 쉽게 추적할 수 있다.
    - 모임이 생성되고 그 이후 모임원과 모임간의 관계가 저장된다.
    - AI 기반 모임 추천 시 사용한다.
    - 가입 시의 상황과 모임원의 역할(모임장/모임원) 정보도 관리한다.
- **가설 (Hypothesis):**
    - 모임원들을 쉽게 모으고 쉽게 관리할 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

- 모임원 역할: 모임 내의 모임원들의 역할은 모임장과 모임원만 있습니다.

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

![image.png](attachment:be476666-58b1-424d-97a6-d4a6e0249bf6:image.png)

- `groups_participants`: 모임원 테이블
    - 모임에 가입중인 회원들을 관리
    - 회원별 가입중인 모임들 검색 가능

```sql
CREATE TABLE group_participants (
    id              BIGINT           AUTO_INCREMENT PRIMARY KEY                 COMMENT '모임원 식별 ID',
    group_id        BIGINT           NOT NULL                                   COMMENT '모임 ID',
    user_id         BIGINT           NOT NULL                                   COMMENT '회원 ID',
    role            VARCHAR(64)      NOT NULL                                   COMMENT '모임 내 역할',
    status          VARCHAR(10)      NOT NULL DEFAULT 'ACTIVE'                  COMMENT '모임 참여 상태',
    applied_at      TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP         COMMENT '모임 신청 일시',
    joined_at       TIMESTAMP                                                    COMMENT '모임 참여 일시',
    deleted_at      TIMESTAMP                                                    COMMENT '모임 탈퇴 일시',

    CONSTRAINT fk_groups_participants_users FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_groups_participants_groups FOREIGN KEY (group_id) REFERENCES groups(id) ON DELETE CASCADE,

    KEY idx_groups_participants_group (group_id, status, joined_at),
    KEY idx_groups_participants_user (user_id, status, role)
) COMMENT='모임 참여자 테이블';

```

## 주요 API 목록

1. `POST /api/v1/groups/{groupId}/applications` - 모임 가입 신청
2. `PATCH /api/v2/groups/{group_id}/applications/{userId)` - 모임 가입 승인/거절 (모임장용)
3. `PATCH /api/v2/groups/{group_id}/participants/{userId)`- 모임원 추방
4. `PATCH /api/v2/groups/{group_id}/participants/me` - 모임 탈퇴
5. `GET /api/v1/groups/{groupId}/participants` - 모임원 list 조회
6. `GET /api/v2/groups/{groupId}/applications` - 모임 가입 신청자 list 조회
7. `GET /api/v1/users/{userId}/groups` - 나의 모임 list 조회

---

### JWT 검증 과정 설명은 생략합니다.

## **모임 가입 신청 API**

### API 명세

- **엔드포인트:** `POST /api/v1/groups/{groupId}/applications`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 사용자가 특정 모임에 가입 신청을 요청
- access token 인증
- JWT 토큰으로 사용자 인증
    - 404 Not Found - 사용자가 존재하지 않는 경우
    - 409 Conflict - 탈퇴한 사용자인 경우
- groupId 유효성 검증
    - 404 Not Found - 모임을 찾을 수 없는 경우
    - 409 Conflict - 모임이 해체된 경우
- **정원이 가득 찬 경우 또는 이미 신청한 경우 에러 반환**
    - 이미 신청을 한 경우
    - 이미 가입이 완료된 경우
        
        → 409 Conflict
        
    - 모임의 정원이 가득 찬 경우
        
        → 409 Conflict
        
- 성공 시 신청 정보 저장 후 응답
    - V1에서는 신청과 즉시 바로 가입 완료
        - 모임원 테이블에 추가
        - group의 currentUserCount +1
        - 모임에 내 진행중인 일정의 참여자 테이블에 새로운 모임원도 추가
    - V2에서는 신청 대기
        - 모임원 테이블에 PENDING 상태로 추가

### 동작 방식 상세

**프론트로부터 요청 받음**

```
POST /api/v1/groups/123/applications
Authorization: Bearer {JWT_TOKEN}
```

### 1. **모임 존재 여부 확인**

- **처리 내용**:
    - groupId로 모임 조회
    - 모임이 존재하지 않으면 404 Not Found
    - 모임이 해체 상태면 409 Conflict

### 2. **중복 신청/가입 확인**

- **처리 내용**:
    - v1
        - 이미 가입된 모임원인지 확인
        - 중복인 경우 409 Conflict 응답
    - v2
        - 대기 중인 신청이 있는지 확인
        - 중복인 경우 409 Conflict 응답

### 3. **정원 확인**

- **처리 내용**:
    - 현재 모임원 수와 최대 정원 비교
    - 정원이 가득 찬 경우 409 Conflict 응답

### 4. **즉시 가입 처리 (V1)**

- **처리 내용**:
    - 모임원 테이블에 새 멤버 추가 (Role: MEMBER, Status: JOINED)
    - 모임의 currentUserCount +1
    - 진행 중인 일정의 참여자 테이블에도 추가

**응답 (Response Body)**

```json
{
  "code": 201,
  "message": "모임 가입이 완료되었습니다.",
  "data": {
    "groupId": 123,
    "userId": 789,
    "role": "MEMBER",
    "status": "JOINED",
    "joinedAt": "2024-05-18T10:30:00"
  }
}
```

---

## **모임 가입 승인/거절 API**

### API 명세

- **엔드포인트:** `PATCH /api/v2/groups/{groupId}/applications/{userId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 모임장이 가입 신청자를 승인하거나 거절
- 모임장 권한 확인 후, 신청 상태를 변경
- 승인 시 모임 참여자로 추가, 거절 시 신청 기록 삭제

### 동작 방식 상세

**프론트로부터 요청 받음**

```
PATCH /api/v2/groups/123/applications/789
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json

{
    "status": "ACCEPTED"  // 또는 "REJECTED"
}
```

### 1. **모임장 권한 확인**

- **처리 내용**:
    - 요청자가 해당 모임의 모임장인지 확인
    - 모임장이 아닌 경우 403 Forbidden 응답

### 2. **신청 정보 확인**

- **처리 내용**:
    - 해당 사용자의 가입 신청이 존재하는지 확인
        - 신청이 없는 경우 404 Not Found
        - 이미 처리된 경우 409 Conflict

### 3. **승인 처리**

- **ACCEPTED인 경우**:
    - 모임 정원이 가득 찼으면 409 Conflict 발생
    - 신청 상태를 **ACCEPTED**로 변경
    - 모임원 테이블에 멤버 추가
    - 모임의 currentUserCount +1
    - 모임의 일정 참여자 테이블에도 추가
- **REJECT인 경우**:
    - 신청 상태를 REJECTED로 변경

**응답 (Response Body)**

```json
{
    "code": 200,
    "message": "가입 신청이 승인되었습니다.",
    "data": {
        "groupId": 123,
        "userId": 789,
        "status": "**ACCEPTED**",
        "processedAt": "2024-05-18T11:00:00"
    }
}
```

---

## **모임원 추방 API**

### API 명세

- **엔드포인트:** `PATCH /api/v2/groups/{groupId}/participants/{userId}`
- **권한:**  로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 모임장이 특정 모임원을 추방
- 모임장 권한 및 대상 사용자가 모임원인지 확인
- 추방 처리 후 모임 참여자 수 -1
- ~~모든 일정에서의 기록 삭제~~

### 동작 방식 상세

**프론트로부터 요청 받음**

```
PATCH /api/v2/groups/123/participants/789
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json

{
    "status": "KICKED"
}
```

### 1. **모임장 권한 확인**

- **처리 내용**:
    - 요청자가 해당 모임의 모임장인지 확인
    - 모임장이 아닌 경우 403 Forbidden 응답

### 2. **대상 모임원 확인**

- **처리 내용**:
    - 추방 대상이 실제 모임원인지 확인
    - 모임원이 아닌 경우 404 Not Found 응답
    - 자기 자신을 추방하려는 경우 400 Bad Request

### 3. **추방 처리**

- **처리 내용**:
    - 모임원 테이블에서 해당 사용자 제거
    - 모임의 currentUserCount -1
    - 해당 사용자의 진행 중인 일정 참여도 취소

**응답 (Response Body)**

```json
{
    "code": 200,
    "message": "모임원이 추방되었습니다.",
    "data": {
        "groupId": 123,
        "kickedUserId": 789,
        "processedAt": "2024-05-18T12:00:00"
    }
}
```

---

## **모임 탈퇴 API**

### API 명세

- **엔드포인트:** `PATCH /api/v2/groups/{groupId}/participants/me`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 사용자가 자신이 가입한 모임에서 탈퇴
- 모임 참여 여부 확인 후 탈퇴 처리
- 모임장인 경우 탈퇴 불가능

### 동작 방식 상세

**프론트로부터 요청 받음**

```
PATCH /api/v2/groups/123/participants/me
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json

{
    "status": "WITHDRAWN"
}
```

### 1. **모임 참여 확인**

- **처리 내용**:
    - 사용자가 해당 모임의 멤버인지 확인
    - 참여하지 않은 모임인 경우 400 Bad Request

### 2. **모임장 여부 확인**

- **일반 모임원인 경우**:
    - 모임원 테이블에서 제거
    - 모임의 currentUserCount -1
    - 진행 중인 일정 참여 취소
- **모임장인 경우 (예정)**:
    - 다른 모임원이 있으면 권한 위임

### 3. **탈퇴 처리**

- **처리 내용**:
    - 모임원 상태를 WITHDRAWN으로 변경
    - 관련 일정 참여 상태 정리

**응답 (Response Body)**

```json
{
    "code": 204,
    "message": "모임에서 탈퇴했습니다.",
    "data": null
}
```

---

## **모임원 목록 조회 API**

### API 명세

- **엔드포인트:** `GET /api/v1/groups/{groupId}/participants`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 특정 모임의 참여자 목록을 조회
- 각 참여자의 기본 정보와 역할 정보 포함

### 동작 방식 상세

**프론트로부터 요청 받음**

```
GET /api/v1/groups/123/participants
```

### 1. **모임 존재 확인**

- **처리 내용**:
    - groupId로 모임 존재 여부 확인
    - 모임이 없으면 404 Not Found
    - 해체된 모임이면 409 Conflict

### 2. **참여자 목록 조회**

- **처리 내용**:
    - 페이징 파라미터를 기반으로 모임원 목록 조회
    - 각 모임원의 사용자 정보와 역할 정보 함께 조회
    - joinedAt 기준으로 정렬 (모임장 우선)

### 3. **응답 데이터 구성**

- **포함 정보**:
    - 사용자 ID, 닉네임, 프로필 이미지
    - 모임 내 역할 (LEADER/MEMBER)
    - 가입 일시
    - 페이징 정보

**응답 (Response Body)**

```json
{
    "code": 200,
    "message": "모임원 목록 조회 성공",
    "data": {
        "participants": [
            {
                "userId": 100,
                "nickname": "스터디장",
                "profileImage": "https://example.com/profile1.jpg",
                "role": "LEADER",
            },
            {
                "userId": 200,
                "nickname": "열심히하는사람",
                "profileImage": "https://example.com/profile2.jpg",
                "role": "MEMBER",
            }
        ],
        "totalElements": 8,
        "totalPages": 1,
        "currentPage": 0,
        "size": 10
    }
}
```

---

## **모임 가입 신청자 목록 조회 API**

### API 명세

- **엔드포인트:** `GET /api/v2/groups/{groupId}/applications`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **Content-Type:** `application/json`

### 동작 방식 요약

- 모임장이 가입 신청자 목록을 조회
- 대기 중인 신청자들의 정보와 신청 시간 포함
- ~~페이징 처리 지원~~

### 동작 방식 상세

**프론트로부터 요청 받음**

```
GET /api/v2/groups/123/applications?page=0&size=10
Authorization: Bearer {JWT_TOKEN}
```

### 1. **모임장 권한 확인**

- **처리 내용**:
    - 요청자가 해당 모임의 모임장인지 확인
    - 모임장이 아닌 경우 403 Forbidden

### 2. **신청자 목록 조회**

- **처리 내용**:
    - PENDING 상태인 가입 신청자들을 조회
    - 신청자의 기본 정보(Id, 닉네임, 이미지)와 신청 시간 포함
    - 신청 시간 순으로 정렬 (최신순)

### 3. **응답 데이터 구성**

- **포함 정보**:
    - 신청 ID, 사용자 ID, 닉네임, 프로필 이미지
    - 신청 시간, 신청 상태

**응답 (Response Body)**

```json
{
    "code": 200,
    "message": "가입 신청자 목록 조회 성공",
    "data": {
        "applications": [
            {
                "id": 301,
                "user": {
			  "id": 400,
			  "nickname": "새로운사용자",
			  "profileImage": "https://example.com/profile3.jpg"
			},
                "appliedAt": "2024-05-18T14:00:00",
                "status": "PENDING"
            },
            {
                "id": 302,
                "user": {
			  "id": 500,
		          "nickname": "새로운사용자2",
			  "profileImage": "https://example.com/profile4.jpg"
							          },
                "appliedAt": "2024-05-19T16:00:00",
                "status": "PENDING"
            },
        ],
    }
}
```

---

## **나의 모임 목록 조회 API**

### API 명세

- **엔드포인트:** `GET /api/v1/users/{userId}/groups`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`) + 본인 확인
- **Content-Type:** `application/json`

### 동작 방식 요약

- 사용자가 자신이 참여 중인 모임 목록을 조회
- 모임별 역할(리더/멤버) 정보 포함
- 모임 상태별 필터링 지원

### 동작 방식 상세

**프론트로부터 요청 받음**

```
GET /api/v1/users/789/groups?status=ACTIVE&page=0&size=10
Authorization: Bearer {JWT_TOKEN}
```

### 1. **본인 확인**

- **처리 내용**:
    - 요청한 userId와 토큰의 userId가 일치하는지 확인
    - 일치하지 않으면 403 Forbidden

### 2. **모임 목록 조회**

- **처리 내용**:
    - 사용자가 참여 중인 모임들을 조회
    - 가입 최신순으로 정렬

### 3. **응답 데이터 구성**

- **포함 정보**:
    - 모임 기본 정보 (ID, 이름, 요약, 카테고리, 위치, 모임 프로필, 모임 태그, 현재 인원수, 최대 인원수 )

**응답 (Response Body)**

```json
{
    "code": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "groups": [
            {
                "id": 1,
                "name": "12코딩하는 스터디 모임",
                "summary": "자바와 스프링 공부하는 모임입니다.",
                "location": "서울시 강남구",
                "imageUrl": "https://example.com/group-image.jpg",
                "currentUserCount": 1,
                "maxUserCount": 10,
                "category": "반려동물",
                "tags": [
                    "자바",
                    "스프링",
                    "코딩",
                    "스터디11"
                ]
            },
            {
                "id": 2,
                "name": "12코딩하는 스터디 모임",
                "summary": "자바와 스프링 공부하는 모임입니다.",
                "location": "서울시 강남구",
                "imageUrl": "https://example.com/group-image.jpg",
                "currentUserCount": 1,
                "maxUserCount": 10,
                "category": "반려동물",
                "tags": [
                    "자바",
                    "스프링",
                    "코딩",
                    "스터디11"
                ]
            },
            {
                "id": 3,
                "name": "12코딩하는 스터디 모임",
                "summary": "자바와 스프링 공부하는 모임입니다.",
                "location": "서울시 강남구",
                "imageUrl": "https://example.com/group-image.jpg",
                "currentUserCount": 1,
                "maxUserCount": 10,
                "category": "반려동물",
                "tags": [
                    "자바",
                    "스프링",
                    "코딩",
                    "스터디11"
                ]
            },
            {
                "id": 4,
                "name": "12코딩하는 스터디 모임",
                "summary": "자바와 스프링 공부하는 모임입니다.",
                "location": "서울시 강남구",
                "imageUrl": "https://example.com/group-image.jpg",
                "currentUserCount": 2,
                "maxUserCount": 10,
                "category": "IT/개발",
                "tags": [
                    "자바",
                    "스프링",
                    "코딩",
                    "스터디11"
                ]
            }
        ]
    }
}
```

---

## **공통 예외 처리**

### 인증 관련 예외

**401 Unauthorized**

```json
{
    "code": 401,
    "message": "유효하지 않은 토큰입니다.",
    "data": null

```

**403 Forbidden**

```json
{
    "code": 403,
    "message": "접근 권한이 없습니다.",
    "data": null
}
```

### 데이터 관련 예외

**404 Not Found**

```json
{
    "code": 404,
    "message": "모임을 찾을 수 없습니다.",
    "data": null
}
```

**409 Conflict**

```json
{
    "code": 409,
    "message": "이미 가입된 모임입니다.",
    "data": null
}
```

**500 Internal Server Error**

```json
{
    "code": 500,
    "message": "서버 내부 오류가 발생했습니다.",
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

- **Backend**: Java 21 / Spring Boot 3.4.5
- **Database**: MySQL 8.0.36
- Cache: Redis
- SSE: 실시간 모임 인원 증가/감소

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

# **용어 정의 (Glossary) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

- **모임원 상태 (Group Participant Status):**
    - `PENDING`: 가입 신청 중
    - `JOINED`: 가입 중(완료)
    - `REJECTED`: 가입 거부
    - `WITHDRAWN`: 모임 탈퇴
    - `KICKED`: 추방됨
- 모임원 역할 **(Group Participant Role):**
    - `LEADER`: 모임장
    - `MEMBER`: 모임원
- **주요 활동 지역:** 모임이 주로 모이는 지역을 말합니다. (ex - 판교, 성수)