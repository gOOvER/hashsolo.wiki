# ⚙️ Complete Environment Variables Reference

## Backend (`hashsolo`)

### Core Pool & Network
| Variable | Default | Description |
| :--- | :--- | :--- |
| `NETWORK` | `mainnet` | Bitcoin network (`mainnet`, `testnet`, `testnet4`, `regtest`) |
| `POOL_IDENTIFIER` | `HashSolo` | Coinbase script tag & external pool name |
| `DEV_FEE_ADDRESS` | _(empty)_ | Optional BTC address for `1.5%` dev fee on miners `>= 50 TH/s`. When unset, pool reports `0% FEE`. |
| `API_PORT` | `3334` | HTTP API port |
| `API_SECURE` | `false` | Enable TLS directly on API (`false` behind Caddy/Traefik) |
| `CORS_ORIGIN` | _(unset)_ | Optional allowed CORS origin(s) for API requests |
| `STRATUM_PORT` | `3333` | Stratum V1 TCP port |

### Stratum Tuning & Anti-Abuse
| Variable | Default | Description |
| :--- | :--- | :--- |
| `STRATUM_START_DIFF` | `1` (pool) / `0.001` (Dokploy) | Initial difficulty assigned on `mining.authorize` (`0.001` recommended for KH/s–MH/s ESP miners) |
| `VARDIFF_TARGET_TIME` | `10` | Target seconds per share for VarDiff |
| `VARDIFF_MIN_DIFF` | `0.00001` | Minimum allowed VarDiff difficulty |
| `STRATUM_BACKPRESSURE_ENABLED` | `true` | Set `false` to disable socket backpressure protection |
| `STRATUM_MAX_CONNECTIONS_PER_LISTENER` | `10000` | Maximum concurrent TCP connections per Stratum listener |
| `NON_COMPLIANT_USER_AGENTS` | _(empty)_ | Comma-separated blocked user agents (aliases: `BLOCKED_USER_AGENTS`, `COMPLIANT_HEADERS`) |

### Bitcoin Core RPC & ZMQ
| Variable | Default | Description |
| :--- | :--- | :--- |
| `BITCOIN_RPC_URL` | `http://bitcoind` | Bitcoin Core RPC host/URL |
| `BITCOIN_RPC_PORT` | `8332` | Bitcoin Core RPC port |
| `BITCOIN_RPC_USER` | — | RPC username |
| `BITCOIN_RPC_PASSWORD` | — | RPC password |
| `BITCOIN_RPC_TIMEOUT` | `10000` | RPC request timeout in ms |
| `BITCOIN_RPC_COOKIEFILE` | _(empty)_ | Optional path to `.cookie` file instead of user/pass |
| `BITCOIN_ZMQ_HOST` | `tcp://bitcoind:3000` | ZMQ endpoint (`hashblock` + `rawblock` supported; falls back to 500ms RPC polling if omitted) |

### Cluster & External Share Forwarding
| Variable | Default | Description |
| :--- | :--- | :--- |
| `NODE_APP_INSTANCE` | _(unset)_ | PM2 cluster worker index (`0` runs singleton jobs, bots & cleanups) |
| `MASTER` | _(unset)_ | Set `true` on primary listener process in PM2 cluster mode |
| `EXTERNAL_SHARE_SUBMISSION_ENABLED` | `false` | Forward high-difficulty shares to an external API |
| `SHARE_SUBMISSION_URL` | _(empty)_ | Target URL for external share forwarding |
| `SHARE_SUBMISSION_API_KEY` | _(empty)_ | API key for external share submission endpoint |
| `MINIMUM_DIFFICULTY` | `1000000000000` | Minimum difficulty threshold (`1T`) for external shares |

### Notifications (Discord, Telegram, ntfy)
| Variable | Default | Description |
| :--- | :--- | :--- |
| `DISCORD_BOT_TOKEN` | _(empty)_ | Discord bot token |
| `DISCORD_BOT_CLIENTID` | _(empty)_ | Discord Application ID |
| `DISCORD_BOT_GUILD_ID` | _(empty)_ | Discord Server ID |
| `DISCORD_BOT_CHANNEL_ID` | _(empty)_ | Discord target text channel ID |
| `TELEGRAM_BOT_TOKEN` | _(empty)_ | Optional Telegram bot token |
| `NTFY_URL` | _(empty)_ | Optional ntfy server URL (e.g. `https://ntfy.sh`) |
| `NTFY_TOPIC` | _(empty)_ | ntfy topic name |
| `NTFY_TOKEN` | _(empty)_ | Optional ntfy Bearer token |
| `BEST_DIFF_ALERT_MIN` | `1000000000` (`1` in Dokploy) | Minimum difficulty required to trigger best-difficulty alerts |
| `DEVICE_NOTIFICATIONS_ENABLED` | `true` | Enable/disable worker online/offline alerts |

---

## Web UI (`hashsolo-ui`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `API_UPSTREAM` | `hashsolo:3334` | Internal backend upstream for Caddy `/api/*` reverse proxy |
| `PUBLIC_POOL_API_URL` | _(empty)_ | Optional external API base URL (empty = same origin) |
| `PUBLIC_POOL_STRATUM_URL` | — | Stratum host:port displayed in UI & Quick Setup modal |
| `LOGLEVEL` | `INFO` | Caddy access/process log level |
| `LOGFORMAT` | `json` | Caddy log format (`json` / `console`) |
| `DONATION_BTC_ADDRESS` | `bc1qt6wec64n3gnrhclp4vfckyvr8h27tmqswy28gc` | Footer BTC address (`none` to hide) |
| `DONATION_URL` | `https://donate.goover.dev` | Footer donation button URL (`none` to hide) |
| `DONATION_LINK_LABEL` | _(URL hostname)_ | Custom label for footer donation button |
| `DONATION_TITLE` | _(localized default)_ | Custom footer card heading |
| `DONATION_SUBTITLE` | _(localized default)_ | Custom footer card subtitle |
