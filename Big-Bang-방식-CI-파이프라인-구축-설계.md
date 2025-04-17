# 2단계: CI 파이프라인 구축 설계


### 1. CI 도입 개요

**1-1. 도입 필요성 및 적용 이유**

- **현 Big Bang 배포의 문제점:**
    - ssh 접속 → 빌드 → 실행 과정을 매번 수동 반복 (시간적 부담 크고 신뢰도 낮음)
    - 테스트 자동화 부재 → 운영 중 오류 발생
    - 개발 환경과 배포 환경 간의 버전 불일치
    - 롤백 불가능 → git 이력과 배포 이력이 분리되어 있음
- **팀 규모 확장과 병렬 개발 증가**
    
    → 기능별 브랜치에서 동시에 작업하는 인원이 많아짐에 따라 통합 시 충돌 및 오류 발생 가능성 증가
    
- **신속한 피드백 루프 구축**
    
    → 코드 커밋 시 자동 테스트 및 품질 점검을 통해 버그를 조기에 감지하고 대응 가능
    

➡ 이 모든 문제를 해결하고, 안정적이고 일관된 품질 유지를 위해 CI 도입이 필수적임

---

**1-2. 도입 전략 (GitHub Actions 활용)**

**🔍 주요 도구 비교**

| 항목 | GitHub Actions | GitLab CI/CD | Jenkins |
| --- | --- | --- | --- |
| 설정 간편성 | ✅ 매우 쉬움 | ✅ 쉬움 | ❌ 복잡함 |
| GitHub 연동성 | ✅ 네이티브 | ❌ 별도 필요 | ❌ Webhook 필요 |
| 러닝 커브 | ✅ 낮음 | ⚪ 중간 | ❌ Groovy 필요 |
| 유지보수 | ✅ 완전 관리형 | ✅ 관리형 | ❌ 자체 서버 필요 |
| Marketplace | ✅ 풍부 | ⚪ 제한적 | ⚪ 플러그인 많음 |
| CI/CD 통합 | ✅ 통합 가능 | ✅ 자체 통합 | ✅ 가능 |

**✅ GitHub Actions 선택 사유:** 

- GitHub 저장소를 사용 중이므로 GitHub Actions 도입이 자연스럽고 설정이 간단함
- 러닝 커브가 낮고 빠르게 도입 가능
- 다양한 오픈소스 액션으로 유연한 파이프라인 구성 가능
- YAML 기반 워크플로우 구성으로 코드 버전 관리와 배포 연결

**적용 범위**:

- **프론트엔드 (Next.js)**: `npm install` → `lint` → `build`
- **백엔드 (Spring Boot)**: `./gradlew test` → `./gradlew build`
- **AI 서버 (FastAPI)**: `pip install -r requirements.txt` → `pytest`

---

### 2. 파이프라인 설계 및 구성

**2-1. 브랜치 전략 구성 요약**

| 브랜치 명 | 용도 설명 | 병합 대상 | 트리거 조건 |
| --- | --- | --- | --- |
| `main` | 운영 환경(배포용)에서 사용하는 가장 안정된 브랜치 | - | 배포 완료 시 유지 |
| `develop` | 전체 개발의 통합 브랜치 (feature, bugfix 등을 머지함) | main | 지속적인 통합 |
| `release/*` | 배포 전 최종 QA 및 테스트를 위한 브랜치 (버전 태깅용) | main | QA 테스트 완료 시 |
| `feature/*` | 새로운 기능 개발용 브랜치 (`feature/login`, `feature/signup` 등) | develop | PR 생성 or 머지 시 |
| `bugfix/*` | 개발 중 발견된 버그를 수정하는 브랜치 | develop | PR 생성 or 머지 시 |
| `hotfix/*` | 운영 중 발생한 긴급 이슈를 빠르게 수정하는 브랜치 (main에서 바로 분기) | main, develop | 즉시 배포 필요 시 |

---

**2-2. 주요 흐름 요약**

1. **기능 개발** → `feature/*` → `develop`
2. **개발 통합/테스트** → `develop`
3. **릴리즈 준비** → `release/*` → `main`
4. **운영 버그 긴급 수정** → `hotfix/*` → `main` + `develop`
5. **버그 수정 (개발 중)** → `bugfix/*` → `develop`

---

**2-3. GitHub Actions 트리거 설정** 

```yaml
on:
  push:
    branches:
      - main
      - develop
      - release/*
      - feature/*
      - bugfix/*
      - hotfix/*
  pull_request:
    branches:
      - main
      - develop
```

**2-4. CI 흐름도**

1. push 또는 pull_request 발생 (main / develop  / release 등 브랜치 기준)
2. 코드 checkout
3. 의존성 설치
4. Lint (프론트만 해당) / Test 실행
5. 빌드
    
    ```
    [Developer Commit or Pull Request]
            ↓
    [GitHub Actions 트리거: main, develop, release 등 브랜치]
            ↓
    [코드 Checkout]
            ↓
    [의존성 설치]
            ↓
    (Frontend) -> ESLint 실행
    (Backend)  -> Gradle Test 실행
    (AI)       -> pytest 실행
            ↓
    [Build 실행]
            ↓
    [빌드 결과 확인 / CI 상태 체크 (✅ or ❌)]
            ↓
    (성공 시) 배포 수동 or CD 연계 가능
    ```
    

---

**2-5. 서비스별 워크플로우**

1. 프론트엔드 (Next.js)
    - Node.js 18 사용
    - `npm install`, `npm run lint`, `npm run build`
2. 백엔드 (Spring Boot)
    - Java 21 사용
    - `./gradlew test`, `./gradlew build`

3. AI 서버 (FastAPI)

- Python 3.10 사용
- `pip install -r requirements.txt`, `pytest`

## 3. 기대 효과 및 정량적 개선

### 3.1. 도입 기대 효과

- 반복 작업 자동화 → **배포 시간 단축**
- 커밋/PR 시점에서 테스트 수행 → **오류 조기 발견**
- 코드 스타일 및 품질 일관성 유지 (lint/test 공통 적용)
- git과 배포 연결 → **롤백 및 이력 관리 용이**
- 브랜치별 CI → 협업 시 역할 분담 명확화

### 3.2. 정량 개선 지표

| 항목 | 개선 전 | 개선 후 |
| --- | --- | --- |
| 배포 시간 | 약 20~25분 (수작업) | 약 3~5분 (자동화) |
| 테스트 실행 | 생략 또는 수동 | 커밋 및 PR 시 자동 수행 |
| 코드 검증 기준 | 개발자마다 상이 | lint/test 기준 통일 |
| 롤백 가능 여부 | 배포 이력 없음 | git 이력 기반 롤백 가능 |

---