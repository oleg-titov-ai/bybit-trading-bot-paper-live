# Sample Output

Illustrative offline paper-mode output based on the checked-in [`multi_paper_bot_ws.py`](../src/multi_paper_bot_ws.py) and example symbol configuration. To reproduce locally from the repository root without appending to the tracked demo CSV, use a temporary directory:

```bash
demo_dir=$(mktemp -d) &&
TRADING_MODE=paper BYBIT_TESTNET=true TRADE_LOG_PATH="$demo_dir/paper.csv" SYMBOL_CONFIG_PATH=config/symbol_config.example.json \
  python3 src/multi_paper_bot_ws.py
```

Selected expected lines (the actual run also prints a trade dictionary after each accepted signal; the temporary path and timestamps vary):

```text
[INFO] Starting Bybit Trading Bot
[INFO] Mode: paper
[INFO] Trade log: <temporary-directory>/paper.csv
[INFO] BTCUSDT signal=Buy confidence=0.75 risk=Risk check passed
[INFO] ETHUSDT signal=Buy confidence=0.75 risk=Risk check passed
```

The example configuration enables BTCUSDT and ETHUSDT, and disables SOLUSDT. The runner uses synthetic prices and does not connect to a WebSocket or Bybit account. In a fresh temporary CSV, expect a header followed by two rows (BTCUSDT then ETHUSDT), both with `side=Buy`, `mode=paper`, `order_size_usdt=10` and `reason=demo_signal`. Each modeled `pnl_usdt` is 0.01 because the code assumes a favorable 0.1% price move; timestamps vary in UTC. Because the logger removes microseconds, two rows produced in the same second can have the same timestamp; it is not a unique trade identifier. These are source-derived checks, not observed returns. The [demo strategy](../src/strategy.py) chooses Buy or Sell by integer-price parity and assigns a constant confidence of 0.75; that value is a fixture, not a measured probability or strategy quality score. Check the command's exit status and the complete temporary CSV before removing it locally. A printed risk approval alone does not establish that the subsequent CSV append succeeded; compare the header, row count and expected fields with the synthetic configuration.

Use a new temporary directory for each independent run: the runner appends to an existing CSV and writes the header only when the file does not exist. Reusing the same path accumulates modeled trades across runs, so the two-row expectation applies only to a newly created log; do not pre-create an empty CSV. The model also excludes trading fees, funding and slippage.

No real balances, real API keys, real order IDs, or real account IDs are shown here.

This is a source-derived example, not a recorded execution or trading-performance result.
