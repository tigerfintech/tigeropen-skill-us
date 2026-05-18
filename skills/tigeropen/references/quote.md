# TradeUP OpenAPI — Market Data (Python, US Market)

> Reference for stock and ETF market data on the TradeUP OpenAPI Python SDK. Options live in [option.md](option.md); the stock screener lives in [scanner.md](scanner.md); real-time push lives in [push.md](push.md).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Initialize

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.quote.quote_client import QuoteClient

client_config = TigerOpenClientConfig(props_path='/path/to/your/tiger_openapi_config/')
quote_client = QuoteClient(client_config=client_config)
# is_grab_permission defaults to True — auto-grabs the streaming slot.
# Multi-device with same account: only the latest device receives streaming pushes.
```

> Create `QuoteClient` once at module scope and reuse it.

---

## Quote Permission Common Methods

### `grab_quote_permission` — Claim Streaming Slot

```python
quote_client.grab_quote_permission()
```

Idempotent. Called automatically by `QuoteClient` initialization (`is_grab_permission=True`); call manually only if you set `is_grab_permission=False` or want to re-claim after another device took the slot.

### `get_quote_permission` — Query Held Permissions

```python
permissions = quote_client.get_quote_permission()
for p in permissions:
    # p: {'name': 'usQuoteBasic', 'expire_at': -1}  — -1 means never expires
    print(p['name'], p['expire_at'])
```

Possible permission names: `usQuoteBasic`, `usStockQuoteLv2Totalview`, `usOptionQuote`.

### `get_kline_quota` — Historical Data Quota

```python
quota = quote_client.get_kline_quota(with_details=True)
for q in quota:
    print(f"{q['method']}: used={q['used']}, remain={q['remain']}")
```

Reports remaining quota for historical K-line endpoints by method. Use this before issuing many `get_bars` / `get_bars_by_page` calls in a session.

---

## Market Status

### `get_market_status`

```python
from tigeropen.common.consts import Market

status = quote_client.get_market_status(Market.US)  # Market.US or Market.ALL
for s in status:
    print(f"{s.market}: status={s.trading_status}, open={s.open_time}")
# Returned objects expose: market, trading_status, status, open_time
# trading_status values: NOT_YET_OPEN, PRE_HOUR_TRADING, TRADING,
#                       POST_HOUR_TRADING, CLOSING, EARLY_CLOSED, MARKET_CLOSED
```

### `get_trading_calendar`

```python
cal = quote_client.get_trading_calendar(
    market=Market.US,
    begin_date='2025-01-01',
    end_date='2025-12-31',
)
# list[dict] — each item: {'date': '2025-01-02', 'type': 'TRADING'}
# type: TRADING / NON_TRADING
```

Calendar data is available from 2015 onward.

---

## Symbols & Trading Metadata

### `get_symbols`

```python
symbols = quote_client.get_symbols(market=Market.US)
# list[str] of all stock / ETF symbols on the U.S. market
```

### `get_symbol_names`

```python
from tigeropen.common.consts import Language

names = quote_client.get_symbol_names(market=Market.US, lang=Language.en_US)
# pandas.DataFrame with columns: symbol, name
```

### `get_trade_metas` — Trading Metadata

```python
metas = quote_client.get_trade_metas(symbols=['AAPL', 'TSLA'])
# Each item: symbol, market, sec_type, lot_size, min_tick, spread_scale
```

Use this to discover the minimum tick size and lot rules before placing orders.

---

## Real-time Quotes

### `get_stock_briefs` — Real-time Stock Quotes

```python
briefs = quote_client.get_stock_briefs(['AAPL', 'TSLA'])
# Returns pandas.DataFrame
for _, row in briefs.iterrows():
    print(f"{row['symbol']}: price={row['latest_price']}, "
          f"vol={row['volume']}, open={row['open']}, "
          f"pre_close={row['pre_close']}")

# Include pre-market / after-hours
briefs = quote_client.get_stock_briefs(['AAPL'], include_hour_trading=True)
```

**Returned columns** (DataFrame):

| Column | Description |
|--------|-------------|
| `symbol` | Stock symbol |
| `open` | Opening price |
| `high` | Day high |
| `low` | Day low |
| `close` | Closing price |
| `pre_close` | Previous close |
| `adj_pre_close` | Adjusted previous close |
| `latest_price` | Latest price |
| `latest_time` | Latest trade time (ms epoch) |
| `volume` | Volume |
| `ask_price`, `ask_size` | Best ask |
| `bid_price`, `bid_size` | Best bid |
| `status` | `NORMAL` / `HALTED` / `DELIST` / `NEW` / `ALTER` / `UNKNOWN` |
| `hour_trading_tag` | `Pre-Mkt` / `Post-Mkt` (when `include_hour_trading=True`) |
| `hour_trading_latest_price`, `hour_trading_pre_close`, `hour_trading_volume`, `hour_trading_latest_time`, `hour_trading_timestamp` | Extended-hours fields |

> Extended-hours columns are populated only when `include_hour_trading=True`.

### `get_stock_delay_briefs` — Delayed Quotes

```python
delayed = quote_client.get_stock_delay_briefs(symbols=['AAPL', 'TSLA'])
# Returns 15-minute-delayed quotes; useful when you do not hold real-time permission
```

---

## K-line / Candlestick Data

### `get_bars`

```python
from tigeropen.common.consts import BarPeriod, QuoteRight, TradingSession

# Daily
bars = quote_client.get_bars(['AAPL'], period=BarPeriod.DAY, limit=60)

# Minute
bars_5m = quote_client.get_bars(['AAPL'], period=BarPeriod.FIVE_MINUTES, limit=100)

# Time range
bars = quote_client.get_bars(
    ['AAPL'], period=BarPeriod.DAY,
    begin_time='2025-01-01', end_time='2025-06-30',
)

# Adjustment: BR (forward-adjusted, default), NR (no adjustment)
bars_nr = quote_client.get_bars(['AAPL'], period=BarPeriod.DAY, right=QuoteRight.NR)

# Multiple symbols
bars = quote_client.get_bars(
    ['AAPL', 'TSLA', 'MSFT'], period=BarPeriod.DAY, limit=30,
)

# Minute bars on a specific date
bars = quote_client.get_bars(['AAPL'], period=BarPeriod.ONE_MINUTE, date='20250618')

# Specific trading session
bars = quote_client.get_bars(
    ['AAPL'], period=BarPeriod.DAY,
    trade_session=TradingSession.OverNight,
)

# Pagination on a single symbol via page_token
bars = quote_client.get_bars(['AAPL'], period=BarPeriod.DAY, limit=100)
next_token = bars['next_page_token'].iloc[0]
if next_token:
    bars_next = quote_client.get_bars(
        ['AAPL'], period=BarPeriod.DAY, limit=100, page_token=next_token,
    )
```

**Returned columns**:

| Column | Description |
|--------|-------------|
| `symbol` | Stock symbol |
| `time` | Bar timestamp (ms epoch) |
| `open`, `high`, `low`, `close` | OHLC |
| `volume` | Volume |
| `amount` | Notional traded |
| `next_page_token` | Pagination token (single-symbol only) |

**Bar periods**: `day`, `week`, `month`, `year`, `1min`, `3min`, `5min`, `10min`, `15min`, `30min`, `45min`, `60min`, `2hour`, `3hour`, `4hour`, `6hour`.

### `get_bars_by_page` — Auto-paginated Bulk K-line

```python
bars = quote_client.get_bars_by_page(
    symbol='AAPL', period=BarPeriod.DAY,
    begin_time='2020-01-01', end_time='2025-01-01',
    total=2000,
)
# Note: symbol is a single string, not a list.
# Also supports trade_session and with_fundamental params.
```

Use when you need a long history (years) on one symbol — it auto-paginates under the hood.

---

## Depth Quote (Level 2)

### `get_depth_quote`

```python
depth = quote_client.get_depth_quote(['AAPL'], market=Market.US)
# Single symbol returns a dict:
# {
#   'symbol': 'AAPL',
#   'asks': [(price, volume, order_count), ...],   # ascending price
#   'bids': [(price, volume, order_count), ...],   # descending price
# }

# Multiple symbols return nested dict keyed by symbol.
asks = depth['asks']  # [(226.50, 300, 2), (226.55, 500, 1), ...]
for price, volume, order_count in asks[:5]:
    print(f"Ask: price={price}, vol={volume}, orders={order_count}")
```

U.S. Level-2 (Nasdaq TotalView) returns up to 40 levels. Requires the `usStockQuoteLv2Totalview` permission.

---

## Trade Ticks

### `get_trade_ticks`

```python
from tigeropen.common.consts import TradingSession

ticks = quote_client.get_trade_ticks(symbols=['AAPL'], limit=50)
# Returns DataFrame: symbol, time, price, volume, direction (+/-/'='), index

# Specific trading session
ticks = quote_client.get_trade_ticks(
    symbols=['AAPL'], limit=100,
    trade_session=TradingSession.Regular,
)

# Pagination via begin_index / end_index
ticks = quote_client.get_trade_ticks(symbols=['AAPL'], begin_index=0, end_index=100)
```

`direction` is `+` (uptick), `-` (downtick), or `=` (no change vs prior tick).

---

## Intraday Timeline

### `get_timeline`

```python
timeline = quote_client.get_timeline(['AAPL'], include_hour_trading=True)
# DataFrame: symbol, time, price, avg_price, pre_close, volume, trade_session

timeline = quote_client.get_timeline(
    ['AAPL'], trade_session=TradingSession.OverNight,
)
```

### `get_timeline_history`

```python
timeline = quote_client.get_timeline_history(['AAPL'], date='2025-06-18')
# Same shape as get_timeline but for a historical trading day.
# Also accepts trade_session.
```

---

## Capital Flow

### `get_capital_flow`

```python
from tigeropen.common.consts import CapitalPeriod

flow = quote_client.get_capital_flow(
    symbol='AAPL', market='US',
    period=CapitalPeriod.DAY,
    begin_time='2025-01-01', end_time='2025-06-30',
)
# DataFrame: time, timestamp, net_inflow, symbol, period
# CapitalPeriod values: INTRADAY, DAY, WEEK, MONTH, YEAR, QUARTER, HALFAYEAR
```

### `get_capital_distribution`

```python
distribution = quote_client.get_capital_distribution(symbol='AAPL', market='US')
# Attributes:
#   net_inflow
#   super_large_net_inflow
#   large_net_inflow
#   middle_net_inflow
#   small_net_inflow
```

Indicates net buying / selling pressure stratified by order size buckets.

---

## Hot Trading Rank

### `get_trade_rank`

```python
rank = quote_client.get_trade_rank(market='US')
# Returns the current hot-traded list for the U.S. market.
```

---

## Notes

- All real-time methods require an active U.S. quote permission (Level-1 or Level-2). Without permission, server returns delayed data or errors.
- Depth and full tick streams are streaming products — for live updates use [push.md](push.md) instead of repeated polling.
- Per-method rate limits live in [quickstart.md](quickstart.md#rate-limits).
- For options market data, see [option.md](option.md).
- For screening / filtering by financial fields, see [scanner.md](scanner.md).
