# Public Demo Notes

Use this note when preparing a public demo of the repository.

## Demo Goals

- Start with the [static paper-mode output example](../examples/sample_output.md). Label the values as illustrative rather than measured performance, and keep actual orders, balances, and live account activity out of the public demo.
- Explain the risk notes clearly.
- Keep setup steps easy to repeat.
- Use demo values only.
- Keep live mode separate from the main demo. The [live entry point](../src/multi_live_bot_ws.py) checks local flags and whether credential strings are present, then prints a warning; it does not authenticate to Bybit or submit orders. A confirmation message is not evidence of live connectivity or exchange-side protections. Do not enable live flags or supply real credentials for a portfolio walkthrough.

## Before Sharing

- Check that the README is current.
- Check that examples do not show account data.
- Check that screenshots are safe.
- Check that the risk disclaimer is visible.
