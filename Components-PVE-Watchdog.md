Proxmox 호스트 `pve`(192.168.1.3)가 커널 hard hang으로 멈춰도 사람 없이 복구되도록, 클러스터 밖 — 상시 가동 맥 `nkmini`(192.168.1.7)의 Docker 컨테이너 — 에서 pve를 감시하고 장시간 무응답이면 Tapo 스마트플러그로 전원을 껐다 켠다. `nkmini`는 원격 어딘가가 아니라 **`k8s-ops` 저장소가 놓인 로컬 맥 자신**이다 — 워치독 상태는 그 맥에서 바로 본다.

## 무엇을 / 왜

pve(HUANANZHI X99 보드)는 **자체 하드웨어 워치독으로 자가복구가 불가능**하다:

- `iTCO_wdt`는 로드·무장까지는 되지만(Wellsburg TCO v2, heartbeat 30s) **BIOS NO_REBOOT 봉인으로 실제 리셋을 못 한다**. 2026-05-29 `echo c > /proc/sysrq-trigger` 강제 패닉 실검증에서 boot 로그 23:26~00:25 약 59분 공백(수동 Tapo power cycle로 복구)으로 확정.
- `softdog`는 커널 hard hang 시 타이머도 같이 멈춰 무력하다.

2026-05-24 전신 프리즈가 **~5.75일 방치**된 근본 이유가 이것이다. 따라서 **pve 외부에서 전원을 끊는 것**만이 완전한 자가복구 수단이다.

이 운영도구는 클러스터 밖 — **`nkmini`(192.168.1.7), `k8s-ops` 저장소가 놓인 그 맥** — 의 Docker 컨테이너에서 돌며 pve를 헬스체크하고, 장시간 무응답이면 **Tapo P110 스마트플러그("Main Rack", 192.168.150.226)** 로 power cycle 한다. 감시자를 **Proxmox 클러스터와 독립적인** 맥에 두어, pve뿐 아니라 다른 Proxmox 노드(pve-main 등)가 같이 죽어도 복구가 가능하다.

**네트워크 전제.** Docker Desktop(맥) 컨테이너는 기본 bridge 네트워크에서 NAT로 LAN에 도달한다 — `pve:8006`, `pve:22`, `Tapo:80` 모두 컨테이너에서 OPEN 확인(2026-05-30). `network_mode: host`는 맥에선 의미가 다르므로 쓰지 않는다.

## 동작

컨테이너 안에서 `watchdog.py`가 무한 루프로 `CHECK_INTERVAL`(기본 120초)마다 점검한다.

1. **TCP 헬스체크** — pve의 `:8006`(pveproxy) → `:22`(sshd) 순으로 connect. 하나라도 열리면 alive. ICMP(ping)는 컨테이너에서 불안정해 쓰지 않는다.
2. **오판 방지(sanity)** — pve가 무응답이어도 **Tapo(`:80`)에 도달 가능할 때만** down으로 센다. 둘 다 안 닿으면 컨테이너/LAN 네트워크 장애로 보고 카운트하지 않는다 — 멀쩡한 pve를 죽이지 않기 위한 장치.
3. **연속 실패 누적** — `fail_count`를 `/data/state.json`에 기록. 컨테이너가 재시작돼도 유지된다.
4. **임계 도달 시 power cycle** — `fail_count`가 `FAIL_THRESHOLD`(기본 10, 120초×10 = **20분 무응답**)에 이르면 Tapo off → `OFF_WAIT_SEC`(60초) 대기 → on.
5. **WoL 안전망** — on 후 `WOL_WAIT_SEC`(8초) 뒤 WoL 매직패킷 전송. 컨테이너가 NAT 뒤라 L2 브로드캐스트가 LAN에 못 닿을 수 있어, directed unicast(`PVE_HOST`의 UDP 9/7)와 제한 브로드캐스트(255.255.255.255)를 함께 쏜다.

```mermaid
flowchart TD
    A["CHECK_INTERVAL 120초마다 점검"] --> B{"pve :8006/:22 TCP 연결?"}
    B -- 열림 --> C["alive — fail_count 리셋"]
    B -- 막힘 --> D{"Tapo :80 도달?"}
    D -- 불가 --> E["LAN 장애 판정 — 카운트 안 함"]
    D -- 가능 --> F["fail_count +1 (state.json 기록)"]
    F --> G{"임계 도달? (10회 = 20분)"}
    G -- 미달 --> A
    G -- 도달 --> H{"쿨다운 30분 경과 + 일일 3회 미만?"}
    H -- 아니오 --> I["스킵 — 로그만"]
    H -- 예 --> J["Tapo off → 60초 → on"]
    J --> K["8초 후 WoL 매직패킷"]
```

## 안전장치

| 장치 | 설정 | 목적 |
|---|---|---|
| 쿨다운 | `COOLDOWN_SEC=1800` (30분) | power cycle 후 재발동 최소 간격 — 부팅 중 재차단 방지 |
| 일일 한도 | `MAX_PER_DAY=3` | 하드웨어 완전 고장 시 무한 껐다켜기 방지. 초과하면 로그만 남기고 멈춘다 — 사람 개입 필요 |
| off 대기 | `OFF_WAIT_SEC=60` | PSU standby 전하를 완전히 빼서 "AC 복귀 시 자동 전원 On"이 걸리게 함 |
| WoL 안전망 | `WOL_MAC` | Tapo on 후에도 보드가 standby로 멈출 때(자동 전원 On 실패) 깨우는 보조 수단 |
| sanity 체크 | Tapo `:80` 도달 시에만 카운트 | 맥/LAN 장애를 pve 다운으로 오판하는 것을 방지 |

**OFF 60초의 근거(실측).** 10초 off는 PSU standby 캐패시터가 안 빠져 보드가 AC 손실을 인식 못 함 → "AC 복귀 시 자동 전원 On"이 안 걸려 **standby로 멈춤**(콘센트엔 전기가 와도 메인보드 OFF). 60초 off면 standby가 완전히 빠져 자동 전원 On에 성공한다. 전제: BIOS "Restore on AC Power Loss = Power On".

**쿨다운 30분의 근거(실측).** 정상 콜드부팅이 ~7.3분(전원 인가 → 네트워크 up)이다. 쿨다운이 부팅 시간보다 짧으면 부팅 중에 재차단해 영영 못 올라온다 — 2026-05-30 실검증에서 `OFF_WAIT 10→60초`, `COOLDOWN 600→1800초` 튜닝을 도출했다.

요점: 임계 20분 + 쿨다운 30분 vs 콜드부팅 ~7.3분 — 오판이나 부팅 중 재차단의 여지가 거의 없다.

## 환경변수

이름과 기본값의 권위 소스는 `watchdog.py`. 배포값은 `docker-compose.yml`의 `environment`(+ `.env`)로 주입한다.

| 변수 | 기본값 (`watchdog.py`) | compose 설정 | 설명 |
|---|---|---|---|
| `PVE_HOST` | `192.168.1.3` | 동일 | 헬스체크 대상 호스트 |
| `TAPO_HOST` | `192.168.150.226` | 동일 | "Main Rack" P110 플러그 IP |
| `TAPO_EMAIL` / `TAPO_PASSWORD` | 빈 값 | `.env`로 주입 | Tapo 계정 — 없으면 기동 시 WARNING, 전원 제어 실패 |
| `STATE_FILE` | `/data/state.json` | (기본값 사용) | 상태 파일 경로 (`./data` 볼륨으로 영속화) |
| `CHECK_INTERVAL` | `120` | 동일 | 점검 주기(초) |
| `FAIL_THRESHOLD` | `10` | 동일 | 연속 실패 임계 — 120초×10 = 20분 무응답 시 발동 |
| `COOLDOWN_SEC` | `1800` | 동일 | 재발동 최소 간격(30분) |
| `MAX_PER_DAY` | `3` | 동일 | 일일 최대 power cycle |
| `OFF_WAIT_SEC` | `60` | 동일 | off → on 대기(초) |
| `WOL_MAC` | 빈 값 (WoL 비활성) | `22:40:6c:07:02:22` | WoL 대상 MAC — 빈 값이면 WoL 생략 |
| `WOL_WAIT_SEC` | `8` | (기본값 사용) | Tapo on → WoL 전송까지 대기(초) |
| `DRY_RUN` | 꺼짐 | 꺼짐 (주석 처리) | 켜면 전원 제어 대신 로그만. 빈 값/`0`/`false`/`False` 외의 모든 값이 켜짐 |

요점: 튜닝은 `docker-compose.yml`의 `environment`에서 하고, 바꾼 뒤 `docker compose up -d`로 컨테이너를 재생성해야 반영된다.

## 구성 파일

| 파일 | 설명 |
|---|---|
| `watchdog.py` | 본체 — 환경변수로 설정, stdout 로깅 |
| `Dockerfile` | `python:3.12-slim` + `tapo` 라이브러리(Rust 기반 wheel). `python -u`로 로그 즉시 flush |
| `docker-compose.yml` | 서비스 정의 — `restart: unless-stopped`, 설정 env, `./data` 볼륨 |
| `.env.template` | `TAPO_EMAIL`/`TAPO_PASSWORD` placeholder (git 추적) |
| `.env` | 실제 Tapo 계정 (**git 제외**) |
| `data/state.json` | 런타임 상태 `fail_count`/`last_pc`/`day_count` (**git 제외**) |

## 배포

맥에서 최초 1회:

```bash
cd ~/workspace/k8s/k8s-ops/pve-watchdog
cp .env.template .env          # 편집해 실제 TAPO_EMAIL / TAPO_PASSWORD 입력
docker compose up -d --build   # 빌드 + 백그라운드 기동
```

- Docker Desktop을 **로그인 시 자동 시작**으로 설정해 두면, 맥 재부팅 후에도 `restart: unless-stopped`로 컨테이너가 자동 복귀한다.
- **Tapo 계정 전제.** Tapo 앱 > 나 > 타사 서비스(Third-Party Compatibility) **ON**. 꺼져 있으면 `get_device_info()`가 `FORBIDDEN`으로 막힌다.

## 운영

클러스터 자원이 아니므로 `kubectl get pods -A`에 나타나지 않는다 — 상태를 보는 유일한 경로는 `nkmini`(= 저장소가 놓인 로컬 맥)에서의 `docker compose`다.

```bash
cd ~/workspace/k8s/k8s-ops/pve-watchdog
docker compose logs -f pve-watchdog   # 동작 로그 (시작/down/복구/power cycle)
cat data/state.json                   # 현재 상태 (fail_count / last_pc / day_count)
docker compose restart pve-watchdog   # 재시작
docker compose down                   # 중지/제거
```

power cycle이 발동하면 로그에 `POWER CYCLING pve via Tapo (off -> 60s -> on)` → `power cycle command sent OK`가 남는다. 일일 한도에 걸리면 `DAILY LIMIT hit ... manual intervention needed` — 이 로그가 보이면 하드웨어 고장을 의심하고 직접 개입한다.

## 생존 확인

워치독이 멈춰 있으면 **그동안 pve에는 자가복구 수단이 하나도 없다** — iTCO는 BIOS NO_REBOOT 봉인으로 실제 리셋을 못 하고, softdog은 커널 hard hang에 무력하기 때문이다. 게다가 멈춰도 알리는 곳이 없으므로, "돌고 있는지"를 주기적으로 직접 확인한다.

**1차 지표 — `data/state.json`의 mtime.** 정상이면 매 루프(`CHECK_INTERVAL`, 기본 120초)마다 갱신된다. pve가 alive인 경로에서도 `save_state()`를 부르기 때문에, 아무 일이 없어도 mtime은 계속 올라간다.

```bash
ls -l ~/workspace/k8s/k8s-ops/pve-watchdog/data/state.json
```

mtime이 **2분 이내**면 정상. 몇 시간·며칠 전에 멈춰 있으면 그 시점부터 워치독이 죽어 있던 것이다.

**2차 지표 — 컨테이너 상태.**

```bash
docker ps --filter name=pve-watchdog
docker logs pve-watchdog
```

다만 Docker 데몬 자체가 행이면 `docker` 명령이 응답 없이 타임아웃해 아무 판정도 못 준다. 그래서 **판정은 항상 1차 지표를 먼저 본다** — 파일 mtime은 데몬 상태와 무관하게 읽힌다.

**멈춰 있으면.** Docker Desktop을 재시작한 뒤 `docker compose up -d`로 컨테이너를 되살리고, `state.json`의 mtime이 다시 120초 주기로 갱신되는지 확인한다.

## 검증

도입 시 통과한 검증(2026-05-30):

- 컨테이너 LAN 도달성 — `pve:8006` / `pve:22` / `Tapo:80` 모두 OPEN.
- Tapo 인증 — 빌드 이미지에서 `get_device_info()` 성공(`device_on=True`).
- 헬스체크 — 정상 pve를 `tcp:8006`으로 alive 인식, `fail_count=0` 유지.
- dry-run — 가짜 down(`PVE_HOST=127.0.0.1`) + `DRY_RUN=1`로 임계 도달 → power cycle 경로 진입 확인.
- **end-to-end 실검증** — pve를 `echo c`(panic=0)로 강제 hang → 워치독이 실제 Tapo 전원 차단 발동(로그 `POWER CYCLING` + `command sent OK`) → 60초 off로 보드 자동 전원 On → 콜드부팅 ~7.3분 → k8s 5/5 Ready 자동 복구(당시 노드 5대 — 현재는 6대). 이 실검증에서 `OFF_WAIT 10→60초` / `COOLDOWN 600→1800초` 튜닝을 도출하고 WoL 안전망을 추가했다.

재검증이 필요할 때 — 전원 제어 없이 헬스체크 로직만 1회 도는 읽기전용 점검:

```bash
docker compose run --rm -e CHECK_INTERVAL=1 -e DRY_RUN=1 pve-watchdog \
  python -c "import watchdog as w; s=w.load_state(); w.check_once(s); print(s)"
```

## 한계 / 향후

- **알림 없음** — 현재 stdout 로그뿐. power cycle 발동 시 Discord 등 알림이 필요하면 `watchdog.py`의 `POWER CYCLING ...` 로그 지점에 훅을 추가한다.
- **감시자 SPOF** — `nkmini`(또는 그 위의 Docker Desktop)가 죽으면 워치독도 조용히 멈추고, 멈춘 사실을 알리는 경로가 없다. 그래서 [생존 확인](#생존-확인)의 mtime 점검이 실질적 방어선이다 — 필요 시 pve-main에 보조 워치독을 두어 상호 감시.
- 권위 있는 사본은 저장소의 [`pve-watchdog/` 폴더](https://github.com/nineking424/k8s-ops/tree/main/pve-watchdog)(`README.md` / `watchdog.py` / `docker-compose.yml`). 본 페이지는 그 README를 위키로 재구성한 것이다.

클러스터 전체 그림에서의 위치는 [Components](Components#클러스터-외-운영도구) 참고.
