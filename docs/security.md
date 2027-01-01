# 🔐 Security Notes

This repository is a public-safe demo / portfolio version of a trading bot.

It must never contain real exchange credentials, account data, balances, private trading logs, or wallet information.

---

## 🚫 Never Commit

Do not commit:

- Bybit API key
- Bybit API secret
- real `.env` files
- real account IDs
- real balances
- real wallet data
- real order IDs
- real position IDs
- real trade logs
- private strategy parameters that should not be public
- production server IPs
- private webhook URLs

---

## ✅ Safe Public Placeholders

Use placeholders like:

```text
DEMO_BYBIT_API_KEY
DEMO_BYBIT_API_SECRET
BYBIT_TESTNET=true
TRADING_MODE=paper
CHANGE_ME_LOCALLY
```

---

## ✅ Safe Public Data

Safe to publish:

- paper trading demo logs;
- fake trade examples;
- example symbol config;
- risk management documentation;
- screenshots of synthetic demo output after checking all visible account identifiers;
- testnet screenshots only after separately reviewing account labels, identifiers, private session details, and balances.

The paper runner appends to `data/paper_trades_demo.csv` by default. For local checks, select a fresh `TRADE_LOG_PATH` outside the repository as shown in the [sample output](../examples/sample_output.md). The ignore rules cover specific private filenames, not every possible CSV or configuration name. In particular, `data/paper_trades_demo.csv` is already tracked; ignoring a path later would not prevent its staged changes. Before committing, inspect `git diff --cached --name-only` and check `git status --short` for unintended demo-log changes. Keep raw diagnostic captures in local ignored paths such as `exchange-response-captures/` and never publish them without independent sanitization.

---

## Live Entry Point Boundaries

The checked-in [live entry point](../src/multi_live_bot_ws.py) checks the selected mode, both confirmation flags and the presence of credential variables. It does not authenticate with the exchange, verify credential permissions, or contain order submission code. Keep local maintenance checks offline, with live confirmation disabled and no real credentials; passing a configuration check is not evidence that an exchange connection is ready.

---

## 🧪 Before Making Repository Public

Search for:

```text
api_key
api_secret
secret
password
token
bybit
balance
wallet
account
order_id
position_id
private
.env
```

Also manually inspect all screenshots before uploading them.

Check screenshots for account labels, order identifiers, browser profiles, and notification previews in addition to visible balances.

Confirm screenshots do not reveal API permission scopes or key labels that could expose account configuration details.

Review demo log excerpts for exchange-generated identifiers before copying them into documentation or screenshots.

Confirm public log examples omit request signatures, timestamps tied to private sessions, and exchange-generated account metadata.

Confirm example risk-configuration snapshots use synthetic balances, position sizes, and order identifiers before publication.

Confirm any exported session summary is sanitized independently before it is attached to a portfolio release.

Delete local unsanitized session exports after review instead of keeping them beside portfolio artifacts.

---

## 🧯 If a Secret Was Committed

If a real API key or secret was committed:

1. Revoke it immediately in Bybit.
2. Create a new API key locally.
3. Remove the secret from repository files.
4. Treat the old key as compromised.

Deleting the file from GitHub is not enough if the key was already committed.
