본 프로젝트의 시크릿 보관/적용 정책. 단일 운영자 환경 — 가장 단순한 정책부터 시작해 필요해지면 위로 옮긴다.

## 기본: values.yaml 하나만 둔다

```
<component>/
├── values.yaml            # helm이 실제로 먹는 값. Git 추적 대상
└── install.sh             # values.yaml을 -f로 helm에 전달
```

helm이 먹는 파일이 곧 형상관리 대상이다. `values.yaml` 하나만 두고 Git으로 추적한다.

과거의 `values.template.yaml`(placeholder만 박힌 추적본) ↔ `values.yaml`(gitignore된 실제본) 분리는 **폐기했다**. 실측 근거: 5쌍 전부 바이트 단위로 동일했고, placeholder 0개, 시크릿 0개였다. Grafana admin 비밀번호조차 차트가 생성해 클러스터 안 Secret에 넣는다. 즉 분리가 지키는 것이 없으면서, Git이 추적하는 파일이 helm이 실제로 먹는 파일이 아니라는 모순만 만들고 있었다.

시크릿이 실제로 필요한 컴포넌트가 생기면 **그때 그 컴포넌트만** 분리하거나 sealed-secrets / SOPS로 간다 — [향후 옵션](#향후-옵션) 참고. 전 컴포넌트에 선제적으로 컨벤션을 거는 방식으로는 돌아가지 않는다.

## .gitignore 패턴

전역 `**/values.yaml` 패턴은 제거됐다 — 컴포넌트의 `values.yaml`은 전부 Git에 올라간다. `.gitignore`에는 인증 파일(`talosconfig` / `kubeconfig`)과 실제 시크릿이 박히는 파일(예: `pve-watchdog/.env`)만 남는다.

시크릿이 들어가는 values가 생기면 그때 그 파일만 컴포넌트별로 명시(`<component>/values.yaml`)해 제외한다. 전역 패턴으로 되돌리지 않는다 — 그러면 다시 "추적되는 파일 ≠ 적용되는 파일"이 된다.

## 클러스터 측 Secret 관리

helm 차트가 자동으로 만드는 Secret(예: kube-prometheus-stack의 `kube-prometheus-stack-grafana`의 `admin-password`)은 **클러스터 안에서만** 존재한다. 운영자가 값을 알아야 하면 `kubectl get secret ... -o jsonpath` 로 출력.

```bash
kubectl get secret -n monitoring kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

차트가 자동 생성하지 않는 Secret(예: 외부 API 토큰을 클러스터 워크로드에 주입)은 별도 매니페스트로 작성하고 `kubectl apply`로 박는다. 그 매니페스트는 Git 커밋 금지 — 그 파일만 `.gitignore`에 명시한다.

## 클러스터 전체 권한 인증 파일

| 파일 | 위치 | 권한 | 처리 |
|---|---|---|---|
| `talosconfig` | `pve:~/talos-cluster/_out/talosconfig` | Talos 클러스터 전체 권한 | **Git 커밋 절대 금지**. 1Password / Vault / 백업 디스크 등 별도 보관소 |
| `kubeconfig` | `~/.kube/config` (로컬) | k8s 클러스터 전체 권한 | Git 커밋 금지. 클라이언트 인증서가 박혀 있다 |
| etcd 백업 (`etcd-*.db`) | `pve:~/talos-backups/` | 클러스터 상태 전체 | Git 커밋 금지. 백업 정책에 따라 별도 보관 |

이 셋은 컴포넌트 시크릿보다 더 민감 — 잃거나 유출되면 클러스터 자체를 다시 만들어야 한다. 본 디렉토리에 들어올 일 없도록 `.gitignore`와 별개로 운영자 머릿속에 박아둔다.

**위키도 공개 표면이다.** 문서를 위키로 옮기면서 접근 제어가 없어졌다는 점은 그대로다 — 시크릿 값·인증 파일 내용은 위키 페이지에도 절대 싣지 않는다. 문서 발행 경로는 [문서 관리](Developer-Docs) 참고.

## 향후 옵션

운영자가 늘거나 GitOps를 도입할 때, 다음 도구 중 하나로 일원화 검토:

| 도구 | 모델 | 적합한 상황 |
|---|---|---|
| **sealed-secrets** | Bitnami sealed-secrets controller가 클러스터 안에서 복호화 | Secret 자체를 Git에 (암호화된 형태로) 커밋하고 싶을 때 |
| **external-secrets** | 외부 시크릿 저장소(Vault, AWS SM, 1Password 등)를 클러스터에 주입 | 이미 시크릿 저장소를 별도로 운영할 때 |
| **SOPS** | 파일 암호화 (KMS 또는 age 키) | values.yaml 같은 파일을 암호화된 채 Git 커밋. helm-secrets와 결합. |

현재는 단일 운영자 + helm 컴포넌트 5개이고 values에 시크릿이 하나도 없어 별도 도구가 필요 없다. 도입 시점은 [컴포넌트 추가 컨벤션 § GitOps 도입](Developer-Contributing#gitops-도입-현재-안-함)과 같이 본다 — GitOps 도입과 시크릿 도구 일원화는 보통 같은 시점에 일어난다.

## 알려진 한계

- **현재는 시크릿 회전 정책 없음** — 차트가 자동 생성한 Grafana admin-password 등은 helm uninstall/install 사이에서만 회전된다. 정기 회전이 필요해지면 별도 절차를 만든다.
- **values.yaml에 시크릿을 넣지 않는 것은 규율에 의존한다** — `values.yaml`이 Git 추적 대상이므로, 시크릿을 적어 넣으면 그대로 커밋된다. pre-commit hook 등 자동 가드는 없음. 단일 운영자 환경에서 충분하다는 가정이고, `git diff`로 커밋 직전 확인하는 습관이 마지막 방어선.
