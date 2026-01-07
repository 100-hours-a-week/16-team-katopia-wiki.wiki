# 빅뱅 배포 가정 상황
## v1
v1의 MAU는 카카오테크 부트캠프 3기 총 인원인 5 * 7 + 6 * 13 = 113명을 기준으로(2026.01.06 오후 10시 기준) 이후 퇴소 등의 인원 변경 및 명확해 보이기 위한 것을 고려하여 약 90% 인원인 100명으로 진행합니다.
- 사용자수  

MAU | 100명
-- | --
DAU | 30명

- 기능

기능 | 1인당/일 | 요청수(건/일) | 평균 RPS
-- | -- | -- | --
회원가입 | 월 100건 | 3.33 | 0.0000386
검색 | 5 | 150 | 0.0017361
피드 작성 | 0.2 | 6 | 0.0000694
피드 상세 조회 | 20 | 600 | 0.0069444
프로필 수정 | 0.05 | 1.5 | 0.0000174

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

## 수작업 배포 요소
저희 서비스는 spring과 nextjs 두 개의 서버를 필요로 하므로 해당 서버들의 구체적인 배포과정을 명령어와 함께 정리했습니다. 

공통적인 순서는 아래와 같습니다.

로컬 빌드 → 빌드 결과물 ec2 전달 → ec2에서 배포

이후 기존에 구동되는 서버 프로세스를 내려야하기 때문에 프로세스의 PID와 이를 죽일 수 있는 명령어까지 정리해두었습니다. 

아래와 같이 일반적으로 이해할 수 있게 명령어를 만들었고

```bash
cd <LOCAL_WORKDIR>
```

직접 붙여넣기만 하면 적용 가능한 형태로도 정리해두었습니다. 

```bash
cd /Users/haseonghun/Desktop
```

## Spring


1. local 빌드
    
    ```bash
    # 전체 빌드 - 테스트 포함
    ./gradlew clean build 
    
    # 실행 가능한 스프링 부트 jar
    ./gradlew clean bootJar 
    ```
    

1. 빌드 결과물 ec2 전달
    
    
    ```bash
    scp -i <PEM_KEY_PATH> <LOCAL_JAR_GLOB> <EC2_USER>@<EC2_HOST>:<REMOTE_DIR>
    ```
    
    예시
    
    ```bash
      scp -i /Users/haseonghun/Desktop/community.pem build/libs/*.jar ec2-user@ktb-rian.com:/home/ec2-user/spring
    ```
    

1. ec2에서 배포
    
    ```bash
    java -jar <APP_JAR_NAME>.jar
    ```
    
    예시 (.jar 안에 application-secret.yml 포함)
    
    ```bash
    cd /home/ec2-user/spring
    
    java -jar bigbang_spring-0.0.1-SNAPSHOT.jar
    
    #백그라운드 서버 구동
    nohup java -jar bigbang_spring-0.0.1-SNAPSHOT.jar > spring.log 2>&1 &
    ```
    

# Nextjs

1. local 빌드
    
    ```bash
    npm install      # node_modules 설치
    npm run build
    ```
    

1. 빌드 결과물 ec2로 전달
    
    ```bash
    # 1) 로컬에서 작업 디렉토리로 이동
    cd <LOCAL_WORKDIR>
    
    # 2) 압축(tar.gz) 생성
    tar czf <ARCHIVE_NAME>.tgz <PROJECT_DIR>
    
    # 3) scp로 EC2에 전송
    scp -i <PEM_KEY_PATH> <ARCHIVE_NAME>.tgz <EC2_USER>@<EC2_HOST>:<REMOTE_DEST_PATH>
    
    ```
    
    예시
    
    ```bash
    cd /Users/haseonghun/Desktop
    
    #압축
    tar czf bigbang_nextjs.tgz bigbang_nextjs
    
    #scp로 전송
    scp -i /Users/haseonghun/Desktop/community.pem bigbang_nextjs.tgz ec2-user@ktb-rian.com:/home/ec2-user/nextjs.tgz
    ```
    

1. ec2에서 배포
    
    ```bash
    # 1) 압축 해제
    tar xzf <REMOTE_ARCHIVE_PATH> -C <APP_DIR> --strip-components=1
    # 예: tar xzf /home/ec2-user/nextjs.tgz -C /home/ec2-user/nextjs --strip-components=1
    
    # 2) 앱 디렉토리로 이동
    cd <APP_DIR>
    # 예: cd /home/ec2-user/nextjs
    
    # 3) 의존성 설치 (프로덕션만)
    npm install --omit=dev
    
    # 4) 서버 실행 (포그라운드)
    npm run start
    
    ```
    
    예시
    
    ```bash
    #압축 해제
    tar xzf /home/ec2-user/nextjs.tgz -C /home/ec2-user/nextjs --strip-components=1
    cd /home/ec2-user/nextjs
    npm install --omit=dev
    npm run start
    
    #백그라운드 서버 구동
    nohup npm run start > node.log 2>&1 &
    ```
    

추가

특정 포트에서 돌아가는 프로세스 확인

```bash
sudo ss -ltnp | grep ':80'
```

해당 프로세스 죽이기
```bash
sudo kill {pid}
```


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

## Nginx 설치 이유

nginx를 앞단에 두어 단일 진입점으로 사용하면 얻을 수 있는 이점은 아래와 같습니다. 

1. 보안
    1. 무차별 대입, 크롤링 제한
    2. 요청 크기 제한
    3. 타임아웃, 커넥션 제한
2. TLS 적용 용이
    1. TLS termination

위의 장점은 단일 진입점으로서 갖는 장점입니다. 서버를 지키기 위해서는 악의적인 요청에 제한을 두어야 하는데 요청이 한군데로만 들어오면 이후의 서버에서는 이러한 제한사항을 두지 않아도 됩니다. 따라서 효율적으로 보안적인 요소를 관리할 수 있습니다.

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

- 간단한 애플리케이션 실행: **382MB**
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
위 메모리 요구사항을 계산한 결과 하나의 인스턴스로 배포하는 경우 약 2.4GB의 메모리가 필요합니다.

SNS는 휘발성/유희성이 높은 서비스입니다. 즉각적 반응, 도파민 보상을 기대하는 사용자가 많기 때문에 메모리 swap 방식에 의존하는 방식은 서비스 특성에 적합하지 않습니다.
1단계 배포의 목적이 돌아가는 서비스를 확인하는 것이므로 이번 배포에서는 프리티어 EC2 인스턴스를 사용하고자 합니다.

- EC2 프리티어

인스턴스 명 | vCPU | RAM | 아키텍처
-- | -- | -- | --
t3.micro | 2 | 1GB | x86 (Intel)
t3.small | 2 | 2GB | x86 (Intel)
t4g.micro | 2 | 1GB | ARM (Graviton2)
t4g.small | 2 | 2GB | ARM (Graviton2)
c7i-flex.large | 2 | 4GB | x86 (Intel)
m7i-flex.large | 2 | 8GB | x86 (Intel)

### 선정 결론
- **c7i-flex.large** 사용
- 2GB 스왑 설정 및 swappiness 설정으로 안정적이지만 swap은 보수적으로 사용

### 기술적 한계
1. 인스턴스 타입의 부적합성
    - c시리즈는 Compute Optimized 인스턴스로(cpu-메모리의 비율 = 1:2), CPU 집약적인 작업(동영상 인코딩, 데이터 분석 등)에 최적화되어 있습니다. 패션 SNS는 메모리 I/O의 비중이 높은 서비스로 범용 인스턴스인 m시리즈의 인스턴스(cpu-메모리의 비율 = 1:4)가 더 적합합니다. 그러나 예산적 제한으로 c7i-flex.large를 선택했습니다. 이후 배포 설계를 통해 적합한 인스턴스 선택이 필요합니다.
2. 단일 인스턴스 배포의 리스크
    - 현재 아키텍처는 Spring Boot(백엔드), Next.js(프론트엔드), MySQL(데이터베이스)을 단일 인스턴스에 배포하는 모놀리식 구조입니다. 이는 아래와 같은 기술적 리스크를 갖게 됩니다.
        - 리소스 경합: 하나의 애플리케이션이 CPU나 메모리를 과도하게 사용할 경우, 다른 애플리케이션의 성능이 저하됩니다.
        - 장애 전파: 특정 애플리케이션의 메모리 누수나 비정상 종료가 발생할 경우, 동일 인스턴스의 다른 서비스들도 영향을 받아 전체 서비스 중단으로 이어질 수 있습니다.
        - 독립적 배포 불가: 백엔드 또는 프론트엔드 중 하나만 업데이트하려는 경우에도 전체 서비스의 다운타임이 발생하며, 롤백 시에도 모든 서비스를 이전 상태로 되돌려야 합니다.

### 향후 개선안
1. CloudWatch를 통한 메모리 사용률 모니터링 강화
2. 이미지 저장소를 S3로 이전하여 EBS 및 메모리 부담 감소
3. 데이터베이스를 별도 인스턴스로 분리하여 리소스 경합 최소화
4. 3-tier 아키텍처로 전환: 프론트엔드, 백엔드, 데이터베이스를 각각 독립적인 인스턴스로 분리
5. Auto Scaling 설정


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