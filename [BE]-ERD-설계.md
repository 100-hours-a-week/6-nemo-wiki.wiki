### ERD CLOUD

https://www.erdcloud.com/d/JjAuyQcS23p8BiKvK


### 테이블 정의서 (Notion)

https://www.notion.so/1d5e6294970680d2b81df44717e25568


### ERD 설계 (4.17)

<img width="1014" alt="image" src="https://github.com/user-attachments/assets/d313b8ec-aeab-4afb-9e77-e0ad25ec0deb" />


## 테이블 요약

### 📘 1. users (회원)

- id
- email
- name
- status
- create_at
- delete_at

---

### 📘 2. user_token (회원 토큰)

- id
- user_id
- access_token
- refresh_token
- device_info
- created_at
- expired_at
- revoked

---

### 📘 3. user_preferences (사용자 관심분야)

- user_id
- interest
- purpose

---

### 📘 4. groups (모임)

- id
- name
- intro_simple
- num_user
- visible
- status
- max_user
- intro_detail

---

### 📘 5. groups_participants (모임 가입 회원)

- id
- user_id
- nemo_id
- role
- status

---

### 📘 6. groups_schedules (모임 내 일정)

- id
- group_id
- title
- start_date
- end_date
- location
- max_member

---

### 📘 7. schedules_participants (일정 참여 회원)

- id
- schedule_id
- user_id
- status

---

### 📘 8. hashtags (해시 태그)

- id
- tag

---

### 📘 9. groups_hashtags (모임 해시 태그)

- tag_id
- nemo_id

---

### 📘 10. pending_messages (발송 예정 메시지)

- id
- user_id
- type_send
- content
- status
- send_content_log
- time_send
- create_at

---

### 📘 11. message_logs (메시지 발송 로그)

- id
- message_id
- user_id
- content
- status
- error_code
- error_message
- sent_at
- create_at