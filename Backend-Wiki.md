# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/16-team-katopia-be)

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
> ERD 이미지 또는 링크 삽입

### 테이블 정의서

<details>
  <summary>members</summary>
  <div markdown="1">
<h2>1. 테이블 설명</h2>
<p>사용자 정보를 저장하는 테이블입니다.</p>
<p>카카오 소셜로그인을 통해 가입한 사용자의 계정 식별 정보 및 신체 프로필 정보를 저장합니다.</p>
<p>게시글/댓글/투표/알림 등 대부분의 도메인에서 members.id를 FK로 참조하므로 서비스 전반의 기준 테이블이 됩니다.</p>
<h2>2. 기능적 역할</h2>
<p>인증, 권한, 콘텐츠 소유, 상호작용, 알림 등의 모든 사용자 중심 기능의 기준점 역할을 합니다.</p>
<h2>3. 컬럼 정의</h2>

No | 컬럼 | 타입 | 제약 | 설명 | 설계 근거
-- | -- | -- | -- | -- | --
1 | id | BIGINT | pk | 사용자 식별자 | 대체키로 조인/인덱싱 안정성 확보. 도메인 값(이메일/카카오ID) 변경과 무관하게 식별 유지
2 | email | VARCHAR(320) | unique | 카카오 계정 이메일 | [RFC 5322/5321] 이메일 최대 길이에 따라 320자면 충분하다. 로그인 시 UI 표시에 사용 가능. 단, 이메일 변경/미제공 리스크가 있으므로 영구 식별자는 kakao_user_id로 두고 email은 보조 식별/연락 정보로 사용
3 | nickname | VARCHAR(20) | unique, nn | 닉네임 | [요구사항] 닉네임은 최대 20자. 중복 불가. 탈퇴 시 deleted_{id} 형태로 치환하여 UNIQUE 제약을 유지하고, 신규 가입자가 닉네임을 재사용할 수 있도록 허용
4 | kakao_user_id | BIGINT | unique, nn | 카카오 사용자 고유 ID | 소셜 로그인 단일 제공이라도 이메일만 저장 시 변경/미제공 리스크 존재 → provider 고유 ID를 로그인 식별 기준으로 사용
5 | profile_image_url | VARCHAR(1024) |   | 프로필 이미지 URL | [AWS] S3 객체 키 최대 길이. 탈퇴 시 PII 성격이 있을 수 있으니, 기본 이미지로 치환
6 | gender | ENUM('M', 'F') |   | 성별 | 허용값을 제한해 데이터 정합성 확보
7 | height_cm | SMALLINT |   | 키(cm) | 요구사항이 정수(cm). TINYINT(0~255)는 경계값 위험이 있어 SMALLINT 채택
8 | weight_kg | SMALLINT |   | 몸무게(kg) | 키와 동일한 근거. 정수로 충분
9 | enable_realtime_notification | BOOLEAN |   | 실시간 알림 동의 | 사용자 설정값이므로 회원 테이블에 두는 것이 조회 비용이 가장 낮다 판단함(알림 생성/전송 여부 판단)
10 | created_at | DATETIME | nn | 생성일 | 감사/통계/약관 대응
11 | updated_at | DATETIME | nn | 수정일 | 프로필 변경 추적, 캐시 무효화/동기화 근거
12 | deleted_at | DATETIME |   | 탈퇴일 | 연쇄 삭제 리스크를 피하고 약관 유예/감사 대응을 위해 소프트 삭제
13 | terms_agreed_at | DATETIME |   | 약관 동의일 | 서비스 약관/감사 대응
14 | status | ENUM(’PENDING’, ‘ACTIVE’, ‘WITHDRAWN’) | nn | 가입 상태 | 가입 단계(소셜로그인, 회원가입, 탈퇴) 구분


<h2>4. 인덱스 정의 및 근거</h2>

인덱스 정의 | 사용 근거
-- | --
uk_members_kakao_user_id (kakao_user_id) | 소셜로그인 이후 카카오 소셜 식별자로 빠른 사용자 조회
uk_members_nickname (nickname) | 닉네임 중복 검증 및 검색 최적화
idx_members_deleted_at (deleted_at) | 소프트 삭제 도입에 따른 최적화(ex: deleted_at IS NULL)


<h2>5. 향후 확장성 고려</h2>

확장 | 방안
-- | --
멀티 소셜로그인 확장 | 현재는 소셜로그인 식별자를 kakao_user_id로 사용하지만 provider가 늘어나면 정규화를 통해 확장
프로필 속성 확장 | gender, height_cm, weight_kg 등의 속성이 확장될 경우 정규화를 통해 확장
알림 설정 확장 | 현재는 실시간 알림 여부(enable_realtime_notification)만 존재하지만, 스타일 별 수신 동의나 야간 수신 동의 등이 추가될 경우 정규화를 통해 확장 가능


  </div>
</details>


<details>
  <summary>refresh_tokens</summary>
  <div markdown="1">


<h2>1. 테이블 설명</h2>
<p>JWT 기반 인증에서 Refresh Token Rotation(RTR)을 적용하기 위해, 사용자의 refresh token 상태(유효/만료/폐기)를 저장하는 테이블입니다.</p>
<p>Access Token은 서버에 저장하지 않고 검증만 수행하지만, refresh token은 장기 유효하고 탈취 리스크가 있어 서버가 상태를 추적해야 합니다.</p>
<ul>
<li>식별키: 사용자의 토큰이지만, 독립적인 단위로 관리되어야 하므로 비식별관계 및 대리키를 가집니다.</li>
<li>연관관계: 1명의 사용자는 다중 디바이스 로그인이 가능하므로 1:N 관계입니다.</li>
</ul>
<h2>2. 기능적 역할</h2>
<ul>
<li>사용자별 다중 디바이스 로그인 유지</li>
<li>사용된 refresh token 폐기 및 폐기 토큰 재사용 차단</li>
<li>만료 토큰 정리(배치) 및 전체 로그아웃(사용자 토큰 일괄 폐기)</li>
</ul>
<h2>3. 컬럼 정의</h2>

No | 컬럼 | 타입 | 제약 | 설명 | 설계 근거
-- | -- | -- | -- | -- | --
1 | id | BIGINT | pk | 토큰 식별자 | 추적/운영/감사에 유리한 대리키 사용
2 | member_id | BIGINT | fk, nn | 토큰 소유자 | 1명 사용자가 여러 토큰(세션)을 가질 수 있어 1:N 관계 필요
3 | token_hash | VARCHAR(64) | unique, nn | refresh token 해시 | DB 유출 대비 원문 미저장. SHA-256 hex는 64자리이므로 VARCHAR(64) 적합
4 | created_at | DATETIME | nn | 발급 시각 | “내 기기 관리”/세션 확인, 운영 디버깅에 유용
5 | expires_at | DATETIME | nn | 만료 시각 | 만료 검증 + 만료 데이터 배치 정리에 필요
6 | revoked_at | DATETIME |   | 폐기 시각 | RTR에서 사용된 토큰을 폐기 처리하고, 폐기 토큰 재사용을 차단


<h2>4. 인덱스 정의 및 근거</h2>

인덱스 정의 | 사용 근거
-- | --
idx_refresh_tokens_member_expires (member_id, expires_at) | 사용자별 유효 토큰 조회(만료 전) 및 배치 정리 대상 조회 최적화
idx_refresh_tokens_member_revoked (member_id, revoked_at) | 로그아웃/전체 폐기 등에서 사용자 토큰을 빠르게 revoke 처리/조회


<h2>5. 향후 확장성 고려</h2>

확장 | 방안
-- | --
보안 감사/재사용 감지 정책 도입 | 폐기 사유, 토큰 발급 관계, IP, user_agent 등의 필드를 추가
Redis 세션 운영 | 동일한 구조로 이관 가능


  </div>
</details>

<details>
  <summary>member_styles</summary>
  <div markdown="1">


<h2>1. 테이블 설명</h2>
<p>사용자(member)의 선호 스타일을 저장하는 테이블입니다.</p>
<p>스타일은 고정된 Enum(STYLE_TYPE) 값을 사용하며, 1명의 사용자는 최대 2개까지 선택할 수 있습니다.</p>
<pre><code class="language-sql">Enum STYLE_TYPE { // 선호스타일은 고정된 도메인을 사용하므로 ENUM 사용
  MINIMAL      // 미니멀
  FEMININE     // 페미닌
  CHIC_MODERN  // 시크/모던: 안정적인 표현을 위해 '/' 대신 '_'으로 대체
  LOVELY       // 러블리
  VINTAGE      // 빈티지
  CASUAL       // 캐주얼
  STREET       // 스트릿
  CLASSIC      // 클래식
  SPORTY       // 스포티
  Y2K          // Y2K
}
</code></pre>
<ul>
<li>식별키: 사용자 스타일로서 관계 자체가 의미를 가지므로 사용자(member_id)와 스타일(style)을 복합키로 가집니다. 개발 단계에서는 JPA 대리키를 사용할 것을 권장합니다.</li>
<li>연관관계: 1명의 사용자는 N개의 스타일을 가지므로 1:N 관계입니다.</li>
</ul>
<h2>2. 기능적 역할</h2>
<ul>
<li>회원 프로필/온보딩에서 선호 스타일 저장</li>
<li>스타일 기반 추천/필터링/검색에 활용</li>
</ul>
<h2>3. 컬럼 정의</h2>

No | 컬럼 | 타입 | 제약 | 설명 | 설계 근거
-- | -- | -- | -- | -- | --
1 | member_id | BIGINT | pk, fk, nn | 회원 ID | 회원 기준으로 조회가 많고, 관계 정합성 유지
2 | style | ENUM | pk, nn | 선호 스타일 | 고정 도메인 값이므로 Enum 사용해 정합성 확보


<h2>4. 인덱스 정의 및 근거</h2>

인덱스 정의 | 사용 근거
-- | --
pk_member_styls (member_id, style) | 중복 검증 및 조회 최적화


<h2>5. 향후 확장성 고려</h2>

확장 | 방안
-- | --
스타일 개수 제한 정책 변경 | “최대 2개” 제한은 앱 검증으로 가능, 향후 제한 개수가 변해도 스키마 변경 없이 정책만 변경 가능
스타일 메타 데이터 추가 및 추천 로직 확장 | 정규화를 통해 확장 가능


  </div>
</details>

<details>
  <summary>member_follows</summary>
  <div markdown="1">


<h2>1. 테이블 설명</h2>
<p>사용자(member)의 팔로우 관계를 저장하는 테이블입니다.</p>
<ul>
<li>식별키: 관계 자체를 나태내므로 팔로우를 하는 사람(follower_id)과 팔로우를 당하는 사람(followed_id)을 복합키로 가집니다. 개발 단계에서는 JPA 대리키를 사용할 것을 권장합니다.</li>
<li>연관관계: 여러 사용자는 서로를 팔로우할 수 있습니다. members와 N:M 관계입니다.</li>
</ul>
<h2>2. 기능적 역할</h2>
<ul>
<li>팔로워 수 표시(= <code>followed_id</code> 기준 count)</li>
<li>팔로우 알림 생성</li>
<li>차단/비공개 기능이 추가되면 기반 관계로 활용 가능</li>
</ul>
<h2>3. 컬럼 정의</h2>

No | 컬럼 | 타입 | 제약 | 설명 | 설계 근거
-- | -- | -- | -- | -- | --
1 | follower_id | BIGINT | pk, fk, nn | 팔로우 하는 사용자 | 행위자 기준
2 | followed_id | BIGINT | pk, fk, nn | 팔로우 당하는 사용자 | 팔로워 수 집계 기준
3 | created_at | DATETIME | nn | 팔로우 시작일 | 요구사항(날짜 저장) + 정렬/알림 표시


<h2>4. 인덱스 정의 및 근거</h2>

인덱스 정의 | 사용 근거
-- | --
pk_member_follows (follower_id, followed_id) | 팔로우 중복 검증 및 조회 최적화


<h2>5. 향후 확장성 고려</h2>

확장 | 방안
-- | --
팔로워, 맞팔 기능, 팔로잉 목록 도입 | 현재는 팔로우만 지원합니다. 추가 인덱스 도입 및 맞팔을 나타내는 상태 필드 추가
블랙리스트 도입 | 정규화를 통해 확장
팔로워 수 집계 | 트래픽 증가 시 members.followed_count 반정규화로 전환


  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>
<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>
<details>
  <summary>members</summary>
  <div markdown="1">
  </div>
</details>

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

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