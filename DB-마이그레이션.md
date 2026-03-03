# 마이그레이션 목적
서비스 인프라 구조를 변경하며 DB와 웹서버 마이그레이션이 필요한 상황이었습니다.
초기 구조는 기본 기능의 서비스를 빠르게 배포하기 위한 간단한 단일 인스턴스 구조였습니다.([초기구조 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)) 하나의 인스턴스 안에 백엔드 서버, 프론트엔드 서버, DB, 웹서버가 모두 포함된 구조였습니다.

빠르게 서비스를 배포한 후 해당 구조로 서비스를 원활하게 사용할 수 있는 동시접속자 수를 테스트했습니다.([부하테스트](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EB%B0%8F-%EC%84%A4%EA%B3%84)) 부하 테스트를 통해 초기 구조로 약 100명의 동시접속자 커버가 가능하다는 결과를 얻었습니다. 동시접속자가 100명이 넘으면 인스턴스의 CPU 사용량이 99%에 도달하며 응답 실패 증가와 속도가 느려지는 문제가 발생했습니다.

피크 타임에 조회가 느려지거나 서버가 터지지 않게 인프라를 탄력적으로 구성하여 꾸준한 조회 속도를 유지한다는 서비스 목표를 위해 인프라 구조를 변경했습니다.([변경 구조 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)) 구조에서 가장 큰 변경점은 로드밸런서를 AWS ALB로 변경하고, 인스턴스에 설치해 사용한 DB를 관리형 데이터베이스인 RDS를 사용한 것 입니다.

이미 초기 구조로 서비스를 릴리즈한 상태였고, 서비스의 목표로 서비스의 끊김을 최소화하고자 했기때문에 무중단 마이그레이션을 설계하게 되었습니다. 무중단 마이그레이션의 대상은 로드밸런서(웹서버)와 DB입니다.

# 마이그레이션 설계
## 목표
이번 마이그레이션의 목표는 **제로 데이터 손실과 짧은 다운타임**이었습니다. 서비스 중단 없이 마이그레이션을 해도 사용자 데이터 손실이 없도록 설계하기 위해 DB 마이그레이션에 집중했습니다.

## 설계
DB 마이그레이션은 크게 아래와 같은 순서로 설계했습니다.

1. Bulk Load
2. RDS에 dump import
3. mysql dump 정합성 검사
4. CDC
5. CDC 정합성 검사
6. 컷오버(트래픽 전환)

### Bulk Load
Mysql의 데이터를 백업하기 위해 mysqldump를 사용한 Bulk Load를 했습니다.
dump(스냅샷)이 만들어진 binlog 위치를 기록해둬(`T_dump`) 이 위치부터 CDC를 하도록 했습니다.

#### 구조
mysqldump를 만들고, RDS에 import하기 위해 저장할 장소가 필요했습니다.

1. S3
2. 인스턴스 EBS

스냅샷을 먼저 만들어본 결과 스냅샷의 크기가 크지 않았고, CDC를 위해 RDS에 접근 가능하도록 CDC 인스턴스를 추가하기 때문에 **CDC 인스턴스를 사용**하기로 했습니다. 내부 인스턴스를 사용하기 때문에 스냅샷이 외부 네트워크에 노출되는 문제도 방지할 수 있습니다. 
#### 정합성 검사
스냅샷에 대한 정합성 검사는 2가지로 설계했습니다

1. 스키마 정합성 검사
2. (임의 테이블 샘플 데이터 체크섬 검사)

기존 DB(SRC DB)에서 스키마만 추출하고, RDS에서도 스키마만 추출해 `diff`로 스키마가 같은지 확인합니다.
이때 덤프 날짜나 코멘트 등 환경 차이는 제거합니다. 스키마 정합성 검사로 테이블/인덱스/컬럼 정의 차이, routine/trigger/event 정의 차이, 메타 차이 등을 검사할 수 있습니다.

(임의 테이블 샘플 데이터 체크섬 검사 설명)

### CDC
Bulk Load 이후에 들어오는 데이터에 대한 정합성을 위해 CDC로 데이터를 RDS에 저장했습니다.
Debezium으로 기존 DB의 binlog를 읽고 Kafka에 넣은 후, RDS에 쓰도록 설계했습니다.

#### 구조
CDC를 위해서 기존 DB와 RDS에 모두 접근 가능하고 Debezium와 Kafka가 실행되는 인스턴스가 필요했습니다. RDS와 같은 프라이빗 서브넷에 CDC 인스턴스를 추가하고 보안그룹을 설정했습니다. 이 CDC 인스턴스의 Debezium의 MySql Source Connector가 퍼블릭 인스턴스에 있는 기존 DB로부터 binlog를 읽고 JDBC Sink Connector로 RDS에 쓰는 구조입니다.

#### Debezium
debezium-connect 컨테이너에서 두가지 Connector가 동작합니다.

1. MySql Source Connector
2. JDBC Sink Connector

MySql Source Connector는 SRC DB에 접속해 서비스 데이터베이스만 캡쳐합니다. 전체 풀스캔이 아닌 mysqldump에서 기록해둔 binlog 위치(`T_dump`)부터 binlog 스트리밍을 시작합니다. Bulk Load로 스냅샷을 import했기 때문에 변경된 binlog만 읽어 중복 저장을 방지합니다.

JDBC Sink Connector는 Kafka의 토픽(`fitcheck.fitcheck.*`)을 구독해 RDS에 SQL로 반영합니다.

#### Kafka
Debezium이 읽은 binlog를 바탕으로 Kafka에 이벤트를 발행합니다.
테이블로 토픽을 나누고(`fitcheck.fitcheck.<table>`) 이벤트를 발행했습니다.

#### 정합성 검사
CDC 정합성 검사는 3단계로 진행합니다.

1. 실시간 CDC 정합성 검사
2. write freeze 
3. 전체 버킷 체크섬 검사

실시간 CDC 정합성 검사는 CDC가 잘 되는 중인지 확인하는 검사입니다. SRC DB와 RDS의 카운트 비교를 통해 CDC의 반영 상태를 확인합니다. write freeze를 시작할 시점을 정할 수 있습니다.

write freeze는 제로 데이터 손실을 위해 추가했습니다. write freeze 없이 CDC lag가 0이 되는 시점에 컷오버를 하면 다운타임 없는 마이그레이션이 가능하지만 제로 데이터 손실을 가장 우선순위로 설계했기 때문에 write freeze를 도입하는 대신 다운타임을 최소화 하는 설계를 했습니다.

임의의 테이블에 대해 전체 체크섬 검사를 합니다. write freeze로 데이터를 고정시킨 후 SRC DB와 RDS에서 특정 테이블의 전체 row를 문자열로 정규화한 후 체크섬을 비교합니다.

### 컷오버
두 종류의 정합성 검사 후 검사 결과를 통과하면 컷오버를 진행합니다.
Route53에서 dev.fitcheck.kr을 ALB로 100% 보내서 컷오버를 진행합니다.

> 문제 발생 시 웹서버 레벨에서 컷오버

<details>
<summary>마이그레이션 스크립트</summary>

#### bulk-load.sh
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

#### cdc.sh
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

</details>

[MySQL Dump 정합성 검사](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/MySQL-Dump-%EC%A0%95%ED%95%A9%EC%84%B1-%EA%B2%80%EC%82%AC)

[CDC 정합성 체크](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/CDC-%EC%A0%95%ED%95%A9%EC%84%B1-%EC%B2%B4%ED%81%AC)

# 마이그레이션 테스트

# 마이그레이션 결과