# Backend 서버 배포 및 운영 정책

## systemd 기반 Spring 애플리케이션 실행 및 재시작 제한

---

## 1. 개요

본 Backend 서버는 Spring Boot 애플리케이션을

systemd 서비스(`spring-app.service`)로 운영하며,

실제 서비스 동작에 영향을 주는 설정은 다음과 같은

`override.conf` 설정을 기준으로 구성되어 있다.

해당 설정은 Backend 애플리케이션의 **실행 방식**과

**재시작 제한 정책**을 명확히 정의하는 것을 목표로 한다.

---

## 2. Backend 서비스 실행 설정

### 2.1 ExecStart 재정의

```
[Service]
ExecStart=
ExecStart=/usr/bin/java -jar /home/ec2-user/spring/app.jar --spring.profiles.active=prod

```

- 기존 `ExecStart` 설정을 초기화한 후 새로운 실행 명령을 정의하였다.
- Spring 애플리케이션은 `prod` 프로파일로 실행되며,
    
    운영 환경에서 사용하는 설정만 적용되도록 제한하였다.
    
- 실행 파일 경로(`/home/ec2-user/spring/app.jar`)를 명시하여
    
    서비스 실행 위치의 불확실성을 제거하였다.
    

이를 통해 서버 재부팅 또는 서비스 재시작 시에도

항상 동일한 방식으로 Backend 서버가 실행되도록 보장한다.

---

## 3. 재시작 제한 정책

### 3.1 StartLimit 설정

```
[Unit]
StartLimitIntervalSec=180
StartLimitBurst=5

```

- systemd는 180초(3분) 동안 최대 5회까지만
    
    서비스 시작(재시작 포함)을 허용한다.
    
- 해당 횟수를 초과하면 서비스를 `failed` 상태로 전환하고
    
    추가적인 재시작을 중단한다.
    

이 설정은 Backend 애플리케이션이 설정 오류, 환경 문제 등으로

반복적으로 종료되는 상황에서 무한 재시작이 발생하는 것을 방지한다.

---

## 4. 장애 발생 시 동작 방식

- Backend 프로세스가 짧은 시간 내에 반복적으로 종료될 경우
    
    systemd는 설정된 횟수까지만 재시작을 시도한다.
    
- 재시작 제한을 초과하면 서비스 상태는 `failed`로 유지되며,
    
    운영자는 로그 확인 및 설정 수정 후 수동으로 서비스를 재기동한다.
    
- 이를 통해 장애를 은폐하지 않고,
    
    운영자가 원인을 파악할 수 있는 상태로 시스템을 유지한다.
    
### 실시간 로그 보기 명령어
```bash
sudo journalctl -u spring-app -f
```

---

## 5. 기대 효과

- Backend 애플리케이션 실행 방식의 명확화 및 표준화
- 반복 장애로 인한 시스템 리소스 낭비 방지
- 서비스 장애 상태를 명확히 노출하여 운영 대응 용이