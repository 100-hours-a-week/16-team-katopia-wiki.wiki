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

# 시스템 아키텍처

## 상황별 최적의 서비스

### 1. 서비스 분석

스레드의 국내 사용자수의 절반을 저희 서비스의 최종 MAU로 가정하였습니다. MAU 300만, DAU 100만으로 가정한 후 주요 기능(회원가입, 검색, 게시물 작성, 게시물 상세 조회, 프로필 수정)의 RPS를 계산한 결과 약 300RPS가 나왔습니다. 이미지의 서빙은 S3나 CDN 서비스로 대체하므로 저희의 프론트엔드와 백엔드 서버는 300RPS의 간단한 CRUD 로직만 처리하면 됩니다.  

빅뱅 배포 설계에 진행한 부하테스트 결과 단일 인스턴스(2vCPU, 4GiB)로 360RPS 까지 견딜 수 있음을 확인했고 DB에 쌓이는 데이터의 크기가 커짐에 따라 처리 속도의 지연, 그로 인한 병목이 발생한다 가정해도 C타입이나 M타입의 인스턴스를 사용하면 충분히 요구 RPS인 300RPS를 견딜 수 있을 것이라 생각합니다. 

평균적으로 300 RPS, 피크시 600RPS, 스파이크시 1200RPS를 견뎌야 한다고 가정하면 충분히 C타입의 단일 인스턴스(c4.4xlarge - 16vCPU, 30GiB)로도 버틸 수 있다고 생각합니다. (개인 프로젝트 때 8vCPU, 16GiB의 단일 인스턴스로 700 RPS의 부하를 견딤을 확인하였습니다) 

따라서 저희 서비스는 단일 인스턴스에서 도커, 이후 ecs, eks로 넘어가는 과정에 “인프라의 성능”은 변화 요인이 될 수 없다고 생각합니다. 단일 인스턴스에서도 타입의 종류에 따라 처리할 수 있는 RPS의 값이 계속 달라지고 이를 여러 인스턴스로 나누더라도 가격은 비슷하기 때문입니다. 또한 도커를 통해 인스턴스의 수를 쉽게 늘린다면 처리 RPS또한 끝없이 늘 수 있기 때문입니다. 

### 2. 인프라 변화 요인

앞서 살펴보았던 것처럼 인프라의 성능은 변화 요인이 될 수 없기 때문에 저희는 인프라의 성능이 아닌 인프라의 가용성(SLA), 운영 편의성, 가격 등을 비교하여 인프라를 선정하였습니다. 

#### 1. 가용성(SLA)

단일 인스턴스만으로도 충분히 버틸 수 있지만 이는 모든 영역(백엔드, 프론트엔드, DB)에서 완벽한 단일 장애 지점이기 때문에 각 서버를 분산해서 구성하는 것이 좋다고 생각합니다. 해당 ec2에 문제가 생기면 모든 서버를 다시 구축해야하기 때문입니다. 

따라서 저희 서비스가 허용하는 장애시간을 계산하고 이를 통해 인프라를 구성하는 것이 합리적입니다. 

<details>
<summary>SLA 장애 시간 계산</summary>
    
    단일 인스턴스
    
    - 99.5 = 0.995
    - 30일 * 24 시간 = 720 시간
    - 720 * 0.005 = 3.6 = 3시간 36분
    
    EC2 + RDS
    
    - 0.995 * 0.995 = 0.9900
    - 720 * 0.01 = 7시간 12분
    
    EC2 + S3
    
    - 0.995 * 0.999 = 0.994
    - 720 * 0.006 = 4.32 = 4시간 19분
    
    EC2 + S3 + RDS
    
    - 0.995 * 0.999 * 0.995 = 0.9890
    - 720 * 0.011 = 7시간 53분
</details>

v1 기준 100명, v2 기준 1만명, v3기준 300만명의 MAU를 갖기 때문에 사용자의 수가 늘어날 수록 허용 장애시간을 줄이는 식으로 설계하였습니다.  
패션 SNS의 특성 상 사진의 사용이 많고, 썸네일과 리스트에서 각각 다른 크기로 리사이징한 사진의 저장이 필요할 수 있습니다. 이 파일들을 충분히 관리하기 위해 S3를 사용합니다.  
Public subnet에 인스턴스를 두고 H2O를 웹서버로 사용하는 경우 SLA가 증가하는 문제가 발생해 ALB 사용으로 변경했습니다.(EC2 - 99.5% / ALB SLA - 99.99%)   

그러므로 v2에는 ec2 1대, rds 1대, s3의 조합으로 구성을 변경했습니다.

#### 2. 운영 편의성

도커를 사용하면 도커 이미지를 기반으로 EC2에 새로운 서버를 띄우기가 한결 편해집니다. 도커 이미지에는 서버가 올라가는 런타임환경과 빌드된 파일, 실행 코드가 전부 들어있기 때문에 각 서버별로 환경을 관리하지 않고 도커 이미지만 관리하면 됩니다. 따라서 EC2가 늘어날 수록 도커를 사용하는 것이 운영면에서 편리합니다.

### 3. 서브넷 구성
이전 설계에서 단일 인스턴스 구조를 유지하기 위해 인스턴스를 public subnet에 위치시켰습니다.
사용자의 키, 몸무게, 성별 등 개인 정보를 많이 사용하는 서비스이기 때문에 보안을 위해 인스턴스를 private subnet에 배치해 외부의 접근을 차단했습니다.
Reverse Proxy로 ALB를 선택해 요청을 Private Subnet의 인스턴스로 전달하는 구조로 변경했습니다.
이후 V3의 MAU에서 ALB에 인스턴스를 연결해 스케일업이 가능합니다.

## 컨테이너간 네트워크 설계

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

### 컨테이너 리소스 할당 계획

| 서비스 | CPU 제한 | Memory 예약 | Memory 제한 |
| --- | --- | --- | --- |
| Spring Boot | 0.8 vCPU | 700 MiB | 1,000 MiB |
| Next.js | 0.6 vCPU | 300 MiB | 600 MiB |
| OS 및 시스템 | 0.2 vCPU | 800 MiB | 1,000 MiB |
| 배포 버퍼 | 0.4 vCPU | - | 약 1,240 MiB |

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
- 결론: `{이미지 이름}{환경}{Git hash 앞 7자리}`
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

### **Self-hosted** (제외: **Harbor**, **Nexus** 등)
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

# 한계

## 최대 동시 사용자

- 인스턴스 타입에 따라 달라짐
    - spring 서버의 경우 c5.2xlarge(8 vCPU, 16 GiB)가 700 RPS 까지 버틴 것을 이전 개인 프로젝트에서 확인했습니다. 커뮤니티 서버의 기능을 토대로 테스트한 값이기에 SNS와 크게 다르지 않을 것이라 판단됩니다. 따라서 c4.large(2 vCPU, 3.75 GiB)를 사용하면 170RPS까지 견딜 수 있고 nextjs의 부하도 같이 견뎌야 하기 때문에 약 150 RPS를 견딜 수 있다고 가정하겠습니다.
        
        평균을 1이라 가정했을 때 피크타임을 2, 스파이크를 4라고 가정하면 저희 서비스는 대략 평균 37 RPS를 가지는 규모의 사용자를 버틸 수 있습니다. 이는 37만 MAU, 13만 DAU에 해당하는 수치입니다.
        
        따라서 저희 서비스에 c4.large(2vCPU, 3.75GiB)의 ec2를 사용하면 최대 37만의 월간 사용자수(MAU)를 버틸 수 있습니다. 
        

## 예상 장애 발생 지점

- 우선 모든 서버가 ec2 한대 있기 때문에 OOM, 호스트 다운 등의 문제가 생기면 모든 서버에 장애가 전파됩니다. 따라서 스파이크 시 2개 서버의 메모리 증가가 가장 가능성 높은 장애 발생 지점입니다.
- NextJS 서버의 경우 CSR이 아닌 SSR 방식으로 기능하므로 CSR보다는 CPU의 사용량이 뛸거라 예상됩니다. 하지만 화면의 수가 적고 캐싱을 적절히 활용한다면 이또한 크게 줄일 수 있다고 생각합니다.
- Spring의 경우 대부분의 로직이 CRUD작업이고 이미지의 처리는 브라우저와 s3를 사용하기 때문에 CPU의 사용률이 매우 적을 것으로 예상됩니다. 따라서 EC2의 cpu, ram의 성능 부족보단 RDS와 spring 서버의 커넥션에서 병목이 발생하고 이곳이 트래픽이 많아졌을 때의 장애 지점으로 예상됩니다.

## 대처 방안

- 각 서버를 여러 대의 ec2로 분리
    - 서버를 한 ec2에 두지 않고 각각 다른 ec2에 분리해서 띄우면 OOM 같이 host에서 발생하는 이슈를 해결할 수 있습니다.
- spring의 최대 커넥션 풀 상한 늘리기
    - spring의 기본 커넥션 풀은 10개, mysql은 151개이므로 mysql의 최대 연결 허용 숫자만큼 spring의 커넥션 풀을 늘리면 효과를 볼 수 있습니다.
    - 그러나 많이 늘린만큼 spring에서의 병목, 메모리 이슈가 생길 수 있으므로 주의해야합니다.
- RDS를 master - slave 구조로 변경
    - 읽기 작업은 slave로 쓰기 작업은 master로 요청해 각각 151개의 최대 연결 허용을 가능하게 하면 병목이 완화됩니다.
- 세션 저장소를 통해 캐싱
    - Redis와 같은 세션 저장소를 사용해 부하를 분산시키면 DB 단에서의 병목이 완화될 수 있습니다.

---
# 배포 절차
<details>
<summary>배포 절차</summary>

- CI/CD 파이프라인 변경 사항 + 이유(변경할때마다 업데이트)
- 기존 CI/CD 대비 변화

</details>