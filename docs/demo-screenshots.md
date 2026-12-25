# 🖼️ Demo Screenshots

This guide covers existing portfolio images and proposed offline captures. The following files are linked by the [README](../README.md):

```text
docs/screenshots/01-bybit-result-card.png
docs/screenshots/02-live-order-alert.png
docs/screenshots/03-bot-monitoring-alerts.png
docs/screenshots/04-live-terminal-dashboard.png
```

Their presence is not evidence that the checked-in demo executes live orders or that the images have passed a privacy review. Use the [offline sample output](../examples/sample_output.md) for a reproducible current-revision demonstration.

Recommended future captures:

1. Paper bot terminal start
2. Paper trade created
3. Demo CSV trade log
4. Symbol configuration
5. Risk manager code
6. Live mode blocked by safety flags (no real orders; testnet integration is future work)

---

## 📁 Recommended Folder

Put screenshots here:

```text
docs/screenshots/
```

Suggested file names:

```text
docs/screenshots/01-paper-bot-start.png
docs/screenshots/02-paper-trade-created.png
docs/screenshots/03-paper-trades-csv.png
docs/screenshots/04-symbol-config.png
docs/screenshots/05-risk-manager.png
docs/screenshots/06-live-mode-safety-block.png
```

---

## 🔐 Screenshot Safety Rules

Before uploading screenshots, blur or replace:

- Bybit API key;
- Bybit API secret;
- account IDs;
- balances;
- wallet data;
- real order IDs;
- real position IDs;
- real PnL if private;
- IP addresses;
- local file paths with personal names;
- `.env` values.

Use demo / testnet / paper data only.
