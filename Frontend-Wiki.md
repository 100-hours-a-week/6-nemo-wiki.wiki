# 프로젝트 이름 Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](여기에_프론트엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [유저 플로우 차트](#유저-플로우-차트)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 |

<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목 | 케이스 규칙 |
|-----|----------|
| 폴더명, 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase |
| 컴포넌트명 | PascalCase |

**Prettier**
| 옵션 | 값 | 설명 |
|-----|---|-----|
| trailingComma |  |  |
| tabWidth |  |  |
| semi |  |  |
| singleQuote |	 |  |
| bracketSpacing |  |  |
| jsxBracketSameLine |  |  |
| printWidth |  |  |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 |  |
| TypeScript 설정 |  |
| 글로벌 환경 |  |
| 무시 폴더 |  |
| 플러그인 |  |
| 커스텀 룰 |  |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main |  |
| dev |  |

**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 기능 추가 | feature/#이슈번호 |
| 버그 수정 | bug/#이슈번호 |
| 리팩토링 | refactor/#이슈번호 |

### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat |  |
| fix |  |
| docs |  |
| style |  |
| refactor |  |
| test |  |
| chore |  |
| design |  |
| comment |  |
| rename |  |
| remove |  |
| BREAKING CHANGE |  |
| HOTFIX |  |

### PR 컨벤션
예시: Feature - 메인 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 코드 구조 개선 | |  |
| 성능 개선 | |  |
| 코드/파일 제거 | |  |
| 버그 수정 | |  |
| 긴급 수정 | |  |
| 기능 추가 | |  |
| UI/스타일 수정 | |  |
| 변경 사항 되돌리기 | |  |
| 브랜치 병합 | |  |
| 주석 추가/수정 | |  |
| DB 관련 변경 | |  |

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 사용 라이브러리
### [선정 이유와 전략에 대한 문서 (링크)](https://www.notion.so/1d687f969ba080908f17c1f5f85e151d?pvs=4)

  | 기술 | 버전
-- | -- | --
런타임 | Node | 22.13.0
언어 | TypeScript | 5.7.3
코어 | Next.js, React.js | 15.3.1, 19.0.0
스타일링 | TailwindCSS, tailwind-variants | 4.1.4, 1.0.0
아키텍처 | FSD |  
상태관리 | Zustand | 5.0.3
빌드 | Webpack, Turbopack |  
패키지 매니저 | Pnpm | YarnBerry
인증 | Next-auth | 4.24.11
테스트 | Jest(Unit)/Playwright,Cypress(E2E) | 29.7.0/ 1.52.0. 14.3.2
애니메이션 | Framer-motion | 12.9.2
유효성 검사 | Zod, React-hook-form | 3.24.3, 7.56.1
디자인시스템 | Shadcn | 29.7.0
Mocking | Postman Mock Server | v11
기타 | eslint,es-toolkit, prettier, js-conefetti | 9.25.1, 1.36.0, 3.5.3, 0.12.0

<br />

## 유저 플로우 차트
### [Draw.io 링크](https://app.diagrams.net/#G1e7nN1oqraX8T1OTXxqUEpWDqd-Y8dBZK#%7B%22pageId%22%3A%22SL2EEUvOC3-JrASh9f2n%22%7D)
![6조 네모 유저 플로우 차트 drawio](https://github.com/user-attachments/assets/4f377969-65c6-4924-b021-9bd99e740e25)

<br />

## 디자인 시스템
### [1. 컬러 시스템]
![컬러시스템](https://github.com/user-attachments/assets/847223de-a7d3-4c1e-a7d0-a4c8a791fef1)

### [2. 폰트 시스템]
![타이포그래피](https://github.com/user-attachments/assets/8d234ba8-8486-42ed-a34e-d00d42625697)

### [3. 컴포넌트 구조](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 구성 내용 작성

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |