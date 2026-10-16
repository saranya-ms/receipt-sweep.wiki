# How Receipt Sweep Works

A plain-English guide to what Receipt Sweep is, how the plugin differs from the older script setup, and what it needs to run.

## The old way vs. the plugin

**The script approach** (the `install.sh` / `install.ps1` scripts) is a bit of a "developer" setup:

- You clone the repository from GitHub (a `git` command).
- You run an install script that checks for Python, creates a virtual environment, installs the package, and edits Claude Desktop's config file.
- Several moving parts — and if any step fails, you're reading error messages.

**The plugin approach** collapses all of that into two typed commands inside Claude:

```
/plugin marketplace add saranya-ms/receipt-sweep
/plugin install receipt-sweep@receipt-sweep
```

That single action installs **both** pieces at once — the MCP server *and* the skill (the instructions that teach Claude how to run a receipt sweep) — and wires them together automatically. No cloning, no editing config files, no virtual environment to manage.

**The advantage:** it's the difference between "install software like a programmer" and "add a feature like installing a browser extension." Same underlying code, far less setup friction, and because it's one bundle, the server and the skill can't drift out of sync.

## Can a non-coder use it?

Largely yes, with two small notes:

- The two `/plugin` commands are copy-paste — no coding knowledge needed.
- The one technical prerequisite is having a tool called **`uv`** installed (see **[Installing uv](Installing-uv)**). That's a one-time install.
- You also need an **App Password** from your email provider — the plugin walks you through getting one.

After install, the whole interaction is natural language: *"Sweep my email for receipts."* Claude asks which provider, asks for the App Password, asks a date range, and produces the spreadsheet and dashboard. No code at any point.

## What the MCP server is and why it matters

Claude, on its own, **cannot reach into your email inbox** — it has no hands. The **MCP server is those hands.** MCP (Model Context Protocol) is a standard way to give an AI a set of tools it can call.

This server exposes 8 specific tools — `connect_email`, `search_emails`, `read_email`, `save_attachment`, and others. When you say "sweep my email," Claude calls these tools:

1. **It connects** to your inbox over IMAP (the standard email-reading protocol) using your App Password.
2. **It searches** folders for receipt-like emails.
3. **It reads** each one and pulls out the store, date, amount, and category.
4. **It builds** the Excel spreadsheet and the offline HTML dashboard.

So the significance: the MCP server is the **bridge between the AI and your actual email.** The AI does the thinking (what counts as a receipt, which category it belongs to); the server does the fetching.

## Where it runs and what's needed

**Where it runs: entirely on your own computer.** This is the key privacy point. Your emails flow *your email provider → your computer → Claude*. They never pass through the author's servers or any third party. The server opens your mailbox **read-only** — it cannot delete, move, or change any email.

**What your system needs:**

| Requirement | Why |
|---|---|
| **Python 3.10 or newer** | The server is written in Python. |
| **[`uv`](Installing-uv)** on your PATH | The plugin launches the server with the `uvx` command. This is the main one-time install. |
| **Claude Desktop or Claude Code** | The app the plugin plugs into. |
| **An email account with IMAP enabled** + an **App Password** | How the server signs in. The App Password is a special, revocable password you generate in your email's security settings — not your normal login password. |

Credentials are held in memory only for the session and are never written to disk, so nothing lingers after you close it.

## A note on the two install paths

- **Plugin (recommended):** the two `/plugin` commands above. Needs `uv`.
- **Install script (Claude Desktop):** clone the repo and run `install.sh` (macOS/Linux) or `install.ps1` (Windows). Needs Python and `git`, but not `uv`.

Both end up running the same local MCP server. The plugin path is simply the lowest-friction one.
