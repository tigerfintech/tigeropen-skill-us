# TradeUP OpenAPI — Options (Python, US Market)

> Reference for U.S. equity options market data. For placing option orders, see [trade.md](trade.md).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Initialize

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.quote.quote_client import QuoteClient

client_config = TigerOpenClientConfig(props_path='/path/to/your/tiger_openapi_config/')
quote_client = QuoteClient(client_config=client_config)
```

> Real-time options data requires the `usOptionQuote` (OPRA) permission. Without it, you'll see a permission error or delayed data.

## Option Symbol Format

U.S. option identifiers follow the OCC 21-character format:

```
AAPL  250829C00150000
└──┘  └────┘└┘└─────┘
 |       |   |    |
 |       |   |    └── Strike × 1000, zero-padded to 8 digits (00150.000 → 00150000)
 |       |   └─────── 'C' for Call, 'P' for Put
 |       └─────────── Expiry as YYMMDD
 └─────────────────── Underlying symbol, padded with spaces to 6 chars
```

Examples:
- `AAPL  260619C00150000` — AAPL call, strike $150, expiry 2026-06-19
- `SPY   251220P00400000` — SPY put, strike $400, expiry 2025-12-20

For **index options** other than IWM/SPY/QQQ, only **Friday-expiring** contracts are tradeable. IWM, SPY, and QQQ support all listed expirations (including weeklies).

---

## `get_option_expirations`

```python
expirations = quote_client.get_option_expirations(symbols=['AAPL'], market='US')
# pandas.DataFrame columns:
#   symbol — underlying
#   option_symbol — root used for option chain lookups
#   date — expiry as YYYY-MM-DD string
#   timestamp — expiry as ms epoch
#   period_tag — 'm' (monthly) or 'w' (weekly)
```

Use this to list available expirations before calling `get_option_chain`.

---

## `get_option_briefs` — Real-time Option Quotes

```python
briefs = quote_client.get_option_briefs(identifiers=['AAPL  250829C00150000'])
# DataFrame
```

**Returned columns**:

| Column | Description |
|--------|-------------|
| `identifier` | Full OCC option identifier |
| `symbol` | Underlying symbol |
| `expiry` | Expiry timestamp (ms) |
| `strike` | Strike price |
| `put_call` | `CALL` / `PUT` |
| `multiplier` | Contract multiplier (usually 100) |
| `ask_price`, `ask_size` | Best ask |
| `bid_price`, `bid_size` | Best bid |
| `pre_close` | Previous close |
| `latest_price` | Latest trade price |
| `latest_time` | Latest trade time |
| `volume` | Volume traded today |
| `open_interest` | Open interest |
| `open`, `high`, `low` | OHL |
| `change` | Price change vs previous close |
| `volatility` | Historical volatility |
| `rates_bonds` | Risk-free interest rate (used for Greeks) |
| `mid_price`, `mid_timestamp` | Mid price = (ask + bid) / 2 |
| `mark_price`, `mark_timestamp` | Mark price |
| `pre_mark_price` | Previous mark price |
| `selling_return` | Selling return |

---

## `get_option_chain`

```python
from tigeropen.quote.domain.filter import OptionFilter

# Basic chain
chain = quote_client.get_option_chain(
    symbol='AAPL',
    expiry='2025-08-29',  # or epoch ms
    market='US',
)

# With filters and Greeks
option_filter = OptionFilter(
    implied_volatility_min=0.3,
    delta_min=0.2,
    open_interest_min=100,
    in_the_money=True,
)
chain = quote_client.get_option_chain(
    symbol='AAPL',
    expiry='2025-08-29',
    option_filter=option_filter,
    return_greek_value=True,
    market='US',
)
```

**`OptionFilter` parameters** (all optional):

| Parameter | Description |
|-----------|-------------|
| `implied_volatility_min` / `_max` | IV range |
| `delta_min` / `_max` | Delta range |
| `gamma_min` / `_max` | Gamma range |
| `theta_min` / `_max` | Theta range |
| `vega_min` / `_max` | Vega range |
| `rho_min` / `_max` | Rho range |
| `open_interest_min` / `_max` | OI range |
| `volume_min` / `_max` | Volume range |
| `in_the_money` | `True` ITM only / `False` OTM only / omit for all |

**`get_option_chain` returned columns** (DataFrame, when `return_greek_value=True`):

| Column | Description |
|--------|-------------|
| `identifier` | Full option identifier |
| `symbol` | Underlying |
| `expiry` | Expiry timestamp (ms) |
| `strike` | Strike |
| `put_call` | `CALL` / `PUT` |
| `multiplier` | Multiplier |
| `ask_price`, `ask_size` | Best ask |
| `bid_price`, `bid_size` | Best bid |
| `pre_close` | Previous close |
| `latest_price` | Latest trade |
| `volume` | Volume |
| `open_interest` | Open interest |
| `last_timestamp` | Last trade timestamp (ms) |
| `implied_vol` | Implied volatility |
| `delta` | Delta |
| `gamma` | Gamma |
| `theta` | Theta |
| `vega` | Vega |
| `rho` | Rho |

---

## `get_option_depth` — Depth Quote

```python
depth = quote_client.get_option_depth(
    identifiers=['AAPL  250829C00150000'],
    market='US',
)
# Single identifier returns dict:
# {
#   'identifier': 'AAPL  250829C00150000',
#   'asks': [(price, size, exchange), ...],
#   'bids': [(price, size, exchange), ...],
# }
# Multiple identifiers return nested dict keyed by identifier.
```

The third tuple element is the exchange code (e.g. `CBOE`, `NASDAQ`, `BOX`, `MIAX`, `PHLX`).

---

## `get_option_trade_ticks`

```python
ticks = quote_client.get_option_trade_ticks(
    identifiers=['AAPL  250829C00150000'],
)
# DataFrame: identifier, symbol, time, price, volume, exchange, direction
```

`exchange` identifies which options exchange the print came from.

---

## `get_option_bars` — Option K-line Data

```python
bars = quote_client.get_option_bars(
    identifiers=['AAPL  250829C00150000'],
    period='day',  # supported: day, 1min, 5min, 30min, 60min
)
# DataFrame: identifier, time, open, high, low, close, volume, open_interest
```

Optional `sort_dir` parameter ascends or descends by time.

---

## End-to-End Example: Call Vertical Spread Search

```python
from tigeropen.quote.domain.filter import OptionFilter
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.quote.quote_client import QuoteClient

quote = QuoteClient(TigerOpenClientConfig(props_path='/path/to/config/'))

# 1. Find the next monthly expiry for AAPL
exps = quote.get_option_expirations(symbols=['AAPL'], market='US')
monthlies = exps[exps['period_tag'] == 'm']
target_expiry = monthlies.iloc[0]['date']

# 2. Pull the chain with Greeks for delta 0.30 - 0.70 calls
flt = OptionFilter(delta_min=0.3, delta_max=0.7, open_interest_min=200)
chain = quote.get_option_chain(
    symbol='AAPL',
    expiry=target_expiry,
    option_filter=flt,
    return_greek_value=True,
    market='US',
)

# 3. Filter to calls only and pick adjacent strikes for a vertical
calls = chain[chain['put_call'] == 'CALL'].sort_values('strike')
print(calls[['identifier', 'strike', 'delta', 'bid_price', 'ask_price']].head(10))
```

> The OpenAPI does not include a built-in multi-leg combo order. To trade a vertical, place each leg separately or fold them into your own strategy logic. Combo / `MLEG` is not available for the U.S. license.

---

## Notes

- Greeks are computed server-side when `return_greek_value=True` is passed to `get_option_chain`. They use the `rates_bonds` risk-free rate field from the briefs response.
- All option identifiers must be in the OCC 21-char format. Building them by hand is fine; helper utilities are in [trade.md](trade.md#contract-construction).
- Index options (other than IWM / SPY / QQQ) restrict trading to Friday-expiring contracts.
- Permission: real-time option data needs `usOptionQuote`. Check with `quote_client.get_quote_permission()`.
