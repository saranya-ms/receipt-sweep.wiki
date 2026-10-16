# Installing uv

`uv` is a fast Python package manager and runner from Astral. Receipt Sweep's plugin install path uses its `uvx` command to launch the MCP server, so you need `uv` on your system **once**. After that you never have to think about it again.

> You only need `uv` for the **plugin** install path. The `install.sh` / `install.ps1` scripts for Claude Desktop do not require it.

## Install

Pick the line for your operating system. The official instructions live at <https://docs.astral.sh/uv/getting-started/installation/>.

### macOS / Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Windows

Run this in **PowerShell**:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## Alternative install methods

If you already use a package manager, any of these also work:

| Method | Command |
|---|---|
| **Homebrew** (macOS/Linux) | `brew install uv` |
| **winget** (Windows) | `winget install --id=astral-sh.uv -e` |
| **Scoop** (Windows) | `scoop install main/uv` |
| **pip** (any OS, needs Python) | `pip install uv` |
| **pipx** (any OS) | `pipx install uv` |

## Verify it worked

Open a **new** terminal window (so your PATH refreshes) and run:

```bash
uv --version
```

You should see a version number such as `uv 0.5.x`. If you do, you're ready to install the plugin.

## Troubleshooting

- **`uv: command not found` right after installing** — close your terminal and open a new one, or restart Claude Desktop / Claude Code, so the updated PATH takes effect.
- **Windows "running scripts is disabled"** — the `-ExecutionPolicy ByPass` in the command above handles this for that one install run; it doesn't change your system-wide policy.
- **Corporate machine without install rights** — use the `pip install uv` method inside a Python environment you already control.

## Next step

With `uv` installed, continue to the [Quick start](Home) and run the two `/plugin` commands.
