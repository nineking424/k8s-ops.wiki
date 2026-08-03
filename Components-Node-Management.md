Talos 머신 컨피그 발급 + Proxmox VM 생성 스크립트. 클러스터의 토대 — 모든 컴포넌트는 이 위에서 동작한다.

클러스터 안에 배포되는 컴포넌트가 아니라 **노드 프로비저닝** 범주다 — helm도 `install.sh` 폴더 컨벤션도 적용되지 않는다. 세 범주의 구분은 [컴포넌트](Components).

## 역할

- `01-gen-talos-config.sh` — 클러스터 시크릿/CA + 머신컨피그 발급. **절대 재실행 금지.**
- `02-place-base-snippets.sh` — `_out/`의 base 컨피그를 PVE snippets에 배치. 멱등.
- `03-create-talos-vm.sh` — 노드별 user.yaml + Proxmox VM 생성. cp 역할이면 VIP 블록을 자동 삽입. 노드마다 호출. 역할별 기본 리소스: cp **4096 MiB / 2코어 / 32G**, worker **8192 MiB / 4코어 / 64G** — `--cpu` / `--memory` / `--disk`로 노드별 오버라이드.
- `node-management-guide.md` — 부트스트랩 / 노드 추가 / 업그레이드 / etcd 백업 / VIP 운영 / 트러블슈팅 종합 가이드.

스크립트는 **PVE 호스트에서 root로 실행**되는 것을 전제. 본 저장소의 사본은 작업/리뷰용이고, 실제 실행은 `pve:~/k8s-ops/node-management/`의 사본을 호출한다.

## 위치

- **작업 사본 (권위 있는)**: `node-management/` (본 저장소)
- **실행 사본**: `pve:~/k8s-ops/node-management/` — 작업 사본 변경 후 동기화 필수.

```bash
scp node-management/*.sh node-management/*.md pve:k8s-ops/node-management/
```

부트스트랩 결과물:

- `pve:~/talos-cluster/_out/` — `controlplane.yaml`, `worker.yaml`, **`talosconfig`**(절대 Git 커밋 금지).
- `pve:/var/lib/vz/snippets/` — base 2개(`_talos-cp-base.yaml`, `_talos-wk-base.yaml`) + 노드별 6개(`talos-cp-0{1,2,3}-user.yaml`, `talos-wk-0{1,2,3}-user.yaml`).

## 의존

없음 — 클러스터의 시작점.

## 한계 / 의도적으로 하지 않은 것

- **스크립트는 실행되는 PVE 호스트 1대에만 VM을 만든다** — `STORAGE` / snippets 경로 / `qm` 호출이 전부 로컬 호스트 기준. 현재 클러스터는 두 호스트에 분산돼 있다: talos-cp-01(VMID 106)만 `pve-main`, 나머지 5대(107·108·111·112·113)는 `pve`(192.168.1.3). cp를 두 호스트에 나눠 pve 단일 호스트 장애에도 etcd 멤버 1/3(cp-01)이 생존하는 배치다 — 쿼럼(과 VIP)은 잃지만 복구가 쉬워진다(2026-05-24 pve 전신 프리즈 사고에서 실증, 이후로도 의도적으로 유지). pve-main 쪽에서 새 노드를 만들려면 스크립트와 base snippets 사본이 그 호스트에도 있어야 한다.
- **스크립트는 Talos cluster 한 개만 다룬다** — 두 번째 클러스터를 만들려면 01의 `CLUSTER_NAME` / `CLUSTER_VIP`를 별도로 박은 사본이 필요. 같은 호스트에서 두 클러스터를 운영할 의도는 없음.
- **schematic ID 변경 자동화 없음** — 새 OS 익스텐션을 추가하려면 [factory.talos.dev](https://factory.talos.dev/)에서 새 schematic을 발급받고 03 스크립트의 `SCHEMATIC_ID`를 수동으로 갱신.
- **동기화는 수동** — 작업 사본과 PVE 사본의 동기화는 `scp` 한 줄. 자동 동기화(예: cron rsync)는 도입하지 않음 — 동기화 시점이 명시적이어야 안전.

## 연결된 런북

- [§3 노드 추가 / 제거](Operating-Runbook#3-노드-추가--제거)
- [§4 Talos OS 업그레이드](Operating-Runbook#4-talos-os-업그레이드)
- [§9 cluster endpoint / VIP 변경](Operating-Runbook#9-cluster-endpoint--vip-변경)

## 권위 있는 사본

세부 절차의 단일 진실은 [`node-management/node-management-guide.md`](https://github.com/nineking424/k8s-ops/blob/main/node-management/node-management-guide.md). 본 페이지는 그 가이드의 진입점이다.
