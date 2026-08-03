새 클러스터-레벨 컴포넌트(StorageClass, Operator, 차트)를 본 프로젝트에 올릴 때의 표준 흐름 — 처음 한 번 따라 해보는 사람 기준의 단계별 경로다. 폴더 컨벤션의 깊은 컨텍스트는 [컴포넌트 추가 컨벤션](Developer-Contributing), 시크릿 처리는 [시크릿 처리](Developer-Secrets) 참고.

여기서 다루는 것은 **클러스터 안에서 도는 Helm 컴포넌트**다. 노드 프로비저닝(`node-management/`)이나 클러스터 외 운영도구(`pve-watchdog/`)는 이 흐름을 타지 않는다 — 세 범주의 구분은 [컴포넌트](Components).

## 폴더 컨벤션

본 프로젝트는 컴포넌트별로 평면 폴더를 둔다.

```
<component>/
├── README.md           # 무엇 / 왜 / 의존 / 설치 / 검증 / 트러블슈팅 / 제거
├── install.sh          # helm upgrade --install 또는 kubectl apply 단일 진입점
├── values.yaml         # (Helm) helm이 실제로 먹는 값. Git 추적 대상
└── *.yaml              # 추가 매니페스트 (IPAddressPool, Issuer, Secret 등)
```

폴더 이름은 **Helm 차트 이름** 또는 일반 통용 명을 따른다 — `metrics-server`, `nfs-subdir-external-provisioner`, `metallb`, `ingress-nginx`, `kube-prometheus-stack` 식.

## Helm vs raw manifest

| 방식 | 언제 | 진입점 |
|---|---|---|
| **Helm (권장)** | 차트가 있는 모든 컴포넌트 | `install.sh`에 `helm repo add` → `helm upgrade --install <release> <chart> -n <ns> --create-namespace -f values.yaml --version <X>` |
| **Raw manifest** | 차트가 없거나 컴포넌트가 매우 작을 때 | `install.sh`에 `kubectl apply -f`. CRD가 있으면 적용 순서 명시. |

차트 버전은 `install.sh` 상단에 `CHART_VERSION` 변수로 박는다. 바꿀 때 그 한 줄만 수정하면 되도록.

## 단계별 흐름

### 1. 폴더 만들고 README 골격부터

```
<component>/README.md     # 빈 파일에 아래 절 골격을 넣는다
<component>/install.sh    # chmod +x
```

README 절 순서: **무엇 / 왜** → **설치** → **핵심 설정** → **검증 체크리스트** → **트러블슈팅** → **제거**. 기존 클러스터 컴포넌트 README 5개가 모두 이 순서를 따른다 — 사이에 "한계 / 의도적으로 하지 않은 것", "연결된 런북 / 트러블슈팅" 절이 끼기도 한다.

### 2. install.sh 작성

`install.sh`는 idempotent해야 한다 — 두 번 돌려도 안전. helm 차트라면 `helm upgrade --install`이 그 역할. PSA 라벨이나 namespace 사전 작업이 필요하면 helm 호출 직전에 `kubectl label ns ... --overwrite` 식으로 박는다.

기존 `metallb/install.sh`와 `kube-prometheus-stack/install.sh`가 PSA `privileged` 라벨을 자동으로 박는 패턴을 참고.

### 3. values.yaml 작성

`values.yaml` 하나만 만들어 그대로 커밋한다 — helm이 먹는 파일이 곧 형상관리 대상이다. 과거의 `values.template.yaml` 분리 컨벤션은 폐기됐으니 템플릿 사본을 새로 만들지 않는다.

시크릿이 실제로 들어가는 컴포넌트라면 그때 그 파일만 `.gitignore`에 명시하거나 sealed-secrets / SOPS를 검토한다. 자세한 정책은 [시크릿 처리](Developer-Secrets).

### 4. README의 검증 체크리스트

설치 후 운영자가 무엇을 어떻게 확인하는지 체크박스로 적는다 — `kubectl get pods -n <ns>` Running 확인 + 컴포넌트 고유 검증(예: ingress면 시험 Ingress curl, metrics-server면 `kubectl top nodes`).

기존 컴포넌트 README 5개의 "검증 체크리스트" 절을 그대로 본받는다.

### 5. 위키 컴포넌트 페이지 추가

본 컴포넌트의 운영 컨텍스트(역할 / 의존 / 한계 / 연결된 런북)를 위키에 `Components-<Name>` 페이지로 짧게 요약한다 — 기존 페이지와 도입 현황은 [컴포넌트 현황](Components). 깊은 설치/검증은 repo의 `<component>/README.md`가 권위 있는 사본 — 위키 페이지에서는 README를 가리킨다.

### 6. 사이드바·현황 표 갱신

위키의 `_Sidebar.md`와 [컴포넌트 현황](Components) 표에 새 페이지를 반영하고, push 전에 본문 링크가 깨지지 않았는지 확인한다. 위키 관리 방식(파일명 = 제목 = URL, 링크 형식)과 push 전 링크 체크 절차는 [위키 문서 관리](Developer-Docs).

### 7. 도입 순서 표 갱신

[루트 `CLAUDE.md`의 권장 도입 순서 표](https://github.com/nineking424/k8s-ops/blob/main/CLAUDE.md)에서 해당 컴포넌트를 "✓ 도입 완료"로 마크.

## 충돌 회피

- **CRD가 있는 차트**(cert-manager, prometheus-operator 등)는 helm uninstall 시 CRD가 자동 삭제되지 않을 수 있다. 의존 CR이 다른 컴포넌트에 있으면 통째로 사라지므로 `helm uninstall` 전에 의존 목록 확인.
- **네임스페이스 공유 금지** — 컴포넌트당 자체 namespace. 코어 네임스페이스(`kube-system`, `ingress-nginx`, `metallb-system`, `monitoring`, `nfs-subdir-external-provisioner`)는 그 컴포넌트 전용.
- **클러스터 스코프 자원**(ClusterRole, ClusterRoleBinding, ValidatingWebhookConfiguration)은 이름이 겹치면 다른 컴포넌트가 깨진다. 차트 기본값을 그대로 쓰고 임의 변경 자제.

## 설치 후 확인 한 줄

도입한 컴포넌트의 README 검증 체크리스트를 모두 통과하면, 의존하는 다른 컴포넌트(이전 단계 도입분)가 여전히 정상인지도 한 번 확인한다 — 새 PSA 라벨 / IngressClass 변경이 옆 컴포넌트의 admission을 깨는 경우가 가장 흔한 회귀 패턴.
