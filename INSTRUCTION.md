# micro-jainslee-smscgw (OTA SMSC-GW) — Docker instruction

## QUICK START

**A. From a source checkout** (run in the repository root):

```bash
./build/docker-build.sh                       # expect: == done == + both images listed
cd docker
cp config/.env.example .env                   # expect: exit 0
docker compose up -d                          # expect: exit 0, services start in order
sleep 30                                        # expect: wait for startup
docker compose ps                              # expect: postgres, smscgw, ss7-simulator all (healthy)
curl -sS -i --max-time 15 http://127.0.0.1:8088/health   # expect: HTTP/1.1 200 OK + {"status":"ok"}
curl -sS -i --max-time 20 -X POST -H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab' 'http://127.0.0.1:8088/sendsms?msisdn=100000000004&text=Hello%20SS7%20Docker'
                                                 # expect: HTTP/1.1 202 Accepted, "channel":"ss7","stubbed":false
docker compose down                            # expect: exit 0, containers removed, volumes kept
```

**B. From the release zips** (no source tree; run in the directory holding the zips + `deploy-bundle/`):

```bash
mkdir -p app sim                              # expect: exit 0
unzip -q micro-jainslee-smscgw-1.0.0.zip -d app    # expect: exit 0
unzip -q jss7-simulator-1.0.0.zip -d sim           # expect: exit 0
docker load -i app/micro-jainslee-smscgw-1.0.0.tar  # expect: Loaded image: micro-jainslee-smscgw:latest
docker load -i sim/jss7-simulator-1.0.0.tar         # expect: Loaded image: jss7-simulator:latest
cd deploy-bundle
cp .env.example .env                     # expect: exit 0
docker compose up -d                          # expect: exit 0; first start pulls postgres:16-alpine (internet if not cached)
sleep 30                                        # expect: wait for startup
docker compose ps                              # expect: postgres, smscgw, ss7-simulator all (healthy)
curl -sS -i --max-time 15 http://127.0.0.1:8088/health   # expect: HTTP/1.1 200 OK + {"status":"ok"}
curl -sS -i --max-time 20 -X POST -H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab' 'http://127.0.0.1:8088/sendsms?msisdn=100000000004&text=Hello%20SS7%20Docker'
                                                 # expect: HTTP/1.1 202 Accepted, "channel":"ss7","stubbed":false
docker compose down                            # expect: exit 0, containers removed, volumes kept
```

First start gets ONE free 7-day trial, then a signed licence is required — see [After 7 days: licence](#8-after-7-days-licence). Details: [Prerequisites](#1-prerequisites) · [Build & export](#2-build-and-export) · [Start](#3-start-the-stack-from-a-clean-state) · [Verify](#4-verify) · [Config](#5-what-config-the-stack-uses) · [Troubleshooting](#7-troubleshooting).

---

## 7-day trial and signed licence (important)

> The Docker image is the **build-time ENFORCED** trial build. **First start of an installation gets ONE free 7-day trial — `docker compose up -d` works out of the box without a licence.** The app logs `trial active ... trialEndsAt=...` and a **REQUEST CODE** (`OTA-<installationId>`).
>
> **After 7 days** the app logs `LICENCE TRIAL EXPIRED` and shuts down cleanly with exit code **3**. Without a valid licence a restart logs `LICENCE REFUSED ...` and exits **1**; `restart: "no"` on the app in compose prevents a crash-loop. The owner issues a signed Ed25519 licence with a **higher `--sequence`** and at most 7 days validity; place it at `docker/licence/licence.json` and start manually with `docker compose up -d`.
>
> State is stored in **both** the app data volume (`/opt/ota/data/licence-state.json`) and PostgreSQL (`ota_config_doc.id='licence-state'`), so deleting only one does not renew the trial. **Deleting all volumes (`docker compose down -v`) creates a new installation and a new trial.** This deters casual reuse, not someone who has the source code (the normal `./build/package-dist.sh` build into `dist/` stays unenforced).

---

## 1. Prerequisites

1. **Docker Engine + Compose v2** (no sudo):
   ```bash
   docker compose version
   ```
   Expected: `Docker Compose version 5.7.1` (or newer v2).

2. **Linux host kernel SCTP** (the images include `lksctp-tools`):
   ```bash
   python3 -c "import socket; s=socket.socket(socket.AF_INET, socket.SOCK_STREAM, 132); print('ok')"
   ```
   Expected: `ok`. This also auto-loads the host `sctp` module on a normal Linux host; confirm with:
   ```bash
   lsmod | grep -i sctp
   ```
   Expected (first line): `sctp                  593920  52`. If the socket check fails, ask an administrator to load the host module (`modprobe sctp`).

3. **Free host ports `8088` and `2776`** (published on `127.0.0.1` only):
   ```bash
   ss -tlnp 2>/dev/null | grep -E ':(8088|2776|5432|15432|8013|8014)\b' || echo "all target ports free"
   ```
   Expected: `all target ports free`.

4. **Pre-built jSS7 simulator** (needed only when rebuilding images): `build/docker-build.sh` copies from `../../jSS7/coral-valley/jSS7/tools/simulator/bootstrap/target/simulator-ss7` (override with `JSS7_SIMULATOR_SRC`). The copied jars under `docker/ss7-simulator/simulator-ss7/` are gitignored. No host JDK is needed to run the stack (image is `eclipse-temurin:25-jre`); JDK 25 is needed only for Maven builds.

---

## 2. Build and export

### 2.1 Build images (repo checkout)

```bash
./build/docker-build.sh
```

It copies the jSS7 simulator into `docker/ss7-simulator/simulator-ss7/` (gitignored), sanitizes local build metadata from staged jars, packages the **enforced** app into a separate `OTA_DIST_DIR` (`docker/enforced-dist/`, **never** overwriting `dist/`), verifies `licence.enforcement=true`, and builds `micro-jainslee-smscgw:latest` + `jss7-simulator:latest`.

Real output (tail):
```text
== 2/4 package ENFORCED dist into docker/enforced-dist (trial-seconds=604800) ==
...
licence.enforcement=true
licence.trial-seconds=604800
== 3/4 docker build app image: micro-jainslee-smscgw:latest (docker/Dockerfile, OTA_DIST=docker/enforced-dist) ==
...
== 4/4 docker build SS7 simulator image: jss7-simulator:latest (docker/ss7-simulator/Dockerfile) ==
...
== done ==
IMAGE                          ID             DISK USAGE   CONTENT SIZE   EXTRA
micro-jainslee-smscgw:latest   0d03c5f54c9d        691MB          215MB
IMAGE                   ID             DISK USAGE   CONTENT SIZE   EXTRA
jss7-simulator:latest   4e08101f2f8c        564MB          155MB
```

Prove no host config/secrets entered the image:
```bash
docker run --rm --entrypoint ls micro-jainslee-smscgw:latest -la /opt/ota/configs /opt/ota/configs/ss7-persist /opt/ota/licence
docker run --rm --entrypoint sh micro-jainslee-smscgw:latest -c 'find /opt/ota -name "application.properties*" -o -name "*.xml"'
```
Expected: `/opt/ota/configs` contains only empty `ss7-persist/`; `/opt/ota/licence` is empty; `find` prints nothing.

### 2.2 Export the release zips + deploy bundle

```bash
cd <REPO_ROOT>
./build/docker-export.sh
```
Default version is `1.0.0` (override: `./build/docker-export.sh <version>` or `OTA_RELEASE_VERSION`). Real output:
```text
== 1/5 check images ==
  micro-jainslee-smscgw:latest contains the enforced trial jar (licence.enforcement=true)
  jss7-simulator:latest present
== 2/5 prepare docker/release ==
  docker/release is a symlink; writing through it (link preserved)
== 3/5 docker save + zip ==
  docker save micro-jainslee-smscgw:latest -> micro-jainslee-smscgw-1.0.0.tar
  docker save jss7-simulator:latest -> jss7-simulator-1.0.0.tar
  wrote docker/release/micro-jainslee-smscgw-1.0.0.zip
  wrote docker/release/jss7-simulator-1.0.0.zip
== 4/5 assemble deploy-bundle ==
  wrote deploy-bundle/docker-compose.yml (image: tags only, no build:)
== 5/5 verify ==
...
== done ==
```
`docker/release/` (gitignored, never committed) contains `micro-jainslee-smscgw-1.0.0.zip` (docker save tar + `SHA256SUMS`), `jss7-simulator-1.0.0.zip` (docker save tar + `SHA256SUMS`), root `SHA256SUMS`, and `deploy-bundle/` with an image-only `docker-compose.yml` (no `build:`), `config/` samples, `.env.example`, `licence/`, `INSTRUCTION.md` and `AI-INSTRUCTION.md`. Public images (`postgres:16-alpine`, nginx if used) are **not** exported; Docker pulls them on first start, so **first start needs internet** unless cached. The release dir may be a symlink — the script cleans only its contents and preserves the link; it also works as a normal directory.

---

## 3. Start the stack from a clean state

```bash
cd docker
cp config/.env.example .env
docker compose down -v          # clean reset; DESTROYS volumes (new installation/trial)
docker compose up -d
sleep 30
docker compose ps
```
Start order: `postgres` healthy → `smscgw` healthy → `ss7-simulator` healthy (`docker/entrypoint.sh` also seeds lab routes `lab-default` `HTTP→SS7` and `SMPP→SS7`). Real `docker compose ps`:
```text
NAME                    IMAGE                          COMMAND                  SERVICE         CREATED          STATUS                    PORTS
micro-jainslee-smscgw   micro-jainslee-smscgw:latest   "/opt/ota/docker-ent…"  smscgw          50 seconds ago   Up 37 seconds (healthy)   127.0.0.1:2776->2776/tcp, 127.0.0.1:8088->8088/tcp
smscgw-postgres         postgres:16-alpine             "docker-entrypoint.s…"  postgres        51 seconds ago   Up 48 seconds (healthy)   5432/tcp
smscgw-ss7-simulator    jss7-simulator:latest          "/usr/local/bin/ss7-…"  ss7-simulator  49 seconds ago   Up 20 seconds (healthy)
```

---

## 4. Verify

### 4.1 Boot log, trial and health
```bash
cd docker
docker compose logs --no-color smscgw 2>&1 | grep -E "\[licence\]|docker-entrypoint|bootstrap complete|OtaRateLimiter ready|\[smpp-registry\]|\[ss7-config\]" | head -40
```
Expected key lines (real output):
```text
micro-jainslee-smscgw  | 2026-12-29 14:54:56.276 INFO  [main] et.digicom.satpush.quarkus.licence.LicenceGuard - [licence] trial active (free first run, no licence needed): installationId=7ae4723b5e034d1b9be31a3c88b86a07 trialStartedAt=2026-12-29T14:54:56.262Z trialEndsAt=2027-01-05T14:54:56.262Z requestCode=OTA-7ae4723b5e034d1b9be31a3c88b86a07
micro-jainslee-smscgw  | 2026-12-29 14:54:56.276 INFO  [main] et.digicom.satpush.quarkus.licence.LicenceGuard - [licence] REQUEST CODE: OTA-7ae4723b5e034d1b9be31a3c88b86a07
micro-jainslee-smscgw  | 2026-12-29 14:55:07.221 INFO  [main] org.restcomm.protocols.ss7.config.Ss7StackBuilder - [ss7-config] SCTP from JSON backend=NETTY_KERNEL mode=null dataplane=null inprocess=null library=null
micro-jainslee-smscgw  | 2026-12-29 14:55:07.455 INFO  [main] org.restcomm.protocols.ss7.config.Ss7StackBuilder - [ss7-config] SCTP server L1-srv listening 0.0.0.0:8013
micro-jainslee-smscgw  | 2026-12-29 14:55:08.027 INFO  [main] et.digicom.satpush.quarkus.SatPushCampaignBootstrap - OTA SMSC-GW bootstrap complete: http:8088 smpp-clients=0 smpp-server=on boot-apply;drain;smpp-clients=0;esme-tenants-synced=0;ss7-drained=noop;ss7=wired;source=file;links=[L1=0.0.0.0:8013/server/sctp]
```
```bash
curl -sS -i --max-time 15 http://127.0.0.1:8088/health
```
Expected: `HTTP/1.1 200 OK`, `Content-Type: application/json`, body `{"status":"ok"}`.

### 4.2 Link status (`/admin/status`) — report only from `ss7.live` / `smpp.live`
```bash
curl -sS --max-time 15 -H 'X-OTA-Admin-Key: ota-admin-docker-lab-key' \
  http://127.0.0.1:8088/admin/status | python3 -c 'import json,sys; d=json.load(sys.stdin); print("ss7.live =", d["ss7"]["live"]); print("ss7.detail =", d["ss7"]["detail"]); print("ss7.associations =", d["ss7"]["associations"]); print("ss7.applicationServers =", d["ss7"]["applicationServers"]); print("smpp.live =", d["smpp"]["live"]); print("smpp.detail =", d["smpp"]["detail"]); print("smpp.server =", d["smpp"]["server"])'
```
Expected at rest (real output):
```text
ss7.live = True
ss7.detail = ss7=wired;source=file;links=[L1=0.0.0.0:8013/server/sctp];route=up
ss7.associations = [{'name': 'L1', 'type': 'SERVER', 'channel': 'SCTP', 'local': '0.0.0.0:8013', 'peer': 'ss7-simulator:8014', 'started': True, 'connected': True, 'up': True, 'state': 'UP'}]
ss7.applicationServers = [{'name': 'AS1', 'state': 'ACTIVE'}]
smpp.live = False
smpp.detail = smpp=listening;peer=none
smpp.server = {'enabled': True, 'port': 2776, 'systemId': 'esme-docker', 'networkId': 0, 'active': True, 'peerBound': False, 'state': 'LISTEN', 'sessions': [], 'sessionCount': 0}
```
`smpp.live=false` is honest until an ESME binds; `ss7.live=true` means SCTP association UP **and** M3UA AS `AS1` ACTIVE.

### 4.3 SS7 / SCTP + simulator
```bash
docker exec micro-jainslee-smscgw cat /proc/net/sctp/assocs
cd docker
docker compose logs --no-color ss7-simulator 2>&1 | grep -E "connected|Sctp connection is up|M3ua connection is active|Failed to load|ERROR|Exception" | tail -20
```
Expected: app association `LPORT 8013 RPORT 8014`; simulator `LPORT 8014 RPORT 8013`; simulator log:
```text
smscgw-ss7-simulator  | 14:55:16,787 INFO  [NettySctpClientHandler] Association=Ass_main connected to host=<smscgw-ip> port=8013
smscgw-ss7-simulator  | 14:55:16,897 INFO  [TesterHostImpl] Sctp connection is up
smscgw-ss7-simulator  | 14:55:16,898 INFO  [TesterHostImpl] M3ua connection is active
```
First-boot `WARN ... Failed to load the SCTP configuration file` is expected (it creates the XML immediately). While live, `POST /admin/apply/ss7` is refused with **422** (`SS7 plane is LIVE (M3UA route ready) — hot apply refused...`); never force it.

### 4.4 `/sendsms` really goes over SS7 (not stub)
```bash
curl -sS -i --max-time 20 -X POST \
  -H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab' \
  'http://127.0.0.1:8088/sendsms?msisdn=100000000004&text=Hello%20SS7%20Docker'
```
Expected:
```text
HTTP/1.1 202 Accepted
Content-Type: application/json
content-length: 171

{"status":"accepted","tenantId":"lab-default","msisdn":"100000000004","parts":1,"dcs":0,"channel":"ss7","stubbed":false,"messageId":"2db81286-e054-453a-8045-fcad424452ca"}
```
App log (wait ~2 s):
```bash
cd docker
docker compose logs --no-color --since 15s smscgw 2>&1 | grep -E "sendsms\] ss7|SRI-SM sent|MT-ForwardSM sent|MT ok segment|CDR -" | tail -10
```
Expected key lines:
```text
micro-jainslee-smscgw  | ... PlainSmsService - [/sendsms] ss7 campaign=2db81286-e054-453a-8045-fcad424452ca tenant=lab-default ingress=HTTP msisdn=100000000004 parts=1 dcs=0x0 upperGt=100000000000 scGt=100000000001 networkId=0
micro-jainslee-smscgw  | ... MapSmsOutbound - [ra-jss7] SRI-SM sent corr=ota-ec18d52a-8857-4e32-b97e-85b2bf5bd21b localDialog=1 msisdn=100000000004
micro-jainslee-smscgw  | ... MapSmsOutbound - [ra-jss7] MT-ForwardSM sent corr=ota-ec18d52a-8857-4e32-b97e-85b2bf5bd21b-mt localDialog=2 imsi=555667 lmsiLen=0
micro-jainslee-smscgw  | ... CDR - 2026-12-29 14:58:24.798,lab-default,5,0,100000000004,1,1,success,HTTP,message,lab-default,...
```
Simulator side:
```bash
docker compose logs --no-color --since 15s ss7-simulator 2>&1 | grep -E "Rcvd: sriReq|Sent: sriResp|Rcvd: mtReq|Sent: mtResp|msisdn=" | tail -12
```
Expected:
```text
smscgw-ss7-simulator  | 14:58:25,065 INFO  [TesterHostImpl] Rcvd: sriReq
smscgw-ss7-simulator  | msisdn=100000000004
smscgw-ss7-simulator  | 14:58:25,065 INFO  [TesterHostImpl] Sent: sriResp
smscgw-ss7-simulator  | msisdn=100000000004 imsi=555667 vlr=100000000000
smscgw-ss7-simulator  | 14:58:25,102 INFO  [TesterHostImpl] Rcvd: mtReq
smscgw-ss7-simulator  | 14:58:25,102 INFO  [TesterHostImpl] Sent: mtResp
```
CDR lookup:
```bash
docker exec smscgw-postgres psql -U ota -d ota -c "select dest_addr, status, tenant_id, correlation_id, message_snippet from ota_cdr where dest_addr='100000000004';"
```
Expected:
```text
  dest_addr   | status  |  tenant_id  |            correlation_id            | message_snippet  
--------------+---------+-------------+--------------------------------------+------------------
 100000000004 | success | lab-default | 2db81286-e054-453a-8045-fcad424452ca | Hello SS7 Docker
(1 row)
```

### 4.5 One OTA push (`/sendota`)
```bash
curl -sS -i --max-time 20 -X POST \
  -H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab' \
  'http://127.0.0.1:8088/sendota?msisdn=100000000005&mode=content&code=1'
```
Expected: `HTTP/1.1 202 Accepted` with `"status":"accepted","mode":"content","campaignId":"..."`. On simulator (`docker compose logs --no-color --since 15s ss7-simulator`) expect `Rcvd: mtReq`, `OTA secured packet written ... .otapkt`, `OTA secured packet captured`, `Sent: mtResp` (the `NOT unwound ... truncated APDU header` warning is expected for a 1-byte content selector). DB check:
```bash
docker exec smscgw-postgres psql -U ota -d ota -c "select id, status, mode, tenant_id, msisdn, delivered_count, failed_count from ota_campaign where msisdn='100000000005';"
```
Expected: `352a5857-0e11-45ad-8916-f5057e5af53f | SUCCESS | content | lab-default | 100000000005 | 1 | 0` (id varies).

### 4.6 SMPP bind
```bash
python3 docker/scripts/smpp-bind-test.py --host 127.0.0.1 --port 2776 \
  --system-id esme-docker --password esme-docker-pass
```
Expected:
```text
bind_transceiver response: command_status=0 (ESME_ROK (0)) seq=1
unbind response: command_status=0 (ESME_ROK (0))
SMPP bind OK
```
The smoke script unbinds immediately, so `smpp.live` returns to `false`; a long-lived bound ESME makes it `true`.

---

## 5. What config the stack uses

| File (`docker/config/`) | Container path / use | Notes |
|--------------------------|------------------------|-------|
| `application.properties` | `/opt/ota/configs/application.properties` (ro) | PostgreSQL `postgres:5432/ota`, HTTP `:8088`, admin key, tenant `lab-default` / key `ota-lab`, SS7 config pointer, SMPP `:2776`, stub success off |
| `ss7.json` | `/opt/ota/configs/ss7.json` via `ota.map.config-file` | SCTP only: server `0.0.0.0:8013`, peer `ss7-simulator:8014`, `"backend":"NETTY_KERNEL"` |
| `ss7-simulator/main_simulator2.xml` | seeded to `/opt/simulator/data/main_simulator2.xml` | Simulator SCTP client `:8014` → `smscgw:8013`; fake GTs `100000000000`/`100000000001` |
| `smpp.json` | `/opt/ota/configs/smpp.json` (ro) | Optional admin JSON sample (server allowlist + disabled client) |
| `.env.example` | copy to `docker/.env` | Lab defaults; no real secrets |

All values are placeholders. Host `dist/configs/application.properties` and `dist/configs/ss7-persist/` are **not** used by this stack and are excluded from the image by `.dockerignore`.

---

## 6. Restart, stop and reset

```bash
cd docker
docker compose restart smscgw    # wait ~25-30s for simulator SCTP reconnect; ss7.live becomes true again
docker compose down               # stop, keep volumes
docker compose down -v            # reset everything incl. PostgreSQL and trial marker (destructive)
```
Restarting does **not** renew the trial (same installationId / trialEndsAt).

---

## 7. Troubleshooting

| Symptom | Cause / fix |
|---------|--------------|
| `LICENCE TRIAL EXPIRED` / `Exited (3)` | 7-day trial or licence ended. Get a new signed licence (§8), place at `docker/licence/licence.json`, run `docker compose up -d` manually. |
| `LICENCE REFUSED: trial expired ...` / `Exited (1)` | Trial already used and no valid licence. Use the printed REQUEST CODE; deleting only one volume does not renew the trial. |
| `Failed to load config value of type class java.lang.String for: ota.backup.kek` | Mounted `application.properties` lacks `ota.backup.kek`; use the sample (`OTA_BACKUP_KEK`). |
| `/sendsms` `403 {"error":"unknown or disabled tenant"}` | Wrong tenant / key mismatch on existing PG volume; reset with `docker compose down -v && docker compose up -d` (sample expects `OTA_TENANT_KEY=ota-lab`). |
| `/sendsms` `403 {"error":"tenant key mismatch"}` | Send `-H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab'`. |
| `/sendsms` `401` | Both `X-OTA-Tenant` and `X-OTA-Tenant-Key` headers are required. |
| `ss7.live=False`, detail `ss7=listening;peer=down;as=DOWN;m3ua-not-ready` | Wait 20–30s after start/restart; check `docker compose ps` simulator healthy and `docker compose logs ss7-simulator`. |
| Simulator logs `Failed to load the SCTP configuration file` on first boot | Normal on empty simulator data volume; it writes the XML then proceeds. |
| Simulator logs `libsctp.so.1: cannot open shared object file` | Rebuild simulator image (`./build/docker-build.sh`); image includes `lksctp-tools`. |
| App exited but PostgreSQL/simulator are still up | Expected after licence/trial shutdown: no HTTP/SMPP/SS7 gateway. Fix licence then `docker compose up -d`. |
| `ports are already allocated` | Change `OTA_HTTP_PORT` / `OTA_SMPP_PORT` in `docker/.env` (still bound to `127.0.0.1`) or free the port. |
| PostgreSQL auth error after editing `.env` | Existing `ota_pgdata` volume keeps old password: `docker compose down -v && docker compose up -d`. |

Diagnostics:
```bash
cd docker
docker compose ps
docker compose logs --no-color smscgw | tail -100
docker compose logs --no-color ss7-simulator | tail -100
docker exec micro-jainslee-smscgw cat /proc/net/sctp/assocs
docker exec smscgw-ss7-simulator cat /proc/net/sctp/assocs
```

---

## 8. After 7 days: licence

1. **Get the REQUEST CODE**:
   ```bash
   cd docker
   docker compose logs --no-color smscgw 2>&1 | grep -E "REQUEST CODE|trial active|LICENCE" | tail -10
   ```
2. **Owner generates the key once** (outside the repo, mode `0600`, never printed/committed/in an image):
   ```bash
   java tools/licence/LicenceIssuer.java generate-key
   ```
   Real output:
   ```text
   Wrote private key (PKCS#8, mode 0600): ~/.config/micro-jainslee-smscgw/licence-ed25519.key
   Public key (SPKI base64, embed in app): MCowBQYDK2VwAyEA4z1/0iSp7903vLAMXVjaEz1tmUBrzAlY1hp32zEr8nc=
   ```
   The matching public key is embedded in `LicenceKeys.PUBLIC_KEY_SPKI_BASE64`; a new key pair requires replacing that constant and rebuilding the Docker image.
3. **Owner issues a licence** (higher `--sequence`, validity ≤ 7 days via `--minutes` or `--days`):
   ```bash
   java tools/licence/LicenceIssuer.java issue \
     --request-code OTA-efd1b556d5da47548fd858e6d6b96533 \
     --licensee "Docker Lab" \
     --sequence 1 \
     --minutes 1 \
     --out docker/licence/licence.json
   ```
   Real output:
   ```text
   Wrote licence: <REPO_ROOT>/docker/licence/licence.json
     installationId: efd1b556d5da47548fd858e6d6b96533
     licensee:       Docker Lab
     licenceId:      LIC-07B078FE
     sequence:       1
     issuedAt:       2026-12-29T14:45:33Z
     expiresAt:      2026-12-29T14:46:33Z
   ```
   Use your own request code; for a normal 7-day licence use `--days 7`.
4. **Start manually** after placing the file at `docker/licence/licence.json`:
   ```bash
   cd docker
   docker compose up -d
   ```
   The app logs `[licence] licence OK: licensee=... licenceId=... sequence=... expiresAt=...` and starts. Older sequences or expired licences are refused (`replayed older sequence`, `LICENCE EXPIRED`).

**How expiry was verified (test-only build):** `OTA_LICENCE_TRIAL_SECONDS=30 OTA_ENFORCED_DIST_REL=docker/enforced-dist-trial ./build/docker-build.sh micro-jainslee-smscgw:trial-test` (build-time only; no runtime switch). Observed: trial `trialEndsAt=...14:43:11Z` → `LICENCE TRIAL EXPIRED ... Shutting down cleanly with exit code 3` → container `Exited (3)`; manual restart → `LICENCE REFUSED: trial expired ...` → `Exited (1)`; deleting only `ota_data` → `app data volume copy of licence state was missing/corrupt; restored from the database (trial start preserved)` and refused with same request code; deleting only `ota_pgdata` → `database copy of licence state was missing/corrupt; restored from the app data volume (trial start preserved)` and refused with same request code; 1-minute licence `--sequence 1` → `licence OK ...` → expiry `LICENCE EXPIRED ...` `Exited (3)`; `--sequence 2` → `licence OK ... sequence=2`, `/health` 200.
