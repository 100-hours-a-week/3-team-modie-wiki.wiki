# MODiE Backend Wiki

### [MODiE 서비스 바로가기](https://www.google.com)
[MODiE Backend Repository](https://github.com/100-hours-a-week/3-team-modie-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 2/17 ~  | 기획 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
1-1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 문자 인코딩 설정
end_of_line | lf | 줄바꿈 스타일 (LF 사용)
indent_style | space | 들여쓰기 스타일 (스페이스 사용)
insert_final_newline | true | 파일 끝에 빈 줄 추가
trim_trailing_whitespace | true | 불필요한 공백 제거
max_line_length | 120 | 최대 줄 길이


### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | PascalCase 사용
변수명 및 메서드명 | camelCase 사용
상수명 | UPPER_CASE_SNAKE_CASE 사용
패키지명 | 소문자로 구성하며 org.company.project 형식 유지
탭 사용 | 4칸 스페이스
줄 바꿈 | LF (Line Feed) 사용
최대 라인 길이 | 120자
제어문 블록 {} | 생략 금지
연산자 배치 | 줄의 끝이 아닌 다음 줄에서 시작
import 순서 | java → javax → org → com, 와일드카드(*) import 금지
주석 스타일 | Javadoc (/** */) 스타일 우선 사용


### 3. 커밋 메시지 컨벤션
** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case (첫 글자만 대문자)
    - start-case (각 단어 첫 글자 대문자)
    - pascal-case (각 단어 첫 글자 대문자, 공백 없음)
    - upper-case (모두 대문자)
    - lower-case (모두 소문자)
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더(타입+제목)는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 빌드 관련 변경 사항
chore | 기타 변경 사항 (코드 수정 없음)
content | 콘텐츠 관련 업데이트
docs | 문서 수정
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 코드 리팩토링 (기능 변화 없음)
style | 코드 스타일 변경 (공백, 포맷 등)
test | 테스트 코드 추가 및 수정
deploy | 배포 관련 변경


#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호) (5자 이상, 마침표 금지)

본문 (선택 사항, 설명이 필요할 경우 추가)

</code></pre>

예시
<pre><code>feat: 사용자 로그인 API 추가 (#1234)

JWT 기반 인증을 적용하여 사용자 로그인을 처리하는 API를 추가함.

</code></pre>
<hr>

4. 추가 규칙 
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: e2046b99-e481-4f1b-b8e4-935d43686b3f -->




<br />

## 트러블 슈팅
- [1. 1번 트러블 슈팅](https://www.google.com/)

<br />

## ERD

<br />

## API
- [API 인증 흐름](API 인증 흐름)
- [API 응답 규격](API 응답 규격 정리 페이지)
- [에러 메세지 목록](에러 메세지 목록 페이지)

<br />

## 배포 환경 및 CI/CD 파이프라인

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig  | 코드 스타일 표준화 | IDE마다 자동 정렬/탭 간격 통일 (공동 작업 시 일관성 유지) |
| Checkstyle  | 코드 스타일 검사 도구 | Java 코드에서 스타일 규칙 위반 탐지 (CamelCase, 들여쓰기 등) |
| JaCoCo | 테스트 커버리지 측정 도구 | 단위 테스트 커버리지 리포트 생성 (CI 커버리지 검증 시 활용) |
| Java Test Fixtures | 테스트 전용 유틸 제공 | 테스트 공통 데이터/로직을 공유하기 위한 모듈 (다양한 테스트 재사용) |
| SonarQube | 정적 분석 + 보안 취약점 진단 | 코드 품질/중복/버그/취약점 자동 분석 (CI/CD와 연동 추천) |
