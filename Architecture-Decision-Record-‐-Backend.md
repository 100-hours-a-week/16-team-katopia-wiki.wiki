# 1. 프로젝트 개요 및 기능적 요구사항

### ‘핏체크(Fit Check)’ 개요

사용자가 “어울리는 옷”을 찾아갈 수 있도록 돕는 패션 SNS

### 기능적 요구사항

- 사진 중심 SNS: 게시글 / 댓글 / 좋아요 / 팔로우, 알림(준실시간)
- 실시간 알림 조건: 팔로우, 팔로우한 사용자의 게시글 업로드, 내 게시글에 대한 댓글/좋아요
- 투표 기능: 생성 및 투표, 24시간 후 자동 종료
- 인증/인가: JWT + Spring Security, 카카오 소셜 로그인
- 비동기 처리 및 성능 최적화
- 서비스 확장: 서비스 이용 빈도 및 체류 시간 증가를 위한 실시간 채팅 기능 도입

# 2. Runtime / Framework

국내 백엔드 개발 시장에서 Java와 Spring Framework는 다수의 기업 채용 공고에서 반복적으로 요구되는 기술 스택으로 확인된다.

또한 안정성과 확장성이 중요한 대기업·엔터프라이즈 환경에서도 널리 사용되어, 장기적인 유지 보수와 인력 확보 측면에서 리스크가 낮다.

이에 따라 본 서비스의 런타임/프레임워크는 Java + Spring 조합을 기준으로 선정했다.

- Java 21 (LTS)
- Spring Boot 3.5.x
- Spring Framework 6.1+ (Spring Boot 3.3 계열 기반)

## Java 21(LTS) 선정 이유

본 서비스는 게시글 조회, 투표 처리, 알림 전송과 같이 DB·캐시·네트워크 I/O 대기 비중이 높은 요청을 다수 동시에 처리하는 SNS 서비스이다.

특히 알림 기능은 SSE(Server-Sent Events)를 활용한 준실시간 전송을 전제로 하며, 향후 채팅 기능 확장까지 고려할 경우 동시 연결 수와 요청 수가 지속적으로 증가할 가능성이 있다.

Java 21은 가상 스레드(Virtual Threads)를 정식 기능으로 제공하여, 블로킹 I/O 기반의 동기 구조의 코드를 유지하면서도, 동시 요청 처리 시 스레드 자원 사용 효율을 개선할 수 있다. 이에 따라 본 서비스의 특성에 가장 적합한 LTS 버전으로 판단해 선정했다.

### Java 버전별 검토 및 적합성 판단

| Java 버전 | 가상 스레드 지원 | 검토 결과 |
| --- | --- | --- |
| 8 / 11 LTS | X | Spring Boot 3.x 미지원으로 최신 Spring 생태계 사용이 불가하여 신규 서비스 기준에서 제외 |
| 17 LTS | X | 현재 사용 가능한 안정적인 LTS이나, 동시 요청 및 I/O 대기 최적화 측면에서 Java 21 대비 선택 우선순위가 낮음 |
| 21 LTS | O | 가상 스레드 정식 지원 및 안정적인 LTS로, 본 서비스 요구사항에 가장 적합 |
| 25 LTS | O | 최신 LTS이나, 현재 선택한 Spring Boot 3.3.x 기준에서는 Java 21이 운영 안정성과 레퍼런스 측면에서 더 합리적인 선택 |

## Spring Boot 3.5.x & Spring Framework 6.1+ 선정 이유

Spring Framework 6.1은 Java 21의 가상 스레드와 전반적인 호환성이 우수하다고 명시되어있으며, 이는 Spring Boot 3.2.x에 속한다.

그러나 2025년 6월 19일 기준 Spring Boot 3.3.x 까지의 오픈 소스 지원이 종료되었으며, 신규 프로젝트에서 보안 패치 및 버그 수정이 제공되지 않는 버전을 선택하는 것은 적절치 않다.

Spring Boot 3.5.x는 Spring Boot 3.x 계열의 마지막 마이너 버전 라인으로, Spring의 공식 지원 정책에 따라 상대적으로 장기 지원(Longer Support)이 제공된다.

2026년 1월 기준 최신 메이저 버전인 Spring Boot 4.0.1 역시 Java 21과의 호환성에는 문제가 없으나, Spring Framework 7 기반의 메이저 전환이 이루어진다.

따라서 운영 안정성과 레퍼런스를 우선시해 Spring Boot 3.5.x를 선택했다.

# 3. Database

본 서비스의 핵심 데이터는 사용자, 게시글, 댓글, 좋아요, 팔로우, 투표 등 관계성이 높은 도메인 으로 구성되어 있으며, 각 도메인 간의 정합성 유지와 트랜잭션 일관성 이 중요한 서비스이다.

예를 들어 다음과 같은 요구사항이 존재한다.

- 동일 사용자의 중복 좋아요 방지
- 투표 시 중복 투표 방지 및 상태 전이(OPEN → CLOSED) 보장
- 팔로우/언팔로우 시 관계 무결성 유지
- 게시글 삭제 시 댓글/좋아요의 일관된 처리

관계형 데이터베이스는 이러한 요구사항을 외래 키(FK), 유니크 제약, 트랜잭션(ACID)을 통해 데이터베이스 레벨에서 안정적으로 보장할 수 있다.

반면 비관계형 데이터베이스(NoSQL)는 RDBMS와 동일한 수준의 데이터 정합성을 보장하기 위해 복합 유니크 제약, 상태 관리 등을 애플리케이션 레벨에서 더 명시적인 제어 및 추가적인 구현이 요구되는 경우가 많으며, 이는 서비스 복잡도 및 운영 리스크 증가로 이어질 수 있다.

- MySQL 8.4 (LTS)

### MySQL 8.4 (LTS) 선정 이유

PostgreSQL은 복잡한 쿼리 처리와 데이터베이스 중심의 로직이 많은 시스템에서 강점을 가지는 RDBMS이다.

그러나 본 서비스는 단순한 읽기 쿼리를 고빈도로 처리하는 SNS 특성을 가지며, 복잡한 분석 쿼리나 DB 레벨의 고급 기능을 핵심 요구사항으로 하지 않는다.

이에 따라 본 서비스의 특성상 PostgreSQL의 강점이 실질적인 이점으로 이어지기보다는,
운영 복잡도 증가로 작용할 가능성이 있다고 판단했다.

MySQL 8.4는 MySQL의 공식 릴리즈 정책 하에서 제공되는 첫 LTS(Long-Term Support) 버전으로, 신규 서비스의 장기 운영에 적합한 안정성과 예측 가능성을 제공한다.

기존 MySQL 8.0은 장기간 지원되었으나 LTS로 명시된 버전은 아니며, 신규 서비스에서 시작할 경우 향후 8.4 LTS로의 업그레이드가 요구될 수 있다.

이에 따라 본 서비스는 초기 단계부터 MySQL 8.4 LTS를 기준으로 선택해, 중간 메이저 업그레이드에 따른 운영 리스크와 비용을 최소화하고자 한다.

### MySQL 버전별 검토 및 적합성 판단

| MySQL 버전 | 검토 결과 |
| --- | --- |
| 8.0 | 안정적인 버전이나 공식 LTS는 아니며, 신규 서비스 기준에서는 향후 업그레이드 부담을 고려해 우선순위를 낮게 판단 |
| 8.4 LTS | 공식 LTS 버전으로 장기 운영, 보안 패치, 업그레이드 안정성 측면에서 본 서비스에 가장 적합 |
| 9.x Innovation | 기능 변화 속도가 빠른 Innovation 트랙으로, 운영 안정성이 중요한 초기 서비스 단계에서는 도입을 지양 |

### 채팅 기능 도입 시 데이터베이스 확장 전략

현재 서비스에는 실시간 채팅 기능이 포함되어 있지 않으므로, 초기 단계에서는 메인 데이터에 대해서 MySQL만으로 충분하다 판단된다.

그러나 추후 채팅 기능이 도입될 경우 다음과 같은 채팅 데이터의 특성을 고려해야 한다.

- 메시지 생성 중심의 쓰기 작업
- 빈번한시간 순 정렬 및 범위 조회
- 빠른 데이터 누적 속도

따라서 채팅 기능이 개발될 경우에는 메인 도메인 데이터와 채팅 메시지 데이터를 분리해 각 워드로드 특성에 맞게 확장할 수 있는 구조를 고려한다.

# 4. Caching

# 5. Message Queue

# 6. 

# 7. 


# 최종 기술 스택

- Java: 21 LTS
- Spring Boot: 3.5.x
- DB: MySQL 8.4 LTS
- Cache: 
- Message Queue: 
- 실시간 알림 전송:
- 투표 만료(24h):


# Reference
- Java + Spring 선택 이유: https://prime-career.com/article/11242
- JEP 444 - Virtual Threads: [https://openjdk.org/jeps/444](https://openjdk.org/jeps/444?utm_source=chatgpt.com)
- Spring Boot 3.3.x 지원 종료: https://spring.io/blog/2025/06/19/spring-boot-3-3-13-available-now
- Spring Boot 마지막 마이너 버전의 장기 지원 정책: https://spring.io/support-policy
- 최신(25년 12월) Spring Boot 4.0.1 출시: https://spring.io/blog/2025/12/18/spring-boot-4-0-1-available-now
- Java 21 가상 스레드와 호환성이 좋은 Spring Framework 6.1: https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-6.1-Release-Notes
- Spring Framework 6.1을 지원하는 Spring Boot 3.2.x: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes
- MySQL과 PostgreSQL의 차이점: https://aws.amazon.com/ko/compare/the-difference-between-mysql-vs-postgresql