# Product Overview

## Purpose

This project demonstrates how to design a cryptocurrency trading bot with a strong emphasis on safety, observability, and controlled execution rather than on profit claims.

The system is structured around separate layers for market data, strategy logic, risk management, order execution, and trade logging.

## Main Use Cases

### 1. Paper Trading

```text
Fixed synthetic prices
        ↓
demo strategy signal
        ↓
in-memory risk validation
        ↓
simulated entry and exit
        ↓
CSV trade log and terminal output
```

The current paper skeleton illustrates strategy and risk-control flow without connecting to an exchange. Its fixed favorable exit-price calculation is not a backtest or performance result.

### 2. Planned Live Trading

```text
validated strategy signal
        ↓
risk manager approval
        ↓
live executor
        ↓
exchange response
        ↓
logging and alerting
```

This is a future architecture. The checked-in live entry point validates local settings but has no order execution adapter; enabling its flags does not place orders.

## Core Modules

Current demo modules:

- multi-symbol configuration;
- deterministic demo strategy;
- in-memory risk manager;
- offline paper simulation;
- CSV trade logging and terminal output;
- live-mode configuration guard.

Planned integrations: WebSocket market data, exchange order execution, persistent risk state, and Telegram alerts.

## Risk Controls

Recommended controls include:

- maximum position size;
- maximum number of simultaneous positions;
- stop-loss rules;
- daily loss limit;
- symbol allowlist;
- cooldown after repeated errors;
- paper mode as the default;
- explicit live-mode confirmation.

The [paper runner](../src/multi_paper_bot_ws.py) closes each allowed synthetic trade immediately and never calls `register_open_position`. It also creates a fresh risk manager on each run. Its successful output is therefore not a test of concurrent position tracking or cumulative losses across restarts; those require separate synthetic risk-manager tests.

## Portfolio Value

The repository demonstrates:

- Python project architecture;
- synthetic market-data processing;
- configuration-driven automation;
- separation of strategy and execution;
- risk-aware system design;
- local CSV logging and terminal diagnostics (continuous monitoring and alerting remain planned);
- separation of local credential configuration from the checked-in demo (the live guard is not an exchange authentication test).

## Next Development Steps

1. add automated unit tests for risk rules;
2. add backtesting with reproducible datasets;
3. add structured event logging;
4. add idempotent order handling;
5. add metrics for latency, errors, and strategy activity;
6. add a safer release checklist for live mode.

## Disclaimer

This repository is for educational and portfolio purposes only. It does not provide financial advice and does not guarantee profit.
