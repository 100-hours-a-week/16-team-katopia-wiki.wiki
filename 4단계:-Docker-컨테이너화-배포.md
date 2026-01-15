# 도커 도입 배경 및 전략
## 도커 도입이 필요한 이유
환경 격리성과 자동 컨테이너 복구, 배포 파일 경량화를 위해 도커를 도입했습니다.

1. 환경 격리성  
	이 단계부터는 V2의 MAU(10000)를 적용했습니다.
	사전에 정의한 시나리오([1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84#%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EA%B0%80%EC%A0%95))를 바탕으로 mau가 10,000명일 때 기능별 RPS를 계산하였습니다. 
	
	|  | RPS |
	| --- | --- |
	| 회원가입 | 0.0038 |
	| 검색 | 0.19 |
	| 게시물 작성 | 0.007 |
	| 게시물 상세 조회 | 0.77 |
	| 프로필 수정 | 0.002 |
	
	총합 약 1 RPS로 10,000일 때 저희 서비스가 견뎌야 하는 RPS는 평균 1, 피크 2, 스파이크 4 RPS 입니다.  
	K6 테스트를 통해 기존의 단일 인스턴스 구조로도 문제 없는 RPS라고 판단했습니다. 또한 가용성 문제([SLA](#시스템-아키텍처))를 해결하기 위해 단일 인스턴스에 Spring Boot 서버와 Next.js 서버를 같이 두는 구조를 유지합니다.  
	하나의 인스턴스에 두 서버가 격리 없이 실행되는 경우 의존성 충돌 문제와 리소스 간섭 문제가 발생할 수 있습니다.  
	도커를 도입해 Spring Boot 컨테이너와 Next.js 컨테이너로 환경을 격리해 문제를 해결합니다.  
	각 인스턴스에 리소스를 사용량을 할당해 서비스의 일부가 죽으면 해당 컨테이너만 자동 복구해 가용성 문제를 완화하고자 합니다.  
	
2. 배포 효율성 및 디스크 I/O 문제 해결
	- 레이어 캐싱 기반의 경량 Pull  
		- 도커를 도입하면 배포시 도커의 레이어 구조를 활용해 배포 효율성을 높일 수 있습니다. 변경 사항이 없는 의존성 레이어는 캐시로 재사용하고, 변경된 애플리케이션 코드 레이어만 전송받을 수 있습니다.
		- 기존 CI 방식의 문제점은 Pull Request 생성/업데이트마자 빌드파일을 EC2에 전송해 네트워크 부하와 디스크 I/O 부하에 의한 병목 문제가 발생할 수 있었습니다. 레이어 캐싱 기반의 경량된 도커 이미지만 받아 병목 문제를 해결할 수 있습니다.

## 도커 도입 범위
### 컨테이너 대상
1. 백엔드 - Spring Boot
2. 프론트엔드 - Next.js

### 관리형 서비스 사용
1. AWS RDS
2. AWS S3
3. AWS ALB

[설명](#시스템-아키텍처)


# 기술 구조 명세
## 컨테이너 명세
### 1. 베이스 이미지
베이스 이미지는 2가지 기준으로 골랐습니다.

1. 경량 베이스 이미지인가?
2. 개발의 편리성을 가지고 있는가?

|  | slim | alpine |
|--|--|--|
| 용량 | 30 ~ 50MB | 5MB |
| C 라이브러리 | glic(일부 유틸리티 제거) | musl libc |

- 1단계 문서를 참고했을 때 현재 인스턴스 기준으로 일반적인 사용 상황에서 2GB의 램을 사용해 2GB의 여유를 가집니다. 이 단계까지는 단일 인스턴스를 유지해 서비스를 제공합니다. 따라서 베이스 경량 이미지를 사용해 os 프로세스가 사용하는 리소스양을 줄이고자 합니다.  
- 경량 베이스 이미지를 사용하기 위해 os가 없는 베이스 이미지를 사용하는 경우 수동 롤백 과정에서 개발자의 작업이 어려워진다는 단점이 있어 최소한의 os가 존재하는 베이스 이미지로 선정했습니다.  
- Next.js에서 SSR 이미지 최적화를 위해 next/image 컴포넌트를 사용한다면 이 때 Sharp 라이브러리가 필요합니다.  

#### Spring Boot
amazoncorretto:21-slim
#### Next.js
node:20-slim

### 2. 이미지 레이어
이미지 레이어에서 가장 중요한 것은 2가지 입니다.

1. 레이어 순서 최적화
2. 멀티 스테이지 빌드

도커를 적용하고자 하는 이유 중 하나는 배포 시 변경된 레이어만 가져오는 효율성을 갖기 위해서입니다.
이미지 레이어 순서 최적화와 멀티 스테이지 빌드를 통해 경량화된 이미지만 가져올 수 있습니다.

#### Spring Boot
<details>
<summary>Dockerfile 구성</summary>

```Dockerfile
# Build stage
FROM amazoncorretto:21-slim AS builder
WORKDIR /build

# 1. 의존성 파일 복사 - 캐싱해 사용합니다
COPY gradle/wrapper gradle/wrapper
COPY gradlew .
COPY build.gradle settings.gradle ./

# 2. 의존성 다운로드 - 캐싱해 사용합니다, build.gradle 변경시에만 재빌드합니다
RUN ./gradlew dependencies --no-daemon

# 3. 소스 코드 복사 및 빌드
COPY src src

# 4. 빌드 - JAR를 레이어로 분리
RUN ./gradlew bootJar -x test --no-daemon && \
    java -Djarmode=layertools -jar build/libs/*.jar extract

# Runtime stage
FROM amazoncorretto:21-slim
WORKDIR /app

# 1. 보안: root 사용자 대신 전용 유저 생성
RUN addgroup --system spring && adduser --system --group spring
USER spring:spring

# 2. 레이어 복사
COPY --from=builder /build/dependencies/ .
COPY --from=builder /build/spring-boot-loader/ ./
COPY --from=builder /build/snapshot-dependencies/ ./
# application: 애플리케이션 코드 - 자주 변경되어 마지막 순서
COPY --from=builder /build/application/ ./

# 4. 헬스체크

# 5. 실행
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```
JAR를 라이브러리 레이어와 애플리케이션 레이어로 나눠 코드만 수정되었을 때 경량된 이미지를 갖고 올 수 있도록 설정했습니다.

</details>


#### Next.js

<details>
<summary>Dockerfile 구성</summary>

```Dockerfile
# Dependencies stage
FROM node:24-slim AS deps
WORKDIR /app

# 1. 빌드에 필요한 시스템 패키지 설치
# slim 이미지에는 없는 유틸리티 사용시 여기서 추가
RUN ~

# 2. 패키지 매니저 파일만 복사 - 캐싱해 사용합니다
COPY package.json package-lock.json ./

# 3. 의존성 설치
RUN npm ci

# Build stage
FROM node:24-slim AS builder
WORKDIR /app

# 1. 의존성 복사
COPY --from=deps /app/node_modules ./node_modules

# 2. 소스 코드 복사
COPY . .

# 3. standalone 모드로 빌드 -> config 설정 필요
RUN npm run build

# Runner stage
FROM node:24-slim AS runner
WORKDIR /app

# 1. 보안: root 사용자 대신 전용 유저 생성
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# 2. 환경변수 설정

# 3. standalone 모드 결과물만 복사
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

# 4. 헬스 체크

# 5. 실행
CMD ["node", "server.js"]
```

</details>

### 3. 포트 설정

| 서비스| 내부 포트 | 접근 범위 |
| --- | --- | --- |
| H2O | 80, 443 | public |
| Next.js | 3000 | private |
| Spring Boot | 8080 | private |
| RDS (MySQL) | 3306 | 백엔드 컨테이너만 접근 (private) |

### 4. 환경 변수 관리
기존 CD 설계에서의 환경변수 관리 방식을 유지합니다.  
[3단계: CD 파이프라인 구축](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/3%EB%8B%A8%EA%B3%84:-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)

AWS Secret Manager 사용 + ec2 런타임에 시크릿 값 주입
- CICD의 서버에도 그리고 ec2 서버에도 시크릿 값이 저장되지 않습니다. AWS Secret Manager를 사용하고 ec2에서는 런타임에 환경변수로 시크릿값을 주입하기 때문에 시크릿 값이 메모리에만 올라가고 디스크에는 저장되지 않습니다. 따라서 저희는 가장 안전한 해당 방식으로 설계를 하였습니다.

### 5. 컨테이너 리소스 할당 계획

| 서비스 | CPU 제한 | Memory 예약 | Memory 제한 |
| --- | --- | --- | --- |
| Spring Boot | 0.8 vCPU | 700 MiB | 1,000 MiB |
| Next.js | 0.6 vCPU | 300 MiB | 600 MiB |
| OS 및 시스템 | 0.2 vCPU | 800 MiB | 1,000 MiB |
| 배포 버퍼 | 0.4 vCPU |  | 1,240 MiB |

#### 평상시 운영 환경
Spring Boot(1,000MB) + Next.js(600MB) + OS(1,000MB) = 약 2.6 GiB (사용률 69%)  
인스턴스 자원 안정적으로 유지

#### 백엔드 배포 피크
기존 Spring Boot(1,000MB) + 새 Spring Boot(1,000MB) + Next.js(600MB) + OS(1,000MB) = 약 3.6 GiB (사용률 96%)

#### 프론트엔드 배포 피크
Spring Boot(1,000MB) + 기존 Next.js(600MB) + 새 Next.js(600MB) + OS(1,000MB) = 약 3.2 GiB (사용률 85%)

배포 시 컨테이너가 새로 생기고 헬스 체크 후 기존 컨테이너를 지우는 방식으로 운영하면 리소스 제한 내에서 충분히 운영할 수 있습니다.

# 이미지 생성 및 관리 방안
## 이미지 태깅 전략
---
- 결론: `{서비스 이름}:{환경}-{Git hash 앞 7자리}`
	- 이미지 이름은 fit-check
	- 환경은 prod, staging
	- Git hash는 총 40자리 SHA1의 해시 값 중 7자리만을 사용합니다.
### 이미지 태깅 목적
- 이미지는 prod와 staging을 구분하여 롤백을 고려합니다.
- 이미지에 대해 매칭 되는 코드를 추적할 수 있어야 합니다.
### 본문
- 도커 이미지에서 latest 태그는 보통 가장 최신 이미지 버전을 가져온다고 생각합니다. 하지만 그렇지 않습니다. 엄밀히 이야기하면 latest는 태그를 붙이지 않거나 latest라고 명시적으로 푸시한 것을 의미합니다.
- 레지스트리를 불변 태그로 구성하지 않는 이상 같은 태그로 올리는 것을 막을 수 없습니다. 예를 들어 누군가 1.0.0으로 올렸는데 이후에 다른 이미지 내용으로 1.0.0으로 올리면 이를 막을 수 없습니다.
- 시맨틱(major.minor.patch)을 적용할만큼 팀원이 많지 않고, 볼륨이 크지 않습니다. 빠른 검증을 위해 이를 사용하지 않고, 환경과 git hash를 통해 이미지를 분류합니다.
- Immutable Tags를 적용하여 태그가 중복 되었을 때를 방지합니다.

<details>
<summary>🚀 CI/CD: Build and Push Workflow 상세 코드</summary>

```yaml
name: Build and Push

on:
  push:
    branches: [main, dev]

env:
  ECR_REGISTRY: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com
  IMAGE_NAME: fashion-sns-backend

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Get metadata
        id: meta
        run: |
          SHORT_SHA=$(git rev-parse --short HEAD)
          echo "sha=$SHORT_SHA" >> $GITHUB_OUTPUT
          
          BRANCH=${GITHUB_REF#refs/heads/}
          if [ "$BRANCH" == "main" ]; then
            ENV="prod"
          else
            ENV="staging"
          fi
          echo "env=$ENV" >> $GITHUB_OUTPUT
      
      - name: Configure AWS and Login
        # ... (생략)
      
      - name: Build
        run: |
          docker build -t $IMAGE_NAME:build .
      
      - name: Tag images
        run: |
          ENV=${{ steps.meta.outputs.env }}
          SHA=${{ steps.meta.outputs.sha }}
          
          # 같은 이미지에 2개 태그 붙이기
          docker tag $IMAGE_NAME:build \
            $ECR_REGISTRY/$IMAGE_NAME:$ENV-$SHA
          
          docker tag $IMAGE_NAME:build \
            $ECR_REGISTRY/$IMAGE_NAME:$ENV-latest
      
      - name: Push all tags
        run: |
          # 2개 태그 모두 푸시
          docker push $ECR_REGISTRY/$IMAGE_NAME --all-tags
          
          # 또는 개별 푸시
          # docker push $ECR_REGISTRY/$IMAGE_NAME:$ENV-$SHA
          # docker push $ECR_REGISTRY/$IMAGE_NAME:$ENV-latest
```
</details>

### git commit hash
#### 생성 원리
```
# Git Hash는 다음 정보들을 조합해서 생성
SHA-1(
  커밋 메시지 +
  커밋 작성자 +
  커밋 날짜/시간 +
  부모 커밋 해시 +
  파일 트리 전체 내용
)
```
#### 7자리 16진수 해시
- git hash는 40자리인데 이를 전부 넣기에 이미지 명이 너무 길어집니다. 때문에 github에서도 사용하는 7자리 해시를 사용하여 이미지를 분류합니다.
- 가능한 조합: 0000000 ~ fffffff, 16^7 = 268,435,456 (약 2.68억 개)
- 중복 될 가능성이 매우 낮음.
- 하지만 중복 가능성도 있으니 구분하기 위해 라벨 도입을 고려 중입니다.
- 이것이 문제가 된다면 이미지 자체에는 시간 정보를 unix timestamp로 넣고, 라벨에 git commit 정보를 기입하는 것을 고려 중입니다.

## 컨테이너 레지스트리 선정 보고서: **AWS ECR Private**

패션 SNS 프로젝트의 효율적인 운영과 보안을 위해 컨테이너 레지스트리로 **AWS ECR Private**을 선정한다. 본 문서는 선정 이유와 타 서비스와의 비교, 그리고 발생 가능한 리스크에 대한 검토 내용을 담고 있다.

---

## 결론: **AWS ECR Private** 채택

우리 팀은 **Managed Service**인 **AWS ECR Private**을 최종 채택한다. 

### 채택 이유
* **운영 오버헤드 최소화**: 3개월이라는 짧은 프로젝트 기간 내에 레지스트리 서버를 직접 관리하는 것은 리소스 낭비이다.
* 보안: **AWS IAM**을 통한 세밀한 권한 제어 가능
* **인프라 통합**: **ECS**/**EKS**와의 네이티브 연동을 통해 배포 파이프라인의 복잡성을 대폭 줄일 수 있다.

---

## 호스팅 방식 비교: **Managed** vs **Self-hosted**

### **Managed Service** (선택: **AWS ECR**)
* **장점**: 설치 및 업데이트 불필요, 99.9% 이상의 가용성 보장, **AWS** 서비스와의 완벽한 통합.
* **단점**: 사용량에 따른 비용 가변성, **AWS**에 대한 의존성.
* **채택 이유**: 우리와 같은 소규모 팀에게는 서버 장애 시 직접 대응하는 시간보다 개발에 집중하는 시간이 더 가치 있다.

### **Self-hosted**
* **장점**: 서버 비용 외 추가 비용 없음, 완전한 제어권 및 커스터마이징 가능.
* **단점**: 설치, SSL 인증서 관리, 스토리지 용량 관리, 가비지 컬렉션 등 모든 운영 책임이 팀에게 있음.
* **제외 이유**: 레지스트리를 관리하는 인스턴스가 장애 시 팀 전체의 CI/CD가 마비될 위험이 있으며, 이는 프로젝트 전체의 병목으로 이어진다.

---

## 공개 범위 선정: **Private** vs **Public**

### **Private ECR** (선택)
* **이유**: 서비스의 비즈니스 로직과 소스 코드가 포함된 이미지를 외부로부터 보호해야 한다. 기업 표준 인프라 구성을 지향하며, **IAM Role**을 통해 인가된 서비스만 접근하도록 제한한다.

### **Public ECR** (제외)
* **이유**: 누구나 이미지를 풀(Pull) 받을 수 있어 보안상 취약하며, 오픈소스 프로젝트가 아닌 이상 기업용 서비스 모델에는 부적합하다.

---

## 네트워크 및 통합 용이성 검토

**AWS ECR**은 타 리전이나 인터넷망을 거치지 않고 **AWS** 내부 백본 네트워크를 사용한다.

* **연결성**: **ECS**/**EKS** 노드에 **IAM 정책**만 부여하면 별도의 **Image Pull Secret** 설정 없이 즉시 이미지를 가져올 수 있다.
* **성능**: 인터넷 대역폭에 영향을 받지 않으므로 대용량 이미지도 빠르고 안정적으로 배포 가능하다.

---

## 비용 구조 및 리스크 관리

### 비용 모델
* **저장 비용**: GB당 월 **$0.10**.
* **전송 비용**: 동일 리전 내 **ECS**/**EKS**로의 데이터 전송은 **무료**. (단, 인터넷으로 나가는 트래픽은 100GB 초과 시 비용 발생)

### 잠재적 리스크 및 대책
1. **비용 확장성**: 이미지 레이어 최적화 및 **Lifecycle Policy**(최근 10개 이미지만 보관 등)를 설정하여 불필요한 스토리지 비용 지출을 방지한다.
2. **직접 대응의 부재**: **Managed Service**이므로 내부 로그 확인에는 한계가 있으나, **CloudTrail**과 **CloudWatch**를 통해 API 호출 내역 및 상태 모니터링이 가능하다.

---

## 최종 요약

우리 프로젝트는 '빠른 검증'과 '안정적인 운영'이 최우선이다. 따라서 직접 서버를 관리하면서 발생할 수 있는 휴먼 에러와 장애 리스크를 제거하기 위해 **AWS ECR Private**을 사용한다.


---
# 배포 절차
<details>
<summary>배포 절차</summary>

- CI/CD 파이프라인 변경 사항 + 이유(변경할때마다 업데이트)
- 기존 CI/CD 대비 변화

</details>