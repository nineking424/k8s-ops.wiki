클라우드 LB가 없는 홈랩 클러스터에서 `Service type=LoadBalancer`에 외부 IP를 할당한다 — 전용 대역 `192.168.3.0/24`를 L2(ARP)로 announce하는 방식이다.

## 역할

- L2 모드(Layer-2 advertisement) — speaker DaemonSet이 노드에서 ARP/NDP로 LoadBalancer IP를 announce.
- `IPAddressPool` `home-pool`(`192.168.3.0/24`)에서 IP 분배.
- [ingress-nginx](Components-Ingress-NGINX)가 LB IP(`192.168.3.10`)를 받기 위한 전제.

## 위치 / 차트

- 폴더: [`metallb/`](https://github.com/nineking424/k8s-ops/tree/main/metallb) — `install.sh` / `values.yaml` / CR 매니페스트의 권위 사본.
- 차트: `metallb/metallb` v0.15.3 (app v0.15.3) — 버전 변경은 `install.sh` 상단 `CHART_VERSION`.
- Namespace: `metallb-system` (자체, **PSA `privileged` 필수**) / Helm release: `metallb`
- `IPAddressPool` / `L2Advertisement`는 CRD 기반이라 차트 values가 아닌 별도 매니페스트(`ipaddresspool.yaml`, `l2advertisement.yaml`)로 적용한다.

## 핵심 설정

| 항목 | 값 | 메모 |
|---|---|---|
| 모드 | L2 | BGP 미사용 — 라우터 peering 없는 홈랩 |
| `IPAddressPool` | `home-pool` = `192.168.3.0/24` | `autoAssign: true`, `avoidBuggyIPs: true` |
| `L2Advertisement` | `home-l2` | `home-pool`만 advertise |
| Speaker | DaemonSet, 모든 노드 6대 (cp 3 + wk 3) | 차트 기본 toleration이 cp NoSchedule 포함 |
| FRR | disabled | BGP 전용 모듈 — L2만 쓰므로 OFF |

IP 풀은 노드 대역(`192.168.2.x`) / cp VIP(`192.168.2.100`) / 라우터 DHCP(`192.168.1.x`)와 분리되어 있다 — 근거는 [네트워크 토폴로지 — 대역 분리](Concepts-Network-Topology#대역-분리).

**라우터 DHCP 풀과의 분리는 라우터 측 책임.** 라우터가 `192.168.3.x`를 DHCP로 분배하면 IP 충돌이 난다 — MetalLB가 자동 회피하지 않으므로, 라우터에서 DHCP 풀을 `192.168.1.x` 대역으로 한정해 둔다.

## 의존

- 모든 노드 NIC가 같은 L2 broadcast domain에 있어야 한다. 노드 VM은 Proxmox 호스트 2대(`pve`, `pve-main`)에 분산되어 있지만 전부 같은 `192.168.0.0/16` 단일 서브넷에 브리지되어 있어 충족.
- speaker가 `hostNetwork=true` + `NET_RAW` + hostPort 7472/7946을 요구해 클러스터 기본 PSA `baseline:latest`에서 차단된다. `install.sh`가 `metallb-system` ns에 `pod-security.kubernetes.io/{enforce,audit,warn}=privileged` 라벨을 자동으로 박는다 — 이 흐름을 우회해 차트만 설치하면 speaker가 안 뜬다.

## 설치

```bash
./install.sh
```

내부 절차:

1. `metallb-system` ns에 PSA `privileged` 라벨
2. `helm upgrade --install metallb metallb/metallb -n metallb-system -f values.yaml`
3. `metallb-controller` rollout 대기
4. `ipaddresspool.yaml` / `l2advertisement.yaml` apply

## 검증 체크리스트

- [ ] `kubectl get pods -n metallb-system` — `metallb-controller` 1/1 + `metallb-speaker-*` 6/6 (cp 3 + wk 3) Running
- [ ] `kubectl get ipaddresspool -n metallb-system home-pool` — 보임
- [ ] `kubectl get l2advertisement -n metallb-system home-l2` — 보임
- [ ] 시험 LoadBalancer Service:

  ```bash
  kubectl create deploy lb-test --image=nginx:1.27-alpine
  kubectl expose deploy lb-test --port=80 --type=LoadBalancer
  kubectl get svc lb-test -w        # EXTERNAL-IP에 192.168.3.x 할당
  curl -sI http://<EXTERNAL_IP>     # 200 OK
  kubectl delete deploy lb-test && kubectl delete svc lb-test
  ```

- [ ] `kubectl get events -n metallb-system --sort-by=.lastTimestamp | tail` — `assigned IP "192.168.3.x"`, `announcing from node "talos-..."` 메시지

## 한계 / 의도적으로 하지 않은 것

- **L2 only — BGP 안 씀** — 라우터 BGP peering이 없는 홈랩에서 BGP는 과한 복잡도. 노드가 다른 L2 세그먼트로 분산되면 그때 검토.
- **단일 IPAddressPool** — 환경 분리(dev/prod, 내부/외부)는 단일 운영자 환경에서 의미 없음. 필요해지면 IPAddressPool 추가 + label selector로 분리.
- **announce 노드를 핀하지 않는다** — Service 단위로 announce 노드가 갈리고, 노드 장애 시 다른 speaker가 인계한다.
- **speaker가 hostNetwork** — namespace 격리가 약하다. `metallb-system`에 다른 컴포넌트를 함께 두지 않는다.

## 트러블슈팅

- **EXTERNAL-IP가 `<pending>` / 할당됐는데 외부에서 접속 안 됨** — 원인·조치 분기는 아래 연결된 트러블슈팅 페이지에 있다. 1차 진단은 각각 `kubectl describe svc <name>`(events)과 `kubectl logs -n metallb-system -l app.kubernetes.io/component=speaker --tail=50`.
- **두 노드가 동시에 같은 IP를 announce** — 원인. speaker 간 통신 단절로 leader election이 깨짐(정상은 한 노드만 announce). 진단. `kubectl logs -n metallb-system -l app.kubernetes.io/component=speaker --tail=50` — 서로 다른 노드가 같은 IP를 announce하는 로그. 조치. 노드 간 통신(speaker hostPort 7472/7946 포함) 단절을 복구 — 노드 네트워크/방화벽 확인. 확인. 같은 L2의 다른 호스트에서 `arping -c 3 <EXTERNAL_IP>` — 응답 MAC이 하나로 수렴.

## 제거

```bash
kubectl delete -f l2advertisement.yaml -f ipaddresspool.yaml
helm uninstall metallb -n metallb-system
kubectl delete ns metallb-system
```

**CRD는 helm uninstall로 안 지워질 수 있다.** 제거하면 남아 있는 LoadBalancer Service들의 EXTERNAL-IP가 재할당되지 않으므로, 먼저 의존 Service 목록을 확인한다:

```bash
kubectl get svc -A --field-selector spec.type=LoadBalancer
```

## 연결된 런북 / 트러블슈팅

- [트러블슈팅 — LoadBalancer Service의 EXTERNAL-IP가 `<pending>`](Operating-Troubleshooting#loadbalancer-service의-external-ip가-pending)
- [트러블슈팅 — EXTERNAL-IP는 할당됐는데 외부에서 접속 안 됨](Operating-Troubleshooting#external-ip는-할당됐는데-외부에서-접속-안-됨)
- [네트워크 토폴로지 — MetalLB L2 announce](Concepts-Network-Topology#metallb-l2-announce)
