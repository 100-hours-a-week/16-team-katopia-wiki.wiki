# 6단계 : Kubernetes(AWS ECS or EKS)기반 배포 자동화

### 목차
1. [ECS와 EKS의 차이점](#1-ecs와-eks의-차이점)
2. [상황별 최적의 서비스](#2-상황별-최적의-서비스)
3. [ECS, EKS 운영 시 필요한 요소](#3-ecs-eks-운영-시-필요한-요소)
4. [다이어그램](#4-다이어그램)
5. [추가 자료](#5-추가-자료)

# 1. ECS와 EKS의 차이점

## 1. ECS

- Cluster
    - task를 분리하는 논리적 단위.
    - prod cluster, dev cluster 등으로 분리해 사용할 수 있음
- Task
    - 컨테이너가 동작하는 런타임 환경
- Task Definition
    - task 스펙을 지정하는 명세서
    - 1 vCPU, 2 RAM 등으로 컨테이너가 돌아가는 환경의 스펙을 지정할 수 있음.
- Service
    - Cluster 안에서 Task가 몇 개 돌아갈지 정의하는 요소
    - k8s의 replicaset, deployment의 개념

## 2. EKS

- k8s의 표준 스펙을 구현한 AWS의 서비스
- ECS보다 더 다양한 기능을 사용할 수 있음.
    - 클러스터 기능을 플러그인처럼 확장 (CRD / Operator)  ↔ ecs는 이런 기능이 없음
    - 정책 강제/검증 ↔ ecs는 iam + 파이프라인에서 관리
    - 다양한 워크로드 타입 ↔ ecs의 fargate는 daemon 불가, stateful 불가

# 2. 상황별 최적의 서비스

# 3. ECS, EKS 운영 시 필요한 요소

# 4. 다이어그램

# 5. 추가 자료
