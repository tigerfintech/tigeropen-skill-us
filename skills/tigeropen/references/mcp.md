# TradeUP OpenAPI — MCP Server (Python, US Market)

> Reference for `tigermcp` — exposing the TradeUP OpenAPI as MCP (Model Context Protocol) tools for AI editors like Cursor, Claude Code, Kiro, and Trae.
>
> Source docs: <https://tradeupopenapi.readme.io/docs/mcp-usage-instructions>

## What This Provides

`tigermcp` runs a local MCP server backed by the `tigeropen` Python SDK. AI editors that speak MCP can call market-data and trading tools by name, e.g.:

- "Get real-time quotes for AAPL and TSLA"
- "Place a limit order for 100 SPY at $400 (paper)"
- "Show option chain for AAPL expiring next month"

It is the same code-path as the SDK; you just don't have to write Python.

---

## Prerequisites

1. A TradeUP OpenAPI account with `tiger_id`, private key, and `license=TBUS`. See [quickstart.md](quickstart.md#prerequisites).
2. `uv` installed (recommended runner — `uvx` runs `tigermcp` in an isolated env).

### Install `uv`

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell as admin)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

`uv` is documented at <https://docs.astral.sh/uv/>.

---

## Run Standalone

```bash
uvx --python 3.13 tigermcp
```

Or with `pip`:

```bash
pip install tigermcp
tigermcp
```

---

## Environment Variables

Provide credentials via env vars (or `TIGEROPEN_PROPS_PATH` pointing at a config directory):

```bash
export TIGEROPEN_TIGER_ID="your_tiger_id"
export TIGEROPEN_PRIVATE_KEY="your_private_key_or_pem_path"
export TIGEROPEN_ACCOUNT="your_account_id"
# Or:
# export TIGEROPEN_PROPS_PATH="/path/to/config/"

# Recommended for safety: read-only mode disables trading tools
export TIGERMCP_READONLY=true

# Optional: debug logging
export TIGERMCP_DEBUG=true
```

> **Strongly consider running with `TIGERMCP_READONLY=true`.** When read-only is on, all trading-mutation tools (place / modify / cancel order, fund transfer) are disabled. Quote, account, and position queries still work. Turn it off only after you fully understand and accept the risk that a misinterpreted natural-language request may place a real order.

---

## AI Editor Integration

Find the MCP server entry in your editor (Cursor, Claude Code, Kiro, Trae, etc.), choose **Manual Configuration**, and paste one of the snippets below.

### Individual Clients

Replace `your tiger id`, `your private key`, and `your account id` with your actual values. Set `TIGERMCP_READONLY` to `true` for safety, or `false` to allow trading.

```json
{
  "mcpServers": {
    "tigermcp": {
      "command": "uvx",
      "args": ["--python", "3.13", "tigermcp"],
      "env": {
        "TIGEROPEN_TIGER_ID": "your tiger id",
        "TIGEROPEN_PRIVATE_KEY": "your private key",
        "TIGEROPEN_ACCOUNT": "your account id",
        "TIGERMCP_READONLY": true
      }
    }
  }
}
```

### Institutional Clients

Includes `TIGEROPEN_SECRET_KEY` for institutional auth.

```json
{
  "mcpServers": {
    "tigermcp": {
      "command": "uvx",
      "args": ["--python", "3.13", "tigermcp"],
      "env": {
        "TIGEROPEN_TIGER_ID": "your tiger id",
        "TIGEROPEN_PRIVATE_KEY": "your private key",
        "TIGEROPEN_SECRET_KEY": "your secret key",
        "TIGEROPEN_ACCOUNT": "your account id",
        "TIGERMCP_READONLY": true
      }
    }
  }
}
```

### Using `TIGEROPEN_PROPS_PATH` Instead

```json
{
  "mcpServers": {
    "tigermcp": {
      "command": "uvx",
      "args": ["--python", "3.13", "tigermcp"],
      "env": {
        "TIGEROPEN_PROPS_PATH": "/Users/you/.tigeropen/",
        "TIGERMCP_READONLY": true
      }
    }
  }
}
```

This avoids inlining secrets into editor config files.

---

## Troubleshooting

### macOS 12 or earlier — `realpath: command not found`

Older macOS systems are missing `realpath`. Install Homebrew (if missing) and `coreutils`:

```bash
# Install Homebrew if not present
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install coreutils (provides realpath)
brew install coreutils
```

Re-run `tigermcp` afterward.

### "Permission denied" on quote tools

Quote permissions are independent of the TradeUP app. Verify with `quote_client.get_quote_permission()` (see [quickstart.md](quickstart.md#quote-permissions)). If you don't yet hold the required permission, contact <service@tradeup.com>.

### MCP tools don't appear in the editor

1. Check the editor logs for MCP server startup output.
2. Try running `uvx --python 3.13 tigermcp` manually in a terminal — it should start cleanly and idle waiting for stdio JSON-RPC.
3. Ensure the editor has reloaded its MCP config after edits.

---

## Disclaimer

> TIGER MCP serves solely as a tool connecting AI with the TradeUP API for users. The actual output depends on the characteristics of the AI tools and the capabilities of the connected large language models (LLMs). Differences in capabilities of reasoning, classification, and data processing, as well as platform-specific limitations, may affect the accuracy and completeness of the results. Specific risks include, but are not limited to, time misunderstandings, data analysis errors, information truncation or omissions, and tool invocation failures.
>
> All investment decisions or other actions made through the use of TIGER MCP are subject to the independent assessment and judgment of the API users, who are expected to possess the necessary knowledge and perform appropriate security and access management. The TradeUP API user shall be solely responsible for all associated risks and liabilities. We make no warranties for the accuracy, completeness, reliability, or timeliness of the output results from relevant AI tools and LLMs, and we assume no responsibilities for any legal liabilities, economic losses, or tax issues arising therefrom.
