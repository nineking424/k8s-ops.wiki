`kubectl top`과 HPA가 쓰는 리소스 메트릭 API(`v1beta1.metrics.k8s.io`)를 제공한다 — PV / LB / Ingress 의존이 전혀 없어 이 클러스터에 가장 먼저 도입된 컴포넌트다.

## 역할

- 노드/Pod의 CPU·Memory 사용량을 kubelet의 Summary API에서 수집해 in-memory로 보관, Aggregated API로 노출.
- HPA, VPA, `kubectl top` 등 클러스터 기본 도구가 의존.

## 위치 / 차트

- 폴더: [`metrics-server/`](https://github.com/nineking424/k8s-ops/tree/main/metrics-server) — `install.sh` / `values.yaml`의 권위 사본.
- 차트: `metrics-server/metrics-server` v3.13.0 (app v0.8.0) — 버전 변경은 `install.sh` 상단 `CHART_VERSION`만 수정.
- Namespace: `kube-system` / Helm release: `metrics-server`

## 의존

없음. PV / LB / Ingress 모두 불필요 — `talos-homelab`에서 가장 가벼운 시작점이었다.

## Talos 특이사항

Talos kubelet은 self-signed serving 인증서를 쓰므로 기본 설정의 metrics-server는 `x509: certificate signed by unknown authority`로 실패한다. `values.yaml`이 다음 args로 우회한다:

```yaml
args:
  - --kubelet-insecure-tls
  - --kubelet-preferred-address-types=InternalIP,Hostname,ExternalIP
  - --metric-resolution=15s
```

장기적으로는 kubelet serving cert를 cluster CA로 서명하도록 Talos 머신 컨피그를 패치(`--rotate-server-certificates`)할 수 있으나, 현 단계 표준은 insecure-tls다. 같은 L2 내부 클러스터라 위험은 낮다 — kubelet이 외부 네트워크에 노출되면 재검토.

## 설치

```bash
./install.sh
```

내부적으로 `helm upgrade --install metrics-server metrics-server/metrics-server -n kube-system -f values.yaml`을 호출한다. 멱등 — 재실행 안전.

## 검증 체크리스트

- [ ] `kubectl get pods -n kube-system -l app.kubernetes.io/name=metrics-server` — Running, READY 1/1
- [ ] `kubectl get apiservice v1beta1.metrics.k8s.io` — `AVAILABLE=True`
- [ ] `kubectl top nodes` — 6개 노드(cp 3 + wk 3)의 CPU/MEM 출력. 설치 직후에는 수치가 보이기까지 30~60초 걸린다.
- [ ] `kubectl top pods -A` — 모든 네임스페이스의 Pod 메트릭 출력

## 한계

- **CPU/Memory만** — disk·network·custom 메트릭 없음. 시계열 추세 분석은 [kube-prometheus-stack](Components-Kube-Prometheus-Stack)이 담당.
- **In-memory 보관** — `--metric-resolution=15s`로 긁은 최근 1~2분치만 유지한다. 과거 추이는 Prometheus에서 본다.
- **단일 replica** — `values.yaml`에 `replicas: 1`. 잠깐 죽어도 `kubectl top` / HPA만 영향이고, HPA는 30초~1분 뒤 다음 메트릭으로 복구된다. HA가 필요해지면 replicas 2 이상 + PodDisruptionBudget 활성화.
- **kubelet 인증서 검증 OFF** — 위 [Talos 특이사항](#talos-특이사항) 참조.

## 제거

```bash
helm uninstall metrics-server -n kube-system
```

CRD 없음. 클러스터 스코프 자원(APIService, ClusterRole/Binding)은 helm uninstall이 정리한다.

## 연결된 런북 / 트러블슈팅

- [트러블슈팅 — node가 NotReady로 떨어짐](Operating-Troubleshooting#node가-notready로-떨어짐) — `kubectl top`이 비어 있거나 일부 노드만 안 보일 때 1차 확인.
- [모니터링 — Prometheus targets 검증](Operating-Monitoring#prometheus-targets-검증) — metrics-server 자체 알람보다 Prometheus를 통한 추적이 일반적.
- [모니터링 — 활성 / 비활성 ServiceMonitor](Operating-Monitoring#활성--비활성-servicemonitor) — kubelet 메트릭은 Prometheus가 별도 경로로 다시 받아간다.
