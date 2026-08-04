# TradeUP OpenAPI — Real-time Push (Python, US Market)

> Reference for streaming subscriptions via `PushClient`. Covers stock and option quotes, depth, ticks, and account-level events (orders, positions, assets, transactions).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Create Push Client

```python
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.push.push_client import PushClient

client_config = TigerOpenClientConfig(props_path='/path/to/your/config/')
protocol, host, port = client_config.socket_host_port
push_client = PushClient(
    host, port,
    use_ssl=(protocol == 'ssl'),
    use_protobuf=True,
    client_config=client_config,
)
```

> Pass `client_config` — required for features such as `use_full_tick`. Protobuf is the default and recommended protocol.

---

## Callback Functions

### Quote Change

```python
def on_quote_changed(frame):
    """Stock quote update."""
    # In protobuf mode, fields are camelCase.
    print(f"{frame.symbol}: price={frame.latestPrice}, volume={frame.volume}")
    # Common fields: symbol, latestPrice, volume, amount,
    #   open, high, low, preClose, latestTime, marketStatus, identifier
    # Extended hours marker: hourTradingTag
```

### BBO (Best Bid / Offer) Change

```python
def on_quote_bbo_changed(frame):
    print(f"{frame.symbol}: bid={frame.bid_price}x{frame.bid_size}, "
          f"ask={frame.ask_price}x{frame.ask_size}")
    # Fields: symbol, bid_price, bid_size, ask_price, ask_size
```

> `quote_bbo_changed` and `quote_changed` are **separate** callbacks. The first emits BBO updates only; the second emits last-trade and aggregate fields.

### Depth Quote Change (Level 2)

```python
def on_depth_quote(frame):
    print(f"{frame.symbol}: asks={frame.asks}, bids={frame.bids}")
    # asks/bids are lists of [price, volume, order_count]
```

Requires the `usStockQuoteLv2Totalview` permission.

### Trade Tick

```python
def on_tick(frame):
    print(f"{frame.symbol}: price={frame.price}, volume={frame.volume}, "
          f"time={frame.time}")
    # Fields: symbol, price, volume, time, type, sn
```

### Full Trade Tick (with history backfill)

```python
def on_full_tick(frame):
    print(f"{frame.symbol}: price={frame.price}, volume={frame.volume}")
    # Requires use_full_tick=True and client_config passed to PushClient.
```

### Order Change

```python
def on_order_changed(frame):
    print(f"Order {frame.id}: symbol={frame.symbol}, status={frame.status}, "
          f"action={frame.action}, filled={frame.filled_quantity}/{frame.quantity}")
    # Fields: id, order_id, symbol, sec_type, action, order_type, status,
    #   quantity, filled_quantity, avg_fill_price, limit_price, aux_price,
    #   trade_time, time_in_force, outside_rth, cancel_status, replace_status
```

### Position Change

```python
def on_position_changed(frame):
    print(f"{frame.symbol}: qty={frame.quantity}, cost={frame.average_cost}, "
          f"price={frame.latest_price}, pnl={frame.unrealized_pnl}")
    # Fields: symbol, sec_type, market, currency, quantity, average_cost,
    #   latest_price, market_value, unrealized_pnl, realized_pnl
```

### Asset Change

```python
def on_asset_changed(frame):
    print(f"Net: {frame.net_liquidation}, Available: {frame.available_funds}")
    # Fields: net_liquidation, available_funds, excess_liquidity, buying_power,
    #   cash_balance, init_margin, maintain_margin, realized_pnl, unrealized_pnl
```

### Transaction (Per-fill)

```python
def on_transaction_changed(frame):
    print(f"Order {frame.order_id}: filled {frame.filled_quantity} @ {frame.filled_price}")
    # Fields: order_id, filled_price, filled_quantity, transact_time
```

### Top Ranking Change

```python
def on_stock_top_changed(frame):
    print(frame)

def on_option_top_changed(frame):
    print(frame)
```

### Connection / Lifecycle Callbacks

```python
def on_connected(frame=None):
    """Connection established. Re-subscribe here after a reconnect."""
    print("Push connected")
    push_client.subscribe_quote(['AAPL', 'TSLA'])

def on_disconnected(frame=None):
    """Disconnected. PushClient auto-reconnects, but subscriptions are NOT auto-restored."""
    print("Push disconnected; will auto-reconnect")

def on_error(frame):
    print(f"Push error: {frame}")

def on_kickout(frame):
    """Kicked out by a newer connection on the same tiger_id."""
    print(f"Kicked out: {frame}")
```

---

## Register Callbacks & Connect

```python
# Quote streams
push_client.quote_changed = on_quote_changed
push_client.quote_bbo_changed = on_quote_bbo_changed
push_client.quote_depth_changed = on_depth_quote
push_client.tick_changed = on_tick
push_client.full_tick_changed = on_full_tick

# Account streams
push_client.order_changed = on_order_changed
push_client.position_changed = on_position_changed
push_client.asset_changed = on_asset_changed
push_client.transaction_changed = on_transaction_changed

# Top ranking streams
push_client.stock_top_changed = on_stock_top_changed
push_client.option_top_changed = on_option_top_changed

# Connection lifecycle
push_client.connect_callback = on_connected
push_client.disconnect_callback = on_disconnected
push_client.error_callback = on_error
push_client.kickout_callback = on_kickout

# Connect
push_client.connect(client_config.tiger_id, client_config.private_key)
```

---

## Subscribe APIs

### Stock Quotes

```python
push_client.subscribe_quote(['AAPL', 'TSLA', 'MSFT'])
push_client.unsubscribe_quote(['AAPL'])
```

### Option Quotes

```python
# Two formats are supported:

# 1. subscribe_option uses space-separated parts: SYMBOL EXPIRY STRIKE PUT_CALL
push_client.subscribe_option(['AAPL 20250829 150.0 CALL'])

# 2. subscribe_quote also accepts OCC identifiers
push_client.subscribe_quote(['AAPL  250829C00150000'])

push_client.unsubscribe_quote(['AAPL  250829C00150000'])
```

### Depth Quotes

```python
push_client.subscribe_depth_quote(['AAPL'])  # requires L2 permission
push_client.unsubscribe_depth_quote(['AAPL'])
```

### Trade Ticks

```python
push_client.subscribe_tick(['AAPL'])
push_client.unsubscribe_tick(['AAPL'])
```

### Full Trade Tick (with history)

```python
# ⚠️ No subscribe_full_trade_tick() method — enable via flag + subscribe_quote
push_client.use_full_tick = True             # must be set before connect()
# Then use the normal quote subscription; full ticks arrive on full_tick_changed
push_client.subscribe_quote(['AAPL'])
# Pushes arrive on push_client.full_tick_changed
```

### Top Ranking Streams

```python
from tigeropen.common.consts import StockRankingIndicator, OptionRankingIndicator

push_client.subscribe_stock_top(
    'US',
    indicators=[StockRankingIndicator.Amount, StockRankingIndicator.ChangeRate],
)
push_client.unsubscribe_stock_top('US')

push_client.subscribe_option_top(
    'US',
    indicators=[OptionRankingIndicator.Volume, OptionRankingIndicator.OpenInt],
)
push_client.unsubscribe_option_top('US')
```

`StockRankingIndicator`: `ChangeRate`, `ChangeRate5Min`, `TurnoverRate`, `Amount`, `Volume`, `Amplitude`.
`OptionRankingIndicator`: `BigOrder`, `Volume`, `Amount`, `OpenInt`.

### Account-level Subscriptions

```python
# Order status changes
push_client.subscribe_order()
push_client.unsubscribe_order()

# Position updates
push_client.subscribe_position()
push_client.unsubscribe_position()

# Asset / portfolio changes
push_client.subscribe_asset()
push_client.unsubscribe_asset()

# Per-fill transactions
push_client.subscribe_transaction()
push_client.unsubscribe_transaction()
```

These streams are tied to the connected account. Order, position, and asset events also auto-push after connect; explicit `subscribe_*()` calls re-arm them after reconnects.

### Query Subscribed Symbols

`query_subscribed_quote()` only *sends* the request — it returns `None`. The result
arrives on `query_subscribed_callback`, so bind the callback before calling it.

```python
import time

def query_subscribed_callback(data):
    # data example:
    # {'subscribed_symbols': ['QQQ'], 'limit': 1200, 'used': 1,
    #  'symbol_focus_keys': {'qqq': ['latest_price', 'volume', ...]},
    #  'subscribed_quote_depth_symbols': ['XYZX'], 'quote_depth_limit': 20, 'quote_depth_used': 1,
    #  'subscribed_trade_tick_symbols': ['QQQ'], 'trade_tick_limit': 1200, 'trade_tick_used': 3}
    print(f"subscribed symbols: {data['subscribed_symbols']}")

push_client.query_subscribed_callback = query_subscribed_callback
push_client.connect(client_config.tiger_id, client_config.private_key)
push_client.subscribe_quote(['QQQ'])

push_client.query_subscribed_quote()   # request; result goes to the callback
time.sleep(10)
```

---

## Disconnect

```python
push_client.disconnect()
```

---

## Complete Example

```python
import time
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.push.push_client import PushClient

config = TigerOpenClientConfig(props_path='/path/to/your/config/')
protocol, host, port = config.socket_host_port
push_client = PushClient(
    host, port,
    use_ssl=(protocol == 'ssl'),
    use_protobuf=True,
    client_config=config,
)

def on_quote(frame):
    print(f"{frame.symbol}: {frame.latestPrice}")

def on_quote_bbo(frame):
    print(f"{frame.symbol}: bid={frame.bid_price}, ask={frame.ask_price}")

def on_order(frame):
    print(f"Order {frame.id}: {frame.status}, filled={frame.filled_quantity}")

def on_position(frame):
    print(f"{frame.symbol}: qty={frame.quantity}, pnl={frame.unrealized_pnl}")

def on_asset(frame):
    print(f"Net: {frame.net_liquidation}, Available: {frame.available_funds}")

def on_connected(frame=None):
    print("Connected. Subscribing...")
    push_client.subscribe_quote(['AAPL', 'TSLA', 'SPY'])
    push_client.subscribe_order()
    push_client.subscribe_position()
    push_client.subscribe_asset()

def on_disconnected(frame=None):
    print("Disconnected; will auto-reconnect")

push_client.quote_changed = on_quote
push_client.quote_bbo_changed = on_quote_bbo
push_client.order_changed = on_order
push_client.position_changed = on_position
push_client.asset_changed = on_asset
push_client.connect_callback = on_connected
push_client.disconnect_callback = on_disconnected

push_client.connect(config.tiger_id, config.private_key)

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    push_client.disconnect()
    print("Disconnected")
```

---

## Reconnection Pattern

`PushClient` auto-reconnects after a network drop, but subscriptions do **not** automatically resume. Re-subscribe inside `connect_callback`:

```python
def on_connected(frame=None):
    print("(Re)connected; resubscribing...")
    push_client.subscribe_quote(['AAPL', 'TSLA'])
    push_client.subscribe_order()
    push_client.subscribe_position()
    push_client.subscribe_asset()

push_client.connect_callback = on_connected
```

---

## Subscription Limits

Limits scale with your quote permission tier (based on assets / volume):

| Tier | Standard subs | Depth subs |
|------|---------------|------------|
| Base | 20 | 10 |
| Advanced ($50K+) | 100 | 50 |
| Top ($1M+) | 2000 | 500 |

---

## All Callback Properties

| Callback | Description |
|----------|-------------|
| `quote_changed` | Quote (price / volume) updates |
| `quote_bbo_changed` | Best bid / offer updates |
| `quote_depth_changed` | Level-2 depth updates |
| `tick_changed` | Trade ticks |
| `full_tick_changed` | Full ticks with backfill (`use_full_tick=True` required) |
| `order_changed` | Order status changes |
| `position_changed` | Position updates |
| `asset_changed` | Asset / portfolio changes |
| `transaction_changed` | Per-fill transactions |
| `stock_top_changed` | Stock hot-ranking updates |
| `option_top_changed` | Option hot-ranking updates |
| `connect_callback` | Connected |
| `disconnect_callback` | Disconnected (auto-reconnects) |
| `error_callback` | Error |
| `kickout_callback` | Kicked out by a new connection |
| `subscribe_callback` | Subscribe result |
| `unsubscribe_callback` | Unsubscribe result |
| `heartbeat_callback` | Heartbeat |

---

## Notes

- Only **one push connection per `tiger_id`**. A new connection on the same tiger_id kicks the old one (`kickout_callback`).
- Order, position, and asset events auto-push once after connect.
- Quote and depth subscriptions require corresponding market-data permissions.
- Set `use_full_tick = True` *before* `connect()`, and `PushClient` must be constructed with `client_config`.
- `subscribe_option` uses space-separated `'AAPL 20250829 150.0 CALL'`; `subscribe_quote` uses OCC `'AAPL  250829C00150000'`. Don't mix them.
- `subscribe_stock_top` / `subscribe_option_top` always need a `market` argument (`'US'`).
- Re-subscribe everything inside `connect_callback` to survive auto-reconnects.
