# ⚙️ Environment Variables

## Backend (`hashsolo`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `NETWORK` | `mainnet` | Bitcoin network (`mainnet`, `testnet`, `testnet4`, `regtest`) |
| `POOL_IDENTIFIER` | `HashSolo` | Coinbase script tag |
| `DEV_FEE_ADDRESS` | _(empty)_ | Optional BTC address for `1.5%` dev fee on miners `>= 50 TH/s`. When unset, pool reports `0% FEE`. |
| `STRATUM_PORT` | `3333` | Stratum V1 TCP port |
| `API_PORT` | `3334` | HTTP API port |
| `STRATUM_START_DIFF` | `0.001` (in Dokploy) | Initial difficulty assigned on `mining.authorize` (ideal for KH/s–MH/s ESP miners as well as ASICs) |
| `VARDIFF_TARGET_TIME` | `10` | Target seconds per share for VarDiff |
| `VARDIFF_MIN_DIFF` | `0.00001` | Minimum allowed VarDiff difficulty |
| `BITCOIN_RPC_URL` | `http://bitcoind` | Bitcoin Core RPC host |
| `BITCOIN_RPC_PORT` | `8332` | Bitcoin Core RPC port |
| `BITCOIN_RPC_USER` | — | RPC username |
| `BITCOIN_RPC_PASSWORD` | — | RPC password |
| `BITCOIN_ZMQ_HOST` | `tcp://bitcoind:3000` | ZMQ endpoint (`hashblock` + `rawblock` supported) |
| `TELEGRAM_BOT_TOKEN` | _(empty)_ | Optional Telegram bot token |
| `DISCORD_BOT_TOKEN` | _(empty)_ | Discord bot token |
| `DISCORD_BOT_CLIENTID` | _(empty)_ | Discord Application ID |
| `DISCORD_BOT_GUILD_ID` | _(empty)_ | Discord Server ID |
| `DISCORD_BOT_CHANNEL_ID` | _(empty)_ | Discord target text channel ID |
| `NTFY_URL` | _(empty)_ | Optional ntfy server URL (e.g. `https://ntfy.sh`) |
| `NTFY_TOPIC` | _(empty)_ | ntfy topic name |
| `NTFY_TOKEN` | _(empty)_ | Optional ntfy auth token |
| `BEST_DIFF_ALERT_MIN` | `1` (in Dokploy) | Minimum difficulty required to trigger best-difficulty alerts |
| `DEVICE_NOTIFICATIONS_ENABLED` | `true` | Enable/disable worker online/offline alerts |

---

## Web UI (`hashsolo-ui`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `API_UPSTREAM` | `hashsolo:3334` | Internal backend upstream for Caddy `/api/*` reverse proxy |
| `PUBLIC_POOL_API_URL` | _(empty)_ | Optional external API base URL (empty = same origin) |
| `PUBLIC_POOL_STRATUM_URL` | — | Stratum host:port displayed in UI & Quick Setup modal |
| `DONATION_BTC_ADDRESS` | `bc1qt6wec64n3gnrhclp4vfckyvr8h27tmqswy28gc` | Footer BTC address (`none` to hide) |
| `DONATION_URL` | `https://donate.goover.dev` | Footer donation button URL (`none` to hide) |
| `DONATION_LINK_LABEL` | _(URL hostname)_ | Custom label for footer donation button |
| `DONATION_TITLE` | _(localized default)_ | Custom footer card heading |
| `DONATION_SUBTITLE` | _(localized default)_ | Custom footer card subtitle |
