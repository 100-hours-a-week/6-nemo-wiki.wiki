### ERD CLOUD

https://www.erdcloud.com/d/JjAuyQcS23p8BiKvK


### 테이블 정의서 (Notion)

https://www.notion.so/ERD-1dbe6294970680fc85e6db17be148dd6


### ERD 설계 (4.19)

![image](https://github.com/user-attachments/assets/4a0ebb18-4a23-4828-9964-944ee30cd25c)

<h1>1️⃣ User Domain</h1>

## users 테이블

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK, NOT NULL | - | 회원 고유 ID | 자동증가 PK 사용  |
| email | VARCHAR(255) | UNIQUE, NOT NULL | - | 이메일 |  |
| nickname | VARCHAR(20) | NOT NULL, UNIQUE | - | 서비스 내 활동명 |  |
| profile_image_url | VARCHAR(255) | NULL | NULL | 프로필 이미지 URL | S3 URL 길이에 따른 VARCHAR |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 계정 생성일 |  |
| updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 계정 수정일 |  |
| delete_at | TIMESTAMP | NULL |  | 회원 탈퇴일 |  |

**INDEX**

- PRIMARY KEY (`id`)
- UNIQUE (`email`, `nickname`)
- idx_users_created_at (created_at)

고려 사항

- 한 회원이 다양한 device에서 로그인하고 가입할 경우에 대비하였습니다.
- idx_users_created_at 인덱스 생성
    - 매월 1일 개인정보이용내역 알림톡 발송 예정
    - 알림톡 발송을 위해 매월 25일 user의 가입일을 기준으로 배치를 돌릴 예정입니다. (다음 달에 알림톡 보낼 대상을 테이블에 INSERT하는 작업의 성능을 위해 인덱스 생성하였습니다.)
- 추후 배치 성능 파악
    - delete_at IS NULL을 사용하다가 created_at과 함께 복합 인덱스도 사용해보며 성능을 측정해보겠습니다.

---

## user_tokens 테이블

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 토큰 ID | 자동증가 PK 사용  |
| user_id | BIGINT | NOT NULL | - | 회원 ID | 해당 회원 검색 |
| access_token | VARCHAR(255) | NOT NULL | - | 가입시 보조적 토큰 | 자동 회원 인증에 사용 |
| refresh_token | VARCHAR(255) | NOT NULL | - |  |  |
| device_info | VARCHAR(255) | NOT NULL | - | 브라우저, OS 정보 |  |
| access_token_expired_at | TIMESTAMP | NOT NULL | - | Access Token 만료 기간 |  |
| refresh_token_expired_at | TIMESTAMP | NOT NULL | - | Refresh Token 만료 기간 |  |
| revoked | BOOLEAN | NOT NULL | FALSE | 토큰 무효화 여부 | 로그아웃 시 TRUE로 변경 |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성일 | 변경 이전 추적 |
| updated_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일 | 변경 시점 추적 |

**INDEX**

- PRIMARY KEY (`id`)
- UNIQUE (`refresh_token`)
- idx_refresh_token (`refresh_token_expired_at`)

**고려 사항**

- refresh_token 인덱스
    - 사용자가 access_token이 만료되어 재요청시 refresh_token를 조회해야함.
- idx_refresh_token (`refresh_token_expired_at`)
    - 만료된 토큰을 주기적으로 삭제하는 배치 사용
- 추후 Redis로 토큰 관리 (MySQL VS Redis)
    
    MVP 단계에서는 MySQL을 사용하는 이유
    
    | 이유 | MySQL | Redis |
    | --- | --- | --- |
    | **개발이 빠름** | 처음부터 Redis 연동 없이 JPA/쿼리로 빠르게 개발 가능 |  |
    | **로직 테스트 용이** | 로그아웃, 만료 로직 등을 쿼리로 직접 검증 가능 | SELECT 쿼리가 없어서 KEYS *로 보아야하는데 위험하다 |
    | 토큰 이력 관리가 가능 | 누가 언제 로그인했는지, 어떤 기기에서 로그인했는지 파악 가능 | 메모리 기반이기 때문에 휘발성이다.
    RDB/AOF 설정 |
    
    Redis를 사용하는 이유
    
    1. 속도차이 - 인증은 매번 일어나므로 조회 속도와 부하처리가 빠른 Redis 사용
    2. JWT는 Stateless 하기 때문에 서버가 토큰 상태를 기억하지 않는다.
        1. 로그아웃을 해도 서버는 모르기 때문에 redis로 그 상태를 기억할 수 있다.
    3. TTL (만료 처리)에 유용하다.
        1. MySQL은 쿼리로 직접 관리해야하지만, Redis는 EXPIRE로 자동 삭제된다. → 유지보수 비용이 낮다.
    4. 서버 간 세션 공유가 쉽다. (분산 인증에 유리)
        1. 서버가 여러 대일 경우 Redis를 공통 저장소로 쓰면 어디서 로그인해도 동기화 가능하다.
        2. MySQL은 락 문제, 부하 문제가 발생할 수 있다. (동시성 문제 해결)
- 추후 access token의 null값 허용
    
    비회원도 서비스 접근이 가능하지만 현재 특별한 기능(비회원의 장바구니, 찜 등)이 없어 Token은 모두 Not null로 설계하였습니다.
    
- UNIQUE 와 INDEX의 차이
    
    `UNIQUE`는 **중복 방지 + 인덱싱**, `INDEX`는 **검색 성능 향상만**
    
    | 항목 | `INDEX` | `UNIQUE INDEX` |
    | --- | --- | --- |
    | 중복 허용 | 가능 | 중복 불가 |
    | 목적 | 성능 향상 (검색 빠르게) | 성능 + **유일성 보장** |
    | 예시 사용처 | `user_id`, `expired_at` | `email`, `refresh_token`, `username` 등 |

---

## user_preferences 테이블

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| user_id | BIGINT | PK, FK
NOT NULL | - |  |  |
| preference | VARCHAR(255) | NOT NULL | - | 회원의 관심분야 |  |
| purpose | VARCHAR(255) | NOT NULL | - | 서비스 사용 목적 |  |

**INDEX**

- idx_user_id (`user_id`)

**고려 사항**

- 사용자의 관심 분야를 저장한 테이블
    - 초기 회원가입 시 사용자의 관심정도를 AI로 측정한 뒤 그 정보를 바탕으로 모임을 추천해주는 용도로 사용합니다. (관심분야는 purpose로 측정하게 됩니다.)
    - 이후 관심도 변경(알고리즘 세탁) 기능이 있고, 이는 주기적안 수정을 야기할 수 있기 때문에 테이블을 분리하였습니다.

---

# 2️⃣ Group Domain

## groups 테이블

| 여보 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 모임 구분 ID | 자동증가 PK 사용 |
| name | VARCHAR(64) | NOT NULL | - | 모임 이름 | 모임명은 64자까지 입력 가능 |
| intro_simple | VARCHAR(100) | NULL | - | 모임 간단 소개 | 100자 이내로 작성 가능 |
| intro_detail | TEXT | NULL | - | 모임 상세 설명 | 1000자까지 작성 가능 |
| category | VARCHAR(30) | NOT NULL | - | 모임 카테고리(학습, 운동 등) |  |
| region | VARCHAR(100) | NULL | - | 주요 활동 지역 | 온라인일 경우 상관없음(null) 가능 |
| owner_id | BIGINT | NOT NULL | - | 모임장인 회원 ID | 방장 위임이 없으므로 한 번 설정시 변경 가능성 X |
| cnt_user | TINYINT | NOT NULL | 1 | 현재 참여중인 인원 | 모임 생성 시 현재 인원은 1(모임장만 존재)이므로 default 값 설정 |
| max_user | TINYINT | NULL | - | 최대 참여 가능 인원 | 최대 인원 수는 200명이므로 TINYINT로 설계하였습니다. |
| status | ENUM | NOT NULL | - | 모임의 상태 | ACTIVE: 운영중
DISBANDED: 해체됨 |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 모임 생성 시간 |  |
| delete_at | TIMESTAMP | NULL | - | 모임 해체 시간 |  |

**INDEX**

- PRIMARY KEY (`id`)
- INDEX(status, cnt_user)
    - group의 list를 출력할 때 인기순(멤버가 많은 순)으로 정렬할 때 사용 (해체된 모임 ㅃ고)
- INDEX (owner_id)
    - 일정 생성 시 내가 만든 모임만 조회되도록 하는데 이 때 성능 향상을 위해 사용
- INDEX (status, created_at)
    - 최신순 조회 (해체된 모임 빼고)

고려사항

- cnt_user
    - 추후 가입 승인을 할 때마다 +1을 하여 그룹 참여자 테이블 조회(모임에 가입한 사용자를 count하는 작업)를 줄이고자 함.
    - 최대 인원이 존재하기 때문에 동시성 문제도 고려할 예정
- cursor 기반 무한스크롤
    - cursor VS offset
        
        
        | 항목 | **Offset 방식** (`OFFSET, LIMIT`) | **Cursor 방식** (`WHERE 기준 < cursor`) |
        | --- | --- | --- |
        | **기본 원리** | 전체 데이터 중 앞에서부터 건너뛰고 일부만 조회 | 특정 기준값(시간, ID) 이후(or 이전)의 데이터 조회 |
        | **페이지 번호 지원** | `page=1`, `page=2` 등 명확함 | 페이지 번호 개념 없음 |
        | **중간 데이터 변경 시 정합성** | 삽입/삭제로 인해 중복/누락 발생 가능 | 기준점 이후부터 조회→ 중복/누락 없음 |
        | **성능 (데이터 많을수록)** | `OFFSET N`이 커질수록 느려짐 
        ``(앞에서부터 모두 읽고 잘라냄) | 성능 매우 우수 
        (인덱스 타고 빠르게 탐색) |
        | **쿼리 인덱스 활용도** | 낮음 (`OFFSET` 자체는 인덱스 안 탐) | 높음 (인덱스가 있으면 빠름) |
        | **데이터 정확성 우선** | 불리 (순서 꼬임 발생 가능) | 유리 (항상 커서 이후 데이터만 조회) |
        | **검색, 필터 조합** | 유연하게 사용 가능 | 정렬 기준 컬럼 하나로 고정되어야 함 (`ORDER BY created_at`) |
        
    - 우리 서비스에는 cursor가 적합!
        - 무한 스크롤 사용 → 전체 페이지 갯수를 파악할 필요 X
        - 필터/검색 기능보단 인기순(회원이 많은 모임순)/최신순 정렬이 더 필요하다.
        - 삽입/삭제가 빈번하며, 피드 서비스이므로 정렬 중심임.

---

# 3️⃣ Group Participant Domain

## group_participants 테이블

| 여보 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 참여 ID | 자동증가 PK 사용 |
| user_id | BIGINT | NOT NULL, FK([users.id](http://users.id/)) | - | 회원 참조 |  |
| group_id | BIGINT | NOT NULL, FK([groups.id](http://groups.id/)) | - | 모임 참조 |  |
| role | ENUM | NOT NULL | - | 역할: 
LEADER: 모임장
MEMBER: 일반회원 |  |
| status | ENUM | NOT NULL | - | 상태값:
PENDING: 가입 신청 중JOINED: 가입 승인REJECTED: 가입 거부WITHDRAWN: 탈퇴한 회원KICKED: 추방된 회원 | 기본값 X (하단에 자세히 설명) |
| applied_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 가입 신청 시각 |  |
| joined_at | TIMESTAMP | NULL | - | 모임 가입 시각 |  |
| delete_at | TIMESTAMP | NULL | - | 탈퇴한 시각 |  |

**INDEX**

- PRIMARY KEY (`id`)
- INDEX(group_id, status, joined_at)
    - 상황 1. 특정 모임의 특정한 상태를 가진 사용자의 리스트를 조회
        - ex) B모임에 가입된 사람들의 리스트
    - 상황 2. 모임 가입 신청자의 정렬
        - ex) A모임의 가입 신청한 사람들의 리스트 (신청 순서 정렬은 id가 Auto Increament이므로 applied_at을 정렬로 사용하지 않아도 된다고 판단하였습니다.)
- INDEX(user_id, status)
    - 유저가 참여한 모임의 리스트 조회

고려사항

- status 기본값 X
    - 일반 회원들은 모두 PENDING으로 시작하지만, 모임장은 즉시 JOINED 상태가 되기 때문에
- status로 관리
    - DELETE와 INSERT보다 UPDATE를 지향하기 때문에 사용자가 모임을 탈퇴했다가 다시 재가입신청을 하여도 튜플을 추가하는 것이 아닌, 상태값만 변경하면 된다.

---

# 4️⃣ Schedule Domain

## schedules 테이블

| 여보 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 일정 고유 ID | 자동증가 PK 사용 |
| group_id | BIGINT | NOT NULL, FK([groups.id](http://groups.id/)) | - | 모임 참조 |  |
| title | VARCHAR(100) | NOT NULL | - | 일정 제목 | 일정 제목은 최대 100자까지 입력 가능합니다. |
| description | VARCHAR(255) | NOT NULL | - | 상세 설명 | 일정 상세는 최대 255자까지 입력 가능합니다. |
| location | VARCHAR(255) | NULL | - | 장소 명 | 온라인 일정일 경우 NULL일 수 있습니다. |
| cnt_member | TINYINT | NOT NULL | 1 | 참여중인 인원 | 일정 생성시 1명은 기본적으로 존재 (일정을 생성한 사람)
SSE |
| max_participants | TINYINT | NULL | - | 최대 참여 인원 | 제한이 없는 경우도 존재 |
| status | ENUM | NOT NULL | - | 일정의 상태 | RECRUITING: 모집중
CLOSED: 모집 마감
IN_PROGRESS: 일정 진행 중
COMPLETED: 종료됨
CANCELED: 취소됨 |
| start_at | DATETIME | NOT NULL | - | 일정 시작 시간 |  |
| end_at | DATETIME | NULL | - | 일정 종료 시간 |  |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성일 |  |
| delete_at | TIMESTAMP | NULL | - | 취소일 |  |

**INDEX**

- PRIMARY KEY (`id`)
- INDEX(group_id, status, start_at)
    - 특정 모임의 일정을 시작시간을 기준으로 정렬

고려 사항

- SSE
    - 실시간으로 사용자가 올라가는 것을 보여주기 위해

---

# 5️⃣ Schedule Participant Domain

## schedule_participants 테이블

| 여보 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 참여 내역 ID | 자동증가 PK 사용 |
| schedule_id | BIGINT | NOT NULL, FK([schedules.id](http://schedules.id/)) | - | 일정 참조 |  |
| user_id | BIGINT | NOT NULL, FK([users.id](http://users.id/)) | - | 회원 참조 |  |
| status | ENUM | NOT NULL | - | 일정 참여 상태 | JOINED: 참여 중
DONE: 참여 완료
CANCELED: 취소함 |
| joined_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 참여 신청 시각 |  |
| canceled_at | TIMESTAMP | NULL | - | 참여 취소 시각 |  |

**INDEX**

- PRIMARY KEY (`id`)
- INDEX(group_id, status, start_at)
    - 특정 모임의 일정을 시작시간을 기준으로 정렬

고려 사항

- SSE
    - 실시간으로 사용자가 올라가는 것을 보여주기 위해

---

# 6️⃣ Notification Domain

## schedule_notification_queue 테이블 (일정 알림톡 발송 예정)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 메시지 고유 ID |  |
| user_id | BIGINT | FK([users.id](http://users.id/)), NOT NULL | - | 수신자 ID |  |
| content | TEXT | NULL | - | 메시지 본문 내용 |  |
| type | ENUM | NOT NULL | - | 발송 유형 | KAKAO: 카카오톡
EMAIL: 이메일 |
| status | ENUM | NOT NULL | WAITING | 전송 상태 | WAITING: 전송 대기
SUCCESS: 전송 성공
FAILED: 전송 실패 |
| retry_count | TINYINT | NOT NULL | 0 | 현재 재전송 횟수 |  |
| max_retry_count | TINYINT | NOT NULL | 3 | 최대 재전송 허용 횟수 |  |
| scheduled_time | DATETIME | NULL | - | 실제 발송 예정 시각 |  |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 생성 시각 |  |

---

## schedule_notification_logs 테이블 (일정 알림톡 발송 이력)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 | 비고 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 로그 ID |  |
| message_id | BIGINT | FK(schedule_notification_queue.id) | - | 원본 메시지 참조 |  |
| user_id | BIGINT | NOT NULL | - | 수신자 ID |  |
| content | TEXT | NULL | - | 전송된 메시지 내용 |  |
| status | ENUM('SUCCESS', 'FAILED') | NOT NULL | - | 전송 성공 여부 |  |
| error_code | VARCHAR(20) | NULL | - | 오류 코드 |  |
| error_message | TEXT | NULL | - | 오류 메시지 |  |
| sent_at | DATETIME | NULL | - | 실제 발송 시각 |  |
| created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 로그 생성 시각 |  |

---

## privacy_notification_queue (개인정보 알림톡 발송 예정)

개인정보처리방침 고지를 위한 큐

추가설명

- 구조는 `schedule_notification_queue`와 동일하며, 발송 목적과 템플릿이 다름
- 개인정보 알림톡의 경우 서비스 가입일(해당 달)을 기준으로 1년에 한 번 전송할 예정입니다.
    - 매월 25일 배치를 돌릴 예정입니다. (다음 달에 알림톡 보낼 대상을 테이블에 INSERT하는 작업)
    - 실제 알림톡은 매월 1일에 발송.
    - ex) 2025.4.18일 가입자는 매년 4월에 전송

---

## privacy_notification_logs (개인정보 알림톡 발송 이력)

- 구조는 `schedule_notification_logs`와 동일

---