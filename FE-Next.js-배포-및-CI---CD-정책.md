# 개요
```
# 유저를 root에서 ec2-user로 변경
su ec2-user

# nextjs 프로세스 상태 확인 개요
pm2 status

# nextjs 실시간 로그(100줄만 출력)
pm2 logs nextjs --lines 100

# nextjs 프로세스 상세 정보
pm2 describe nextjs
```

# pm2 사용
pm2는 node.js 프로그램을 위한 프로세스 매니저입니다. [pm2 공식문서](https://pm2.keymetrics.io/docs/usage/quick-start/) 를 참고하여 진행하였습니다. 프로세스 및 로그 관리가 용이하여 선택하였습니다. 아래는 공식 문서에 나와있는 pm2 개요입니다.


`PM2 is a daemon process manager that will help you manage and keep your application online. Getting started with PM2 is straightforward, it is offered as a simple and intuitive CLI, installable via NPM.`

# 캐싱 전략
```
      # npm 의존성 캐시: setup-node에서 처리
      - name: Set up Node 20 (+ npm dependency cache)
        id: setup_node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: |
            package-lock.json
            **/package-lock.json

      # "중간 산출물" 캐시 (Next.js 빌드 캐시)
      - name: Cache Next.js build cache (.next/cache)
        id: cache_next_cache
        uses: actions/cache@v4
        with:
          path: .next/cache
          key: next-cache-${{ runner.os }}-${{ hashFiles('package-lock.json', '**/package-lock.json', 'next.config.*', 'tsconfig.json') }}
          restore-keys: |
            next-cache-${{ runner.os }}-
```
Github Actions의 중앙 캐시 서버를 활용하여 빌드 시간을 최적화합니다. `setup-node@v4`를 통해 가상 환경의 글로벌 패키지 저장소(`~/.npm`)를 캐싱합니다.
- 동작 원리: `npm ci`는 실행 시 `node_modules`를 매번 초기화하지만, 의존성 설치 시 인터넷(npm registry)에서 매번 다운로드 하는 대신 캐싱된 `~/.npm`에서 파일을 복사해옵니다.
- 장점: 네트워크 대역폭 사용량을 줄이고 의존성 설치 속도를 획기적으로 개선합니다.
- 참고: 현재 빌드 안정성(운영체제 차이 등)을 위해 CI 결과물에서 `node_modules`를 제외하고 압축 전송하므로, 배포 서버에서는 캐싱된 데이터를 바탕으로 `npm ci`를 수행하여 환경을 동일하게 재현합니다.

프로젝트의 빌드 속도를 높이고 GitHub Actions의 리소스를 효율적으로 사용하기 위해 `actions/cache@v4`를 사용하여 빌드 결과물 캐싱을 적용합니다.

- 캐싱 대상: `.next/cache`
- Next.js 빌드 과정에서 생성되는 중간 산출물을 캐싱합니다. 이 폴더에는 다음과 같은 핵심 데이터가 포함됩니다.
- **SWC Cache**: Rust 기반 컴파일러인 SWC가 TypeScript 코드를 JavaScript로 변환한 결과물입니다.
- **Webpack Cache**: 수많은 모듈 간의 의존성을 분석하고 번들링(하나로 묶기)한 중간 데이터입니다.

## 주요 도구 설명
| 도구명 | 역할 | 선택 이유 |
| :--- | :--- | :--- |
| **SWC** | 언어 컴파일러 (TS -> JS) | Rust로 작성되어 기존 Babel 대비 압도적인 속도를 제공합니다. |
| **Webpack** | 모듈 번들러 | 파편화된 파일들을 브라우저에 최적화된 덩어리(Bundle)로 묶어 전송 효율을 높입니다. |

## GitHub Actions 설정
`package-lock.json` 및 설정 파일들의 해시값을 키(Key)로 사용하여 캐시를 식별합니다. 내용이 변경되지 않았다면 이전 빌드의 결과물을 그대로 재사용합니다.

# 인스턴스 재시작 시 nextjs 애플리케이션 자동 실행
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

# 로그 수집 데이터 저장 정책
현재는 pm2를 사용하여 로그를 자동으로 생성하고 있습니다. 이때 로그가 무한히 쌓이게 되는 형상이니 pm2-logrotate를 이용해 오래된 로그를 지우는 등의 처리를 합니다.

## PM2 Logrotate 주요 설정 요약

| 설정 항목 | 값 | 설명 |
| :--- | :--- | :--- |
| `max_size` | `10M` | 로그 파일이 **10MB**가 되면 새로운 파일로 분리합니다. |
| `retain` | `30` | 분리된 로그 파일을 최대 **30개**까지 보관하고 나머지는 삭제합니다. |
| `workerInterval` | `30` | 30초마다 현재 로그 파일의 크기를 체크합니다. |
| `rotateInterval` | `0 0 * * *` | 파일 크기와 상관없이 **매일 자정(00:00)**에 무조건 로그를 순환합니다. |
| `dateFormat` | `YYYY-MM-DD_HH-mm-ss` | 순환된 로그 파일명 뒤에 붙을 날짜 및 시간 형식입니다. |
| `compress` | `false` | 이전 로그 파일을 압축(.gz)할지 여부입니다. (현재 비활성) |

## 로그 저장 흐름
1. 실시간 기록: nextjs-out.log와 nextjs-error.log를 파일에 즉시 기록합니다.
2. pm2-logrotate가 workerInterval 마다 파일들의 크기를 체크합니다.
3. 파일 크기가 지정된 max_size 크기를 넘거나 rotateInterval가 지나면 파일의 이름을 dateFormat에 지정한대로 저장합니다.
4. 이후 즉시 비어있는 새로운 nextjs-out.log 또는 nextjs-error.log 파일을 생성합니다.

## 관련 관리 명령어
```bash
# 전체 설정 값 확인
pm2 conf pm2-logrotate

# 보관 개수 수정 (예: 60개)
pm2 set pm2-logrotate:retain 60

# 설정 변경 후 모니터링
pm2 logs pm2-logrotate
```


<details>
<summary>클릭하여 pm2-logrotate 설치 로그 보기</summary>
```
[ec2-user@ip-10-0-1-170 ~]$ pm2 install pm2-logrotate
[PM2][Module] Installing NPM pm2-logrotate module
[PM2][Module] Calling [NPM] to install pm2-logrotate ...
(node:23056) [DEP0060] DeprecationWarning: The `util._extend` API is deprecated. Please use Object.assign() instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
(node:23056) [DEP0190] DeprecationWarning: Passing args to a child process with shell option true can lead to security vulnerabilities, as the arguments are not escaped, only concatenated.

added 161 packages in 8s

21 packages are looking for funding
  run `npm fund` for details
[PM2][Module] Module downloaded
[PM2][WARN] Applications pm2-logrotate not running, starting...
[PM2] App [pm2-logrotate] launched (1 instances)
Module: pm2-logrotate
$ pm2 set pm2-logrotate:max_size 10M
$ pm2 set pm2-logrotate:retain 30
$ pm2 set pm2-logrotate:compress false
$ pm2 set pm2-logrotate:dateFormat YYYY-MM-DD_HH-mm-ss
$ pm2 set pm2-logrotate:workerInterval 30
$ pm2 set pm2-logrotate:rotateInterval 0 0 * * *
$ pm2 set pm2-logrotate:rotateModule true
Modules configuration. Copy/Paste line to edit values.
[PM2][Module] Module successfully installed and launched
[PM2][Module] Checkout module options: `$ pm2 conf`
┌────┬──────────────────┬─────────────┬─────────┬─────────┬──────────┬────────┬──────┬───────────┬──────────┬──────────┬──────────┬──────────┐
│ id │ name             │ namespace   │ version │ mode    │ pid      │ uptime │ ↺    │ status    │ cpu      │ mem      │ user     │ watching │
├────┼──────────────────┼─────────────┼─────────┼─────────┼──────────┼────────┼──────┼───────────┼──────────┼──────────┼──────────┼──────────┤
│ 0  │ nextjs           │ default     │ N/A     │ fork    │ 7187     │ 5h     │ 0    │ online    │ 0%       │ 65.4mb   │ ec2-user │ disabled │
└────┴──────────────────┴─────────────┴─────────┴─────────┴──────────┴────────┴──────┴───────────┴──────────┴──────────┴──────────┴──────────┘
Module
┌────┬──────────────────────────────┬───────────────┬──────────┬──────────┬──────┬──────────┬──────────┬──────────┐
│ id │ module                       │ version       │ pid      │ status   │ ↺    │ cpu      │ mem      │ user     │
├────┼──────────────────────────────┼───────────────┼──────────┼──────────┼──────┼──────────┼──────────┼──────────┤
│ 1  │ pm2-logrotate                │ 3.0.0         │ 23084    │ online   │ 0    │ 0%       │ 8.4mb    │ ec2-user │
└────┴──────────────────────────────┴───────────────┴──────────┴──────────┴──────┴──────────┴──────────┴──────────┘
```
</details>