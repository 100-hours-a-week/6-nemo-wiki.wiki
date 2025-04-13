<br>

## ☑️ Why: 왜 이 설계를 하는가?

사용자가 `모임명`, `목적`, `카테고리`를 입력하면 AI가 자동으로 **한 줄 소개**, **상세 소개글**, **커리큘럼**을 생성해주는 기능을 제공한다.  

이러한 기능을 사용자에게 안정적으로 제공하려면, **프론트엔드·백엔드와 분리된 AI 모델 API를 설계**하고, **명확한 입출력 구조와 연동 규칙이 필요**하다. <br>
API로 분리하면 유지보수, 확장성, 역할 분담 모두 용이해진다.

<br>


## ☑️ API 엔드포인트 목록 및 기능 설명

| 엔드포인트 | 설명 |
|------------|------|
| `POST /generate-group-intro` | 모임명, 목적, 카테고리를 입력받아 소개글, 한 줄 소개, 커리큘럼을 생성 |
| `POST /generate-schedule` | 지난 활동 정보 및 고정 요일/시간을 바탕으로 다음 일정 자동 추천 |
| `POST /analyze-review` | 후기 텍스트, 별점, 인증 사진을 분석해 점수화하고 맞춤형 정렬 기준 제공 |

<br>

## ☑️ API 명세서

### 1. `/generate-group-intro`

모임 정보를 입력받아 소개글, 커리큘럼을 자동 생성

#### 📥 요청 형식 (JSON)
```json
{
  "group_name": "딥러닝 스터디",
  "goal": "딥러닝 책 완독",
  "category": "AI/프로그래밍"
}
```


#### 📤 응답 형식 (JSON)
```json
{
  "one_line_intro": "딥러닝을 함께 배우는 실전 중심의 스터디!",
  "description": "이 모임은 딥러닝 기초부터 실전 예제까지 함께 학습하는 AI 입문자를 위한 스터디입니다.",
  "curriculum": [
    "1주차: 딥러닝 개요 및 환경 구축",
    "2주차: 퍼셉트론과 MLP 이해",
    "3주차: CNN 기본 구조 실습"
  ]
}
```
<br>

### 2. `/generate-schedule` **(작성 진행 중)**
지난 활동 및 고정 일정을 참고하여 이번 주 일정 추천

#### 📥 요청 형식
```json
{
  "last_week_topic": "머신러닝 개념 학습 및 과제 리뷰",
  "fixed_day": "목요일",
  "fixed_time": "19:00",
  "group_type": "스터디"
}
```

#### 📤 응답 형식
```json
{
  "title": "딥러닝 개념과 실습 시작",
  "date": "2025-04-17",
  "time": "19:00",
  "description": "이번 주에는 딥러닝 개념을 학습하고 실습을 진행합니다."
}
```
<br>

### 3. `/analyze-review`
후기글, 별점, 사진을 바탕으로 모임 평가 및 개인 맞춤 정렬 점수 반환

#### 📥 요청 형식
```json
{
  "group_id": "dl-study-001",
  "user_id": "user_123",
  "review_text": "정말 유익한 시간이었어요!",
  "rating": 4.5,
  "image_url": "https://.../review.jpg"
}
```

#### 📤 응답 형식
```json
{
  "review_score": 92,
  "detected_participants": 5,
  "detected_time": "19:00",
  "detected_date": "2025-04-10",
  "personal_rank_score": 87
}
```
<br>

## ☑️ 서비스 구조 내에서의 역할
```css
[사용자 화면 (프론트엔드)]
        ↓
[백엔드 서버]  ←→  [AI API 서버 (FastAPI + LangChain)]
                          ↓
                [GPT 모델 호출 (OpenAI API)]
```

프론트엔드: 사용자 입력 전달, 결과 출력

백엔드: 인증, DB 연동, API 중계 역할

AI 서버: GPT 호출 및 추론 결과 반환

모델: OpenAI GPT-3.5 API 사용 **(모델 아직 미정)**

