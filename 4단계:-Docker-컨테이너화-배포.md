# 목차
- [우리 서비스의 기준점과 시나리오](#우리-서비스의-기준점과-시나리오)
- [다이어그램](#다이어그램)
- [인프라 설명](#인프라-설명)
- [기술 구조 명세](#기술-구조-명세)
- [이미지 생성 및 관리 방안](#이미지-생성-및-관리-방안)
- [한계](#한계)

---
# 우리 서비스의 기준점과 시나리오
## 서비스 방향
SNS 레드 오션인 상황에서 유저가 불편함을 느낀다는 것은 경쟁사에게 고객을 빼앗긴다는 것입니다. SNS는 사용자 경험을 결정 짓는 속도가 중요합니다. 하지만 그중에서 피크 타임에 조회가 느려지거나 서버가 터지지 않게 인프라를 탄력적으로 구성하여 **꾸준한 조회 속도를 유지하는 게** 핵심입니다. 서비스는 죽어서는 안 됩니다.
## 기준점
- 성능(Latency): 지연 시간 감소를 위해 **Redis 캐싱 & CDN** 을 사용합니다. 투표 결과처럼 빈번한 조회는 DB가 아닌 Redis에서 처리하고, 이미지 등 정적 자원은 CDN(CloudFront)을 통해 사용자 근처에서 빠르게 전달합니다.
- 탄력성 (Elasticity): **Auto Scaling** 을 사용합니다. CPU/메모리 사용량이나 요청 수에 따라 컨테이너 개수가 자동으로 증감하도록 설정합니다. **특정 시간대에 미리 증감할 수 있는 인스턴스를 예약할 수 있습니다.**
- 가용성 (Availability): 로드밸런서(ALB)를 배치하고, **최소 2개 이상의 가용 영역(AZ)에 컨테이너를 분산 배치**하여 서버 한 대가 죽어도 서비스가 유지되도록 설계합니다.
## 시나리오
- 가정: 유저들은 외부 상황에 따라 투표 기능 및 조회를 특정 시간 대에 폭발적으로 사용.
- 상황: 출근길 유저들이 대중교통을 이용하는 시간을 떼울 때 '내 팔로워는, 팔로이는 어떤 옷을 입지?'라는 궁금증과 함께 SNS에 접속합니다.
- 이벤트 발생: 많은 팔로우를 가지고 있는 셀럽이 출근 시간에 게시물을 등록합니다. 평상시 대비 4배 이상의 트래픽 스파이크가 발생합니다.
- 인프라 동작
	- 일관된 Redis 조회 성능을 목표합니다. 투표 결과 및 패션 게시물 조회 요청은 레디스에 캐싱 된 데이터를 즉시 응답합니다. 트래픽이 몰리는 상황에서도 일관된 응답 속도를 유지합니다.
	- Auto Scaling을 사용합니다. 로드 밸런서가 트래픽 증가를 감지하고, 미리 정의된 도커 이미지 기반의 컨테이너를 추가로 띄워 부하를 분산합니다.

# 인프라 아키텍처 전환: 도입 배경 및 기술 선정 근거
결국 우리가 도커를 사용하는 이유는 관리 자원이 부족한 상황에서 **EC2라는 인프라를 더 효율적이고 안전하게 쓰기 위함**입니다. 이로써 우리 팀은 SNS 서비스의 트래픽 변동성에 유연하게 대응하고, 인프라 관리의 복잡성을 줄이며 **서비스 로직과 안정적인 성능 유지에만 집중**할 수 있습니다.
## 새로운 인스턴스 자원 및 환경 변경
클라우드 담당자가 세 명인 상황에서 개발 이외에 관리에 신경 쓰기에는 자원이 부족합니다. 각 서버의 라이브러리 버전이나 OS 설정 등 자원의 늘어나거나 변경 될 때마다 설정을 일일이 관리하는 것은 불가능에 가깝습니다.
**이유:** 컨테이너는 애플리케이션 실행에 필요한 모든 것을 yaml 파일 등으로 작성 되어 있는 내용에 기반하여만 동작하므로, 서버마다 수동으로 환경 설정을 할 필요가 없습니다.
## 무중단 배포 도입 및 모니터링
관리 자원이 부족한 상황에서 컨테이너 단위가 아닌 무중단 배포를 구현하고, 이를 관리하는 것은 어렵습니다.
배포 시 빅뱅 배포는 중단이 일어남으로써 서비스를 사용하고 있던 유저에게 불편함을 제공하고, 나아가 데이터 손실까지 유발합니다. 이때 저희는 서비스 신뢰성을 중요 시 하므로 무중단 배포를 도입합니다.
이를 도입하고 배포 하였을 때 해당 사항이 실제로 적용 되었는지 확인하기 위해선 프로세스 레벨에서 프로세스 이름이나 명령어, 포트 등으로 관리해야 합니다. 하지만 docker 및 docker compose로 관리하면 프로젝트 별로 쉽게 관리가 가능하고, 모니터링도 용이합니다.

# 다이어그램

![도커 다이어그램](https://github.com/user-attachments/assets/83f0a3d0-5a45-45df-b243-192f205a1b43)

# 인프라 설명

## 1. 서브넷 구성

우선 한 AZ에 천재지변을 포함한 사고가 발생할 때 모든 서비스가 종료되는 것을 방지하고자 멀티 AZ로 구성하였습니다. 각 AZ 별로 하나의 Public subnet, 2개의 Private subnet으로 구성하였고 DB와 서버는 모두 Private subnet에 배치했습니다. 모든 요소를 Public Subnet에 배치해 보안그룹을 통해 외부 접근을 차단할 수도 있지만 혹시 모를 해킹에 대비해 DB와 서버에 Public IP를 부여하지 않음으로서 외부에서의 직접적인 접근을 원천 차단하였습니다. 

## 2. Private Subnet 통신

저희 서비스는 카카오 소셜 로그인을 지원하기 때문에 spring 서버에서 카카오 Oauth 서버로 요청을 보내야 합니다. 또한 배포 시 ECR에 있는 이미지를 가져와야 하기 때문에 ECR과의 통신도 필요합니다.

### 1. Nat Gateway vs Nat Instance

Nat Gateway와 Nat Instance 모두 spring이 보내는 요청의 패킷에 출발지 IP, Port를 바꿔 요청지로 전달하는 역할을 합니다. 응답에 대해서도 사전에 저장한 spring 주소로 패킷을 다시 전달해주는 것입니다. 이 모든 기능은 커널단에서 처리 가능하기 때문에 별도의 프로그램 설치 없이 ec2자체의 커널만으로 수행이 가능합니다. 

차이는 요금과 가용성에 있습니다. 아래는 요금을 정리한 것입니다.

Nat Gateway : EIP 요금 + 시간당 요금(0.054/h) + 데이터 처리 요금(0.054/gb) + 데이터 전송 요금

Nat Instance : EIP 요금 + ec2 시간당 요금 + 데이터 전송 요금

Nat Gateway는 데이터 처리 요금이 더 붙습니다. 하지만 aws 문서에 따르면 이중화 방식으로 구현하여 고가용성을 보장한다고 되어 있습니다. 

oauth 인증은 로그인과 관련이 있습니다. 로그인은 반드시 고가용성을 보장해야 하는 부분이기 때문에 예상되는 요청에 맞는 스펙의 ec2를 고르고 구현하는 것에 큰 이점이 없다고 느껴 Nat Gateway를 사용하였습니다.  

### 2. ECR Image

ECR에 저장된 Image를 가져오기 위해서는 별도의 통로가 필요합니다. Nat Gateway를 사용하기 때문에 이를 통해 나갈수도 있지만 별도의 VPC Endpoint를 열면 그곳을 통해 이미지를 가져올 수 있습니다. 

ECR Image는 실제로 S3에 저장되어 있기 때문에 총 3개의 엔드포인트(ecr 관련 2개, s3 관련 1개)를 열어야 합니다.

ECR 관련 엔드포인트는 시간당 요금(0.013/h) + 데이터 처리 요금(0.01/gb)이 붙습니다. 

Nat Gateway와 비교해서 별도의 시간당 요금이 더 붙을 수 있지만 데이터 처리 요금은 20% 수준이고 외부 망을 타지 않기 때문에 보안적으로 더 우수합니다. 

따라서 ECR Image는 엔드포인트를 열어 가져오는 방식을 선택하였습니다. 

### 3. SSM

DB와 Redis, 그리고 모든 서버가 Private Subnet에 있어 직접적인 접근이 어렵습니다. 이를 해결하기 위해 SSM을 사용하였습니다. SSM은 AWS가 제공하는 서비스로 Private Subnet에 위치한 인스턴스에 Endpoint를 통한 콘솔로의 접근을 허용해줍니다. 

바스티온 호스트는 Public Subnet에 위치하기 때문에 SSM이 보안적으로 더 우수하다고 생각합니다.

## 3. 컨테이너 구성

MySQL RDS를 제외한 Spring, Nextjs, Redis 서버를 모두 도커 컨테이너로 구성하였습니다. 

우선 Spring, Nextjs 서버의 경우 피크, 스파이크 타임을 대비하여 Auto Scaling Group으로 설정하여 운영의 안정성과 효율성을 보장했습니다. 하지만 이런 방식의 ASG는 EC2 자체를 띄워야 하기 때문에 서버의 가동에 시간이 걸립니다. 따라서 SNS가 가지는 트래픽 패턴을 분석해 병목이 일어날 시간대(출퇴근시간, 저녁 이후 시간대)를 예상해 특정 시간대에만 EC2를 늘리는 방식으로 운영할 것입니다. 

Reids의 경우 클러스터로 구성하였습니다. SNS 서비스는 조회가 압도적으로 많은 서비스이기 때문에 다른 어떤 서비스보다 조회 속도가 빨라야 합니다. 따라서 저희는 Redis Cluster를 직접 ec2로 구현해 단일인스턴스의 레디스보다 캐싱의 양은 많게 그리고 운영 안정성은 더 높게 설계하였습니다. 

MySQL이 경우 RDS를 사용하였습니다. RDS는 자동백업, 메트릭을 보장해주고 이후 Master - Slave 구조의 변환이 쉬운 것이 장점입니다. 따라서 규모가 커졌을 때 데이터를 옮기는 것보다 처음부터 확장 가능한 구조로 설계하는 것이 좋다고 판단했습니다. 

## 4. S3와 CDN

저희 서비스는 이미지의 저장과 조회가 다른 서비스에 비해 압도적으로 많습니다. 인피니티 스크롤 시 20개의 이미지를 계속 불러와야 하며 프로필과 게시물 상세 조회까지 지원해야 합니다. 따라서 S3만으로는 조회의 수요를 감당하기 어렵다고 생각했습니다. 한국의 S3 엔드포인트는 한 곳이기 때문에 트래픽의 병목이 발생할 수 있습니다. 따라서 Cloudfront를 도입해 10개의 엣지로 트래픽을 나누고 사전에 캐싱된 값을 사용하는 것이 유리하다고 생각합니다. 

## 5. Cloud Watch

별도의 로깅, 모니터링 툴을 띄우지 않고 CloudWatch를 통해 중앙화 된 관측 시스템을 구현하였습니다. CloudWatch를 사용하면 ASG로 띄워지는 서버에 별도의 프로그램 설치 없이 모니터링이 가능합니다. 따라서 운영 편의성을 위해 Cloudwatch를 사용하였습니다. 

## 6. 월간 예상 비용

EC2(10개) -  Spring (2), NextJS (2), Redis Cluster(6) ⇒ t2.small 기준  180USD

Nat Gateway(2개) - 77USD

ECR Endpoint(2개) - 18USD

RDS(1개 - 샌드박스 모델) - 11USD

ALB - 16USD

총합 - 302USD (44만원)

(S3와 Cloudfront는 시간당 과금이 없기 때문에 포함하지 않았습니다)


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

- 기존의 단일 인스턴스 구성에서 멀티인스턴스 구조로 변경했습니다. 서비스의 탄력성을 위해 Auto scaling을 적용했습니다. 피크시간에 작은 인스턴스로 빠르게 인스턴스를 추가 배포할 수 있도록 경량 베이스 이미지를 선택했습니다.
- 경량 베이스 이미지를 사용하기 위해 os가 없는 베이스 이미지를 사용하는 경우 수동 롤백 등 개발자의 작업이 어려워진다는 단점이 있어 최소한의 os가 존재하는 베이스 이미지로 선정했습니다.  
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

### 3. 환경 변수 관리
기존 CD 설계에서의 환경변수 관리 방식을 유지합니다.  
[3단계: CD 파이프라인 구축](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/3%EB%8B%A8%EA%B3%84:-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)

AWS Secret Manager 사용 + ec2 런타임에 시크릿 값 주입
- CICD의 서버에도 그리고 ec2 서버에도 시크릿 값이 저장되지 않습니다. AWS Secret Manager를 사용하고 ec2에서는 런타임에 환경변수로 시크릿값을 주입하기 때문에 시크릿 값이 메모리에만 올라가고 디스크에는 저장되지 않습니다. 따라서 저희는 가장 안전한 해당 방식으로 설계를 하였습니다.

### 4. 컨테이너 리소스 할당 계획

서비스별로 인스턴스를 분리했습니다. 따라서 각 인스턴스마다 OS와 컨테이너에 리소스를 할당해 사용합니다.  
Spring Boot와 Next.js 모두 컴퓨팅 최적화 기능을 하지 않기 때문에 **t3.small** 인스턴스를 사용합니다. 작은 인스턴스를 Auto scaling으로 여러개 사용해 대역폭을 유지하여 속도와 가용성 문제 발생을 줄입니다.  

|  | CPU | Memory |
|----|--|--|
| Spring Boot | 1.5 vCPU | 1,400 MiB |
| OS | 0.5 vCPU | 600 MiB |
| 총합 | 2.0 vCPU | 2,000 MiB |

|  | CPU | Memory |
|----|--|--|
| Next.js | 1.5 vCPU | 1,400 MiB |
| OS | 0.5 vCPU | 600 MiB |
| 총합 | 2.0 vCPU | 2,000 MiB |

작은 인스턴스 여러개라는 구조를 위해 배포 방식을 변경합니다. 기존 단일 인스턴스 내 블루-그린 배포의 경우 인스턴스에 새 버전의 컨테이너 생성을 위한 리소스를 추가로 할당해둬야합니다. 실제 트래픽 환경에서 검증이 가능한 Canary 배포 방식으로 인스턴스 스케일업 없이 사용 가능하게 설계했습니다.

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
<summary>CI/CD: Build and Push Workflow 상세 코드</summary>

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

# 한계
## 쓰기 부하
이번 설계 구조에서 쓰기 부하가 한계가 될 수 있습니다.  
서비스 특성상 읽기가 쓰기보다 훨씬 많은 부하가 생깁니다. 따라서 이번 설계에서는 읽기 부하는 최소한으로 만드는 방법에 집중해 CDN과 캐시를 사용하는 방법을 채택했습니다.  
그러나 사용자 수가 증가하면 쓰기 부하도 병목이 될 수 있습니다. 피드 작성 시 약 5개의 쿼리가 발생하며, 이 부하는 하나의 DB(RDB)에 집중됩니다.  
현재의 설계에서는 이 쓰기 부하 문제를 해결하기 위해 Redis로 비동기로 처리해, 사용자 응답 속도 개선의 방향을 선택했습니다. 그러나 이 방법은 사용자 경험 향상에 도움을 주지만, Redis 장애 시 데이터 유실 위험과 근본적인 MySQL 쓰기 병목을 해결하지 못합니다.  

### 해결방안
쓰기 부하 해결을 위해서는  

1. 도메인별 DB 분리 (수직 분할)
2. 각 도메인 내 샤딩 (수평 분할)

이 두 단계를 통해 쓰기 부하를 분산할 수 있습니다.  

---
# 배포 절차
<details>
<summary>배포 절차</summary>

- CI/CD 파이프라인 변경 사항 + 이유(변경할때마다 업데이트)
- 기존 CI/CD 대비 변화

</details>