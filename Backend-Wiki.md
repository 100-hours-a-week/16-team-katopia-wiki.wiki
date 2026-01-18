# Katopia Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/16-team-katopia-be)

- 역할: ethan.kim(김영록) - 백엔드 전담

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [테이블정의서](#테이블-정의서)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 01/05 ~ 01/18 | 설계 단계 (ERD, API 명세서, 기술 검토, 도메인 테크 스펙 작성) |
| 01/19 ~ 01/30 | Sprint 1 개발 및 1차 배포 |
| 02/09 ~ 02/27 | Sprint 2 개발 및 2차 배포 |
| 03/09 ~ 03/20 | Sprint 3 개발 및 3차 배포 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드 (EditorConfig)
목표: IDE/OS 차이로 생기는 포맷 충돌 최소화 + IntelliJ 기본 동작과 충돌 최소화

설정 항목 | 값 | 설명
-- | -- | --
charset                  | utf-8 | 소스 파일 인코딩 통일
end_of_line              | lf    | 윈도우/맥 줄바꿈 충돌 방지
indent_style             | space | Java는 탭보다 스페이스가 협업/리뷰에서 안정적
indent_size              | 4     | Java 기본 들여쓰기(가독성/일반 관행)
tab_width                | 4     | 탭이 섞여도 표시 폭 통일
continuation_indent_size | 8     | 줄바꿈된 인자의 추가 들여쓰기(가독성↑)
insert_final_newline     | true  | 파일 끝 개행 강제
trim_trailing_whitespace | true  | 라인 끝 공백 제거
max_line_length          | 120   | 리뷰/IDE 표시 균형(너무 짧으면 줄바꿈 과다)



### 2. CheckStyle 설정
목표: 형식(스타일) + 기본 품질 규칙을 자동 검증

항목 | 규칙
-- | --
클래스/인터페이스명 | UpperCamelCase
메서드/변수명     | lowerCamelCase
상수명          | UPPER_SNAKE_CASE (static final)
패키지명         | 소문자 + 점(.) 구분 (com.example.project)
들여쓰기         | 공백 4칸(탭 금지)
최대 라인 길이    | 120 (단, URL/긴 문자열은 예외 허용 권장)
중괄호          | K&R (여는 {는 같은 줄, else/catch/finally는 닫는 }와 같은 줄)
한 줄 if/for   | 중괄호 생략 금지 (항상 {} 사용)
공백 규칙       | 연산자 앞뒤 공백, if ( 처럼 키워드 뒤 공백, method(a, b) 쉼표 뒤 공백
import 규칙    | static 먼저, 그 다음 일반 import / 와일드카드 import 금지 / 사용하지 않는 import 금지
클래스당 파일    | 한 파일에 public top-level class 1개
멤버 선언 순서   | static 필드 → 인스턴스 필드 → 생성자 → public 메서드 → protected → package-private → private
매직 넘버       | 의미 없는 숫자 직접 사용 지양(상수화). 단, 0,1,-1 등은 예외 허용
예외 처리       | 빈 catch 금지(최소 로깅/코멘트) / printStackTrace() 금지(로거 사용)
주석/Javadoc   | public API/클래스/메서드는 Javadoc 권장(팀 룰로 “필수/권장” 선택)



### 3. 커밋 메시지 컨벤션
커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다.

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build    | 빌드 및 설정 변경
chore    | 기타 작업
content  | 데이터/초기 데이터 관련
docs     | 문서 수정
feat     | 기능 추가
fix      | 버그 수정
refactor | 리팩토링
style    | 포맷, 세미콜론 등
test     | 테스트 코드
deploy   | 배포 관련

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [ERD 보기](https://www.erdcloud.com/d/z6rxkLgWSe993c9M7)

## 테이블 정의서
> [테이블 정의서 보기](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/Table-Definition-Document)

<br />

## API
[API 자세히 보기](https://docs.google.com/spreadsheets/d/10QNm66qYIvJwIJHZGhhnbBlGwRMCfsWmgjfCvbh-YXQ/edit?gid=0#gid=0)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig      | 코드 스타일 통일    | 포맷 불일치 방지 |
| Checkstyle         | 정적 코드 분석     | 코딩 컨벤션 강제 |
| JaCoCo             | 테스트 커버리지 측정 | 테스트 품질 가시화 |
| Java Test Fixtures | 테스트 코드 재사용  | 미정 |
| SonarQube          | 코드 품질 분석     | 미정 |