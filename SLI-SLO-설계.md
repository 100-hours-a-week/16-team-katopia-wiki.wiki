# SLI 선정 및 선정 이유

SLI는 Service Level Indicator로 서비스의 수준을 측정하는 지표입니다. 일반적으로 요청 지연 시간, 오류율(수신된 전체 요청 수 대비 오류율), 시스템 처리량(초당 요청 수로 측정)을 SLI로 간주합니다. SLI를 통해 SLO를 정하게되는데 이를 활용하면 운영의 우선순위를 쉽게 파악할 수 있습니다. 

저희 서비스는 현재 초기 단계이고 기능이 많지 않기 때문에 최대한 간단하지만 중요한 지표만을 선정하였습니다.

API SLI의 경우 게시물의 조회 속도가 중요하기 때문에 p(95), p(99) 지연시간을 SLI로 선정하였고 최소한의 가용성을 지키기 위해 에러율 또한 SLI로 선정하였습니다. 

화면 SLI의 경우 브라우저에서 JS로 화면이 나오는 시간을 측정해 이를 SLI로 활용합니다.

SLI를 검증할 기능은 서비스의 핵심 기능인 인피니티 스크롤, 게시글 상세 조회, 게시글 작성으로 선정하였습니다.

## 화면 SLI

| SLI ID | 이름 | 대상 기능 | 측정 시작/종료(정의) | Good | 실패(Error) 정의 | 수집 방식 |
| --- | --- | --- | --- | --- | --- | --- |
| RUM-1 | FeedNextPageReady | 인피니티 스크롤(다음 20개) | 시작: 스크롤 트리거    종료: **20개 아이템이 DOM에 렌더되어 사용자에게 보이는 시점** | duration ≤ SLO | 필수 API 실패 | JS 측정 → POST → 서버 메트릭화 |
| RUM-2 | PostDetailReady | 게시글 상세 조회 | 시작: 상세 진입      종료: **본문+좋아요+댓글 1페이지 표시 완료** | duration ≤ SLO | 필수 데이터 중 하나라도 실패 | JS 측정 → POST → 서버 메트릭화 |
| RUM-3 | PostCreateComplete | 게시글 작성 | 시작: “작성 제출” 클릭    종료: **작성 성공 응답 + 성공 UI** | duration ≤ SLO | 작성 API 실패 | JS 측정 → POST → 서버 메트릭화 |

## API SLI

| SLI ID | 이름 | 엔드포인트(예시) | Good | 실패(Error) 정의 | 제외 | 수집 |
| --- | --- | --- | --- | --- | --- | --- |
| API-1 | FeedListLatency |  | latency ≤ SLO(p95/p99) | 5xx 또는 timeout | 4xx(클라 입력/인증) | Actuator/Micrometer → Prometheus |
| API-2 | PostDetailLatency |  | latency ≤ SLO(p95/p99) | 5xx 또는 timeout | 4xx(클라 입력/인증) | Actuator/Micrometer → Prometheus |
| API-3 | PostCommentsLatency |  | latency ≤ SLO(p95/p99) | 5xx 또는 timeout | 4xx(클라 입력/인증) | Actuator/Micrometer → Prometheus |
| API-4 | PostCreateLatency |  | latency ≤ SLO(p95/p99) | 5xx 또는 timeout | 4xx(클라 입력/인증) | Actuator/Micrometer → Prometheus |

# 서비스 별 SLO 선정

아래 수치는 V1 초기 목표치로 이후 부하테스트, UX를 바탕으로 수정될 수 있습니다. 

## 화면 SLO

| SLI | p95 | p99 | 실패율(SLI Error Rate) | 윈도우(rolling) |
| --- | --- | --- | --- | --- |
| RUM-1 FeedNextPageReady | ≤ **1000ms** | ≤ **2000ms** | ≤ **1.0%** | 7d |
| RUM-2 PostDetailReady | ≤ **1200ms** | ≤ **2500ms** | ≤ **1.0%** | 7d |
| RUM-3 PostCreateComplete | ≤ **2000ms** | ≤ **4000ms** | ≤ **1.0%** | 7d |

## API SLO

| SLI | p95 | p99 | 5xx 실패율 | 윈도우 |
| --- | --- | --- | --- | --- |
| API-1 FeedListLatency (조회) | ≤ **350ms** | ≤ **800ms** | ≤ 1**%** (99%) | 7d |
| API-2 PostDetailLatency (조회) | ≤ **350ms** | ≤ **800ms** | ≤ 1**%** (99%) | 7d |
| API-3 PostCommentsLatency (조회) | ≤ **500ms** | ≤ **1200ms** | ≤ 1**%** (99%) | 7d |
| API-4 PostCreateLatency (작성) | ≤ **800ms** | ≤ **1500ms** | ≤ 1**%** (99%) | 7d |

1
# 참고자료
- https://sre.google/sre-book/service-level-objectives/?utm_source=chatgpt.com
- https://sre.google/workbook/implementing-slos/?utm_source=chatgpt.com
- https://sre.google/workbook/slo-engineering-case-studies/