# 빅뱅 배포 가정 상황
## 서비스 MAU 및 DAU 설정

분류 | 수 (단위: 명)
-- | --
MAU | 100
DAU | 30

<h2>MAU(Monthly Active User)</h2>
<p>MAU란 한 달(30일 기준) 동안 서비스에 접속한 중복 되지 않는 사용자 수입니다. 활성 사용자(Active User)란 특정 액션을 취한 고유 사용자입니다. 저희는 활성 사용자를 회원가입 액션을 취한 유저로 정의했습니다.</p>
<p>v1의 MAU는 카카오테크 부트캠프 3기 총 인원인 113명 기준입니다(2026.01.06 오후 10시 팀 프로젝트 명단 참고).</p>
<p>처음 약 150명으로 시작하여 3개월이 지난 지금 113명이니, 지금까지 약 37명 퇴소 하였습니다. 한 달 마다 평균 약 12명의 인원 수가 변경 되므로 이를 고려하여 100명으로 진행합니다.(현재 인원 113명의 약 90%)</p>
<h2>DAU(Daily Active User)</h2>
<blockquote>
<p>Social products in the early stages of growth tend to have a relatively small DAU/MAU, perhaps 30 percent. (<strong>Measuring product health by Data Science Team, STICKINESS METRICS)</strong></p>
</blockquote>
<p>캘리포니아주 실리콘밸리를 거점으로 활동하는 벤처 투자 기업 중 하나인 <strong>세콰이어 캐피탈</strong>에 따르면 ‘성장 초기의 소셜 서비스’는 DAU/MAU의 비율이 약 30%라고 합니다. 때문에 우리 서비스를 성장 초기의 소셜 서비스라고 가정하여 DAU를 30명으로 설정합니다.</p>
<p><a href="https://articles.sequoiacap.com/measuring-product-health">https://articles.sequoiacap.com/measuring-product-health</a></p>
<p>참고로 페이스 북의 2019~2021년 DAU/MAU 평균이 약 66%입니다.</p>
<p><a href="https://www.wallstreetprep.com/knowledge/dau-mau-ratio/">https://www.wallstreetprep.com/knowledge/dau-mau-ratio/</a></p>
<h2>시나리오 가정</h2>
<ul>
<li>유저는 아침, 점심, 저녁 식사 시간과 자기 전, 총 4 번 서비스에 접속한다.</li>
<li>접속할 때마다 관심 있는 게시물 5개를 조회한다.</li>
<li>결론적으로 1인 당 하루 게시물 상세 조회를 20번 한다고 가정합니다.</li>
<li>기능</li>
</ul>

기능 | 1인 당 요청 수/일 | 요청수(건/일) | 평균 RPS
-- | -- | -- | --
회원가입 | - (월 100건) | 3.33 | 0.0000386
검색 | 5 | 150 | 0.0017361
게시물 작성 | 0.2 | 6 | 0.0000694
무한 스크롤(게시물 목록 조회) | 20 | 600 | 0.0069444
프로필 수정 | 0.05 | 1.5 | 0.0000174


<ul>
<li>1인 당 요청 수/일: 활성 사용자(DAU) 1명이 하루 평균 해당 기능을 몇 번 사용하는지에 대해 가정한 수치</li>
<li>요청수(건/일): 우리 서비스 전체에서 하루 동안 발생하는 해당 기능의 총 호출 횟수 (DAU * 1인 당 요청 수/일)</li>
<li>평균 RPS: 서버가 1초당 평균적으로 감당해야 할 트래픽 부하(요청수(건/일)÷86,400초(24시간))</li>
</ul>
<h3>게시물 작성</h3>
<p>일반적인 서비스의 읽기와 쓰기의 비율은 다음과 같습니다.</p>
<blockquote>
<p>Read : Write = 100 : 1</p>
</blockquote>
<p>피드 상세 조회를 20이기 때문에 게시물 상세 조회는 0.2로 가정합니다.</p>
<h3>검색</h3>
<p>피드 조회(20) 대비 검색(5)은 <strong>4:1 비율</strong>을 갖는 경향이 있으므로 검색을 5로 가정합니다. 동일하게 쓰기와 읽기의 비율은 100:1이므로 프로필 수정은 0.05로 가정합니다.</p>
<!-- notionvc: 87f6dc37-e03e-4fab-bbf9-dc297e878378 -->

<h2>Executive Summary</h2>
<p>본 보고서는 K6 부하 테스트를 통해 식별한 서비스의 최대 수용 인원을 분석합니다.</p>
<h3>핵심 결론</h3>
<p><strong>서비스 최대 수용 인원: 2,296명 (동시 접속자 기준)</strong></p>
<ul>
<li><strong>Break Point VU</strong>: 2,300</li>
<li><strong>안전 마진 적용</strong>: 2,296명 (99.8% 수준)</li>
<li><strong>병목 원인</strong>: CPU (2 vCPU 한계)</li>
<li><strong>신뢰도</strong>: 높음 (실제 테스트 기반)</li>
</ul>
<hr>
<h2>1. 테스트 개요</h2>
<p><strong>왜 CPU가 병목인가?</strong></p>
<pre><code>t3.medium: 2 vCPU

2개의 CPU 코어로 처리해야 할 것:
1. Nginx (리버스 프록시, 경량)
2. Spring Boot
   - Tomcat 200 스레드
   - JVM GC
   - 비즈니스 로직
3. Next.js (Node.js 서버)
4. MySQL (데이터베이스)
5. OS 오버헤드

→ 2 vCPU가 모든 것을 처리하기에 부족

</code></pre>
<h3>1.1 테스트 환경</h3>

항목 | 사양
-- | --
인스턴스 타입 | AWS EC2 t3.medium
vCPU | 2 코어
메모리 | 4GB RAM
OS | Amazon Linux 2023
애플리케이션 | Spring Boot 3.2.1 + Next.js 14.2
데이터베이스 | MySQL 8.4 (동일 인스턴스)
네트워크 | Nginx 리버스 프록시


<hr>
<h3>2.2 Break Point 식별 근거</h3>
<h3>근거 1: CPU 포화 상태 확인</h3>
<pre><code>VU 2,300 도달 시점:
- CPU 사용률: 80% 돌파 후 80-100% 왔다갔다
- Context Switching 증가
- OS 스케줄링 지연 발생

</code></pre>
<p><strong>관찰 사실</strong>:</p>
<ul>
<li>VU 2,000까지: CPU 70-80% (여유 있음)</li>
<li>VU 2,300부터: CPU 80-100% (포화)</li>
<li>VU 2,500 이상: CPU 100% 고정 (한계 도달)</li>
</ul>
<p><strong>결론</strong>: VU 2,300이 CPU 병목의 시작점</p>
<!-- notionvc: 20d9186e-5042-48fc-9c66-fa05341ec822 -->


## AWS 사용 이유

<img width="847" height="629" alt="Image" src="https://github.com/user-attachments/assets/8b0c1d89-16eb-403a-9071-32f7560535a8" />

클라우드 사용 동향

https://www.srgresearch.com/articles/cloud-market-share-trends-big-three-together-hold-63-while-oracle-and-the-neoclouds-inch-higher

위 사진은 20년 하반기부터 25년 3분기까지의 클라우드 플랫폼 사용 동향입니다. 저희는 다음과 같은 이유로 AWS를 선택하였습니다.

**2020년 Q4부터 2025년 Q3까지의 시장 점유율 추이**를 분석한 결과, 우리 팀은 프로젝트의 안정성과 확장성, 그리고 기술적 생태계를 고려하여 AWS를 메인 인프라로 선택하였습니다.

---

### 1. 왜 AWS인가?

**"시장 점유율 1위가 증명하는 압도적인 안정성과 가장 거대한 커뮤니티 생태계 때문입니다."**
그래프에서 보듯 AWS는 5년이 넘는 기간 동안 약 **30% 이상의 점유율을 유지하며 부동의 1위**를 지키고 있습니다. 이는 단순한 숫자를 넘어, 문제 발생 시 해결할 수 있는 **레퍼런스가 가장 풍부**하고, 현업에서 가장 많이 요구되는 기술 스택임을 의미합니다.

---

### 2. 클라우드 서비스별 비교

구분 | AWS (선택) | Google Cloud (GCP)
-- | -- | --
장점 | 가장 많은 서비스 라인업, 압도적인 레퍼런스 양, 커뮤니티 지원 | 데이터 분석, AI 및 Kubernetes(GKE)에 강점
단점 | 설정 옵션이 너무 많아 초기 학습 곡선이 존재함 | 타사 대비 데이터 센터 리전 수가 적을 수 있음
결론 | 범용성과 레퍼런스 확보에 최적 | 특정 기술(AI/ML) 특화 프로젝트에 적합

### 3. 우리 팀이 AWS를 사용하는 상세 이유</h3>
<ol>
<li><strong>현업 요구사항과의 일치:</strong>
<ul>
<li>클라우드 엔지니어로 성장하고자 하는 팀원들에게 AWS 활용 능력은 시장에서 가장 가치 있는 역량입니다.</li>
</ul>
</li>
<li><strong>팀원 모집 용이:</strong>
<ul>
<li>AWS가 시장 점유율을 많이 차지하는 서비스이기 때문에 이후 서비스가 잘 되어서 추가 팀원이 필요할 시 사람을 구하기가 비교적 가장 쉽습니다.</li>
</ul>
</li>
</ol>
<hr>

# AWS, GCP, Azure 비교

## Cloud 요구사항

현재 저희는 한 대의 인스턴스를 사용해 Nginx, Spring, Nextjs,, Mysql을 띄워 서비스를 배포할 계획입니다. 우선 인스턴스를 한 대 띄울 수 있다고 가정하면 세부 서버들은 인스턴스에 접속해 진행하므로 플랫폼에 따라 큰 차이가 없다고 판단했습니다. 

따라서 아래와 같은 기준으로 비교분석 후 클라우드 플랫폼(AWS, GCP, Azure)을 선정하였습니다.

- 인스턴스를 띄우는 방법
- 가격
- 확장성

### 1. 인스턴스를 띄우는 방법

우선 인스턴스를 띄우기 위해선 아래 4가지 조건이 필요합니다. 

1. 인스턴스 스펙 선택
2. OS 선택
3. 보안그룹 선택
4. 키페어 선택

따라서 위 4가지 조건으로 각 플랫폼을 비교하였습니다. 

|  | AWS | GCP | Azure |
| --- | --- | --- | --- |
| 인스턴스 스펙 선택 | **Instance type** 섹션 → t3.small 같은 타입 선택 | **Machine configuration** → machine type 선택 | **Basics 탭 → Instance details**에서 **Size** 선택 |
| OS 선택 | 생성 마법사에서 AMI 선택 | **OS and storage** → **Change** → Public images에서 Ubuntu 등 선택 | **Basics 탭 → Instance details**에서 **Image**(예: Ubuntu Server 22.04 LTS) 선택 |
| 보안그룹 선택 | **Network settings** 섹션 펼치기 → (보통 “Edit”/편집) | Create instance 화면에서 **Networking** 섹션 → 방화벽/네트워크 관련 설정 | **Basics 탭 → Inbound port rules**에서 **SSH(22), HTTP(80)** 등 선택 |
| 키페어 선택 | **Key pair (login)** 섹션 → **기존 키페어 선택** 또는 **Create new key pair** | **GCP가 SSH 키를 대신 생성/관리**해줘서 “키페어 선택”이 필수는 아님 | Basics 탭 → Administrator account |

3가지 플랫폼 모두 콘솔에서 구성이 가능하였으며 이름은 조금씩 다르지만 구성은 같기 때문에 플랫폼 별 큰 차이가 없었습니다. 

### 2. 가격

2vCPU, 4GiB ram의 인스턴스를 한 달간 5GiB의 디스크, 하나의 공인 IP 그리고 월간 200GB의 네트워크 전송이 있다고 가정하고 계산했습니다. 

(위 수치들은 저희 앞서 계산한 MAU, DAU, RPS를 기반으로 가정하였습니다.)

각 플랫폼 별 비용

|  | AWS | GCP | Azure |
| --- | --- | --- | --- |
| 인스턴스 비용 | **$0.052/hr**  | **$0.043/hr** | **$0.052/hr**  |
| 디스크 | gp3 **$0.096/GB-month** | pd-balanced $0.10/GiB-month | **hr** (≈ **$0.10/GiB-month**)**크기(티어) 기준** + **시간당 과금** |
| 네트워크 | **월 100GB 무료**(DTO) + 이후 지역별 과금 | (Premium Tier) **~$0.19/GiB(0 ~ 1TiB)** | Zone 1 기준 0~10TB $0.087/GB |
| 공인 IPv4 | $0.005/hr | $0.005/hr | $0.004/hr |


아래는 위 표를 이용해 저희 서비스의 한 달 간 예상 운영 비용을 계산한 표입니다. 

|  | AWS (EC2 + EBS) | GCP (Compute Engine + PD) | Azure (VM + Managed Disk) |
| --- | --- | --- | --- |
| 인스턴스(730h) | 0.052/h × 730 = **37.96** | 0.043/h × 730 = **31.39** | 0.052/h × 730 = **37.96** |
| SSD 디스크 | gp3 **0.091/GB-month** × 5GB = **0.46** | pd-ssd **0.221/GB-month**, **최소 10GB** → 0.221×10= **2.21** | 5GB면 E2(8GiB)로 잡아 **0.90/월** |
| 네트워크 | **100GB free** 가정 + 나머지 100GB × 0.09 = **9.00** | **$0.14/GiB**로 계산 → 186.26GiB × 0.14 = **26.08** | **첫 100GB 무료**, 다음 100GB × **0.11/GB** = **11.00** |
| 공인 IPv4(730h) | 0.005/h × 730 = **3.65** | 0.005/h × 730 = **3.65** | 0.004/h × 730 = **2.92** |
| 합계 | 51.07 USD /월 | 63.33 USD /월 | 52.78 USD /월 |

에상 비용으로는 AWS가 가장 저렴하고 이후 Azure와 GCP 순으로 예상됩니다.

### 3. 확장성

이후 서비스가 커질경우 요구사항이 늘어나기 때문에 이 또한 플랫폼 선정 기준에 추가하였습니다. 비교 서비스로는 ALB와 정적 파일 저장소, CDN을 선정하였습니다. 

(이후 추가적인 k8s나 ASG, IAM과 같은 권한 서비스도 필요할 수 있지만 현재로서 필수적이지 않다고 판단하여 비교하지 않았습니다.)

|  | AWS | GCP | Azure |
| --- | --- | --- | --- |
| ALB | Application Load Balancer (ALB) | External Application Load Balancer(HTTP(S) Load Balancer) | **Application Gateway**(리전 단) + (글로벌/엣지까지 포함하려면) **Azure Front Door** |
| 정적 파일 저장소 | S3 | Cloud Storage | Blob Storage / Storage Account(Static website 포함) |
| CDN | CloudFront | Cloud CDN | Azure Front Door |

AWS의 경우 ALB와 S3, CloudFront가 독립되어 있어 조합이 자유롭지만 익숙하지 않을 경우 연결이 어려울 수 있다는 단점이 있습니다. 이와 반대로 GCP의 Cloud CDN은 설정에서 체크하는 형식으로 사용할 수 있기에 적용하기 쉽다는 장점이 있습니다. 또한 Azure의 Front Door는 CDN과 글로벌 L7 라우팅을 통합할 수 있어 한번에 적용하기 편하다는 장점이 있습니다.

### 결론
팀원들의 기술 스펙과 서버 운영비 그리고 앞으로의 확장성(eks, s3, cdn, alb 등등)을 고려했을 때 가장 익숙한 aws가 적합하다고 생각합니다. 

# 수작업 배포 아키텍처 다이어그램
<img width="1166" height="572" alt="빅뱅배포 drawio (1)" src="https://github.com/user-attachments/assets/efb2bd2c-cd7a-45ea-b8b0-4f272a10e086" />

# 배포 절차 설명서
(해당 문서에서 정리한 모든 명령어는 직접 검증 완료한 명령어 입니다.)

배포 전에 사전으로 준비해야 하는 요소들은 다음과 같습니다. 

1. nginx 설치 및 conf 파일 수정(리버스 프록시와 tls 설정)
2. jdk 설치
3. node 설치
4. mysql 설치 및 database 세팅

Amazon linux 기준 해당 요소들을 설치할 수 있는 명령어를 정리했습니다.

(왜 Amazon linux 인가)

- Amazon linux는 AWS가 ec2에서 쓰라고 만든 배포판이기 때문에 안정/보안/고성능 환경을 목표로 설계되어 있습니다. 이후 AWS가 지속적으로 보안, 유지보수 업데이트를 제공하기 때문에 ec2에서는 amazon linux가 최고의 선택이라고 생각합니다.
- SSM Agent, AWS CLI 등 AWS 서비스를 사용하기 위해 반드시 필요한 요소들이 기본으로 설치되어 있습니다. 이는 개발 편의성을 높여주고 생산력을 증대시켜줍니다.

## 사전 준비

<details>
<summary>펼치기</summary>


### JDK 설치
- 빌드 /툴도 필요한 경우
```
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-devel
java -version
javac -version
```
- 런타임만 필요한 경우
```
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless
java -version
```
### mysql 설치
```
sudo dnf update -y

# 1) MySQL 공식 repo 설정 RPM 설치 (EL9용)
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el9-2.noarch.rpm

# 2) (권장) MySQL GPG 키 import
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023

# 3) ★ AL2023에서 자주 나는 문제 해결:
#    repo 파일의 el/$releasever 를 el/9 로 고정 (404 방지)
sudo sed -i 's|el/\$releasever|el/9|g' /etc/yum.repos.d/mysql*.repo

# 4) 메타데이터 갱신
sudo dnf clean all
sudo dnf makecache --refresh

# 5) MySQL 서버 설치
sudo dnf install -y mysql-community-server

# 6) 부팅 자동 시작 + 즉시 시작
sudo systemctl enable --now mysqld
sudo systemctl status mysqld --no-pager

# 7) 초기 root 임시 비밀번호 확인
sudo grep 'temporary password' /var/log/mysqld.log
```

> 이후 비밀번호 재설정 필요

### Node 설치
```
sudo dnf update -y
sudo dnf install -y nodejs22 nodejs22-npm

# 버전 확인 (네임스페이스 실행파일)
node-22 -v
npm-22 -v
```
### nginx 설치
```
sudo dnf update -y
#nginx 설치
sudo dnf install -y nginx

#부팅 시 자동 시작
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

conf 파일 수정 (각 서버로 라우팅)
```
sudo tee /etc/nginx/conf.d/app.conf >/dev/null <<'EOF'
# /api/ -> Spring(8080), 그 외 -> Next(3000)

upstream spring_backend {
    server 127.0.0.1:8080;
}

upstream next_backend {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name ktb-rian.com;  

    # 공통 프록시 헤더
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # /api/ 요청은 Spring으로
    location /api/ {
        proxy_pass http://spring_backend;
        proxy_http_version 1.1;
        proxy_read_timeout 60s;
    }

    # 그 외는 Next로
    location / {
        proxy_pass http://next_backend;
        proxy_http_version 1.1;

        # WebSocket/HMR 대응 (Next dev/일부 기능)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 60s;
    }
}
EOF
```

설정 문법 검사 → 리로드
```
sudo nginx -t
sudo systemctl reload nginx
```

certbot 설치
```
sudo dnf update -y
sudo dnf install -y python3 python3-devel augeas-libs gcc

sudo python3 -m venv /opt/certbot
sudo /opt/certbot/bin/pip install --upgrade pip
sudo /opt/certbot/bin/pip install certbot certbot-nginx

sudo ln -sf /opt/certbot/bin/certbot /usr/bin/certbot
certbot --version
```

인증서 발급 + nginx에 https 자동 적용
```
sudo certbot --nginx -d ktb-rian.com --redirect
```

자동 갱신
```
sudo certbot renew --dry-run
```

</details>

## 수작업 배포 요소
저희 서비스는 spring과 nextjs 두 개의 서버를 필요로 하므로 해당 서버들의 구체적인 배포과정을 명령어와 함께 정리했습니다. 

공통적인 순서는 아래와 같습니다.

로컬 빌드 → 빌드 결과물 ec2 전달 → ec2에서 배포

로컬과 ec2 별도로 스크립트를 작성하여 CI/CD를 스크립트 명령어 한줄로 실행하게 만들었습니다.

## Spring

1. CI : 로컬(spring 빌드 → ec2로 전달)

    <details>
    <summary>펼치기</summary>
    
    ```yaml
    set -euo pipefail
    
    PROJECT_DIR="/Users/haseonghun/Desktop/bigbang_spring"
    PEM="/Users/haseonghun/Desktop/community.pem"
    REMOTE_USER="ec2-user"
    REMOTE_HOST="ktb-rian.com"
    REMOTE_DIR="/home/ec2-user/spring"
    
    echo "1) cd: $PROJECT_DIR"
    cd "$PROJECT_DIR"
    
    echo "2) build: ./gradlew clean build"
    ./gradlew clean build
    
    echo "3) scp jar -> $REMOTE_USER@$REMOTE_HOST:$REMOTE_DIR"
    scp -i "$PEM" build/libs/*.jar "${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}"
    
    echo "✅ done"
    
    ```
</details>
    
2. CD : ec2(기존 프로세스 내리기 → 새로 작성된 .jar 파일 배포)

    <details>
    <summary>펼치기</summary>
    
    ```yaml
    set -euo pipefail
    
    PORT=8080
    APP_DIR="/home/ec2-user/spring"
    JAR_NAME="bigbang_spring-0.0.1-SNAPSHOT.jar"
    LOG_FILE="spring.log"
    PID_FILE="spring.pid"
    
    echo "== 1) Find PID listening on :${PORT} =="
    
    # ss 출력에서 pid=XXXX 뽑기 (없으면 빈 값)
    PID="$(sudo ss -ltnp 2>/dev/null | grep ":${PORT} " | sed -n 's/.*pid=\([0-9]\+\).*/\1/p' | head -n 1 || true)"
    
    if [[ -n "${PID}" ]]; then
      echo "Found PID: ${PID} (killing...)"
    
      # 2) graceful stop
      sudo kill "${PID}" || true
    
      # 종료 대기 (최대 20초)
      for i in {1..20}; do
        if sudo kill -0 "${PID}" 2>/dev/null; then
          sleep 1
        else
          echo "Process stopped."
          break
        fi
      done
    
      # 아직 살아있으면 강제 종료
      if sudo kill -0 "${PID}" 2>/dev/null; then
        echo "Still running -> force kill -9"
        sudo kill -9 "${PID}" || true
      fi
    else
      echo "No process is listening on :${PORT} (skip kill)"
    fi
    
    echo "== 3) cd to app dir: ${APP_DIR} =="
    cd "${APP_DIR}"
    
    echo "== 4) Start new server (nohup) =="
    if [[ ! -f "${JAR_NAME}" ]]; then
      echo "ERROR: JAR not found: ${APP_DIR}/${JAR_NAME}"
      echo "Current files:"
      ls -al
      exit 1
    fi
    
    # 기존 로그는 유지하고 싶으면 아래 rm 줄 주석 처리하면 됨
    # rm -f "${LOG_FILE}"
    
    nohup java -jar "${JAR_NAME}" > "${LOG_FILE}" 2>&1 &
    NEW_PID=$!
    echo "${NEW_PID}" > "${PID_FILE}"
    
    echo "✅ Started. PID=${NEW_PID}"
    echo "LOG: tail -f ${APP_DIR}/${LOG_FILE}"
    ```

</details>

## Nextjs

1. CI : 로컬(next 빌드 →압축 → ec2로 전달)
    <details>
    <summary>펼치기</summary>
    
    ```yaml
    set -euo pipefail
    
    PROJECT_DIR="/Users/haseonghun/Desktop/bigbang_nextjs"
    BASE_DIR="/Users/haseonghun/Desktop"
    ARCHIVE_NAME="bigbang_nextjs.tgz"
    
    PEM="/Users/haseonghun/Desktop/community.pem"
    REMOTE_USER="ec2-user"
    REMOTE_HOST="ktb-rian.com"
    REMOTE_PATH="/home/ec2-user/nextjs.tgz"
    
    echo "1) cd: $PROJECT_DIR"
    cd "$PROJECT_DIR"
    
    echo "2) build: npm run build"
    npm run build
    
    echo "3) archive: $ARCHIVE_NAME"
    cd "$BASE_DIR"
    rm -f "$ARCHIVE_NAME"
    tar czf "$ARCHIVE_NAME" bigbang_nextjs
    
    echo "4) scp -> $REMOTE_USER@$REMOTE_HOST:$REMOTE_PATH"
    scp -i "$PEM" "$ARCHIVE_NAME" "${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_PATH}"
    
    echo "✅ done"
    ```
    </details>
   
    
2. CD : ec2(압축 해제 → 기존 프로세스 내리기 → nextjs 배포)

    <details>
    <summary>펼치기</summary>
    
    ```yaml
    set -euo pipefail
    
    PORT=3000
    ARCHIVE="/home/ec2-user/nextjs.tgz"
    APP_DIR="/home/ec2-user/nextjs"
    LOG_FILE="node.log"
    PID_FILE="next.pid"
    
    echo "== 1) Extract: ${ARCHIVE} -> ${APP_DIR} =="
    
    if [[ ! -f "${ARCHIVE}" ]]; then
      echo "ERROR: archive not found: ${ARCHIVE}"
      exit 1
    fi
    
    mkdir -p "${APP_DIR}"
    tar xzf "${ARCHIVE}" -C "${APP_DIR}" --strip-components=1
    
    echo "== 2) Find PID listening on :${PORT} =="
    
    PID="$(sudo ss -ltnp 2>/dev/null | grep ":${PORT} " | sed -n 's/.*pid=\([0-9]\+\).*/\1/p' | head -n 1 || true)"
    
    if [[ -n "${PID}" ]]; then
      echo "Found PID: ${PID} (killing...)"
      sudo kill "${PID}" || true
    
      # 종료 대기 (최대 20초)
      for i in {1..20}; do
        if sudo kill -0 "${PID}" 2>/dev/null; then
          sleep 1
        else
          echo "Process stopped."
          break
        fi
      done
    
      # 아직 살아있으면 강제 종료
      if sudo kill -0 "${PID}" 2>/dev/null; then
        echo "Still running -> force kill -9"
        sudo kill -9 "${PID}" || true
      fi
    else
      echo "No process is listening on :${PORT} (skip kill)"
    fi
    
    echo "== 3) cd to app dir: ${APP_DIR} =="
    cd "${APP_DIR}"
    
    # package.json 존재 확인
    if [[ ! -f "package.json" ]]; then
      echo "ERROR: package.json not found in ${APP_DIR}"
      echo "Current files:"
      ls -al
      exit 1
    fi
    
    echo "== 4) Start Next.js (nohup) =="
    nohup npm run start > "${LOG_FILE}" 2>&1 &
    NEW_PID=$!
    echo "${NEW_PID}" > "${PID_FILE}"
    
    echo "✅ Started. PID=${NEW_PID}"
    echo "LOG: tail -f ${APP_DIR}/${LOG_FILE}"
    ```
    
    </details>

# 롤백 시나리오

## 롤백 상황

1. 기능 이슈
    
    테스트는 통과했지만 운영에서만 나타나는 경우
    
    - 캐시/세션/쿠키 정책 차이로 로그인 루프, CORS, SameSite 문제 발생
    - 특정 브라우저/기기에서만 화면 깨짐
2. 리소스 이슈
    
    부하테스트와 별개로 운영 트래픽이 달라서 생기는 경우
    
    - Next가 갑자기 CPU/메모리 증가(특정 페이지 SSR/이미지 처리)로 프로세스 다운
    - 로그 폭증으로 디스크/IO 문제
3. 설정 이슈
    
    CI는 성공했지만 운영에서 실패
    
    - 운영에서만 다른 SPRING_PROFILES_ACTIVE, NEXT_PUBLIC_* 값
    - 도메인/리다이렉트 URI/Allowed Origin 누락

## 롤백 방법

1. 빌드 결과물을 버전별로 저장 (날짜 + git 커밋 sha)
    
    ex) `spring-20260108_103012-a1b2c3.jar`
    
2. 최신 버전 파일 배포 스크립트, 특정 버전 파일 배포 스크립트 작성
3. 최신 버전 파일 배포 스크립트 실행
4. 문제 발생 시 특정 버전 파일 배포 스크립트를 실행해 롤백

## TLS 적용 이유
TLS를 적용시켜 https 프로토콜로 통신을 하면 아래와 같은 이점을 얻을 수 있습니다. 

1. 패킷 암호화
2. 패킷 무결성
3. 서버 인증

TLS는 처음 클라이언트와 서버가 3-way handshake로 연결할 때 대칭키를 안전하게 합의합니다. 이후 이를 통해 패킷을 암호화해서 전달하게 됩니다. 
이 과정에서 암호화가 보장되고 암호화된 패킷을 받는 쪽이 검증할 때 데이터의 무결성이 확정됩니다.

그리고 서버가 인증서를 받는 과정에서 검증 완료된 도메인이 인증서에 적혀있기 때문에 이를 통해 내가 접속한 서버가 진짜 서버인지, 중간에서 들어온 가짜 서버인지도 확정됩니다.

사용자들이 https의 효과를 정확히 알 순 없습니다. 하지만 브라우저에서 HTTP로 접속하면 “Not Secure”와 같은 안내 문구가 뜨고 이는 서비스를 사용하는 사용자에게 불안감을 조성할 수 있습니다. 

기술적으로 안전한 통신을 위해 그리고 사용자들의 불안감을 해소하기 위해 TlS를 적용시킨 HTTPS는 저희 서비스에 반드시 필요합니다.

## 웹서버 사용 이유
### 웹서버 역할
- 정적 리소스 서빙
	- HTML, CSS, JS, 이미지 등 서버에 저장된 정적 파일을 클라이언트에 전달.
	- WAS까지 요청이 가지 않도록 앞단에서 처리해 전체 서비스의 부하 감소.
	- 정적 리소스 캐싱(브라우저, OS).
- 리버스 프록시
	- 클라이언트의 요청을 적절한 서버로 전달.(L7 로드 밸런서)
	- 로드 밸런싱으로 트래픽 분산과 장애 대응이 가능.
	- SSL/TLS 터미네이션을 HTTPS 통신 과정을 전담.
		- was에서 직접 SSL/TLS 터미네이션을 하는 경우 CPU 리소스를 사용하게 되는데 이 역할을 웹서버에서 하면 WAS는 비즈니스 로직에 집중할 수 있음.
		- 패킷 내용을 확인해 로드 밸런싱을 하기 때문에 웹서버에서 복호화를 하는 경우에만 로드 밸런싱이 가능.
	- 보안 / 접속 제어.
	- 데이터 캐싱.
	
### 우리 서비스에서 웹서버를 사용하는 이유
패션 SNS의 특징은 이미지 비중이 높고, 빠른 응답 속도를 필요로 한다는 것 입니다. 웹서버를 사용하면 이 두 기능에 도움이 됩니다.
1. 이미지 서빙 분리
    - Next.js 서버가 비즈니스 로직과 SSR 결과물 생성에 집중할 수 있습니다.
2. 페이지 캐싱
3. 데이터 캐싱

프론트엔드로 Next.js를 사용하기 때문에 데이터 단위 캐싱은 불가능하지만 일부 캐싱은 가능합니다.
1. 마이크로 캐싱
	- '검색 피드' 페이지의 경우 모든 유저에게 최신순 게시물 목록을 제공합니다. SSR 결과물을 캐싱해, 짧은 시간동안 캐싱하여 모든 유저에게 서빙이 가능합니다.
2. 부분 캐싱
	- '홈 피드' 페이지의 경우 각 유저마다 팔로워의 게시물 목록을 제공합니다. ETag를 이용해 캐싱을 해두면 새로운 글이 업로드되기 전까지 사용자의 요청을 웹서버에서 전달할 수 있습니다.

### 웹서버 선정

웹서버 | 주요 언어 | 아키텍처 | 메모리 효율 | 정적 서빙 | 비동기 처리 | 주요 용도
-- | -- | -- | -- | -- | -- | --
Nginx | C | Event-driven | 매우 좋음 | 매우 좋음 | 기본 지원 | 범용, 리버스 프록시
Apache | C | Multi-process | 보통 | 보통 | 설정 필요 | 호환성, 공유 호스팅
IIS | C++ | Thread-pool | 보통 | 좋음 | 지원 | Windows, .NET 환경
Caddy | Go | Goroutines | 보통 | 좋음 | 지원 | HTTPS 자동화, 설정 간소화
Traefik | Go | Goroutines | 보통 | 보통 | 지원 | 컨테이너, 마이크로서비스
Envoy | C++ | Event-driven | 좋음 | 보통 | 지원 | 서비스 메쉬, L7 프록시
OpenResty | C/Lua | Event-driven | 좋음 | 매우 좋음 | Lua 코루틴 | API 게이트웨이, 로직 포함
H2O | C | Event-driven | 매우 좋음 | 매우 좋음 | 지원 | HTTP/2, 3

1. Nginx
	- 특징:
		- C언어 기반 / 비동기 이벤트 루프 아키텍처
	- 장점:
		- 메모리 대비 효용이 좋음
			- Nginx는 Event-Driven 구조로 하나의 master 프로세스와 연결된 여러 worker 프로세스로 구성된다.
			- 요청이 들어오면 master 프로세스는 요청을 적절한 worker 프로세스의 큐에 할당한다.
			- worker 프로세스는 큐에서 요청(이벤트)를 꺼내 처리한다.
			- 요청마다 프로세스를 생성하는 Apache 방식은 요청 하나당 1MB~2MB 정도의 스택 메모리를 사용하지만, 요청을 이벤트 객체로 할당하면 요청당 KB단위의 메모리만 사용한다
			- 요청 수에 따라 프로세스가 많이 늘어나는 문제를 해결한다.
		- 정적 파일 서빙 속도가 빠르다
			- sendfile 시스템 콜을 사용하여 데이터를 웹서버 메모리를 거치지 않고 커널 안에서 바로 네트워크로 전송한다.
2. Apache
	- 특징: 
		- C언어 기반 / 멀티 프로세스 아키텍처
	- 장점:
		- .htaccess 파일을 통해 서버 재시작 없이 디렉토리별로 설정을 다르게 적용 가능
			- 특정 디렉토리에만 특수한 보안 설정이나 접근 제어가 가능하다.
	- 단점:
		- 메모리 점유율이 높음
			- 프로세스 하나의 메모리 점유율이 높기 때문이다.
		- 동시 접속자가 많아질수록 성능이 저하
			- 요청마다 프로세스가 늘어나야한다.
		- 컨텍스트 스위칭 부하가 있음
			- 작업단위가 스레드이기 때문에 요청 처리 후 다음 작업에 대한 스케줄링을 위해 커널모드로 전환해야 한다. 이 과정에서 컨텍스트 스위칭 부하가 발생한다.
3. IIS
	- 특징: 
		- C++ 기반 / Thread-pool 아키텍처
	- 장점:
		- OS 커널 수준에서 캐싱
	- 단점:
		- Window OS 필요
4. Caddy
	- 특징: 
		- GO언어 기반 / Goroutines 아키텍처
	- 장점:
		- 설정 파일(Caddyfile)이 매우 단순
		- Goroutine을 활용해 비동기 처리 수행
			- 요청이 들어오면, Goroutine이라는 GO 런타임 내 스레드를 생성해 요청을 할당한다.
			- OS 레벨의 일반 스레드보다 가볍고, OS의 스케줄링이 없기 때문에 Apache보다 가볍다
		- HTTP/3를 기본적으로 지원
		- 기본 TLS 지원
			- 도메인만 입력하면 알아서 Let's Encrypt를 통해 인증서를 발급하고 90일마다 갱신
5. Envoy
	- 특징: 
		- C++ 기반 / 비동기 이벤트 루프 아키텍처.
		- 정적 파일 서빙보다는 API 게이트웨이로 사용.
		- L3/L4 및 L7 프록시.
	- 단점:
		- 정적 리소스 서빙 기능이 거의 없음.
6. H2O
	- 특징: 
		- C언어 기반 / 비동기 이벤트 루프 아키텍처
	- 장점:
		- HTTP/2 Server Push와 우선순위 제어 기능이 좋아 브라우저 체감 속도가 빠름
			- 브라우저는 html을 받은 후 필요한 css, js를 요청한다
			- HTTP/2 서버 푸시 솔루션은 html을 읽고 필요한 css, js를 미리 전송한다
			- H2O는 정적 리소스를 서빙할 때 전송한 리소스를 쿠키에 체크리스트로 저장해 동일한 요청을 받는 경우 중복된 리소스는 전송하지 않는다.
		- 우선순위 제어
			- 웹 페이지를 로딩할 때 브라우저는 이미지보다 CSS나 JS를 먼저 받아야 화면을 그릴 수 있다.
	- 단점:
		- 설정이 까다로움
		
### 우리 서비스에서 선택한 웹서버
#### H2O
- 패션 SNS의 특징인 이미지 비중이 높고, 빠른 응답 속도을 기준으로 웹서버를 결정했습니다.
- 하나의 EC2로 배포하는 빅뱅 배포 방식은 채택했기 때문에 사용자가 많아지면 메모리 사용량이 급격히 증가하는 Apache를 제외했습니다.

<img width="733" height="557" alt="Image" src="https://github.com/user-attachments/assets/86130f54-118e-43c1-a632-fa830d610e4d" />

[출처](https://tech.ssut.me/h2o-a-webserver-optimized-for-http2-benchmarks/)

#### Nginx

<details>
<summary>펼치기</summary>

```
starting benchmark...
spawning thread #0: 63 total client(s). 6250 total requests
...
spawning thread #15: 62 total client(s). 6250 total requests
TLS Protocol: TLSv1.2
Cipher: ECDHE-RSA-AES128-GCM-SHA256
Server Temp Key: ECDH P-384 384 bits
Application protocol: h2
progress: 10% done
...
progress: 100% done

finished in 12.09s, 8272.15 req/s, 2.35MB/s
requests: 100000 total, 100000 started, 100000 done, 100000 succeeded, 0 failed, 0 errored, 0 timeout
status codes: 100000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 28.37MB (29749000) total, 9.73MB (10200000) headers (space savings 39.64%), 16.88MB (17700000) data
                     min         max         mean         sd        +/- sd
time for request:      516us       1.30s     74.59ms     59.11ms    85.52%
time for connect:   608.48ms       3.66s       2.70s    968.20ms    82.00%
time to 1st byte:   836.13ms       3.75s       3.19s       1.09s    82.00%
req/s           :       8.30       51.32       15.11       14.38    82.00%

Bucket           #     %       Histogram
[0s,     150µs]  0     0.00%
[150µs,  300µs]  0     0.00%
[300µs,  450µs]  342   3.42%   ##
[450µs,  600µs]  2617  26.17%  ###################
[600µs,  750µs]  6000  60.00%  #############################################
[750µs,  900µs]  207   2.07%   #
[900µs,  1ms]    19    0.19%
[1ms,    2ms]    257   2.57%   #
[2ms,    5ms]    36    0.36%
[5ms,    +Inf]   522   5.22%   ###
```

</details>

#### H2O

<details>
<summary>펼치기</summary>

```
starting benchmark...
spawning thread #0: 63 total client(s). 6250 total requests
...
spawning thread #15: 62 total client(s). 6250 total requests
TLS Protocol: TLSv1.2
Cipher: ECDHE-RSA-AES128-GCM-SHA256
Server Temp Key: ECDH P-256 256 bits
Application protocol: h2
TLS Protocol: TLSv1.2
Cipher: ECDHE-RSA-AES128-GCM-SHA256
Server Temp Key: ECDH P-256 256 bits
Application protocol: h2
progress: 10% done
...
progress: 100% done

finished in 8.25s, 12126.65 req/s, 2.44MB/s
requests: 100000 total, 100000 started, 100000 done, 100000 succeeded, 0 failed, 0 errored, 0 timeout
status codes: 100000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 20.10MB (21074909) total, 1.47MB (1544909) headers (space savings 91.27%), 16.88MB (17700000) data
                     min         max         mean         sd        +/- sd
time for request:      276us    227.02ms     71.42ms     13.34ms    92.24%
time for connect:   349.15ms    991.57ms    732.81ms    157.30ms    63.60%
time to 1st byte:   405.79ms       1.06s    809.04ms    169.83ms    64.10%
req/s           :      12.02       19.16       12.62        0.79    90.70%

Bucket           #     %       Histogram
[0s,     150µs]  0     0.00%
[150µs,  300µs]  0     0.00%
[300µs,  450µs]  657   6.57%   ####
[450µs,  600µs]  5740  57.40%  ###########################################
[600µs,  750µs]  3318  33.18%  ########################
[750µs,  900µs]  63    0.63%
[900µs,  1ms]    7     0.07%
[1ms,    2ms]    148   1.48%   #
[2ms,    5ms]    9     0.09%
[5ms,    +Inf]   58    0.58%
```

</details>

## DB 및 메모리 예측
### DB 메모리 사용량(MySQL 기준)
<img width="842" height="886" alt="Image" src="https://github.com/user-attachments/assets/55df8358-14c9-4974-9001-0a48b78165ee" />

1. **MySQL 기본 엔진**: 459MB
2. **커넥션 풀**: 10.6MB(최대치 계산)
    - DAU 30명, 최고 RPS 0.0017 → 동시 접속자가 1~2명
    - 유휴 커넥션 8개 * 1MB = 8MB
    - 활성 커넥션 2개 * 1.3MB = 2.6MB
        - 회원가입: thread_stack + 추가 버퍼 없음 = 1MB
        - 게시물 검색: thread_stack + read_buffer_size + sort_buffer_size = 1.38MB
        - 게시물 작성: thread_stack + 추가 버퍼 없음 = 1MB
        - 게시물 상세 조회: thread_stack + join_buffer_size = 1.256MB
        - 프로필 수정: thread_stack + 추가 버퍼 없음 = 1MB
        - 평균 RPS로 계산했을 때 평균 활성 커넥션 메모리 = 1.3MB
3. **InnoDB Buffer Pool**: 디스크 I/O를 줄이기 위해 RAM에 데이터를 캐싱하는 영역
    - 사용자: 100명 * 평균 1KB(또는 0.5MB) = 100KB
    - 게시물: 6건/일 * 30명 * 평균 2KB(또는 1MB) * 30일 * 3개월 = 31.6MB
    - 좋아요/태그 등(게시글 당 평균 5개의 상호작용 가정): 40.5MB
    - 인덱스: 데이터의 30-50% = 36~60MB
    - 총 예상 데이터: ~130MB → 여유를 위해 **256MB 설정**
        - 128MB 청크 단위로 쪼개어 관리하기 때문에 128MB 단위로 설정
4. **기타 버퍼(sort, join 등)**: 20-30MB

**총 DB 메모리: 745 ~ 755MB**

> 이미지의 저장 방식에 따라 이미지 캐싱이 추가되면 DB 메모리가 2.5GB 이상으로 증가 가능

### BE 메모리 사용(Spring Boot)
<img width="1316" height="32" alt="Image" src="https://github.com/user-attachments/assets/451e7f6a-d7b2-4f10-b123-b01da82738c4" />

- 간단한 애플리케이션 실행: **156MB**
- 로컬에서 빌드 후 애플리케이션 실행
    - 실행: **500-700MB**
- EC2 내부에서 빌드 후 애플리케이션 실행
    - 빌드 중 메모리 피크: 800MB-1GB
    - 실행: 500-700MB

### FE 메모리 사용(Next.js)
<img width="1510" height="74" alt="Image" src="https://github.com/user-attachments/assets/1479417c-897d-4b91-b8f8-19d192617494" />

- 간단한 애플리케이션 실행: **156MB**(next-server 프로세스 + npm 프로세스)
- 로컬에서 빌드 후 전송 (next start)
    - 실행: **200 ~ 400MB**
- EC2 내부에서 빌드 후 실행
    - 빌드 중 메모리 피크: 800MB-1.5GB
    - 실행: 200-400MB

### OS(Amazon Linux)
<img width="730" height="37" alt="Image" src="https://github.com/user-attachments/assets/860a4202-2af5-4e72-99fc-0aa74c18a444" />

- 435MB

## EC2 선정 이유
위 메모리 요구사항을 계산한 결과 하나의 인스턴스로 배포하는 경우 약 2GB의 메모리가 필요합니다.

SNS는 휘발성/유희성이 높은 서비스입니다. 즉각적 반응, 도파민 보상을 기대하는 사용자가 많기 때문에 메모리 swap 방식에 의존하는 방식은 서비스 특성에 적합하지 않습니다. swappiness를 설정해 메모리 swap은 시스템의 안정성을 유지하는 목적으로만 사용하고자 합니다.

### 선정 결론

- t3.medium(2vCPU, 4GB 사용) - 한달 기준 37 USD
- 2GB 스왑 설정 및 swappiness 설정으로 안정적이지만 swap은 보수적으로 사용

### 기술적 한계

1. 단일 인스턴스 배포의 리스크
    - 현재 아키텍처는 Spring Boot(백엔드), Next.js(프론트엔드), MySQL(데이터베이스)을 단일 인스턴스에 배포하는 구조입니다. 이는 아래와 같은 기술적 리스크를 갖게 됩니다.
        - 리소스 경합: 하나의 애플리케이션이 CPU나 메모리를 과도하게 사용할 경우, 다른 애플리케이션의 성능이 저하됩니다.
        - 장애 전파: 특정 애플리케이션의 메모리 누수나 비정상 종료가 발생할 경우, 동일 인스턴스의 다른 서비스들도 영향을 받아 전체 서비스 중단으로 이어질 수 있습니다.
        - 독립적 배포 불가: 백엔드 또는 프론트엔드 중 하나만 업데이트하려는 경우에도 전체 서비스의 다운타임이 발생하며, 롤백 시에도 모든 서비스를 이전 상태로 되돌려야 합니다.

### 향후 개선안
1. CloudWatch를 통한 메모리 사용률 모니터링 강화
2. 이미지 저장소를 S3로 이전하여 EBS 및 메모리 부담 감소
3. 데이터베이스를 별도 인스턴스로 분리하여 리소스 경합 최소화
4. 3-tier 아키텍처로 전환: 프론트엔드, 백엔드, 데이터베이스를 각각 독립적인 인스턴스로 분리
5. Auto Scaling 설정


<h2>다운타임</h2>
<p>저희 서비스의 다운 타임은 아래와 같이 계산할 수 있습니다.</p>
<p> CI/CD 과정 = 새로운 버전 서버 빌드 시간 + 빌드 결과물 전송시간 + EC2 배포 시간</p>

<p>다운타임 = EC2 배포 시간</p>
<ol>
<li>
<p>새로운 버전 서버 빌드 시간</p>
<p>첫 빌드시에는 의존성을 다운받아야 해서 오래 걸리겠지만 빌드 툴의 캐시가 있다는 상황을 가정하면</p>
<p>spring의 경우 3분 이내, nextjs의 경우 2분 이내로 예상할 수 있습니다.</p>
</li>
<li>
<p>빌드 결과물 전송 시간</p>
<p>scp를 사용하여 전송하고 명령어 입력 시간까지 고려하면 1분 이내로 예상할 수 있습니다.</p>
</li>
<li>
<p>EC2 배포 시간</p>
<p>기존의 서버를 내리고 새로운 서버를 띄우는데 명령어가 정해져있으므로 30초 이내로 예상 가능합니다.</p>
</li>
</ol>
<p>따라서 spring의 경우 최대 5분, nextjs의 경우 최대 4분의 CI/CD 시간이 발생합니다.</p>
<p>하지만 저희는 로컬에서 빌드하고 직접 ec2에 올리므로 실제적인 다운타임 시간은 ec2 배포시간인 30초 이내입니다.</p>
<h2>K6 테스트</h2>
<p>현재는 SNS API를 서빙해주는 서버가 존재하지 않기 때문에 정확한 서버의 스펙을 측정하기보단 특정 스펙에서 간단한 API 호출이 서버의 자원을 얼마나 차지하는지 알아보기 위해 테스트하였습니다.</p>
<p>T3 small 2vCPU, 4GiB memory 기준</p>
<ol>
<li>
<p>100VU, 2분, get API, DB 사용x</p>
<p>결과</p>
<ul>
<li>CPU 최대 사용률 10%</li>
<li>메모리 사용률 800mB</li>
<li>p(95) = 21ms</li>
<li>p(99)=39ms</li>
<li>에러율 0%</li>
</ul>
</li>
<li>
<p>500VU, 2분, get API, DB 사용x</p>
<ul>
<li>CPU 최대 사용률 40%</li>
<li>메모리 사용률 800mB</li>
<li>p(95) = 32ms</li>
<li>p(99)=245ms</li>
<li>에러율 0%</li>
</ul>
</li>
</ol>
<h3>결론</h3>
<p>간단한 get api 기준 메모리 사용률은 1GiB를 넘지 않았으며 CPU 사용률은 vu 100명 기준 10% 안쪽이었습니다.</p>
<p>따라서 v1에서 예상한 DAU 30명을 기준으로 잡았을 때 조금 더 복잡한 API가 수행된다고 가정해도 2vCPU, 4GiB로 충분할 것 같습니다.</p>
<p>선택 : t3.medium (2vCPU, 4GiB 메모리)</p>
<!-- notionvc: 33b5cb4a-631b-441f-825e-15bb0ba0fd07 -->


## 이미지 스토리지 용량 산정 이유
- **목적**: MAU 100명/DAU 30명 기준, 서비스 내 발생 이미지 데이터의 월간 누적 저장 용량 예측
- **핵심 전략**: 브라우저 단 리사이징(Resizing)을 통한 스토리지 최적화 및 서버 부하 감소

### 기능별 이미지 규격 및 산정 기준(JPG, JPEG 기준)

구분 | 리사이징 규격 | 예상 용량 (장당) | 비고
-- | -- | -- | --
게시물 이미지 | 1080 x 1440 (3:4) | 약 0.5 MB | 가로 1080px 기준 고정
프로필 이미지 | 400 x 400 (1:1) | 약 0.1 MB | 가로 400px 기준 고정

> 최대 업로드 허용 용량은 30MB이나, 브라우저 리사이징 후 서버에는 위 규격으로 저장됨.

### 월간 예상 저장 용량 산출 내역
A. 게시물 이미지 (Post Images)
- **일간 게시물 생성 건수**: 30명(DAU) × 0.2건 = **6건/일**
- **일간 업로드 이미지 수**: 6건 × 3장 = **18장/일**
- **일간 소요 용량**: 18장 × 0.5 MB = **9 MB/일**
- **월간 누적 용량**: 9 MB × 30일 = **270 MB/월**

B. 프로필 이미지 (Profile Images - 고정 점유 데이터)
- **회원가입 초기 등록 (신규)**: 100명(MAU) × 1장(최대) = **100장/월**
- **프로필 수정 시 처리**: 기존 이미지 삭제 후 신규 이미지 교체 방식 채택
- **월간 소요 용량**: 100장(가입 시 고정값) × 0.1 MB = **10 MB** (누적 증가 없음)

> 산정 근거: 프로필 수정은 'Overwrite(삭제 후 생성)' 방식으로 설계하여 스토리지의 무분별한 증가를 방지함. 인프라 가용성 확보를 위해 등록률 100%를 가정하여 보수적으로 산출함.

### 최종 산출 결과
- **첫 달 전체 저장 용량**: 270 MB (피드) + 10 MB (프로필) = **280 MB / 월**
- **이후 월간 증가량**: 약 **270 MB / 월** (프로필은 초기 저장 되면 수정 되며 용량 자체는 변경 되지 않는다고 가정)
- **분기(3개월) 누적 예상**: 약 **820 MB** (약 0.8 GB)

### 인프라 설계 반영 사항 (Action Plan)
- **데이터 관리**: 백엔드 구현 시 프로필 이미지 업데이트 과정에서 **기존 파일 삭제 로직(Garbage Collection)** 반드시 포함 확인.
- **스토리지 할당**: 월간 증가폭이 약 270MB 수준이므로, 로그 및 DB 백업본을 포함하여 EC2 EBS **10~20GB**로도 충분히 운영 가능.
- **네트워크 설정**: Nginx `client_max_body_size`는 기획 사양인 **30MB**를 유지하여 업로드 유연성 확보.
- **한계 분석**: MAU가 10,000명으로 증가 시 월간 약 29GB의 스토리지가 필요하므로, V2 단계에서는 S3 Lifecycle Policy(오래된 파일 보관/삭제) 도입 검토 필요


# 도입 배경 및 한계 분석
## Big Bang 배포 방식을 현재 채택 이유
현재 V1 단계에서 서비스의 빠른 출시와 인프라 운영 효율을 위해 '빅뱅 배포'를 채택한 이유는 다음과 같습니다.

- **인프라 단순화 및 비용 절감**: 단일 **EC2** 인스턴스 환경에서 로드 밸런서(ALB)나 추가 인스턴스 없이 배포가 가능하여 초기 클라우드 비용을 최소화할 수 있습니다.
- **배포 속도 극대화**: 무중단 배포(Blue/Green, Rolling)를 위한 복잡한 파이프라인 구성 시간을 줄이고, 비즈니스 로직 검증 및 핵심 기능 런칭에 집중할 수 있습니다.(찰리 FAQ 참고)
- **운영 가시성**: 서비스 전체를 한 번에 교체하므로 버전 관리 및 데이터베이스 마이그레이션(Schema 변경) 시 발생할 수 있는 버전 불일치 문제를 사전에 방지할 수 있습니다.

## Big Bang 배포 방식으로 인해 발생할 문제점
### 부정적 영향 및 리스크 분석
빅뱅 배포 방식이 SNS 서비스 운영에 미치는 구체적인 리스크는 다음과 같습니다.

리스크 항목 | 상세 내용 및 부정적 영향
-- | --
서비스 다운타임 | 배포가 진행되는 약 5분 동안 전체 서비스 이용 불가 (502 Bad Gateway 발생).
이미지 업로드 중단 | **사용자가 대용량 이미지(최대 30MB)를 업로드하는 도중 배포가 시작되면 세션이 끊기며 업로드 실패 및 데이터 유실 발생.**
사용자 경험 저하 | 실시간 피드 확인이 중요한 SNS 특성상, 예고 없는 서비스 중단은 사용자 이탈 및 서비스 신뢰도 하락의 원인이 됨.
롤백(Rollback) 부담 | 배포 후 치명적 오류 발견 시, 전체 서비스를 다시 이전 버전으로 되돌리는 동안 추가적인 다운타임 발생.

### 다운 타임에 따른 사용자 시나리오
시스템 다운타임의 길이는 사용자 경험과 데이터 무결성에 직접적인 영향을 미칩니다. 현재 서비스의 배포 방식에서 다운타임의 길이는 배포 전략과 파일 전송 방식에 따라 달라집니다.
1. 코드를 전송하여 인스턴스에서 빌드하는 방식  
    - 상대적으로 긴 다운타임이 발생합니다.
    - 다운타임에 **기존 프로세스 종료, 의존성 설치, 빌드, 애플리케이션 시작 시간**이 포함됩니다.
2. 빌드된 파일을 전송하는 방식  
    - 비교적 짧은 다운타임이 발생합니다.
    - 로컬에서 빌드를 완료한 후, 빌드 결과물을 인스턴스로 전송합니다. 다운타임은 **기존 프로세스 종료, 애플리케이션 시작 시간**만 포함됩니다.

#### 사용자 시나리오
1. 게시글 저장 시나리오
    - 사용자가 게시글 작성을 완료하고 저장 버튼을 클릭합니다. 이 시점에서 서버가 배포 중이라면 요청이 실패하고 화면에 "잠시 후 다시 이용해주세요"라는 토스트 메시지가 표시됩니다.
    - 짧은 다운타임: 사용자는 일시적인 오류로 판단하고 게시글 저장을 재시도합니다. 이때 서버가 재시작을 완료한 상태이므로 요청이 정상적으로 처리되어 게시글이 성공적으로 저장됩니다. 이 경우 데이터 유실 위험이 적고, 사용자는 약간의 불편함만 경험합니다.
    - 긴 다운타임: 사용자는 저장을 재시도하지만 여전히 서버가 빌드 중이거나 시작 중이므로 다시 실패합니다. 사용자가 여러 번 재시도를 실패하게 되면 사용자는 뒤로가기 버튼을 누르거나 페이지를 벗어납니다. 결과적으로 게시글 데이터 유실이 발생합니다.

2. 게시글 검색 시나리오
    - 사용자가 검색어를 입력하고 검색 버튼을 클릭했을 때 서버가 배포 중이라면 "잠시 후 다시 이용해주세요"라는 토스트 메시지가 표시됩니다.
    - 짧은 다운타임: 사용자는 이를 일시적인 오류로 판단하고 다시 검색을 시도합니다. 서버가 재시작을 완료한 상태이므로 검색 결과가 정상적으로 표시됩니다.
    - 긴 다운타임: 사용자는 재시도를 하지만 검색에 실패하고 서비스를 이탈합니다. 저장과 달리 데이터 유실은 없지만, 사용자는 서비스의 안정성에 대한 신뢰를 잃게 되고 이탈률이 증가합니다

### 기술적 한계
- **가용성(Availability)**: 현재 구조에서는 배포 시마다 가용성이 0%로 떨어지며, 이는 **SLA(Service Level Agreement)** 관점에서 기업형 서비스로 나아가기 위한 가장 큰 걸림돌임.
- **RPS 대응**: 트래픽이 몰리는 피크 시간대에 배포를 진행할 경우, 끊긴 요청(Request)들이 재접속을 시도하며 서버에 2차 과부하를 줄 위험이 있음.

## 개선 로드맵
1. **V2 (Infrastructure Expansion)**: **Application Load Balancer(ALB)**를 도입하여 최소 2대 이상의 EC2에 **Rolling Update** 또는 **Blue/Green** 배포를 적용, 다운타임을 0에 수렴하게 개선.
2. **V3 (Cloud Native)**: **Kubernetes(EKS)** 도입 및 **Auto Scaling** 환경 구축을 통해 트래픽 변화에 유연하게 대응하고, 카나리(Canary) 배포 등 고도화된 전략 도입.

## 정리
> 현재 V1 단계에서는 리소스 최적화와 빠른 기능 검증을 위해 빅뱅 배포를 선택합니다. 단, 배포 시 이미지 업로드 중단 등 사용자 불편을 최소화하기 위해 트래픽이 가장 적은 시간대(평균 RPS 최저점)에 배포를 수행하며, 배포 전후 데이터 정합성을 철저히 모니터링할 계획입니다.