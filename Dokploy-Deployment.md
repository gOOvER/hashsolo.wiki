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

---

## Optional: Stratum V1 TLS (`4333`) via Traefik + Let's Encrypt

`gOOvER/hashsolo-dokploy` already includes the Traefik TCP TLS labels (`hashsolo-stratum-tls` on `dokploy-network`) on the `hashsolo` service and exposes port `4333` internally without binding host port `4333`.

1. In Dokploy → **Settings → Web Server → Traefik → `traefik.yml`**, add the `stratum-tls` entryPoint:
   ```yaml
   entryPoints:
     stratum-tls:
       address: :4333
   ```
2. In Dokploy → **Settings → Web Server → Traefik → Additional Port Mappings**, map `4333 → 4333` (`tcp`) and reload Traefik (open `4333/tcp` in your server firewall).
3. In your HashSolo Compose **Environment**, set:
   ```env
   STRATUM_TLS_ENABLED=false
   STRATUM_TLS_DOMAIN=stratum.example.com
   PUBLIC_POOL_SECURE_STRATUM_URL=stratum.example.com:4333
   ```
   Traefik terminates TLS with automatic Let's Encrypt certificates and forwards plaintext Stratum V1 to `hashsolo:3333`.

---

## Optional: Native Stratum V2 (`23330`)

HashSolo ships a built-in Stratum V2 server (`Noise_NX_Secp256k1+EllSwift_ChaChaPoly_SHA256`) with zero extra containers or TLS certificates required.

1. Open `23330/tcp` in your server firewall.
2. In your HashSolo Compose **Environment**, set:
   ```env
   STRATUM_V2_ENABLED=true
   PUBLIC_POOL_STRATUM_V2_URL=stratum.example.com:23330
   ```
3. Redeploy. HashSolo automatically generates and persists the Authority key in `/hashsolo/DB/sv2-authority.key` and publishes the Base58Check **Authority Public Key** via `/api/info` directly into the Web UI.
