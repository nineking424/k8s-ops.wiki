클러스터의 HTTP 외부 진입점이다 — MetalLB가 `192.168.3.10`으로 핀한 LoadBalancer 뒤에서 cluster-internal Service들에 host/path 기반 라우팅을 제공한다.

## 역할

- controller가 `Service type=LoadBalancer`로 노출 — [MetalLB](Components-MetalLB)가 `home-pool`에서 IP를 할당하고 어노테이션으로 **`192.168.3.10`에 핀**.
- IngressClass `nginx`가 클러스터 default — `ingressClassName` 미지정 Ingress도 자동으로 nginx가 처리.
- 외부 NPM이 `*.k8s.stjeong.com → 192.168.3.10:80`으로 HTTP forward + edge TLS 종단. 클러스터 측 Ingress는 HTTP만 정의한다(`tls:` 섹션 없음) — 전체 그림은 [외부 노출 모델](Concepts-External-Exposure).

## 위치 / 차트

- 폴더: [`ingress-nginx/`](https://github.com/nineking424/k8s-ops/tree/main/ingress-nginx) — `install.sh` / `values.yaml`의 권위 사본.
- 차트: `ingress-nginx/ingress-nginx` v4.15.1 (app v1.15.1) — 버전 변경은 `install.sh` 상단 `CHART_VERSION`.
- Namespace: `ingress-nginx` (자체) / Helm release: `ingress-nginx`

## 핵심 설정

| 항목 | 값 | 메모 |
|---|---|---|
| IngressClass | `nginx` (cluster default) | `controllerValue: k8s.io/ingress-nginx` |
| Service | LoadBalancer, `192.168.3.10` 핀 | `metallb.universe.tf/loadBalancerIPs` 어노테이션 — deprecated `loadBalancerIP` 필드 대신 |
| externalTrafficPolicy | `Local` | 클라이언트 source IP 보존 |
| Replicas | 2 | preferred podAntiAffinity(topologyKey `kubernetes.io/hostname`)로 서로 다른 노드에 분산 |
| AdmissionWebhook | enabled, `failurePolicy=Fail` | 차트가 cert 자동 patch |
| Metrics | disabled | 활성화 시 ServiceMonitor + 알람 반영 필요 |
| defaultBackend | disabled | 미사용 |

**배치.** controller pod은 worker에만 뜬다 — values에 cp 배제 설정이 있어서가 아니라 차트가 control-plane taint를 tolerate하지 않기 때문이다. anti-affinity는 preferred(권고)라 replica 2가 보통 worker 3대 중 서로 다른 2대에 흩어진다.

**PodSecurity.** controller는 기본 PSA `baseline:latest`에 호환(runAsNonRoot, `NET_BIND_SERVICE`만 추가) — MetalLB / kube-prometheus-stack과 달리 ns 라벨링이 필요 없다.

## 의존

- **[MetalLB](Components-MetalLB)** — LoadBalancer IP 할당의 전제.
- **외부 NPM** — `*.k8s.stjeong.com` 와일드카드 host를 받아 HTTP forward. 이 컴포넌트가 NPM을 관리하지 않는다.

## 설치

```bash
./install.sh
```

내부적으로 `helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx -f values.yaml --wait`를 호출한 뒤 `ingress-nginx-controller` rollout을 확인한다.

## 검증 체크리스트

- [ ] `kubectl get pods -n ingress-nginx -o wide` — `ingress-nginx-controller-*` 2개 Running, 서로 다른 worker에 분산
- [ ] `kubectl get svc -n ingress-nginx ingress-nginx-controller` — `EXTERNAL-IP`가 `192.168.3.10`
- [ ] `kubectl get ingressclass` — `nginx`, `IS-DEFAULT-CLASS=true`
- [ ] `kubectl get validatingwebhookconfiguration ingress-nginx-admission` — 보임
- [ ] 시험 Ingress:

  ```bash
  kubectl create deploy ing-test --image=nginx:1.27-alpine
  kubectl expose deploy ing-test --port=80
  kubectl create ingress ing-test --rule="ing-test.local/*=ing-test:80"
  curl -sI -H "Host: ing-test.local" http://192.168.3.10   # 200 OK
  kubectl delete ingress ing-test && kubectl delete svc ing-test && kubectl delete deploy ing-test
  ```

## 한계 / 의도적으로 하지 않은 것

- **HTTP only** — Ingress에 `tls:` 섹션을 두지 않는다. TLS는 외부 NPM이 edge에서 종단하고 클러스터 내부는 평문 HTTP만 흐른다. cert-manager 미도입 — 내부 TLS/mTLS가 필요해지는 시점에 도입.
- **Metrics 비활성** — 차트 metrics endpoint를 끔. 활성화하면 ServiceMonitor를 추가하고 [모니터링](Operating-Monitoring)에 알람을 반영한다.
- **`externalTrafficPolicy=Local`의 트래픽 단절 위험** — announce된 노드에 controller pod이 있어야 트래픽이 흐른다. controller pod을 가진 worker가 모두 죽으면 재스케줄 전까지 외부 진입이 끊긴다.
- **단일 controller class** — 두 번째 IngressClass를 동시 운영할 의도 없음. 추가하면 default 충돌.
- **AdmissionWebhook의 회색 지대** — helm 업그레이드 중 cert patch가 도는 짧은 구간에 새 Ingress 생성이 reject될 수 있다(`failurePolicy=Fail`).

## 트러블슈팅

- **EXTERNAL-IP가 `<pending>`** — 원인. MetalLB 쪽 문제(CR 누락 / 풀 소진)가 대부분. 진단. `kubectl describe svc -n ingress-nginx ingress-nginx-controller` — events 확인. 조치·확인은 [트러블슈팅 — LoadBalancer EXTERNAL-IP `<pending>`](Operating-Troubleshooting#loadbalancer-service의-external-ip가-pending).
- **Ingress 생성이 admission webhook에서 reject** — 원인. 잘못된 nginx config(중복 host, 잘못된 annotation)가 가장 흔함. 진단. `kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller --tail=50`. 조치. Ingress 명세 수정 후 재적용. 확인. 생성 성공 + `kubectl get ingress`에 ADDRESS 표시.
- **Webhook이 timeout — cert가 깨짐** — 원인. 차트가 자동 patch하는 webhook cert 만료/손상. 진단. `kubectl get validatingwebhookconfiguration ingress-nginx-admission`. 조치. `./install.sh` 재실행으로 cert patch job 재구동. 확인. 새 Ingress 생성이 통과.
- **`Local` 정책인데 응답 없음** — 원인. announce된 노드에 controller pod이 없음(pod 쏠림/worker 장애). 진단. `kubectl get pods -n ingress-nginx -o wide`. 조치. controller pod이 살아 있는 worker로 재스케줄되도록 노드 상태 복구. 확인. `curl -sI http://192.168.3.10` — 응답 수신 (worker 1대만 살아 있어도 정상).

## 연결된 런북 / 트러블슈팅

- [트러블슈팅 — Ingress가 503 혹은 default backend 404를 반환](Operating-Troubleshooting#ingress가-503-혹은-default-backend-404를-반환)
- [트러블슈팅 — Grafana 외부 접속이 안 되거나 redirect가 깨짐](Operating-Troubleshooting#grafana-외부-접속이-안-되거나-redirect가-깨짐) — 외부 NPM 쪽 진단 분기 포함.
- [외부 노출 모델](Concepts-External-Exposure)
