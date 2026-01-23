# H2O
패션 SNS Fitcheck는 이미지 사용이 많고, 사용자 대비 트래픽이 많은 특징을 갖고 있습니다.
HTTP/2의 장점을 살려 사용하기 위해 H2O를 웹서버로 선정해 사용합니다.

## 기본 설정
- 경로기반 라우팅
- TLS
- 리다이렉션
- 로그파일 설정

<details>
<summary> h2o.conf </summary>

```yaml
access-log: /var/log/h2o/access.log
error-log: /var/log/h2o/error.log

hosts:
  "dev.fitcheck.kr:80":
    listen:
      port: 80
      host: 0.0.0.0
    paths:
      "/":
        redirect:
          status: 301
          url: "https://dev.fitcheck.kr/"

  "dev.fitcheck.kr:443":
    listen:
      port: 443
      host: 0.0.0.0
      ssl:
        certificate-file: 
        key-file: 
    paths:
      "/oauth2":
        proxy.reverse.url: http://127.0.0.1:8080/oauth2/
        proxy.preserve-host: ON
        proxy.timeout.io: 60000
      "/login":
        proxy.reverse.url: http://127.0.0.1:8080/login/
        proxy.preserve-host: ON
        proxy.timeout.io: 60000
      "/api":
        proxy.reverse.url: http://127.0.0.1:8080/api/
        proxy.preserve-host: ON
        proxy.timeout.io: 60000
      "/":
        proxy.reverse.url: http://127.0.0.1:3000
        proxy.preserve-host: ON
        proxy.timeout.io: 60000
```
</details>

**보안 및 암호화 (TLS/SSL)**
- 지정된 인증서(fullchain.pem, privkey.pem)를 통해 HTTPS 통신을 강제하고, 모든 HTTP 요청은 HTTPS로 301 리다이렉션됩니다.

**인가 서버 통신 (OAuth 2.0)**
- OAuth 인가를 위한 /oauth2 및 /login 경로 요청을 백엔드 서버로 전달하여 소셜 로그인을 지원합니다.  
- 경로 기반 라우팅:  
    - /api, /login, /oauth2: 백엔드 API 서버(Port 8080)로 전달
    - 그 외 모든 요청(/): 프론트엔드 서버(Port 3000)로 전달. 
**가용성 및 모니터링**
- proxy.timeout.io를 60초로 설정하여 API 지연 시에도 연결 안정성을 확보합니다.
- 모든 접속 기록과 시스템 오류는 /var/log/h2o/ 하위의 로그 파일에 기록되어 추후 장애 대응 및 분석에 활용됩니다.

## 추가 설정
### 리버스 프록시 가용성
- 
### HTTP/2 프로토콜 최적화
- 
### 보안 강화
- 
### TSL 인증 자동화
- 
### 트래픽 제어
- 