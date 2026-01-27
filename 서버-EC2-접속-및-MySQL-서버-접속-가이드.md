# 🚀 개발 환경(Dev) 인프라 및 DB 접근 가이드

본 문서는 현재 **빅뱅 배포** 상태인 EC2 인스턴스 및 내부 MySQL 데이터베이스에 접근하는 방법을 설명합니다.

---

## 1. 서버 접속 정보 (AWS Console)
### AWS EC2 인스턴스 접근
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/d60479ca-8e33-46be-8b2c-3330db833883" />

AWS -> EC2 -> 인스턴스 -> katopia-ec2-dev 체크 혹은 클릭 후 우측 상단 '연결' 클릭

</br>
</br>
</br>

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/a3a1634c-c571-46f6-989a-f05c0ac145d0" />

EC2 인스턴스 연결 -> 그대로 주황색 버튼 '연결' 클릭

## 2. MySQL 서버 접근
### MySQL 클라이언트 실행
`mysql -u {아이디를 입력해주세요!} -p`를 입력하고 비밀번호 입력합니다. {아이디를 입력해주세요!}에는 아이디로 변경하여 입력해야 합니다.
```
[root@ip-10-0-1-170 ~]# mysql -u {아이디를 입력해주세요!} -p
Enter password: {비밀번호를 입력해주세요!}
```
### MySQL Database 조회 및 선택
```
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| fitcheck           |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
```
fitcheck이라는 DB의 존재를 확인합니다. 이를 사용하기 위해 use 문을 사용합니다.
```
use fitcheck;
```
### 테이블 조회 및 사용
```
mysql> show tables;
+--------------------+
| Tables_in_fitcheck |
+--------------------+
| member_styles      |
| members            |
| post_comments      |
| post_images        |
| post_likes         |
| post_tags          |
| posts              |
| tags               |
+--------------------+
8 rows in set (0.00 sec)
```
위 테이블을 통해 쿼리를 사용합니다.
```
select * from members;
```

</br>

이후 DBeaver와 같은 GUI와 같은 클라이언트 프로그램으로 쉽게 이를 관리할 수 있습니다.

풀스택 파트인 @joody 와 @ethan 은 별도로 설치 및 설정하시면 쉽게 접근 가능합니다.
