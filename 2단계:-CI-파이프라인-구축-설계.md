# 목차

1. [CI란?](#ci란)
   - CI의 핵심 원칙
   - CI가 해결하는 문제
   - CI의 주요 작업

2. [브랜치 전략](#브랜치-전략)

3. [CI 실패 시 대응 파이프라인](#ci-실패-시-대응-파이프라인)
   - 1. CI 실패 흐름도
   - 2. 실패 유형별 대응
   - 3. 협업 프로세스 (FE-BE 불일치 시)
   - 4. Discord 알림 설정
   - 5. Branch Protection 설정
   - 6. 핵심 원칙

4. [CI 도구 비교](#ci-도구-비교)
   - 선택 도구: GitHub Actions
   - 선택 이유
   - 이후 개선 방향

5. [Github Actions](#github-actions)
   - 1. 구성요소
     - 1) GitHub(컨트롤 플레인)
     - 2) Runner(실행기)
     - 3) Cache(원격 캐시 스토리지)
     - 4) Artifacts(원격 아티팩트 스토리지)
     - 5) Secrets / OIDC / Permissions(보안 레이어)
   - 2. 위치
   - 3. 작업 과정
   - 4. 캐시
   - 5. 마켓 플레이스

6. [다이어그램](#다이어그램)

7. [파이프라인 설계](#파이프라인-설계)
     - Spring CI 파이프라인
     - 순서
     - Spring CI 스크립트
     - 백엔드 (Spring Boot) 파이프라인
     - Next CI 스크립트
     - 프론트엔드 (Next.js) 파이프라인
     - Feature 브랜치 전략

# CI란?

- CI(Continuous Integration, 지속적 통합)는 개발자들이 코드 변경사항을 자주 브랜치에 통합하고,
이를 자동으로 검증하여 소프트웨어 품질을 유지하는 개발 방법론이다.

## CI의 핵심 원칙

- **자동화**: 테스트, 빌드, 정적 분석 등을 자동으로 수행
- **빠른 피드백**: 코드 통합 직후 문제를 신속하게 발견 (Fail Fast)
- **일관성**: 누가, 어디서 실행하더라도 동일한 환경에서 동일한 결과 보장
- **지속적 검증**: 매 커밋마다 코드 품질을 검증하여 통합 위험 감소

## CI가 해결하는 문제

- **통합 지옥(Integration Hell) 방지**: 코드를 자주 통합함으로써 대규모 병합 충돌 회피
- **수동 작업 제거**: 반복적인 빌드/테스트 작업을 자동화하여 개발자의 시간 절약
- **환경 차이 해소**: "내 컴퓨터에서는 되는데..." 문제를 표준화된 CI 환경으로 해결
- **조기 버그 발견**: 문제를 빨리 발견할수록 수정 비용이 낮아짐

## CI의 주요 작업

1. **정적 분석**: 코드 스타일, 잠재적 버그 검사 (Checkstyle, ESLint 등)
2. **테스트 실행**: 단위 테스트, 통합 테스트 자동 실행
3. **빌드**: 실행 가능한 산출물(JAR, 컨테이너 이미지 등) 생성
4. **품질 리포트**: 테스트 커버리지, 코드 품질 지표 제공

# 브랜치 전략

우리 서비스는 운영 환경과 스테이징 환경 두 개로 나눠서 관리합니다. 두 환경에 배포하기 위해 풀스택(FE, BE)은 대표적으로 main과 dev 브랜치를 운영할 예정입니다.

| 구분 | 대상 브랜치 | 트리거 이벤트 | 실행 정책 및 주요 내용 | 배포 대상 |
| :--- | :--- | :--- | :--- | :--- |
| **운영 배포 (Prod)** | `main` | **Pull Request** | - **Direct Push 불가** (Protected)<br>- PR 시 CI(정적 분석, 테스트, 빌드) 필수<br>- CI 통과 및 Merge 시 CD 자동 실행 | 운영 서버 (Production) |
| **개발 배포 (Staging)** | `dev` | **Push** | - **Direct Push 허용**<br>- Push 시 CI 자동 실행<br>- CI 성공 직후 CD 연동하여 즉시 반영 | 개발 서버 (Staging) |
| **기능 개발 (Local)** | `feat` | 없음 | - 개발자 자유 작업 공간<br>- CI/CD 파이프라인 미적용 | N/A |

## 각 브랜치 별 CI Pipeline

### Dev Environment (staging server)
**트리거**: `dev` 브랜치로의 push

**파이프라인**:
1. Setup & 의존성 캐시
2. 정적 분석 및 코드 품질 검사
3. **단위 테스트만 실행**
4. 빌드
5. Staging 서버 배포
6. 실패 시 Discord 알림

**목적**: 빠른 피드백으로 개발 속도 유지

---

### Prod Environment (production server)
**트리거**: `main` 브랜치로의 PR

**파이프라인**:
1. Setup & 의존성 캐시
2. 정적 분석 및 코드 품질 검사
3. **전체 테스트 (단위 + 통합 + E2E)**
4. 빌드
5. Merge 시 CD 동작
6. Production 서버 배포
7. 실패 시 Discord 알림

**목적**: 완전한 품질 검증으로 프로덕션 안정성 보장

---

### 브랜치 전략 핵심
- **Dev**: 단위 테스트만으로 빠른 반복 개발
- **Prod**: 통합/E2E 테스트 포함, 철저한 검증 후 배포

# CI 실패 시 대응 파이프라인

## 1. CI 실패 흐름도
```
dev 브랜치 push → CI 실행 → 실패 → Discord 알림 → 원인 분석 → 수정 후 push → CI 재실행
```

## 2. 실패 유형별 대응

| 실패 유형 | 원인 예시 | 대응 방법 | 우선순위 |
| --- | --- | --- | --- |
| **정적 분석 실패** | 코드 스타일 위반, import 미사용 | `npm run lint --fix` 또는 `./gradlew checkstyleMain` 실행 후 재커밋 | 낮음 |
| **테스트 실패** | 로직 오류, API 불일치 | 실패 테스트 로그 확인 → 로컬 재현 → 수정 후 재커밋 | **높음** |
| **빌드 실패** | 컴파일 에러, 의존성 충돌 | `./gradlew clean build` 또는 `npm run build` 재시도 → 에러 해결 | **최고** |
| **통합 테스트 실패** | FE-BE API 불일치 | 상대 파트 담당자와 협의 → API 명세 동기화 | **높음** |

## 3. 협업 프로세스 (FE-BE 불일치 시)

**단계별 대응**:

1. **Discord에 에러 로그 공유**
    - "@담당자 API 경로 확인 부탁드립니다"
2. **원인 파악**
    - FE: API 경로 등 확인
    - BE: 라우팅 설정 등 확인
3. **API 명세 동기화**
    - `구글 스프레드 시트` 업데이트
4. **양쪽 수정 후 재푸시**
    - 각자 PR에서 CI 재실행
5. **통합 테스트 통과 확인**

## 4. Discord 알림 설정

**Discord Webhook 설정**:

- GitHub Actions 워크플로우 파일에 Discord 알림 추가

**알림 내용**:

- PR 제목 및 링크
- 작성자
- 브랜치명
- CI 로그 링크

**Discord 채널 구성**:

- `#ci-alerts` → CI 실패 알림 전용
- `#deployments` → 배포 성공/실패
- `#general` → 포럼에서 논의 진행할 예정

## 5. Branch Protection 설정

**GitHub Settings → Branches → main**

필수 설정:

- ☑ Require status checks to pass before merging
- ☑ Do not allow bypassing the above settings

**효과**: CI 실패 시 Merge 버튼 비활성화 및 관리자도 강제 Merge가 불가능합니다.

## 6. 핵심 원칙

- **빠른 피드백**: CI 실패를 5분 내 인지, 30분 내 수정
- **즉시 공유**: 통합 이슈는 Discord로 즉시 알림
- **지속 개선**: 오전 스크럼 주간 회고에서 실패 패턴 분석 및 개선

# CI 도구 비교

<img width="844" height="340" alt="Image" src="https://github.com/user-attachments/assets/6ff4ade1-a85a-4c44-8f3c-32b8787dda1c" />  

[출처-JetBrains Survey 2025](https://blog.jetbrains.com/teamcity/2025/10/the-state-of-cicd/)

CI도구는 가장 많이 사용하는 도구 3가지와 AWS의 CI도구를 포함해 비교했습니다.

| 구분 | Jenkins | GitHub Actions | GitLab CI | AWS CodePipeline |
|----|---|---|---|---|
| 도구 성격 | 오픈 소스 | GitHub 통합 | GitLab 통합 | AWS 전용 |
| 설정 방식 | GUI 및 Jenkinsfile (Groovy) | YAML (.github/workflows) | YAML (.gitlab-ci.yml) | AWS Console / IaC |
| 관리 주체 | 사용자 직접 관리 | GitHub, 사용자 직접 관리 | GitLab, 사용자 직접 관리 | AWS |
| 가격 | 무료 | public - 무료<br>private - $0.002/분 | 무료 - 400분/월 | V1 파이프라인 - 파이프라인 당 $1.00/월<br>V2 파이프라인 - $0.002/분 |

- 선택 도구: GitHub Actions
- 선택 이유
    - 하나의 인스턴스 환경
        - 현재 구조는 하나의 인스턴스로 빠르게 배포하는 구조입니다. Self-managed Runner 방식을 사용하는 경우 AWS의 public subnet에 CI runner를 위한 인스턴스가 필요합니다.
    - GitHub 통합 환경
        - 수동 배포에서 개발자의 어려움을 해결하기 위해 CI를 도입했습니다. 개발자가 통합과정에서 쉽게 GitHub 콘솔을 통해 버그와 테스트 결과를 확인할 수 있도록 코드 저장소인 GitHub와 같은 환경인 GitHub Actions를 선택했습니다.

### 이후 개선 방향

- 이후 레포지토리를 private 변경이 필요하게 된다면 Hosted Runner 방식으로 변경하는 것이 경제적일 수 있습니다.


# Github Actions


## 1. 구성요소

### 1) **GitHub(컨트롤 플레인)**

- .github/workflows/*.yml을 읽어 언제 어떤 Job을 돌릴지 스케줄링하고 로그/결과/권한/시크릿/승인을 관리하는 중앙 오케스트레이터

### 2) **Runner(실행기)**

- Job을 실제로 실행하는 머신
- Github-hosted runner : 매 실행마다 새로운 VM/컨테이너 환경이 뜨고 끝나면 폐기
- Self-hosted runner : EC2/온프레미스 등에 설치해서 돌리는 러너

### 3) **Cache(원격 캐시 스토리지)**

- 캐시 전용 원격 저장소

⇒ 캐시는 VM 내부가 아니라 GitHub 쪽 스토리지에 레포 단위로 쌓임

- 패키지 매니저, 의존성 캐시
- 빌드의 중간 산출물 캐시

### 4) **Artifacts(원격 아티팩트 스토리지)**

- 캐시랑 비슷한 원격 저장소지만 결과물 전달 목적을 가진 저장소
- 아티팩트 = 결과물 전달 목적(jar, build output, test report를 다음 job/사람에게 전달)
- run 단위로 분리되어 있음

### 5) **Secrets / OIDC / Permissions(보안 레이어)**

- 러너가 외부(AWS/서버)에 접근할 때 필요한 권한/비밀값을 Github가 정책으로 제어

## 2. 위치

Runner만 실행 머신으로 따로 있고 나머지(컨트롤 플레인, 캐시/아티팩트 저장소, 시크릿/권한)는 GitHub쪽(클라우드/SaaS)에 있습니다. 

## 3. 작업 과정

1. 컨트롤 플레인(GitHub)이 워크플로(Job)를 스케줄링
2. 컨트롤 플레인이 Runner에게 Job을 할당
3. Runner는 실행 중에 필요하면 GitHub가 제공하는 서비스들(캐시/아티팩트/시크릿/토큰)과 통신하면서 작업을 수행

## 4. 캐시

Spring과 Nextjs의 CI 속도를 높이기 위해선 캐싱이 필요합니다. 빌드 툴과 빌드 결과물을 지칭하는 세부적인 용어는 다르지만 큰 틀에서 보면 2가지 과정으로 나눌 수 있습니다. 

1. 빌드 툴 관련 캐싱
    
    Spring의 경우 gradle 자체와 maven central에서 다운받는 라이브러리를, nextjs의 경우 package-lock.json에 있는 라이브러리를 다운받아 캐싱한 후 이후 CI 과정에서 활용할 수 있습니다. 
    
    spring 캐싱 예시
    
    ```yaml
    name: Set up JDK 21 (with Gradle cache)
            uses: actions/setup-java@v4
            with:
              distribution: temurin
              java-version: "21"
              cache: gradle
    ```
    
    nextjs 캐싱 예시
    
    ```yaml
    - name: Set up Node (with npm cache)
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "npm"
    ```
    
2. 빌드 중간 산출물 캐싱
    
    Spring의 경우 빌드시 여러 중간 산출물이 나오게 되는데 대표적으로 컴파일 산출물(build/classes/java/main/**), 리소스 처리 산출물(build/resources/main/**)등이 있습니다. 
    
    Next의 경우에도 마찬가지로 .next/cache에 있는 Webpack 등이 있습니다. 이러한 중간 산출물을 캐싱함으로서 이후 코드가 바뀌지 않은 부분은 캐싱되어 있는 값을 사용함으로서 CI 속도를 줄일 수 있습니다.

## 5. 마켓 플레이스

- 다른 사람들이 만든 Actions(재사용 가능한 빌드/배포/유틸 단계)를 사용하게 해주는 공간
- 각 Action별 사용법, 입력값, 권한 등을 한 페이지로 정리
- 실행은 Runner가 하고 uses를 통해 action을 참조해서 가져오는 구조

# 다이어그램
아래 형식에 집중하여 작성하였습니다.
- 유저가 호출했을 때 리버스 프록시가 다른 노드를 어떻게 호출하는가?
- CI는 어떻게 동작하는가?
<img width="800" alt="katopia-bigbang-ci drawio" src="https://github.com/user-attachments/assets/76c3510b-e163-4622-81ae-7b5ff230c443" />


# 파이프라인 설계

prod 순서 : main 브랜치 pr → 빌드 툴 캐시 → 정적 분석 → 테스트(단위, 통합, e2e) → 빌드 → 산출물 저장 (+실패시 디스코드 알림)

dev 순서 : main 브랜치 pr → 빌드 툴 캐시 → 정적 분석 → 테스트(단위) → 빌드 → 산출물 저장 (+실패시 디스코드 알림)

## 1. Spring CI 파이프라인

### 순서

1. 사전에 정의해 둔 코드 규칙을 토대로 코드 분석
    
    - FE 코드 규칙
        <details>
        <summary>펼치기</summary>
        
        ### FE 코드 컨벤션 (Prettier & ESLint)
        
        https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/Frontend-Wiki
        
        **네이밍 규칙**
        
        | 항목 | 케이스 규칙 |
        | --- | --- |
        | 폴더명 | kebab-case |
        | 파일명 | camelCase |
        | 변수 및 함수명 | camelCase |
        | 서버 응답 데이터 | camelCase |
        | 컴포넌트명 | PascalCase |
        | 커스텀 훅 | useCamelCase |
        
        **Prettier**
        
        | 옵션 | 값 | 설명 |
        | --- | --- | --- |
        | trailingComma | all | 멀티라인 코드 diff 최소화 |
        | tabWidth | 2 | 가독성 향상 |
        | semi | true | 명시적 문장 종료 |
        | singleQuote | true | 일관된 문자열 표현 |
        | bracketSpacing | true | 객체 가독성 |
        | jsxBracketSameLine | false | JSX 가독성 |
        | printWidth | 100 | 과도한 줄바꿈 방지 |
        
        **ESLint**
        
        | 항목 | 설정 내용 |
        | --- | --- |
        | 기본 설정 | eslint:recommended |
        | TypeScript 설정 | @typescript-eslint/recommended |
        | 글로벌 환경 | browser, es2021 |
        | 무시 폴더 | dist/, node_modules/ |
        | 플러그인 | react, react-hooks, import |
        | 커스텀 룰 | no-console (warn), unused-vars (warn) |
    </details>

    - BE 코드 규칙
        <details>
        <summary>펼치기</summary>
        ### BE CheckStyle 설정
        
        https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/Backend-Wiki
        
        목표: 형식(스타일) + 기본 품질 규칙을 자동 검증
        
        | 항목 | 규칙 |
        | --- | --- |
        | 클래스/인터페이스명 | UpperCamelCase |
        | 메서드/변수명 | lowerCamelCase |
        | 상수명 | UPPER_SNAKE_CASE (static final) |
        | 패키지명 | 소문자 + 점(.) 구분 (com.example.project) |
        | 들여쓰기 | 공백 4칸(탭 금지) |
        | 최대 라인 길이 | 120 (단, URL/긴 문자열은 예외 허용 권장) |
        | 중괄호 | K&R (여는 {는 같은 줄, else/catch/finally는 닫는 }와 같은 줄) |
        | 한 줄 if/for | 중괄호 생략 금지 (항상 {} 사용) |
        | 공백 규칙 | 연산자 앞뒤 공백, if ( 처럼 키워드 뒤 공백, method(a, b) 쉼표 뒤 공백 |
        | import 규칙 | static 먼저, 그 다음 일반 import / 와일드카드 import 금지 / 사용하지 않는 import 금지 |
        | 클래스당 파일 | 한 파일에 public top-level class 1개 |
        | 멤버 선언 순서 | static 필드 → 인스턴스 필드 → 생성자 → public 메서드 → protected → package-private → private |
        | 매직 넘버 | 의미 없는 숫자 직접 사용 지양(상수화). 단, 0,1,-1 등은 예외 허용 |
        | 예외 처리 | 빈 catch 금지(최소 로깅/코멘트) / printStackTrace() 금지(로거 사용) |
        | 주석/Javadoc | public API/클래스/메서드는 Javadoc 권장(팀 룰로 “필수/권장” 선택) |
    </details>
2. 테스트
3. 빌드
4. 산출물 ec2에 저장


### Spring + dev
<details>
<summary>스크립트</summary>

```yaml
    name: CI (dev) - Spring
    
    on:
      pull_request:
        branches: ["main"]
        types: [opened, synchronize]
    
    permissions:
      contents: read
    
    jobs:
      ci:
        name: Build/Test/Analyze + SCP artifact
        runs-on: ubuntu-latest
        timeout-minutes: 30
    
        steps:
          - name: Checkout
            id: checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 1
    
          # Gradle 의존성/래퍼 캐시: setup-java에서 처리
          - name: Set up JDK 21 (+ Gradle dependency cache)
            id: setup_jdk
            uses: actions/setup-java@v4
            with:
              distribution: temurin
              java-version: "21"
              cache: gradle
              cache-dependency-path: |
                **/*.gradle*
                **/gradle-wrapper.properties
                gradle.properties
                settings.gradle*
    
          # "중간 산출물" 캐시 (프로젝트 루트 .gradle)
          - name: Cache project .gradle (intermediate outputs)
            id: cache_project_gradle
            uses: actions/cache@v4
            with:
              path: .gradle
              key: project-gradle-${{ runner.os }}-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties', 'gradle.properties', 'settings.gradle*') }}
              restore-keys: |
                project-gradle-${{ runner.os }}-
    
          - name: Ensure Gradle wrapper executable
            id: chmod_gradlew
            run: chmod +x ./gradlew
    
          # 2) 정적 분석 (SpotBugs, Checkstyle)
          - name: Static analysis (SpotBugs, Checkstyle)
            id: static_analysis
            run: ./gradlew --no-daemon --build-cache checkstyleMain checkstyleTest spotbugsMain spotbugsTest
    
          # 3) 테스트 (단위)
          - name: Unit tests
            id: unit_tests
            run: ./gradlew --no-daemon --build-cache test
    
          # 4) 빌드 (테스트는 위에서 이미 수행)
          - name: Build (bootJar)
            id: build_bootjar
            run: ./gradlew --no-daemon --build-cache bootJar -x test
    
          # 5) scp 전송
          - name: SCP to EC2
            id: scp_to_ec2
            if: github.event.pull_request.head.repo.full_name == github.repository
            shell: bash
            run: |
              mkdir -p ~/.ssh
              printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/community.pem
              chmod 600 ~/.ssh/community.pem
    
              scp -o StrictHostKeyChecking=no \
                -i ~/.ssh/community.pem \
                build/libs/*.jar \
                ec2-user@ktb-rian.com:/home/ec2-user/spring/
    
          # 실패 시 디스코드 알림 (실패 step name 포함)
          - name: Notify Discord on failure
            id: notify_discord
            if: failure() && github.event.pull_request.head.repo.full_name == github.repository
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
              STEPS_JSON: ${{ toJson(steps) }}
            shell: bash
            run: |
              RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              PR_URL="${{ github.server_url }}/${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
    
              # 실패한 step id 추출
              FAILED_IDS=$(echo "$STEPS_JSON" | jq -r '
                to_entries[]
                | select((.value.outcome == "failure") or (.value.conclusion == "failure"))
                | .key
              ' | tr '\n' ' ')
    
              # id -> 사람이 읽기 좋은 step name 매핑
              declare -A STEP_NAMES=(
                [checkout]="Checkout"
                [setup_jdk]="Set up JDK 21 (+ Gradle dependency cache)"
                [cache_project_gradle]="Cache project .gradle (intermediate outputs)"
                [chmod_gradlew]="Ensure Gradle wrapper executable"
                [static_analysis]="Static analysis (SpotBugs, Checkstyle)"
                [unit_tests]="Unit tests"
                [build_bootjar]="Build (bootJar)"
                [scp_to_ec2]="SCP to EC2"
              )
    
              if [ -z "$FAILED_IDS" ]; then
                FAILED_TEXT="(failed step unknown)"
              else
                FAILED_TEXT=""
                for id in $FAILED_IDS; do
                  name="${STEP_NAMES[$id]}"
                  if [ -z "$name" ]; then name="$id"; fi
                  FAILED_TEXT="${FAILED_TEXT}- ${name}\n"
                done
              fi
    
              payload=$(jq -n --arg content "❌ CI 실패: ${{ job.name }}\nRepo: ${{ github.repository }}\nPR: #${{ github.event.pull_request.number }} (${PR_URL})\nRun: ${RUN_URL}\n\nFailed step(s):\n${FAILED_TEXT}" '{content: $content}')
              curl -sS -H "Content-Type: application/json" -d "$payload" "$DISCORD_WEBHOOK_URL"
    
```
</details>

### Spring + prod

<details>
<summary>스크립트</summary>
    
```yaml
    name: CI (prod) - Spring
    
    on:
      pull_request:
        branches: ["main"]
        types: [opened, synchronize]
    
    permissions:
      contents: read
    
    jobs:
      ci:
        name: Build/Test/Analyze + SCP artifact
        runs-on: ubuntu-latest
        timeout-minutes: 30
    
        steps:
          - name: Checkout
            id: checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 1
    
          # Gradle 의존성/래퍼 캐시: setup-java에서 처리
          - name: Set up JDK 21 (+ Gradle dependency cache)
            id: setup_jdk
            uses: actions/setup-java@v4
            with:
              distribution: temurin
              java-version: "21"
              cache: gradle
              cache-dependency-path: |
                **/*.gradle*
                **/gradle-wrapper.properties
                gradle.properties
                settings.gradle*
    
          # "중간 산출물" 캐시 (프로젝트 루트 .gradle)
          - name: Cache project .gradle (intermediate outputs)
            id: cache_project_gradle
            uses: actions/cache@v4
            with:
              path: .gradle
              key: project-gradle-${{ runner.os }}-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties', 'gradle.properties', 'settings.gradle*') }}
              restore-keys: |
                project-gradle-${{ runner.os }}-
    
          - name: Ensure Gradle wrapper executable
            id: chmod_gradlew
            run: chmod +x ./gradlew
    
          # 2) 정적 분석 (SpotBugs, Checkstyle)
          - name: Static analysis (SpotBugs, Checkstyle)
            id: static_analysis
            run: ./gradlew --no-daemon --build-cache checkstyleMain checkstyleTest spotbugsMain spotbugsTest
    
          # 3) 테스트 (단위, e2e, 통합)
          - name: Unit tests
            id: unit_tests
            run: ./gradlew --no-daemon --build-cache test
    
          - name: Integration tests
            id: integration_tests
            run: ./gradlew --no-daemon --build-cache integrationTest
    
          - name: E2E tests
            id: e2e_tests
            run: ./gradlew --no-daemon --build-cache e2eTest
    
          # 4) 빌드 (테스트는 위에서 이미 수행)
          - name: Build (bootJar)
            id: build_bootjar
            run: ./gradlew --no-daemon --build-cache bootJar -x test
    
          # 5) scp 전송
          - name: SCP to EC2
            id: scp_to_ec2
            if: github.event.pull_request.head.repo.full_name == github.repository
            shell: bash
            run: |
              mkdir -p ~/.ssh
              printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/community.pem
              chmod 600 ~/.ssh/community.pem
    
              scp -o StrictHostKeyChecking=no \
                -i ~/.ssh/community.pem \
                build/libs/*.jar \
                ec2-user@ktb-rian.com:/home/ec2-user/spring/
    
          # 실패 시 디스코드 알림 (실패 step name 포함)
          - name: Notify Discord on failure
            id: notify_discord
            if: failure() && github.event.pull_request.head.repo.full_name == github.repository
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
              STEPS_JSON: ${{ toJson(steps) }}
            shell: bash
            run: |
              RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              PR_URL="${{ github.server_url }}/${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
    
              # 실패한 step id 추출
              FAILED_IDS=$(echo "$STEPS_JSON" | jq -r '
                to_entries[]
                | select((.value.outcome == "failure") or (.value.conclusion == "failure"))
                | .key
              ' | tr '\n' ' ')
    
              # id -> 사람이 읽기 좋은 step name 매핑
              declare -A STEP_NAMES=(
                [checkout]="Checkout"
                [setup_jdk]="Set up JDK 21 (+ Gradle dependency cache)"
                [cache_project_gradle]="Cache project .gradle (intermediate outputs)"
                [chmod_gradlew]="Ensure Gradle wrapper executable"
                [static_analysis]="Static analysis (SpotBugs, Checkstyle)"
                [unit_tests]="Unit tests"
                [integration_tests]="Integration tests"
                [e2e_tests]="E2E tests"
                [build_bootjar]="Build (bootJar)"
                [scp_to_ec2]="SCP to EC2"
              )
    
              if [ -z "$FAILED_IDS" ]; then
                FAILED_TEXT="(failed step unknown)"
              else
                FAILED_TEXT=""
                for id in $FAILED_IDS; do
                  name="${STEP_NAMES[$id]}"
                  if [ -z "$name" ]; then name="$id"; fi
                  FAILED_TEXT="${FAILED_TEXT}- ${name}\n"
                done
              fi
    
              payload=$(jq -n --arg content "❌ CI 실패: ${{ job.name }}\nRepo: ${{ github.repository }}\nPR: #${{ github.event.pull_request.number }} (${PR_URL})\nRun: ${RUN_URL}\n\nFailed step(s):\n${FAILED_TEXT}" '{content: $content}')
              curl -sS -H "Content-Type: application/json" -d "$payload" "$DISCORD_WEBHOOK_URL"
    
```
</details>

### 백엔드 (Spring Boot) 파이프라인

1. **환경 구성 (Setup Environment)**:
    - `actions/setup-java`를 사용하여 `Amazon Corretto 21` 환경 구축.
    - Gradle 캐싱을 적용하여 반복 빌드 시간 단축.
        - Gradle 캐싱
            - **방법**: `actions/setup-java` 설정 시 `cache: 'gradle'` 옵션을 추가하면 됩니다.
            - **원리**: 매번 수백 메가바이트의 외부 라이브러리를 인터넷에서 새로 다운로드받지 않고, 이전에 받아둔 라이브러리들(`~/.gradle` 폴더)을 재사용합니다.
            - **효과**: 네트워크 비용과 입출력(I/O) 시간이 줄어들어, 프로젝트 규모에 따라 **빌드 시간이 30~50% 이상 단축**됩니다.
2. **정적 분석 (Static Analysis)**:  
    CI 시점에서 정적 분석을 하면 정적 분석을 강제하여 일관된 분석이 가능하고, 병합 전 문제를 발견해 빠른 실패가 가능합니다.  
    정적 분석은 코드를 실행하지 않고 코드 품질을 향상시킵니다.

    1. 런타임 전 버그 발견
        - 실행 전 발생할 수 있는 오류를 발견합니다.
        - 사용하지 않는 변수, null 참조, 타입 불일치 등
    2. 코드 일관성 유지
        - 코드의 스타일을 검사합니다.
        - 들여쓰기 4칸 준수, 변수명 낙타표기법 준수 등
        - 여러 팀원의 코드를 일관된 스타일로 유지하고, 코드가 깔끔해지면 리뷰 시간이 줄어듭니다.
    3. 보안 취약점 발견
        - 민감 정보 노출과 알려진 보안 취약점을 발견합니다.
        - SQL Injection 취약점, 하드 코딩된 API key 등
    4. 의존성, 라이브러리 문제 발견
        - 사용하지 않는 의존성, 보안에 취약한 라이브러리 버전 등

    각 정적분석을 위해 정적 분석 툴을 사용합니다

    1. SpotBugs  
        잠재적 버그 패턴을 검사합니다.  
        방법: `./gradlew spotbugsMain` 로 실행합니다.
    2. Checkstyle  
        코드 컨벤션을 검사해 일관성을 유지시킵니다.  
        방법: `./gradlew checkstyleMain` 로 실행합니다.

    오류 발생 시
    - GitHub PR 화면에서 각 정적분석 별 실패 처리 결과가 나옵니다.
    - SpotBugs, Checkstyle은 리포트가 생성, Gradle은 빌드 실패로 컴파일 에러가 출력됩니다.

3. **테스트 (Test)**:
    - `./gradlew test`: JUnit 기반 단위 및 통합 테스트 실행.
4. **빌드 및 패키징 (Build)**:
    - `./gradlew bootJar`를 통해 실행 가능한 `JAR` 파일 생성.
    

### Next CI 스크립트
### Nextjs + dev

<details>
<summary>스크립트</summary>
    
```yaml
    name: CI (dev) - Next.js
    
    on:
      pull_request:
        branches: ["main"]
        types: [opened, synchronize]
    
    permissions:
      contents: read
    
    jobs:
      ci:
        name: Analyze/Test/Build + Archive + SCP
        runs-on: ubuntu-latest
        timeout-minutes: 30
    
        steps:
          - name: Checkout
            id: checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 1
    
          # npm 의존성 캐시: setup-node에서 처리
          - name: Set up Node 20 (+ npm dependency cache)
            id: setup_node
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "npm"
              cache-dependency-path: |
                package-lock.json
                **/package-lock.json
    
          # "중간 산출물" 캐시 (Next.js 빌드 캐시)
          - name: Cache Next.js build cache (.next/cache)
            id: cache_next_cache
            uses: actions/cache@v4
            with:
              path: .next/cache
              key: next-cache-${{ runner.os }}-${{ hashFiles('package-lock.json', '**/package-lock.json', 'next.config.*', 'tsconfig.json') }}
              restore-keys: |
                next-cache-${{ runner.os }}-
    
          # 의존성 설치
          - name: Install dependencies
            id: npm_ci
            run: npm ci
    
          # 2) 코드 분석 4종: TypeScript / ESLint / Prettier / npm audit
          - name: TypeScript typecheck
            id: ts_typecheck
            run: npx tsc --noEmit
    
          - name: ESLint
            id: eslint
            run: npm run lint
    
          - name: Prettier (check)
            id: prettier_check
            run: npx prettier --check .
            continue-on-error: true
    
          - name: npm audit (high+)
            id: npm_audit
            run: npm audit --audit-level=high
    
          # 3) 테스트 (단위)
          - name: Unit tests
            id: unit_tests
            run: npm run test:unit
            
          # 4) 빌드
          - name: Build (next build)
            id: build_next
            run: npm run build
    
          # 5) 압축 (node_modules, .git, .github 제외)
          - name: Archive
            id: archive
            shell: bash
            run: |
              rm -f bigbang_nextjs.tgz
              tar --exclude=.git \
                  --exclude=.github \
                  --exclude=node_modules \
                  --exclude=bigbang_nextjs.tgz \
                  -czf bigbang_nextjs.tgz .
    
          # 6) scp 전송 (PR이 fork에서 오면 secrets 미주입이라 스킵)
          - name: SCP to EC2
            id: scp_to_ec2
            if: github.event.pull_request.head.repo.full_name == github.repository
            shell: bash
            run: |
              mkdir -p ~/.ssh
              printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/community.pem
              chmod 600 ~/.ssh/community.pem
    
              scp -o StrictHostKeyChecking=no \
                -i ~/.ssh/community.pem \
                bigbang_nextjs.tgz \
                ec2-user@ktb-rian.com:/home/ec2-user/nextjs.tgz
    
          # 실패 시 디스코드 알림 (실패 step name 포함)
          - name: Notify Discord on failure
            id: notify_discord
            if: failure() && github.event.pull_request.head.repo.full_name == github.repository
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
              STEPS_JSON: ${{ toJson(steps) }}
            shell: bash
            run: |
              RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              PR_URL="${{ github.server_url }}/${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
    
              FAILED_IDS=$(echo "$STEPS_JSON" | jq -r '
                to_entries[]
                | select((.value.outcome == "failure") or (.value.conclusion == "failure"))
                | .key
              ' | tr '\n' ' ')
    
              declare -A STEP_NAMES=(
                [checkout]="Checkout"
                [setup_node]="Set up Node 20 (+ npm dependency cache)"
                [cache_next_cache]="Cache Next.js build cache (.next/cache)"
                [npm_ci]="Install dependencies"
                [ts_typecheck]="TypeScript typecheck"
                [eslint]="ESLint"
                [prettier_check]="Prettier (check)"
                [npm_audit]="npm audit (high+)"
                [unit_tests]="Unit tests"
                [build_next]="Build (next build)"
                [archive]="Archive"
                [scp_to_ec2]="SCP to EC2"
              )
    
              if [ -z "$FAILED_IDS" ]; then
                FAILED_TEXT="(failed step unknown)"
              else
                FAILED_TEXT=""
                for id in $FAILED_IDS; do
                  name="${STEP_NAMES[$id]}"
                  if [ -z "$name" ]; then name="$id"; fi
                  FAILED_TEXT="${FAILED_TEXT}- ${name}\n"
                done
              fi
    
              payload=$(jq -n --arg content "❌ CI 실패: ${{ job.name }}\nRepo: ${{ github.repository }}\nPR: #${{ github.event.pull_request.number }} (${PR_URL})\nRun: ${RUN_URL}\n\nFailed step(s):\n${FAILED_TEXT}" '{content: $content}')
              curl -sS -H "Content-Type: application/json" -d "$payload" "$DISCORD_WEBHOOK_URL"
    
```
</details>

### Nextjs + prod

<details>
<summary>스크립트</summary>

```yaml
    name: CI (prod) - Next.js
    
    on:
      pull_request:
        branches: ["main"]
        types: [opened, synchronize]

    permissions:
      contents: read
    
    jobs:
      ci:
        name: Analyze/Test/Build + Archive + SCP
        runs-on: ubuntu-latest
        timeout-minutes: 30
    
        steps:
          - name: Checkout
            id: checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 1
    
          # npm 의존성 캐시: setup-node에서 처리
          - name: Set up Node 20 (+ npm dependency cache)
            id: setup_node
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "npm"
              cache-dependency-path: |
                package-lock.json
                **/package-lock.json
    
          # "중간 산출물" 캐시 (Next.js 빌드 캐시)
          - name: Cache Next.js build cache (.next/cache)
            id: cache_next_cache
            uses: actions/cache@v4
            with:
              path: .next/cache
              key: next-cache-${{ runner.os }}-${{ hashFiles('package-lock.json', '**/package-lock.json', 'next.config.*', 'tsconfig.json') }}
              restore-keys: |
                next-cache-${{ runner.os }}-
    
          # 의존성 설치
          - name: Install dependencies
            id: npm_ci
            run: npm ci
    
          # 2) 코드 분석 4종: TypeScript / ESLint / Prettier / npm audit
          - name: TypeScript typecheck
            id: ts_typecheck
            run: npx tsc --noEmit
    
          - name: ESLint
            id: eslint
            run: npm run lint
    
          - name: Prettier (check)
            id: prettier_check
            run: npx prettier --check .
    
          - name: npm audit (high+)
            id: npm_audit
            run: npm audit --audit-level=high
    
          # 3) 테스트 (단위, e2e, 통합)
          - name: Unit tests
            id: unit_tests
            run: npm run test:unit
    
          - name: Integration tests
            id: integration_tests
            run: npm run test:integration
    
          - name: E2E tests
            id: e2e_tests
            run: npm run test:e2e
    
          # 4) 빌드
          - name: Build (next build)
            id: build_next
            run: npm run build
    
          # 5) 압축 (node_modules, .git, .github 제외)
          - name: Archive
            id: archive
            shell: bash
            run: |
              rm -f bigbang_nextjs.tgz
              tar --exclude=.git \
                  --exclude=.github \
                  --exclude=node_modules \
                  --exclude=bigbang_nextjs.tgz \
                  -czf bigbang_nextjs.tgz .
    
          # 6) scp 전송 (PR이 fork에서 오면 secrets 미주입이라 스킵)
          - name: SCP to EC2
            id: scp_to_ec2
            if: github.event.pull_request.head.repo.full_name == github.repository
            shell: bash
            run: |
              mkdir -p ~/.ssh
              printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/community.pem
              chmod 600 ~/.ssh/community.pem
    
              scp -o StrictHostKeyChecking=no \
                -i ~/.ssh/community.pem \
                bigbang_nextjs.tgz \
                ec2-user@ktb-rian.com:/home/ec2-user/nextjs.tgz
    
          # 실패 시 디스코드 알림 (실패 step name 포함)
          - name: Notify Discord on failure
            id: notify_discord
            if: failure() && github.event.pull_request.head.repo.full_name == github.repository
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
              STEPS_JSON: ${{ toJson(steps) }}
            shell: bash
            run: |
              RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              PR_URL="${{ github.server_url }}/${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
    
              FAILED_IDS=$(echo "$STEPS_JSON" | jq -r '
                to_entries[]
                | select((.value.outcome == "failure") or (.value.conclusion == "failure"))
                | .key
              ' | tr '\n' ' ')
    
              declare -A STEP_NAMES=(
                [checkout]="Checkout"
                [setup_node]="Set up Node 20 (+ npm dependency cache)"
                [cache_next_cache]="Cache Next.js build cache (.next/cache)"
                [npm_ci]="Install dependencies"
                [ts_typecheck]="TypeScript typecheck"
                [eslint]="ESLint"
                [prettier_check]="Prettier (check)"
                [npm_audit]="npm audit (high+)"
                [unit_tests]="Unit tests"
                [integration_tests]="Integration tests"
                [e2e_tests]="E2E tests"
                [build_next]="Build (next build)"
                [archive]="Archive"
                [scp_to_ec2]="SCP to EC2"
              )
    
              if [ -z "$FAILED_IDS" ]; then
                FAILED_TEXT="(failed step unknown)"
              else
                FAILED_TEXT=""
                for id in $FAILED_IDS; do
                  name="${STEP_NAMES[$id]}"
                  if [ -z "$name" ]; then name="$id"; fi
                  FAILED_TEXT="${FAILED_TEXT}- ${name}\n"
                done
              fi
    
              payload=$(jq -n --arg content "❌ CI 실패: ${{ job.name }}\nRepo: ${{ github.repository }}\nPR: #${{ github.event.pull_request.number }} (${PR_URL})\nRun: ${RUN_URL}\n\nFailed step(s):\n${FAILED_TEXT}" '{content: $content}')
              curl -sS -H "Content-Type: application/json" -d "$payload" "$DISCORD_WEBHOOK_URL"
    
```
</details>

### 프론트엔드 (Next.js) 파이프라인

1. **환경 구성 (Setup Environment)**:
    - `actions/setup-node`를 사용하여 `Node.js 22` 환경 구축.
        - actions/setup-node
            - **의미**: GitHub Actions가 제공하는 **공식 라이브러리(Action)**입니다.
            - **역할**: GitHub Actions가 실행되는 가상 머신(리눅스 등)에 지정한 **특정 Node.js 버전(v22)**을 설치하고 환경 변수를 세팅합니다.
            - **왜 하는가?**: 개발자마다 로컬의 Node 버전이 다를 수 있는데, CI 서버에서는 항상 동일한 버전으로 빌드하여 **"내 컴퓨터에선 되는데 서버에선 안 돼요"**라는 상황을 방지하기 위해서입니다.
    - `npm ci`를 통해 의존성 설치 (잠금 파일을 기반으로 일관된 환경 보장).
        - npm ci
            
            **일관성 보장**: `npm install`은 상황에 따라 `package-lock.json`을 수정하기도 하지만, `npm ci`는 오직 **`package-lock.json`에 적힌 버전과 똑같이**만 설치합니다. 만약 파일이 일치하지 않으면 설치를 중단(Fail)합니다.
            
2. **정적 분석 (Static Analysis)**:  
    CI 시점에서 정적 분석을 하면 정적 분석을 강제하여 일관된 분석이 가능하고, 병합 전 문제를 발견해 빠른 실패가 가능합니다.  
    정적 분석은 코드를 실행하지 않고 코드 품질을 향상시킵니다.

    1. 런타임 전 버그 발견
        - 실행 전 발생할 수 있는 오류를 발견합니다.
        - undefined 참조, 타입 오류, Next.js Server/Client Component 혼용 오류 등
    2. 코드 일관성 유지
        - 코드의 스타일과 포맷을 검사합니다.
    3. 보안 취약점 발견
        - 민감 정보 노출과 알려진 보안 취약점을 발견합니다.
        - XSS 취약점, `eval()`, `dangerouslySetInnerHTML` 사용 등
    4. 의존성, 라이브러리 문제 발견
        - 알려진 취약점이 있는 npm 패키지 등

    각 정적분석을 위해 정적 분석 툴을 사용합니다

    1. TypeScript  
        - 방법: `tsc --noEmit`
    2. ESLint  
        - ESLint는 코드 품질에 대한 정적분석으로 런타임 에러를 방지할 수 있다 -> ESLint 실패 시 CI 실패로 이어져야 합니다.
        - 개발 서버에서는 개발 편의성을 위해 ESLint 설정파일에서 no-console와 같은 설정은 warn으로 설정할 필요가 있습니다.  
        - 방법: `npm run lint`
    3. Prettier  
        - Prettier는 포맷터이므로 개발 서버에서는 실패해도 CI는 성공으로 설정합니다.
            - Prettier 실패에 대한 로그는 나오도록 설정
            - 추가적으로 ide에서 prettier 설정이 자동 적용되도록 설정
        - prod CI에서는 이미 dev CI에서 경고를 주고 ide 자동 적용도 설정했기 때문에 이후 코드 일관성을 위해 error로 적용합니다.
        - 방법: `prettier --check .`
    4. npm audit  
        - 방법: `npm audit`

    오류 발생 시
    - GitHub PR 화면에서 각 정적분석 별 실패 처리 결과가 나옵니다.
    - TypeScript는 타입 에러 출력, ESLint은 위반 항목 출력, Prettier은 포맷 안 된 파일 목록, npm audit은 취약점 목록이 출력됩니다
    - Artifacts에 리포트가 생성됩니다.    
3. **빌드 및 패키징 (Build )**:
    - `npm run build` 실행 (Next.js 최적화 빌드 수행).

<!-- 브랜치 전략은 현재 삭제 되었습니다.

# Feature 브랜치 전략

feature 브랜치는 이후 기능이 완성된 후 main, dev 브랜치와 병합해야 합니다. 이때 코드상의 문제가 많이 발생하면 pr이 어려워지고 이미 기능이 완성된 코드이기 때문에 수정하기도 번거롭습니다. 따라서 저희는 feature 브랜치에 최소한의 CI를 설정하여 이후 PR 과정을 원활히 진행할 수 있게 하였습니다. 

feature 브랜치 CI 순서 : feature push → 정적 파일 분석 → 빌드 여부 확인

### Spring

<details>
<summary>script</summary>

```yaml
name: CI (feature) - Spring (Checkstyle/SpotBugs/Test/Build)

on:
  push:
    branches:
      - "feat/**"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 1

      - name: Set up JDK 21 (+ Gradle cache)
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: gradle
          cache-dependency-path: |
            **/*.gradle*
            **/gradle-wrapper.properties
            gradle.properties
            settings.gradle*

      - name: Grant execute permission to gradlew
        run: chmod +x ./gradlew

      - name: Static analysis + Test + Build (no artifact upload)
        run: |
          ./gradlew \
            checkstyleMain checkstyleTest \
            spotbugsMain spotbugsTest \
            test \
            bootJar \
            --no-daemon
```
</details>

### Nextjs


<details>
<summary>script</summary>

```yaml
name: CI (feature) - Next.js (Static checks + Build)

on:
  push:
    branches:
      - "feat/**"
  workflow_dispatch:

concurrency:
  group: ci-feature-next-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 1

      - name: Set up Node.js 20 (+ npm cache)
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: |
            package-lock.json

      - name: Install dependencies
        run: npm ci

      # Next.js 빌드 캐시(선택): CI 속도 개선용, 산출물 저장 아님
      - name: Cache Next.js build cache
        uses: actions/cache@v4
        with:
          path: .next/cache
          key: ${{ runner.os }}-nextcache-${{ hashFiles('package-lock.json') }}-${{ hashFiles('**/*.[jt]s', '**/*.[jt]sx', '**/*.json') }}
          restore-keys: |
            ${{ runner.os }}-nextcache-${{ hashFiles('package-lock.json') }}-
            ${{ runner.os }}-nextcache-

      # 2) 코드 분석 4종: TypeScript / ESLint / Prettier / npm audit
      - name: TypeScript typecheck
        id: ts_typecheck
        run: npx tsc --noEmit

      - name: ESLint
        id: eslint
        run: npm run lint

      - name: Prettier (check)
        id: prettier_check
        run: npx prettier --check .
        continue-on-error: true

      - name: npm audit (high+)
        id: npm_audit
        run: npm audit --audit-level=high

      # 3) 빌드 성공 여부만 확인 (산출물 업로드 X)
      - name: Build
        id: build
        run: npm run build
```
</details> -->