# MODiE Frontend Wiki

### [MODiE 서비스 바로가기](https://www.google.com)
[MODiE Frontend Repository](https://github.com/100-hours-a-week/3-team-modie-fe)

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
| 2/17 ~  | 기획 |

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
| trailingComma | "es5" | ES5에서 허용되는 곳에만 trailing comma 추가 |
| tabWidth | 2 | 들여쓰기는 2칸 |
| semi | true |	문장 끝에 세미콜론(;) 필수 |
| singleQuote |	false |	문자열은 큰따옴표(") 사용 |
| bracketSpacing | true | 객체 중괄호 안에 공백 유지 { foo: bar } |
| jsxBracketSameLine | false | JSX의 닫는 괄호는 새로운 줄로 내림 |
| printWidth | 80 | 한 줄 최대 길이 80자 |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 | @eslint/js의 recommended 설정 사용 |
| TypeScript 설정 | @typescript-eslint의 recommended 설정 적용 |
| 글로벌 환경 | globals.browser 설정 (브라우저 환경용 전역 변수 허용) |
| 무시 폴더 | dist/는 린트 대상에서 제외 |
| 플러그인 | react-hooks, react-refresh 사용 |
| 커스텀 룰 | react-refresh/only-export-components → 경고(warn)로 지정, 상수 export 허용 |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main | 배포(Production) 환경용 브랜치실제 서비스 운영 코드 |
| dev | 개발(Development) 환경용 브랜치각 기능 브랜치(feature/bug 등)는 이 브랜치로 병합(Merge) |

**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 기능 추가 | feature/#이슈번호 |
| 버그 수정 | bug/#이슈번호 |
| 리팩토링 | refactor/#이슈번호 |

### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
| refactor | 코드 리팩토링 |
| test | 테스트 코드, 리팩토링 테스트 코드 추가 |
| chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore |
| design | CSS 등 사용자 UI 디자인 변경 |
| comment | 필요한 주석 추가 및 변경 |
| rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우 |
| remove | 파일을 삭제하는 작업만 수행한 경우 |
| !BREAKING CHANGE | 커다란 API 변경의 경우 |
| !HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우 |
### PR 컨벤션
ex) ✨ Feature - 메인 페이지 UI 구현
| 아이콘 | 의미 | 설명 |
| --- | --- | --- |
| 🧑🏻‍🎨 | 코드 구조 개선 | 코드 포맷팅, 리팩토링 등 구조 개선 작업 |
| ⚡️ | 성능 개선 | 렌더링 최적화, 불필요한 연산 제거 등 |
| 🔥 | 코드/파일 제거 | 사용하지 않는 코드, 파일, 주석 제거 |
| 🐛 | 버그 수정 | 기능 오류, 예외 처리 등 수정 |
| 🚑 | 긴급 수정 | 배포 후 급한 문제나 핫픽스 처리 |
| ✨ | 기능 추가 | 새로운 기능 구현 |
| 💄 | UI/스타일 수정 | 스타일 변경, 디자인 반영 등 |
| ⏪ | 변경 사항 되돌리기 | 이전 커밋/PR 되돌리기 |
| 🔀 | 브랜치 병합 | 기능 브랜치 병합(Merge) |
| 💡 | 주석 추가/수정| 코드 이해를 위한 주석 보완 |
| 🗃 | DB 관련 변경| DB 스키마, 쿼리, 마이그레이션 등 변경 |

<br />

## 트러블 슈팅
- [1. 1번 트러블 슈팅](https://www.google.com/)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| **Yarn** | 패키지 매니저 (npm보다 빠르고 안정적) |
| **Vite** | 번들러 (빠른 개발 서버 & 빌드) |
| **TypeScript** | 정적 타입 언어로 안전한 개발 |
| **ESLint** | 린터 - 코드 문법/규칙 검사 |
| **Prettier** | 코드 포매터 - 자동 정렬 |
| **Husky** | Git Hooks 설정 (커밋 전 검사) |
| **Zustand** | 상태 관리 라이브러리 (가볍고 직관적) |
| **TanStack Query** | **서버 상태 관리 (API 데이터 요청/캐싱/로딩 상태 처리)** |
| **Axios** | API 요청 라이브러리 |
| **PWA** | Progressive Web App 기능 (알림, 오프라인, 홈화면 설치 등) |
| **React Loading Skeleton** | 로딩 상태 UX 개선을 위한 Skeleton 컴포넌트 |
| **Commitlint** | 커밋 메시지 규칙 검사 (Conventional Commit 체크) |
| **Semantic Release** | 커밋 기반 자동 버전 관리 및 릴리즈 생성 |
| **React Loading Skeleton** | **로딩 UX 개선을 위한 Skeleton 컴포넌트** |
| **Day.js** | **경량 날짜 처리 라이브러리 (moment.js 대체)** |

<br />

## 디자인 시스템
- [1. 컬러 시스템]()
- [2. 폰트 시스템]()
- [3. 컴포넌트 구조]()

<br />

## 배포 환경 및 CI/CD 파이프라인

<br />


## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| **ESLint** | 린팅 도구 | 문법 오류 및 코드 스타일 규칙 검사 |
| **Prettier** | 코드 포매터 | 일관된 코드 포맷 자동 정렬 |
| **Husky** | Git Hook 도구 | 커밋 전에 린트/포맷 자동 실행 |
| **lint-staged** | Git staged 파일 린터 | 커밋 대상 파일에만 린트/포매팅 실행하여 속도 최적화 및 불필요한 파일 수정 방지 |
| **Commitlint** | 커밋 메시지 린터 | 커밋 메시지 형식을 자동 검사하여 일관된 커밋 이력 유지 (Conventional Commit 규칙 기반) |
| **Semantic Release** | 릴리즈 자동화 도구 | 커밋 메시지를 분석해 자동 버전 증가 및 CHANGELOG.md 생성, GitHub Release 작성 |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| **Jest** | 테스트 러너 | - 컴포넌트/함수/로직이 의도한 대로 동작하는지 테스트하기 위함 <br /> - 비동기 로직, 상태 변화, 함수 호출 등을 검증 |
| **React Testing Library** | 렌더링 기반 테스트 | 실제 사용자 관점에서의 컴포넌트 동작 테스트 지원 |
