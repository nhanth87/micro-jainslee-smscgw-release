# micro-jainslee-smscgw

SMSC gateway (OTA and plain SMS over SS7/SCTP, HTTP, SMPP) as a Docker lab stack. Binary release only.

## Quick start

Needs Docker with Compose, `unzip`, and the host `sctp` kernel module. First start needs internet to pull PostgreSQL.

1. Download every file from the [latest release](../../releases/latest) into one empty directory.
2. Run:

```bash
sha256sum -c SHA256SUMS
unzip -q deploy-bundle.zip
unzip -q micro-jainslee-smscgw-1.0.0.zip -d app
unzip -q jss7-simulator-1.0.0.zip -d sim
docker load -i app/micro-jainslee-smscgw-1.0.0.tar
docker load -i sim/jss7-simulator-1.0.0.tar
cd deploy-bundle && cp .env.example .env
docker compose up -d
sleep 40 && docker compose ps          # all three services healthy
curl -s http://127.0.0.1:8088/health   # {"status":"ok"}
```

Full guide: `INSTRUCTION.md` (use path **B**, release zips). For AI agents: `AI-INSTRUCTION.md`.

## Licence

Each installation gets one free 7-day trial. After that the application stops and needs a signed
licence from the publisher: send the request code printed in the log. Passwords and keys in the
bundle are lab samples; change them before exposing anything.
