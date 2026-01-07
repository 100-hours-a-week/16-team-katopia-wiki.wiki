# CI 파이프라인 다이어그램
- 다이어그램 넣어주세요

# CI 설계 문서
## 선택한 CI 도구
- CI 도구 비교

    | | Jenkins | GitHub Actions | GitLab CI | AWS CodePipeline
    -- | -- | -- | -- | --
    도구 성격 | 오픈 소스 | GitHub 통합 SaaS | GitLab 통합 플랫폼 | AWS 전용 오케스트레이터
    설정 방식 | GUI 및 Jenkinsfile (Groovy) | YAML (.github/workflows) | YAML (.gitlab-ci.yml) | AWS Console / IaC (Terraform)
    관리 주체 | 사용자 직접 관리 | GitHub | GitLab | AWS
    확장성 | 1,800+ 플러그인 (무한대) | Marketplace Action 활용 | 내장 기능 및 Docker 중심 | AWS 서비스 간 연동 최적화
    가격 | 무료 | 무료 티어 제공 | 무료 티어 제공 | 파이프라인당 비용 + 실행비


- **선택 도구**: GitHub Actions
- **선택 이유**:
    - 단일 인스턴스 환경에 적합
        - 별도의 인프라(Jenkins 서버 등) 없이 GitHub 저장소와 즉시 연동 가능.
    - GitHub에 종속되어 있지만 소스 저장소로 GitHub를 사용
        - 별도의 관리가 필요하지 않음(보안 패치, 서버 용량 관리 등)
        - 깃허브 이벤트(PR 등)와 강력한 연동
        - 빠른 실패(Fail Fast)를 위해 PR 생성 시 즉각적인 피드백 제공에 최적화.
    - `YAML` 설정을 통한 파이프라인 버전 관리 용이.
    - 프로젝트의 구조 상 복잡한 빌드 로직이 필요하지 않음.

## 파이프라인 단계별 세부 설계
### A. 프론트엔드(Next.js) 파이프라인
1. **환경 구성 (Setup Environment)**:
    - `actions/setup-node`를 사용하여 `Node.js 22` 환경 구축.
        - actions/setup-node
            - **의미**: GitHub Actions가 제공하는 **공식 라이브러리**입니다.
            - **역할**: GitHub Actions가 실행되는 가상 머신(리눅스 등)에 지정한 **특정 Node.js 버전**을 설치하고 환경 변수를 세팅합니다.
             - **왜 하는가?**: 개발자마다 로컬의 Node 버전이 다를 수 있는데, CI 서버에서는 항상 동일한 버전으로 빌드하여 **"내 컴퓨터에선 되는데 서버에선 안 돼요"**라는 상황을 방지하기 위해서입니다.
    - `npm ci`를 통해 의존성 설치 (잠금 파일을 기반으로 일관된 환경 보장).
        - npm ci
            
            **일관성 보장**: `npm install`은 상황에 따라 `package-lock.json`을 수정하기도 하지만, `npm ci`는 오직 **`package-lock.json`에 적힌 버전과 똑같이**만 설치합니다. 만약 파일이 일치하지 않으면 설치를 중단(Fail)합니다.
            
2. **정적 분석 (Static Analysis)**:
    - **ESLint**: 코드 컨벤션 및 잠재적 에러 사전 검사.
    - **TypeScript Check**: `tsc --noEmit`으로 런타임 타입 오류 방지.
        - tsc —noEmit
            
            결과물인 JavaScript 파일은 만들지 마라(`--noEmit`)는 뜻입니다.
            
            TS는 자바처럼 컴파일 시점에 바이트코드가 생성되는 강타입 언어는 아닙니다. 하지만 **빌드 단계(컴파일 타임)**에서 타입 오류를 미리 잡아내어, 런타임(실제 서비스 중)에 **`undefined` 객체 참조** 같은 치명적인 에러가 터지는 것을 막아주는 '안전 그물' 역할을 합니다.
            
3. **단위 테스트 (Unit Test)**:
    - **Vitest**: 유틸리티 함수 및 비즈니스 로직 검증.
        - Vitest
            - **정의**: Vite 기반 프로젝트(Next.js 포함)에서 사용하는 **매우 빠른 유니트 테스트 프레임워크**입니다.
            - **역할**: 작은 기능 단위(함수, 컴포넌트 등)가 의도대로 작동하는지 검증합니다.
            - **왜 사용하는가?**: 위키에 명시된 대로 **단위 테스트**를 통해 코드를 수정했을 때 기존 기능이 망가지지 않았는지 자동으로 확인하기 위함입니다.
4. **빌드 및 패키징 (Build & Artifact)**:
    - `npm run build` 실행 (Next.js 최적화 빌드 수행).
    - 수동 배포 시 수행하던 `tar czf` 과정을 자동화하여 빌드 산출물을 아티팩트로 저장.
        - 아티팩트
            - **정의**: 빌드 결과물(Next.js의 경우 `.next` 폴더나 압축된 `tgz` 파일)을 **GitHub 서버의 임시 저장소**에 올리는 행위입니다.
            - **의미**: 빌드가 끝난 뒤에 이 파일을 다운로드하여 서버에 배포하거나, 나중에 문제가 생겼을 때 당시의 빌드 결과물을 확인하기 위해 사용합니다. 일종의 **빌드 결과물 스냅샷**입니다.

### B. 백엔드(Spring Boot) 파이프라인

1. **환경 구성 (Setup Environment)**:
    - `actions/setup-java`를 사용하여 `Amazon Corretto 21` 환경을 구축.
    - Gradle 캐싱을 적용하여 반복 빌드 시간 단축.
        - Gradle 캐싱
            - **방법**: `actions/setup-java` 설정 시 `cache: 'gradle'` 옵션을 추가하면 됩니다.
            - **원리**: 매번 수백 메가바이트의 외부 라이브러리를 인터넷에서 새로 다운로드받지 않고, 이전에 받아둔 라이브러리들(`~/.gradle` 폴더)을 재사용합니다.
            - **효과**: 네트워크 비용과 입출력(I/O) 시간이 줄어들어, 프로젝트 규모에 따라 **빌드 시간이 30~50% 이상 단축**됩니다.
2. **정적 분석 (Static Analysis)**:
    - **Checkstyle**: 팀 협약에 따른 Java 코드 스타일 및 가독성 검사합니다.
        - Checkstyle
            - **장점**: 코드 로직이 아니라 **스타일**을 검사합니다. (예: 들여쓰기 4칸 준수, 변수명 낙타표기법 준수 등)
            - **이유**: 팀 프로젝트에서 여러 명이 코드를 짤 때, 한 사람이 짠 것처럼 **일관된 코드 스타일**을 유지하기 위해서입니다. 코드가 깔끔해지면 리뷰 시간이 줄어듭니다.
3. **테스트 (Test)**:
    - `./gradlew test`: JUnit 기반 단위 및 통합 테스트 실행.
    - **JaCoCo**: 테스트 커버리지를 측정하여 품질 지표 관리.
        - JaCoCo
            - **정의**: 자바 코드의 **테스트 커버리지**를 측정하는 라이브러리입니다.
            - **역할**: 테스트 코드가 실제 소스 코드의 **어느 부분을 실행했는지(커버했는지)** 백분율로 보여줍니다.
            - **왜 하는가?**: "내 코드는 테스트가 잘 되어 있어"라는 주관적인 판단 대신, "이 코드는 테스트 커버리지가 80%입니다"라는 객체적인 지표를 얻기 위해서입니다. 품질 관리를 위한 강력한 근거가 됩니다.
4. **빌드 및 패키징 (Build & Artifact)**:
    - `./gradlew bootJar`를 통해 실행 가능한 `JAR` 파일 생성.
    - 빌드 결과물(`build/libs/*.jar`)을 이후 배포 단계에서 사용할 수 있도록 아티팩트 저장소에 보관.

## 설계의 공학적 기대 효과
- **환경 독립성**: 개발자의 로컬 환경에 의존하지 않고, 독립된 GitHub Actions Runner(서버)에서 일관된 빌드 성공 여부를 확인.
- **통합 지옥 방지**: PR 단계에서 빌드 실패를 차단함으로써, `dev` 브랜치에 깨진 코드가 섞이는 것을 막음.
- **수동 공수 제거**: 수동으로 압축하고 전송하던 시간을 줄여, 개발자가 로직 구현과 트러블 슈팅에 집중.

# 설정 및 스크립트 명세
## CI 파이프라인 구현 세부 명세서 (GitHub Actions)
### A. 프론트엔드(Next.js) 명세

항목 | 내용 | 비고
-- | -- | --
설정 파일 | .github/workflows/fe-ci.yml | GitHub Actions 전용 경로
사용 도구 | Node.js 22, npm, ESLint, TypeScript, Vitest | 위키 기술 스택 반영
핵심 스크립트 | npm ci → npm run lint → tsc --noEmit → npm run test → npm run build | 단계별 순차 실행
빌드 성공 조건 | 모든 검사 단계에서 Exit Code 0 반환 | 에러 발생 시 즉시 중단
산출물 보관 | .next 및 정적 파일 압축 후 Artifacts 저장 | actions/upload-artifact 사용

### B. 백엔드(Spring Boot) 명세

항목 | 내용 | 비고
-- | -- | --
설정 파일 | .github/workflows/be-ci.yml | GitHub Actions 전용 경로
사용 도구 | Amazon Corretto 21 (JDK), Gradle, Checkstyle, JaCoCo | 위키 기술 스택 반영
핵심 스크립트 | ./gradlew checkstyleMain → ./gradlew test → ./gradlew bootJar | 정적 분석 포함
테스트 커버리지 | JaCoCo 기준 Line Coverage 80% 이상 | 프로젝트 품질 지표
빌드 성공 조건 | 테스트 통과 및 Checkstyle 위반 0건 | 품질 강제화
산출물 보관 | build/libs/*.jar 파일 Artifacts 저장 | 배포 단계로 전달

##  브랜치 전략 및 CI 트리거 정책
### Pull Request (PR) 정책

- **트리거**: `dev` 또는 `main` 브랜치로 향하는 모든 PR 생성 및 업데이트 시 실행.
- **목적**: 코드 병합 전 빌드 및 테스트 성공 여부를 시스템적으로 검증.
- **강제성**: CI 성공 결과가 없을 경우 GitHub 상에서 **'Merge' 버튼 비활성화** (Branch Protection Rule 적용).

### Push / Merge 정책

- **트리거**: `dev`(개발) 또는 `main`(운영) 브랜치에 직접 Push되거나 PR이 머지될 때 실행.
- **동작**: CI 단계 통과 후, 미리 정의된 **배포 스크립트 (CD)**를 호출하여 실시간 서버 반영.

## CI 결과 활용 및 알림 방안
### 실패 시 대응 (Failure Notification)

- **Slack 알림**: `action-slack` 라이브러리를 연동하여 실패 시 즉시 팀 채널에 메시지 전송.
- **내용**: 실패한 작업명, 커밋 메시지, 에러 로그 바로가기 링크 포함.
- **즉각 피드백**: "빠른 실패(Fail Fast)" 원칙에 따라 담당자가 즉시 수정에 착수하도록 유도.

### 성공 시 활용 (Success Indicators)

- **빌드 배지 (Badge)**: 저장소 `README.md` 상단에 실시간 빌드 상태 표시 (Passing/Failing).
- **PR 상태 체크**: GitHub PR 화면 하단에 초록색 체크마크 표시로 리뷰어에게 신뢰도 제공.

## 공학적 설계 근거
1. **일관된 환경**: `npm ci`와 `setup-java`를 통해 개발자 개별 PC 환경이 아닌, 독립된 표준 환경에서 빌드 신뢰성을 확보.
2. **품질의 수치화**: JaCoCo와 Checkstyle을 CI에 포함함으로써 "깨끗한 코드"에 대한 정량적 근거를 PL 및 평가자에게 제시.
3. **리소스 최적화**: PR 단계에서 오류를 먼저 걸러냄으로써, 잘못된 코드가 배포 서버(EC2)까지 도달하여 발생하는 장애 비용을 최소화.