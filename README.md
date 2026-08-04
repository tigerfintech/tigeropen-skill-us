# TradeUP OpenAPI Skill for AI Coding Tools

> Built on the [Agent Skills](https://agentskills.io) open standard. Compatible with Claude Code, Cursor, Gemini CLI, GitHub Copilot, VS Code, OpenAI Codex, OpenClaw, and 40+ other AI tools.

> ⚠️ Please read the [Risk Disclosure and Disclaimer](./DISCLAIMER.md) before using this plugin.

---

## Introduction

This repository contains AI skill plugins for the **TradeUP OpenAPI** (US market), supporting both the **Python SDK** and the **Java SDK**. Once imported, AI coding tools (Claude Code, Cursor, etc.) can help you query U.S. market data, place equity and options orders, manage accounts, and more through natural language.

**Scope:**

| Market | Stocks / ETFs | Options | Futures | Funds | Crypto | Warrants |
|--------|---------------|---------|---------|-------|--------|----------|
| US     | ✅ (incl. fractional, Live) | ✅ | – | – | – | – |

For Hong Kong, Singapore, Australia, China A-shares, futures, funds, crypto, or warrants, use the global [tigeropen-skill](https://github.com/tigerfintech/tigeropen-skill) instead.

---

## Install

```bash
npx skills add tigerfintech/tigeropen-skill-us
```

One command installs both skills. The CLI auto-detects your installed AI coding tools and guides you through scope selection (project / global) and which skills to install (Python / Java / all).

```bash
# List available skills
npx skills add tigerfintech/tigeropen-skill-us --list

# Install Python SDK skill only
npx skills add tigerfintech/tigeropen-skill-us --skill tigeropen

# Install Java SDK skill only
npx skills add tigerfintech/tigeropen-skill-us --skill tigeropen-java

# Install for a specific agent
npx skills add tigerfintech/tigeropen-skill-us -a claude-code

# Install globally (available across all projects)
npx skills add tigerfintech/tigeropen-skill-us -g

# Install all skills to all agents
npx skills add tigerfintech/tigeropen-skill-us --all
```

<details>
<summary>Alternative installation methods</summary>

#### Load locally via --plugin-dir (Claude Code)

```bash
git clone https://github.com/tigerfintech/tigeropen-skill-us.git ~/tigeropen-skill-us
claude --plugin-dir ~/tigeropen-skill-us
```

#### Manual copy to skills directory

```bash
# Global (all projects)
git clone https://github.com/tigerfintech/tigeropen-skill-us.git /tmp/tigeropen-skill-us
cp -r /tmp/tigeropen-skill-us/skills/tigeropen ~/.claude/skills/       # Python
cp -r /tmp/tigeropen-skill-us/skills/tigeropen-java ~/.claude/skills/  # Java
rm -rf /tmp/tigeropen-skill-us

# Project-specific
mkdir -p .claude/skills
cp -r /tmp/tigeropen-skill-us/skills/tigeropen .claude/skills/
cp -r /tmp/tigeropen-skill-us/skills/tigeropen-java .claude/skills/
```

</details>

---

## Included Skills

### tigeropen — Python SDK

| Module | Coverage |
|--------|----------|
| [quickstart](skills/tigeropen/references/quickstart.md) | SDK install, configuration (`license=TBUS`, PKCS#1), client setup, enums, objects, error codes, FAQ |
| [quote](skills/tigeropen/references/quote.md) | Market status, calendar, real-time quotes, K-lines, depth, ticks, intraday, capital flow, hot rank |
| [option](skills/tigeropen/references/option.md) | Option expirations, chains, briefs, depth, ticks, K-lines (Greeks included) |
| [scanner](skills/tigeropen/references/scanner.md) | Stock screener with StockField / AccumulateField / FinancialField / MultiTagField filters |
| [trade](skills/tigeropen/references/trade.md) | Place / modify / cancel orders, contracts, order queries, accounts (assets, positions, transferable funds) |
| [push](skills/tigeropen/references/push.md) | Real-time WebSocket push (quotes, depth, ticks, options, top movers, asset / position / order / transaction) |
| [cli](skills/tigeropen/references/cli.md) | Command-line tool: config, quote, trade, account, push commands |
| [mcp](skills/tigeropen/references/mcp.md) | MCP server for Cursor / Claude Code / Trae integration |

### tigeropen-java — Java SDK

| Module | Coverage |
|--------|----------|
| [quickstart](skills/tigeropen-java/references/quickstart.md) | Maven dependency (`io.github.tigerbrokers:openapi-java-sdk`), config (`license=TBUS`, PKCS#8), client setup |
| [quote](skills/tigeropen-java/references/quote.md) | Stock market data via `TigerHttpClient` and `MethodName` request enums |
| [option](skills/tigeropen-java/references/option.md) | Option chains, ticks, K-lines, plus Java-only option indicator (Greeks) calculation |
| [scanner](skills/tigeropen-java/references/scanner.md) | Stock screener |
| [trade](skills/tigeropen-java/references/trade.md) | Place / preview / modify / cancel orders, contract queries, order info |
| [push](skills/tigeropen-java/references/push.md) | Real-time push via `WebSocketClient` and `ApiComposeCallback` (incl. minute K-line subscription) |
| [account](skills/tigeropen-java/references/account.md) | Accounts, positions, prime/paper assets, asset history analysis, transferable funds, deposit/withdrawal records |

---

## Usage Examples

After installing, talk to your AI coding tool in natural language:

```
> Get real-time quotes for AAPL and TSLA

> Buy 100 shares of AAPL with a limit order at $150 (paper account)

> Fetch SPY daily K-lines for the last 30 days and plot it

> Show my prime account assets and current positions

> Get AAPL option chain expiring next month, filter delta 0.3-0.7

> Subscribe to real-time quotes for AAPL, NVDA, and MSFT

> Place a fractional share order for $200 of TSLA
```

---

## Prerequisites

1. **Python SDK**: `pip install tigeropen` (Python 3.4+)
2. **Java SDK**: Maven dependency `io.github.tigerbrokers:openapi-java-sdk:2.4.3` (JDK 1.7+, 1.8+ recommended)
3. A funded TradeUP account with OpenAPI access ([Developer Platform](https://developer.tradeup.com/))
4. Have your `tiger_id`, RSA private key, `account`, and `license=TBUS` ready
5. Save the `tiger_openapi_config.properties` file in a secure local path

---

## Repository Structure

```
tigeropen-skill-us/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── tigeropen/                       # Python SDK skill
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── quickstart.md
│   │       ├── quote.md
│   │       ├── option.md
│   │       ├── scanner.md
│   │       ├── trade.md
│   │       ├── push.md
│   │       ├── cli.md
│   │       └── mcp.md
│   └── tigeropen-java/                  # Java SDK skill
│       ├── SKILL.md
│       └── references/
│           ├── quickstart.md
│           ├── quote.md
│           ├── option.md
│           ├── scanner.md
│           ├── trade.md
│           ├── push.md
│           └── account.md
├── README.md
└── DISCLAIMER.md
```

---

## Documentation Links

- TradeUP OpenAPI docs: <https://docs.tradeup.com/>
- Developer Platform: <https://developer.tradeup.com/>
- Python SDK GitHub: <https://github.com/tigerfintech/openapi-python-sdk>
- Java SDK GitHub: <https://github.com/tigerbrokers/openapi-java-sdk>
- Support: <service@tradeup.com>
