# ⚠️ Risk Disclaimer

This project is for educational and portfolio purposes only.

It is not financial advice, investment advice, trading advice, or a recommendation to buy or sell any asset.

---

## Trading Risk

Cryptocurrency trading is risky.

You can lose money because of:

- market volatility;
- sudden price movements;
- liquidation risk;
- exchange downtime;
- API errors;
- network delays;
- code bugs;
- incorrect configuration;
- excessive leverage;
- poor strategy design.

---

## Automated Trading Risk

Automated trading can amplify mistakes.

A trading bot can:

- open orders faster than a human can react;
- repeat a bad decision many times;
- trade during abnormal market conditions;
- fail if API responses change;
- lose money due to a small configuration error.

---

## Recommended Safety Rules

The checked-in [paper example](../examples/sample_output.md) uses synthetic prices and a fixed favorable exit-price calculation; the CSV omits exchange fills, fees, slippage, and liquidation. The live entry point is only a configuration guard. The [risk manager](../src/risk_manager.py) checks the accumulated in-memory P&L before accepting a new signal; it does not persist that state across restarts, implement a daily reset, or calculate the prospective loss of an order. The following items are future safety acceptance criteria for an actual exchange adapter, not proof that the current demo supports or is ready for live trading.

Start with:

1. Paper trading only.
2. Small demo position sizes.
3. Testnet before mainnet.
4. No leverage unless fully understood.
5. Strict daily loss limits.
6. Manual monitoring.
7. Logs reviewed after every session.
8. Reconcile current balances, positions, and open orders before enabling live order submission.

---

## No Profit Guarantee

This repository does not guarantee profit.

Past performance, demo results, paper trading results, or backtest results do not guarantee future performance.
