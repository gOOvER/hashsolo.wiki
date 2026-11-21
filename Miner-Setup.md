# ⛏️ Miner Setup Guide

## General Connection Details
- **Stratum V1 (TCP):** `stratum+tcp://stratum.goover.dev:3333` (or your self-hosted domain)
- **Stratum V1 + TLS (optional):** `stratum+tls://stratum.goover.dev:4333`
- **Stratum V2 (optional, Braiins OS / SV2):** `stratum2+tcp://stratum.goover.dev:23330` (use the **Authority Public Key** shown on the pool landing page / `/api/info`)
- **Password:** `x`

---

## Device-Specific Notes

### Standard / ESP-Miner (Bitaxe, NerdAxe, NerdQAxe++, etc.)
- **Stratum Host:** `hashsolo.goover.dev`
- **Port:** `3333`
- **Stratum User:** `<your_btc_address>.<worker_name>` (e.g. `bc1q...esp01`)
- **Password:** `x`

### NMMiner (Closed-Source ESP32 Firmware)
- **Pool URL:** `stratum+tcp://hashsolo.goover.dev:3333`
- **Wallet Address:** Enter your **plain BTC address** without `.worker` (e.g. `bc1q...`).
- **Pool Password:** `x`
- **Notes:**
  - The **Hostname** setting under *Network* is local mDNS/Wi-Fi only and is not sent as a Stratum worker name.
  - Because some upstream pools block the `NMMiner` user-agent, NMMiner firmware may occasionally send `Other` after an unexpected disconnect/reconnect; a clean reboot restores `NMMiner`.
  - With `STRATUM_START_DIFF=0.001`, ~1 MH/s NMMiners submit shares immediately instead of waiting minutes at difficulty `1`.

### NerdMiner v2 (Open-Source ESP32 Firmware)
- Repo: [BitMaker-hub/NerdMiner_v2](https://github.com/BitMaker-hub/NerdMiner_v2)
- Supports `<address>.<worker>` and reports cleanly as `NerdMiner`.

### Antminer / ASICs
- **Pool URL:** `stratum+tcp://hashsolo.goover.dev:3333`
- **Worker:** `<your_btc_address>.asic01`
- **Password:** `x`
- VarDiff automatically scales difficulty upward within seconds for TH/s miners.
