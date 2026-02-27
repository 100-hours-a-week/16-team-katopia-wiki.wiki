# docker-compose.yml
<img width="80%" alt="db-migration only-db drawio (1)" src="https://github.com/user-attachments/assets/a096b02b-c650-4abc-9b62-e3c63aa7c5c8" />

```
[ec2-user@ip-11-0-21-52 cdc-migration]$ cat docker-compose.yml
services:
  kafka:
    image: confluentinc/cp-kafka:7.9.0
    container_name: cdc-migration-kafka-1
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: 'broker,controller'
      KAFKA_CONTROLLER_QUORUM_VOTERS: '1@kafka:9093'

      # 1. 리스너 설정 (0.0.0.0은 듣는 용도)
      KAFKA_LISTENERS: 'PLAINTEXT://:9092,CONTROLLER://:9093'
      # 2. 광고용 리스너 (반드시 구체적인 호스트명 명시)
      KAFKA_ADVERTISED_LISTENERS: 'PLAINTEXT://kafka:9092'
      # 3. 브로커 간 통신 리스너 명시 (이게 있어야 덮어쓰기를 방지합니다)
      KAFKA_INTER_BROKER_LISTENER_NAME: 'PLAINTEXT'

      KAFKA_CONTROLLER_LISTENER_NAMES: 'CONTROLLER'
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: 'CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT'
      CLUSTER_ID: 'MkU3OEVBNTcwNTJENDM2Qo'

      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1

  debezium-connect:
    image: debezium/connect:3.0.0.Final
    container_name: cdc-migration-debezium-connect-1
    ports:
      - "8083:8083"
    environment:
      BOOTSTRAP_SERVERS: kafka:9092
      GROUP_ID: 1
      CONFIG_STORAGE_TOPIC: my_connect_configs
      OFFSET_STORAGE_TOPIC: my_connect_offsets
      STATUS_STORAGE_TOPIC: my_connect_statuses
      CONNECT_PLUGIN_PATH: /kafka/connect
    depends_on:
      - kafka
```

# bulk-load.sh
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ cat bulk-load.sh
#!/bin/bash

set -e          # 명령어 하나라도 실패하면 즉시 중단
set -u          # 정의되지 않은 변수 사용 시 에러 발생 후 중단
set -o pipefail # 파이프라인(|) 중간의 명령어가 실패해도 실패로 간주

# 1. 환경 변수 설정
V1_HOST="dev.fitcheck.kr"
V1_USER="root"
V1_PASS="isth44%lla#@FIT"  # 실제 비밀번호로 수정
V1_DB="fitcheck"

V2_RDS_HOST="katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com"
V2_USER="katopia"
V2_PASS="EIT?acm5N9W-?w#]p3OAoP43q5y6"  # 실제 비밀번호로 수정
V2_DB="fitcheck"

CONNECT_URL="http://localhost:8083/connectors"

echo "### [Step 1] Bulk Load 위한 dump 파일 생성 ###"
# --source-data=2 옵션으로 binlog 위치를 주석으로 포함합니다.
mysqldump -h $V1_HOST -u $V1_USER -p$V1_PASS \
    --source-data=2 \
    --single-transaction \
    --databases $V1_DB > migration_dump.sql || { echo "❌ Step 1 실패"; exit 1; }

echo "### [Step 2] v2 RDS로 데이터 주입 ###"
mysql -h $V2_RDS_HOST -u $V2_USER -p$V2_PASS $V2_DB < migration_dump.sql
```

# cdc.sh
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ cat cdc.sh
#!/bin/bash

set -e          # 명령어 하나라도 실패하면 즉시 중단
set -u          # 정의되지 않은 변수 사용 시 에러 발생 후 중단
set -o pipefail # 파이프라인(|) 중간의 명령어가 실패해도 실패로 간주

# 1. 환경 변수 설정
V1_HOST="dev.fitcheck.kr"
V1_USER="root"
V1_PASS="isth44%lla#@FIT"  # 실제 비밀번호로 수정
V1_DB="fitcheck"

V2_RDS_HOST="katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com"
V2_USER="katopia"
V2_PASS="EIT?acm5N9W-?w#]p3OAoP43q5y6"  # 실제 비밀번호로 수정
V2_DB="fitcheck"

CONNECT_URL="http://localhost:8083/connectors"

echo "### [Step 3] Binlog Position 파싱 ###"
# MySQL 8.4의 'CHANGE REPLICATION SOURCE TO' 형식을 파싱합니다.
BINLOG_FILE=$(grep "SOURCE_LOG_FILE" migration_dump.sql | cut -d"'" -f2)
BINLOG_POS=$(grep "SOURCE_LOG_POS" migration_dump.sql | sed -e 's/.*SOURCE_LOG_POS=\([0-9]*\).*/\1/')

if [ -z "$BINLOG_FILE" ] || [ -z "$BINLOG_POS" ]; then
    echo "에러: Binlog 정보를 찾을 수 없습니다. 덤프 파일을 확인하세요."
    exit 1
fi

echo "추출된 시작 지점: $BINLOG_FILE / $BINLOG_POS"

echo "### [Step 4] Debezium Source Connector 등록/갱신 (v1 -> Kafka) ###"
curl -i -X PUT "$CONNECT_URL/mysql-source-connector/config" \
     -H "Content-Type: application/json" \
     -d "{
    \"connector.class\": \"io.debezium.connector.mysql.MySqlConnector\",
    \"database.hostname\": \"$V1_HOST\",
    \"database.port\": \"3306\",
    \"database.user\": \"$V1_USER\",
    \"database.password\": \"$V1_PASS\",
    \"database.server.id\": \"184054\",
    \"topic.prefix\": \"fitcheck\",
    \"database.include.list\": \"$V1_DB\",
    \"snapshot.mode\": \"schema_only_recovery\",
    \"schema.history.internal.kafka.bootstrap.servers\": \"kafka:9092\",
    \"schema.history.internal.kafka.topic\": \"schema-changes.fitcheck\",
    \"database.history.kafka.recovery.position.file\": \"$BINLOG_FILE\",
    \"database.history.kafka.recovery.position.pos\": \"$BINLOG_POS\"
}"

echo -e "\n### [Step 5] JDBC Sink Connector 등록/갱신 (Kafka -> v2 RDS) ###"
curl -i -X PUT "$CONNECT_URL/rds-sink-connector/config" \
     -H "Content-Type: application/json" \
     -d "{
    \"connector.class\": \"io.debezium.connector.jdbc.JdbcSinkConnector\",
    \"tasks.max\": \"1\",
    \"topics.regex\": \"fitcheck.fitcheck.(.*)\",
    \"connection.url\": \"jdbc:mysql://$V2_RDS_HOST:3306/$V2_DB\",
    \"connection.username\": \"$V2_USER\",
    \"connection.password\": \"$V2_PASS\",
    \"insert.mode\": \"upsert\",
    \"delete.enabled\": \"true\",
    \"primary.key.mode\": \"record_key\",
    \"table.name.format\": \"\${topic}\",
    \"schema.evolution.mode\": \"added\",
    \"transforms\": \"route\",
    \"transforms.route.type\": \"org.apache.kafka.connect.transforms.RegexRouter\",
    \"transforms.route.regex\": \"fitcheck.fitcheck.(.*)\",
    \"transforms.route.replacement\": \"\$1\",
    \"use.time.zone\": \"UTC\"
}"

echo -e "\n🎉 모든 마이그레이션 단계가 성공적으로 완료되었습니다!"
```

# 도커 재시작 systemd 설정
인스턴스가 문제가 생길 시 해당 컨테이너를 매번 켜줘야 할까 싶어서 설정을 했는데 생각해보면 데이터 이관은 필요할 때만 진행하고, 인스턴스 자체가 고장 나면 롤백 프로세스 등 의미가 없기 때문에 재시작은 취소해뒀습니다.
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ cat /etc/systemd/system/cdc-migration.service
[Unit]
Description=Docker Compose CDC Migration Stack
After=docker.service
Requires=docker.service

[Service]
Type=simple
WorkingDirectory=/home/ec2-user/cdc-migration
ExecStart=/usr/local/bin/docker-compose up
ExecStop=/usr/local/bin/docker-compose down
Restart=always
StandardOutput=syslog
StandardError=syslog

[Install]
WantedBy=multi-user.target
```

# v2 VPC의 CDC 인스턴스에서 v1 VPC의 dev 서버 mysql 접근 성공 확인
VPC peering을 통해 서로 다른 VPC에 존재하는 인스턴스끼리 통신이 가능한 것을 확인했습니다.
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ mysql -h dev.fitcheck.kr -u katopia -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 21483
Server version: 8.4.7 MySQL Community Server - GPL

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]>
```

# v2 VPC의 CDC 인스턴스에서 같은 VPC의 private subnet에 있는 RDS 접근 성공 확인
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ mysql -h katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com -u katopia -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1352
Server version: 8.4.7 Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]>
```

# binlog 기입을 위한 설정 확인
MySQL source connector에서 bulk load에 필요한 데이터를 binlog를 통해 가져오려면 해당 설정이 on 되어 있어야 한다.
```
mysql> SHOW VARIABLES LIKE 'log_bin';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| log_bin       | ON    |
+---------------+-------+
1 row in set (0.00 sec)
``` 

# Debezium의 플러그인 리스트
Debezium 3.0.0.Final에 설치 되어 있는 MySqlConnector와 JdbcSinkConnector를 사용하여 kafka에 있는 데이터를 v2의 RDS로 옮길 예정입니다.
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ curl -s http://localhost:8083/connector-plugins | jq
[
  {
    "class": "io.debezium.connector.jdbc.JdbcSinkConnector",
    "type": "sink",
    "version": "3.0.0.Final"
  },

...
 
  {
    "class": "io.debezium.connector.mysql.MySqlConnector",
    "type": "source",
    "version": "3.0.0.Final"
  },

...

]
```

# cdc.sh 실행 후 Debezium 플러그인 실행 결과 보기
cdc.sh 실행 후 docker-compose logs -f를 통해 로그를 볼 수 있는데 그 전에 성공적으로 connector가 등록 되었는지 확인하기 위해서는 해당 작업이 필요합니다. FAILED라고 되어 있다면 스크립트의 변수를 잘 설정했는지 확인이 필요합니다.
```
[ec2-user@ip-11-0-21-52 cdc-migration]$ curl -s http://localhost:8083/connectors?expand=status | jq
{
  "rds-sink-connector": {
    "status": {
      "name": "rds-sink-connector",
      "connector": {
        "state": "RUNNING",
        "worker_id": "172.30.0.3:8083"
      },
      "tasks": [
        {
          "id": 0,
          "state": "RUNNING",
          "worker_id": "172.30.0.3:8083"
        }
      ],
      "type": "sink"
    }
  },
  "mysql-source-connector": {
    "status": {
      "name": "mysql-source-connector",
      "connector": {
        "state": "RUNNING",
        "worker_id": "172.30.0.3:8083"
      },
      "tasks": [
        {
          "id": 0,
          "state": "RUNNING",
          "worker_id": "172.30.0.3:8083"
        }
      ],
      "type": "source"
    }
  }
}
```

# 커넥터 삭제 및 연결된 커넥터 보기
```
# 커넥터 삭제
curl -X DELETE http://localhost:8083/connectors/mysql-source-connector
curl -X DELETE http://localhost:8083/connectors/rds-sink-connector

# 연결된 커넥터 보기
curl -X GET http://localhost:8083/connectors 
```

# Bulk load + CDC 실행 결과 출력

```
[ec2-user@ip-11-0-21-52 cdc-migration]$ ./cdc.sh
### [Step 1] Bulk Load 위한 dump 파일 생성 ###
mysqldump: [Warning] Using a password on the command line interface can be insecure.
### [Step 2] v2 RDS로 데이터 주입 ###
mysql: [Warning] Using a password on the command line interface can be insecure.
### [Step 3] Binlog Position 파싱 ###
추출된 시작 지점: binlog.000018 / 112343444
### [Step 4] Debezium Source Connector 등록/갱신 (v1 -> Kafka) ###
HTTP/1.1 200 OK
Date: Wed, 25 Feb 2026 07:23:48 GMT
Content-Type: application/json
Content-Length: 715
Server: Jetty(9.4.54.v20240208)

{"name":"mysql-source-connector","config":{"connector.class":"io.debezium.connector.mysql.MySqlConnector","database.hostname":"dev.fitcheck.kr","database.port":"3306","database.user":"root","database.password":"isth44%lla#@FIT","database.server.id":"184054","topic.prefix":"fitcheck","database.include.list":"fitcheck","snapshot.mode":"schema_only_recovery","schema.history.internal.kafka.bootstrap.servers":"kafka:9092","schema.history.internal.kafka.topic":"schema-changes.fitcheck","database.history.kafka.recovery.position.file":"binlog.000018","database.history.kafka.recovery.position.pos":"112343444","name":"mysql-source-connector"},"tasks":[{"connector":"mysql-source-connector","task":0}],"type":"source"}
### [Step 5] JDBC Sink Connector 등록/갱신 (Kafka -> v2 RDS) ###
HTTP/1.1 200 OK
Date: Wed, 25 Feb 2026 07:23:48 GMT
Content-Type: application/json
Content-Length: 790
Server: Jetty(9.4.54.v20240208)

{"name":"rds-sink-connector","config":{"connector.class":"io.debezium.connector.jdbc.JdbcSinkConnector","tasks.max":"1","topics.regex":"fitcheck.fitcheck.(.*)","connection.url":"jdbc:mysql://katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com:3306/fitcheck","connection.username":"katopia","connection.password":"EIT?acm5N9W-?w#]p3OAoP43q5y6","insert.mode":"upsert","delete.enabled":"true","primary.key.mode":"record_key","table.name.format":"${topic}","schema.evolution.mode":"added","transforms":"route","transforms.route.type":"org.apache.kafka.connect.transforms.RegexRouter","transforms.route.regex":"fitcheck.fitcheck.(.*)","transforms.route.replacement":"$1","use.time.zone":"UTC","name":"rds-sink-connector"},"tasks":[{"connector":"rds-sink-connector","task":0}],"type":"sink"}
🎉 모든 마이그레이션 단계가 성공적으로 완료되었습니다!
```