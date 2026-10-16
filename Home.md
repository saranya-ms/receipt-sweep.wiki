# Receipt Sweep Wiki

**Receipt Sweep** connects to your email inbox, finds receipts and invoices, and builds a categorized spending spreadsheet and an offline HTML dashboard — all powered by Claude.

Everything runs **on your own machine**, in **read-only** mode. Your email never passes through anyone else's servers.

## Pages

- **[How Receipt Sweep Works](How-Receipt-Sweep-Works)** — plain-language explanation of the plugin, the MCP server, where it runs, and what you need.
- **[Installing uv](Installing-uv)** — the one-time setup of `uv`, required for the plugin install path.

## Quick start

Once [`uv`](Installing-uv) is installed, run these two commands inside Claude Code:

```
/plugin marketplace add saranya-ms/receipt-sweep
/plugin install receipt-sweep@receipt-sweep
```

Then start a new session and say: **"Sweep my email for receipts."**

See the [README](https://github.com/saranya-ms/receipt-sweep#readme) for the full tool list, supported providers, and privacy details.
