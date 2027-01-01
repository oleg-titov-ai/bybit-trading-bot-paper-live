# Maintenance checklist

## Current offline demo checks

Verify paper mode is the default, symbol configuration is intentional, and published logs contain no account identifiers.

Run the [offline paper smoke test](../examples/sample_output.md) after dependency updates using a fresh temporary CSV path. Compare the expected synthetic symbols, order sizes and output columns; exchange quantity precision and rate-limit handling are separate future integration checks because the current runner does not submit network requests.

The [current live guard](../src/multi_live_bot_ws.py) rejects missing or empty credential variables but does not recognize non-empty placeholder values or authenticate them. Rejecting placeholders and invalid credentials remains a future integration requirement; do not treat a successful local guard check as exchange readiness.

## Future exchange integration checks

These are pending implementation and acceptance criteria; the current live entry point does not submit orders and the paper runner does not restore risk state.

After a controlled shutdown, confirm open-position state and the last processed timestamp are persisted before restarting.

Confirm the host clock is synchronized before testing timestamp-sensitive exchange requests.

Verify stale market data is rejected before order calculations so delayed feeds cannot trigger unintended decisions.

Confirm paper and live modes use separate state files or databases so test positions cannot leak into a live session.

Validate the resolved configuration in a dry run before live mode, showing symbols and limits while redacting all credentials.

Review one recent log sample to confirm API keys, signatures, and account identifiers are consistently redacted.

Confirm controlled shutdown logs clearly state whether state persistence completed successfully before the process exits.

Verify paper-mode startup rejects unsupported symbols before any market-data subscription is opened.

Confirm reconnect logic restores subscriptions without submitting duplicate orders from replayed events.

Verify configured quantity and price precision match current exchange metadata before enabling order submission.