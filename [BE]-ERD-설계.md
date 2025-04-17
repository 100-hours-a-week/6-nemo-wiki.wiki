### ERD CLOUD

https://www.erdcloud.com/d/JjAuyQcS23p8BiKvK


### 테이블 정의서 (Notion)

https://www.notion.so/1d5e6294970680d2b81df44717e25568


### ERD 설계

<img width="1241" alt="image" src="https://github.com/user-attachments/assets/9eac47d6-3008-4d6c-a616-238d71a534dc" />


## 테이블 요약

### 📘 1. Users (회원)

- id
- email
- name
- status
- create_date
- delete_date

---

### 📘 2. UsersToken (회원 토큰)

- id
- access_token
- refresh_token
- device_info
- created_at
- expired_at
- revoked
- user_id

---

### 📘 3. Nemo (네모)

- id
- name
- intro_simple
- num_user
- visible
- status

---

### 📘 4. NemoDetail (네모 상세 정보)

- id
- max_user
- intro_detail

---

### 📘 5. NemoUsers (네모에 가입한 회원)

- user_id
- nemo_id
- role
- status

---

### 📘 6. Schedules (네모 내의 일정)

- id
- title
- start_date
- end_date
- location
- max_member
- nemo_id

---

### 📘 7. ScheduleParticipants (일정에 참여한 회원)

- schedule_id
- user_id

---

### 📘 8. Tags (해시 태그)

- id
- tag

---

### 📘 9. NemoTags (네모에서 사용중인 해시태그)

- tag_id
- nemo_id

---

### 📘 10. SendMessage (메세지 발송)

- id
- user_id
- type_send
- content
- status
- send_content_log
- time_send
- create_at

---

### 📘 11. Notification (웹사이트 내 알림)

- id
- notice_category
- title
- notice_simple
- content
- user_id

---

### 📘 12. PushNotificationConsent (푸쉬알림설정)

- user_id
- notice_schedule
- notice_event
- notice_send_kakao

---

### 📘 13. Reviews (후기)

- user_id
- schedule_id
- content