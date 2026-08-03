**Proxmox + Talos로 구성한 홈랩 Kubernetes 클러스터 `talos-homelab`의 운영·관리 문서다.**
클러스터 매니페스트, 노드 프로비저닝 스크립트, 운영 가이드는 [nineking424/k8s-ops](https://github.com/nineking424/k8s-ops)에 모으고, 이 위키가 그 운영 문서를 담당한다.

➡️ [일상 접근 패턴](Getting-Started-Daily-Access) · [런북](Operating-Runbook) · [트러블슈팅](Operating-Troubleshooting)

## 무엇을 해결하나

- **부트스트랩 절차의 권위 있는 사본** — Proxmox에 cloud-init으로 Talos 노드를 찍어내는 `01`/`02`/`03` 스크립트와 그 컨벤션을 [node-management](Components-Node-Management) 한곳에 둔다. PVE 호스트 사본과 동기화 규약을 명시.
- **클러스터 컴포넌트 추가의 표준 폴더 골격** — `<component>/` 하나에 `install.sh`/`values.yaml`/`README.md`가 같은 컨벤션으로 들어가, 운영자가 다른 컴포넌트로 옮겨가도 동일한 진입점을 쓴다.
- **장애 대응의 진단 한 줄** — 새벽 3시에 `kubectl`/`talosctl`/`ssh pve` 한 줄을 어디서 보고 어떤 신호로 분기하는지 [트러블슈팅](Operating-Troubleshooting)과 번호로 참조 가능한 [런북](Operating-Runbook)에서 단일 경로로 정리.
- **외부 노출 / TLS 책임 분리** — 외부 nginx proxy manager(NPM)가 `*.k8s.stjeong.com` 와일드카드 + edge TLS를 담당하므로 클러스터 측은 HTTP Ingress만 정의한다. cert-manager / DNS / TLS 설정 불필요 — 구조는 [외부 노출 모델](Concepts-External-Exposure).
- **호스트 프리즈의 자동 복구** — pve 호스트는 하드웨어 워치독이 불능이라, 외부(상시 가동 맥 `nkmini` = 저장소가 놓인 로컬 맥)의 [pve-watchdog](Components-PVE-Watchdog)이 무응답을 감지해 스마트플러그로 power cycle 한다. 조용히 멈출 수 있으므로 [생존 확인](Components-PVE-Watchdog#생존-확인)을 주기적으로 돌린다.

## 누가 쓰나

| 역할 | 무엇을 하는가 | 시작 페이지 |
|---|---|---|
| **Operator** | kubectl/talosctl로 클러스터를 매일 다루고, 장애 대응을 한다 | [→ 일상 접근 패턴](Getting-Started-Daily-Access) |
| **Integrator** | 새 컴포넌트(차트/매니페스트)를 도입한다 | [→ 새 컴포넌트 도입](Getting-Started-Adding-A-Component) |
| **Contributor** | 스크립트를 고치고 폴더 컨벤션을 손본다 | [→ 컴포넌트 추가 컨벤션](Developer-Contributing) |

## 핵심 개념 한눈에

```mermaid
flowchart TD
    npm["외부 NPM — *.k8s.stjeong.com, edge TLS 종단"] -->|"HTTP :80"| ing["ingress-nginx — 192.168.3.10 (MetalLB)"]
    admin["kubectl · talosctl"] -->|":6443"| vip["cluster endpoint VIP — 192.168.2.100"]
    pve["Proxmox — pve + pve-main"] -->|"VM 6대"| k8s
    ing --> k8s["talos-homelab — cp ×3 · worker ×3"]
    vip --> k8s
    k8s -.->|"PV"| nfs["NAS nknas — nfs-client SC"]
```

자세한 컴포넌트 구조는 [아키텍처](Concepts-Architecture), 서브넷·VIP·LB 풀 분리는 [네트워크 토폴로지](Concepts-Network-Topology) 참고.

## 다음 단계

- 클러스터에 처음 들어왔다면: [일상 접근 패턴](Getting-Started-Daily-Access) — kubectl 컨텍스트, `ssh pve`, `talosctl` 사용 위치를 정리.
- 장애 대응이 급하면: [트러블슈팅](Operating-Troubleshooting) — 증상 → 진단 한 줄 → 조치 → 확인.
- 절차가 필요하면: [런북](Operating-Runbook) — 번호로 매겨진 시나리오.
- 새 컴포넌트를 올리려면: [새 컴포넌트 도입](Getting-Started-Adding-A-Component), 그리고 [컴포넌트 추가 컨벤션](Developer-Contributing).
- 컴포넌트 도입 현황·순서: [컴포넌트 개요](Components).
- 자주 묻는 질문: [FAQ](FAQ) — 설계 결정의 이유(왜 cert-manager가 없나 등)와 운영 질답.
