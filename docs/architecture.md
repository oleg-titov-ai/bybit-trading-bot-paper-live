# 🧩 Architecture

The intended architecture separates market data, strategy, risk management, execution, and logging. The checked-in implementation is a demo skeleton: [`multi_paper_bot_ws.py`](../src/multi_paper_bot_ws.py) uses synthetic prices rather than a live WebSocket, and [`multi_live_bot_ws.py`](../src/multi_live_bot_ws.py) checks local confirmation flags but contains no exchange order-execution code.

---

## Main Flow

```text
Bybit WebSocket Market Data
        ↓
Market Data Handler
        ↓
Strategy Logic
        ↓
Risk Manager
        ↓
Order Executor
        ↓
Paper Trading / Live Trading
        ↓
Trade Logger
```

---

## Components

### Market Data Handler

In a future exchange-connected implementation, this component would receive live market updates from Bybit WebSocket streams. The paper skeleton uses a fixed price dictionary and falls back to `1.0` for an unknown symbol. Its entry point explicitly passes `trading_mode="paper"` to the risk check, disables live trading in the risk manager, and writes `paper` in each trade row; it does not switch to the live entry point based on an environment mode setting. Treat that fallback as demo data, not a valid quote; a connected implementation must reject missing or stale market data before generating an order.

Typical data:

- symbol;
- price;
- timestamp;
- candle / ticker updates;
- volume;
- bid / ask data if needed.

---

### Strategy Logic

The checked-in [`strategy.py`](../src/strategy.py) generates a deterministic placeholder signal: it returns no signal for non-positive prices; otherwise, an even integer part of the price produces `Buy` and an odd integer part produces `Sell`, with fixed confidence `0.75`. This rule demonstrates the interface and is not market analysis or a validated trading strategy.

The strategy layer does not place orders directly. It returns a structured signal such as:

```json
{
  "symbol": "BTCUSDT",
  "side": "Buy",
  "confidence": 0.75,
  "order_size_usdt": 10.0,
  "reason": "demo_signal"
}
```

---

### Risk Manager

Checks whether a signal is allowed. The risk manager keeps daily P&L and position state in memory. The paper runner records simulated closes directly; it does not restore risk state from CSV or reconcile exchange positions after a restart.

Example checks:

- maximum position size;
- maximum daily loss;
- maximum number of open positions;
- symbol enabled / disabled;
- paper trading vs live mode;
- minimum signal confidence.

The current [`RiskManager`](../src/risk_manager.py) checks accumulated in-memory P&L against the configured daily limit but does not implement a calendar-day reset. Its position registry is keyed by symbol: registering the same symbol twice replaces the previous entry, and the capacity check counts distinct registered symbols rather than individual orders. This is not a complete exposure or fill-accounting model. The paper runner never registers an open position before its simulated close, so its normal loop does not exercise concurrent-position capacity. The example `take_profit_pct` and `stop_loss_pct` settings are not consumed by that runner's fixed exit calculation. Treat day rollover, concurrent positions and actual stop/target handling as pending implementation and testing, not as verified protections.

Confidence equal to the configured minimum and order size equal to the configured maximum pass their respective checks; other checks may still block the signal. Accumulated P&L at or below the negative daily limit blocks a new signal. These are comparisons against the supplied values and current in-memory state, not a projected-loss check. Validate finite, positive sizing and allowed signal fields before execution in a future connected implementation; use synthetic boundary cases independently of the profitable demo loop.

---

### Order Executor

Executes approved signals.

In the current paper skeleton, each allowed signal is simulated as an immediate entry and exit, with an illustrative 0.1% favorable price move. There is no order book, fee, slippage, or fill model; the CSV P&L is an example of logging, not backtest or trading performance.

A future live executor would require a separately implemented and tested exchange adapter. The current live skeleton does not submit orders. It loads the JSON configuration before checking the live-mode flags and the presence of credential variables. Passing those checks does not authenticate to Bybit, validate API permissions, or confirm the selected exchange environment; the `BYBIT_TESTNET` setting is not part of the confirmation gate.

---

### Trade Logger

The paper runner appends accepted synthetic trade records to CSV and prints status and trade dictionaries to the console. Although [`get_env_config`](../src/config_loader.py) reads `LOG_LEVEL` into its `log_level` setting, the current paper and live entry points use direct print calls and do not apply that level. Treat configurable log filtering and structured redaction as future integration work; keep maintenance output local.

Public demo logs must contain fake or paper trading data only.
