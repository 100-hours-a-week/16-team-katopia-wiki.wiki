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

저희는 DB Password나 Ouath Secret ID 같이 유출되면 안되는 값을 어느 컴퓨터에도 남기고 싶지 않았습니다. 따라서 상황별로 secret 값이 저장되는 위치를 분석하고 가장 안전한 방식으로 설계했습니다.

1. Github Actions의 Secrets and variables 사용 + ec2 디스크에 저장
    
    이 경우 GitHub Actions의 Runner 컴퓨터의 메모리, 디스크에 시크릿 값이 저장되고 마찬가지로 ec2의 메모리, 디스크에도 시크릿 값이 저장됩니다. 따라서 가장 간편한 방식이긴 하지만 시크릿 값의 유출 위험이 가장 높습니다. 
    

1. AWS Secret Manager 사용 + ec2 /run 디렉토리 사용(tmpfs)
    
    AWS의 Secret Manager를 사용하면 CICD과정에 시크릿값이 포함되지 않기 때문에 과정 중 시크릿의 유출 가능성은 없습니다. 하지만 ec2의 /run 디렉토리에는 시크릿 값이 저장됩니다. /run 디렉토리는 tmpfs라는 파일 시스템으로 마운트되기 때문에 RAM을 저장공간처럼 사용하게 됩니다. 따라서 재부팅 시에는 시크릿 값이 사라지는 장점이 있습니다. 하지만 여전히 서버 운영시에는 디스크에 시크릿 값이 저장되므로 유출의 위험이 있습니다. 
    

1. AWS Secret Manager 사용 + ec2 런타임에 시크릿 값 주입
    
    마지막 방법은 CICD의 서버에도 그리고 ec2 서버에도 시크릿 값이 저장되지 않습니다. AWS Secret Manager를 사용하고 ec2에서는 런타임에 환경변수로 시크릿값을 주입하기 때문에 시크릿 값이 메모리에만 올라가고 디스크에는 저장되지 않습니다. 따라서 저희는 가장 안전한 해당 방식으로 설계를 하였습니다.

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
