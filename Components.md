본 저장소가 다루는 대상은 **실행 위치와 배포 방식이 다른 세 범주**로 나뉜다. 셋을 한 단어("컴포넌트")로 부르지 않는다 — 배포 방법도 검증 방법도 서로 다르기 때문이다.

| 범주 | 대상 | 성격 |
|---|---|---|
| **컴포넌트** | metrics-server / nfs-subdir-external-provisioner / MetalLB / ingress-nginx / kube-prometheus-stack (5종) | 클러스터 안에서 도는 Helm 배포물. `install.sh` + `values.yaml` 폴더 컨벤션이 적용되는 유일한 범주 |
| **노드 프로비저닝** | `node-management/` | PVE 호스트에서 root로 도는 bash 3종. 저장소 사본 ↔ `pve:~/k8s-ops/node-management/` 실행 사본을 수동 동기화 |
| **클러스터 외 운영도구** | `pve-watchdog/` | 상시 가동 맥 `nkmini`(= 저장소가 놓인 로컬 맥)의 Docker에서 도는 compose 서비스. 클러스터 자원이 아니라 `kubectl get pods -A`에 보이지 않는다 |

각 페이지는 "역할 / 의존 / 한계 / 연결된 런북" 골격으로 짧게 정리하고, 설치·검증의 권위 있는 사본은 저장소 폴더의 `README.md`다.

## 클러스터 컴포넌트

Helm으로 클러스터 안에 배포한 5종. `#`는 도입 순서이고, 2번(VIP)만 컴포넌트가 아니라 머신 컨피그로 처리하는 설정이다. 검증은 `kubectl get pods -n <ns>` + 컴포넌트별 체크리스트.

| # | 컴포넌트 | 역할 | 의존 (선행) |
|---|---|---|---|
| 1 | [metrics-server](Components-Metrics-Server) | `kubectl top`, HPA가 쓰는 리소스 메트릭 API. | 없음 |
| 2 | (CP HA / VIP) | Talos native VIP `192.168.2.100`. 별도 컴포넌트 없이 머신 컨피그로 처리 — [노드 관리 가이드 §Control Plane VIP 운영](https://github.com/nineking424/k8s-ops/blob/main/node-management/node-management-guide.md#control-plane-vip-운영). | 없음 |
| 3 | [nfs-subdir-external-provisioner](Components-NFS-Subdir-External-Provisioner) | StorageClass `nfs-client` (default). NAS `nknas`(192.168.1.4) 백엔드. | 없음 |
| 4 | [MetalLB](Components-MetalLB) | L2 모드 LoadBalancer. IP 풀 `192.168.3.0/24`. | 없음 |
| 5 | [ingress-nginx](Components-Ingress-NGINX) | HTTP 외부 진입점. LB IP `192.168.3.10` pin. | MetalLB |
| 6 | [kube-prometheus-stack](Components-Kube-Prometheus-Stack) | Prometheus + Grafana + Alertmanager + node-exporter + kube-state-metrics. | NFS SC, MetalLB, ingress-nginx |

## 노드 프로비저닝

클러스터를 만들어내는 쪽 — 클러스터 안에 배포되는 것이 아니라 **PVE 호스트에서 root로 실행되는 bash 스크립트**다. helm도 `install.sh` 컨벤션도 적용되지 않고, 저장소 사본과 `pve:~/k8s-ops/node-management/` 실행 사본을 `scp`로 수동 동기화한다.

| 대상 | 역할 | 실행 위치 |
|---|---|---|
| [node-management](Components-Node-Management) | Talos 머신 컨피그 발급 + Proxmox에 VM 생성하는 스크립트 3종(`01`/`02`/`03`). 클러스터의 토대. | PVE 호스트에서 root (`pve:~/k8s-ops/node-management/`) |

## 클러스터 외 운영도구

클러스터(파드) 안이 아니라 밖에서 도는 도구. 클러스터 — 나아가 Proxmox 호스트 자체 — 가 통째로 죽어도 동작해야 하므로 배치가 다르다. **클러스터 자원이 아니라서 `kubectl get pods -A`에 보이지 않고**, helm 업그레이드 흐름과도 무관하다 — 상태 확인은 맥에서 `docker compose logs`로 한다.

| 도구 | 역할 | 구동 위치 |
|---|---|---|
| [pve-watchdog](Components-PVE-Watchdog) | Proxmox 호스트(pve) 자가복구 워치독 — 무응답 20분이면 Tapo 스마트플러그로 power cycle + WoL. | 맥 `nkmini`(192.168.1.7)의 Docker — 저장소가 놓인 로컬 맥이자 Proxmox 클러스터와 독립 |

새 컴포넌트를 추가하는 절차는 [새 컴포넌트 도입](Getting-Started-Adding-A-Component), 깊은 컨벤션은 [컴포넌트 추가 컨벤션](Developer-Contributing) 참고 — 그 컨벤션은 위 세 범주 중 **컴포넌트**에만 적용된다.

> **README.md ↔ 위키 페이지 분리.** 저장소 폴더의 `README.md`는 `install.sh` 진입점 / 검증 체크리스트 / 트러블슈팅 — 그 하나만 다루는 운영자가 본다. 위키의 각 페이지는 클러스터 전체 그림에서의 위치 / 의존 / 한계를 짧게 보여준다.
