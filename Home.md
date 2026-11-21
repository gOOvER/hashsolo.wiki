# ⛏️ Welcome to the HashSolo Wiki

**HashSolo** is an actively maintained, hardened Bitcoin Solo Mining Pool (Stratum V1) running on **Node.js 26**, **NestJS 12**, **TypeORM + better-sqlite3**, and **Angular 22 + PrimeNG 22**.

---

## 🌐 Live Public Pool
- **Dashboard:** [https://hashsolo.goover.dev](https://hashsolo.goover.dev)
- **Stratum V1:** `stratum+tcp://hashsolo.goover.dev:3333` (Password: `x`)
- **Fee:** `0% FEE < 50 TH/s` (optional `1.5%` dev fee `>= 50 TH/s` when `DEV_FEE_ADDRESS` is configured; `0% FEE` everywhere when unset)

---

## 📦 Ecosystem Architecture

| Component | Repository | Role |
| :--- | :--- | :--- |
| **Backend** | [gOOvER/hashsolo](https://github.com/gOOvER/hashsolo) | Stratum V1 server, Bitcoin Core RPC/ZMQ integration, REST API, SQLite WAL DB, Discord/Telegram/ntfy bots |
| **Web UI** | [gOOvER/hashsolo-ui](https://github.com/gOOvER/hashsolo-ui) | Angular 22 + PrimeNG 22 dashboard with built-in Caddy `/api/*` reverse proxy & `.br`/`.gz` serving |
| **Deployment** | [gOOvER/hashsolo-dokploy](https://github.com/gOOvER/hashsolo-dokploy) | Complete Docker Compose stack (`bitcoind` + `hashsolo` + `hashsolo-ui`) |

---

## 📚 Documentation Pages
- [[Dokploy Deployment|Dokploy-Deployment]] — Self-host the full stack in minutes
- [[Full Setup (Docker Compose)|Full-Setup]] — Standalone Mainnet, Testnet, and Regtest Compose stacks
- [[Environment Variables|Environment-Variables]] — Complete reference for every backend, UI, and footer ENV
- [[Miner Setup|Miner-Setup]] — Bitaxe / ESP-Miner, NMMiner, NerdMiner v2, and ASIC setup notes
- [[Discord Bot Setup|Discord-Bot-Setup]] — Components V2 slash commands, PNG charts, and live alerts
- [[Telegram & ntfy Alerts|Notifications-Telegram-and-ntfy]] — Telegram bot commands and ntfy push notifications
- [[API & Monitoring|API-and-Monitoring]] — REST endpoints and Prometheus metrics
- [[Security & Architecture|Security-and-Architecture]] — Hardening, cluster mode, SQLite WAL, and upstream fixes
