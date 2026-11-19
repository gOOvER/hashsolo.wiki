# 🤖 Discord Bot Setup (Components V2)

HashSolo includes a built-in **Discord Bot** (`discord.js` 14) using **Discord Components V2** (`ContainerBuilder`, `TextDisplayBuilder`, `SeparatorBuilder`, `MediaGalleryBuilder`, interactive buttons) and **100% local PNG chart rendering**.

---

## 1. Create the Bot in Discord Developer Portal
1. Open [discord.com/developers/applications](https://discord.com/developers/applications) → **New Application**.
2. Copy **Application ID** from **General Information** → set as `DISCORD_BOT_CLIENTID`.
3. Open **Bot** → click **Reset Token** → copy token → set as `DISCORD_BOT_TOKEN`.
   - Under **Bot → Username** (and **Icon**), set the display name & avatar for your bot.
4. Open **OAuth2 → URL Generator**:
   - Scopes: `bot` + `applications.commands`
   - Bot Permissions: `View Channels`, `Send Messages`, `Attach Files`
   - Open the generated invite URL to add the bot to your Discord server.
5. In Discord (*Settings → Advanced → Developer Mode*):
   - Right-click your server → **Copy Server ID** → `DISCORD_BOT_GUILD_ID`
   - Right-click your target channel → **Copy Channel ID** → `DISCORD_BOT_CHANNEL_ID`

---

## 2. Slash Commands
- `/pool` — Pool overview (total hashrate, active miners by device, best difficulty, found blocks + PNG chart + Refresh button)
- `/node` — Live Bitcoin Core sync status (`Synced`/`Syncing`/`Offline`, height, peers, disk size, next block reward)
- `/stats [address]` — Stats & PNG chart for a BTC address (uses your subscribed address if omitted)
- `/workers [address]` — List all active workers (device, session ID, hashrate, best difficulty, last seen)
- `/chart [address]` — Render a dark-mode PNG hashrate chart (pool-wide or address-specific)
- `/subscribe <address>` — Subscribe to `@user` alerts for block found, best difficulty, and worker online/offline
- `/unsubscribe [address]` — Remove alert subscription(s)

---

## 3. Live Presence & Automated Alerts
- **Bot Presence:** Updates every 60 seconds (`Watching X Miners · Y MH/s`).
- **Alerts:** Block Found (with `mempool.space` link button), New Best Difficulty (`>= BEST_DIFF_ALERT_MIN`), Worker Online/Offline (`DEVICE_NOTIFICATIONS_ENABLED=true`), and Pool Restart.
