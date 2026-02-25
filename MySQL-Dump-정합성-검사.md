1. 각 환경에서 스키마만 덤프해서 비교 (compare_schema.sh )
    
    ```bash
    # 1) SRC schema dump
    docker run --rm \
      -e MYSQL_PWD='isth44%lla#@FIT' \
      mysql:8.4 \
      mysqldump \
        -h dev.fitcheck.kr \
        -P 3306 \
        -u katopia \
        --protocol=TCP \
        --no-data \
        --routines \
        --triggers \
        --events \
        --skip-comments \
        --skip-dump-date \
        --set-gtid-purged=OFF \
        --column-statistics=0 \
        fitcheck > src_schema.sql
    
    # 2) RDS schema dump
    docker run --rm \
      -e MYSQL_PWD='EIT?acm5N9W-?w#]p3OAoP43q5y6' \
      mysql:8.4 \
      mysqldump \
        -h katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com \
        -P 3306 \
        -u katopia \
        --protocol=TCP \
        --no-data \
        --routines \
        --triggers \
        --events \
        --skip-comments \
        --skip-dump-date \
        --set-gtid-purged=OFF \
        --column-statistics=0 \
        fitcheck > rds_schema.sql
    
    # 3) diff
    diff -u src_schema.sql rds_schema.sql
    ```
    
2. vote 테이블 id 기준 상위 10개 row 체크섬 비교 (compare_checksum.sh)
    
    ```bash
    #!/usr/bin/env bash
    set -euo pipefail
    
    # 비교 대상
    DB_NAME="fitcheck"
    TABLE_NAME="votes"
    TOP_N=10
    
    # SRC
    SRC_HOST="dev.fitcheck.kr"
    SRC_PORT="3306"
    SRC_USER="katopia"
    SRC_PASS='isth44%lla#@FIT'
    
    # TARGET (RDS)
    RDS_HOST="katopia-db.cf4aua8kqfwl.ap-northeast-2.rds.amazonaws.com"
    RDS_PORT="3306"
    RDS_USER="katopia"
    RDS_PASS='EIT?acm5N9W-?w#]p3OAoP43q5y6'
    
    # 출력 파일
    SRC_DUMP="src_${TABLE_NAME}_recent${TOP_N}.sql"
    RDS_DUMP="rds_${TABLE_NAME}_recent${TOP_N}.sql"
    SRC_ROWS="src_${TABLE_NAME}_recent${TOP_N}_inserts.sql"
    RDS_ROWS="rds_${TABLE_NAME}_recent${TOP_N}_inserts.sql"
    SRC_SHA="src_${TABLE_NAME}_recent${TOP_N}.sha256"
    RDS_SHA="rds_${TABLE_NAME}_recent${TOP_N}.sha256"
    
    rm -f "$SRC_DUMP" "$RDS_DUMP" "$SRC_ROWS" "$RDS_ROWS" "$SRC_SHA" "$RDS_SHA"
    
    echo "[1/5] SRC 최근 ${TOP_N}건 덤프 (id DESC LIMIT ${TOP_N})"
    docker run --rm \
      -e MYSQL_PWD="$SRC_PASS" \
      mysql:8.4 \
      mysqldump \
        -h "$SRC_HOST" \
        -P "$SRC_PORT" \
        -u "$SRC_USER" \
        --protocol=TCP \
        --no-create-info \
        --skip-triggers \
        --skip-comments \
        --skip-dump-date \
        --compact \
        --skip-extended-insert \
        --no-tablespaces \
        --set-gtid-purged=OFF \
        --column-statistics=0 \
        "$DB_NAME" "$TABLE_NAME" \
        --where="1 ORDER BY id DESC LIMIT ${TOP_N}" > "$SRC_DUMP"
    
    echo "[2/5] RDS 최근 ${TOP_N}건 덤프 (id DESC LIMIT ${TOP_N})"
    docker run --rm \
      -e MYSQL_PWD="$RDS_PASS" \
      mysql:8.4 \
      mysqldump \
        -h "$RDS_HOST" \
        -P "$RDS_PORT" \
        -u "$RDS_USER" \
        --protocol=TCP \
        --no-create-info \
        --skip-triggers \
        --skip-comments \
        --skip-dump-date \
        --compact \
        --skip-extended-insert \
        --no-tablespaces \
        --set-gtid-purged=OFF \
        --column-statistics=0 \
        "$DB_NAME" "$TABLE_NAME" \
        --where="1 ORDER BY id DESC LIMIT ${TOP_N}" > "$RDS_DUMP"
    
    echo "[3/5] INSERT 행만 추출 (환경차이 노이즈 제거)"
    awk '/^INSERT INTO /' "$SRC_DUMP" > "$SRC_ROWS"
    awk '/^INSERT INTO /' "$RDS_DUMP" > "$RDS_ROWS"
    
    echo "[4/5] 체크섬 계산 (sha256)"
    sha256sum "$SRC_ROWS" | awk '{print $1}' > "$SRC_SHA"
    sha256sum "$RDS_ROWS" | awk '{print $1}' > "$RDS_SHA"
    
    echo "[5/5] 비교 결과"
    echo "SRC SHA: $(cat "$SRC_SHA")"
    echo "RDS SHA: $(cat "$RDS_SHA")"
    
    if diff -u "$SRC_SHA" "$RDS_SHA"; then
      echo "✅ 최근 ${TOP_N}건 체크섬 동일 (샘플 기준)"
    else
      echo "❌ 최근 ${TOP_N}건 체크섬 불일치"
      echo
      echo "=== 행 단위 diff (INSERT 기준) ==="
      diff -u "$SRC_ROWS" "$RDS_ROWS" || true
      exit 1
    fi
    ```