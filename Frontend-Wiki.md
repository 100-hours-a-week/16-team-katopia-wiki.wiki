# Katopia Frontend Wiki

### [서비스 바로가기](https://github.com/100-hours-a-week/16-team-katopia-fe)
[Frontend Repository](https://github.com/100-hours-a-week/16-team-katopia-fe)

역할 - joody.joo (Front-end & Design)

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
기간 | 주요 작업
-- | --
01/19 ~ 01/20 | OAuth 로그인 플로우 설계 및 인증 처리 구현
01/21 ~ 01/22 | 최초 프로필 입력 UI/Validation 구현 및 프로필 생성 API 연동
01/22 ~ 01/23 | 글로벌 레이아웃·네비게이션 바 구성 및 전체 피드 조회
01/23 ~ 01/24 | 게시물 상세 페이지 및 좋아요·댓글 UI 구현
01/24 ~ 01/25 | 게시글 작성 플로우 및 이미지 업로드 기능 구현
01/26 ~ 01/27 | 댓글 CRUD, 좋아요 Optimistic Update, 검색 기본 구조 구현
01/27 | 마이프로필 v1 구현 (프로필 정보 + 내 게시물 조회)
02/09 ~ 02/10 | 북마크 기능 구조 설계 및 북마크 목록 조회
02/11 ~ 02/13 | 팔로우/언팔로우 기능 및 추천 사이즈·분석 결과 UI 연동
02/17 ~ 02/23 | 투표 기능 구현 (생성 → 참여 → 결과 조회)
02/24 ~ 02/26 | 검색 기능 확장 (팔로우 여부·해시태그 기반 검색)
02/27 | 마이프로필 v2 구현 (북마크 탭 추가)
03/09 ~ 03/13 | 알림센터 UI 및 알림 조회·읽음 처리 기능 구현
03/17 ~ 03/18 | 검색 구조 리팩토링 및 UX 개선
03/20 | 마이프로필 v3 구현 (투표 게시물 관리 및 삭제)
03/20 | 전체 기능 QA 및 스프린트 릴리즈


<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목 | 케이스 규칙 |
|-----|----------|
| 폴더명 | kebab-case |
| 파일명 | camelCase |
| 변수 및 함수명 | camelCase |
| 서버 응답 데이터 | camelCase |
| 컴포넌트명 | PascalCase |
| 커스텀 훅 | useCamelCase |

**Prettier**
| 옵션 | 값 | 설명 |
|-----|---|-----|
| trailingComma | all | 멀티라인 코드 diff 최소화 |
| tabWidth | 2 | 가독성 향상 |
| semi | true | 명시적 문장 종료 |
| singleQuote | true | 일관된 문자열 표현 |
| bracketSpacing | true | 객체 가독성 |
| jsxBracketSameLine | false | JSX 가독성 |
| printWidth | 100 | 과도한 줄바꿈 방지 |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 | eslint:recommended |
| TypeScript 설정 | @typescript-eslint/recommended |
| 글로벌 환경 | browser, es2021 |
| 무시 폴더 | dist/, node_modules/ |
| 플러그인 | react, react-hooks, import |
| 커스텀 룰 | no-console (warn), unused-vars (warn) |

### 깃 브랜치 전략
#### 기본 브랜치
| 브랜치 | 설명 |
|------|-----|
| main | 배포 기준 브랜치 |
| dev | 개발 통합 브랜치 |

#### 작업 브랜치 네이밍 규칙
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
| style | 코드 스타일 변경 |
| refactor | 리팩토링 |
| test | 테스트 코드 |
| chore | 빌드/환경 설정 |
| design | UI 스타일 변경 |
| comment | 주석 추가/수정 |
| rename | 파일/변수명 변경 |
| remove | 파일/코드 삭제 |
| BREAKING CHANGE | 호환성 깨지는 변경 |
| HOTFIX | 긴급 수정 |

### PR 컨벤션
예시: Feature - 메인 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 기능 추가 | Feature | 신규 기능 개발 |
| 버그 수정 | Fix | 기능 오류 수정 |
| UI/스타일 수정 | Design | UI 개선 |
| 성능 개선 | Perf | 렌더링/속도 개선 |
| 리팩토링 | Refactor | 구조 개선 |
| 긴급 수정 | Hotfix | 운영 이슈 대응 |
| 주석 추가/수정 | Comment | 설명 보강 |
| 브랜치 병합 | Merge | 브랜치 병합 |

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| React | UI 컴포넌트 기반 라이브러리 |
| Vite | 빠른 개발 서버 및 번들러 |
| TypeScript | 정적 타입으로 안정성 확보 |
| react-router-dom | SPA 라우팅 관리 |
| @tanstack/react-query | 서버 상태 관리 및 캐싱 |
| zustand | UI 전역 상태 관리 |
| react-hook-form | 폼 상태 관리 |
| zod | 입력값 검증 스키마 |
| axios | HTTP 통신 |
| tailwindcss | 유틸리티 기반 스타일링 |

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
| ESLint | 정적 분석 | 코드 규칙 유지 |
| Prettier | 코드 포맷팅 | 일관성 확보 |
| TypeScript | 타입 검사 | 런타임 오류 방지 |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| Vitest | 단위 테스트 | 로직 검증 |
| Playwright | E2E 테스트 | 사용자 시나리오 검증 |