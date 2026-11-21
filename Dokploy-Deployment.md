# 🐳 Dokploy Deployment

The recommended way to self-host **HashSolo** is via **[gOOvER/hashsolo-dokploy](https://github.com/gOOvER/hashsolo-dokploy)**, which runs all three services together:

1. **`bitcoind`** — Bitcoin Core node (with `-zmqpubhashblock=tcp://0.0.0.0:3000` and configurable pruning via `BITCOIN_PRUNE=550`)
2. **`hashsolo`** — Stratum V1 backend (`3333`) + internal API (`3334`)
3. **`hashsolo-ui`** — Web dashboard + Caddy reverse proxy (`/api/*` → `hashsolo:3334`)

---

## Quick Setup in Dokploy
1. Create a new **Compose** service in Dokploy pointing to `https://github.com/gOOvER/hashsolo-dokploy` (`main` branch, `docker-compose.yml`).
2. Copy `.env.example` values into Dokploy's **Environment** tab and set strong `BITCOIN_RPC_USER` / `BITCOIN_RPC_PASSWORD` credentials.
3. Set `PUBLIC_POOL_STRATUM_URL` to the domain/port miners connect to (e.g. `pool.example.com:3333`).
4. Route your web domain (HTTPS) to `hashsolo-ui` port `80` and expose TCP port `3333` on `hashsolo` for Stratum miners.
5. Deploy — while `bitcoind` completes Initial Block Download (IBD), the UI displays live sync progress (`Blocks / Headers`, `%`, P2P peers, and disk size) via `/api/node/status`.

> **Tip:** Both `ghcr.io/goover/hashsolo:latest` and `ghcr.io/goover/hashsolo-ui:latest` use `pull_policy: always` and native multi-arch (`linux/amd64` & `linux/arm64`) images. Versioned tags such as `:1.1.0` are also published on releases.
