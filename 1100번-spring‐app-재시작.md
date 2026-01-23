# 1100번 spring-app 재시작

systemctl로 등록해둔 spring-app이 퇴근 이후 1100번 재시작해버렸다. 

```bash
[root@ip-10-0-1-170 katopia-be]# systemctl cat spring-app
# /etc/systemd/system/spring-app.service
[Unit]
Description=Spring Boot App
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/home/ec2-user/spring
ExecStart=/usr/bin/java -Dlogging.file.name=/var/log/katopia-be/app.log -jar /home/ec2-user/spring/app.jar --spring.profiles.active=prod
SuccessExitStatus=143
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target

# /etc/systemd/system/spring-app.service.d/override.conf
[Service]
ExecStart=
ExecStart=/usr/bin/java -Dlogging.file.name=/var/log/katopia-be/app.log -jar /home/ec2-user/spring/app.jar --spring.profiles.active=prod
Restart=no
```

현재는 저기 마지막 override.conf에 Restart=no로 해두었지만 이전에는 on-failure 상태였기 때문에 앱이 죽으면 계속 재시작했다..

그래서 아래와 같은 형태로 Unit을 설정해 300초 동안 5번 재시작하면 failed상태로 변경해 이후 재시작이 안되도록 강제했다. 

```bash
[Unit]
StartLimitIntervalSec=300
StartLimitBurst=5
```

최종 형태

```bash
# /etc/systemd/system/spring-app.service
[Unit]
Description=Spring Boot App
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/home/ec2-user/spring
ExecStart=/usr/bin/java -Dlogging.file.name=/var/log/katopia-be/app.log -jar /home/ec2-user/spring/app.jar --spring.profiles.active=prod
SuccessExitStatus=143
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target

# /etc/systemd/system/spring-app.service.d/override.conf
[Unit]
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
ExecStart=
ExecStart=/usr/bin/java -Dlogging.file.name=/var/log/katopia-be/app.log -jar /home/ec2-user/spring/app.jar --spring.profiles.active=prod
```

그렇다면 1100번이나 재시작한 원인이 뭘까?

해당 ec2에는 내가 테라폼으로 만든 iam이 붙어있었다. 거기에 secret manager의 접근을 허용하는 iam이 있었는데 내가 개인적으로 연습하려고 분리한 테라폼 파일에도 해당 iam이 그대로 있었던 것..

테라폼으로 이것저것 만들어보다가 nat비용이 나가게 되서 아 몰라 다 지우고 내일 다시 해야지. 하고 terraform destory 를 했다. 

그래서 나도 모르게 서로 공유중이던 iam 역할이 사라지게 되고 ec2가 secret manager를 읽지 못하니 spring이 자꾸 터진 것이었다. 

그래서 내 개인 개정의 iam과 프로젝트의 iam을 분리한 뒤 다시 iam을 주니 정상으로 돌아왔다.

- systemctl 명령어
    
    ```bash
    # 정상 동작 확인
    sudo systemctl is-active spring-ap
    
    # ✅ journald에 쌓인 spring-app 유닛 로그에서 최근 200줄 확인 (애플리케이션/시스템d 로그 포함)
    sudo journalctl -u spring-app -n 200 --no-pager
    
    # ✅ systemd 설정 변경(서비스 파일/override.conf 수정) 후, 변경 내용을 systemd에 반영(필수)
    sudo systemctl daemon-reload
    
    # ✅ spring-app 서비스를 재시작 (설정/환경 반영 후 새 프로세스로 다시 띄움)
    sudo systemctl restart spring-app
    
    # 동작 중지
    sudo systemctl stop spring-app
    
    # 시작
    sudo systemctl start spring-app
    
    # 부팅 시 자동 시작 켜기/끄기
    sudo systemctl enable spring-app
    sudo systemctl disable spring-app
    
    # ✅ 로컬에서 헬스체크 엔드포인트 호출해서 앱이 정상 응답하는지 확인 (HTTP 상태코드/헤더까지 확인)
    curl -i http://localhost:8080/actuator/health
    
    ```
    

