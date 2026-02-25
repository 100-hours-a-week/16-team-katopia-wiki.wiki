## 실시간 cdc 데이터 정합성 검사

1. votes 테이블 count확인 (compare_count.sh)
    
    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    
    # =========================
    # Connection / DB Settings
    # =========================
    DB_NAME="fitcheck"
    TABLE_NAME="votes"
    
    # SRC
    SRC_HOST="dev.fitcheck.kr"
    SRC_PORT="3306"
    SRC_USER="katopia"
    SRC_PASS='isth44%lla#@FIT'
    
    # RDS
    RDS_HOST="katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com"
    RDS_PORT="3306"
    RDS_USER="katopia"
    RDS_PASS='EIT?acm5N9W-?w#]p3OAoP43q5y6'
    
    # Output files
    SRC_OUT="src_${TABLE_NAME}_count.txt"
    RDS_OUT="rds_${TABLE_NAME}_count.txt"
    
    rm -f "$SRC_OUT" "$RDS_OUT"
    
    # -------------------------
    # Helper: choose timestamp column (updated_at > created_at > none)
    # -------------------------
    detect_time_col() {
      local host="$1" port="$2" user="$3" pass="$4"
      local col
    
      col=$(docker run --rm \
        -e MYSQL_PWD="$pass" \
        mysql:8.4 \
        mysql \
          -h "$host" -P "$port" -u "$user" \
          --protocol=TCP \
          -N -s \
          -e "SELECT CASE
                WHEN EXISTS (
                  SELECT 1
                  FROM information_schema.columns
                  WHERE table_schema='${DB_NAME}'
                    AND table_name='${TABLE_NAME}'
                    AND column_name='updated_at'
                ) THEN 'updated_at'
                WHEN EXISTS (
                  SELECT 1
                  FROM information_schema.columns
                  WHERE table_schema='${DB_NAME}'
                    AND table_name='${TABLE_NAME}'
                    AND column_name='created_at'
                ) THEN 'created_at'
                ELSE ''
              END;" || true)
    
      echo "$col"
    }
    
    # -------------------------
    # Helper: write count snapshot
    # -------------------------
    write_snapshot() {
      local host="$1" port="$2" user="$3" pass="$4" out="$5"
      local time_col="$6"
      local sql
    
      if [[ -n "$time_col" ]]; then
        sql="
    SELECT COUNT(*) AS cnt,
           COALESCE(DATE_FORMAT(MAX(${time_col}), '%Y-%m-%d %H:%i:%s'),'NULL') AS max_${time_col}
    FROM ${DB_NAME}.${TABLE_NAME};
    "
      else
        sql="
    SELECT COUNT(*) AS cnt
    FROM ${DB_NAME}.${TABLE_NAME};
    "
      fi
    
      docker run --rm \
        -e MYSQL_PWD="$pass" \
        mysql:8.4 \
        mysql \
          -h "$host" -P "$port" -u "$user" \
          --protocol=TCP \
          -N -s \
          -e "$sql" > "$out"
    }
    
    echo "[1/4] 컬럼 확인 (updated_at / created_at)"
    SRC_TIME_COL=$(detect_time_col "$SRC_HOST" "$SRC_PORT" "$SRC_USER" "$SRC_PASS")
    RDS_TIME_COL=$(detect_time_col "$RDS_HOST" "$RDS_PORT" "$RDS_USER" "$RDS_PASS")
    
    echo "SRC time column: ${SRC_TIME_COL:-<none>}"
    echo "RDS time column: ${RDS_TIME_COL:-<none>}"
    
    if [[ "$SRC_TIME_COL" != "$RDS_TIME_COL" ]]; then
      echo "⚠️  SRC/RDS 타임 컬럼 구성이 다릅니다. 그래도 각자 기준으로 비교 진행합니다."
    fi
    
    echo "[2/4] SRC count 스냅샷 생성 -> $SRC_OUT"
    write_snapshot "$SRC_HOST" "$SRC_PORT" "$SRC_USER" "$SRC_PASS" "$SRC_OUT" "$SRC_TIME_COL"
    
    echo "[3/4] RDS count 스냅샷 생성 -> $RDS_OUT"
    write_snapshot "$RDS_HOST" "$RDS_PORT" "$RDS_USER" "$RDS_PASS" "$RDS_OUT" "$RDS_TIME_COL"
    
    echo "[4/4] diff 비교"
    set +e
    diff -u "$SRC_OUT" "$RDS_OUT"
    DIFF_EXIT=$?
    set -e
    
    echo
    if [[ $DIFF_EXIT -eq 0 ]]; then
      echo "✅ 동일 (count + max timestamp 기준)"
    elif [[ $DIFF_EXIT -eq 1 ]]; then
      echo "❌ 차이 있음"
    else
      echo "⚠️ diff 실행 오류 (exit=$DIFF_EXIT)"
    fi
    
    echo
    echo "[파일]"
    echo "- $SRC_OUT"
    echo "- $RDS_OUT"
    ```
    

## Cutover시 각 lag 및 CDC 데이터 확인

1. ec2 트래픽 0으로 전환 ([set-dev-zero.sh](http://set-dev-zero.sh/)) -write freeze
    
    ```bash
    #!/bin/bash
    set -euo pipefail
    
    HZ_ID="Z02705861FXKZEPGCP7CX"
    
    cat > /tmp/route53-dev-ec2-weight-0.json <<'EOF'
    {
      "Comment": "Set dev.fitcheck.kr EC2 weighted record to 0",
      "Changes": [
        {
          "Action": "UPSERT",
          "ResourceRecordSet": {
            "Name": "dev.fitcheck.kr.",
            "Type": "A",
            "SetIdentifier": "dev-bigbang",
            "Weight": 0,
            "TTL": 60,
            "ResourceRecords": [
              { "Value": "13.209.83.32" }
            ]
          }
        }
      ]
    }
    EOF
    
    echo "[INFO] Applying change: dev.fitcheck.kr EC2(dev-bigbang) -> weight 0"
    CHANGE_ID=$(
      aws route53 change-resource-record-sets \
        --hosted-zone-id "$HZ_ID" \
        --change-batch file:///tmp/route53-dev-ec2-weight-0.json \
        --query 'ChangeInfo.Id' \
        --output text
    )
    
    echo "[INFO] Change submitted: $CHANGE_ID"
    aws route53 get-change --id "$CHANGE_ID" \
      --query 'ChangeInfo.{Id:Id,Status:Status,SubmittedAt:SubmittedAt}' \
      --output table
    ```
    
2. ec2 에서 특정 테이블 체크섬 확인 
    
    ```bash
    #!/usr/bin/env bash
    
    # =========================
    # Whole-script timeout wrapper
    # =========================
    SCRIPT_TIMEOUT_SEC="${SCRIPT_TIMEOUT_SEC:-120}"   # 전체 스크립트 제한시간 (기본 120초)
    if [[ "${CHECKSUM_TIMEOUT_WRAPPED:-0}" != "1" ]]; then
      exec timeout --foreground --kill-after=5s "${SCRIPT_TIMEOUT_SEC}s" \
        env CHECKSUM_TIMEOUT_WRAPPED=1 SCRIPT_TIMEOUT_SEC="${SCRIPT_TIMEOUT_SEC}" \
        bash "$0" "$@"
    fi
    
    set -euo pipefail
    
    # =========================
    # Connection / DB Settings
    # =========================
    DB_NAME="fitcheck"
    TABLE_NAME="votes"
    PK_EXPR="id"
    BUCKET_COUNT=128
    
    # mysql_docker 호출 타임아웃 (각 쿼리 단위)
    MYSQL_CMD_TIMEOUT_SEC="${MYSQL_CMD_TIMEOUT_SEC:-20}"
    
    # SRC (✅ 도메인 대신 EC2 직접 IP 사용)
    SRC_HOST="13.209.83.32"
    SRC_PORT="3306"
    SRC_USER="katopia"
    SRC_PASS='isth44%lla#@FIT'
    
    # RDS
    RDS_HOST="katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com"
    RDS_PORT="3306"
    RDS_USER="katopia"
    RDS_PASS='EIT?acm5N9W-?w#]p3OAoP43q5y6'
    
    # Output files
    SRC_OUT="src_${TABLE_NAME}_bucket.txt"
    RDS_OUT="rds_${TABLE_NAME}_bucket.txt"
    
    # Temp files
    SRC_SCHEMA_FP=".src_${TABLE_NAME}_schema_fp.txt"
    RDS_SCHEMA_FP=".rds_${TABLE_NAME}_schema_fp.txt"
    SRC_EXPR_FILE=".src_${TABLE_NAME}_checksum_expr.txt"
    RDS_EXPR_FILE=".rds_${TABLE_NAME}_checksum_expr.txt"
    
    rm -f "$SRC_OUT" "$RDS_OUT" "$SRC_SCHEMA_FP" "$RDS_SCHEMA_FP" "$SRC_EXPR_FILE" "$RDS_EXPR_FILE"
    
    # timeout 종료 시 안내 로그
    trap '
    rc=$?
    if [[ $rc -eq 124 ]]; then
      echo "❌ 전체 스크립트 타임아웃(${SCRIPT_TIMEOUT_SEC}s)으로 종료되었습니다." >&2
    fi
    exit $rc
    ' EXIT
    
    # -------------------------
    # Helper: run mysql in docker
    # -------------------------
    mysql_docker() {
      local host="$1" port="$2" user="$3" pass="$4" sql="$5"
    
      timeout --foreground --kill-after=3s "${MYSQL_CMD_TIMEOUT_SEC}s" \
        docker run --rm \
          -e MYSQL_PWD="$pass" \
          mysql:8.4 \
          mysql \
            -h "$host" -P "$port" -u "$user" \
            --protocol=TCP \
            --connect-timeout=3 \
            -N -s \
            -e "$sql"
    }
    
    # -------------------------
    # Schema fingerprint (컬럼 순서/타입 비교용)
    # -------------------------
    schema_fingerprint_sql="
    SELECT GROUP_CONCAT(
             CONCAT(
               ORDINAL_POSITION, ':',
               COLUMN_NAME, ':',
               DATA_TYPE, ':',
               IFNULL(NUMERIC_PRECISION,''), ':',
               IFNULL(NUMERIC_SCALE,''), ':',
               IFNULL(DATETIME_PRECISION,''), ':',
               IS_NULLABLE
             )
             ORDER BY ORDINAL_POSITION
             SEPARATOR '|'
           ) AS schema_fp
    FROM information_schema.columns
    WHERE table_schema='${DB_NAME}'
      AND table_name='${TABLE_NAME}';
    "
    
    # -------------------------
    # Build checksum column expression (모든 컬럼 자동 포함)
    # - datetime/timestamp/date/time: 포맷 고정
    # - 그 외: CAST(... AS CHAR)
    # ※ 중요: 백틱(`)은 셸에서 command substitution 되므로 \` 로 escape
    # -------------------------
    checksum_expr_sql="
    SET SESSION group_concat_max_len = 1024 * 1024;
    SELECT GROUP_CONCAT(
             CASE
               WHEN DATA_TYPE IN ('datetime','timestamp') THEN
                 CONCAT('COALESCE(DATE_FORMAT(\`', COLUMN_NAME, '\`, ''%Y-%m-%d %H:%i:%s.%f''), ''NULL'')')
               WHEN DATA_TYPE = 'date' THEN
                 CONCAT('COALESCE(DATE_FORMAT(\`', COLUMN_NAME, '\`, ''%Y-%m-%d''), ''NULL'')')
               WHEN DATA_TYPE = 'time' THEN
                 CONCAT('COALESCE(DATE_FORMAT(\`', COLUMN_NAME, '\`, ''%H:%i:%s''), ''NULL'')')
               ELSE
                 CONCAT('COALESCE(CAST(\`', COLUMN_NAME, '\` AS CHAR), ''NULL'')')
             END
             ORDER BY ORDINAL_POSITION
             SEPARATOR ', '
           ) AS checksum_expr
    FROM information_schema.columns
    WHERE table_schema='${DB_NAME}'
      AND table_name='${TABLE_NAME}';
    "
    
    echo "[1/7] votes 테이블 스키마 fingerprint 조회 (SRC/RDS)"
    mysql_docker "$SRC_HOST" "$SRC_PORT" "$SRC_USER" "$SRC_PASS" "$schema_fingerprint_sql" > "$SRC_SCHEMA_FP"
    mysql_docker "$RDS_HOST" "$RDS_PORT" "$RDS_USER" "$RDS_PASS" "$schema_fingerprint_sql" > "$RDS_SCHEMA_FP"
    
    if ! diff -u "$SRC_SCHEMA_FP" "$RDS_SCHEMA_FP" >/dev/null; then
      echo "❌ votes 테이블 스키마가 SRC/RDS에서 다릅니다. 체크섬 비교 전에 스키마를 먼저 맞추세요."
      echo
      echo "=== schema fingerprint diff ==="
      diff -u "$SRC_SCHEMA_FP" "$RDS_SCHEMA_FP" || true
      exit 1
    fi
    
    echo "[2/7] 체크섬 컬럼식 자동 생성 (모든 컬럼 포함)"
    mysql_docker "$SRC_HOST" "$SRC_PORT" "$SRC_USER" "$SRC_PASS" "$checksum_expr_sql" | tail -n 1 > "$SRC_EXPR_FILE"
    mysql_docker "$RDS_HOST" "$RDS_PORT" "$RDS_USER" "$RDS_PASS" "$checksum_expr_sql" | tail -n 1 > "$RDS_EXPR_FILE"
    
    if ! diff -u "$SRC_EXPR_FILE" "$RDS_EXPR_FILE" >/dev/null; then
      echo "❌ 체크섬 컬럼식 생성 결과가 다릅니다 (스키마/타입 차이 가능성)."
      echo
      echo "=== checksum expr diff ==="
      diff -u "$SRC_EXPR_FILE" "$RDS_EXPR_FILE" || true
      exit 1
    fi
    
    CHECKSUM_EXPR="$(cat "$SRC_EXPR_FILE")"
    if [[ -z "${CHECKSUM_EXPR}" ]]; then
      echo "❌ 체크섬 컬럼식이 비어 있습니다. 테이블/권한/스키마를 확인하세요."
      exit 1
    fi
    
    # -------------------------
    # Build bucket checksum query (전체 rows 대상)
    # -------------------------
    build_bucket_query() {
      cat <<SQL
    SELECT
      MOD(${PK_EXPR}, ${BUCKET_COUNT}) AS bucket,
      COUNT(*) AS cnt,
      COALESCE(
        SUM(
          CAST(
            CRC32(
              CONCAT_WS('#', ${CHECKSUM_EXPR})
            ) AS UNSIGNED
          )
        ),
        0
      ) AS checksum_sum
    FROM ${DB_NAME}.${TABLE_NAME}
    GROUP BY MOD(${PK_EXPR}, ${BUCKET_COUNT})
    ORDER BY bucket;
    SQL
    }
    
    BUCKET_SQL="$(build_bucket_query)"
    
    echo "[3/7] SRC 버킷 체크섬 생성 -> ${SRC_OUT}"
    mysql_docker "$SRC_HOST" "$SRC_PORT" "$SRC_USER" "$SRC_PASS" "$BUCKET_SQL" > "$SRC_OUT"
    
    echo "[4/7] RDS 버킷 체크섬 생성 -> ${RDS_OUT}"
    mysql_docker "$RDS_HOST" "$RDS_PORT" "$RDS_USER" "$RDS_PASS" "$BUCKET_SQL" > "$RDS_OUT"
    
    echo "[5/7] diff 비교"
    set +e
    diff -u "$SRC_OUT" "$RDS_OUT"
    DIFF_EXIT=$?
    set -e
    
    echo "[6/7] 요약"
    if [[ $DIFF_EXIT -eq 0 ]]; then
      echo "✅ 버킷 체크섬 동일 (votes 전체 rows 기준)"
    elif [[ $DIFF_EXIT -eq 1 ]]; then
      echo "❌ 버킷 체크섬 불일치 (votes 전체 rows 기준)"
      echo "   -> 어느 버킷이 다른지 위 diff에서 확인 가능"
    else
      echo "⚠️ diff 실행 오류 (exit=$DIFF_EXIT)"
    fi
    
    echo "[7/7] 파일"
    echo "- $SRC_OUT"
    echo "- $RDS_OUT"
    echo "- $SRC_SCHEMA_FP / $RDS_SCHEMA_FP"
    echo "- $SRC_EXPR_FILE / $RDS_EXPR_FILE"
    
    # -------------------------
    # Final exit code for orchestrator
    # 0 = checksum match (success)
    # 1 = checksum mismatch (retryable)
    # 2 = diff/runtime abnormal error
    # 124 = whole-script timeout (from timeout wrapper)
    # -------------------------
    if [[ $DIFF_EXIT -eq 0 ]]; then
      exit 0
    elif [[ $DIFF_EXIT -eq 1 ]]; then
      exit 1
    else
      exit 2
    fi
    ```
    
3. cutover ([set-alb-dev-100.sh](http://set-alb-dev-100.sh/))
    
    ```bash
    #!/bin/bash
    set -euo pipefail
    
    HZ_ID="Z02705861FXKZEPGCP7CX"
    
    cat > /tmp/route53-dev-alb-weight-100.json <<'EOF'
    {
      "Comment": "Set dev.fitcheck.kr ALB weighted record to 100",
      "Changes": [
        {
          "Action": "UPSERT",
          "ResourceRecordSet": {
            "Name": "dev.fitcheck.kr.",
            "Type": "A",
            "SetIdentifier": "katopia-docker",
            "Weight": 100,
            "AliasTarget": {
              "HostedZoneId": "ZWKZPGTI48KDX",
              "DNSName": "dualstack.katopia-docker-alb-1670331175.ap-northeast-2.elb.amazonaws.com.",
              "EvaluateTargetHealth": true
            }
          }
        }
      ]
    }
    EOF
    
    echo "[INFO] Applying change: dev.fitcheck.kr ALB(katopia-docker) -> weight 100"
    CHANGE_ID=$(
      aws route53 change-resource-record-sets \
        --hosted-zone-id "$HZ_ID" \
        --change-batch file:///tmp/route53-dev-alb-weight-100.json \
        --query 'ChangeInfo.Id' \
        --output text
    )
    
    echo "[INFO] Change submitted: $CHANGE_ID"
    aws route53 get-change --id "$CHANGE_ID" \
      --query 'ChangeInfo.{Id:Id,Status:Status,SubmittedAt:SubmittedAt}' \
      --output table
    ```
    

# 결론

1. write freeze 적용
2. 테이블 체크섬 확인 스크립트
3. cutover

# 시나리오

1,2번 순차적으로 성공시 3번 실행

중간에 실패시 롤백 스크립트 자동 적용.

해당 전체 스크립트 시간도 측정해야함.

- 롤백 스크립트
    
    ```bash
    #!/bin/bash
    set -euo pipefail
    
    HZ_ID="Z02705861FXKZEPGCP7CX"
    
    cat > /tmp/route53-shift-to-bigbang-100.json <<'EOF'
    {
      "Comment": "Shift fitcheck.kr weighted traffic: bigbang 0->100, docker 100->0",
      "Changes": [
        {
          "Action": "UPSERT",
          "ResourceRecordSet": {
            "Name": "fitcheck.kr.",
            "Type": "A",
            "SetIdentifier": "katopia-bigbang",
            "Weight": 100,
            "TTL": 300,
            "ResourceRecords": [
              { "Value": "43.200.1.238" }
            ]
          }
        },
        {
          "Action": "UPSERT",
          "ResourceRecordSet": {
            "Name": "fitcheck.kr.",
            "Type": "A",
            "SetIdentifier": "katopia-docker",
            "Weight": 0,
            "AliasTarget": {
              "HostedZoneId": "ZWKZPGTI48KDX",
              "DNSName": "dualstack.katopia-docker-alb-1670331175.ap-northeast-2.elb.amazonaws.com.",
              "EvaluateTargetHealth": true
            }
          }
        }
      ]
    }
    EOF
    
    echo "[INFO] Applying Route53 weighted shift (bigbang=100, docker=0)..."
    CHANGE_ID=$(
      aws route53 change-resource-record-sets \
        --hosted-zone-id "$HZ_ID" \
        --change-batch file:///tmp/route53-shift-to-bigbang-100.json \
        --query 'ChangeInfo.Id' \
        --output text
    )
    
    echo "[INFO] Change submitted: $CHANGE_ID"
    echo "[INFO] Checking status..."
    aws route53 get-change --id "$CHANGE_ID" \
      --query 'ChangeInfo.{Id:Id,Status:Status,SubmittedAt:SubmittedAt}' \
      --output table
    
    echo "[INFO] Done. (TTL=300s라 클라이언트 DNS 캐시 때문에 체감 반영은 지연될 수 있음)"
    ```