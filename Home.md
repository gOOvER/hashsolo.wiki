# ⛏️ Welcome to the HashSolo Wiki

**HashSolo** is an actively maintained, hardened Bitcoin Solo Mining Pool (Stratum V1) running on **Node.js 26**, **NestJS 12**, **TypeORM + better-sqlite3**, and **Angular 22 + PrimeNG 22**.

---

## 🌐 Live Public Pool
- **Dashboard:** [https://hashsolo.goover.dev](https://hashsolo.goover.dev)
- **Stratum V1:** `stratum+tcp://hashsolo.goover.dev:3333` (Password: `x`)
- **Fee:** `0% FEE` below `50 TH/s` (optional `1.5%` dev fee `>= 50 TH/s` when `DEV_FEE_ADDRESS` is configured)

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
- [[Environment Variables|Environment-Variables]] — Complete reference for backend, UI, and footer configuration
- [[Miner Setup|Miner-Setup]] — Bitaxe / ESP-Miner, NMMiner, NerdMiner v2, and ASIC setup notes
- [[Discord Bot Setup|Discord-Bot-Setup]] — Components V2 slash commands, PNG charts, and live alerts
- [[API & Monitoring|API-and-Monitoring]] — REST endpoints and Prometheus metrics
