# TradeUP OpenAPI — Python SDK Quickstart

## Overview

The TradeUP OpenAPI Python SDK (`tigeropen`) provides trading and market data APIs for the U.S. market — stocks, ETFs (including fractional shares on Live), and options.

- Docs: <https://tradeupopenapi.readme.io/>
- Developer Platform: <https://developer.tradeup.com/>
- GitHub: <https://github.com/tigerfintech/openapi-python-sdk>
- SDK Version: 3.7.0 | Python: 3.4 - 3.14

### Supported Markets and Products

| Market | Stocks / ETFs | Options | Live | Paper |
|--------|---------------|---------|------|-------|
| US     | ✅ (incl. fractional, Live only) | ✅ | ✅ | ✅ |

Margin trading is supported on a select list of stocks. Live accounts support extended-hours and overnight orders for U.S. stocks; Paper Trading may have order-time restrictions.

### Supported Order Types

`MKT` (Market), `LMT` (Limit), `STP` (Stop), `STP_LMT` (Stop-Limit). Auction variants — `auction_market_order`, `auction_limit_order` — are also available.

Out of scope for the U.S. license: trailing stops, TWAP/VWAP algo orders, and multi-leg combo orders (no `MLEG` security type).

## Installation

```bash
pip3 install tigeropen

# Upgrade
pip3 install tigeropen --upgrade

# Or use conda
conda install tigeropen

# Verify
python -c "import tigeropen; print(tigeropen.__VERSION__)"
```

You can also install from source:

```bash
git clone https://github.com/tigerfintech/openapi-python-sdk
cd openapi-python-sdk
python3 setup.py install
```

We recommend [PyCharm](https://www.jetbrains.com/pycharm/download/) as your IDE.

## Prerequisites

1. Open and fund a TradeUP account.
2. Apply for OpenAPI access:
   - Individual investors: <https://developer.tradeup.com/profile>
   - Institutional investors: log in via the TradeUP Institutional Hub → *Trade Setting* → *OpenAPI Authority*
3. Generate / download the RSA key pair from the Developer Platform.
4. Note your `tiger_id`, `account` (Live or Paper), and `license=TBUS`.
5. Download the `tiger_openapi_config.properties` file. **Do not rename it.**

> The private key is **not stored on TradeUP's server** and disappears when the page is refreshed. Save it locally and securely. If lost, regenerate it.
> The Python SDK supports both **PKCS#8** (`private_key_pk8`) and **PKCS#1** (`private_key_pk1`). PKCS#8 is recommended as it is the same format used by the Java SDK. The Java SDK requires PKCS#8 only.

## Account Types

| Type | Description |
|------|-------------|
| Live (Cash / RegT Margin) | Real funds. Supports U.S. stocks, ETFs (incl. fractional), options. Extended hours and overnight orders supported. |
| Paper Trading | Simulated. Same APIs and order types but no real money. Recommended for development and strategy validation. |

> **Always validate strategies on Paper before switching to Live.**

## Configuration

### Method 1: Properties File (Recommended)

Place `tiger_openapi_config.properties` in a directory of your choice (e.g. `/Users/demo/props/`). File contents:

```properties
tiger_id=YOUR_TIGER_ID
account=12345678
license=TBUS
private_key_pk8=MIICeAIBADANBgk.....your_pkcs8_private_key  # Recommended (PKCS#8)
# private_key_pk1=MIICXgIBAAKBgQC.....your_pkcs1_private_key  # Also supported (PKCS#1)
env=PROD
# Institutional clients also need:
# secret_key=your_secret_key
```

> **License must be `TBUS`** for U.S. accounts. Some example screens in the older docs show `TBHK`; that is wrong for the U.S. product. Use `TBUS`.

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig

# Specify the directory containing the properties file
client_config = TigerOpenClientConfig(props_path='/Users/demo/props/')

# Or place the file in the current working directory; SDK defaults to it
```

### Method 2: Environment Variables

```bash
export TIGEROPEN_TIGER_ID="your_tiger_id"
export TIGEROPEN_PRIVATE_KEY="your_private_key_content"  # Key content or file path
export TIGEROPEN_ACCOUNT="your_account"
# Optional:
# export TIGEROPEN_PROPS_PATH="/path/to/config/"
# export TIGEROPEN_LICENSE="TBUS"
# export TIGEROPEN_SECRET_KEY="your_secret_key"  # Institutional users
```

```python
client_config = TigerOpenClientConfig()  # Auto-reads env vars
```

### Method 3: Code Assignment

```python
from tigeropen.common.consts import Language
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.common.util.signature_utils import read_private_key

client_config = TigerOpenClientConfig()
client_config.tiger_id = 'your_tiger_id'
client_config.private_key = read_private_key('/path/to/private_key.pem')  # Reads PKCS#8 or PKCS#1 PEM
# Or assign the string directly (PKCS#8 recommended):
# client_config.private_key = 'MIICeAIBADANBgk.....private key string'
client_config.account = 'your_account'
client_config.license = 'TBUS'
client_config.language = Language.en_US
# client_config.timezone = 'US/Eastern'  # Optional; server defaults to US/Eastern
```

> Priority: code > environment variables > properties file > defaults.

### ClientConfig Common Options

```python
import logging

# Logging
client_config.log_level = logging.DEBUG
client_config.log_path = '/tmp/tigerapi.log'

# Language
client_config.language = 'en_US'

# Timezone (if set, time-string params use this zone; otherwise server uses US/Eastern)
client_config.timezone = 'US/Eastern'

# HTTP timeout (seconds)
client_config.timeout = 15

# Retry
client_config.retry_max_time = 60       # Max retry duration in seconds
client_config.retry_max_tries = 5

# 2FA token refresh interval (seconds). 0 disables auto-refresh.
client_config.token_refresh_duration = 24 * 60 * 60
```

### Institutional Users

```python
client_config.secret_key = 'your_secret_key'  # Obtain from the Institutional Hub
```

## Create Clients

```python
from tigeropen.quote.quote_client import QuoteClient
from tigeropen.trade.trade_client import TradeClient
from tigeropen.push.push_client import PushClient

# Quote client (create once at module scope and reuse)
quote_client = QuoteClient(client_config=client_config)
# is_grab_permission defaults to True — auto-grabs market data permission.
# Only the most recently connected device receives quote pushes for the same account.

# Trade client
trade_client = TradeClient(client_config=client_config)
```

## Paper Trading

```python
client_config = TigerOpenClientConfig(props_path='/path/to/your/config/')
client_config.account = 'your_paper_account'  # 17-digit paper account
# Paper Trading supports U.S. stocks and options.
```

> `sandbox_debug` is deprecated and must not be used. The SDK auto-detects paper accounts by account number.

## Complete Quickstart Example

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.common.consts import Market, BarPeriod
from tigeropen.quote.quote_client import QuoteClient
from tigeropen.trade.trade_client import TradeClient

# 1. Load config (properties file recommended)
client_config = TigerOpenClientConfig(props_path='/path/to/your/config/')

# 2. Create clients
quote_client = QuoteClient(client_config=client_config)
trade_client = TradeClient(client_config=client_config)

# 3. Check market status
status = quote_client.get_market_status(Market.US)
for s in status:
    print(f"Market: {s.market}, Status: {s.trading_status}, Open: {s.open_time}")

# 4. Real-time quotes (returns a pandas DataFrame)
briefs = quote_client.get_stock_briefs(['AAPL', 'TSLA'])
for _, b in briefs.iterrows():
    # No change_percentage column — compute from pre_close
    pct = (b['latest_price'] - b['pre_close']) / b['pre_close'] * 100 if b['pre_close'] else 0
    print(f"{b['symbol']}: price={b['latest_price']}, change={pct:.2f}%")

# 5. Daily K-lines
bars = quote_client.get_bars(['AAPL'], period=BarPeriod.DAY, limit=30)
print(bars.tail())

# 6. Account assets (prime / paper segments)
assets = trade_client.get_prime_assets(base_currency='USD')
segment = assets.segments.get('S') or assets.segments.get('C')
if segment:
    print(f"Net Liquidation: {segment.net_liquidation}, "
          f"Available: {segment.cash_available_for_trade}")

# 7. Positions
positions = trade_client.get_positions()
for p in positions:
    print(f"{p.contract.symbol}: qty={p.quantity}, pnl={p.unrealized_pnl}")
```

## Core Modules

| Module | Purpose | Import |
|--------|---------|--------|
| `TigerOpenClientConfig` | Config | `tigeropen.tiger_open_config` |
| `QuoteClient` | Market data | `tigeropen.quote.quote_client` |
| `TradeClient` | Trading | `tigeropen.trade.trade_client` |
| `PushClient` | Real-time push | `tigeropen.push.push_client` |

## Enum Reference

```python
from tigeropen.common.consts import (
    Market,          # ALL, US
    SecurityType,    # STK, OPT, FOP
    Currency,        # USD
    Language,        # zh_CN, en_US
    OrderType,       # MKT, LMT, STP, STP_LMT
    OrderStatus,     # Initial, PendingSubmit, Submitted, PartiallyFilled, Filled,
                     # Cancelled, Inactive, PendingCancel, Invalid, Expired, Rejected
    BarPeriod,       # DAY, WEEK, MONTH, YEAR, ONE_MINUTE, THREE_MINUTES, FIVE_MINUTES,
                     # TEN_MINUTES, FIFTEEN_MINUTES, HALF_HOUR, FORTY_FIVE_MINUTES,
                     # ONE_HOUR, TWO_HOURS, THREE_HOURS, FOUR_HOURS, SIX_HOURS
    QuoteRight,      # BR (forward-adjusted), NR (no adjustment)
    TradingSession,  # PreMarket, Regular, AfterHours
    TimeInForce,     # DAY, GTC, GTD
)
```

### SecurityType

| Value | Description |
|-------|-------------|
| `STK` | Stock / ETF |
| `OPT` | U.S. Stock Option |
| `FOP` | Future Option |

### OrderStatus

| Status | Description |
|--------|-------------|
| `Initial` | Created |
| `PendingSubmit` | Pending submission |
| `Submitted` | Submitted, awaiting fill |
| `PartiallyFilled` | Partially filled |
| `Filled` | Fully filled |
| `Cancelled` | Cancelled |
| `Inactive` / `Rejected` | Rejected by system |
| `PendingCancel` | Pending cancellation |
| `Invalid` | Invalid (e.g. failed validation) |
| `Expired` | Expired (after time-in-force) |

> Partial fills can occur even when the final status is `Cancelled`, `Expired`, or `Rejected`. Always check `filled_quantity > 0`.

### BarPeriod (string values)

`day`, `week`, `month`, `year`, `1min`, `3min`, `5min`, `10min`, `15min`, `30min`, `45min`, `60min`, `2hour`, `3hour`, `4hour`, `6hour`

### TradingSession

| Value | Description |
|-------|-------------|
| `PRE_RTH_POST` | Pre-market + Regular + Post-market |
| `RTH` | Regular Trading Hours only |
| `OVERNIGHT` | Overnight session |
| `FULL` | All sessions |

### AssetQuoteType (returned in stock-brief payloads)

| Value | Description |
|-------|-------------|
| `RTH` | Regular Trading Hours snapshot |
| `ETH` | Extended Trading Hours snapshot |
| `OVERNIGHT` | Overnight session snapshot |

### Options Exchanges

`AMEX`, `BOX`, `CBOE`, `EDGX`, `EMERALD`, `GEMINI`, `ISE`, `MIAX`, `MIHI`, `MEMX`, `NASDAQ`, `NSDQ`, `PEARL`, `PHLX`, `BX`, `BZX`. Used in `Contract.exchange` for option contracts.

### Market Scanner Enums

```python
from tigeropen.common.consts import (
    StockField,       # Change, ChangeRate, LatestPrice, Volume, Amount, TurnoverRate,
                      # FloatShare, FloatMarketValue, ...
    AccumulateField,  # ChangeRate, Amount, Volume
    FinancialField,   # TotalRevenue, NetIncome, EpsDiluted, ROE, PE_TTM, PB, ...
    MultiTagField,    # HasOption, IsETF, IndustryCode, ExchangeCode
    SortDirection,    # ASC, DESC
)
```

See [scanner.md](scanner.md) for full field listings and examples.

## Object Reference

### PortfolioAccount (returned by `get_prime_assets`)

`get_prime_assets()` returns a `PortfolioAccount`. Asset data lives under `segments`:

```python
assets = trade_client.get_prime_assets(base_currency='USD')
# segments keys: 'S' = Securities, 'C' = Cash
segment = assets.segments.get('S') or assets.segments.get('C')
print(f"Net: {segment.net_liquidation}, Cash: {segment.cash_balance}")
```

| Attribute | Description |
|-----------|-------------|
| `segments` | Dict of segments keyed by segment code |
| `segment.net_liquidation` | Net liquidation value |
| `segment.cash_balance` | Cash balance |
| `segment.cash_available_for_trade` | Available funds for trading |
| `segment.buying_power` | Buying power |
| `segment.gross_position_value` | Gross position value |
| `segment.unrealized_pl` | Unrealized P&L |
| `segment.realized_pl` | Realized P&L |
| `segment.init_margin` | Initial margin |
| `segment.maintain_margin` | Maintenance margin |
| `segment.currency_assets` | Per-currency breakdown `{currency: CurrencyAsset}` |

### CurrencyAsset

Per-currency segment within a `PortfolioAccount.segment.currency_assets`.

| Attribute | Description |
|-----------|-------------|
| `currency` | `USD` |
| `cash_balance` | Cash held in that currency |
| `cash_available_for_trade` | Tradable cash in that currency |
| `gross_position_value` | Position value in that currency |
| `unrealized_pl`, `realized_pl` | P&L in that currency |

### Position

| Attribute | Description |
|-----------|-------------|
| `contract` | `Contract` object |
| `quantity` | Position quantity (use `p.quantity`; there is no `p.qty` attribute) |
| `average_cost` | Average cost basis |
| `market_price` | Current market price |
| `market_value` | Market value |
| `unrealized_pnl` | Unrealized P&L |
| `realized_pnl` | Realized P&L |
| `salable_qty` | Salable quantity (after T+0 / settlement constraints) |

### Order

| Attribute | Description |
|-----------|-------------|
| `id` | Global order ID |
| `order_id` | User-side order ID |
| `symbol` | Symbol |
| `action` | `BUY` / `SELL` |
| `order_type` | `MKT` / `LMT` / `STP` / `STP_LMT` |
| `status` | `OrderStatus` enum value |
| `quantity` | Order quantity |
| `filled_quantity` | Filled quantity |
| `limit_price` | Limit price (LMT, STP_LMT) |
| `aux_price` | Stop / trail aux price |
| `avg_fill_price` | Average fill price |
| `trade_time` | Trade timestamp |
| `time_in_force` | `DAY` / `GTC` |
| `outside_rth` | Whether extended hours fills are allowed |
| `order_legs` | Attached child orders (TP / SL) |

### Contract

| Attribute | Description |
|-----------|-------------|
| `symbol` | Symbol |
| `sec_type` | Security type (`STK`, `OPT`, `FOP`) |
| `currency` | `USD` |
| `exchange` | Exchange (e.g. `NASDAQ`, `NYSE`, `CBOE`) |
| `name` | Display name |
| `expiry` | Expiry (options) |
| `strike` | Strike price (options) |
| `put_call` | `PUT` / `CALL` |
| `multiplier` | Contract multiplier (options: usually 100) |
| `lot_size` | Lot size |
| `shortable` | Whether shortable |
| `shortable_count` | Available shortable shares |
| `min_tick` | Minimum tick size |

### MarketStatus (returned by `get_market_status`)

| Attribute | Description |
|-----------|-------------|
| `market` | Market name (`US`) |
| `trading_status` | `NOT_YET_OPEN`, `PRE_HOUR_TRADING`, `TRADING`, `POST_HOUR_TRADING`, `CLOSING`, `EARLY_CLOSED`, `MARKET_CLOSED` |
| `status` | Human-readable status string |
| `open_time` | Latest opening time (timezone-aware datetime) |

### QuoteData (returned by `get_stock_briefs`)

Returned as a `pandas.DataFrame`. Columns: `symbol`, `latest_price`, `pre_close`, `open`, `high`, `low`, `close`, `volume`, `latest_time`, `ask_price`, `ask_size`, `bid_price`, `bid_size`, `status`, `adj_pre_close`, `hour_trading_tag`, `hour_trading_latest_price`, `hour_trading_pre_close`, `hour_trading_volume`, `hour_trading_latest_time`, `hour_trading_timestamp`.

> ⚠️ There is **no** `change_percentage`, `change`, `amount`, or `halted` column. Compute change % manually: `(latest_price - pre_close) / pre_close * 100`.

## Quote Permissions

API quote permissions are independent of the TradeUP app and must be subscribed separately.

| Permission | Purpose |
|-----------|---------|
| `usQuoteBasic` | U.S. Level-1 quotes (Nasdaq Basic) |
| `usStockQuoteLv2Totalview` | U.S. Level-2 quotes (Nasdaq TotalView, 40 levels) |
| `usOptionQuote` | U.S. options quotes (OPRA) |

Use `quote_client.get_quote_permission()` to inspect what your account holds, and `quote_client.grab_quote_permission()` to claim quote streaming on a device. Only one device per account holds the streaming slot at a time.

For market data fee questions, contact <service@tradeup.com>.

## Rate Limits

60-second rolling window:

| Limit | APIs |
|-------|------|
| 120 / min (high frequency) | place / cancel / modify / query orders, real-time quotes, intraday, ticks, option quotes |
| 60 / min (medium) | option chains, depth, contracts, K-lines, assets, positions, transactions |
| 10 / min (low) | quote permission, market status, symbol list, stock detail |

Exceeding the limit returns `code=4` or `code=5` (HTTP 429). Repeated abuse can lead to account restrictions.

### Rate Limit Recovery Helper

```python
import time

def safe_api_call(func, *args, max_retries=3, **kwargs):
    for attempt in range(max_retries):
        try:
            return func(*args, **kwargs)
        except Exception as e:
            if 'rate limit' in str(e).lower() or '429' in str(e):
                time.sleep(2 ** attempt)
            else:
                raise
    raise Exception("Max retries exceeded")
```

## Error Codes

| Code | Description |
|------|-------------|
| `0` | Success |
| `1` | Server error |
| `2` | Network timeout |
| `4` | Access denied (IP whitelist / signature failed / subscription quota exceeded) |
| `5` | Rate limit (HTTP 429) |
| `1000` | Common parameter error |
| `1010` | Business parameter error |
| `1100` | Live (Comprehensive / Global) account trade error |
| `1300` | Paper account trade error |
| `2100-2300` | Market data error |
| `4000` | Permission denied |
| `4001` | Kicked out by a new connection |

For the canonical, latest list see <https://tradeupopenapi.readme.io/docs/error-codes>.

## FAQ

### Private Key Format

The Python SDK accepts both PKCS#8 and PKCS#1 (DER base64, no PEM header/footer). **PKCS#8 is recommended** as it is the same format used by the Java SDK. The properties file uses `private_key_pk8` when present, falling back to `private_key_pk1`.

```properties
# Either format works:
private_key_pk1=MIICXQIBAAKBgQD...    # PKCS#1 DER base64
private_key_pk8=MIICdwIBADANBgk...    # PKCS#8 DER base64
```

To convert PEM → DER base64:

```bash
# PKCS#1 PEM → DER base64
openssl rsa -in pk1.pem -outform DER | base64 | tr -d '\n'

# PKCS#8 PEM → DER base64
openssl pkcs8 -topk8 -inform PEM -outform DER -nocrypt -in pk1.pem | base64 | tr -d '\n'
```

### SSL / Certificate Issues

```python
# macOS: run /Applications/Python\ 3.x/Install\ Certificates.command first.

# Or, for debugging only:
import ssl
ssl._create_default_https_context = ssl._create_unverified_context  # debug only
```

### Push Connection Issues

- Only one push connection per `tiger_id`. A new connection kicks the previous one out.
- `PushClient` auto-reconnects after disconnection.

### Windows Encoding

```python
import sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')
```

## Notes

- Authentication uses RSA signatures. Python supports both PKCS#8 (`private_key_pk8`, recommended) and PKCS#1 (`private_key_pk1`). Java uses PKCS#8 only.
- Read PEM files with `read_private_key('path/to/pem')` or assign the DER-base64 string directly to `client_config.private_key`.
- Create `QuoteClient` once at module scope and reuse it.
- Quote permissions are purchased separately from the app.
- Trading commissions follow the TradeUP app pricing. There is no extra OpenAPI fee.
- `sandbox_debug` is deprecated.
- Official docs: <https://tradeupopenapi.readme.io/>
- Support: <service@tradeup.com>
