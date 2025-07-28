# 서비스별 CI/CD 파이프라인 문서

## 개요

프로젝트의 서비스별로 다른 CI/CD 전략을 사용합니다:
- **프론트엔드/백엔드**: GitOps 방식 (ArgoCD)
- **AI 서비스**: 직접 배포 방식 (v2 레거시)

## 아키텍처 구성

### 서비스 구성
- **프론트엔드**: React/Next.js 애플리케이션
- **백엔드**: Spring Boot 애플리케이션  
- **AI 서비스**: FastAPI + VLLM 연동
- **컨테이너 레지스트리**: AWS ECR
- **GitOps 도구**: ArgoCD
- **배포 환경**: Kubernetes (프론트/백엔드), EC2 (AI)

## CI 파이프라인 (통합)

### 공통 CI 과정
```bash
# 1. 환경 준비
AWS_REGION: ap-northeast-2
ENVIRONMENT: prod

# 2. 소스 코드 체크아웃
actions/checkout@v3

# 3. AWS 인증 및 ECR 로그인
AWS 자격증명 설정 → ECR 로그인

# 4. 이미지 태그 생성
TIME_TAG="prod-$(TZ=Asia/Seoul date +'%Y%m%d-%H%M')"

# 5. 빌드 환경 설정 및 의존성 설치
[서비스별 차이점 - 아래 참조]

# 6. AWS Secrets Manager에서 환경변수 로드
[서비스별 차이점 - 아래 참조]

# 7. 애플리케이션 빌드
[서비스별 차이점 - 아래 참조]

# 8. Docker 이미지 빌드 & ECR 푸시
docker build → docker push
```

### 서비스별 차이점

| 단계 | 프론트엔드 | 백엔드 | AI 서비스 |
|------|------------|---------|-----------|
| **트리거** | main 브랜치 | main 브랜치 | main 브랜치 |
| **빌드 환경** | Node.js 22 + pnpm 10.10.0 | JDK + Gradle | - |
| **의존성 설치** | pnpm install --frozen-lockfile | - | - |
| **Secrets 로드** | 전체 JSON → GITHUB_ENV | 개별 변수 추출 | - |
| **빌드 명령** | pnpm build | ./gradlew clean build | - |
| **이미지 태그** | 날짜 + 시간 | 날짜 + 시간 | 날짜 + 시간 |

### ECR 이미지 저장 태그 예시 
<img width="576" height="240" alt="스크린샷 2025-07-28 오후 5 22 02" src="https://github.com/user-attachments/assets/3356e656-c45f-478f-8cd1-7fcf0bb2fce1" />


## CD 파이프라인

### GitOps 방식 (프론트엔드/백엔드)

#### 1. ArgoCD Image Updater가 자동으로 처리
```
[CI 완료] ECR 이미지 푸시 완료
    ↓
[자동 감지] ArgoCD Image Updater가 새 이미지 감지
    ↓
[자동 업데이트] 6-nemo-cloud Repository 접근 → values.yaml 이미지 태그 업데이트
    ↓
[자동 커밋] Git Repository에 변경사항 커밋 & 푸시
    ↓
[자동 배포] ArgoCD가 Git 변경사항 감지 → K8s 클러스터 동기화
    ↓
[자동 완료] 새 Pod 배포 → 헬스체크 & 롤링 업데이트 → 배포 완료
```

**특징:**
- **완전 자동화**: 개발자가 코드만 푸시하면 모든 과정이 자동으로 진행
- **Git 기반**: 모든 변경사항이 Git에 기록되어 추적 가능
- **선언적 배포**: 원하는 상태를 Git에 선언하면 ArgoCD가 현재 상태를 맞춤
- **롤백 용이**: Git 히스토리를 통해 이전 버전으로 쉽게 롤백

### 레포 접근 파일 변경 및 깃 자동 커밋 예시

<img width="609" height="201" alt="스크린샷 2025-07-28 오후 5 23 23" src="https://github.com/user-attachments/assets/6944ca01-35bc-4d0d-863a-3b44f12434cb" />


#### 2. ArgoCD 설정 예시
```yaml
# Frontend values.yaml (자동 업데이트됨)
image:
  repository: 084375578827.dkr.ecr.ap-northeast-2.amazonaws.com/frontend
  tag: prod-20250728-1530  # ArgoCD Image Updater가 자동 업데이트
  pullPolicy: Always

# Backend values.yaml (자동 업데이트됨)
image:
  repository: 084375578827.dkr.ecr.ap-northeast-2.amazonaws.com/backend
  tag: prod-v3.0.0  # ArgoCD Image Updater가 자동 업데이트
  pullPolicy: Always
```

### 직접 배포 방식 (AI 서비스)

#### 1. 수동 SSH 배포 과정
```
[CI 완료] ECR 이미지 푸시 완료
    ↓
[수동 실행] GitHub Actions에서 EC2로 SSH 접속
    ↓
[수동 배포] deploy.sh 스크립트 실행
    ↓
[환경 설정] AWS Secrets Manager → .env 파일 생성
    ↓
[컨테이너 교체] docker-compose down → up -d
    ↓
[헬스체크] AI 서비스 & VLLM 서버 연결 확인
    ↓
[알림] Discord 웹훅으로 배포 상태 알림
```

**특징:**
- **수동 개입**: GitHub Actions에서 직접 SSH로 서버 접속
- **즉시 배포**: Git 커밋 없이 바로 컨테이너 교체
- **런타임 환경변수**: 배포 시점에 Secrets Manager에서 .env 파일 생성
- **레거시 방식**: v2에서 사용하던 방식 유지

#### 2. deploy.sh 핵심 기능
```bash
# 1. ECR에서 최신 이미지 풀
docker pull $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/ai:$IMAGE_TAG

# 2. 런타임 환경변수 생성 (Git 커밋 없음)
SECRET_JSON=$(aws secretsmanager get-secret-value --secret-id ai-env-prod)
echo "$SECRET_JSON" | jq -r 'to_entries[] | "\(.key)=\(.value)"' > .env

# 3. VLLM 연동 설정
echo "VLLM_ENDPOINT=http://43.201.176.48:8002" >> .env

# 4. 컨테이너 즉시 교체
docker-compose down && docker-compose up -d

# 5. 헬스체크 수행
curl http://localhost:8000/health
curl http://43.201.176.48:8002/v1/models
```

## 배포 방식 핵심 차이점

| 구분 | GitOps (프론트/백엔드) | 직접 배포 (AI) |
|------|----------------------|----------------|
| **자동화 수준** | 완전 자동 (코드 푸시만) | 반자동 (CI 트리거 필요) |
| **Git 관리** | 모든 변경사항 Git 기록 | Git 기록 없음 |
| **배포 속도** | ArgoCD 동기화 시간 소요 | 즉시 배포 |
| **롤백 방식** | Git 히스토리 기반 | 수동 컨테이너 관리 |
| **환경변수** | 빌드 시 주입 | 런타임 .env 생성 |
| **모니터링** | ArgoCD Dashboard | Discord + Docker logs |
| **장애 대응** | 자동 복구 (self-heal) | 수동 개입 필요 |

## Secrets Manager 사용 패턴

### 빌드 시 사용 (GitOps)
```yaml
# 프론트엔드: Next.js 빌드용 환경변수
frontend-env-prod:
  NEXT_PUBLIC_API_URL: "https://api.example.com"
  NEXT_PUBLIC_GA_ID: "GA-XXXXXXX"
  BUILD_API_KEY: "secret-key"

# 백엔드: Spring Boot 빌드용 환경변수
backend-env-prod:
  SENTRY_AUTH_TOKEN: "token"
  SENTRY_DSN: "dsn-url"
  SPRING_PROFILES_ACTIVE: "prod"
```

### 런타임 사용 (직접 배포)
```yaml
# AI 서비스: 컨테이너 실행용 환경변수
ai-env-prod:
  OPENAI_API_KEY: "sk-xxxx"
  CREDENTIAL_PATH: "/app/credentials.json"
  DATABASE_URL: "mysql://..."
  VLLM_ENDPOINT: "http://43.201.176.48:8002"
```


## 보안 및 환경 관리

### GitHub Secrets (CI용)
```yaml
AWS_ACCESS_KEY_ID          # ECR 접근용
AWS_SECRET_ACCESS_KEY      # ECR 접근용  
AWS_ACCOUNT_ID            # ECR 레지스트리 주소
EC2_PRIVATE_KEY           # AI 서버 SSH 키
EC2_HOST                  # AI 서버 주소
```

### AWS Secrets Manager (애플리케이션용)
```yaml
frontend-env-prod         # 프론트엔드 빌드 환경변수
backend-env-prod          # 백엔드 빌드 환경변수
ai-env-prod              # AI 런타임 환경변수
```

## 배포 플로우 요약

### GitOps 방식 (자동화)
```
개발자 코드 푸시 → CI 빌드 & ECR 푸시 → ArgoCD Image Updater 자동 감지 → 
Helm Chart 자동 업데이트 → Git 자동 커밋 → ArgoCD 자동 동기화 → K8s 자동 배포
```

### 직접 배포 방식 (반자동)
```
개발자 코드 푸시 → CI 빌드 & ECR 푸시 → GitHub Actions SSH 접속 → 
deploy.sh 수동 실행 → .env 생성 → 컨테이너 교체 → 헬스체크 → Discord 알림
```

## 결론

### GitOps의 장점 (프론트/백엔드)
- **완전 자동화**: 개발자는 코드에만 집중
- **추적 가능**: 모든 배포가 Git에 기록
- **안정성**: 선언적 상태 관리로 일관성 보장
- **복구 용이**: Git 기반 롤백으로 빠른 장애 대응

### 직접 배포의 장점 (AI)
- **즉시성**: 복잡한 동기화 과정 없이 바로 배포
- **유연성**: 특수한 GPU/VLLM 환경에 최적화
- **단순함**: 복잡한 GitOps 설정 불필요
- **제어**: 세밀한 배포 과정 제어 가능

**하이브리드 접근으로 각 서비스의 특성에 맞는 최적화된 배포 전략을 구현했습니다.**