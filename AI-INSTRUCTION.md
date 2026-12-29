# AI-INSTRUCTION — operating micro-jainslee-smscgw in Docker

Operating guide for **AI agents** (shipped next to `docker-compose.yml`; not gitignored).
All commands below were executed; blocks starting with `cd docker` use `<REPO_ROOT>/docker`, others use `<REPO_ROOT>` unless stated. Replace `<REPO_ROOT>` with your checkout path.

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

First start gets ONE free 7-day trial, then a signed licence is required — see [5. Licence](#5-licence). Details: [1. Lifecycle](#1-lifecycle) · [2. Tuning](#2-tuning) · [3. Configuration](#3-configuration) · [4. Test lab](#4-test-lab) · [7. Release export](#7-release-export-and-clean-load).

---

## 0. Rules for AI agents

1. **Report link status only from `/admin/status` `ss7.live` / `smpp.live`** — never from container status, SCTP `LISTEN`, simulator process, or logs. `ss7.live=false` + `ss7=listening;peer=down;as=DOWN;m3ua-not-ready` = peer association down; `smpp.live=false` + `smpp=listening;peer=none` = no ESME bound.
2. **Never claim success without the exact command output.**
3. **Never run `docker compose down -v` or delete volumes without asking your human first** — it destroys PostgreSQL data, app logs/data, SS7 persist XML, simulator data, and the trial marker (a fresh volume = new installation + new trial).
4. **Never touch real host config/secrets:** `dist/configs/application.properties`, `dist/configs/ss7-persist/`, `build/application.production`, `~/.config/micro-jainslee-smscgw/licence-ed25519.key`. Never read/copy/print the private key; never put it in the repo or an image.
5. **Never try to bypass, reset, forge, re-sign, or tamper with the licence/trial state.** If expired, report the REQUEST CODE to your human and tell them to ask the owner.
6. **Never hot-apply SS7 while the link is live:** `POST /admin/apply/ss7` returns `422`; do not use `?force=1`. Use a planned restart.
7. **Do not touch unrelated containers/volumes** (e.g. `buildx_buildkit_k3sexp0`).

---

## 1. Lifecycle

### Build images (repo)
```bash
./build/docker-build.sh
```
Pass: exit 0 and both images listed: `micro-jainslee-smscgw:latest`, `jss7-simulator:latest`.
It copies the pre-built jSS7 simulator from `../../jSS7/coral-valley/jSS7/tools/simulator/bootstrap/target/simulator-ss7` into gitignored `docker/ss7-simulator/simulator-ss7/`, sanitizes local build metadata from staged jars, packages the enforced dist into `docker/enforced-dist/` (never `dist/`), and verifies `licence.enforcement=true`.

### Up / status
```bash
cd docker
cp config/.env.example .env
docker compose up -d
sleep 30
docker compose ps
```
Pass: all three rows `(healthy)`; ports only `127.0.0.1:2776`, `127.0.0.1:8088`, `postgres` internal. Real output:
```text
NAME                    IMAGE                          COMMAND                  SERVICE         CREATED          STATUS                    PORTS
micro-jainslee-smscgw   micro-jainslee-smscgw:latest   "/opt/ota/docker-ent…"  smscgw          50 seconds ago   Up 37 seconds (healthy)   127.0.0.1:2776->2776/tcp, 127.0.0.1:8088->8088/tcp
smscgw-postgres         postgres:16-alpine             "docker-entrypoint.s…"  postgres        51 seconds ago   Up 48 seconds (healthy)   5432/tcp
smscgw-ss7-simulator    jss7-simulator:latest          "/usr/local/bin/ss7-…"  ss7-simulator  49 seconds ago   Up 20 seconds (healthy)
```

### Logs
```bash
cd docker
docker compose logs --no-color smscgw | tail -100
docker compose logs --no-color ss7-simulator | tail -100
```
Pass: app log has `OTA SMSC-GW bootstrap complete`; simulator log has `started=true`, `Sctp connection is up`, `M3ua connection is active`.

### Restart app (wait ~25–30 s for simulator reconnect)
```bash
cd docker
docker compose restart smscgw
sleep 25
curl -sS --max-time 15 -H 'X-OTA-Admin-Key: ota-admin-docker-lab-key' http://127.0.0.1:8088/admin/status | python3 -c 'import json,sys; d=json.load(sys.stdin); print("ss7.live =", d["ss7"]["live"], "|", d["ss7"]["detail"]); print("smpp.live =", d["smpp"]["live"], "|", d["smpp"]["detail"])'
```
Expected after reconnect: `ss7.live = True | ss7=wired;source=file;links=[L1=0.0.0.0:8013/server/sctp];route=up` and `smpp.live = False | smpp=listening;peer=none`. Restart keeps the same trial start/request code.

### Stop / reset
```bash
cd docker
docker compose down               # stop, keep volumes
docker compose down -v            # RESET — ask human first; destroys DB/data/trial marker
```

---

## 2. Tuning

Values come from `docker/config/application.properties` / `docker/.env`; changes need app recreate/restart. Code defaults shown for comparison.

### 2.1 Heap / host profile / ZGC (`docker/.env` → compose env → `dist/run.sh`)
| Knob | Delivered | Code default / range for 4 CPU, 15 GiB |
|------|-----------|----------------------------------------|
| `OTA_XMS` | `512m` | `256m`–`512m` |
| `OTA_XMX` | `1g` (proved with `OTA_XMX=768m docker compose up -d --force-recreate smscgw` → log `-Xmx768m`, then restored `-Xmx1g`) | `512m`–`1g`, keep ≤ `2g` |
| `OTA_HOST_PROFILE` | `lab` | `lab` on small host; run.sh default `auto` |
| `OTA_ZGC` | `1` | `1` or `0` |

Verify (`cd docker`):
```bash
docker compose logs --no-color smscgw 2>&1 | grep -E 'host    cpus=|profile lab|jvm     -Xms' | head -5
```
Real output:
```text
micro-jainslee-smscgw  |   host    cpus=4  ram=15855MiB
micro-jainslee-smscgw  |   profile lab  (OTA_HOST_PROFILE=auto|lab|shared|dedicated)
micro-jainslee-smscgw  |   jvm     -Xms512m -Xmx1g -XX:+UseZGC -XX:+AlwaysPreTouch -XX:+ExitOnOutOfMemoryError -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/opt/ota/logs/heap.hprof -Xlog:gc*:file=/opt/ota/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=64M -Djdk.virtualThreadScheduler.parallelism=4 -Djdk.virtualThreadScheduler.maxPoolSize=256 -Dio.netty.eventLoopThreads=2 -Dio.netty.allocator.type=pooled -Djava.net.preferIPv4Stack=true --add-modules jdk.sctp
```

### 2.2 Rate limits (`docker/config/application.properties`)
| Property | Delivered | Code default | Safe small-host |
|----------|-----------|---------------|------------------|
| `ota.rate.ota-per-sec` | `1000` | `0` (disabled) | `10`–`1000` |
| `ota.rate.sms-per-sec` | `100000` | `0` (disabled) | `10`–`100000` |
| `ota.rate.burst-multiplier` | `10` | `10` | `1`–`10` |

Verify (`cd docker`):
```bash
docker compose logs --no-color smscgw 2>&1 | grep 'OtaRateLimiter ready' | tail -1
```
Real output: `micro-jainslee-smscgw  | 2026-12-29 14:54:56.571 INFO  [main] et.digicom.satpush.quarkus.service.OtaRateLimiter - OtaRateLimiter ready ota/s=1000.0 sms/s=100000.0 burstMult=10`

### 2.3 Scheduler / delivery knobs (`docker/config/application.properties`)
| Property | Delivered | Code default / class | Safe small-host |
|----------|-----------|------------------------|------------------|
| `ota.scheduler.every` | `1s` | `5s` (`OtaRetryScheduler @Scheduled`) | `1s`–`5s` |
| `ota.scheduler.claim-limit` | `200` | `16` | `10`–`200` |
| `ota.scheduler.max-campaigns-per-tick` | `200` | `16` | `1`–`200` |
| `ota.scheduler.max-inflight` | `64` | `4` | `4`–`64` |
| `ota.scheduler.claim-per-tenant-limit` | `16` | `4` | `1`–`16` |
| `ota.scheduler.max-attempts` | `8` | `8` | `1`–`8` |
| `ota.scheduler.backoff-seconds` | `30,120,300` | `30,120,300` | keep ≥ 30 s |
| `ota.map.sending-stuck-seconds` | `60` | `60` | `60`–`300` |
| `ota.sms-queue.every` | `1s` | `2s` (`OtaSmsQueueService @Scheduled`) | `1s`–`5s` |
| `ota.sms-queue.claim-limit` | `20000` | `256` | `100`–`20000` |
| `ota.sms-queue.lease-seconds` | `600` | `60` | `60`–`600` |
| `ota.validity.min/default/max-minutes` | `15/20/30` | same | keep `15/20/30` |
| `ota.delivery.stub-success` | `false` | `true` | keep `false` in lab so SMS/OTA use SS7 |
| `sms.delivery.stub-success` | `false` | `true` | keep `false` in lab so `/sendsms` uses SS7 |
| `ota.cdr.db.batch-size` | `500` | `2000` (`CdrDbFlusher`) | `100`–`500` |
| `ota.cdr.db.queue-cap` | `10000` | `100000` | `1000`–`10000` |
| `ota.cdr.db.flush-every` | `200ms` | `100ms` | `100ms`–`1000ms` |

Verify mounted values (`cd docker`):
```bash
docker exec micro-jainslee-smscgw grep -nE '^(ota\.scheduler\.(every|claim-limit|max-campaigns-per-tick|max-inflight|claim-per-tenant-limit)|ota\.sms-queue\.(every|claim-limit|lease-seconds)|ota\.validity)' /opt/ota/configs/application.properties
```
Real output:
```text
106:ota.validity.default-minutes=20
107:ota.validity.min-minutes=15
108:ota.validity.max-minutes=30
109:ota.scheduler.every=1s
112:ota.scheduler.claim-limit=200
113:ota.scheduler.max-campaigns-per-tick=200
114:ota.scheduler.max-inflight=64
115:ota.scheduler.claim-per-tenant-limit=16
119:ota.sms-queue.every=1s
120:ota.sms-queue.claim-limit=20000
121:ota.sms-queue.lease-seconds=600
```
Runtime proof: `/sendsms` is claimed within ~1–2 s, sends SRI-SM + MT-ForwardSM, and writes a `success` CDR (see §4.3); response has `"channel":"ss7","stubbed":false`.

### 2.4 Database pool (`docker/config/application.properties`)
| Property | Delivered | Quarkus default | Safe small-host |
|----------|-----------|------------------|------------------|
| `quarkus.datasource.jdbc.min-size` | `2` | `0` | `1`–`2` |
| `quarkus.datasource.jdbc.max-size` | `10` | `20` | `2`–`10` |

Verify (`cd docker`):
```bash
docker exec micro-jainslee-smscgw grep -n 'quarkus.datasource.jdbc' /opt/ota/configs/application.properties
docker exec smscgw-postgres psql -U ota -d ota -tAc "select count(*) from pg_stat_activity where datname='ota';"
```
Real output: lines `51:quarkus.datasource.jdbc.min-size=2`, `52:quarkus.datasource.jdbc.max-size=10`; idle connection count observed `8` (≤ 10).

---

## 3. Configuration

| File (`docker/config/`) | Container path / use | Restart needed? |
|--------------------------|----------------------|------------------|
| `application.properties` | `/opt/ota/configs/application.properties` | Yes — `docker compose restart smscgw` / recreate |
| `ss7.json` | `/opt/ota/configs/ss7.json` via `ota.map.config-file=configs/ss7.json` | Yes; never hot-apply while live |
| `smpp.json` | `/opt/ota/configs/smpp.json` | Optional admin JSON: `POST /admin/smpp` + `POST /admin/apply/smpp` (no app restart) |
| `.env.example` → `docker/.env` | compose interpolation | Recreate app; DB/tenant changes need `down -v` |
| `../../licence/licence.json` | `/opt/ota/licence/licence.json` | Read at app startup; start manually |

### 3.1 SS7 — SCTP only, never TCP
`docker/config/ss7.json` (verified via `docker exec micro-jainslee-smscgw grep -nE 'backend|channel|local|peer' /opt/ota/configs/ss7.json`):
```text
5:    "backend": "NETTY_KERNEL",
11:        "local": "0.0.0.0:8013",
12:        "peer": "ss7-simulator:8014",
13:        "channel": "sctp",
34:    "localPoints": [
43:      { "from": "local", "match": { "pc": 2, "gt": "*" }, "to": { "pc": 2 }, "mask": "K" },
54:    { "name": "peer-hlr", "ssn": 6, "protocol": "map" }
```
- App = SCTP server `0.0.0.0:8013` (`NETTY_KERNEL`); simulator = SCTP client `:8014` → `smscgw:8013`. Never TCP.
- Lab GTs (in `application.properties`): `ota.map.hlr-gt=100000000000`, `ota.map.sc-gt=100000000001`, SSNs 6/8, matching the simulator XML.
- **Never hot-apply SS7 while live:** `POST /admin/apply/ss7` → `HTTP/1.1 422 Unprocessable Entity` with `SS7 plane is LIVE (M3UA route ready) — hot apply refused...`. Change config and restart in a planned window.

### 3.2 HTTP / admin / tenant API key
Verified config lines:
```text
69:ota.admin.api-key=${OTA_ADMIN_API_KEY:ota-admin-docker-lab-key}
70:ota.admin.require-strong-key=false
86:ota.http.allow-default-lab-key=false
87:ota.http.default-lab-key=${OTA_TENANT_KEY:ota-lab}
88:ota.http.require-tenant-header=true
90:ota.tenant.seed-lab-default=true
```
Admin header: `X-OTA-Admin-Key: ota-admin-docker-lab-key`. Sample tenant headers: `X-OTA-Tenant: lab-default` + `X-OTA-Tenant-Key: ota-lab` (must match the V1 seed `ota-lab`, otherwise `lab-default` stays disabled). Both headers required. Changing `OTA_TENANT_KEY` or DB credentials after volume creation needs `docker compose down -v` (destructive).

### 3.3 SMPP server / client
Verified config lines:
```text
177:smpp.server.enabled=true
178:smpp.server.port=${OTA_SMPP_PORT:2776}
179:smpp.server.system-id=${OTA_SMPP_SERVER_SYSTEM_ID:esme-docker}
180:smpp.server.password=${OTA_SMPP_SERVER_PASSWORD:esme-docker-pass}
181:smpp.server.require-password=true
183:smpp.client.enabled=false
184:smpp.host=smpp-client.invalid
185:smpp.port=2775
186:smpp.system-id=ota-smsc-client
187:smpp.password=change-me-client-password
188:smpp.source-addr=DIGICOM
189:smpp.client.request-delivery-receipt=true
```
- ESME server `:2776`, sample bind `esme-docker` / `esme-docker-pass`. Outbound client disabled (host is reserved `smpp-client.invalid`).
- Optional `smpp.json` can be applied live (verified):
  ```bash
  curl -sS -i --max-time 15 -X POST -H 'X-OTA-Admin-Key: ota-admin-docker-lab-key' -H 'Content-Type: application/json' --data-binary @docker/config/smpp.json http://127.0.0.1:8088/admin/smpp
  curl -sS -i --max-time 15 -X POST -H 'X-OTA-Admin-Key: ota-admin-docker-lab-key' http://127.0.0.1:8088/admin/apply/smpp
  ```
  Real responses: `{"ok":true,"status":"saved","apply":"pending","errors":[]}` then `{"ok":true,"status":"ok","apply":"smpp","message":"drain;smpp-clients=0;esme-tenants-synced=1","errors":[]}`; log shows `[smpp-registry] server :2776 systemId=esme-docker networkId=0 allowlist=1`. Validation: `POST /admin/validate/smpp` with the file → `{"ok":true,"status":"valid","errors":[]}`.
- Flat `smpp.server.*`/`smpp.client.*` changes need app restart; admin JSON apply does not.

---

## 4. Test lab

The stack starts `postgres`, `smscgw`, and `ss7-simulator`; `docker/entrypoint.sh` seeds routes `lab-default` `HTTP→SS7` and `SMPP→SS7` (`upperGt=100000000000`, `scGt=100000000001`, `hlrSsn=6`). Verified route rows:
```bash
docker exec smscgw-postgres psql -U ota -d ota -c "select tenant_id, ingress_channel, egress_channel, upper_gt, sc_gt, hlr_ssn, enabled from ota_tenant_route order by ingress_channel;"
```
```text
 lab-default | HTTP            | SS7            | 100000000000 | 100000000001 |       6 | t
 lab-default | SMPP            | SS7            | 100000000000 | 100000000001 |       6 | t
```

### 4.1 Health and link status
```bash
curl -sS -i --max-time 15 http://127.0.0.1:8088/health
```
Expected: `HTTP/1.1 200 OK` + `{"status":"ok"}`.
```bash
curl -sS --max-time 15 -H 'X-OTA-Admin-Key: ota-admin-docker-lab-key' \
  http://127.0.0.1:8088/admin/status | python3 -c 'import json,sys; d=json.load(sys.stdin); print("ss7.live =", d["ss7"]["live"]); print("ss7.detail =", d["ss7"]["detail"]); print("ss7.associations =", d["ss7"]["associations"]); print("ss7.applicationServers =", d["ss7"]["applicationServers"]); print("smpp.live =", d["smpp"]["live"]); print("smpp.detail =", d["smpp"]["detail"]); print("smpp.server =", d["smpp"]["server"])'
```
Real output at rest:
```text
ss7.live = True
ss7.detail = ss7=wired;source=file;links=[L1=0.0.0.0:8013/server/sctp];route=up
ss7.associations = [{'name': 'L1', 'type': 'SERVER', 'channel': 'SCTP', 'local': '0.0.0.0:8013', 'peer': 'ss7-simulator:8014', 'started': True, 'connected': True, 'up': True, 'state': 'UP'}]
ss7.applicationServers = [{'name': 'AS1', 'state': 'ACTIVE'}]
smpp.live = False
smpp.detail = smpp=listening;peer=none
smpp.server = {'enabled': True, 'port': 2776, 'systemId': 'esme-docker', 'networkId': 0, 'active': True, 'peerBound': False, 'state': 'LISTEN', 'sessions': [], 'sessionCount': 0}
```
Pass: `ss7.live=True`, association `UP`, `AS1 ACTIVE`. `smpp.live=false` is honest with no bound ESME.

### 4.2 SCTP association / M3UA AS state
```bash
docker exec micro-jainslee-smscgw cat /proc/net/sctp/assocs
docker exec smscgw-ss7-simulator cat /proc/net/sctp/assocs
```
Real output (one association each; app `LPORT 8013 RPORT 8014`, simulator `LPORT 8014 RPORT 8013`):
```text
       0        0 2   1   3  0      24        0        0    2001 48263401 8013   8014  <smscgw-ip> <-> *<ss7-sim-ip> 	   30000    256    10   10    0    0        0        1        0   262144   262144
       0        0 2   1   3  0      23        0        0    2002 48263400 8014   8013  <ss7-sim-ip> <-> *<smscgw-ip> 	   30000    10   256   10    0    0        0        1        0   262144   262144
```
Simulator logs during a message confirm arrival and responses: `Rcvd: sriReq`, `Sent: sriResp`, `Rcvd: mtReq`, `Sent: mtResp`.

### 4.3 `/sendsms` really over SS7 (not stub)
```bash
curl -sS -i --max-time 20 -X POST -H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab' 'http://127.0.0.1:8088/sendsms?msisdn=100000000004&text=Hello%20SS7%20Docker'
```
Real response: `HTTP/1.1 202 Accepted` + `{"status":"accepted","tenantId":"lab-default","msisdn":"100000000004","parts":1,"dcs":0,"channel":"ss7","stubbed":false,"messageId":"2db81286-e054-453a-8045-fcad424452ca"}`.
```bash
cd docker
docker compose logs --no-color --since 15s smscgw 2>&1 | grep -E "sendsms\] ss7|SRI-SM sent|MT-ForwardSM sent|MT ok segment|CDR -" | tail -10
docker compose logs --no-color --since 15s ss7-simulator 2>&1 | grep -E "Rcvd: sriReq|Sent: sriResp|Rcvd: mtReq|Sent: mtResp|msisdn=" | tail -12
```
Real app output includes: `[/sendsms] ss7 campaign=2db81286-e054-453a-8045-fcad424452ca ... upperGt=100000000000 scGt=100000000001 networkId=0`, `[ra-jss7] SRI-SM sent corr=ota-ec18d52a-8857-4e32-b97e-85b2bf5bd21b ... msisdn=100000000004`, `[ra-jss7] MT-ForwardSM sent ... imsi=555667`, `CDR - ...lab-default,5,0,100000000004,1,1,success,HTTP,message,...`. Real simulator output:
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
Real output: `100000000004 | success | lab-default | 2db81286-e054-453a-8045-fcad424452ca | Hello SS7 Docker`. Pass: 202 `channel=ss7`/`stubbed=false`, simulator `Rcvd: mtReq`/`Sent: mtResp`, CDR `success`.

### 4.4 One OTA push + simulator confirmation
```bash
curl -sS -i --max-time 20 -X POST -H 'X-OTA-Tenant: lab-default' -H 'X-OTA-Tenant-Key: ota-lab' 'http://127.0.0.1:8088/sendota?msisdn=100000000005&mode=content&code=1'
```
Real response: `HTTP/1.1 202 Accepted` + `{"status":"accepted","mode":"content","tenantId":"lab-default","campaignId":"352a5857-0e11-45ad-8916-f5057e5af53f","segments":1,"iccid":"msisdn:100000000005","validityUntil":"2026-12-29T15:18:36.190220496Z"}`.
```bash
cd docker
docker compose logs --no-color --since 15s ss7-simulator 2>&1 | grep -E "Rcvd: sriReq|Sent: sriResp|Rcvd: mtReq|Sent: mtResp|OTA secured packet|msisdn=" | tail -12
```
Real simulator output includes `OTA secured packet written path=/opt/simulator/data/received-caps/100000000005_20261229-145837-038_ref0_n1.otapkt size=26 bytes` and `OTA secured packet captured ...` plus `Sent: mtResp`. (`NOT unwound ... truncated APDU header` is expected for a 1-byte content selector, not a CAP.)
```bash
docker exec smscgw-postgres psql -U ota -d ota -c "select id, status, mode, tenant_id, msisdn, delivered_count, failed_count from ota_campaign where msisdn='100000000005';"
```
Real output: `352a5857-0e11-45ad-8916-f5057e5af53f | SUCCESS | content | lab-default | 100000000005 | 1 | 0`. CDR `ota_cdr` for `100000000005` is `success` with snippet `02700000181516091212`.

### 4.5 SMPP bind
```bash
python3 docker/scripts/smpp-bind-test.py --host 127.0.0.1 --port 2776 --system-id esme-docker --password esme-docker-pass
```
Real output:
```text
bind_transceiver response: command_status=0 (ESME_ROK (0)) seq=1
unbind response: command_status=0 (ESME_ROK (0))
SMPP bind OK
```
Pass: `command_status=0` and `SMPP bind OK`; after the script exits, `smpp.live` returns to `false` because it unbinds.

---

## 5. Licence

- The Docker image is built with `licence.enforcement=true` (filtered resource baked in `otasimpush-app.jar`; no runtime property/env can change it). Normal `./build/package-dist.sh` into `dist/` stays `false`.
- First start of an installation creates a random `installationId` and runs a **free 7-day trial**; logs `trial active ... trialEndsAt=... requestCode=OTA-<installationId>` and `REQUEST CODE: OTA-<installationId>`.
- State is stored in BOTH `/opt/ota/data/licence-state.json` (volume `ota_data`) and `ota_config_doc.id='licence-state'` (PostgreSQL); deleting only one preserves the earliest trial start and highest sequence. Deleting all volumes creates a new installation and trial.
- Every 5 s the app checks expiry/clock rollback. On expiry it logs `LICENCE TRIAL EXPIRED` / `LICENCE EXPIRED` and calls `Quarkus.asyncExit(3)` → container `Exited (3)`. Restart without a valid licence logs `LICENCE REFUSED ...` and exits `1`. Compose `restart: "no"` prevents a crash-loop.
- Read the request code:
  ```bash
  cd docker
  docker compose logs --no-color smscgw 2>&1 | grep -E "REQUEST CODE|trial active|LICENCE" | tail -10
  ```
  Real output from the verified 7-day run: `trial active (free first run, no licence needed): ... trialEndsAt=2027-01-05T14:54:56.262Z requestCode=OTA-7ae4723b5e034d1b9be31a3c88b86a07` and `REQUEST CODE: OTA-7ae4723b5e034d1b9be31a3c88b86a07`.
- Owner commands (private key outside repo at `~/.config/micro-jainslee-smscgw/licence-ed25519.key`, mode `0600`, never printed/committed/in an image; public key embedded in `LicenceKeys.PUBLIC_KEY_SPKI_BASE64`):
  ```bash
  java tools/licence/LicenceIssuer.java issue --request-code OTA-efd1b556d5da47548fd858e6d6b96533 --licensee "Docker Lab" --sequence 1 --minutes 1 --out docker/licence/licence.json
  ```
  Then start manually:
  ```bash
  cd docker
  docker compose up -d
  ```
- Verified test-only build behavior (build-time `OTA_LICENCE_TRIAL_SECONDS=30 OTA_ENFORCED_DIST_REL=docker/enforced-dist-trial ./build/docker-build.sh micro-jainslee-smscgw:trial-test`, no runtime override): trial `trialEndsAt=2026-12-29T14:43:11.280Z` → `LICENCE TRIAL EXPIRED ... Shutting down cleanly with exit code 3` → `exited exit=3`; manual restart → `LICENCE REFUSED: trial expired ...` → `exited exit=1`; deleting only `ota_data` → `app data volume copy of licence state was missing/corrupt; restored from the database (trial start preserved)` → refused, same request code; deleting only `ota_pgdata` → `database copy of licence state was missing/corrupt; restored from the app data volume (trial start preserved)` → refused, same request code; seq 1 1-minute licence → `licence OK ...` → `LICENCE EXPIRED ...` `exit=3`; seq 2 → `licence OK ... sequence=2`, `/health` 200.
- **Agents must not bypass/reset/forge the licence or delete state/volumes to renew the trial; stop and report the REQUEST CODE to your human.**

---

## 6. Troubleshooting

| Symptom | Cause / fix |
|---------|--------------|
| App `Exited (3)` | Trial or licence expired while running. Get new licence (§5), place `docker/licence/licence.json`, `docker compose up -d`. |
| App `Exited (1)` with `LICENCE REFUSED ... REQUEST CODE: OTA-...` | Trial already used or licence invalid. Report request code to human; do not reset volumes. |
| `Failed to load config value ... ota.backup.kek` | Missing `ota.backup.kek` in mounted config; use sample `application.properties`. |
| `ss7.live = False`, `ss7=listening;peer=down;as=DOWN;m3ua-not-ready` | Wait 20–30 s after start/restart; check simulator healthy and its logs; check host SCTP socket check. |
| Simulator `Failed to load the SCTP configuration file` on first boot | Expected on empty simulator data volume; file is created immediately. |
| Simulator `libsctp.so.1: cannot open shared object file` | Rebuild image with `./build/docker-build.sh` (image includes `lksctp-tools`). |
| `/sendsms` `403 {"error":"unknown or disabled tenant"}` | Sample expects `OTA_TENANT_KEY=ota-lab`; with existing PG volume reset with `docker compose down -v && docker compose up -d` (ask human). |
| `/sendsms` `403 {"error":"tenant key mismatch"}` | Use headers `X-OTA-Tenant: lab-default`, `X-OTA-Tenant-Key: ota-lab`. |
| `/sendsms` `401` | Missing one of the two tenant headers. |
| `ports are already allocated` | Change `OTA_HTTP_PORT` / `OTA_SMPP_PORT` in `docker/.env` (still bound to `127.0.0.1`) or free the port. |
| PostgreSQL auth error after editing `.env` | Existing `ota_pgdata` keeps old password; `docker compose down -v && docker compose up -d` (destructive). |

Useful diagnostics:
```bash
cd docker
docker compose ps
docker compose logs --no-color smscgw | tail -100
docker compose logs --no-color ss7-simulator | tail -100
docker exec micro-jainslee-smscgw cat /proc/net/sctp/assocs
docker exec smscgw-ss7-simulator cat /proc/net/sctp/assocs
docker run --rm -v micro-jainslee-smscgw_ota_logs:/logs --entrypoint bash micro-jainslee-smscgw:latest -c 'tail -100 /logs/otasimpush.log'
```

---

## 7. Release export and clean load

From the repo root:
```bash
./build/docker-build.sh
./build/docker-export.sh
```
`build/docker-export.sh` cleans only the **contents** of `docker/release/` (preserving an existing symlink, and also working when it is a normal directory) and writes:
- `micro-jainslee-smscgw-1.0.0.zip` — `micro-jainslee-smscgw-1.0.0.tar` (`docker save` of the enforced trial build) + `SHA256SUMS`
- `jss7-simulator-1.0.0.zip` — `jss7-simulator-1.0.0.tar` + `SHA256SUMS`
- `SHA256SUMS` (zips), `deploy-bundle/` (`docker-compose.yml` image-only with no `build:`, `config/` samples, `.env.example`, `licence/`, `INSTRUCTION.md`, `AI-INSTRUCTION.md`)

Public images (`postgres:16-alpine`, nginx if used) are **not** exported; Docker pulls them on first start, so **first start needs internet** unless cached. Default version `1.0.0` (arg or `OTA_RELEASE_VERSION`).

Real export output:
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

Clean-load on a receiver (copy only `docker/release/` contents into an empty scratch directory — no source tree):
```bash
cd <SCRATCH_DIR>
mkdir -p app sim                              # expect: exit 0
unzip -q micro-jainslee-smscgw-1.0.0.zip -d app
unzip -q jss7-simulator-1.0.0.zip -d sim
( cd app && sha256sum -c SHA256SUMS )
( cd sim && sha256sum -c SHA256SUMS )
docker load -i app/micro-jainslee-smscgw-1.0.0.tar
docker load -i sim/jss7-simulator-1.0.0.tar
cd deploy-bundle
cp .env.example .env                     # expect: exit 0
docker compose up -d
```
Real checksum/load output:
```text
micro-jainslee-smscgw-1.0.0.tar: OK
jss7-simulator-1.0.0.tar: OK
Loaded image: micro-jainslee-smscgw:latest
Loaded image: jss7-simulator:latest
```
After removing the two local images (`docker rmi micro-jainslee-smscgw:latest jss7-simulator:latest`), loading these zips and `docker compose up -d` produced all three services `(healthy)`, `/health` 200 `{"status":"ok"}`, `/admin/status` `ss7.live=True` with `AS1 ACTIVE` and association `UP`, `/sendsms` 202 `"channel":"ss7","stubbed":false`, simulator logs `Rcvd: sriReq`/`Sent: sriResp`/`Rcvd: mtReq`/`Sent: mtResp`, CDR `100000000006 | success | lab-default | ddebf273-eb81-45d3-a343-9e8cae40c065 | Clean load test`, then `docker compose down` exited 0. Stop with `docker compose down`; never `down -v` without human approval.

---

## 8. File provenance

- App image `micro-jainslee-smscgw:latest`: `docker/Dockerfile`, built from gitignored `docker/enforced-dist/` (generated by `build/docker-build.sh` with `OTA_DIST_DIR`, never overwriting `dist/`).
- Simulator image `jss7-simulator:latest`: `docker/ss7-simulator/Dockerfile`; jars copied from `../../jSS7/coral-valley/jSS7/tools/simulator/bootstrap/target/simulator-ss7` into gitignored `docker/ss7-simulator/simulator-ss7/` by `build/docker-build.sh` (clear error if missing).
- Staged jars are sanitized by `build/sanitize-docker-jars.py` so local build usernames/paths in manifests/constants do not enter the images.
- Runtime config samples: `docker/config/{application.properties,ss7.json,smpp.json,.env.example,ss7-simulator/main_simulator2.xml}`; compose `docker/docker-compose.yml`.
- Licence code: `src/main/java/et/digicom/satpush/quarkus/licence/`, `src/main/resources/et/digicom/satpush/licence/licence-build.properties`, `src/test/java/et/digicom/satpush/quarkus/licence/LicenceServiceTest.java`, `tools/licence/LicenceIssuer.java`.
- Release exporter: `build/docker-export.sh` → `docker/release/` (gitignored via `/docker/release`).
