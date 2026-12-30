# Maintenance Checks

The current [paper demo](product-overview.md#1-paper-trading) runs against fixed synthetic prices and has no exchange connection. Validate its local configuration and output first; reconnects, authenticated requests, persistence and exchange-order cleanup below are future integration checks, not actions required by the offline runner. Do not connect a real account to satisfy this list.

- Confirm all configured services use the intended test environment.
- Review enabled symbols and documented safety limits.
- Verify reconnects restore state without duplicate actions.
- Ensure example logs and screenshots contain no private identifiers or secrets.
- Confirm startup fails safely when required market metadata is unavailable.
- Verify system clock drift is detected before authenticated requests are enabled.
- Confirm a controlled shutdown persists only the minimum state needed for a safe restart.
- Recheck configured order limits after any symbol or account-mode change.
- Validate the configuration file before startup and reject unknown or misspelled keys.
- Confirm paper mode is the documented default for fresh local setups.
- Review and clear stale test orders before starting a new paper session.
- Confirm dry-run output clearly identifies the selected environment before any order logic starts.
- Verify paper-mode state files cannot be reused automatically by a live-mode session.
