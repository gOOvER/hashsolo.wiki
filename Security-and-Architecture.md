# 🛡️ Security & Architecture

## Hardening & Reliability Improvements
- **Modern Dependencies:** Node.js `26`, NestJS `12`, TypeORM `1.x` + `better-sqlite3`, `bitcoinjs-lib` `7`, Angular `22`, PrimeNG `22` — zero stale legacy runtime dependencies.
- **Non-Root Multi-Arch Docker Images:** Both `hashsolo` (`node` user, lean `npm prune --omit=dev` + `NODE_COMPILE_CACHE`) and `hashsolo-ui` are built natively for `linux/amd64` & `linux/arm64` (without QEMU) and scanned with Trivy on every push.
- **Node.js 26 Optimizations:** `ES2024` compilation target, one-shot `crypto.hash('sha256', ...)` on the `mining.submit` hot path, and native `fetch()` + `AbortSignal.timeout()`.
- **Stratum Hot-Path Protection:**
  - Buffer overflow guard (`MAX_BUFFER_BYTES`) and optional socket backpressure.
  - Synchronous `mining.submit` parser/validator and pre-cached Merkle branches.
  - 60-second startup hashrate warmup smoothing in `StratumV1ClientStatistics` (`previousShares === 0`) to prevent early-share spikes.
  - Graceful `getblocktemplate` error handling during Initial Block Download (IBD) or RPC timeouts (no unhandled rejections or miner disconnects).
- **Clean Session Lifecycle:**
  - TCP keep-alive (`30s`) and idle socket timeout (`180s`) on Stratum connections to detect half-open ESP32/Wi-Fi drops.
  - Startup soft-delete (`clientService.deleteAll()`) clears leftover sessions from a previous container process while preserving historical statistics and high scores.
  - Dead-client sweep runs every **60 seconds** with a **2-minute** stale threshold (`killDeadClients()`).
- **SQLite WAL Mode:** `PRAGMA synchronous = NORMAL` + `PRAGMA optimize;` after periodic statistics cleanup.
- **Rejected Share Breakdown:** Tracks `rejectedLowDiff`, `rejectedStaleJob`, and `rejectedDuplicate` per session.

---

## Upstream `public-pool` PRs & Issues Addressed
- **PR `#175`** — Braiins OS user-agent parsing (`2026-...;bosminer...` → `Braiins OS`).
- **PR `#172`** — Non-root `node` Docker user.
- **PR `#170` / Issue `#147`** — Modern Node.js base image (Node 26).
- **PR `#163`** — HTTP/HTTPS `keepAlive` agents on Bitcoin RPC.
- **PR `#162`** — Block propagation optimizations (`txid`/`wtxid` fast path, cached template weights, `merkleBranchBuffers`).
- **PR `#161`** — ZMQ `hashblock` (45-byte notifications with `rawblock` fallback) + `isNewPrevHash` reorg `cleanJobs = true`.
- **PR `#108` / Issues `#120`, `#114`** — Configurable `STRATUM_START_DIFF` and VarDiff bounds.
- **PR `#83`** — Best-difficulty alerts (`BEST_DIFF_ALERT_MIN`).
- **Issue `#158`** — Graceful handling of `getblocktemplate` HTTP 500 / IBD errors.
