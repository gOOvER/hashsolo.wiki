# 🔔 Telegram & ntfy Alerts

Alongside [[Discord Bot Setup|Discord-Bot-Setup]], **HashSolo** supports **Telegram** and **ntfy** out of the box. All three are dispatched concurrently via `NotificationService`.

---

## 1. Telegram Bot
1. Create a bot via `@BotFather` in Telegram and copy the token.
2. Set `TELEGRAM_BOT_TOKEN=<your_token>` in Dokploy / `.env`.
3. Available Telegram commands:
   - `/subscribe <btc_address>` — Subscribe to block-found, best-difficulty, and worker online/offline alerts for your address.
   - `/stats [btc_address]` — Show current best difficulty, worker count, and total hashrate (defaults to your subscribed address).
   - `/workers [btc_address]` — List all connected workers with individual hashrates and best difficulties.

---

## 2. ntfy Push Notifications (No Account Required)
1. Set `NTFY_URL=https://ntfy.sh` (or your self-hosted ntfy server) and `NTFY_TOPIC=<your-secret-topic>`.
2. Optional: set `NTFY_TOKEN=<token>` if your ntfy topic requires authentication.
3. Subscribe to `<your-secret-topic>` in the ntfy mobile/desktop app.

---

## 3. Alert Thresholds
- `BEST_DIFF_ALERT_MIN`: Minimum difficulty before sending a New Best Difficulty notification (default in Dokploy `.env`: `1`).
- `DEVICE_NOTIFICATIONS_ENABLED`: Set `true` (default) to receive worker online/offline notifications, or `false` to disable them.
