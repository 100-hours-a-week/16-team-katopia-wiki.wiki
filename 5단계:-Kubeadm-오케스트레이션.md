# kubeadm을 도입하는 배경

## k8s 사용 이유
클라우드 환경이든 온프레미스 환경이든 수많은 서버를 관리하기 위해선 관리 도구가 필요합니다. 

AWS를 사용해 클라우드 환경에서 ec2로 서버를 띄우는 방식을 예로 들겠습니다. 

서비스가 작을 때, 하나 또는 두 세개의 ec2로 서버를 띄워 콘솔로 관리하는 건 충분히 가능합니다. 

하지만 서버의 종류가 늘어나고 서비스가 복잡해질 수록 관리하기 어려워집니다. 

10개의 서버를 각각 30개씩 띄워야 한다면 콘솔창으로 관리하는 건 거의 불가능하기 때문입니다. 

이런 상황에선 관리 도구가 필요합니다. AWS를 사용한다면 ecs나 eks를 사용할 수 있고 온프레미스 환경이라면 k8s를 적용시킬 수 있습니다. 

저희도 같은 상황으로 가정했습니다. 서비스가 커져 서버의 종류가 늘어나고 관리하는 대수 또한 늘어났다고 생각했습니다. (이는 초기 스타트업에선 필요하지 않을 수 있지만 팀이 커지고 회사가 커짐에 따라 특정 규모 이후로는 반드시 겪는 상황입니다.)

따라서 저희는 선언형으로 수많은 파드를 관리할 수 있는 오케스트레이션 도구인 k8s를 도입했습니다.



# 아키텍처 다이어그램

다음과 같은 구조가 들어가면 됩니다.

- 노드들의 관계
- 각 노드에 배포된 서비스 컨테이너
- 로드 밸런싱 등등

# 설계 사항

## DB 구성
DB를 비롯한 메시지 큐, Redis와 같은 인프라는 전부 k8s가 아닌 관리형 매니지드 서비스를 사용했습니다. 

Stateful 하게 유지해야 하는 컴포넌트는 PV/PVC를 이용하여 일관된 디스크를 사용하게 할 수 있습니다. 또한 클러스터로 구성하고 싶다면 operator + PV의 조합으로 쉽게 구현할 수 있습니다. 하지만 구현 외의 운영 측면에서 보면 RDS와 같은 매니지드 서비스가 더 편리합니다. 

RDS는 자동 백업, 스냅샷, 장애 조치, 패치 같은 운영에 꼭 필요한 부분이 자동화 되어 있는 반면 k8s 내의 operator는 지원되는 기능이 operator, db제품에 따라 다릅니다. 그렇기 때문에 운영 책임을 RDS보다 많이 지게 됩니다. 

이러한 이유로 k8s에 DB를 넣는 경우는 다음과 같습니다.

1. 온프레미스 환경으로 외부 RDS를 사용할 수 없을 때
2. 고객이 늘 때마다 DB를 하나씩 줘야 하는 SaaS
3. 팀마다 개발용/테스트 용 DB 클러스터를 자주 만들어야 할 때
4. helm, 네임스페이스, 정책, 모니터링 등을 전부 k8s 기준으로 맞추고 싶을 때

저희 서비스는 위 4가지 상황에 겹치지 않고 특별히 k8s에 DB를 넣을 이유가 없기에 매니지드 서비스를 사용하였습니다.

## 노드별 서버 구성(affinity관점)

서버 별 특징은 다음과 같습니다. 

- next : 완전 stateless, 처리 속도 짧음
- 일반 backend server : stateless지만 db/redis 같은 의존성 존재, 처리 속도 중간
- chat server : WebSocket 같은 장시간 연결

채팅 서버의 경우 websocket으로 연결하기 때문에 메모리의 사용이 가장 많고 부하가 가장 많이 걸립니다. 이에 따라 request에 할당하는 자원이 커집니다. 그러므로 높은 성능을 가지는 node에 몰아넣어 자원을 확보하고 여러 채팅용 node에 골고루 분산시켜 한 채팅 서버의 장애 전파를 최소화 시켰습니다. 

이 외 next와 일반 backend server는 비교적 걸리는 부하가 적고 메모리 사용량 또한 크지 않습니다. 따라서 여러 노드에 최대한 분산시켜 구성했습니다.


|  | next | backend server | chat server |
| --- | --- | --- | --- |
| affinity | 완전 분산 | 완전 분산 | 별도의 node에 구성 |
| priority | 낮음 | 중간 | 높음 |

## Control plane node 수
control plane node는 3개로 구성합니다.  

이전 설계와 마찬가지로 우리 서비스 인프라에서 가장 중요한 요소는 속도와 가용성입니다.  
단일 control plane 구성은 장애 발생 시 클러스터 제어 기능에 문제가 발생하기 때문에 HA 구성을 위해 3대로 구성했습니다. Kubernetes의 상태 저장소인 etcd는 quorum 기반 합의 알고리즘을 사용하기 때문에 홀수 개 노드 구성이 권장됩니다. 3개의 control plane node를 구성할 경우 1개 노드 장애까지 허용하면서 클러스터 제어 기능을 유지할 수 있습니다.  
이번 설계에서 관리 대상 노드의 수가 적기 때문에 가용성과 비용 효율성을 위해 control plane node를 3대로 구성했습니다.

## Worker node 구성
### Container runtime
컨테이너 런타임은 컨테이너 이미지를 pull하고, lifecycle을 관리해 컨테이너 실행을 관리합니다.  
CRI-O는 디스크 I/O에서 containerd보다 빠르다는 장점이 있지만 현재 설계에서 쿠버네티스로 관리할 워크로드에는 백엔드·채팅·프론트엔드 서버만 포함되어 CRI-O의 장점이 성능에 큰 영향을 주지 않을 것입니다.  

현재 워크로드에서는 런타임 간 성능 차이가 핵심 요구사항을 좌우하지 않으므로 운영 안정성과 설정 단순성을 우선해 containerd를 Container runtime으로 채택했습니다.

## Control plane 네트워크
### control plane endpoint 설계
Control Plane Endpoint는 Kubernetes API Server에 접근하기 위한 단일 진입점입니다. control plane 내부 구성 요소들이 모두 API Server와 통신하여 클러스터 상태를 조회하거나 변경할 수 있습니다. HA를 위해 control plane을 3대로 구성해 사용하기 때문에 control plane endpoint를 통해 트래픽을 전달해야 합니다.  
Control Plane Endpoint를 Private Endpoint로 구성합니다.  

클러스터 제어의 진입점을 퍼블릭으로 노출했을 때 공격 가능성이 높아지는 것을 방지하기 위해 내부 load blancer로만 접근 가능하도록 설계합니다.

### CI/CD
CI는 기존의 github actions를, CD는 Argo CD를 사용합니다.  

CD는 Deployment 리소스의 이미지 정보를 변경합니다. 변경 사항은 API Server를 통해 etcd에 저장되고, Deployment controller가 desired state 변경을 감지하여 새로운 replicaSet을 생성하고 pod를 업데이트합니다.
우리 서비스에 kubeadm을 도입한 이유는 수많은 서버를 선언형으로 쉽게 관리하기 위함이었습니다. 그렇기 때문에 CD도 클러스터가 직접 선언한 상태로 맞추는 gitops를 사용하는 것이 맞다고 생각합니다.  
CI가 상태를 변경하기 위해서는 API server에 접근해야 합니다. API server를 private에 두었기 때문에 bastion/SSM으로 접근하거나 클러스터 내부에서 배포를 해야합니다. CI가 API server에 접근하도록 여는 방식은 API server를 private에 두는 이유와 적합하지 않아집니다. 또한 짧은 시간 안에 쿠버네티스 설계를 끝내야 하고, 배포 결과와 상태에 대한 UI가 내장된 기술을 사용하는 것이 k8s 경험이 처음인 팀의 상황에 적합하다고 판단했습니다.

## Service 네트워크
### kube-proxy
kube-proxy로는 iptables mode를 사용합니다.  

kube-proxy는 Kubernetes Service의 가상 IP(ClusterIP)로 들어오는 트래픽을 실제 Pod endpoint로 전달하여 서비스 로드밸런싱을 합니다. Linux OS를 사용하기 때문에 사용할 수 있는 모드에는 iptables / nftables / ipvs가 있습니다.  
iptables는 Kubernetes에서 기본적으로 사용되는 proxy mode로, 패킷 필터링 rule을 기반으로 Service 트래픽을 Pod로 전달한다. iptables 방식에서는 트래픽이 규칙을 순차적으로 탐색하여 전달되기 때문에 Service와 endpoint 수가 매우 많은 클러스터에서는 rule 수 증가로 인해 성능 저하가 발생할 수 있습니다.  
현재의 설계에서 쿠버네티스로 관리할 서버가 spring, chat, nextjs로 작은 규모의 클러스터고, 패킷 필터링 rule이 많지 않을 것입니다.  
현재 서비스의 환경에서는 iptables를 사용했을 때 탐색에 의한 성능저하가 없일 것이므로 기본 모드인 iptables를 사용합니다.

> 클러스터에 stateful을 추가하게 되어 Service 수가 증가하면 rule 탐색 복잡도가 낮은 nftables를 사용할 수 있습니다.

## CNI
속도를 중시하는 서비스이므로 L3 routing 기반 네트워크를 제공하고, NetworkPolicy 기능이 있는 Calico를 사용합니다.  

파드 간 네트워크를 위해 CNI가 필요합니다.  
Flannel은 설정이 단순한 overlay 기반 CNI이지만 VXLAN encapsulation을 사용하기 때문에 패킷 처리 과정에서 encapsulation/decapsulation 오버헤드가 발생할 수 있습니다. 또한 기존 다중 인스턴스 설계에서 각 서버 인스턴스마다 보안그룹을 설정해 NetworkPolicy를 제어했습니다. k8s 설계에서는 노드에 여러 파드가 생기므로 보안그룹으로 통신을 제어할 수 없어 서비스 파드마다 접근 가능한 네트워크를 제어하는 NetworkPolicy 기능이 필요합니다.

# 명세서
