# ✅ Setup Checklist

Use this checklist alongside the [README](../README.md). The checked-in demo uses fixed synthetic prices and does not connect to Bybit or submit orders. Items involving exchange credentials, network connections, persistence beyond the demo log, or actual orders are future acceptance criteria, not instructions to enable live trading.

---

## 1. Local Environment

- [ ] Use `.env.example` as a reference and keep local `.env` files outside Git. The current loader reads process environment variables and does not automatically load `.env`.
- [ ] For the initial paper test, set `TRADING_MODE=paper` and `BYBIT_TESTNET=true` as process environment values. The demo does not contact the exchange, so these settings do not establish testnet connectivity.
- [ ] Confirm the host clock is synchronized before connecting to the exchange.
- [ ] Verify exchange timestamp errors are handled without retrying orders blindly.
- [ ] Print and review the selected trading mode and environment at startup without exposing credentials.

---

## 2. Bybit API

Future exchange integration only; skip this section for the current offline paper example.

- [ ] Create API credentials locally.
- [ ] Use least-privilege permissions.
- [ ] Avoid withdrawal permissions.
- [ ] Store API key and secret only in local `.env`.
- [ ] Rotate keys if they are exposed.
- [ ] Revoke unused API keys after testing.
- [ ] Recheck API permissions before every live-mode test.
- [ ] Review exchange maintenance notices before scheduling an unattended test run.
- [ ] Confirm API credentials and endpoints belong to the same testnet or mainnet environment.

---

## 3. Symbol Configuration

- [ ] Use `config/symbol_config.example.json` from the repository root for the offline example. The loader resolves an explicit path first, then `SYMBOL_CONFIG_PATH`, then the default relative path. For a separate local experiment, keep a custom configuration outside version control and point to it explicitly.
- [ ] Choose symbols.
- [ ] Set position size.
- [ ] Set risk limits.
- [ ] Disable symbols that are not being tested.
- [ ] Validate JSON syntax for the checked-in example with `python3 -m json.tool config/symbol_config.example.json >/dev/null`. The current [`load_json_config`](../src/config_loader.py) checks file existence and the presence of a `symbols` list; it does not validate every symbol field or numerical risk bound. Review the effective values separately and treat complete schema validation as future work.
- [ ] Record a non-sensitive startup snapshot of enabled symbols and risk limits for troubleshooting.
- [ ] Confirm every configured symbol is currently tradable on the selected Bybit environment.
- [ ] Verify configured leverage matches the intended test setting before enabling order submission.
- [ ] Validate configured quantity and notional against the exchange minimums before submitting an order.
- [ ] Confirm configured price and quantity precision match the current exchange instrument rules.
- [ ] Record a checksum of the non-secret symbol configuration used for each test session.
- [ ] Review the effective non-secret configuration diff before switching from paper to live mode.
- [ ] Refresh instrument filters from the exchange before a live session instead of relying on stale cached limits.

---

## 4. Paper Trading Test

Current offline demo checks (no exchange credentials required):

From the repository root, use a fresh output directory so the paper runner does not append to the tracked example log:

```bash
paper_dir=$(mktemp -d) &&
TRADING_MODE=paper BYBIT_TESTNET=true SYMBOL_CONFIG_PATH=config/symbol_config.example.json TRADE_LOG_PATH="$paper_dir/trades.csv" \
  python3 src/multi_paper_bot_ws.py
```

- [ ] Confirm signal generation.
- [ ] Confirm risk checks.
- [ ] Review the generated `trades.csv` in the temporary directory; it should have a header and `paper` mode on every trade row. The runner appends to existing logs, so start each independent smoke check with a fresh file.
- [ ] Confirm `data/paper_trades_demo.csv` remains unchanged.

Future integration checks (leave untested until implemented):

- [ ] Confirm WebSocket connection.
- [ ] Restart the bot and verify that duplicate demo orders are not created.
- [ ] Stop the bot gracefully and confirm the final state is written before exit.
- [ ] Confirm a second startup reads the previous shutdown state without corruption.
- [ ] Confirm long-running paper logs have a documented rotation or cleanup plan.
- [ ] Confirm log growth cannot exhaust available disk space during an extended paper run.
- [ ] Simulate a brief network interruption and verify safe reconnection behavior.
- [ ] Verify stale market data cannot trigger a new paper or live order.
- [ ] Verify paper mode never calls an authenticated order-submission endpoint.
- [ ] Confirm repeated processing of the same signal cannot create duplicate client order IDs.
- [ ] Confirm order timestamps use one documented timezone and define how delayed or out-of-order events are recorded. The current offline CSV uses UTC timestamps rounded to seconds, which may repeat; do not use timestamps alone as unique order or event identities in a future integration.
- [ ] Confirm a clean paper run exits with no unresolved local orders.
- [ ] Verify out-of-order WebSocket updates are ignored or reconciled before strategy evaluation.

---

## 5. Live Mode Safety (Future Work)

The current live entry point validates configuration only; it cannot perform any of the order-execution checks below.

- [ ] Test on Bybit testnet first.
- [ ] Use tiny order size.
- [ ] Confirm order placement manually.
- [ ] Reconcile each testnet order with the exchange order history before enabling live mode.
- [ ] Require an explicit startup confirmation before enabling live order submission.
- [ ] Verify exit orders are reduce-only and cannot accidentally increase an open position.
- [ ] Confirm an order is treated as accepted only after an exchange acknowledgement is received.
- [ ] Confirm rejected orders are logged clearly and never recorded as open positions.
- [ ] Confirm local open-order state matches the exchange after reconnecting.
- [ ] Confirm terminal order states are not overwritten by delayed WebSocket updates.
- [ ] Reconcile local position state with the exchange before resuming order submission after any restart.
- [ ] Verify partial fills update local quantity and remaining-order state before another order is submitted.
- [ ] Confirm the exchange system status is healthy before switching from paper to live mode.
- [ ] Validate client order IDs against the exchange length and character rules before submission.
- [ ] After an order-request timeout, query exchange state before deciding whether to retry.
- [ ] Confirm all testnet orders are cancelled or closed before ending the test session.
- [ ] Reject local position data older than the latest successful exchange reconciliation.
- [ ] Confirm the latest executable price is within the documented freshness window before order submission.
- [ ] Refresh account balance immediately before calculating a live order size so stale balance data cannot exceed risk limits.
- [ ] Reconcile open orders as well as positions before resuming live order submission after a restart.
- [ ] Confirm API rate-limit responses pause order submission rather than triggering immediate retries.
- [ ] Confirm every locally generated live order has a matching exchange-side status before the session is considered clean.
- [ ] Confirm each live-order audit entry records symbol, side, quantity, status, and timestamp without API credentials.
- [ ] Confirm the REST and WebSocket endpoints both match the selected testnet or mainnet environment before enabling orders.
- [ ] Confirm available balance is rechecked after any manual account activity during a live session.
- [ ] Confirm current market status and instrument availability immediately before enabling live order submission.
- [ ] Confirm calculated order quantity is rounded to the exchange step size before final risk validation.
- [ ] Confirm a zero or below-minimum post-rounding quantity is rejected before order submission.
- [ ] Reject a live order if the balance snapshot is older than the documented freshness threshold.
- [ ] Confirm stop conditions.
- [ ] Confirm daily loss limit.
- [ ] Monitor bot while running.
- [ ] Verify the startup summary clearly distinguishes testnet from mainnet before any order can be sent.
- [ ] Verify the startup summary matches the reviewed symbols, leverage, and risk limits before confirming live mode.
- [ ] End each live or testnet session only after local open orders and positions reconcile to the exchange state.
- [ ] Record a clean-session marker only after open orders, positions, and balance all reconcile successfully with the exchange.
- [ ] Confirm the clean-session marker is invalidated if exchange state changes before the next live start.
- [ ] Require a fresh exchange reconciliation when any local order-state timestamp predates the latest account-state update.
- [ ] Remove stale local session markers after a completed test so the next run cannot inherit prior readiness state.
- [ ] Invalidate readiness whenever connection state, instrument metadata, order flags, position mode, or risk settings change.

---

## 6. Before Publishing Publicly

- [ ] Search for API keys.
- [ ] Search for API secrets.
- [ ] Search for real balances.
- [ ] Search for real account IDs.
- [ ] Search for real order IDs.
- [ ] Search for `.env` files.
- [ ] Inspect screenshots manually.