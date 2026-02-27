# 개요

## FitCheck 도메인

| Dev(Staging) | Prod |
| --- | --- |
| [dev.fitcheck.kr](https://dev.fitcheck.kr) | [fitcheck.kr](https://fitcheck.kr) |


# 설계
## 기본 설계
- [1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- [2단계: CI 파이프라인 구축 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/2%EB%8B%A8%EA%B3%84:-CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
- [3단계: CD 파이프라인 구축](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/3%EB%8B%A8%EA%B3%84:-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)
- [4단계: Docker 컨테이너화 배포](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
- [5단계: Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/5%EB%8B%A8%EA%B3%84:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
- [6단계: Kubernetes(AWS ECS or EKS)기반 배포 자동화](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/6%EB%8B%A8%EA%B3%84:-Kubernetes(AWS-ECS-or-EKS)%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)

## 운영 설계
- [SLI/SLO 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/SLI-SLO-%EC%84%A4%EA%B3%84)
- [IaC(Terraform) 선정 기준 및 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/IaC)
- [부하테스트 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EB%B0%8F-%EC%84%A4%EA%B3%84)
- [장애 알림 시스템 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84)
- [모니터링 시스템 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84)
- [침해 방지 설계](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EC%B9%A8%ED%95%B4-%EB%B0%A9%EC%A7%80-%EC%84%A4%EA%B3%84)
- [침해 대응 시나리오](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EC%B9%A8%ED%95%B4-%EB%8C%80%EC%9D%91-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)


# 정책
- [FE Next.js 배포 정책](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/FE-Next.js-%EB%B0%B0%ED%8F%AC-%EC%A0%95%EC%B1%85)
- [BE Spring 배포 정책](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/BE-%EB%B0%B0%ED%8F%AC-%EB%B0%8F-%EC%A0%95%EC%B1%85)
- [H2O 설정 및 정책](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/H2O-%EC%84%A4%EC%A0%95-%EB%B0%8F-%EC%A0%95%EC%B1%85)
- [FE, BE 수동 롤백 정책](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/FE,-BE-%EC%88%98%EB%8F%99-%EB%A1%A4%EB%B0%B1-%EC%A0%95%EC%B1%85)
- [S3 이미지 관리 정책](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/S3-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EA%B4%80%EB%A6%AC-%EC%A0%95%EC%B1%85)
- [BE 및 MySQL 모니터링 정책](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%A0%95%EC%B1%85)

# 개발 가이드
- [AWS EC2 인스턴스 터미널 및 MySQL 서버 접근 가이드](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EC%84%9C%EB%B2%84-EC2-%EC%A0%91%EC%86%8D-%EB%B0%8F-MySQL-%EC%84%9C%EB%B2%84-%EC%A0%91%EC%86%8D-%EA%B0%80%EC%9D%B4%EB%93%9C)
- [Next.js 환경 변수 가이드](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/Next.js-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EA%B0%80%EC%9D%B4%EB%93%9C)
- [Dockerfile 및 docker-compose.yaml 구성](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/Dockerfile-%EB%B0%8F-docker%E2%80%90compose.yaml-%EC%A0%95%EC%B1%85)

# 정리
- [부하테스트 결과](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC)

# DB Migration(Bulk load + CDC)
- [DB 마이그레이션 환경 및 설정 방법](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/DB-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%ED%99%98%EA%B2%BD-%EB%B0%8F-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95)
- [DB 마이그레이션](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/DB-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98) 
- [MySQL dump 정합성 체크](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/MySQL-Dump-%EC%A0%95%ED%95%A9%EC%84%B1-%EA%B2%80%EC%82%AC)
- [CDC 정합성 체크](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/CDC-%EC%A0%95%ED%95%A9%EC%84%B1-%EC%B2%B4%ED%81%AC)
- [시나리오](https://github.com/100-hours-a-week/16-team-katopia-wiki/wiki/%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)