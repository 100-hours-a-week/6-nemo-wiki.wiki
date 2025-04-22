<br>
https://docs.google.com/spreadsheets/d/1M_VFphwh0QZr7blsEwtBvqLFhf6ugvtMzaih_n2fahs/edit?usp=sharing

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

<br>

## ☑️ API 명세서

### 1. `/generate-group-intro`

모임 정보를 입력받아 소개글, 커리큘럼을 자동 생성

#### 📥 요청 형식 (JSON)
```json
{
  "group_name": "GPT 실습 스터디",
  "category": "AI",
  "goal": "생성형 AI 도구를 학습하고 활용한다",
  "duration_weeks": 4,
  "is_public": true,
  "auto_accept": false,
  "use_ai_curriculum": true
}
```


#### 📤 응답 형식 (JSON)
```json
{
    "short_intro": "GPT 실습 중심의 AI 스터디입니다.",
    "detailed_intro": "이 모임은 생성형 AI(GPT)를 실제로 활용해보며, 실습 위주의 커리큘럼을 통해 실력을 키우는 것을 목표로 합니다. AI 초보자도 쉽게 따라올 수 있도록 구성됩니다.",
    "curriculum": [
      "1주차: 생성형 AI 개요 및 GPT 사용법",
      "2주차: 프롬프트 엔지니어링 실습",
      "3주차: LangChain 도구 실습",
      "4주차: GPT 기반 미니 프로젝트"
  ]
}
```
use_ai_curriculum이 `false`일 경우 "curriculum"은 생략되거나 `null`로 반환.
<br>

### 실패
- `400 Bad Request`: 잘못된 입력값
```json
{
  "message": "invalid_input",
  "data": null
}
```

- `500 Internal Server Error`: 서버 내부 오류
```json
{
  "message": "generation_failed",
  "data": null
}
```
<br>

---

모델: Gemini-2.0-flash / Gemini-1.5-flash-8b

