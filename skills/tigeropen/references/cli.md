# TradeUP OpenAPI — CLI Tool (Python, US Market)

> Reference for the `tigeropen` command-line tool. Manage configuration, query U.S. market data, place orders, and stream real-time data — all without writing Python code.
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Overview

`tigeropen` is a click-based CLI bundled with the `tigeropen` Python SDK. After install, `tigeropen` is on your PATH.

- Entry point: `tigeropen`
- Install:
  - macOS / Linux: `curl -fsSL https://raw.githubusercontent.com/tigerfintech/openapi-python-sdk/master/install.sh | sh`
  - Windows (PowerShell): `irm https://raw.githubusercontent.com/tigerfintech/openapi-python-sdk/master/install.ps1 | iex`
  - pip: `pip install tigeropen`
- Python: 3.4 - 3.14

This CLI scope is the U.S. market only (stocks, ETFs, options). Other markets (HK, CN, SG, AU) and non-equity products (futures, funds, crypto, warrants) are not in scope for the TradeUP US license.

---

## Configuration

### Initialize

```bash
# Interactive setup — prompts for tiger_id, account, private_key, license=TBUS
tigeropen config init
```

The config file is saved to `~/.tigeropen/tiger_openapi_config.properties` by default.

### Show / Set / Path

```bash
# Show current config (private key masked)
tigeropen config show

# Set a single value
tigeropen config set tiger_id your_tiger_id
tigeropen config set account your_account
tigeropen config set license TBUS

# Show the path to the active config
tigeropen config path
```

### Specify a Config Directory

```bash
# Use --config-path or -c to point at a specific directory (global option)
tigeropen -c /path/to/config/ quote briefs AAPL
```

---

## Global Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--config-path` | `-c` | Config file directory | `~/.tigeropen/` |
| `--format` | `-f` | Output format: `table` / `json` / `csv` | `table` |
| `--language` | `-l` | Language: `en_US` / `zh_CN` / `zh_TW` | `en_US` |
| `--verbose` | `-v` | Enable debug logging | `false` |

### Output Format Examples

```bash
# Table output (default)
tigeropen quote briefs AAPL

# JSON
tigeropen -f json quote briefs AAPL

# CSV
tigeropen --format csv quote bars AAPL --limit 5
```

---

## Version

```bash
tigeropen version
```

---

## Quote Commands

### Real-time Quotes

```bash
tigeropen quote briefs AAPL TSLA GOOG

# Include pre / after-hours
tigeropen quote briefs AAPL --hour-trading
```

### K-line / Bars

```bash
# Daily bars
tigeropen quote bars AAPL

# Specify period and limit
tigeropen quote bars AAPL --period 5min --limit 20

# Time range
tigeropen quote bars AAPL --begin-time 2025-01-01 --end-time 2025-03-01

# Available periods: day, week, month, year, 1min, 3min, 5min, 10min, 15min, 30min, 60min
```

### Intraday Timeline

```bash
# Today's timeline
tigeropen quote timeline AAPL

# Specific date
tigeropen quote timeline AAPL --date 2025-03-20
```

### Trade Ticks

```bash
tigeropen quote ticks AAPL
tigeropen quote ticks AAPL --limit 50
tigeropen quote ticks AAPL --begin-index 0 --end-index 100
```

### Order-book Depth

```bash
# --market US is required (only US is in scope here)
tigeropen quote depth AAPL --market US
```

### Market Status

```bash
# All markets (US only for this license)
tigeropen quote market-status

# Specific market
tigeropen quote market-status --market US
```

### Symbol List

```bash
tigeropen quote symbols --market US
```

---

## Option Commands

```bash
# Expirations
tigeropen quote option expirations AAPL

# Option chain (symbol + expiry)
tigeropen quote option chain AAPL 2025-06-19

# Option quotes by identifier
tigeropen quote option briefs "AAPL  250619C00150000"

# Option K-lines
tigeropen quote option bars "AAPL  250619C00150000" --period day --limit 10
```

> Option identifier format: `SYMBOL  YYMMDDCSSSSSSSS` (`C` = Call, `P` = Put, `S` = Strike × 1000, zero-padded). Underlying is space-padded to 6 chars.

---

## Capital Flow

```bash
tigeropen quote capital flow AAPL --market US --period day
# Available period values: intraday, day, week, month
```

### Capital Distribution

```bash
tigeropen quote capital distribution AAPL --market US
```

---

## Trade Commands

### Order Management

```bash
# List orders
tigeropen trade order list

# Filter by status
tigeropen trade order list --status Filled
tigeropen trade order list --status Submitted

# Filter by symbol
tigeropen trade order list --symbol AAPL

# Limit results
tigeropen trade order list --limit 20

# Order detail
tigeropen trade order get 12345678
```

### Place Order

```bash
# Default: confirmation prompt
tigeropen trade order place --symbol AAPL --action BUY \
    --quantity 100 --limit-price 150

# Skip confirmation
tigeropen trade order place --symbol AAPL --action BUY \
    --quantity 100 --limit-price 150 -y
```

> **Live orders are real money.** Default `-y` is **off** for a reason — keep the confirmation prompt for live accounts. Skip only on paper accounts after verifying parameters.

Common options:

| Option | Description |
|--------|-------------|
| `--symbol` | Stock or option symbol (required) |
| `--action` | `BUY` or `SELL` (required) |
| `--quantity` | Quantity (required) |
| `--order-type` | `LMT` / `MKT` / `STP` / `STP_LMT` (default: `LMT`) |
| `--limit-price` | Limit price (LMT, STP_LMT) |
| `--aux-price` | Stop trigger (STP, STP_LMT) |
| `--sec-type` | `STK` (default) or `OPT` |
| `--outside-rth` | Allow extended hours (LMT only) |
| `--time-in-force` | `DAY` (default) or `GTC` |

### Modify Order

```bash
# Modify limit price
tigeropen trade order modify 12345678 --limit-price 155

# Modify quantity
tigeropen trade order modify 12345678 --quantity 200

# Modify aux (stop trigger)
tigeropen trade order modify 12345678 --aux-price 140

# Skip confirmation
tigeropen trade order modify 12345678 --limit-price 155 -y
```

### Cancel Order

```bash
tigeropen trade order cancel 12345678
tigeropen trade order cancel 12345678 -y
```

---

## Position Commands

```bash
# All stock positions
tigeropen trade position list

# By security type
tigeropen trade position list --sec-type OPT

# By symbol
tigeropen trade position list --symbol AAPL
```

`--sec-type` values: `STK`, `OPT`.

---

## Transaction Records

```bash
tigeropen trade transaction list

# Filter by symbol
tigeropen trade transaction list --symbol AAPL

# Filter by time range
tigeropen trade transaction list --start-time 2025-01-01 --end-time 2025-03-31

# Limit results
tigeropen trade transaction list --limit 50
```

---

## Account Commands

```bash
# Account info
tigeropen account info

# Asset summary
tigeropen account assets

# By currency
tigeropen account assets --currency USD
```

---

## Push Commands (Real-time Streaming)

Push commands open a WebSocket and stream until `Ctrl+C`.

```bash
# Real-time quote streaming
tigeropen push quote AAPL TSLA

# Order updates
tigeropen push order

# Position updates
tigeropen push position

# Asset updates
tigeropen push asset
```

> Only one push connection per `tiger_id` — a new connection kicks the old one.

---

## Command Reference

```
tigeropen [global options]
├── version                             # SDK version
├── config                              # Configuration
│   ├── init                            # Interactive setup
│   ├── show                            # Show config (masked)
│   ├── set <KEY> <VALUE>               # Set config value
│   └── path                            # Config path
├── quote                               # Market data
│   ├── briefs <SYMBOLS...>             # Real-time quotes
│   ├── bars <SYMBOLS...>               # K-line / candlestick
│   ├── timeline <SYMBOLS...>           # Intraday timeline
│   ├── ticks <SYMBOLS...>              # Trade ticks
│   ├── depth <SYMBOLS...>              # Order-book depth
│   ├── market-status                   # Market status
│   ├── symbols                         # Symbol list
│   ├── option                          # Options
│   │   ├── expirations <SYMBOL>        # Expiration dates
│   │   ├── chain <SYMBOL> <EXPIRY>     # Option chain
│   │   ├── briefs <IDENTIFIERS...>     # Option quotes
│   │   └── bars <IDENTIFIERS...>       # Option K-lines
│   └── capital                         # Capital flow
│       ├── flow <SYMBOL>               # Capital flow
│       └── distribution <SYMBOL>       # Capital distribution
├── trade                               # Trading
│   ├── order                           # Orders
│   │   ├── list                        # List orders
│   │   ├── get <ORDER_ID>              # Order detail
│   │   ├── place                       # Place order
│   │   ├── modify <ORDER_ID>           # Modify order
│   │   └── cancel <ORDER_ID>           # Cancel order
│   ├── position                        # Positions
│   │   └── list                        # Position list
│   └── transaction                     # Transactions
│       └── list                        # Transaction list
├── account                             # Account
│   ├── info                            # Account info
│   └── assets                          # Asset summary
└── push                                # Streaming
    ├── quote <SYMBOLS...>              # Quote streaming
    ├── order                           # Order streaming
    ├── position                        # Position streaming
    └── asset                           # Asset streaming
```

---

## Common Workflows

### Quick Quote Check

```bash
tigeropen quote briefs AAPL TSLA SPY --format json
```

### Position P&L Snapshot

```bash
tigeropen trade position list --format table
tigeropen account assets
```

### Full Order Workflow

```bash
# 1. Check current price
tigeropen quote briefs AAPL

# 2. Place limit order (with confirmation)
tigeropen trade order place --symbol AAPL --action BUY \
    --quantity 100 --limit-price 150

# 3. Watch order status
tigeropen trade order list --symbol AAPL --status Submitted

# 4. Cancel if needed
tigeropen trade order cancel <ORDER_ID>
```

### Export Data

```bash
# Export bars to CSV
tigeropen -f csv quote bars AAPL --period day --limit 100 > aapl_bars.csv

# Export positions as JSON
tigeropen -f json trade position list > positions.json

# Export transactions
tigeropen -f csv trade transaction list --symbol AAPL > aapl_transactions.csv
```

### Real-time Monitoring

```bash
# Monitor quotes (Ctrl+C to stop)
tigeropen push quote AAPL TSLA

# Monitor order updates
tigeropen push order
```

---

## Error Handling

The CLI catches API exceptions and prints error codes and messages.

```bash
# Use -v for full stack trace
tigeropen -v quote briefs INVALID_SYMBOL
```

Common errors:

| Error | Meaning |
|-------|---------|
| `API Error [4]` | Access forbidden — check credentials and license=TBUS |
| `API Error [5]` | Rate limited; retry later |
| `Config file not found` | Run `tigeropen config init` |
| `No quote data found` | Bad symbol or market not yet open |

---

## Notes

- The CLI reuses the SDK's `TigerOpenClientConfig`, so it honors `tiger_openapi_config.properties`, environment variables, and `--config-path`.
- Place / modify / cancel require interactive confirmation by default. `-y` skips it — use cautiously on Live accounts.
- Push commands hold a WebSocket connection until `Ctrl+C`.
- Quote permissions are independent of the TradeUP app and may need separate purchase. Contact <service@tradeup.com>.
- All commands support `--format json` for scripting / piping.
