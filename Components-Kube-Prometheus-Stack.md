Prometheus Operator 기반의 메트릭 수집·시각화·알림 스택 — Prometheus / Grafana / Alertmanager / node-exporter / kube-state-metrics를 차트 하나로 배포한다.

## 역할

| 서브컴포넌트 | 형태 | 책임 |
|---|---|---|
| Prometheus | StatefulSet — PVC 20Gi, retention 7d / 18GB cap | 시계열 수집·저장 |
| Grafana | Deployment — PVC 5Gi | 대시보드. 외부 노출은 Grafana만 |
| Alertmanager | StatefulSet — PVC 2Gi | 알람 라우팅 |
| node-exporter | DaemonSet 6/6 (cp 3 + wk 3) | 노드 OS 메트릭. hostNetwork + hostPID |
| kube-state-metrics | Deployment | k8s 객체 상태 메트릭 |
| Prometheus Operator | Deployment | CRD 기반 서브컴포넌트 reconcile |

## 위치 / 차트

- 폴더: [`kube-prometheus-stack/`](https://github.com/nineking424/k8s-ops/tree/main/kube-prometheus-stack) — `install.sh` / `values.yaml`의 권위 사본.
- 차트: `prometheus-community/kube-prometheus-stack` v84.5.0 (prometheus-operator app v0.90.1) — 버전 변경은 `install.sh` 상단 `CHART_VERSION` + 폴더 README의 버전 표기 갱신.
- Namespace: `monitoring` (자체, **PSA `privileged` 필수** — node-exporter용) / Helm release: `kube-prometheus-stack`

## 외부 노출

| 서비스 | 접근 |
|---|---|
| Grafana | `https://grafana.k8s.stjeong.com` — 외부 NPM(HTTPS 종단) → ingress-nginx(HTTP) |
| Prometheus | ClusterIP — port-forward로 접근 |
| Alertmanager | ClusterIP — port-forward로 접근 |

Grafana `grafana.ini`에 `domain=grafana.k8s.stjeong.com`, `root_url=https://grafana.k8s.stjeong.com`(`serve_from_sub_path=false`)이 박혀 있어 NPM 뒤에서도 redirect/링크가 HTTPS로 생성된다. Ingress는 `ingressClassName: nginx`, host `grafana.k8s.stjeong.com`, `tls:` 섹션 없음 — 구조는 [외부 노출 모델](Concepts-External-Exposure).

## 핵심 설정

| 항목 | 값 |
|---|---|
| StorageClass | `nfs-client` (default) — PVC 3개 전부 |
| Prometheus retention | `7d` + `retentionSize: 18GB` (PVC 20Gi에서 2GiB 헤드룸) |
| Grafana admin | user `admin` / password 차트 자동 생성 → Secret `kube-prometheus-stack-grafana` |
| 활성 ServiceMonitor | kube-apiserver / kubelet / coredns (+ 스택 자체 컴포넌트) |
| 비활성 ServiceMonitor | kube-controller-manager / kube-scheduler / kube-proxy / kube-etcd |
| Default rules / dashboards | enabled — 차트 제공 알람·대시보드 그대로 |

**PodSecurity.** node-exporter가 `hostNetwork` + `hostPID` + hostPath 마운트를 요구해 클러스터 기본 PSA `baseline:latest`에서 차단된다. `install.sh`가 `monitoring` ns에 `pod-security.kubernetes.io/{enforce,audit,warn}=privileged` 라벨을 자동으로 박는다 — 이 흐름을 우회해 차트만 설치하면 node-exporter가 안 뜬다.

## 의존

- **[nfs-client SC](Components-NFS-Subdir-External-Provisioner)** (default) — Prometheus / Grafana / Alertmanager PVC 전부.
- **[MetalLB](Components-MetalLB)** — Grafana Ingress가 ingress-nginx LB(`192.168.3.10`)를 통해 노출.
- **[ingress-nginx](Components-Ingress-NGINX)** — Grafana host 라우팅.
- **외부 NPM** — `*.k8s.stjeong.com` 와일드카드 + edge TLS. 이 컴포넌트 측 NPM 추가 설정은 불필요.

## 설치

```bash
./install.sh
```

내부 절차:

1. `monitoring` ns 생성 + PSA `privileged` 라벨
2. `helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack -n monitoring -f values.yaml --version 84.5.0 --wait --timeout 10m`
3. operator / Grafana rollout 대기

## Grafana 접속

```bash
kubectl get secret -n monitoring kube-prometheus-stack-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

- 외부(NPM 경유): `https://grafana.k8s.stjeong.com` — user `admin` / 위에서 출력된 password
- 클러스터 측만 빠르게 확인: `curl -sI -H 'Host: grafana.k8s.stjeong.com' http://192.168.3.10/login`

## Prometheus / Alertmanager 접속 (port-forward)

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090    # → http://localhost:9090
```

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-alertmanager 9093:9093  # → http://localhost:9093
```

## 검증 체크리스트

- [ ] `kubectl get pods -n monitoring` — 모두 Running: prometheus-`*`-0 2/2, alertmanager-`*`-0 2/2, operator 1/1, grafana 3/3, kube-state-metrics 1/1, node-exporter 6개(노드 수만큼) 각 1/1
- [ ] `kubectl get pvc -n monitoring` — 3개(Prometheus 20Gi / Alertmanager 2Gi / Grafana 5Gi) 전부 Bound
- [ ] `kubectl get ingress -n monitoring` — `kube-prometheus-stack-grafana`, HOSTS `grafana.k8s.stjeong.com`, ADDRESS `192.168.3.10`
- [ ] `curl -sI -H 'Host: grafana.k8s.stjeong.com' http://192.168.3.10/login` — `HTTP/1.1 200 OK` (클러스터 측)
- [ ] `curl -sI https://grafana.k8s.stjeong.com/login` — `HTTP/2 200` + 정상 cert chain (외부 NPM 경유)
- [ ] port-forward 후 `curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets | map(.health) | unique'` — `["up"]`만 나와야 정상
- [ ] `kubectl get servicemonitor -n monitoring` — 활성 SM(apiserver / kubelet / coredns / grafana / alertmanager / operator 등) 보임
- [ ] Grafana 로그인 → Dashboards → Browse — "Kubernetes / Compute Resources / Cluster" 등 기본 대시보드에 데이터 표시

## 한계 / 의도적으로 하지 않은 것

- **Loki / Promtail 없음 — 메트릭 전용** — 로깅은 별도 컴포넌트로 분리 도입 예정. [모니터링 — 로그](Operating-Monitoring#로그--별도-컴포넌트로-분리) 참조.
- **cp 4개 컴포넌트 ServiceMonitor 비활성** — controller-manager / scheduler / kube-proxy는 기본값에서 메트릭이 `127.0.0.1`에 바인딩되어 밖에서 긁을 수 없고(kube-proxy 자체는 DaemonSet 6/6로 배포 중), etcd는 Talos가 메트릭을 외부 노출하지 않는다. 활성화하려면 머신 컨피그 패치가 필요하다 — 분기는 [모니터링 — 활성 / 비활성 ServiceMonitor](Operating-Monitoring#활성--비활성-servicemonitor).
- **Prometheus replicas=1** — HA Prometheus는 Thanos 등 별도 도입이 필요. 현 단계는 단일 인스턴스.
- **Alertmanager 외부 알림 미연결** — Slack/Discord/메일 receiver 미설정. 알람을 외부로 흘리려면 `values.yaml`의 `alertmanager.config.receivers`에 추가.
- **Default rules / dashboards 그대로** — 차트 제공 세트를 그대로 쓴다. 클러스터 고유 알람은 별도 PrometheusRule로 추가.
- **Grafana DB는 SQLite(PVC 5Gi)** — 외부 RDB(MySQL/Postgres) 연결 안 함. 단일 운영자 환경에는 충분.

## 트러블슈팅

- **Pod이 PSA로 거부(`violates PodSecurity "baseline:latest"`)** — 원인. `monitoring` ns의 `privileged` 라벨 누락. 진단. `kubectl get ns monitoring -o yaml | grep pod-security`. 조치. `kubectl label ns monitoring pod-security.kubernetes.io/enforce=privileged --overwrite` 또는 `install.sh` 재실행. 확인. 문제 pod 재생성 후 Running.
- **PVC가 Pending** — 원인. provisioner 장애/도달성 문제가 대부분. 진단. `kubectl describe pvc -n monitoring <name>` — provisioner 에러 확인 (provisioner 상태는 `kubectl get pods -n nfs-subdir-external-provisioner`). 분기는 [트러블슈팅 — PVC가 Pending에서 안 넘어감](Operating-Troubleshooting#pvc가-pending에서-안-넘어감).
- **Grafana Ingress가 404(nginx default backend)** — 원인. host/IngressClass 불일치. 진단. `kubectl get ingress -n monitoring kube-prometheus-stack-grafana -o yaml` — host가 `grafana.k8s.stjeong.com`인지, class가 `nginx`인지. 조치. values의 ingress host 교정 후 upgrade. 확인. `Host:` 헤더 curl이 200.
- **Prometheus targets에서 cp 컴포넌트가 down** — 고장이 아니라 의도다. 위 비활성 ServiceMonitor 참조 — values에서 disable된 상태가 정상.
- **helm upgrade 후 CRD가 안 갱신됨** — 원인. `helm upgrade`는 CRD를 갱신하지 않는다(install 시에만 박음). 조치. 메이저 업그레이드 전 차트 저장소의 [Upgrading Chart 절차](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack#upgrading-chart)대로 CRD를 `kubectl apply --server-side -f <CRD 파일 URL>`로 먼저 적용한 뒤 upgrade. 전체 흐름은 [업그레이드와 롤백 — Helm 차트 업그레이드](Operating-Upgrades-And-Rollback#helm-차트-업그레이드).

## 제거

```bash
helm uninstall kube-prometheus-stack -n monitoring
```

**CRD 삭제 주의.** CRD(`monitoring.coreos.com`)는 uninstall 후에도 남을 수 있고, 지우면 다른 컴포넌트가 만든 ServiceMonitor/PrometheusRule CR이 통째로 사라진다. 삭제 전 의존 CR부터 확인한다:

```bash
kubectl get servicemonitor,podmonitor,prometheusrule -A
```

```bash
kubectl get crd | grep monitoring.coreos.com   # 의존이 없을 때만 개별 delete
```

`kubectl delete ns monitoring` 시 PVC도 함께 사라진다 — SC가 reclaim `Delete` + `archiveOnDelete=false`라 **NFS의 데이터도 즉시 삭제**된다.

## 연결된 런북 / 트러블슈팅

- [모니터링](Operating-Monitoring) — 진입점 / 대시보드 / 알람 카탈로그.
- [트러블슈팅 — Prometheus가 disk full](Operating-Troubleshooting#prometheus가-disk-full)
- [트러블슈팅 — Grafana 외부 접속이 안 되거나 redirect가 깨짐](Operating-Troubleshooting#grafana-외부-접속이-안-되거나-redirect가-깨짐)
- [트러블슈팅 — node-exporter pod이 일부 노드에서 안 뜸](Operating-Troubleshooting#node-exporter-pod이-일부-노드에서-안-뜸)
- [업그레이드와 롤백 — Helm 차트 업그레이드](Operating-Upgrades-And-Rollback#helm-차트-업그레이드) — CRD 갱신 절차 포함.
