# 🐳 Full Setup (Standalone Docker Compose)

The [`full-setup/`](https://github.com/gOOvER/hashsolo/tree/master/full-setup) directory in `gOOvER/hashsolo` provides standalone Docker Compose stacks pairing **Bitcoin Core `28.1`** (multi-arch `linux/amd64` & `linux/arm64`) with **HashSolo** for **Mainnet**, **Testnet**, and **Regtest** — without requiring Dokploy.

> **Using Dokploy with Web UI?** See [[Dokploy Deployment|Dokploy-Deployment]] (`gOOvER/hashsolo-dokploy`) instead.

---

## 🔌 Exposed Ports

| Network | Bitcoin RPC (`127.0.0.1`) | Bitcoin P2P (`0.0.0.0`) | HashSolo Stratum (`0.0.0.0`) | HashSolo API / `/api/metrics` (`127.0.0.1`) |
| :--- | :---: | :---: | :---: | :---: |
| **Mainnet** | `8332` | `8333` | `3333` | `3334` |
| **Testnet** | `18332` | `18333` | `13333` | `13334` |
| **Regtest** | `28332` | `28333` | `23333` | `23334` |

All three stacks use separate networks and ports so they can run in parallel.

---

## 🛠️ Setup & Build

```bash
cd full-setup

# 1. Create persistent data directories for mainnet/testnet/regtest (UID/GID 1000:1000)
sudo ./prepare.sh

# 2. Build Bitcoin Core (28.1, auto-detects amd64/arm64) + HashSolo
docker compose -f docker-compose-mainnet.yml build
```

*(Replace `-mainnet` with `-testnet` or `-regtest` as needed.)*

---

## ⚙️ Configuration Files

- **Mainnet:** `public-pool-mainnet.env`, `bitcoin-mainnet.conf`
- **Testnet:** `public-pool-testnet.env`, `bitcoin-testnet.conf`
- **Regtest:** `public-pool-regtest.env`, `bitcoin-regtest.conf`
- **Grafana:** `grafana-dashboard.json` (ready-to-import Prometheus dashboard for `/api/metrics`)

Inside the `hashsolo` container, data and config are mounted at:
- `./data/<network>/public-pool:/hashsolo/DB`
- `./public-pool-<network>.env:/hashsolo/.env:ro`

> **Tip:** `prune=550` is enabled by default in `bitcoin-*.conf`. To enable ZMQ block notifications, uncomment `zmqpubhashblock=tcp://0.0.0.0:3000` in `bitcoin-<network>.conf` and `BITCOIN_ZMQ_HOST=tcp://bitcoin:3000` in `public-pool-<network>.env`.

---

## ▶️ Running & Managing

```bash
# Start in foreground
docker compose -f docker-compose-mainnet.yml up

# Start in background
docker compose -f docker-compose-mainnet.yml up -d

# Follow logs
docker compose -f docker-compose-mainnet.yml logs --tail 100 -f

# Stop
docker compose -f docker-compose-mainnet.yml down
```

---

## 🧪 Regtest Quick Start

After starting `docker-compose-regtest.yml`, create a wallet and mine 101 blocks:

```bash
docker exec -it bitcoin-regtest /app/bin/bitcoin-cli -conf=/app/data/bitcoin.conf -regtest createwallet "regtestwallet"
docker exec -it bitcoin-regtest /app/bin/bitcoin-cli -conf=/app/data/bitcoin.conf -regtest -generate 101
```
