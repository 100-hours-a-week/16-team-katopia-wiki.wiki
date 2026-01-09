# 목차
1. [도구 선택](#1-도구-선택)
2. [트리거 전략](#2-트리거-전략)
3. [Staging, Dev 전략](#3-staging-dev-전략)
4. [배포 전략](#4-배포-전략)
5. [시크릿 관리](#5-시크릿-관리)
6. [배포 검증](#6-배포-검증)
7. [실패시 파이프라인](#7-실패시-파이프라인)

# 1. 도구 선택

# 2. 트리거 전략

# 3. Staging, Dev 전략

# 4. 배포 전략

# 5. 시크릿 관리

# 6. 배포 검증

CD의 핵심은 배포입니다. 따라서 배포의 검증은 CD에서 가장 중요한 부분이라고 생각합니다. 따라서 검증에 여러 단계를 두어 마지막까지 성공시 최종적으로 배포하게끔 설계하였습니다. 

1. 기동/프로세스 레벨
    
    프로세스가 제대로 올라갔는지 확인하는 레벨입니다. systemd로 올린 프로세스의 확인을 위해 systemctl 명령어로 서버를 검증합니다. 
    
    ```yaml
      # 1) 기동/프로세스 레벨: systemd 프로세스 확인
     - name: "1) Process level (systemd)"
            shell: bash
            run: |
              set -euo pipefail
              ssh -i ~/.ssh/id_rsa "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" << 'SSH'
                set -euo pipefail
                sudo systemctl is-active --quiet spring
                sudo systemctl is-active --quiet nextjs
                sudo systemctl is-active --quiet mysql
    ```
    
2. 라우팅/헬스체크
    
    올라간 서버에 실제로 라우팅이 되는지, 헬스체크가 되는지 확인하는 레벨입니다. h2o를 거쳐 외부에서도 정상적으로 호출되는지 검증합니다. 
    
    ```yaml
    # 2) 라우팅/헬스체크: h2o 거쳐 외부에서 정상 호출되는지 검증
          - name: "2) Routing & healthcheck (via h2o)"
            shell: bash
            env:
              BASE_URL: https://${{ secrets.DOMAIN }}
            run: |
              set -euo pipefail
    
              # Next.js 라우팅 확인
              curl -fsS -I "$BASE_URL/" > /dev/null
    
              # Spring 헬스체크
              curl -fsS "$BASE_URL/actuator/health" | grep -q '"status":"UP"' || \
    ```
    
3. 스모크 테스트
    
    DB읽기, DB 쓰기 작업을 포함한 몇몇 API를 테스트하여 서버의 동작을 검증합니다. 
    
    ```yaml
     # 3) 스모크 테스트: DB read/write 포함한 핵심 API 몇 개 호출
          - name: "3) Smoke test (DB read/write)"
            shell: bash
            env:
              BASE_URL: https://${{ secrets.DOMAIN }}
              set -euo pipefail
    
              # Read: 목록 조회
              curl -fsS "$BASE_URL/api/feeds?size=1" > /dev/null
    ```
    

# 7. 실패시 파이프라인
