NAS `nknas`(192.168.1.4)의 단일 NFS export를 백엔드로 동적 PV를 만들어 주는 provisioner다 — 클러스터 default StorageClass `nfs-client`의 구현체.

## 역할

- PVC가 들어오면 provisioner가 NFS export 하위에 `<namespace>-<pvc-name>-<pv-name>/` 디렉토리를 만들어 PV로 노출.
- 클러스터 default StorageClass — PVC가 SC를 지정하지 않으면 자동으로 `nfs-client`가 잡힌다.
- 부트스트랩 직후 비어 있던 StorageClass 전제를 채워 stateful 워크로드([kube-prometheus-stack](Components-Kube-Prometheus-Stack) 등)를 가능하게 했다.

## 위치 / 차트

- 폴더: [`nfs-subdir-external-provisioner/`](https://github.com/nineking424/k8s-ops/tree/main/nfs-subdir-external-provisioner) — `install.sh` / `values.yaml`의 권위 사본.
- 차트: `nfs-subdir-external-provisioner/nfs-subdir-external-provisioner` v4.0.18 (app v4.0.2) — 버전 변경은 `install.sh` 상단 `CHART_VERSION`.
- Namespace: `nfs-subdir-external-provisioner` (자체) / Helm release: `nfs-subdir-external-provisioner`

## 백엔드

| 항목 | 값 | 메모 |
|---|---|---|
| NFS server | `192.168.1.4` | NAS `nknas` |
| Export path | `/volume1/nfsvolume` | 단일 export |
| Mount options | `nfsvers=3,nolock` | Synology 기본 호환. v4 이슈 시 조정 |
| StorageClass | `nfs-client` (cluster default) | provisioner `cluster.local/nfs-subdir-external-provisioner` |
| reclaimPolicy | `Delete` | PVC 삭제 시 NFS 디렉토리도 제거 |
| archiveOnDelete | `false` | 보존 안 함. 필요해지면 `true`로 |
| allowVolumeExpansion | `true` | PVC 용량 증가 허용 |
| accessModes | `ReadWriteOnce` | RWX 요청도 동작 — 아래 참조 |

**단일 export 가정.** PVC가 늘어나도 같은 export 하위 디렉토리로 분리될 뿐 export는 하나다 — 컴포넌트별 SC/export 분리 의도 없음.

**RWX 동작.** provisioner는 PVC 단계에서 accessMode를 검증하지 않으므로 `ReadWriteMany` 요청도 PV가 정상 생성된다 — NFS export 자체가 RWX를 지원하기 때문.

## 의존

없음 (NAS는 클러스터 외부 자원). 클러스터 측은 노드↔NAS 간 L2 도달성 + NAS export 권한만 갖추면 된다. Talos kubelet은 NFS 클라이언트를 자체 포함 — 노드에 패키지 설치가 필요 없다.

## 설치

```bash
./install.sh
```

내부적으로 `helm upgrade --install nfs-subdir-external-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner -n nfs-subdir-external-provisioner -f values.yaml`을 호출한다. 자체 namespace를 생성/사용.

## 검증 체크리스트

- [ ] `kubectl get pods -n nfs-subdir-external-provisioner` — provisioner pod Running, READY 1/1
- [ ] `kubectl get sc` — `nfs-client (default)` 보임
- [ ] 시험 PVC 동적 프로비저닝:

  ```bash
  kubectl apply -f - <<'YAML'
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata: { name: nfs-test, namespace: default }
  spec:
    accessModes: [ReadWriteOnce]
    resources: { requests: { storage: 1Gi } }
  YAML
  kubectl get pvc nfs-test -w   # Bound까지 수십 초
  ```

- [ ] PV Bound 후 NAS의 `/volume1/nfsvolume/default-nfs-test-<pv>/` 디렉토리가 실제로 생겼는지 확인
- [ ] 정리: `kubectl delete pvc nfs-test` — reclaimPolicy=Delete라 NFS 디렉토리도 함께 사라진다

## 한계

- **NAS가 SPOF** — NAS가 죽으면 모든 PVC 워크로드가 IO 블록. 분산 블록 스토리지(Longhorn / Rook-Ceph)는 미도입 — 필요해지면 그때.
- **Snapshot / Volume Cloning 미지원** — 차트가 CSI VolumeSnapshot을 제공하지 않는다. 백업은 NAS 레벨(Synology 스냅샷 / rsync)에서.
- **reclaimPolicy=Delete + archiveOnDelete=false** — PVC 삭제가 곧 데이터 삭제다. 우발적 삭제 보호가 필요한 워크로드는 NAS 측 스냅샷에 의존하거나 `archiveOnDelete=true`로 전환.
- **단일 provisioner replica** — provisioner는 PV 생성 시점에만 호출된다. 일시 다운돼도 기존 PV의 IO에는 영향 없음.
- **NFS v3 고정** — `nfsvers=3,nolock`. NFSv4가 필요하면 `values.yaml`의 `nfs.mountOptions`를 `nfsvers=4.1,...`로 바꿔 `helm upgrade -f values.yaml` + NAS에서 v4 활성화. v4 강제 시 `nolock`과 충돌하는 케이스가 있어 기본은 v3.
- **권한 분리 없음** — 모든 PVC가 같은 export 아래 평면 디렉토리로 생성된다. namespace 격리는 NAS 권한이 아니라 k8s API(RBAC)의 몫.

## 트러블슈팅

- **`mount.nfs: access denied by server`** — 원인. NAS export 허용 IP에 노드 대역(192.168.2.0/24)이 빠짐. 진단. `kubectl describe pod <pod>` — 이벤트의 mount 에러 확인. 조치. NAS 관리도구에서 export 허용 IP에 노드 대역 추가. 확인. pod 재기동 후 Running + 볼륨 마운트 성공.
- **PVC/PV가 Pending에 멈춤** — 원인. NFS 도달성/권한 문제로 provisioner가 PV를 못 만드는 경우가 대부분. 진단. `kubectl logs -n nfs-subdir-external-provisioner -l app=nfs-subdir-external-provisioner --tail=50`. 조치·확인 분기는 [트러블슈팅 — PVC가 Pending에서 안 넘어감](Operating-Troubleshooting#pvc가-pending에서-안-넘어감).

## 제거

```bash
helm uninstall nfs-subdir-external-provisioner -n nfs-subdir-external-provisioner
kubectl delete ns nfs-subdir-external-provisioner
```

CRD 없음. 단, **기존 PVC가 이 SC를 쓰고 있으면 PV가 고아가 된다** — 제거 전에 의존 PVC 목록을 반드시 확인:

```bash
kubectl get pvc -A -o jsonpath='{range .items[?(@.spec.storageClassName=="nfs-client")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
```

## 연결된 런북 / 트러블슈팅

- [런북 §7 — NFS 마운트 장애](Operating-Runbook#7-nfs-마운트-장애)
- [트러블슈팅 — PVC가 Pending에서 안 넘어감](Operating-Troubleshooting#pvc가-pending에서-안-넘어감)
- [트러블슈팅 — NFS PVC가 mount 실패 / 읽기·쓰기 IOhang](Operating-Troubleshooting#nfs-pvc가-mount-실패--읽기쓰기-iohang)
