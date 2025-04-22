# 프로젝트 이름 Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](여기에_프론트엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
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
기술 근거
https://www.notion.so/1d687f969ba080908f17c1f5f85e151d?pvs=4


  |  
-- | --
언어 | TypeScript
코어 | Next.js
스타일링 |  
아키텍처 |  
상태관리 |  
빌드 |  
패키지 매니저 |  
인증 | Auth.js(구 Next-Auth)
테스트 |  
Mock |  
기타 |  

<h1>1. 언어</h1>
<p>후보군: JavaScript, TypeScript</p>
<h3>TypeScript v5.8.3</h3>
<p>JS가 아닌 TS를 선택한 이유는, 빌드 시간에 미리 오류를 찾아냄으로써 휴먼 에러를 방지하고 웹 서비스를 안정적으로 운영하는 데에 큰 도움이 됩니다.</p>
<p>예측 불가능한 버그를 사전에 방지함으로써 서비스 안정성과 유지보수성을 높이기 위한 선택입니다.</p>
<p>&lt;aside&gt;
❓</p>
<p>단순히 좋은 테스트 코드와 코드 컨벤션으로도 비슷한 안정성을 얻을 수 있다고 생각하는데, TypeScript가 이러한 단점들을 상쇄할 만큼 실질적인 가치를 제공할까?</p>
<p>TypeScript는 분명 추가적인 개발 시간과 빌드 복잡성이라는 비용이 있습니다. 하지만 제 경험상 이 투자는 중장기적으로 큰 가치를 창출합니다.</p>
<p>테스트 코드와 컨벤션만으로는 잡아내기 어려운 문제들이 있습니다.</p>
<p>예를 들어, 이전 프로젝트에서 API 응답 형태가 변경되었을 때, JavaScript였다면 런타임에서만 발견되었을 오류를 TypeScript는 즉시 컴파일 단계에서 발견해 수십 개의 잠재적 버그를 사전에 방지했습니다.</p>
<p>또한, 초기에는 개발 속도가 다소 느려졌지만 프로젝트 규모가 커질수록 버그 수정과 기능 추가 시간이 오히려 단축되어 장기적으로는 개발 생산성이 향상되었습니다.</p>
<p>따라서, 물론 모든 프로젝트에 TypeScript가 필요하진 않지만, 복잡하고 장기적인 프로젝트에서는 그 가치가 투자 비용을 크게 상회한다고 생각합니다.</p>
<p>&lt;/aside&gt;</p>
<p><strong>버전 5.8.3을 선택한 이유</strong></p>
<p>우리 프로젝트에서 사용하는 Next 15는 최소 TypeScript 5.1.3 이상의 버전이 요구됩니다.</p>

정확한 타입 추론 | return 문 내의 조건부 반환 타입에 대한 향상된 검사로 오류 방지
-- | --
향상된 성능 | 프로젝트 로딩 및 업데이트 시의 속도 개선
모듈 호환성 강화 | ESM과 CommonJS 간의 원활한 상호 운용성 제공
유연한 실행 옵션 | --erasableSyntaxOnly를 통한 런타임에 영향 없는 구문 제거 가능


<p>React.js</p>
<ul>
<li>기존 JS 문법을 따록 JS 친화적이고 자유로운 사용이 가능</li>
<li>여러 풍부한 기능 라이브러리 활용가능</li>
</ul>
<p>Vue.js</p>
<ul>
<li>HTML 베이스 템플릿의 제한된 문법 (규모가 방대해질 때 유지보수성을 높여줄 수 있음), 간결한 사용법, 자유도 떨어짐</li>
<li>직관적인 문법</li>
</ul>
<p><strong>SSR 프레임워크 선택이유</strong></p>
<p>저희 서비스는 ‘모임 홍보’의 측면과 ‘모임의 많은 정보’라는 특성 2가지를 가지고 있습니다. 특성에 근거하여 서버 사이드 렌더링 프레임워크를 선택한 근거는 다음과 같습니다.</p>
<ol>
<li><strong>모임의 홍보를 위한 검색 엔진 최적화</strong></li>
</ol>
<ul>
<li>모임 홍보가 핵심 기능이라면 검색 엔진을 통한 유입이 매우 중요하다. (SEO)</li>
<li>이벤트나 모임 제목, 설명, 장소 등의 키워드로 검색했을 때 상위에 노출되어 모임에 대해 홍보를 할 수 있어야 한다.</li>
</ul>
<ol>
<li><strong>많은 데이터를 보여주는 모임 상세 페이지</strong></li>
</ol>
<ul>
<li>모임 상세 페이지에 참가자 목록, 과거 모임 기록, 리뷰, 사진 갤러리 등 많은 데이터가 포함되어 있다면, CSR에서는 초기 로딩 시 많은 API 호출이 필요하다.</li>
<li>데이터가 많은 페이지에서 CSR은 로딩 상태가 길어질 수 있고, 이는 사용자 이탈률 증가로 이어질 수 있다.</li>
<li>서버 사이드 렌더링은 서버에서 이미 필요한 데이터를 가져와 렌더링된 HTML을 전송하므로 사용자에게 더 빠르게 콘텐츠를 보여줄 수 있다.(Time To First Contentful Paint 개선).</li>
<li>정적 사이트 렌더링을 활용하여 빌드 시점에 렌더링한다면 사용자가 모임을 서칭하는 과정에서 빠른 페이지 전환을 통해 질 높은 사용자 경험을 제공할 수 있을 것이라 판단하였다.</li>
</ul>
<p><strong>리액트만을 이용하여 SEO 설정할 때 따르는 단점</strong></p>
<ul>
<li>robots.txt: 구글봇(구글 웹 크롤러 봇) 에게 수집 정보를 알려주는 파일이지만 페이지별로 보일러코드가 중첩된다는 단점이 있다.</li>
<li>sitemap.xml**:** 사이트에 있는 페이지, 동영상 및 기타 파일과 각 관계에 관한 정보를 제공하는 파일</li>
<li>React Snap: React18버전부터 제대로 지원되지 않아 17버전으로 다운그레이드 해야 한다.</li>
<li>React Helmet Async: 메타데이터 설정을 위해 해당 라이브러리와 같은 추가적인 설치가 필요하다.</li>
<li>Puppeteer과 Prerender: 프리렌더링을 해줄 수 있는 라이브러리이지만 Next에서 별도의 설정없이 프리렌더링을 해주는 것과 별개로 config 파일에 별도의 명시적으로 설정하는 과정을 거쳐줘야 한다.</li>
</ul>
<p>또한, 리액트로 pre-render을 구현하더라도 Next에서 제공되는 ISR처럼 정적 페이지의 성능을 유지하면서도 데이터를 최신 상태로 유지할 수 있는 기능이 부족합니다. React에서는 이를 구현하기 위해 복잡한 작업이 필요하지만, Next.js는 간단한 설정만으로 가능합니다.</p>
<p>따라서 SEO가 중요한 프로젝트에서는 <strong>Next.js</strong>가 개발 효율성과 결과물 품질 측면에서 더 나은 선택이라고 생각합니다.</p>
<p><strong>Next.js 선택 이유</strong></p>
<ol>
<li>
<p><strong>다양한 렌더링 옵션</strong></p>
<p>정적/서버 렌더링(SSG, SSR), 글로벌 캐싱과 정적 증분 재생성(ISR)의 방식을 모두 제공하여 다양한 렌더링 전략을 세울 수 있습니다.</p>
<p>React 18버전 이후로 도입된 React Server Component와의 통합으로 인해, Next.js에서 SSR,SSG,ISR 구현이 단순화되어 만족스러운 개발자 경험(DX)을 느꼈습니다.</p>
</li>
<li>
<p><strong>이미지 최적화 (next/image)</strong>
자동 리사이징, WebP 변환, lazy loading 등 자동으로 이미지 최적화를 해주기 때문에 생산성 향상</p>
</li>
<li>
<p><strong>SEO 설정과 팀 기술 적응도</strong>
SEO 설정을 위한 Next.js의 서버 사이드 렌더링, 메타 태그 등의 용이한 기능과 그에 따른 프론트엔드 팀원의 기술 적응도에 따른 종합적 판단입니다.</p>
</li>
<li>
<p><strong>React.js를 기반한 메타 프레임워크</strong></p>
<p>프로젝트에서 사용할 Date Picker, Calendar 등의 검증된 컴포넌트 라이브러리가 리액트 생태계에는 풍부하기 때문에 이를 활용하여 개발 속도를 높일 수 있다고 생각됩니다.</p>
</li>
</ol>
<p>정리하자면, 우리팀의 상황과 서비스 특성을 고려하고, Next.js의 넓은 개발 생태계가 주는 이점과 특성으로 인한 종합적인 판단으로 Next.js를 선택하였습니다.</p>
<hr>
<h2>2.3 버전</h2>
<p>기술별로 현재 서비스와 개발 상황에 맞는 특성과 장점을 살펴보고 호환성을 검토하여 버전을 선택한 이유를 정리하였습니다.</p>
<h3>Next 15.3.1</h3>
<p>2024년 10월 21 (버전 안정화)</p>
<ol>
<li><strong>App router 방식의 이점 (13버전 이후)</strong></li>
</ol>
<p>Page router → App router 브레이킹 체인지</p>
<ul>
<li>Page Router에서는 페이지 컴포넌트 단위로 SSR을 실행할 수 있는 환경과 다르게, App Router에서는 컴포넌트 단위로 서버/클라이언트 렌더링을 선택할 수 있습니다</li>
<li>App router 방식에서는 React 18 버전 이후로 도입된 React Server Component 기능을 병합함으로써 얻을 수 있는 가장 큰 이점들은 다음과 같습니다.
<ul>
<li>페이지 단위가 아닌 컴포넌트 단위로 서버/클라이언트 렌더링을 선택할 수 있습니다.</li>
<li>기본적으로 모든 컴포넌트들이 Next 라우팅 함수를 적용하지 않더라도 기본적으로 서버 사이드 렌더링이 됩니다.</li>
<li>모든 컴포넌트를 하이드레이션 하지 않고 클라이언트 컴포넌트의 JS 번들 코드만 가져와 하이드레이션을 함으로써 JS 번들 크기를 줄일 수 있습니다.</li>
</ul>
</li>
</ul>
<ol>
<li><strong>Next 14 → Next 15 브레이킹 체인지</strong></li>
</ol>
<ul>
<li>headers, cookies, params, searchParams가 모두 비동기 처리로 변경되었다. (await 필수적)</li>
</ul>
<p>→ Next 14에서 실행되는 코드가 Next 15에서 더 이상 실행되지 않을 포인트</p>
<ul>
<li>(GET 메소드 요청 시) 캐싱 옵션이 기본 default로 설정되지 않고, ‘force-static’ 옵션을 명시해야 캐싱 처리할 수 있다**.**</li>
</ul>
<p>→ 캐싱이 기본적으로 설정되었을 때의 문제점을 해결할 것이라 예상</p>
<p>→ 해당 문제점에 대한 경험) 로그인 후 설정된 시간(예. 30초)이 지나지 않고 로그아웃 했을 시, 화면에 캐싱된 정보들이 그대로 남아있어서 따로 router.refresh 해주어야 했다.</p>
<p>최종적으로, 위의 이점과 15.3.1이 Next 공식문서에서 Stable 버전으로 지정되어 있는 것을 종합으로 해당 버전을 선택하였습니다.</p>
<p>&lt;aside&gt;
💡</p>
<p><strong>최소 버전 호환성</strong>
최소 TS 4.5.2를 요구하고 App router의 서버 컴포넌트를 사용하려면 TS 5.1.3 이상과 React 18.2.8 이상을 사용해야 합니다.
(참고: <a href="https://nextjs.org/docs/13/app/building-your-application/configuring/typescript#async-server-component-typescript-error">**Async Server Component TypeScript Error</a>)**</p>
<p>&lt;/aside&gt;</p>
<hr>
<h3>React 19</h3>
<p>Next 15에서 최소 React 18.2.8 이상이 요구됩니다.</p>
<p><strong>주요 변화와 이점</strong></p>
<ul>
<li>React use() 훅을 통해 단순한 사용으로 서버 컴포넌트 내의 비동기 처리를 구현할 수 있습니다.</li>
<li>React 코드를 자동으로 최적화하여 useMemo, useCallback 등의 훅 사용을 줄이고, 성능을 향상시킬 수 있는 컴파일러가 도입되었습니다</li>
<li>동시렌더링 지원(Concurrent Rendering)을 기본 모드로 지원합니다. React 18의 동기 렌더링에 의존하지 않고 React 19는 동시성을 활용하여 UI 업데이트를 더 작은 비동기 작업으로 세분화합니다.</li>
</ul>
<h3>Node 22.14.0</h3>
<ul>
<li><strong>2025년 02월11</strong>일 Node 22.14.0이 LTS 버전으로 승격하였습니다.</li>
<li>Next 15는 최소 Node 18.17.0 이상을 요구합니다.</li>
<li>Node 18이 2025년 4월에 종료 예정이므로, 사용자들이 Node.js 버전 20 또는 22로 업그레이드를 계획해야 하므로, 최신 프로젝트를 20 버전으로 시작한다면 추후 업그레이드 해야 할 소요가 있습니다.</li>
<li>주요 브레이킹 체인지
<ul>
<li>require() 로 ESM을 동기 로딩 가능 → 레거시 코드와의 호환성 증가</li>
<li>ws 설치 없이 내장 WebSocket 클라이언트 지원</li>
<li>glob/globAsync 함수가 기본 내장되어 지원</li>
</ul>
</li>
</ul>
<h1>3. 스타일링</h1>
<p>후보군: SCSS, Emotion, StyledComponents, TailwindCSS</p>
<h3>CSS-in-JS vs CSS 전처리기 vs CSS 프레임워크</h3>
<ol>
<li><strong>CSS-in-JS</strong></li>
</ol>
<p><strong>장점</strong></p>
<ul>
<li>컴포넌트 모듈화를 통한 재생산성 향상</li>
<li>편리한 동적 스타일링
<ul>
<li>JS 파일 수준에서 동적 스타일링을 할 수 있기에 확실히 타 라이브러리보다 편리합니다.</li>
</ul>
</li>
<li>지역 스코프 스타일을 통한 클래스명 충돌을 방지
<ul>
<li>실제 클래스명이 중복 가능성이 높으면 유지보수성을 심하게 저하시켰던 경험이 있습니다. 하지만 이러한 부분은 CSS-in-JS 말고도 다른 선택지도 충분히 존재합니다 (e.g. CSS module)</li>
</ul>
</li>
</ul>
<p><strong>단점</strong></p>
<ol>
<li>MUI와 호환성이 우수하지만, MUI 자체가 커스텀이 제한적이어 우리 프로젝트에는 사용성 제한</li>
<li>SSR 및 혹은 또는 컴포넌트 라이브러리를 사용할 때 에러 발생률 증가 (github 수많은 이슈)</li>
<li>CSS-in-JS는 번들 크기</li>
<li>런타임에 동작하기 때문에 렌더링 퍼포먼스가 떨어진다는 성능 이슈 무시 불가
(규모에 따라 무시할 수준이긴 하지만, Emotion을 사용하지 않을 때 60%라는 성능차이)</li>
</ol>
<p><strong>성능 분석 비교</strong></p>
<p><img src="attachment:19b38ea8-8643-484b-bc59-b460328165a0:image.png" alt="image.png"></p>
<ul>
<li><strong>측정 결과</strong>
<ul>
<li>첫 렌더링 소요되는 시간 빠른순
<ul>
<li>TailwindCSS &gt; SCSS &gt; Emotion</li>
</ul>
</li>
<li>렌더링에 평균적으로 소요되는 시간(<code>Average actual duration</code>)/ 리렌더링 50회
<ol>
<li>tailwind css : 0.27ms</li>
<li>SCSS : 0.35ms</li>
<li>Emotion : 0.48ms</li>
</ol>
</li>
</ul>
</li>
</ul>
<p>결과적으로, Emotion(CSS-in-JS)가 상대적으로 렌더링 시간이 느린 것을 확인할 수 있다.</p>
<p>&lt;aside&gt;
💡</p>
<h3>결과 정리</h3>
<ul>
<li><strong>런타임 오버헤드</strong></li>
</ul>
<p>: 대부분의 CSS-in-JS 라이브러리(styled-components, emotion 등)는 런타임에 스타일을 생성하고 DOM에 삽입합니다. 이 과정은 JavaScript 실행 시간과 리소스를 소비합니다.</p>
<ul>
<li><strong>번들 크기 증가</strong></li>
</ul>
<p>: CSS-in-JS 라이브러리는 JavaScript 번들 크기를 증가시켜 초기 로드 시간에 영향을 줍니다.</p>
<h3><strong>TailwindCSS는 어떻게 SCSS 혹은 일반 CSS보다도 렌더 시간이 빠를까?</strong></h3>
<ul>
<li><strong>빌드 타임 최적화</strong></li>
</ul>
<p><strong>:</strong> 빌드 타임에 중복 클래스를 제거하여 CSS 파일 크기가 작다.</p>
<ul>
<li><strong>정적 CSS</strong></li>
</ul>
<p><strong>:</strong> 미리 정의된 정적 클래스로 인해 스타일 계산이 필요 없다.</p>
<p>&lt;/aside&gt;</p>
<p><strong>결론적으로,</strong> 컴포넌트 라이브러리의 사용성에 대한 측면과 무시할 수 없는 성능 이슈, Next를 사용하는 우리 앱에서 에러 발생률이 증가될 요소가 있는 방식은 치명적이므로 CSS-in-JS는 배제하기로 하였습니다.</p>
<ol>
<li><strong>CSS 전처리기</strong></li>
</ol>
<p><strong>SCSS</strong>는 CSS 전처리기로, 변수, 중첩, 믹스인 등 강력한 기능을 사용하여 CSS를 더욱 효율적으로 작성하고 관리할 수 있습니다.</p>
<p>SCSS이 우리 서비스에 적합한지 알아보기 위해 단점을 먼저 정리해보았습니다.</p>
<p><strong>단점</strong></p>
<ul>
<li><strong>네이밍 컨벤션 관리</strong>: 프로젝트가 커질수록 일관된 클래스 네이밍을 유지하기 어려워집니다.</li>
<li><strong>깊은 중첩으로 인한 가독성 저하</strong>: 중첩(nesting) 기능을 과도하게 사용하면 복잡한 선택자가 생성되어 디버깅이 어려워집니다.</li>
<li><strong>스타일 충돌</strong>: 전역 네임스페이스 사용으로 의도치 않은 스타일 충돌이 발생할 가능성이 높습니다.</li>
</ul>
<p>가독성 향상과 유지보수성, 스타일링 충돌과 같은 문제를 근본적으로 해결하기 위해 부족함을 느껴 CSS 전처리기를 제외하기로 하였습니다.</p>
<ol>
<li><strong>CSS프레임워크</strong></li>
</ol>
<p><strong>Tailwind CSS</strong>는 빠른 스타일링과 일관된 디자인 시스템 구축을 우선시하는 경우에 매력적인 선택지입니다.</p>
<ul>
<li>shadcn/ui와 같은 디자인시스템 라이브러리와 호환성도 우수</li>
<li>Next.js 팀의 적극적인 권장으로 완벽한 호환을 보장</li>
<li>(중요) 유틸리티 클래스를 태그에 삽입하여 스타일링하므로 클래스 작명에 대한 시간 소요가 필요없다.</li>
<li>일관된 디자인 시스템 구축이 용이하다 (tailwind.config.ts 설정)</li>
<li>모든 라이브러리 통틀어 빠른 렌더링 시간이라는 성능 이점</li>
</ul>
<h3>TailwindCSS 단점을 보완하기 위한 전략</h3>
<p>단순히 유틸리티 클래스로 html 태그에 작성함으로써 얻는 이점도 있지만, HTML 코드가 비대해지고, 유지보수하기 어려워질 수 있다는 단점이 있습니다.</p>
<p>실제 TailwindCSS로 개발하면서 볼륨이 큰 컴포넌트는 클래스 중복과 가독성 저하의 문제는 지속적인 고민이었습니다.</p>
<p>이를 해결하기 위해 아래 2가지의 전략을 세웠습니다.</p>
<ol>
<li>cva 라이브러리와의 조합</li>
</ol>
<p>: 공통 컴포넌트화 시키고 자바스크립트 선언형으로 관리하는 방법</p>
<pre><code class="language-jsx">import { cva } from 'class-variance-authority';

const button = cva('px-4 py-2 rounded', {
  variants: {
    intent: {
      primary: 'bg-blue-500 text-white',
      secondary: 'bg-gray-200 text-black',
    },
  },
});
</code></pre>
<ol>
<li>@apply 디렉티브 사용</li>
</ol>
<p>: @apply 디렉티브를 사용함으로써 중복되는 코드를 하나의 클래스를 묶어 추상화 관리</p>
<pre><code class="language-jsx">/* styles.css */
.edge-pattern {
  @apply px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600;
}
/* button.js */
&lt;div class=&quot;edge-pattern&quot;&gt;클릭&lt;/button&gt;
</code></pre>
<p><strong>최종적으로</strong>, 다른 CSS 라이브러리와의 통합에 대한 제한점과 우리 서비스의 기술 상황과의 종합적인 고려를 통해 TailwindCSS를 선택하였습니다.</p>
<h3>버전 선택</h3>
<p><strong>TailwindCSS v4.1</strong></p>
<ul>
<li>이전 버전에서의 고질적인 문제인 ‘빌드 속도’ 개선 (빠른 고성능 빌드 엔진 탑재)
<ul>
<li>새로운 고성능 엔진으로 전체 빌드 속도가 3.78% 빨라짐.</li>
<li>새로운 CSS 추가 시 빌드 속도: 8x 향상</li>
<li>CSS가 추가되지 않은 빌드는 182배 더 빨라짐</li>
</ul>
</li>
<li>더 직관적인 개발자 경험
<ul>
<li>tailwind.config.ts 파일에서 전역 스타일을 관리하지 않고, CSS 파일에서 가능해짐</li>
<li>유연하고 쉬운 디자인 시스템 설계가 가능해질 것이라 예상됨</li>
</ul>
</li>
</ul>
<p>전체 변경사항 다이어그램</p>
<p><img src="attachment:32b9f7b4-2f17-4e83-9fe5-816bde3b9acd:image.png" alt="image.png"></p>
<h1>4. 프론트엔드 아키텍처</h1>
<ul>
<li>FSD</li>
</ul>
<p><a href="https://youtu.be/xIeUF8dsjpo?si=QmWQyDCD2kulhp7e">https://youtu.be/xIeUF8dsjpo?si=QmWQyDCD2kulhp7e</a></p>
<h1>5. 전역상태관리</h1>
<p>후보군: Jotai, Redux, Recoil, Zustand, ContextAPI</p>
<h3>Zustand를 Redux 대신 프로젝트에 도입하는 근거</h3>
<ol>
<li>간결한 보일러플레이트</li>
</ol>
<ul>
<li>Redux는 액션 타입, 액션 생성자, 리듀서 등 많은 보일러플레이트 코드가 필요합니다.</li>
<li>Zustand는 스토어 생성과 사용이 단순하여 코드량이 대폭 감소합니다.</li>
</ul>
<pre><code class="language-jsx">
javascript
// Zustand 예시
import create from 'zustand'

const useStore = create((set) =&gt; ({
  count: 0,
  increment: () =&gt; set(state =&gt; ({ count: state.count + 1 })),
}))

</code></pre>
<ol start="2">
<li>러닝 커브 감소</li>
</ol>
<ul>
<li>Redux는 불변성, 미들웨어, 셀렉터 등 여러 개념을 이해해야 합니다.</li>
<li>Zustand는 React hooks와 유사한 API로 새로운 팀원의 적응 시간이 단축됩니다.</li>
</ul>
<ol start="3">
<li>성능 최적화</li>
</ol>
<ul>
<li>Zustand는 컴포넌트 리렌더링을 최소화하는 선택적 구독 시스템을 제공합니다.</li>
<li>필요한 상태만 구독하여 불필요한 리렌더링을 방지합니다.</li>
</ul>
<pre><code class="language-jsx">
javascript
// 필요한 상태만 구독
const count = useStore(state =&gt; state.count)

</code></pre>
<ol start="4">
<li>미들웨어 간소화</li>
</ol>
<ul>
<li>Redux는 미들웨어 설정이 복잡하지만, Zustand는 간단한 방식으로 미들웨어를 적용할 수 있습니다.</li>
<li>redux-thunk, redux-saga 같은 별도 라이브러리 없이 비동기 작업 처리가 가능합니다.</li>
</ul>
<ol start="5">
<li>번들 크기 감소</li>
</ol>
<ul>
<li>Redux + React-Redux + Redux Toolkit의 번들 크기보다 Zustand가 훨씬 작습니다.</li>
<li>애플리케이션의 초기 로딩 시간과 성능에 긍정적 영향을 줍니다.</li>
</ul>
<!-- notionvc: 6161a08a-614c-423e-85f3-23eecd92b974 --># 1. 언어

후보군: JavaScript, TypeScript

### TypeScript v5.8.3

JS가 아닌 TS를 선택한 이유는, 빌드 시간에 미리 오류를 찾아냄으로써 휴먼 에러를 방지하고 웹 서비스를 안정적으로 운영하는 데에 큰 도움이 됩니다.

예측 불가능한 버그를 사전에 방지함으로써 서비스 안정성과 유지보수성을 높이기 위한 선택입니다.

<aside>
❓

단순히 좋은 테스트 코드와 코드 컨벤션으로도 비슷한 안정성을 얻을 수 있다고 생각하는데, TypeScript가 이러한 단점들을 상쇄할 만큼 실질적인 가치를 제공할까?

TypeScript는 분명 추가적인 개발 시간과 빌드 복잡성이라는 비용이 있습니다. 하지만 제 경험상 이 투자는 중장기적으로 큰 가치를 창출합니다.

테스트 코드와 컨벤션만으로는 잡아내기 어려운 문제들이 있습니다.

예를 들어, 이전 프로젝트에서 API 응답 형태가 변경되었을 때, JavaScript였다면 런타임에서만 발견되었을 오류를 TypeScript는 즉시 컴파일 단계에서 발견해 수십 개의 잠재적 버그를 사전에 방지했습니다.

또한, 초기에는 개발 속도가 다소 느려졌지만 프로젝트 규모가 커질수록 버그 수정과 기능 추가 시간이 오히려 단축되어 장기적으로는 개발 생산성이 향상되었습니다. 

따라서, 물론 모든 프로젝트에 TypeScript가 필요하진 않지만, 복잡하고 장기적인 프로젝트에서는 그 가치가 투자 비용을 크게 상회한다고 생각합니다.

</aside>

**버전 5.8.3을 선택한 이유**

우리 프로젝트에서 사용하는 Next 15는 최소 TypeScript 5.1.3 이상의 버전이 요구됩니다.

| **정확한 타입 추론** | `return` 문 내의 조건부 반환 타입에 대한 향상된 검사로 오류 방지 |
| --- | --- |
| **향상된 성능** | 프로젝트 로딩 및 업데이트 시의 속도 개선 |
| **모듈 호환성 강화** | ESM과 CommonJS 간의 원활한 상호 운용성 제공 |
| **유연한 실행 옵션** | `--erasableSyntaxOnly`를 통한 런타임에 영향 없는 구문 제거 가능 |

**tsconfig.json 설정**

안정성, 최적화, 생산성 향상을 위한 옵션 설정 정리

```json
{
  "compilerOptions": {
    "target": "ES2022", // 최신 JS 문법 사용을 위한 설정
    "module": "ESNext", // 트리쉐이킹과 번들러 호환성 확보
    "strict": true, // 타입 안정성 극대화 및 버그 예방 (개발모드)
    "noUnusedLocals": true, // 불필요한 코드 제거 및 유지보수성 향상
    "noUnusedParameters": true, // 사용하지 않는 인자 제거로 코드 명확성 향상
    "moduleResolution": "bundler", // bundler 기반 환경(Vite, Next.js 등)에 최적화
    "esModuleInterop": true, // CommonJS 모듈 호환성 확보 (import 사용 시 유연성 증가)
    "forceConsistentCasingInFileNames": true, // OS 간 경로 대소문자 충돌 방지
    "resolveJsonModule": true, // JSON import 가능 (환경 설정, 메시지 등 유용)
    "baseUrl": ".", // 절대 경로 기반 import를 위한 전제 설정
    "paths": { // 경로 별칭 설정 (추후 추가)
      "@app/*": ["./src/app/*"],
      "@components/*": ["./src/components/*"],
      "@lib/*": ["./src/lib/*"],
      "@public/*": ["./public/*"],
      "@service/*": ["./service/*"]
    }
    "isolatedModules": true, // 파일 단위 트랜스파일을 위한 필수 옵션(Next에서 이점)
    "skipLibCheck": true // 외부 타입 검사 생략으로 빌드 속도 개선
  }
```

타입스크립트 레퍼런스 찾아보며 알게 된 근황

- tsc (TS 컴파일러)는 현재 TS로 구현되어 있는데, 이를 전부 Go 언어로 교체하고 있다고 한다.
- 컴파일 속도가 10배 더 빨라졌다고 한다.
- 대부분의 코드를 AI를 통해 마이그레이션 했다고 한다.
- TS 7 버전 이상부터 정식 도입이 예정되어있어 아직은 멀었다.

# 2. 코어 프레임워크

## 2.1 MPA or SPA

MPA 방식으로 개발했던 시기와 상반적으로 모던 웹 개발은 Sigle Application Page로 개발하는 것이 트렌드화되었습니다. 

새로운 html 파일로 업데이트 하지않고, 부드러운 페이지 전환을 통해 사용자 경험을 제공하기 위해 SPA 프레임워크 도입을 결정하였습니다.

---

## 2.2 CSR or SSR

### CSR 프레임워크 비교

| # | 특징 | Vue | React | Angular |
| --- | --- | --- | --- | --- |
| 1 | 프레임워크 구조 | 컴포넌트 기반 Component-based | 컴포넌트 기반 Component-based | 완전한 프레임워크, 컴포넌트 기반 |
| 2 | 언어 | 자바스크립트 Javascript | 자바스크립트 Javascript | TypeScript 중심 (JS도 지원) |
| 3 | 학습 난이도 | 배우고 이해하기에 비교적 쉬움 | 초보자가 배우기엔 난이도가 있음 | 세 프레임워크 중 가장 가파른 학습 곡선 |
| 4 | 인기 | 상승중 | 널리 사용되며 광대한 커뮤니티가 있음 | 기업 환경에서 널리 사용됨 |
| 5 | 퍼포먼스 | 빠르고 효율적인 렌더링, 퍼포먼스 좋음 | 퍼포먼스 성능 좋으나 Vue에 비해 상대적으로 느림 | Virtual DOM 없이 효율적인 변경 감지 시스템 |
| 6 | 규모 확장성 | 소형 및 중형 사이즈의 어플리케이션 개발 | 대형 어플리케이션 개발 | 엔터프라이즈급 대형 애플리케이션에 적합 |
| 7 | 데이터 바인딩 | 양방향 데이터 바인딩 | 단방향 데이터 바인딩 | 양방향 데이터 바인딩 내장 |
| 8 | 렌더링 | 상태(State) 변경시, 변경된 부분만 부분렌더링 | 상태(State) 변경시, 해당 컴포넌트부터 아래 자식 컴포넌트까지는 트리를 모두 렌더링 | 변경 감지 시스템으로 최적화된 렌더링 |
| 9 | 템플릿 유형 | HTML 베이스 템플릿 | JSX 베이스 템플릿 | HTML 확장 템플릿 (독자적 문법) |
| 10 | 상태 관리 | Vuex, Pinia | Redux, Recoil, jotai | NgRx, RxJS 기반 상태 관리 |
| 11 | 라이브러리 | 라이브러리 생태계 증가중 | 방대한 생태계의 플러그인과 라이브러리 | 완전한 프레임워크로 대부분 내장 |
| 12 | 커뮤니티 지원 | 커뮤니티의 성장세 | 크고 활발한 커뮤니티 존재 | Google 지원의 성숙한 커뮤니티 |
| 13 | SSR (server-side-rendering) | Nuxt.js | Next.js | Angular Universal |

React.js

- 기존 JS 문법을 따록 JS 친화적이고 자유로운 사용이 가능
- 여러 풍부한 기능 라이브러리 활용가능

Vue.js

- HTML 베이스 템플릿의 제한된 문법 (규모가 방대해질 때 유지보수성을 높여줄 수 있음), 간결한 사용법, 자유도 떨어짐
- 직관적인 문법

**SSR 프레임워크 선택이유**

저희 서비스는 ‘모임 홍보’의 측면과 ‘모임의 많은 정보’라는 특성 2가지를 가지고 있습니다. 특성에 근거하여 서버 사이드 렌더링 프레임워크를 선택한 근거는 다음과 같습니다.

1. **모임의 홍보를 위한 검색 엔진 최적화**
- 모임 홍보가 핵심 기능이라면 검색 엔진을 통한 유입이 매우 중요하다. (SEO)
- 이벤트나 모임 제목, 설명, 장소 등의 키워드로 검색했을 때 상위에 노출되어 모임에 대해 홍보를 할 수 있어야 한다.

1. **많은 데이터를 보여주는 모임 상세 페이지**
- 모임 상세 페이지에 참가자 목록, 과거 모임 기록, 리뷰, 사진 갤러리 등 많은 데이터가 포함되어 있다면, CSR에서는 초기 로딩 시 많은 API 호출이 필요하다.
- 데이터가 많은 페이지에서 CSR은 로딩 상태가 길어질 수 있고, 이는 사용자 이탈률 증가로 이어질 수 있다.
- 서버 사이드 렌더링은 서버에서 이미 필요한 데이터를 가져와 렌더링된 HTML을 전송하므로 사용자에게 더 빠르게 콘텐츠를 보여줄 수 있다.(Time To First Contentful Paint 개선).
- 정적 사이트 렌더링을 활용하여 빌드 시점에 렌더링한다면 사용자가 모임을 서칭하는 과정에서 빠른 페이지 전환을 통해 질 높은 사용자 경험을 제공할 수 있을 것이라 판단하였다.

**리액트만을 이용하여 SEO 설정할 때 따르는 단점**

- robots.txt: 구글봇(구글 웹 크롤러 봇) 에게 수집 정보를 알려주는 파일이지만 페이지별로 보일러코드가 중첩된다는 단점이 있다.
- sitemap.xml**:** 사이트에 있는 페이지, 동영상 및 기타 파일과 각 관계에 관한 정보를 제공하는 파일
- React Snap: React18버전부터 제대로 지원되지 않아 17버전으로 다운그레이드 해야 한다.
- React Helmet Async: 메타데이터 설정을 위해 해당 라이브러리와 같은 추가적인 설치가 필요하다.
- Puppeteer과 Prerender: 프리렌더링을 해줄 수 있는 라이브러리이지만 Next에서 별도의 설정없이 프리렌더링을 해주는 것과 별개로 config 파일에 별도의 명시적으로 설정하는 과정을 거쳐줘야 한다.

또한, 리액트로 pre-render을 구현하더라도 Next에서 제공되는 ISR처럼 정적 페이지의 성능을 유지하면서도 데이터를 최신 상태로 유지할 수 있는 기능이 부족합니다. React에서는 이를 구현하기 위해 복잡한 작업이 필요하지만, Next.js는 간단한 설정만으로 가능합니다. 

따라서 SEO가 중요한 프로젝트에서는 **Next.js**가 개발 효율성과 결과물 품질 측면에서 더 나은 선택이라고 생각합니다.

**Next.js 선택 이유**

1. **다양한 렌더링 옵션**
    
    정적/서버 렌더링(SSG, SSR), 글로벌 캐싱과 정적 증분 재생성(ISR)의 방식을 모두 제공하여 다양한 렌더링 전략을 세울 수 있습니다. 
    
    React 18버전 이후로 도입된 React Server Component와의 통합으로 인해, Next.js에서 SSR,SSG,ISR 구현이 단순화되어 만족스러운 개발자 경험(DX)을 느꼈습니다. 
    
2. **이미지 최적화 (next/image)**
자동 리사이징, WebP 변환, lazy loading 등 자동으로 이미지 최적화를 해주기 때문에 생산성 향상
3. **SEO 설정과 팀 기술 적응도**
SEO 설정을 위한 Next.js의 서버 사이드 렌더링, 메타 태그 등의 용이한 기능과 그에 따른 프론트엔드 팀원의 기술 적응도에 따른 종합적 판단입니다. 
4. **React.js를 기반한 메타 프레임워크**
    
    프로젝트에서 사용할 Date Picker, Calendar 등의 검증된 컴포넌트 라이브러리가 리액트 생태계에는 풍부하기 때문에 이를 활용하여 개발 속도를 높일 수 있다고 생각됩니다.
    

정리하자면, 우리팀의 상황과 서비스 특성을 고려하고, Next.js의 넓은 개발 생태계가 주는 이점과 특성으로 인한 종합적인 판단으로 Next.js를 선택하였습니다.

---

## 2.3 버전

기술별로 현재 서비스와 개발 상황에 맞는 특성과 장점을 살펴보고 호환성을 검토하여 버전을 선택한 이유를 정리하였습니다.

### Next 15.3.1

2024년 10월 21 (버전 안정화)

1. **App router 방식의 이점 (13버전 이후)**

Page router → App router 브레이킹 체인지

- Page Router에서는 페이지 컴포넌트 단위로 SSR을 실행할 수 있는 환경과 다르게, App Router에서는 컴포넌트 단위로 서버/클라이언트 렌더링을 선택할 수 있습니다
- App router 방식에서는 React 18 버전 이후로 도입된 React Server Component 기능을 병합함으로써 얻을 수 있는 가장 큰 이점들은 다음과 같습니다.
    - 페이지 단위가 아닌 컴포넌트 단위로 서버/클라이언트 렌더링을 선택할 수 있습니다.
    - 기본적으로 모든 컴포넌트들이 Next 라우팅 함수를 적용하지 않더라도 기본적으로 서버 사이드 렌더링이 됩니다.
    - 모든 컴포넌트를 하이드레이션 하지 않고 클라이언트 컴포넌트의 JS 번들 코드만 가져와 하이드레이션을 함으로써 JS 번들 크기를 줄일 수 있습니다.

1. **Next 14 → Next 15 브레이킹 체인지**
- headers, cookies, params, searchParams가 모두 비동기 처리로 변경되었다. (await 필수적)

→ Next 14에서 실행되는 코드가 Next 15에서 더 이상 실행되지 않을 포인트 

- (GET 메소드 요청 시) 캐싱 옵션이 기본 default로 설정되지 않고, ‘force-static’ 옵션을 명시해야 캐싱 처리할 수 있다**.**

→ 캐싱이 기본적으로 설정되었을 때의 문제점을 해결할 것이라 예상

→ 해당 문제점에 대한 경험) 로그인 후 설정된 시간(예. 30초)이 지나지 않고 로그아웃 했을 시, 화면에 캐싱된 정보들이 그대로 남아있어서 따로 router.refresh 해주어야 했다.

최종적으로, 위의 이점과 15.3.1이 Next 공식문서에서 Stable 버전으로 지정되어 있는 것을 종합으로 해당 버전을 선택하였습니다.

<aside>
💡

**최소 버전 호환성**
최소 TS 4.5.2를 요구하고 App router의 서버 컴포넌트를 사용하려면 TS 5.1.3 이상과 React 18.2.8 이상을 사용해야 합니다. 
(참고: [[**Async Server Component TypeScript Error](https://nextjs.org/docs/13/app/building-your-application/configuring/typescript#async-server-component-typescript-error)](https://nextjs.org/docs/13/app/building-your-application/configuring/typescript#async-server-component-typescript-error))**

</aside>

---

### React 19

Next 15에서 최소 React 18.2.8 이상이 요구됩니다. 

**주요 변화와 이점**

- React use() 훅을 통해 단순한 사용으로 서버 컴포넌트 내의 비동기 처리를 구현할 수 있습니다.
- React 코드를 자동으로 최적화하여 useMemo, useCallback 등의 훅 사용을 줄이고, 성능을 향상시킬 수 있는 컴파일러가 도입되었습니다
- 동시렌더링 지원(Concurrent Rendering)을 기본 모드로 지원합니다. React 18의 동기 렌더링에 의존하지 않고 React 19는 동시성을 활용하여 UI 업데이트를 더 작은 비동기 작업으로 세분화합니다.

### Node 22.14.0

- **2025년 02월11**일 Node 22.14.0이 LTS 버전으로 승격하였습니다.
- Next 15는 최소 Node 18.17.0 이상을 요구합니다.
- Node 18이 2025년 4월에 종료 예정이므로, 사용자들이 Node.js 버전 20 또는 22로 업그레이드를 계획해야 하므로, 최신 프로젝트를 20 버전으로 시작한다면 추후 업그레이드 해야 할 소요가 있습니다.
- 주요 브레이킹 체인지
    - require() 로 ESM을 동기 로딩 가능 → 레거시 코드와의 호환성 증가
    - ws 설치 없이 내장 WebSocket 클라이언트 지원
    - glob/globAsync 함수가 기본 내장되어 지원

# 3. 스타일링

후보군: SCSS, Emotion, StyledComponents, TailwindCSS

### CSS-in-JS vs CSS 전처리기 vs CSS 프레임워크

1. **CSS-in-JS**

**장점**

- 컴포넌트 모듈화를 통한 재생산성 향상
- 편리한 동적 스타일링
    - JS 파일 수준에서 동적 스타일링을 할 수 있기에 확실히 타 라이브러리보다 편리합니다.
- 지역 스코프 스타일을 통한 클래스명 충돌을 방지
    - 실제 클래스명이 중복 가능성이 높으면 유지보수성을 심하게 저하시켰던 경험이 있습니다. 하지만 이러한 부분은 CSS-in-JS 말고도 다른 선택지도 충분히 존재합니다 (e.g. CSS module)

**단점**

1. MUI와 호환성이 우수하지만, MUI 자체가 커스텀이 제한적이어 우리 프로젝트에는 사용성 제한
2. SSR 및 혹은 또는 컴포넌트 라이브러리를 사용할 때 에러 발생률 증가 (github 수많은 이슈)
3. CSS-in-JS는 번들 크기
4. 런타임에 동작하기 때문에 렌더링 퍼포먼스가 떨어진다는 성능 이슈 무시 불가
(규모에 따라 무시할 수준이긴 하지만, Emotion을 사용하지 않을 때 60%라는 성능차이) 

**성능 분석 비교**

![image.png](attachment:19b38ea8-8643-484b-bc59-b460328165a0:image.png)

- **측정 결과**
    - 첫 렌더링 소요되는 시간 빠른순
        - TailwindCSS > SCSS > Emotion
    - 렌더링에 평균적으로 소요되는 시간(`Average actual duration`)/ 리렌더링 50회
        1. tailwind css : 0.27ms
        2. SCSS : 0.35ms
        3. Emotion : 0.48ms

결과적으로, Emotion(CSS-in-JS)가 상대적으로 렌더링 시간이 느린 것을 확인할 수 있다.

<aside>
💡

### 결과 정리

- **런타임 오버헤드**

: 대부분의 CSS-in-JS 라이브러리(styled-components, emotion 등)는 런타임에 스타일을 생성하고 DOM에 삽입합니다. 이 과정은 JavaScript 실행 시간과 리소스를 소비합니다.

- **번들 크기 증가**

: CSS-in-JS 라이브러리는 JavaScript 번들 크기를 증가시켜 초기 로드 시간에 영향을 줍니다.

### **TailwindCSS는 어떻게 SCSS 혹은 일반 CSS보다도 렌더 시간이 빠를까?**

- **빌드 타임 최적화**

**:** 빌드 타임에 중복 클래스를 제거하여 CSS 파일 크기가 작다.

- **정적 CSS**

**:** 미리 정의된 정적 클래스로 인해 스타일 계산이 필요 없다.

</aside>

**결론적으로,** 컴포넌트 라이브러리의 사용성에 대한 측면과 무시할 수 없는 성능 이슈, Next를 사용하는 우리 앱에서 에러 발생률이 증가될 요소가 있는 방식은 치명적이므로 CSS-in-JS는 배제하기로 하였습니다.

1. **CSS 전처리기**

**SCSS**는 CSS 전처리기로, 변수, 중첩, 믹스인 등 강력한 기능을 사용하여 CSS를 더욱 효율적으로 작성하고 관리할 수 있습니다.

SCSS이 우리 서비스에 적합한지 알아보기 위해 단점을 먼저 정리해보았습니다.

**단점**

- **네이밍 컨벤션 관리**: 프로젝트가 커질수록 일관된 클래스 네이밍을 유지하기 어려워집니다.
- **깊은 중첩으로 인한 가독성 저하**: 중첩(nesting) 기능을 과도하게 사용하면 복잡한 선택자가 생성되어 디버깅이 어려워집니다.
- **스타일 충돌**: 전역 네임스페이스 사용으로 의도치 않은 스타일 충돌이 발생할 가능성이 높습니다.

가독성 향상과 유지보수성, 스타일링 충돌과 같은 문제를 근본적으로 해결하기 위해 부족함을 느껴 CSS 전처리기를 제외하기로 하였습니다.

1. **CSS프레임워크**

**Tailwind CSS**는 빠른 스타일링과 일관된 디자인 시스템 구축을 우선시하는 경우에 매력적인 선택지입니다.

- shadcn/ui와 같은 디자인시스템 라이브러리와 호환성도 우수
- Next.js 팀의 적극적인 권장으로 완벽한 호환을 보장
- (중요) 유틸리티 클래스를 태그에 삽입하여 스타일링하므로 클래스 작명에 대한 시간 소요가 필요없다.
- 일관된 디자인 시스템 구축이 용이하다 (tailwind.config.ts 설정)
- 모든 라이브러리 통틀어 빠른 렌더링 시간이라는 성능 이점

### TailwindCSS 단점을 보완하기 위한 전략

단순히 유틸리티 클래스로 html 태그에 작성함으로써 얻는 이점도 있지만, HTML 코드가 비대해지고, 유지보수하기 어려워질 수 있다는 단점이 있습니다. 

실제 TailwindCSS로 개발하면서 볼륨이 큰 컴포넌트는 클래스 중복과 가독성 저하의 문제는 지속적인 고민이었습니다.

이를 해결하기 위해 아래 2가지의 전략을 세웠습니다.

1. cva 라이브러리와의 조합

: 공통 컴포넌트화 시키고 자바스크립트 선언형으로 관리하는 방법

```jsx
import { cva } from 'class-variance-authority';

const button = cva('px-4 py-2 rounded', {
  variants: {
    intent: {
      primary: 'bg-blue-500 text-white',
      secondary: 'bg-gray-200 text-black',
    },
  },
});
```

1. @apply 디렉티브 사용

: @apply 디렉티브를 사용함으로써 중복되는 코드를 하나의 클래스를 묶어 추상화 관리

```jsx
/* styles.css */
.edge-pattern {
  @apply px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600;
}
/* button.js */
<div class="edge-pattern">클릭</button>
```

**최종적으로**, 다른 CSS 라이브러리와의 통합에 대한 제한점과 우리 서비스의 기술 상황과의 종합적인 고려를 통해 TailwindCSS를 선택하였습니다.

### 버전 선택

**TailwindCSS v4.1**

- 이전 버전에서의 고질적인 문제인 ‘빌드 속도’ 개선 (빠른 고성능 빌드 엔진 탑재)
    - 새로운 고성능 엔진으로 전체 빌드 속도가 3.78% 빨라짐.
    - 새로운 CSS 추가 시 빌드 속도: 8x 향상
    - CSS가 추가되지 않은 빌드는 182배 더 빨라짐
- 더 직관적인 개발자 경험
    - tailwind.config.ts 파일에서 전역 스타일을 관리하지 않고, CSS 파일에서 가능해짐
    - 유연하고 쉬운 디자인 시스템 설계가 가능해질 것이라 예상됨

전체 변경사항 다이어그램

![image.png](attachment:32b9f7b4-2f17-4e83-9fe5-816bde3b9acd:image.png)

# 4. 프론트엔드 아키텍처

- FSD

https://youtu.be/xIeUF8dsjpo?si=QmWQyDCD2kulhp7e

# 5. 전역상태관리

후보군: Jotai, Redux, Recoil, Zustand, ContextAPI

### Zustand를 Redux 대신 프로젝트에 도입하는 근거

1. 간결한 보일러플레이트

- Redux는 액션 타입, 액션 생성자, 리듀서 등 많은 보일러플레이트 코드가 필요합니다.
- Zustand는 스토어 생성과 사용이 단순하여 코드량이 대폭 감소합니다.

```jsx

javascript
// Zustand 예시
import create from 'zustand'

const useStore = create((set) => ({
  count: 0,
  increment: () => set(state => ({ count: state.count + 1 })),
}))

```

2. 러닝 커브 감소

- Redux는 불변성, 미들웨어, 셀렉터 등 여러 개념을 이해해야 합니다.
- Zustand는 React hooks와 유사한 API로 새로운 팀원의 적응 시간이 단축됩니다.

3. 성능 최적화

- Zustand는 컴포넌트 리렌더링을 최소화하는 선택적 구독 시스템을 제공합니다.
- 필요한 상태만 구독하여 불필요한 리렌더링을 방지합니다.

```jsx

javascript
// 필요한 상태만 구독
const count = useStore(state => state.count)

```

4. 미들웨어 간소화

- Redux는 미들웨어 설정이 복잡하지만, Zustand는 간단한 방식으로 미들웨어를 적용할 수 있습니다.
- redux-thunk, redux-saga 같은 별도 라이브러리 없이 비동기 작업 처리가 가능합니다.

5. 번들 크기 감소

- Redux + React-Redux + Redux Toolkit의 번들 크기보다 Zustand가 훨씬 작습니다.
- 애플리케이션의 초기 로딩 시간과 성능에 긍정적 영향을 줍니다.


| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| 예시 라이브러리명 | 설명 작성 |
|  |  |
|  |  |

<br />

## 디자인 시스템
- [1. 컬러 시스템](링크)
- [2. 폰트 시스템](링크)
- [3. 컴포넌트 구조](링크)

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