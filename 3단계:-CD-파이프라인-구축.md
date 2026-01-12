
# 목차

1. [CD 핵심 원칙](#cd-핵심-원칙)
2. [CD 도구 선택](#cd툴-선택)
3. [승인과 브랜치 및 트리거 전략](#승인과-브랜치-및-트리거-전략)
4. [CD 실패 시 대응](#cd-실패-시-대응)
5. [환경별 배포 전략 (Staging vs Production)](#환경별-배포-전략-staging-vs-production)
6. [배포 전략](#배포-전략)
7. [배포 검증](#배포-검증)
8. [롤백 전략](#롤백-전략)
9. [시크릿 관리](#시크릿-관리)
10. [CD 스크립트](#CD-스크립트)


# CD 핵심 원칙

- **자동화 우선**: 수동 개입 최소화
- **빠른 롤백**: 5분 이내 복구 목표
- **단계적 검증**: dev → main 순차 배포
- **즉시 알림**: Discord로 배포 상태 실시간 공유
- **지속 개선**: 배포 실패 패턴 분석 및 프로세스 개선


# CD툴 선택

GitHub Actions와 Jenkins, Argo CD의 장단점을 비교했습니다. 작은 팀 규모, 빠른 배포, 한정된 시간과 자금을 고려했을 때 이후 k8s를 도입하게 된다면 GitHub Actions(CI) → Argo CD(CD) 구조로 하는게 좋다고 생각합니다. 하지만 그 전까지는 GitHub Actions만으로 CI/CD를 모두 진행하는게 효율적입니다. 

### GitHub Actions

- github와 통합되어 사용하기 편리하고 별도의 서버가 필요 없음.
- github marketplace의 다양한 Action 들을 사용할 수 있음.
   - marketplace: Tools from the community and partners to simplify tasks and automate processes.
- 스크립트를 실행하기 때문에 자유도가 높음.

### Jenkins

- 플러그인을 통해 UI, 권한, 스케줄링 같은 코어 동작 자체를 변경할 수 있음.
- 사내망과 같은 네트워크 제약 상황에서 사용하기 편함
- 조직이 커지고 다양한 커스텀 기능이 필요할 때 유리함.

### ArgoCD

- 원하는 최종 상태를 Git에 적어두면 Argo가 계속 모니터링 하면서 그 상태를 맞춰줌.
- 선언형 오케스트레이션 툴인 k8s에 최적화된 CD 도구


# 승인과 브랜치 및 트리거 전략

CD는 CI가 성공한 후 자동으로 실행되는 배포 프로세스입니다.

| 구분           | 대상 브랜치 | 트리거 조건           | 배포 환경              | 자동/수동 |
| ------------ | ------ | ---------------- | ------------------ | ----- |
| **개발 서버 배포** | `dev`  | PR Merge 완료 후 자동 | Staging (개발 서버)    | 자동 배포 |
| **운영 서버 배포** | `main` | PR Merge 완료 후 자동 | Production (운영 서버) | 자동 배포 |

## 승인 전략
운영환경과 같은 곳에는 승인권자를 별도로 두기도 합니다. 하지만 현재 다음과 같은 문제점을 갖고 있습니다.
- 우리 팀은 각 FE, BE 각 파트가 한 명씩이기 때문에 서로의 파트에 대해서는 전문성이 떨어진다.
- 대표인 jayoon도 클라우드 파트 전문가이다.
- PM, PL이 별도로 코드 리뷰를 해주는 환경이 아니다.
- 빠른 MVP 검증을 받아야 하는 상황이다.

때문에 고도화 된 자동 검증 환경을 구축하는 것이 목표입니다. v1은 단위 테스트와 E2E 테스트를 위주로 진행할 예정입니다. v3에는 통합 테스트 도입을 고려하고 있으며 풀스택 PL 미팅 이후에 결정 된다고 합니다.

## 테스트 커버리지
- v1: 60%
- v2: 80%
- v3: 100%

## 트리거 흐름

**개발 서버 배포**:
```
feature 브랜치 → dev 브랜치 PR 생성 → CI 통과 → Merge → CD 자동 실행 → 개발 서버 배포
```

**운영 서버 배포**:
```
dev 브랜치 → main 브랜치 PR 생성 → CI 통과 → Merge → CD 자동 실행 → 운영 서버 배포
```

## 트리거 전략의 핵심 원칙

- **CD 선행 조건**
	- 반드시 CI 통과 후에만 실행
	- 현재 우리 서비스는 FE, BE가 각각 한 명 씩이고, 처음 빠른 검증을 받아야 하는 MVP 개발입니다.
	- PR 올린 사람이 아닌 다른 한 명 이상이 승인하면 바로 Merge 후 CD를 진행합니다.
- **자동화**: Merge 즉시 자동 배포 (수동 개입 최소화)
- **단계적 배포**: dev → main 순서로 점진적 검증


# cd 실패 시 대응

## CD 실패 흐름도
```
Merge 완료 → CD 실행 → 실패 → Discord 알림 → 원인 분석 → 조치 → 재배포 또는 롤백
```

## 실패 유형별 대응

| 실패 유형 | 원인 예시 | 대응 방법 | 우선순위 |
|---|---|---|---|
| **배포 스크립트 실패** | 파일 권한 오류, 경로 오류 | 배포 로그 확인 → 스크립트 수정 → 재배포 | **높음** |
| **서버 연결 실패** | SSH 키 만료, 서버 다운 | 서버 상태 확인 → 연결 설정 수정 → 재배포 | **최고** |
| **환경 변수 누락** | DB 연결 정보, API 키 누락 | GitHub Secrets 확인 → 환경 변수 추가 → 재배포 | **높음** |
| **서비스 시작 실패** | 포트 충돌, 메모리 부족 | 서버 리소스 확인 → 기존 프로세스 종료 → 재배포 | **최고** |
| **헬스체크 실패** | 애플리케이션 크래시, DB 연결 실패 | 애플리케이션 로그 확인 → 원인 수정 → 롤백 또는 재배포 | **최고** |

## CD 실패 대응 프로세스

**단계별 대응**:

1. **Discord 알림 확인**
   - CD 실패 알림 수신
   - 실패한 배포 환경 확인 (dev/main)

2. **로그 분석**
   - GitHub Actions 로그 확인
   - 서버 로그 확인

3. **즉시 조치 판단**
   - **경미한 오류** (설정 오류 등): 수정 후 재배포
   - **심각한 오류** (서비스 중단): 즉시 롤백

4. **원인 수정**
   - 배포 스크립트 수정
   - 환경 변수 추가/수정
   - 서버 리소스 확보

5. **재배포 또는 롤백**
   - 수정 후 재배포 시도
   - 실패 지속 시 이전 버전으로 롤백

## Discord 알림 설정

**CD 실패 알림 내용**:
- 배포 환경 (dev/main)
- PR 제목 및 링크
- 실패한 단계 (빌드/배포/헬스체크)
- 배포 로그 링크
- 담당자 멘션

**Discord 채널**:
- `#deployments` → 배포 성공/실패 알림


# 환경별 배포 전략 staging vs production

## 환경별 특징

| 구분           | Staging (dev)  | Production (main)                 |
| ------------ | -------------- | --------------------------------- |
| **CI 진행 사항** | 정적 분석 + 단위 테스트 | 정적 분석 + 단위 테스트 + 통합 테스트 + E2E 테스트 |
| **배포 빈도**    | 높음 (수시)        | 낮음                                |
| **데이터**      | 테스트 데이터        | 실제 프로덕션 데이터                       |
| **롤백 정책**    | 필요시 롤백         | 반드시 롤백 가능하도록 준비                   |
| **모니터링**     | 기본 모니터링        | 실시간 모니터링 + 알림                     |
| **장애 허용**    | 허용 (내부 테스트용)   | 불허 (사용자 영향)                       |

## 배포 워크플로우

**개발 단계**:
```
feature 브랜치 → dev 브랜치 Merge → Staging 배포 → QA 테스트
```

**운영 단계**:
```
dev 브랜치 → main 브랜치 Merge → Production 배포 → 실사용자 접근
```


# 배포 전략
## 배포 방식
배포방식을 서비스 가용성을 기준으로 분류하면 중단 배포와 무중단 배포로 나눌 수 있습니다.

1. 중단 배포   
    기존 서비스를 종료하고, 새 버전을 배포한 후 서비스를 실행하는 방식입니다.  

    **장점**   
    - 배포를 위해 추가적으로 서버나 인스턴스가 필요하지 않음
    - 기존 버전 종료 후 새 버전이 실행되어 배포 시점이 명확함  

    **단점**  
    - 다운타임이 발생해 사용자 경험에 부정적 영향을 줌
    - 배포 실패 시 롤백 과정에서도 다운타임 발생

    **적합한 상황**
    - 다운타임이 짧은 경우
    - 리소스가 제한적인 경우
    - 트래픽이 예측 가능한 경우
2. 무중단 배포
    서비스 중단 없이 새로운 버전으로 전환하는 배포 방식입니다.

    **장점**
    - 배포 과정에서 서비스 중단이 발생하지 않아 사용자의 경험이 향상됨
    - 배포시간이 자유로움

    **단점**
    - 추가적 리소스 필요할 수 있음
    - 기존 버전과 새 버전의 호환성 관리 필요(DB 스키마, API 등)

    **적합한 상황**
    - 서비스 가용성이 중요한 경우
    - 충분한 리소스를 확보할 수 있는 경우

### 단일 인스턴스에서 가능한 배포 전략
현재의 리소스(단일 인스턴스)를 유지하는 배포 전략에는 빅뱅 배포, 포트 스위칭 배포, 심볼릭 링크 배포 방식이 있습니다.

1. **빅뱅 배포** - 중단 배포  
    전체 서비스를 종료한 후 새 버전으로 교체하는 방식  
2. **단일 인스턴스 Blue-Green 배포** - 무중단 배포  
    하나의 인스턴스 내에서 서로 다른 포트로 기존 버전과 새버전을 실행하고, 리버스 프록시로 트래픽을 전환

    **동작 방식**
    1. 기존 버전이 포트 A에서 실행 중
    2. 새 버전을 포트 B에서 실행 + 헬스체크
    3. 리버스 프록시(H2O) 설정을 포트 B로 변경, Graceful Reload
    4. 기존 포트 A의 프로세스 종료 

    **장점**
    - 포트 전환만으로 빠른 롤백 가능

    **단점**
    - 하나의 서버에서 실행되므로 배포 순간의 리소스 사용량에 따른 대응 방식 필요
    - 단일 장애 지점 존재

    **주의 사항**
    - 파일 업로드, SSE 등의 작업으로 기존 연결이 종료되지 않으면 이전 버전 프로세스가 같이 실행되는 문제가 발생할 수 있음
    - 서버 리소스가 충분해야 함
    - 빠른 롤백을 위해서 파일 관리 전략 필요

### 인스턴스 추가 시 가능한 배포 전략
인스턴스를 추가하면 추가적인 무중단 배포 전략을 사용할 수 있습니다.
1. Blue-Green 배포
2. Rolling 배포
3. Canary 배포

<details>
<summary>자세히</summary>

1. **Blue-Green 배포**   
    현재 운영 중인 블루 인스턴스와 새 버전으로 배포한 그린 인스턴스를 준비하고 리버스 프록시로 트래픽을 전환

    **동작 방식**
    1. 블루 인스턴스에서 기존 버전 실행 중
    2. 그린 인스턴스에서 새 버전 배포 + 헬스체크
    3. 리버스 프록시(H2O) 설정으로 트래픽 변경
    4. 문제 없으면 블루 인스턴스 종료

    **장점**
    - 빠른 롤백(트래픽 변경)

    **단점**
    - 배포만을 위해 인스턴스 낭비
    - DB 동기화 필요
2. **Rolling 배포**  
    운영 중인 여러 인스턴스를 순차적으로 새 버전으로 교체하는 방식

    **동작 방식**
    1. 전체 인스턴스 중 일부를 로드밸런서에서 제외
    2. 제외된 인스턴스에 새 버전 배포 + 헬스체크
    3. 로드밸런서에 다시 추가
    4. 나머지 인스턴스에 대해 반복 작업

    **장점**
    - 추가 인스턴스 불필요해 리소스 효율적

    **단점**
    - 배포 완료까지 시간이 김
    - 기존 버전과 새 버전 사이의 호환성 필요
    - 느린 롤백
3. **Canary 배포**  
    소수의 인스턴스 또는 트래픽에만 먼저 배포하고, 문제가 없으면 점진적으로 확대하는 방식

    **동작 방식**
    1. 인스턴스 일부만 새 버전으로 배포
    2. 트래픽의 일부만 새 버전으로 라우팅
    3. 모니터링 후 나머지 인스턴스에도 반복 작업

    **장점**
    - 실제 프로덕션 환경에서 검증
    - 작은 위험 범위

    **단점**
    - 가중치 라우팅 설정 필요
    - 기존 버전과 새 버전 사이의 호환성 필요
    - 배포 완료까지 시간이 김

    사용자의 요청을 복사해 새 버전으로 라우팅하고, 실제 응답은 보내지 않는 **그림자 배포** 방식도 가능
</details>

## 우리 서비스 배포 전략
### 개발 서버 전략  
개발자만 사용해 다운타임을 허용하고 빠른 배포로 결과 확인이 중요합니다.
#### 고려한 전략
- **빅뱅 배포**
    - 배포에 의해 리소스 사용량이 급증하지 않습니다.
        - 배포를 위해 더 큰 인스턴스를 선택할 필요 없음
    - 운영 서버와 다른 환경으로 개발 서버에서 인프라 문제를 예측하기 힘듭니다.
    - 다운 타임이 존재합니다.
- **단일 인스턴스 Blue-Green 배포**
    - 배포에 의해 리소스 사용량이 급증할 수 있습니다.
        - 개발 서버이기 때문에 실제 트래픽 환경이 아니라 예상치 못한 트래픽 상황이 발생하지 않아 현재 리소스로 운영이 가능합니다.
    - 운영 서버와 같은 구조를 갖게되어 인프라 문제를 예측할 수 있습니다.
    - 무중단 배포가 가능합니다.
#### 선택한 배포 전략
- 백엔드: 단일 인스턴스 Blue-Green 배포
- 프론트엔드: 단일 인스턴스 Blue-Green 배포

### 운영 서버 전략  
SNS 서비스에 긴 다운타임이나 서버 점검 시간은 적합하지 않습니다.  
배포 과정에서 헬스 체크로 **안정성 확인** 필요하고 실패 시 **빠른 롤백**으로 문제 대응이 필요합니다.  
Next.js는 SSR로 동작하기 때문에 **항상 프로세스 띄워야** 합니다.
#### 고려한 전략  
- 포트 스위칭 배포
    - 서버 리소스가 부족해질 상황에 대한 추가 대응이 필요
- 블루-그린 배포
    - 개발 서버와 운영 서버는 역할이 다르므로 블루-그린 배포 서버로 사용하는 것은 위험
    - 추가적인 리소스 필요
#### 선택한 배포 전략
- 백엔드: 포트 스위칭 배포
- 프론트엔드: 포트 스위칭 배포

### 주의할 점
- 리소스 관리
    - [1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84) 문서에서 3개월동안 V1 기준으로 운영에 필요한 메모리를 2GB로 책정했습니다.
    - 포트 스위칭 배포 시 기존/새 버전이 동시에 실행되어 메모리 사용량이 증가합니다.
        - 동시 배포: 최대 3.4GB
            - 백엔드 v1.0 + v2.0: 1,400MB
            - 프론트엔드 v1.0 + v2.0: 800MB
        - 순차 배포(종료 대기 없이): 최대 3.4GB
            - Graceful Reload 과정 중 다음 배포가 시작될 수 있음
        - **순차 배포 + 종료 대기**: 최대 3.0GB
            - 백엔드 배포 중 피크: 3.0GB
    - 백엔드-프론트엔드 순서로 배포를 하는 경우 최대 3GB의 메모리를 사용해 27%의 여유가 생기지만 트래픽이 몰리는 최악의 경우를 생각해 모니터링이 필요합니다.
        - 각 단계마다 이전 버전 프로세스 완전 종료 확인 후 다음 단계 진행
        - 타임 아웃 설정 필요
        - 운영 서버에서 일정량 이상의 리소스를 사용하고 있는 경우 배포 실패 처리 필요
- Long-running 연결 처리
    - Graceful Reload 과정에서 이전 요청이 끝나지 않으면 프로세스가  종료되지 않습니다.
    - 우리 서비스에는 파일 업로드와 SSE 등 긴 연결이 필요한 기능들이 존재합니다.
    - shutdown timeout 설정으로 이전 버전의 프로세스가 오래 유지되어 리소스 낭비를 막을 수 있습니다.
 - 모니터링 및 롤백 준비

## 향후 배포 전략
서비스 성장으로 서버 분리 및 다중 인스턴스로 아케텍처를 변경하는 경우, 추가 인스턴스를 이용한 무중단 배포가 가능합니다. 이 경우 추가 리소스 없이 배포가 가능하고, 실제 트래픽 환경에서 검증이 가능한 Canary 배포 방식을 적용할 수 있습니다.

# 배포 검증

CD의 핵심은 배포입니다. 따라서 배포의 검증은 CD에서 가장 중요한 부분이라고 생각합니다. 따라서 검증에 여러 단계를 두어 마지막까지 성공시 최종적으로 배포하게끔 설계하였습니다. 

1. 기동/프로세스 레벨
    
    프로세스가 제대로 올라갔는지 확인하는 레벨입니다. systemd로 올린 프로세스의 확인을 위해 systemctl 명령어로 서버를 검증합니다. 
    
    ```yaml
      # 1) 기동/프로세스 레벨: systemd 프로세스 확인
     - name: "1) Process level (systemd)"
            shell: bash
            run: |
              set -euo pipefail
              ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
                set -euo pipefail
                sudo systemctl is-active --quiet spring
                sudo systemctl is-active --quiet nextjs
                sudo systemctl is-active --quiet mysql
    ```
    
2. 라우팅/헬스체크
    
    올라간 서버에 실제로 라우팅이 되는지, 헬스체크가 되는지 확인하는 레벨입니다. h2o를 거쳐 외부에서도 정상적으로 호출되는지 검증합니다. 
    
    ```yaml
    # 2) 라우팅/헬스체크: h2o 거쳐 외부에서 정상 호출되는지 검증
          - name: "2) Routing & healthcheck (via h2o)"
            shell: bash
            env:
              BASE_URL: https://${{ secrets.DOMAIN }}
            run: |
              set -euo pipefail
    
              # Next.js 라우팅 확인
              curl -fsS -I "$BASE_URL/" > /dev/null
    
              # Spring 헬스체크
              curl -fsS "$BASE_URL/actuator/health" | grep -q '"status":"UP"' || \
    ```
    
3. 스모크 테스트
    
    DB읽기, DB 쓰기 작업을 포함한 몇몇 API를 테스트하여 서버의 동작을 검증합니다. 
    
    ```yaml
     # 3) 스모크 테스트: DB read/write 포함한 핵심 API 몇 개 호출
          - name: "3) Smoke test (DB read/write)"
            shell: bash
            env:
              BASE_URL: https://${{ secrets.DOMAIN }}
              set -euo pipefail
    
              # Read: 목록 조회
              curl -fsS "$BASE_URL/api/feeds?size=1" > /dev/null
    ```

# 롤백 전략

---

## 롤백 전략 개요

배포 후 문제 발생 시 신속하게 이전 안정 버전으로 되돌리는 전략입니다. MVP 단계에서는 **간단하면서도 확실한 자동 롤백**과 **빠른 수동 롤백**을 병행합니다.

### 롤백 시나리오 구분

| 시나리오 | 감지 시점 | 대응 방식 | 목표 시간 |
|---|---|---|---|
| **배포 직후 실패** | 배포 후 0-5분 | 자동 롤백 | 1분 이내 |
| **운영 중 장애** | 배포 후 5분+ | 수동 롤백 | 5분 이내 |

---

## 자동 롤백 (배포 직후 검증)

배포 직후 자동으로 검증을 수행하고, 실패 시 즉시 이전 버전으로 롤백합니다.

### 검증 단계 (3단계)

```
배포 완료 → 1단계: 프로세스 확인 → 2단계: 헬스체크 → 3단계: 스모크 테스트
   ↓ 실패           ↓ 실패                ↓ 실패              ↓ 실패
자동 롤백 ←────────────────────────────────────────────────
```

#### 1단계: 프로세스 레벨 검증 (10초)

<details>
<summary>코드 보기</summary>

```yaml
# systemd 프로세스 상태 확인
- name: Process Check
  run: |
    ssh user@server << 'SSH'
      sudo systemctl is-active --quiet spring || exit 1
      sudo systemctl is-active --quiet nextjs || exit 1
      sudo systemctl is-active --quiet mysql || exit 1
    SSH
```

</details>

**실패 시**: 프로세스가 시작되지 않음 → 즉시 롤백

#### 2단계: 헬스체크 (30초)

<details>
<summary>코드 보기</summary>

```yaml
# 외부에서 서버 접근 가능 여부 확인
- name: Health Check
  run: |
    max_attempts=10
    attempt=0
    
    while [ $attempt -lt $max_attempts ]; do
      # Spring 헬스체크
      if curl -f https://${{ secrets.DOMAIN }}/actuator/health; then
        echo "Health check passed"
        exit 0
      fi
      attempt=$((attempt + 1))
      sleep 3
    done
    
    echo "Health check failed after 30 seconds"
    exit 1
```

</details>

**실패 시**: 
- 서버 응답 없음
- HTTP 5xx 에러
- DB 연결 실패
→ 즉시 롤백

#### 3단계: 스모크 테스트 (1분)

<details>
<summary>코드 보기</summary>

```yaml
# 핵심 API 동작 확인
- name: Smoke Test
  run: |
    BASE_URL=https://${{ secrets.DOMAIN }}
    
    # 1) 메인 페이지 접근
    curl -fsS -I "$BASE_URL/" > /dev/null || exit 1
    
    # 2) 피드 목록 조회 (DB Read)
    response=$(curl -fsS "$BASE_URL/api/feeds?size=1")
    echo "$response" | jq -e '.data' > /dev/null || exit 1
    
    # 3) 로그인 API 확인
    curl -fsS -I "$BASE_URL/api/auth/login" > /dev/null || exit 1
    
    echo "Smoke tests passed"
```

</details>

**실패 시**: 
- 핵심 API 응답 없음
- DB 읽기/쓰기 실패
→ 즉시 롤백

### 자동 롤백 실행

<details>
<summary>코드 보기</summary>

```yaml
# 롤백 Job (검증 실패 시 자동 실행)
rollback:
  needs: [deploy]
  if: failure()
  runs-on: ubuntu-latest
  
  steps:
    - name: Rollback to Previous Version
      run: |
        ssh user@${{ secrets.EC2_HOST }} << 'SSH'
          # 이전 버전으로 복구
          cd /home/ec2-user/spring
          cp backup/previous.jar current.jar
          sudo systemctl restart spring
          
          cd /home/ec2-user/nextjs
          tar -xzf backup/previous.tgz
          sudo systemctl restart nextjs
        SSH
    
    - name: Verify Rollback
      run: |
        sleep 10
        curl -f https://${{ secrets.DOMAIN }}/actuator/health
    
    - name: Notify Rollback
      env:
        DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
      run: |
        payload=$(jq -n \
          --arg content "🔄 **자동 롤백 완료**
        배포 환경: ${{ github.ref == 'refs/heads/main' && 'Production' || 'Staging' }}
        PR: #${{ github.event.pull_request.number }}
        사유: 배포 후 검증 실패
        Run: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" \
          '{content: $content}')
        
        curl -H "Content-Type: application/json" \
          -d "$payload" \
          "$DISCORD_WEBHOOK_URL"
```

</details>

### 자동 롤백 트리거 조건

| 검증 단계 | 실패 조건 | 롤백 여부 |
|---|---|---|
| **프로세스 확인** | systemd 프로세스 inactive | ✅ 자동 롤백 |
| **헬스체크** | 30초 내 응답 없음 | ✅ 자동 롤백 |
| **헬스체크** | HTTP 5xx 에러 | ✅ 자동 롤백 |
| **헬스체크** | DB 연결 실패 | ✅ 자동 롤백 |
| **스모크 테스트** | 핵심 API 실패 | ✅ 자동 롤백 |
| **스모크 테스트** | DB 읽기/쓰기 실패 | ✅ 자동 롤백 |

---

## 수동 롤백 (운영 중 장애)

배포 후 시간이 지나 발생하는 문제는 수동으로 판단하고 롤백합니다.

### 수동 롤백이 필요한 상황

| 상황 | 예시 | 롤백 결정 |
|---|---|---|
| **주요 기능 장애** | 로그인 불가, 이미지 업로드 실패 | 즉시 롤백 |
| **성능 급격 저하** | 응답 시간 1초 → 10초 | 즉시 롤백 |
| **데이터 무결성 문제** | 잘못된 데이터 저장 | 즉시 롤백 + DB 복구 |
| **경미한 버그** | UI 깨짐, 오타 | 핫픽스 또는 다음 배포 |

### 수동 롤백 방법

#### 방법 1: Git Revert + 자동 재배포 (권장)

<details>
<summary>명령어 보기</summary>

```bash
# 1. 문제가 있는 커밋 revert
git revert HEAD --no-edit
git push origin main  # 또는 dev

# 2. GitHub Actions가 자동으로 이전 버전 재배포
# 3. Discord에서 배포 완료 알림 확인
```

</details>

**장점**: Git 히스토리 보존, 자동화된 재배포, 안전함  
**단점**: CI/CD 파이프라인 시간 소요 (약 5-10분)

#### 방법 2: 서버 직접 롤백 (긴급)

<details>
<summary>명령어 보기</summary>

```bash
# 1. 서버 접속
ssh ec2-user@ktb-rian.com

# 2. Spring 롤백
cd /home/ec2-user/spring
sudo systemctl stop spring
cp backup/previous.jar current.jar
sudo systemctl start spring
sudo systemctl status spring

# 3. Next.js 롤백
cd /home/ec2-user/nextjs
sudo systemctl stop nextjs
tar -xzf backup/previous.tgz
sudo systemctl start nextjs
sudo systemctl status nextjs

# 4. 헬스체크 확인
curl https://ktb-rian.com/actuator/health
curl -I https://ktb-rian.com/
```

</details>

**장점**: 매우 빠름 (1-2분)  
**단점**: Git 히스토리와 불일치, 수동 작업 필요

### 수동 롤백 프로세스

```
1. 장애 감지
   - 모니터링 알림 또는 사용자 제보
   - Discord #deployments 채널 확인
   ↓
2. 영향 범위 평가
   - 주요 기능 동작 여부 (로그인, 피드 조회, 게시)
   - 사용자 수 및 영향도 파악
   ↓
3. 롤백 결정 (Discord에서 신속 협의)
   - 심각한 장애: 즉시 롤백 (방법 2)
   - 경미한 버그: 핫픽스 또는 다음 배포
   ↓
4. 롤백 실행
   - 긴급: 서버 직접 롤백 (1-2분)
   - 일반: Git revert + 재배포 (5-10분)
   ↓
5. 검증
   - 헬스체크 통과 확인
   - 주요 기능 동작 확인
   - 사용자 접근 가능 확인
   ↓
6. 사후 처리
   - 원인 분석 및 문서화
   - 재발 방지책 수립
   - 다음 스크럼에서 회고
```

### 롤백 후 Discord 알림

```
🔄 **수동 롤백 완료**

**배포 환경**: Production
**롤백 방법**: Git revert (또는 서버 직접 롤백)
**롤백 사유**: 로그인 API 500 에러
**롤백 시간**: 3분
**현재 상태**: ✅ 정상 동작 중

**담당자**: @jayoon
**원인 분석**: 진행 중
```

---

## 롤백 예방 전략

### 배포 전 체크리스트

<details>
<summary>체크리스트 보기</summary>

```markdown
## Staging 배포 전
- [ ] 로컬에서 충분히 테스트했는가?
- [ ] 환경 변수 변경사항이 있는가?
- [ ] DB 마이그레이션이 포함되어 있는가?

## Production 배포 전
- [ ] Staging 환경에서 충분히 테스트했는가?
- [ ] 주요 기능이 모두 정상 동작하는가?
- [ ] DB 마이그레이션 롤백 스크립트를 준비했는가?
- [ ] 이전 버전 백업이 존재하는가?
- [ ] 팀원에게 배포 사실을 공유했는가?
```

</details>

### 백업 전략

<details>
<summary>코드 보기</summary>

```bash
# 배포 전 자동 백업 (CD 파이프라인에 포함)
- name: Backup Current Version
  run: |
    ssh user@server << 'SSH'
      # Spring 백업
      cd /home/ec2-user/spring
      mkdir -p backup
      cp current.jar backup/previous.jar
      
      # Next.js 백업
      cd /home/ec2-user/nextjs
      tar -czf backup/previous.tgz \
        --exclude=node_modules \
        --exclude=.next/cache \
        .
      
      # 백업 보관 (최근 5개만)
      ls -t backup/*.jar | tail -n +6 | xargs rm -f
      ls -t backup/*.tgz | tail -n +6 | xargs rm -f
    SSH
```

</details>

### 단계적 배포 전략

```
feature 브랜치
    ↓
dev 브랜치 (Staging 배포)
    ↓
충분한 테스트
    ↓
main 브랜치 (Production 배포)
```

**핵심**: Staging에서 충분히 검증 후 Production 배포

---

## 롤백 성공 기준

### 자동 롤백 성공
- ✅ 헬스체크 통과
- ✅ 스모크 테스트 통과
- ✅ Discord 알림 정상 발송

### 수동 롤백 성공
- ✅ 5분 이내 복구 완료
- ✅ 주요 기능 정상 동작
- ✅ 사용자 접근 가능
- ✅ 팀원 공유 완료

# 시크릿 관리

저희는 DB Password나 Ouath Secret ID 같이 유출되면 안되는 값을 어느 컴퓨터에도 남기고 싶지 않았습니다. 따라서 상황별로 secret 값이 저장되는 위치를 분석하고 가장 안전한 방식으로 설계했습니다.

1. Github Actions의 Secrets and variables 사용 + ec2 디스크에 저장
    
    이 경우 GitHub Actions의 Runner 컴퓨터의 메모리, 디스크에 시크릿 값이 저장되고 마찬가지로 ec2의 메모리, 디스크에도 시크릿 값이 저장됩니다. 따라서 가장 간편한 방식이긴 하지만 시크릿 값의 유출 위험이 가장 높습니다. 
    

1. AWS Secret Manager 사용 + ec2 /run 디렉토리 사용(tmpfs)
    
    AWS의 Secret Manager를 사용하면 CICD과정에 시크릿값이 포함되지 않기 때문에 과정 중 시크릿의 유출 가능성은 없습니다. 하지만 ec2의 /run 디렉토리에는 시크릿 값이 저장됩니다. /run 디렉토리는 tmpfs라는 파일 시스템으로 마운트되기 때문에 RAM을 저장공간처럼 사용하게 됩니다. 따라서 재부팅 시에는 시크릿 값이 사라지는 장점이 있습니다. 하지만 여전히 서버 운영시에는 디스크에 시크릿 값이 저장되므로 유출의 위험이 있습니다. 
    

1. AWS Secret Manager 사용 + ec2 런타임에 시크릿 값 주입
    
    마지막 방법은 CICD의 서버에도 그리고 ec2 서버에도 시크릿 값이 저장되지 않습니다. AWS Secret Manager를 사용하고 ec2에서는 런타임에 환경변수로 시크릿값을 주입하기 때문에 시크릿 값이 메모리에만 올라가고 디스크에는 저장되지 않습니다. 따라서 저희는 가장 안전한 해당 방식으로 설계를 하였습니다.

# CD 스크립트
## Next.js
### 개발 서버
- 배포 실패 시 실패 시점에서 원인을 찾을 수 도록 자동롤백을 하지 않도록 했습니다.
- 개발 서버 배포에서는 스모크 테스트를 제외했습니다.
- 개발 서버는 성공 시 디스코드 알림을 제외했습니다.
- 개발 서버는 운영서버와 달리 트래픽이 몰리는 경우가 거의 없기 때문에 메모리 체크 과정을 제외했습니다.
<details>
<summary>스크립트</summary>

```YAML
name: CD (dev) - Next.js

on:
  push:
    branches: ["dev"]
    
concurrency:
  group: cd-dev-nextjs-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  deploy:
    name: CD - Deploy to Dev Server
    runs-on: ubuntu-latest
    timeout-minutes: 30
    
    steps:
      # SSH 키 설정
      - name: Setup SSH key
        id: setup_ssh
        shell: bash
        run: |
          mkdir -p ~/.ssh
          printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -H ${{ secrets.EC2_HOST }} >> ~/.ssh/known_hosts
      
      # 빌드 아티팩트 다운로드 (CI에서 빌드된 파일)
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: nextjs-build
          path: ./
      
      # 빌드 아티팩트를 EC2에 업로드
      - name: Upload build artifact to EC2
        shell: bash
        run: |
          echo "빌드 아티팩트를 EC2에 업로드 중..."
          scp -i ~/.ssh/id_rsa nextjs.tgz \
            ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/home/ec2-user/
          echo "✅ 업로드 완료"
      
      # 배포 준비(Port Switching)
      - name: Deploy (Port Switching)
        id: depl
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            echo "=== Next.js 배포 시작 ==="
            
            # 1) 현재 실행 중인 서비스 확인
            if systemctl is-active --quiet nextjs-3000; then
              CURRENT_PORT=3000
              CURRENT_SERVICE=nextjs-3000
              NEW_PORT=3001
              NEW_SERVICE=nextjs-3001
            elif systemctl is-active --quiet nextjs-3001; then
              CURRENT_PORT=3001
              CURRENT_SERVICE=nextjs-3001
              NEW_PORT=3000
              NEW_SERVICE=nextjs-3000
            else
              # 처음 배포하는 경우
              CURRENT_PORT=""
              CURRENT_SERVICE=""
              NEW_PORT=3000
              NEW_SERVICE=nextjs-3000
            fi
            
            echo "Old: ${CURRENT_PORT:-none} / New: $NEW_PORT"
            
            # 2) 배포 디렉토리 준비 및 압축 해제
            cd /home/ec2-user
            mkdir -p nextjs
            tar -xzf nextjs.tgz -C nextjs/
            
            # 3) 의존성 설치
            cd nextjs
            export NODE_ENV=production
            export PORT=$NEW_PORT
            npm ci --production
            
            # 4) 새 서비스 시작
            echo "새 버전 시작 (포트 $NEW_PORT)..."
            sudo systemctl start $NEW_SERVICE
            
            echo "서비스 시작 대기 (10초)..."
            sleep 10
            
            echo "✅ 배포 준비 완료"
          SSH
          
      # 1) 기동/프로세스 레벨: systemd 프로세스 확인
      - name: "Verify: 1) Process level (systemd)"
        id: verify_process
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 서비스 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                # 둘 다 실행 중이면 3001이 새 버전
                NEW_SERVICE=nextjs-3001
              else
                # 3000만 실행 중
                NEW_SERVICE=nextjs-3000
              fi
            else
              # 3001만 실행 중
              NEW_SERVICE=nextjs-3001
            fi
            
            if ! systemctl is-active --quiet $NEW_SERVICE; then
              echo "❌ 서비스 $NEW_SERVICE가 실행 중이지 않음"
              exit 1
            fi
            
            echo "✅ 프로세스 검증 통과: $NEW_SERVICE"
          SSH
      
      # 2) 라우팅/헬스체크: h2o 거쳐 외부에서 정상 호출되는지 검증
      - name: "Verify: 2) Routing & healthcheck"
        id: verify_health
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 포트 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                NEW_PORT=3001
              else
                NEW_PORT=3000
              fi
            else
              NEW_PORT=3001
            fi
            
            echo "새 포트 헬스체크: $NEW_PORT"
            
            # 헬스체크 (최대 30초)
            for i in {1..10}; do
              if curl -fsS "http://localhost:${NEW_PORT}/" > /dev/null 2>&1; then
                echo "✅ 헬스체크 통과"
                exit 0
              fi
              echo "시도 $i/10..."
              sleep 3
            done
            
            echo "❌ 헬스체크 실패 (30초 초과)"
            exit 1
          SSH
          
      # H2O 포트 전환 및 기존 버전 종료
      - name: Switch H2O and terminate old version
        id: switch_port
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 1) 새 포트 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                CURRENT_PORT=3000
                CURRENT_SERVICE=nextjs-3000
                NEW_PORT=3001
                NEW_SERVICE=nextjs-3001
              else
                # 3000만 실행 중 (처음 배포)
                CURRENT_PORT=""
                CURRENT_SERVICE=""
                NEW_PORT=3000
                NEW_SERVICE=nextjs-3000
              fi
            else
              CURRENT_PORT=3001
              CURRENT_SERVICE=nextjs-3001
              NEW_PORT=3000
              NEW_SERVICE=nextjs-3000
            fi
            
            echo "포트 전환: ${CURRENT_PORT:-none} → $NEW_PORT"
            
            # 2) H2O 설정 변경
            if [ -n "$CURRENT_PORT" ]; then
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:${CURRENT_PORT}\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            else
              # 처음 배포 시 초기 설정
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:[0-9]\+\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            fi
            
            # 3) H2O graceful reload
            sudo systemctl reload h2o
            echo "H2O 설정 변경 완료"
            
            # 4) 트래픽 전환 대기
            sleep 5
            
            # 5) 기존 버전 graceful shutdown
            if [ -n "$CURRENT_SERVICE" ]; then
              echo "기존 버전 종료 중: $CURRENT_SERVICE"
              sudo systemctl stop $CURRENT_SERVICE
              
              # 종료 대기 (최대 60초)
              for i in {1..60}; do
                if ! systemctl is-active --quiet $CURRENT_SERVICE; then
                  echo "✅ 기존 버전 정상 종료 ($i초)"
                  break
                fi
                
                if [ $i -eq 60 ]; then
                  echo "⚠️ 60초 초과, 강제 종료"
                  sudo systemctl kill -s SIGKILL $CURRENT_SERVICE
                fi
                
                sleep 1
              done
            fi
            
            echo "✅ 포트 전환 완료"
          SSH
      
      # 실패 알림 (개발서버는 실패 시만 알림)
      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        shell: bash
        run: |
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          COMMIT_URL="${{ github.server_url }}/${{ github.repository }}/commit/${{ github.sha }}"
          
          # 실패 단계 확인
          FAILURE_STEP="알 수 없음"
          if [ "${{ steps.deploy.outcome }}" = "failure" ]; then
            FAILURE_STEP="배포 준비"
          elif [ "${{ steps.verify_process.outcome }}" = "failure" ]; then
            FAILURE_STEP="프로세스 검증"
          elif [ "${{ steps.verify_health.outcome }}" = "failure" ]; then
            FAILURE_STEP="헬스체크"
          elif [ "${{ steps.switch_port.outcome }}" = "failure" ]; then
            FAILURE_STEP="포트 전환"
          fi
          
          payload=$(jq -n \
            --arg content "❌ **개발 서버 배포 실패**
          **서비스**: Next.js
          **환경**: Development (Staging)
          **브랜치**: \`${{ github.ref_name }}\`
          **커밋**: ${COMMIT_URL}
          **실패 단계**: ${FAILURE_STEP}
          **배포자**: @${{ github.actor }}
          **시간**: $(date '+%Y-%m-%d %H:%M:%S')
          
          **조치 방법**:
          1. 로그 확인: ${RUN_URL}
          2. 코드 수정 후 다시 Push
          3. 급한 경우 수동으로 서버 확인 필요
          
          **참고**: 개발서버는 자동 롤백하지 않습니다." \
            '{content: $content}')
          
          curl -sS -H "Content-Type: application/json" \
            -d "$payload" \
            "$DISCORD_WEBHOOK_URL"
          
          
```
</details>

### 운영 서버
- 순차 배포 + 종료 대기의 배포 전략으로 배포하는 경우 추가적으로 1GB의 메모리가 필요합니다.
    - 메모리 사용량이 3GB가 넘어가는 경우에는 배포 실패되도록 설정했습니다(약 70%)
    - 종료 대기 시간을 추가했습니다.
- Next.js 포트는 3000, 3001번을 사용했습니다.
    - systemd의 상태를 확인해 현재 포트가 3000이면 30001로, 3001이면 3000으로, 처음 배포하는 경우 3000으로 시작하도록 설정했습니다.

<details>
<summary>스크립트</summary>

```YAML
name: CD (prod) - Next.js

on:
  push:
    branches: ["main"]
    
concurrency:
  group: cd-main-nextjs-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  deploy:
    name: CD - Deploy to Prod Server
    runs-on: ubuntu-latest
    timeout-minutes: 30
    
    steps:
      # SSH 키 설정
      - name: Setup SSH key
        shell: bash
        run: |
          mkdir -p ~/.ssh
          printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -H ${{ secrets.EC2_HOST }} >> ~/.ssh/known_hosts
      
      # 메모리 체크 (70% 이상이면 배포 중단)
      - name: Check memory usage
        shell: bash
        run: |
          MEMORY_USAGE=$(ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" \
            "free | awk 'NR==2 {printf \"%.0f\", \$3/\$2 * 100}'")
          
          echo "Current memory usage: ${MEMORY_USAGE}%"
          
          if [ "$MEMORY_USAGE" -ge 70 ]; then
            echo "❌ 메모리 사용량 ${MEMORY_USAGE}% >= 70%, 배포를 중단합니다"
            exit 1
          fi
          
      # 빌드 아티팩트 다운로드 (CI에서 빌드된 파일)
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: nextjs-build
          path: ./
      
      # 빌드 아티팩트를 EC2에 업로드
      - name: Upload build artifact to EC2
        shell: bash
        run: |
          echo "빌드 아티팩트를 EC2에 업로드 중..."
          scp -i ~/.ssh/id_rsa nextjs.tgz \
            ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/home/ec2-user/
          echo "✅ 업로드 완료"
          
      # 배포 준비(Port Switching)
      - name: Deploy (Port Switching)
        id: depl
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            echo "=== Next.js 배포 시작 ==="
            
            # 1) 현재 실행 중인 서비스 확인
            if systemctl is-active --quiet nextjs-3000; then
              CURRENT_PORT=3000
              CURRENT_SERVICE=nextjs-3000
              NEW_PORT=3001
              NEW_SERVICE=nextjs-3001
            elif systemctl is-active --quiet nextjs-3001; then
              CURRENT_PORT=3001
              CURRENT_SERVICE=nextjs-3001
              NEW_PORT=3000
              NEW_SERVICE=nextjs-3000
            else
              # 처음 배포하는 경우
              CURRENT_PORT=""
              CURRENT_SERVICE=""
              NEW_PORT=3000
              NEW_SERVICE=nextjs-3000
            fi
            
            echo "Old: ${CURRENT_PORT:-none} / New: $NEW_PORT"
            
            # 2) 배포 디렉토리 준비 및 압축 해제
            cd /home/ec2-user
            mkdir -p nextjs
            tar -xzf nextjs.tgz -C nextjs/
            
            # 3) 의존성 설치
            cd nextjs
            export NODE_ENV=production
            export PORT=$NEW_PORT
            npm ci --production
            
            # 4) 새 서비스 시작
            echo "새 버전 시작 (포트 $NEW_PORT)..."
            sudo systemctl start $NEW_SERVICE
            
            echo "서비스 시작 대기 (10초)..."
            sleep 10
            
            echo "✅ 배포 준비 완료"
          SSH
      
      # 1) 기동/프로세스 레벨: systemd 프로세스 확인
      - name: "Verify: 1) Process level (systemd)"
        id: verify_process
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 서비스 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                # 둘 다 실행 중이면 3001이 새 버전
                NEW_SERVICE=nextjs-3001
              else
                # 3000만 실행 중
                NEW_SERVICE=nextjs-3000
              fi
            else
              # 3001만 실행 중
              NEW_SERVICE=nextjs-3001
            fi
            
            if ! systemctl is-active --quiet $NEW_SERVICE; then
              echo "❌ 서비스 $NEW_SERVICE가 실행 중이지 않음"
              exit 1
            fi
            
            echo "✅ 프로세스 검증 통과: $NEW_SERVICE"
          SSH
      
      # 2) 라우팅/헬스체크: h2o 거쳐 외부에서 정상 호출되는지 검증
      - name: "Verify: 2) Routing & healthcheck"
        id: verify_health
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 포트 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                NEW_PORT=3001
              else
                NEW_PORT=3000
              fi
            else
              NEW_PORT=3001
            fi
            
            echo "새 포트 헬스체크: $NEW_PORT"
            
            # 헬스체크 (최대 30초)
            for i in {1..10}; do
              if curl -fsS "http://localhost:${NEW_PORT}/" > /dev/null 2>&1; then
                echo "✅ 헬스체크 통과"
                exit 0
              fi
              echo "시도 $i/10..."
              sleep 3
            done
            
            echo "❌ 헬스체크 실패 (30초 초과)"
            exit 1
          SSH
      
      # 3단계: 스모크 테스트
      - name: "Verify: 3) Smoke test"
        id: verify_smoke
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 포트 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                NEW_PORT=3001
              else
                NEW_PORT=3000
              fi
            else
              NEW_PORT=3001
            fi
            
            echo "스모크 테스트 (포트 $NEW_PORT)..."
            
            # 피드 목록 조회
            curl -fsS "http://localhost:${NEW_PORT}/api/feeds?size=1" > /dev/null
            
            echo "✅ 스모크 테스트 통과"
          SSH
      
      # H2O 포트 전환 및 기존 버전 종료
      - name: Switch H2O and terminate old version
        id: switch_port
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 1) 새 포트 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                CURRENT_PORT=3000
                CURRENT_SERVICE=nextjs-3000
                NEW_PORT=3001
                NEW_SERVICE=nextjs-3001
              else
                # 3000만 실행 중 (처음 배포)
                CURRENT_PORT=""
                CURRENT_SERVICE=""
                NEW_PORT=3000
                NEW_SERVICE=nextjs-3000
              fi
            else
              CURRENT_PORT=3001
              CURRENT_SERVICE=nextjs-3001
              NEW_PORT=3000
              NEW_SERVICE=nextjs-3000
            fi
            
            echo "포트 전환: ${CURRENT_PORT:-none} → $NEW_PORT"
            
            # 2) H2O 설정 변경
            if [ -n "$CURRENT_PORT" ]; then
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:${CURRENT_PORT}\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            else
              # 처음 배포 시 초기 설정
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:[0-9]\+\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            fi
            
            # 3) H2O graceful reload
            sudo systemctl reload h2o
            echo "H2O 설정 변경 완료"
            
            # 4) 트래픽 전환 대기
            sleep 5
            
            # 5) 기존 버전 graceful shutdown
            if [ -n "$CURRENT_SERVICE" ]; then
              echo "기존 버전 종료 중: $CURRENT_SERVICE"
              sudo systemctl stop $CURRENT_SERVICE
              
              # 종료 대기 (최대 60초)
              for i in {1..60}; do
                if ! systemctl is-active --quiet $CURRENT_SERVICE; then
                  echo "✅ 기존버전 정상 종료 ($i초)"
                  break
                fi
                
                if [ $i -eq 60 ]; then
                  echo "⚠️ 60초 초과, 강제 종료"
                  sudo systemctl kill -s SIGKILL $CURRENT_SERVICE
                fi
                
                sleep 1
              done
            fi
            
            echo "✅ 포트 전환 완료"
          SSH
      
      # 성공 알림
      - name: Notify Discord on success
        if: success()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        shell: bash
        run: |
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          COMMIT_URL="${{ github.server_url }}/${{ github.repository }}/commit/${{ github.sha }}"
          
          payload=$(jq -n \
            --arg content "✅ **운영 서버 배포 성공**
          **서비스**: Next.js
          **환경**: Production
          **브랜치**: \`${{ github.ref_name }}\`
          **커밋**: ${COMMIT_URL}
          **배포자**: @${{ github.actor }}
          **시간**: $(date '+%Y-%m-%d %H:%M:%S')
          **Run**: ${RUN_URL}" \
            '{content: $content}')
          
          curl -sS -H "Content-Type: application/json" \
            -d "$payload" \
            "$DISCORD_WEBHOOK_URL"
      
      # 실패 시 롤백
      - name: Rollback on failure
        if: failure()
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            echo "🔄 롤백 시작..."
            
            # 1) 현재 H2O 포트 확인
			      CURRENT_H2O_PORT=$(grep -oP '(?<=127.0.0.1:)\d+' /etc/h2o/h2o.conf | head -1)
			      echo "현재 H2O 포트: $CURRENT_H2O_PORT"
      
            # 2) 실행 중인 서비스 확인
            if systemctl is-active --quiet nextjs-3000; then
              if systemctl is-active --quiet nextjs-3001; then
                # 둘 다 실행 중이면 3001이 실패한 새 버전: 3001 -> 3000 롤백 필요
                NEW_SERVICE=nextjs-3001
                OLD_SERVICE=nextjs-3000
                NEW_PORT=3001
                OLD_PORT=3000
                
                # 실패한 새 버전 종료
		            echo "실패한 배포 종료: $NEW_SERVICE"
		            sudo systemctl stop $NEW_SERVICE
		            
		            # H2O 포트 롤백
		            if [ "$CURRENT_H2O_PORT" = "$NEW_PORT" ]; then
			            echo "H2O 설정 롤백: $NEW_PORT → $OLD_PORT"
			            sudo sed -i "s/:${NEW_PORT}/:${OLD_PORT}/" /etc/h2o/h2o.conf
			            sudo systemctl reload h2o
			          fi
              else
                # 3000만 실행 중 (이미 롤백된 상태)
                echo "이미 롤백한 상태"
              fi
            elif systemctl is-active --quiet nextjs-3001; then
	            # 3001만 실행(처음 배포 실패): 3001 -> 3000 롤백 필요
	            NEW_SERVICE=nextjs-3001
              OLD_SERVICE=nextjs-3000
              NEW_PORT=3001
              OLD_PORT=3000
              
              echo "3001만 실행(처음 배포 실패)"
              
              # 기존 버전(3000) 재시작
              echo "기존 버전 재시작: $OLD_SERVICE"
              sudo systemctl start $OLD_SERVICE
              
              # 기존 버전 기동 대기
              sleep 10
              
              # 기존 버전 헬스체크
              for i in {1..10}; do
                if curl -fsS "http://localhost:${OLD_PORT}/" > /dev/null 2>&1; then
                  echo "✅ 기존 버전 재시작 성공"
                  break
                fi
                
                if [ $i -eq 10 ]; then
                  echo "❌ 기존 버전 재시작 실패"
                  exit 1
                fi
                
                sleep 3
              done
              
              # H2O 포트를 기존 버전으로 롤백
              echo "H2O 설정 롤백: $NEW_PORT → $OLD_PORT"
              sudo sed -i "s/:${NEW_PORT}/:${OLD_PORT}/" /etc/h2o/h2o.conf
              sudo systemctl reload h2o
              
              # 실패한 새 버전 종료
              echo "실패한 배포 종료: $NEW_SERVICE"
              sudo systemctl stop $NEW_SERVICE
              
            else
              # 시나리오 4: 둘 다 종료된 상태 - 수동 복구
              echo "❌ 모든 서비스가 종료 - 수동 복구 필요"
              exit 1
            fi
            
            echo "✅ 롤백 완료"
          SSH
      
      # 실패 알림
      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        shell: bash
        run: |
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          
          payload=$(jq -n \
            --arg content "❌ **운영 서버 배포 실패**
          **서비스**: Next.js
          **환경**: Production
          **브랜치**: \`${{ github.ref_name }}\`
          **Run**: ${RUN_URL}
          **상태**: 🔄 자동 롤백 완료
          **담당자**: <@${{ github.actor }}>" \
            '{content: $content}')
          
          curl -sS -H "Content-Type: application/json" \
            -d "$payload" \
            "$DISCORD_WEBHOOK_URL"
```
</details>

## Spring
### 개발 서버
<details>
<summary>스크립트</summary>

```YAML
name: CD (dev) - Spring Boot

on:
  push:
    branches: ["dev"]
    
concurrency:
  group: cd-dev-backend-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  deploy:
    name: CD - Deploy to Dev Server
    runs-on: ubuntu-latest
    timeout-minutes: 30
    
    steps:
      # SSH 키 설정
      - name: Setup SSH key
        id: setup_ssh
        shell: bash
        run: |
          mkdir -p ~/.ssh
          printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -H ${{ secrets.EC2_HOST }} >> ~/.ssh/known_hosts
      
      # 빌드 아티팩트 다운로드 (CI에서 빌드된 파일)
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: spring-build
          path: ./
      
      # 빌드 아티팩트를 EC2에 업로드
      - name: Upload build artifact to EC2
        shell: bash
        run: |
          echo "빌드 아티팩트를 EC2에 업로드 중..."
          scp -i ~/.ssh/id_rsa spring.tgz \
            ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/home/ec2-user/
          echo "✅ 업로드 완료"
      
      # 배포 준비(Port Switching)
      - name: Deploy (Port Switching)
        id: deploy
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            echo "=== Spring Boot 배포 시작 ==="
            
            # 1) 현재 실행 중인 서비스 확인
            if systemctl is-active --quiet spring-8080; then
              CURRENT_PORT=8080
              CURRENT_SERVICE=spring-8080
              NEW_PORT=8081
              NEW_SERVICE=spring-8081
            elif systemctl is-active --quiet spring-8081; then
              CURRENT_PORT=8081
              CURRENT_SERVICE=spring-8081
              NEW_PORT=8080
              NEW_SERVICE=spring-8080
            else
              # 처음 배포하는 경우
              CURRENT_PORT=""
              CURRENT_SERVICE=""
              NEW_PORT=8080
              NEW_SERVICE=spring-8080
            fi
            
            echo "Old: ${CURRENT_PORT:-none} / New: $NEW_PORT"
            
            # 2) 배포 디렉토리 준비
            cd /home/ec2-user/spring
            
            # 새 포트용 JAR 파일 복사
            if [ "$NEW_PORT" = "8080" ]; then
              cp app.jar app-8080.jar
            else
              cp app.jar app-8081.jar
            fi
            
            # 3) 환경변수 설정
            export SPRING_PROFILES_ACTIVE=dev
            export SERVER_PORT=$NEW_PORT
            
            # 4) 새 서비스 시작
            echo "새 버전 시작 (포트 $NEW_PORT)..."
            sudo systemctl start $NEW_SERVICE
            
            echo "서비스 시작 대기 (15초)..."
            sleep 15
            
            echo "✅ 배포 준비 완료"
          SSH
      
      # 1) 기동/프로세스 레벨: systemd 프로세스 확인
      - name: "Verify: 1) Process level (systemd)"
        id: verify_process
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 서비스 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                # 둘 다 실행 중이면 8081이 새 버전
                NEW_SERVICE=spring-8081
              else
                # 8080만 실행 중
                NEW_SERVICE=spring-8080
              fi
            else
              # 8081만 실행 중
              NEW_SERVICE=spring-8081
            fi
            
            if ! systemctl is-active --quiet $NEW_SERVICE; then
              echo "❌ 서비스 $NEW_SERVICE가 실행 중이지 않음"
              exit 1
            fi
            
            echo "✅ 프로세스 검증 통과: $NEW_SERVICE"
          SSH
      
      # 2) 라우팅/헬스체크: Actuator health 확인
      - name: "Verify: 2) Routing & healthcheck"
        id: verify_health
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 포트 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                NEW_PORT=8081
              else
                NEW_PORT=8080
              fi
            else
              NEW_PORT=8081
            fi
            
            echo "새 포트 헬스체크: $NEW_PORT"
            
            # Actuator 헬스체크 (최대 60초)
            for i in {1..20}; do
              if curl -fsS "http://localhost:${NEW_PORT}/actuator/health" | grep -q '"status":"UP"'; then
                echo "✅ 헬스체크 통과"
                exit 0
              fi
              echo "시도 $i/20..."
              sleep 3
            done
            
            echo "❌ 헬스체크 실패 (60초 초과)"
            exit 1
          SSH
      
      # H2O 포트 전환 및 기존 버전 종료
      - name: Switch H2O and terminate old version
        id: switch_port
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 1) 새 포트 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                CURRENT_PORT=8080
                CURRENT_SERVICE=spring-8080
                NEW_PORT=8081
                NEW_SERVICE=spring-8081
              else
                # 8080만 실행 중 (처음 배포)
                CURRENT_PORT=""
                CURRENT_SERVICE=""
                NEW_PORT=8080
                NEW_SERVICE=spring-8080
              fi
            else
              CURRENT_PORT=8081
              CURRENT_SERVICE=spring-8081
              NEW_PORT=8080
              NEW_SERVICE=spring-8080
            fi
            
            echo "포트 전환: ${CURRENT_PORT:-none} → $NEW_PORT"
            
            # 2) H2O 설정 변경
            if [ -n "$CURRENT_PORT" ]; then
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:${CURRENT_PORT}\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            else
              # 처음 배포 시 초기 설정
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:[0-9]\+\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            fi
            
            # 3) H2O graceful reload
            sudo systemctl reload h2o
            echo "H2O 설정 변경 완료"
            
            # 4) 트래픽 전환 대기
            sleep 5
            
            # 5) 기존 버전 graceful shutdown
            if [ -n "$CURRENT_SERVICE" ]; then
              echo "기존 버전 종료 중: $CURRENT_SERVICE"
              sudo systemctl stop $CURRENT_SERVICE
              
              # 종료 대기 (최대 60초)
              for i in {1..60}; do
                if ! systemctl is-active --quiet $CURRENT_SERVICE; then
                  echo "✅ 기존버전 정상 종료 ($i초)"
                  break
                fi
                
                if [ $i -eq 60 ]; then
                  echo "⚠️ 60초 초과, 강제 종료"
                  sudo systemctl kill -s SIGKILL $CURRENT_SERVICE
                fi
                
                sleep 1
              done
            fi
            
            echo "✅ 포트 전환 완료"
          SSH
      
      # 실패 알림 (개발서버는 실패 시만 알림)
      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        shell: bash
        run: |
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          COMMIT_URL="${{ github.server_url }}/${{ github.repository }}/commit/${{ github.sha }}"
          
          # 실패 단계 확인
          FAILURE_STEP="알 수 없음"
          if [ "${{ steps.deploy.outcome }}" = "failure" ]; then
            FAILURE_STEP="배포 준비"
          elif [ "${{ steps.verify_process.outcome }}" = "failure" ]; then
            FAILURE_STEP="프로세스 검증"
          elif [ "${{ steps.verify_health.outcome }}" = "failure" ]; then
            FAILURE_STEP="Actuator 헬스체크"
          elif [ "${{ steps.switch_port.outcome }}" = "failure" ]; then
            FAILURE_STEP="포트 전환"
          fi
          
          payload=$(jq -n \
            --arg content "❌ **개발 서버 배포 실패**
          **서비스**: Spring Boot
          **환경**: Development (Staging)
          **브랜치**: \`${{ github.ref_name }}\`
          **커밋**: ${COMMIT_URL}
          **실패 단계**: ${FAILURE_STEP}
          **배포자**: @${{ github.actor }}
          **시간**: $(date '+%Y-%m-%d %H:%M:%S')
          
          **조치 방법**:
          1. 로그 확인: ${RUN_URL}
          2. 서버 로그 확인: \`journalctl -u spring-8080 -n 100\` 또는 \`spring-8081\`
          3. 코드 수정 후 다시 Push
          4. 급한 경우 수동으로 서버 확인 필요
          
          **참고**: 개발서버는 자동 롤백하지 않습니다." \
            '{content: $content}')
          
          curl -sS -H "Content-Type: application/json" \
            -d "$payload" \
            "$DISCORD_WEBHOOK_URL"```
</details>

### 운영 서버
<details>
<summary>스크립트</summary>

```YAML
name: CD (prod) - Spring Boot

on:
  push:
    branches: ["main"]
    
concurrency:
  group: cd-prod-backend-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  deploy:
    name: CD - Deploy to Prod Server
    runs-on: ubuntu-latest
    timeout-minutes: 30
    
    steps:
      # SSH 키 설정
      - name: Setup SSH key
        id: setup_ssh
        shell: bash
        run: |
          mkdir -p ~/.ssh
          printf "%s" "${{ secrets.EC2_SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -H ${{ secrets.EC2_HOST }} >> ~/.ssh/known_hosts
      
      # 메모리 체크 (70% 이상이면 배포 중단)
      - name: Check memory usage
        id: check_memory
        shell: bash
        run: |
          MEMORY_USAGE=$(ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" \
            "free | awk 'NR==2 {printf \"%.0f\", \$3/\$2 * 100}'")
          
          echo "Current memory usage: ${MEMORY_USAGE}%"
          
          if [ "$MEMORY_USAGE" -ge 70 ]; then
            echo "❌ 메모리 사용량 ${MEMORY_USAGE}% >= 70%, 배포를 중단합니다"
            exit 1
          fi
          
      # 빌드 아티팩트 다운로드 (CI에서 빌드된 파일)
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: spring-build
          path: ./
      
      # 빌드 아티팩트를 EC2에 업로드
      - name: Upload build artifact to EC2
        shell: bash
        run: |
          echo "빌드 아티팩트를 EC2에 업로드 중..."
          scp -i ~/.ssh/id_rsa spring.tgz \
            ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/home/ec2-user/
          echo "✅ 업로드 완료"
      
      # 배포 준비 및 새 버전 시작
      - name: Deploy (Port Switching) - Prepare and Start
        id: deploy_start
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            echo "=== Spring Boot 배포 시작 ==="
            
            # 1) 현재 실행 중인 서비스 확인
            if systemctl is-active --quiet spring-8080; then
              CURRENT_PORT=8080
              CURRENT_SERVICE=spring-8080
              NEW_PORT=8081
              NEW_SERVICE=spring-8081
            elif systemctl is-active --quiet spring-8081; then
              CURRENT_PORT=8081
              CURRENT_SERVICE=spring-8081
              NEW_PORT=8080
              NEW_SERVICE=spring-8080
            else
              # 처음 배포하는 경우
              CURRENT_PORT=""
              CURRENT_SERVICE=""
              NEW_PORT=8080
              NEW_SERVICE=spring-8080
            fi
            
            echo "Old: ${CURRENT_PORT:-none} / New: $NEW_PORT"
            
            # 2) 배포 디렉토리 준비
            cd /home/ec2-user/spring
            
            # 새 포트용 JAR 파일 복사
            if [ "$NEW_PORT" = "8080" ]; then
              cp app.jar app-8080.jar
            else
              cp app.jar app-8081.jar
            fi
            
            # 3) 환경변수 설정
            export SPRING_PROFILES_ACTIVE=dev
            export SERVER_PORT=$NEW_PORT
            
            # 4) 새 서비스 시작
            echo "새 버전 시작 (포트 $NEW_PORT)..."
            sudo systemctl start $NEW_SERVICE
            
            echo "서비스 시작 대기 (15초)..."
            sleep 15
            
            echo "✅ 배포 준비 완료"
          SSH
      
      # 1) 기동/프로세스 레벨: systemd 프로세스 확인
      - name: "Verify: 1) Process level (systemd)"
        id: verify_process
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 서비스 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                # 둘 다 실행 중이면 8081이 새 버전
                NEW_SERVICE=spring-8081
              else
                # 8080만 실행 중
                NEW_SERVICE=spring-8080
              fi
            else
              # 8081만 실행 중
              NEW_SERVICE=spring-8081
            fi
            
            if ! systemctl is-active --quiet $NEW_SERVICE; then
              echo "❌ 서비스 $NEW_SERVICE가 실행 중이지 않음"
              exit 1
            fi
            
            echo "✅ 프로세스 검증 통과: $NEW_SERVICE"
          SSH
      
      # 2) 라우팅/헬스체크: Actuator health 확인
      - name: "Verify: 2) Routing & healthcheck"
        id: verify_health
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 포트 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                NEW_PORT=8081
              else
                NEW_PORT=8080
              fi
            else
              NEW_PORT=8081
            fi
            
            echo "새 포트 헬스체크: $NEW_PORT"
            
            # Actuator 헬스체크 (최대 60초)
            for i in {1..20}; do
              if curl -fsS "http://localhost:${NEW_PORT}/actuator/health" | grep -q '"status":"UP"'; then
                echo "✅ 헬스체크 통과"
                exit 0
              fi
              echo "시도 $i/20..."
              sleep 3
            done
            
            echo "❌ 헬스체크 실패 (60초 초과)"
            exit 1
          SSH
      
      # 3단계: 스모크 테스트
      - name: "Verify: 3) Smoke test"
        id: verify_smoke
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 새 포트 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                NEW_PORT=8081
              else
                NEW_PORT=8080
              fi
            else
              NEW_PORT=8081
            fi
            
            echo "스모크 테스트 (포트 $NEW_PORT)..."
            
            # 피드 목록 조회
            curl -fsS "http://localhost:${NEW_PORT}/api/feeds?size=1" > /dev/null
            
            echo "✅ 스모크 테스트 통과"
          SSH
      
      # H2O 포트 전환 및 기존 버전 종료
      - name: Switch H2O and terminate old version
        id: switch_port
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            # 1) 현재/새 포트 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                CURRENT_PORT=8080
                CURRENT_SERVICE=spring-8080
                NEW_PORT=8081
                NEW_SERVICE=spring-8081
              else
                # 8080만 실행 중 (처음 배포)
                CURRENT_PORT=""
                CURRENT_SERVICE=""
                NEW_PORT=8080
                NEW_SERVICE=spring-8080
              fi
            else
              CURRENT_PORT=8081
              CURRENT_SERVICE=spring-8081
              NEW_PORT=8080
              NEW_SERVICE=spring-8080
            fi
            
            echo "포트 전환: ${CURRENT_PORT:-none} → $NEW_PORT"
            
            # 2) H2O 설정 변경
            if [ -n "$CURRENT_PORT" ]; then
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:${CURRENT_PORT}\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            else
              # 처음 배포 시 초기 설정
              sudo sed -i "s/proxy.reverse.url: \"http:\/\/127.0.0.1:[0-9]\+\"/proxy.reverse.url: \"http:\/\/127.0.0.1:${NEW_PORT}\"/" \
                /etc/h2o/h2o.conf
            fi
            
            # 3) H2O graceful reload
            sudo systemctl reload h2o
            echo "H2O 설정 변경 완료"
            
            # 4) 트래픽 전환 대기
            sleep 5
            
            # 5) 기존 버전 graceful shutdown
            if [ -n "$CURRENT_SERVICE" ]; then
              echo "기존 버전 종료 중: $CURRENT_SERVICE"
              sudo systemctl stop $CURRENT_SERVICE
              
              # 종료 대기 (최대 60초)
              for i in {1..60}; do
                if ! systemctl is-active --quiet $CURRENT_SERVICE; then
                  echo "✅ 기존 버전 정상 종료 ($i초)"
                  break
                fi
                
                if [ $i -eq 60 ]; then
                  echo "⚠️ 60초 초과, 강제 종료"
                  sudo systemctl kill -s SIGKILL $CURRENT_SERVICE
                fi
                
                sleep 1
              done
            fi
            
            echo "✅ 포트 전환 완료"
          SSH
      
      # 성공 알림
      - name: Notify Discord on success
        if: success()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        shell: bash
        run: |
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          COMMIT_URL="${{ github.server_url }}/${{ github.repository }}/commit/${{ github.sha }}"
          
          payload=$(jq -n \
            --arg content "✅ **운영 서버 배포 성공**
          **서비스**: Spring Boot
          **환경**: Production
          **브랜치**: \`${{ github.ref_name }}\`
          **커밋**: ${COMMIT_URL}
          **배포자**: @${{ github.actor }}
          **시간**: $(date '+%Y-%m-%d %H:%M:%S')
          **Run**: ${RUN_URL}" \
            '{content: $content}')
          
          curl -sS -H "Content-Type: application/json" \
            -d "$payload" \
            "$DISCORD_WEBHOOK_URL"
      
      # 실패 시 롤백
      - name: Rollback on failure
        if: failure()
        shell: bash
        run: |
          ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
            set -euo pipefail
            
            echo "🔄 롤백 시작..."
            
            # 1) 현재 H2O 포트 확인
			      CURRENT_H2O_PORT=$(grep -oP '(?<=127.0.0.1:)\d+' /etc/h2o/h2o.conf | head -1)
			      echo "현재 H2O 포트: $CURRENT_H2O_PORT"
      
            # 2) 실행 중인 서비스 확인
            if systemctl is-active --quiet spring-8080; then
              if systemctl is-active --quiet spring-8081; then
                # 둘 다 실행 중이면 8081이 실패한 새 버전: 8081 -> 8080 롤백 필요
                NEW_SERVICE=spring-8081
                OLD_SERVICE=spring-8080
                NEW_PORT=8081
                OLD_PORT=8080
                
                # 실패한 새 버전 종료
		            echo "실패한 배포 종료: $NEW_SERVICE"
		            sudo systemctl stop $NEW_SERVICE
		            
		            # H2O 포트 롤백
		            if [ "$CURRENT_H2O_PORT" = "$NEW_PORT" ]; then
			            echo "H2O 설정 롤백: $NEW_PORT → $OLD_PORT"
			            sudo sed -i "s/:${NEW_PORT}/:${OLD_PORT}/" /etc/h2o/h2o.conf
			            sudo systemctl reload h2o
			          fi
              else
                # 8080만 실행 중 (이미 롤백된 상태)
                echo "이미 롤백한 상태"
              fi
            elif systemctl is-active --quiet spring-8081; then
	            # 8081만 실행(처음 배포 실패): 8081 -> 8080 롤백 필요
	            NEW_SERVICE=nextjs-8081
              OLD_SERVICE=nextjs-8080
              NEW_PORT=8081
              OLD_PORT=8080
              
              echo "8081만 실행(처음 배포 실패)"
              
              # 기존 버전(8080) 재시작
              echo "기존 버전 재시작: $OLD_SERVICE"
              sudo systemctl start $OLD_SERVICE
              
              # 기존 버전 기동 대기
              sleep 10
              
              # 기존 버전 헬스체크
              for i in {1..10}; do
                if curl -fsS "http://localhost:${OLD_PORT}/" > /dev/null 2>&1; then
                  echo "✅ 기존 버전 재시작 성공"
                  break
                fi
                
                if [ $i -eq 10 ]; then
                  echo "❌ 기존 버전 재시작 실패"
                  exit 1
                fi
                
                sleep 3
              done
              
              # H2O 포트를 기존 버전으로 롤백
              echo "H2O 설정 롤백: $NEW_PORT → $OLD_PORT"
              sudo sed -i "s/:${NEW_PORT}/:${OLD_PORT}/" /etc/h2o/h2o.conf
              sudo systemctl reload h2o
              
              # 실패한 새 버전 종료
              echo "실패한 배포 종료: $NEW_SERVICE"
              sudo systemctl stop $NEW_SERVICE
              
            else
              # 시나리오 4: 둘 다 종료된 상태 - 수동 복구
              echo "❌ 모든 서비스가 종료 - 수동 복구 필요"
              exit 1
            fi
            
            echo "✅ 롤백 완료"
          SSH
      
      # 실패 알림
      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          STEPS_JSON: ${{ toJson(steps) }}
        shell: bash
        run: |
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          
          # 실패한 step id 추출
          FAILED_IDS=$(echo "$STEPS_JSON" | jq -r '
            to_entries[]
            | select((.value.outcome == "failure") or (.value.conclusion == "failure"))
            | .key
          ' | tr '\n' ' ')
          
          # id -> step name 매핑
          declare -A STEP_NAMES=(
            [setup_ssh]="Setup SSH key"
            [check_memory]="Check memory usage"
            [deploy_start]="Deploy (Port Switching) - Prepare and Start"
            [verify_process]="1) Process level (systemd)"
            [verify_health]="2) Routing & healthcheck"
            [verify_smoke]="3) Smoke test"
            [switch_port]="Switch H2O and terminate old version"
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
          
          payload=$(jq -n \
            --arg content "❌ **운영 서버 배포 실패**
          **서비스**: Spring Boot
          **환경**: Production
          **브랜치**: \`${{ github.ref_name }}\`
          **Run**: ${RUN_URL}
          **상태**: 🔄 자동 롤백 완료
          **담당자**: <@${{ github.actor }}>
          
          **Failed step(s)**:
          ${FAILED_TEXT}" \
            '{content: $content}')
          
          curl -sS -H "Content-Type: application/json" \
            -d "$payload" \
            "$DISCORD_WEBHOOK_URL"```
</details>