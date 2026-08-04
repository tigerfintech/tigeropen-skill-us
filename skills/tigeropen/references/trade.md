# TradeUP OpenAPI — Trading & Accounts (Python, US Market)

> Reference for placing / modifying / canceling orders, querying contracts and order history, and inspecting accounts and positions on the U.S. market.
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Safety Rules

> **Default to Paper Trading.** Never place a Live order without explicit user confirmation.

### Paper vs Live

| Feature | Paper | Live |
|---------|-------|------|
| Funds | Virtual, no risk | Real money |
| `account_type` | `PAPER` | `STANDARD` |
| Default | **Yes** | User must explicitly request |

### Live Order Workflow

Every step below is **mandatory** — skip any step and do NOT place the order:

1. **Verify account**: call `get_managed_accounts()` and pick a non-`PAPER` account.
2. **Preview order**: call `preview_order(order)` and show the estimated commission and margin impact to the user.
3. **Wait for explicit user confirmation**: display order details in a table (symbol, action, quantity, price, account, `outside_rth`, estimated commission), then **stop and wait**. Do **NOT** call `place_order()` until the user explicitly replies to confirm (e.g. "yes", "confirm", "go ahead").
4. **Submit**: call `place_order(order)` only after user confirms. Returning successfully means *submitted*, not *filled*.
5. **Confirm fill**: poll `get_order(id=...)` or subscribe via [push.md](push.md) until the status is `Filled` (or terminal: `Cancelled` / `Inactive` / `Rejected` / `Expired`).

### Sensitive Data Handling

- Never log `private_key`, `private_key_pk1`, `private_key_pk8`, or `secret_key` fields.
- Do not commit `tiger_openapi_config.properties` to version control.

---

## Initialize

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.trade.trade_client import TradeClient

client_config = TigerOpenClientConfig(props_path='/path/to/your/tiger_openapi_config/')
trade_client = TradeClient(client_config=client_config)

accounts = trade_client.get_managed_accounts()
for a in accounts:
    print(f"{a.account}: type={a.account_type}, capability={a.capability}, status={a.status}")
```

**`AccountProfile` attributes**:

| Attribute | Description |
|-----------|-------------|
| `account` | Trading account ID |
| `account_type` | `PAPER` or `STANDARD` |
| `capability` | `CASH` (cash account) or `MGRN` (Reg T margin) |
| `status` | `New` / `Funded` / `Open` / `Pending` / `Abandoned` / `Rejected` / `Closed` / `Unknown` |

---

## Contract Construction

You must obtain a `Contract` before placing any order.

### Local Construction Helpers

```python
from tigeropen.common.util.contract_utils import (
    stock_contract, option_contract, option_contract_by_symbol,
)

# Stock / ETF
contract = stock_contract(symbol='AAPL', currency='USD')

# Option (full identifier)
opt = option_contract(identifier='AAPL  250829C00150000')

# Option built from human-readable parts
opt = option_contract_by_symbol(
    symbol='AAPL',
    expiry='20250829',     # YYYYMMDD
    strike=150.0,
    put_call='CALL',       # 'CALL' or 'PUT'
    currency='USD',
)
```

### Remote Fetch

```python
# Single contract
contract = trade_client.get_contract(symbol='AAPL', sec_type='STK')

contract = trade_client.get_contract(
    symbol='AAPL', sec_type='OPT',
    expiry='20250829', strike=150.0, put_call='CALL',
)

# Multiple stock contracts in one call
# The keyword is `symbol` (singular) even for multiple contracts
contracts = trade_client.get_contracts(symbol=['AAPL', 'TSLA', 'SPY'], sec_type='STK')
```

### `Contract` Attributes

| Attribute | Description |
|-----------|-------------|
| `symbol` | Symbol |
| `sec_type` | `STK` / `OPT` / `FOP` |
| `currency` | `USD` |
| `exchange` | Exchange code |
| `name` | Display name |
| `expiry` | Expiry (options) |
| `strike` | Strike (options) |
| `put_call` | `CALL` / `PUT` |
| `multiplier` | Multiplier (options: usually 100) |
| `lot_size` | Lot size |
| `shortable` | Shortable flag |
| `shortable_count` | Available shortable shares |
| `min_tick` | Minimum tick size |

---

## Order Builders

The Python SDK provides client-side helpers in `tigeropen.common.util.order_utils`. Use these instead of constructing `Order` objects by hand.

```python
from tigeropen.common.util.order_utils import (
    market_order, limit_order, stop_order, stop_limit_order,
    market_order_by_amount, order_leg,
    auction_market_order, auction_limit_order,
)
```

### Limit Order (`LMT`)

```python
order = limit_order(
    account=client_config.account,
    contract=contract,
    action='BUY',          # BUY or SELL
    quantity=100,
    limit_price=150.0,
)
trade_client.place_order(order)
print(f"Order ID: {order.id}")
```

### Market Order (`MKT`)

```python
order = market_order(
    account=client_config.account,
    contract=contract,
    action='BUY',
    quantity=100,
)
trade_client.place_order(order)
```

> Market orders do **not** support extended hours (`outside_rth=True` is rejected for `MKT`). They also do **not** support `time_in_force='GTC'`.

### Market Order by Amount (Fractional Shares)

```python
order = market_order_by_amount(
    account=client_config.account,
    contract=contract,
    action='BUY',
    amount=5000,           # Buy $5000 worth of stock
)
trade_client.place_order(order)
```

Fractional shares are **Live accounts only**. Paper Trading does not support fractional. The SDK populates `quantity_scale` automatically when you use `market_order_by_amount`.

### ⚠️ Selling Fractional Share Positions

**Never pass a fractional `qty` (e.g. `0.82379`) directly to `market_order(quantity=...)` or `limit_order(quantity=...)`.** The `quantity` parameter is treated as an integer — a float like `0.82379` is truncated to `0` (or the decimal digits are misread as a whole number, producing `82379`), causing the order to fail or submit the wrong size.

**Fractional positions only support market orders** — `limit_order_by_amount` is rejected by the API for fractional share positions.

```python
# Get fractional position
positions = trade_client.get_positions(account=cfg.account, symbol='DVN', sec_type='STK')
pos = positions[0]
salable = pos.salable_qty  # e.g. 0.82379 — this is already the share count, NOT an internal raw int

# ❌ Wrong: float truncated to 0 (or misread as 82379)
# order = market_order(account=..., contract=..., action='SELL', quantity=salable)

# ✅ Correct: set quantity_scale so SDK knows the decimal places
order = market_order(account=cfg.account, contract=contract, action='SELL', quantity=salable)
order.quantity_scale = len(str(salable).rstrip('0').split('.')[-1])  # e.g. 5 for 0.82379
trade_client.place_order(order)

# ✅ Alternative: sell by market value (useful when exact share count is uncertain)
order = market_order_by_amount(
    account=cfg.account, contract=contract,
    action='SELL', amount=pos.market_value,
)
trade_client.place_order(order)
```

### Stop Order (`STP`)

```python
order = stop_order(
    account=client_config.account,
    contract=contract,
    action='SELL',
    quantity=100,
    aux_price=140.0,       # Trigger price; becomes a market order when reached
)
trade_client.place_order(order)
```

> Stop orders do not support extended hours.

### Stop-Limit Order (`STP_LMT`)

```python
order = stop_limit_order(
    account=client_config.account,
    contract=contract,
    action='SELL',
    quantity=100,
    aux_price=140.0,       # Trigger
    limit_price=139.5,     # Limit after trigger
)
trade_client.place_order(order)
```

### Order Leg — Attached TP / SL

`order_leg` attaches a take-profit or stop-loss leg to a parent order. The legs activate after the parent fills.

```python
parent = limit_order(
    account=client_config.account,
    contract=contract,
    action='BUY',
    quantity=100,
    limit_price=150.0,
)

tp_leg = order_leg(
    leg_type='PROFIT',
    price=160.0,
)
sl_leg = order_leg(
    leg_type='LOSS',
    price=145.0,
)
parent.order_legs = [tp_leg, sl_leg]
trade_client.place_order(parent)
```

### Auction Orders

For NYSE / Nasdaq opening / closing auctions:

```python
# Auction limit
ord_a = auction_limit_order(
    account=client_config.account,
    contract=contract,
    action='BUY',
    quantity=100,
    limit_price=150.0,
)

# Auction market
ord_b = auction_market_order(
    account=client_config.account,
    contract=contract,
    action='BUY',
    quantity=100,
)
trade_client.place_order(ord_a)
trade_client.place_order(ord_b)
```

### Reserve an Order ID with `create_order`

If you need an order ID up-front (e.g. for idempotency / dedup), call `create_order` to get a server-issued ID, then attach it to the local order before submission. This is optional — passing `order_id=0` to `place_order` will auto-generate a server-side ID.

```python
order_id = trade_client.create_order(
    account=client_config.account,
    contract=contract,
)
order = limit_order(
    account=client_config.account,
    contract=contract,
    action='BUY', quantity=100, limit_price=150.0,
    order_id=order_id,
)
trade_client.place_order(order)
```

---

## `place_order` — Submit an Order

```python
trade_client.place_order(order)
# After return, order.id is populated with the server-side ID.
# This indicates *submission*, not *fill*. Subsequent state changes
# come from get_order(s) polling or the push subscription.
```

### Key Order Parameters (per `place-order` docs)

| Parameter | Type | Description | Required by |
|-----------|------|-------------|-------------|
| `account` | str | Authorized account | All |
| `order_id` | int | Order ID; pass `0` for server-generated. Recommended to pre-allocate via `create_order` for dedup. | Optional |
| `symbol` | str | Stock symbol | All |
| `sec_type` | str | `STK` or `OPT` | All |
| `action` | str | `BUY` or `SELL` | All |
| `order_type` | str | `MKT` / `LMT` / `STP` / `STP_LMT` | All |
| `quantity` | int | Whole-share quantity | All (or use `cash_amount` for fractional) |
| `limit_price` | float | Limit price | LMT, STP_LMT |
| `aux_price` | float | Stop trigger price | STP, STP_LMT |
| `time_in_force` | str | `DAY` (default) or `GTC` (up to 180 days) | Optional |
| `outside_rth` | bool | Allow extended-hours fills (LMT only) | Optional |
| `quantity_scale` | int | Decimal places for fractional quantity (Live only) | Fractional |
| `expire_time` | str | Required when `time_in_force='GTD'` | GTD |
| `trading_session` | TradingSession | `PRE_RTH_POST` / `RTH` / `OVERNIGHT` / `FULL` | Optional |

### Cautions

1. `MKT` and `STP` order types do **not** support pre-market / after-hours. Set `outside_rth=False`.
2. Position locking is not supported for shortable instruments — you cannot hold long and short positions in the same instrument at the same time.
3. `MKT` and Paper Trading do not support `time_in_force='GTC'`.
4. Index options (other than IWM / SPY / QQQ) only allow Friday-expiring contracts.
5. You cannot directly flip from long to short. Close the existing position first, then open the new one.

### Order Status Flow

`Initial → PendingSubmit → Submitted → PartiallyFilled / Filled` (terminal states: `Filled`, `Cancelled`, `Inactive` / `Rejected`, `Expired`).

A non-`Filled` terminal status can still have `filled_quantity > 0` (partial fill before cancel/expire). Always check both `status` and `filled_quantity`.

---

## `modify_order` — Modify an Order

```python
trade_client.modify_order(
    order=order,
    quantity=200,            # New quantity
    limit_price=151.0,       # New limit
    aux_price=141.0,         # New stop trigger (for STP/STP_LMT)
)
```

You can modify an order while it is in `Submitted` or `PartiallyFilled` state. After submission, the SDK updates the local `order` object with the new values.

## `cancel_order` — Cancel an Order

```python
trade_client.cancel_order(account=client_config.account, id=order.id)
```

`cancel_order` is async — the order may transition through `PendingCancel` before reaching `Cancelled`.

---

## Order Queries

### `get_orders` — Filtered Order List

```python
from tigeropen.common.consts import OrderStatus

orders = trade_client.get_orders(
    account=client_config.account,
    sec_type='STK',
    symbol='AAPL',
    start_time='2025-06-01',
    end_time='2025-06-30',
    states=['Filled', 'PartiallyFilled'],
    limit=100,
    is_brief=False,
)
for o in orders:
    print(f"{o.id} {o.symbol} {o.action} {o.quantity}@{o.limit_price} "
          f"status={o.status} filled={o.filled_quantity}")
```

Common parameters: `account`, `sec_type`, `symbol`, `start_time`, `end_time`, `states` (list of `OrderStatus`), `limit`, `from_id` (pagination cursor — pass the smallest `id` from the previous page).

### `get_order` — Single Order

```python
order = trade_client.get_order(account=client_config.account, id=order_id)
```

### `get_open_orders`

```python
open_orders = trade_client.get_open_orders(
    account=client_config.account, sec_type='STK',
)
# Active orders (status NEW / Submitted / PartiallyFilled / PendingCancel)
```

### `get_filled_orders`

```python
filled = trade_client.get_filled_orders(
    account=client_config.account,
    sec_type='STK',
    start_time='2025-06-01',
    end_time='2025-06-30',
)
```

### `get_cancelled_orders`

```python
cancelled = trade_client.get_cancelled_orders(
    account=client_config.account,
    start_time='2025-06-01',
    end_time='2025-06-30',
)
```

### `get_transactions` — Per-fill Detail

```python
txs = trade_client.get_transactions(
    account=client_config.account,
    order_id=order_id,           # filter by order
    # symbol='AAPL',             # or by symbol
    # start_time='2025-06-01', end_time='2025-06-30',
    limit=100,
)
for t in txs:
    print(f"{t.symbol} {t.action} qty={t.filled_quantity}@{t.filled_price} "
          f"time={t.transacted_at} commission={t.commission}")
```

A single order can produce multiple transaction rows (one per fill). Use this for accurate average-fill-price calculation.

---

## Account & Asset Queries

### `get_prime_assets` — Account Asset Summary

```python
assets = trade_client.get_prime_assets(
    account=client_config.account,
    base_currency='USD',
    consolidated=False,
)
# Returns PortfolioAccount; assets.segments is a dict keyed by segment code.
```

For U.S. accounts, segment codes are typically `'S'` (Securities) and `'C'` (Cash). See [quickstart.md → Object Reference](quickstart.md#portfolioaccount-returned-by-get_prime_assets) for the full attribute list.

```python
seg = assets.segments.get('S') or assets.segments.get('C')
print(f"Net liquidation: {seg.net_liquidation}")
print(f"Cash available: {seg.cash_available_for_trade}")
print(f"Buying power:  {seg.buying_power}")
print(f"Init margin:   {seg.init_margin}")
print(f"Maint margin:  {seg.maintain_margin}")

for ccy, ca in seg.currency_assets.items():
    print(f"  {ccy}: cash={ca.cash_balance}, gross_pos={ca.gross_position_value}")
```

### `get_positions`

```python
positions = trade_client.get_positions(
    account=client_config.account,
    sec_type='STK',          # or 'OPT' for options
    # symbol='AAPL',
    # expiry='20250829',
    # strike=150.0,
    # put_call='CALL',
)
for p in positions:
    print(f"{p.contract.symbol} qty={p.quantity} cost={p.average_cost} "
          f"px={p.market_price} pnl={p.unrealized_pnl}")
```

`Position` attributes are listed in [quickstart.md → Position](quickstart.md#position).

### `get_segment_fund_available` — Transferable Funds

```python
# ⚠️ No account or to_segment parameter — only from_segment and currency
items = trade_client.get_segment_fund_available(
    from_segment='SEC',    # optional: filter by source segment
    currency='USD',
)
# Each item: from_segment, to_segment, currency, amount
```

Tells you how much cash can be moved between segments (e.g. Securities ↔ Cash) right now.

### `get_estimate_tradable_quantity`

```python
# ⚠️ Accepts a pre-built order object, NOT keyword args for symbol/action/price
order = limit_order(account=cfg.account, contract=contract,
                    action='BUY', quantity=1, limit_price=150.0)
est = trade_client.get_estimate_tradable_quantity(order)
# est.tradable_quantity, est.financing_quantity, est.position_quantity
```

Use this before placing an order to size correctly without exceeding buying power.

### `get_funding_history`

```python
# ⚠️ Only accepts seg_type — no account/currency/start_time/end_time/page params
history = trade_client.get_funding_history(seg_type='SEC')  # SEC / FUT / ALL
# Returns funding events: deposits, withdrawals, transfers
```

### `get_fund_details`

```python
# Use this for filtered history with date range and currency
details = trade_client.get_fund_details(
    seg_types=['SEC'],          # required, list of segment types
    account=client_config.account,
    currency='USD',
    start_date='2025-01-01',   # note: start_date / end_date, NOT start_time/end_time
    end_date='2025-06-30',
    limit=100,
)
# Returns detailed cash-flow rows (commissions, dividends, interest, transfers, etc.)
```

---

## End-to-End Example: Buy 100 AAPL at Limit, Track Fill

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.trade.trade_client import TradeClient
from tigeropen.common.util.contract_utils import stock_contract
from tigeropen.common.util.order_utils import limit_order

cfg = TigerOpenClientConfig(props_path='/path/to/config/')
trade = TradeClient(cfg)

# 1. Build contract and order
contract = stock_contract(symbol='AAPL', currency='USD')
order = limit_order(
    account=cfg.account, contract=contract,
    action='BUY', quantity=100, limit_price=150.0,
)

# 2. (Live only) Confirm with user before this line
trade.place_order(order)
print(f"Submitted order {order.id}")

# 3. Poll for terminal state
import time
TERMINAL = {'Filled', 'Cancelled', 'Inactive', 'Rejected', 'Expired'}
while True:
    o = trade.get_order(account=cfg.account, id=order.id)
    print(f"  status={o.status} filled={o.filled_quantity}/{o.quantity}")
    if o.status in TERMINAL:
        break
    time.sleep(1)

print(f"Final: {o.status}, avg_fill_price={o.avg_fill_price}")
```

For real applications, prefer the push-based order subscription in [push.md](push.md) over polling.

---

## US-Only Constraints (Recap)

- Multi-leg combo orders (`MLEG` security type) are **not** supported.
- Algorithmic orders (TWAP / VWAP) are **not** supported.
- Trailing-stop (`TRAIL`) is **not** in scope for the `TBUS` license.
- Only `MKT`, `LMT`, `STP`, `STP_LMT`, plus auction variants (`auction_limit_order`, `auction_market_order`) are available.
- All currencies are `USD`. There is no FX trading endpoint.
- All instruments are U.S. — see [quickstart.md](quickstart.md#scope) for the full scope matrix.
