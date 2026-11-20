# 📡 API & Monitoring

## REST Endpoints

| Method & Path | Description |
| :--- | :--- |
| `GET /api/info` | Pool overview (`blockData`, `userAgents`, `highScores`, `uptime`, `fee`) |
| `GET /api/info/accounting` | Live Solo Mining metrics (`bestSubmissionDifficulty`, `totalCreditedDifficulty`, `creditedDifficultyLastHour`, `creditedDifficultyLast10Minutes`, `hashRateLast10Minutes`, `hashRateLastHour`) |
| `GET /api/info/miners` | Active individual miner sessions (masked address, worker, session ID, userAgent, hashrate, best difficulty, `startTime`, `lastSeen`) |
| `GET /api/info/next-block-reward` | Live next-block reward from `getblocktemplate` (`rewardSats`, `subsidySats`, `feeSats`, `height`) |
| `GET /api/info/chart` | 24h pool hashrate chart points (10-minute buckets) |
| `GET /api/node/status` | Live `bitcoind` status (`reachable`, `ready`, `chain`, `blocks`, `headers`, `verificationProgress`, `initialBlockDownload`, `pruned`, `sizeOnDisk`, `connections`) |
| `GET /api/network` | Bitcoin network mining info (`blocks`, `difficulty`, `networkhashps`) |
| `GET /api/client/:address` | Workers, best difficulty, session count, and rejected share breakdown (`rejectedLowDiff`, `rejectedStaleJob`, `rejectedDuplicate`) for a BTC address |
| `GET /api/metrics` | Prometheus text exposition metrics (importable Grafana dashboard: `full-setup/grafana-dashboard.json`) |

---

## Prometheus Scraping Example
```yaml
scrape_configs:
  - job_name: 'hashsolo'
    metrics_path: '/api/metrics'
    static_configs:
      - targets: ['hashsolo:3334']
```
