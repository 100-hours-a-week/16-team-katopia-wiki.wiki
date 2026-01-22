# 인스턴스 재시작 시
- 인스턴스 재시작 시 리눅스 시스템 관리자인 systemd에게 명령하여 next.js를 재시작하도록 설정합니다. 아래 `sudo env ~` 명령어를 통해 설정합니다.
```
[ec2-user@ip-10-0-1-170 nextjs]$ pm2 startup
[PM2] Init System found: systemd
[PM2] To setup the Startup Script, copy/paste the following command:
sudo env PATH=$PATH:/usr/bin /usr/lib/nodejs24/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user
```


```
```