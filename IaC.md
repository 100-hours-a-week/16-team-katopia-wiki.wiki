# IaC를 활용한 인프라(VPC, EC2, SG) 변환

# 1. IaC 도구선정

| 항목 | Terraform | CloudFormation (CFN) | AWS CDK |
| --- | --- | --- | --- |
| 범위 | **멀티클라우드**(AWS/Azure/GCP 등) | **AWS 전용** | **AWS 전용**(결과물은 CFN) |
| 작성 방식 | HCL(선언형) | YAML/JSON(선언형) | TS/Python/Java 등(프로그래밍) → CFN 생성 |
| 추상화 수준 | 중간(리소스 단위 + 모듈) | 낮음(리소스 단위) | **높음(Construct로 묶어 재사용)** |
| 상태(state) 관리 | **상태 파일(TF state)**을 따로 관리(원격 backend 권장) | AWS가 스택 상태를 관리 | AWS가 스택 상태를 관리(CFN로) |
| 신규 AWS 기능 반영 | 보통 빠르나 공급자/리소스 따라 지연 가능 | **AWS 공식이라 빠른 편** | CDK가 따라가지만 최종은 CFN 지원에 좌우 |
| 팀 협업 | state 잠금/원격 backend 설계가 중요 | 스택 기반 협업(권한/변경셋) | 앱 코드처럼 협업(리뷰/테스트) + 배포는 CFN |
| 디버깅 난이도 | plan/apply로 명확 | 스택 이벤트로 추적 | 코드+CFN 둘 다 이해 필요 |
| 장점 | 표준/이식성/생태계(모듈) 강함 | AWS 관리형, IAM/보안/감사에서 강점 | “반복 인프라”를 코드로 추상화(개발 생산성) |
| 단점 | state 운영(backend/lock)이 귀찮을 수 있음 | 템플릿이 길어지면 유지보수 지옥 | 추상화가 과하면 내부 CFN 디버깅이 어려움 |

Terraform은 AWS, Azure, GCP 등의 CSP를 모두 지원하며 업계 표준처럼 여겨짐.

CFN과 CDK는 AWS만을 지원하는데 CDK가 내부적으로 CFN을 사용하는 구조임. 따라서 CDK는 CFN을 추상화 한 것. 

결론 : AWS만 사용한다면 CDK만으로 충분하지만 학습적인 차원에서 terraform을 활용하는 것이 더 좋음. (업계 표준)

# 2. Terraform 구조

| 파일명 | 용도 |
| --- | --- |
| main.tf | vpc, subnet 등의 리소스 관리  |
| variables.tf | cidr_block, ami_id 등의 리소스에 들어갈 변수 정의 |
| outputs.tf | vpc_id, igw_id 등의 output 정의 |
| backend.tf | 백엔드 정의(s3, dynamoDB, local 등등) |
| providers.tf | 프로바이더 정의(aws, gcp 등등) |
| terraform.tfvars | 정의한 변수의 실질적인 값 |
| terraform.tfstate | backend에 저장되는 state 파일 |

terraform은 모듈을 활용하여 이식성을 높임. 모듈에는 main.tf, outputs.tf, [variables.tf](http://variables.tf) 가 있고 이를 활용하는 envs에는 main.tf, outputs.tf, backend.tf, providers.tf, terraform.tfvars, variables.tf 등이 있음. 실제적으로 terraform init , plan, apply를 하는 곳은 모듈을 사용하는 envs/ 폴더임.

# 3. Backend 관리(S3 + DynamoDB Lock)

여러명이 협업할 때 git으로는 state를 제외한 전체 테라폼 파일을 관리하고 terraform.tfstate는 s3와 같은 저장소에서 관리함. 이때 동시 수정을 막기 위해 dynamoDB 테이블을 lock으로 활용하는 것이 사실상 표준. (구현 엄청 쉬움)