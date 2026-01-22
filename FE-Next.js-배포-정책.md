# 개요
```
# pm2 프로세스 확인 명령
pm2 status

# pm2 실시간 로그(100줄만 출력)
pm2 logs nextjs --lines 100

# 프로세스 상세 정보
pm2 describe nextjs
```

# 인스턴스 재시작 시
인스턴스가 재시작 되었을 시 nextjs도 자동으로 재시작하도록 하려 합니다. 리눅스 시스템 관리자인 systemd에게 명령하여 프로세스 매니저인 pm2를 재시작하도록 설정합니다. 이후 pm2 덤프 파일에 저장된대로 nextjs 프로세스를 재시작합니다. 아래 `sudo env ~` 명령어를 통해 설정합니다.

```
[ec2-user@ip-10-0-1-170 nextjs]$ pm2 startup
[PM2] Init System found: systemd
[PM2] To setup the Startup Script, copy/paste the following command:
sudo env PATH=$PATH:/usr/bin /usr/lib/nodejs24/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user
```
결론적으로 다음과 같은 순서로 재시작하게 됩니다.
- [Trigger 1] 인스턴스 재부팅: EC2 인스턴스가 다시 시작됨.
- [Trigger 2] systemd 서비스 실행: 리눅스 커널이 pm2-ec2-user.service를 자동으로 실행함.
- [Trigger 3] pm2 resurrect 실행: 서비스 파일에 정의된 대로 PM2가 부활 명령을 수행함.
- [Trigger 4] dump 파일 로드: 디스크에 저장된 pm2 save 데이터를 읽어옴.
- [Final] Next.js 실행: Next.js 프로세스가 자동으로 다시 켜짐.

<details>
<summary>클릭하여 pm2 덤프 파일 위치 보기</summary>

```
[ec2-user@ip-10-0-1-170 nextjs]$ ls -l ~/.pm2/dump.pm2
-rw-r--r--. 1 ec2-user ec2-user 4042 Jan 22 00:44 /home/ec2-user/.pm2/dump.pm2
```
</details>

<details>
<summary>클릭하여 sudo env 실행 터미널 보기</summary>


```
[ec2-user@ip-10-0-1-170 nextjs]$ sudo env PATH=$PATH:/usr/bin /usr/lib/nodejs24/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user

                        -------------

__/\\\\\\\\\\\\\____/\\\\____________/\\\\____/\\\\\\\\\_____
 _\/\\\/////////\\\_\/\\\\\\________/\\\\\\__/\\\///////\\\___
  _\/\\\_______\/\\\_\/\\\//\\\____/\\\//\\\_\///______\//\\\__
   _\/\\\\\\\\\\\\\/__\/\\\\///\\\/\\\/_\/\\\___________/\\\/___
    _\/\\\/////////____\/\\\__\///\\\/___\/\\\________/\\\//_____
     _\/\\\_____________\/\\\____\///_____\/\\\_____/\\\//________
      _\/\\\_____________\/\\\_____________\/\\\___/\\\/___________
       _\/\\\_____________\/\\\_____________\/\\\__/\\\\\\\\\\\\\\\_
        _\///______________\///______________\///__\///////////////__


                          Runtime Edition

        PM2 is a Production Process Manager for Node.js applications
                     with a built-in Load Balancer.

                Start and Daemonize any application:
                $ pm2 start app.js

                Load Balance 4 instances of api.js:
                $ pm2 start api.js -i 4

                Monitor in production:
                $ pm2 monitor

                Make pm2 auto-boot at server restart:
                $ pm2 startup

                To go further checkout:
                http://pm2.io/


                        -------------

[PM2] Init System found: systemd
Platform systemd
Template
[Unit]
Description=PM2 process manager
Documentation=https://pm2.keymetrics.io/
After=network.target

[Service]
Type=forking
User=ec2-user
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity
Environment=PATH=/home/ec2-user/.local/bin:/home/ec2-user/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/usr/bin:/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin
Environment=PM2_HOME=/home/ec2-user/.pm2
PIDFile=/home/ec2-user/.pm2/pm2.pid
Restart=on-failure

ExecStart=/usr/lib/nodejs24/lib/node_modules/pm2/bin/pm2 resurrect
ExecReload=/usr/lib/nodejs24/lib/node_modules/pm2/bin/pm2 reload all
ExecStop=/usr/lib/nodejs24/lib/node_modules/pm2/bin/pm2 kill

[Install]
WantedBy=multi-user.target

Target path
/etc/systemd/system/pm2-ec2-user.service
Command list
[ 'systemctl enable pm2-ec2-user' ]
[PM2] Writing init configuration in /etc/systemd/system/pm2-ec2-user.service
[PM2] Making script booting at startup...
[PM2] [-] Executing: systemctl enable pm2-ec2-user...
Created symlink /etc/systemd/system/multi-user.target.wants/pm2-ec2-user.service → /etc/systemd/system/pm2-ec2-user.service.
[PM2] [v] Command successfully executed.
+---------------------------------------+
[PM2] Freeze a process list on reboot via:
$ pm2 save

[PM2] Remove init script via:
$ pm2 unstartup systemd
```

</details>
