# TradeUP OpenAPI — Trading (Java, US Market)

> Reference for placing, modifying, canceling, previewing, and querying U.S. equity and options orders via the Java SDK. For account / asset queries, see [account.md](account.md).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Safety Rules

> **Default to Paper Trading.** Never place a Live order without explicit user confirmation.

| Feature | Paper | Live |
|---------|-------|------|
| Funds | Virtual, no risk | Real money |
| `accountType` | `PAPER` | `STANDARD` |
| Default | **Yes** | User must explicitly request |

### Live Order Workflow

Every step is **mandatory** — skip any and do NOT place the order:

1. **Verify account**: call the accounts endpoint and pick a non-`PAPER` account.
2. **Preview order**: call `PreviewOrderRequest` and show the estimated commission and margin impact to the user.
3. **Wait for explicit user confirmation**: display order details in a table (symbol, action, quantity, price, account, `outsideRth`, estimated commission), then **stop and wait**. Do **NOT** call `PlaceOrderRequest` until the user explicitly replies to confirm (e.g. "yes", "confirm", "go ahead").
4. **Submit**: `client.execute(PlaceOrderRequest...)`. A successful response means *submitted*, not *filled*.
5. **Confirm fill**: poll `OrderRequest.newGetOrderRequest(...)` or subscribe to order push (see [push.md](push.md)) until terminal state.

### Sensitive Data Handling

- Never log the `privateKey` or `secretKey` fields.
- Do not commit `tiger_openapi_config.properties` to version control.

---

## Initialize

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;

ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
cfg.configFilePath = "/Users/demo/props/";
TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);
```

---

## Build a Contract

```java
import com.tigerbrokers.stock.openapi.client.https.domain.contract.item.ContractItem;
import com.tigerbrokers.stock.openapi.client.struct.enums.SecType;
import com.tigerbrokers.stock.openapi.client.struct.enums.Currency;

// Stock / ETF
ContractItem stk = ContractItem.buildStockContract("AAPL", Currency.USD.name());

// Option (full identifier)
ContractItem opt = ContractItem.buildOptionContract("AAPL  250829C00150000");

// Option from human-readable parts
ContractItem opt2 = ContractItem.buildOptionContract(
    "AAPL", "20250829", 150.0, "CALL", Currency.USD.name()
);
```

### Fetch a Contract from the Server

```java
import com.tigerbrokers.stock.openapi.client.https.request.contract.ContractsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.contract.ContractsResponse;
import java.util.Arrays;

ContractsResponse stocks = client.execute(
    ContractsRequest.newRequest(Arrays.asList("AAPL", "TSLA"), SecType.STK.name())
);

import com.tigerbrokers.stock.openapi.client.https.request.contract.ContractRequest;
import com.tigerbrokers.stock.openapi.client.https.response.contract.ContractResponse;

ContractResponse one = client.execute(
    ContractRequest.newRequest("AAPL", SecType.STK.name())
);
```

---

## Place an Order — Strongly Typed Builder

```java
import com.tigerbrokers.stock.openapi.client.https.domain.trade.item.PlaceModifyOrderItem;
import com.tigerbrokers.stock.openapi.client.https.request.trade.PlaceOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.ActionType;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderType;
import com.tigerbrokers.stock.openapi.client.struct.enums.TimeInForce;
import com.tigerbrokers.stock.openapi.client.util.builder.AccountParamBuilder;

ContractItem contract = ContractItem.buildStockContract("AAPL", "USD");

// Limit BUY
PlaceModifyOrderItem.Builder builder = PlaceModifyOrderItem.buildOrderItem()
    .account(cfg.defaultAccount)
    .contract(contract)
    .action(ActionType.BUY)
    .orderType(OrderType.LMT)
    .totalQuantity(100)
    .limitPrice(150.0)
    .timeInForce(TimeInForce.DAY)
    .outsideRth(false);

TradeOrderResponse resp = client.execute(
    PlaceOrderRequest.newRequest(builder.build())
);
System.out.println("Submitted order id: " + resp.getId());
```

### Order Type Cookbook

```java
// Market BUY
PlaceModifyOrderItem mkt = PlaceModifyOrderItem.buildOrderItem()
    .account(cfg.defaultAccount).contract(contract)
    .action(ActionType.BUY).orderType(OrderType.MKT)
    .totalQuantity(100).build();

// Stop SELL (trigger 140, becomes market when triggered)
PlaceModifyOrderItem stp = PlaceModifyOrderItem.buildOrderItem()
    .account(cfg.defaultAccount).contract(contract)
    .action(ActionType.SELL).orderType(OrderType.STP)
    .totalQuantity(100).auxPrice(140.0).build();

// Stop-Limit SELL (trigger 140, limit 139.5)
PlaceModifyOrderItem stpl = PlaceModifyOrderItem.buildOrderItem()
    .account(cfg.defaultAccount).contract(contract)
    .action(ActionType.SELL).orderType(OrderType.STP_LMT)
    .totalQuantity(100).auxPrice(140.0).limitPrice(139.5).build();

// Fractional / cash-amount BUY (Live only) — set cashAmount, leave totalQuantity unset
PlaceModifyOrderItem cash = PlaceModifyOrderItem.buildOrderItem()
    .account(cfg.defaultAccount).contract(contract)
    .action(ActionType.BUY).orderType(OrderType.MKT)
    .cashAmount(5000.0).build();

// Extended hours (LMT only) — set outsideRth=true
PlaceModifyOrderItem ext = PlaceModifyOrderItem.buildOrderItem()
    .account(cfg.defaultAccount).contract(contract)
    .action(ActionType.BUY).orderType(OrderType.LMT)
    .totalQuantity(100).limitPrice(150.0)
    .outsideRth(true).build();
```

### Cautions

1. `MKT` and `STP` do not support extended hours. `outsideRth=true` is rejected.
2. `MKT` and Paper Trading do not support `TimeInForce.GTC`.
3. Cannot directly flip from long to short. Close existing position first.
4. Index options other than IWM / SPY / QQQ allow only Friday expiries.

---

## Preview Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.PreviewOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.PreviewOrderResponse;

PreviewOrderResponse preview = client.execute(
    PreviewOrderRequest.newRequest(builder.build())
);
// preview.getCommission() — estimated commission
// preview.getInitMarginBefore() / getInitMarginAfter() — margin impact
```

Use this before live submissions to print expected commission and margin requirements.

---

## Modify Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.ModifyOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderResponse;

PlaceModifyOrderItem mod = PlaceModifyOrderItem.buildOrderItem()
    .id(orderId)
    .account(cfg.defaultAccount)
    .totalQuantity(200)               // new quantity
    .limitPrice(151.0)                // new limit
    .build();

TradeOrderResponse modResp = client.execute(
    ModifyOrderRequest.newRequest(mod)
);
```

You can modify orders in `Submitted` or `PartiallyFilled` state.

## Cancel Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.CancelOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderResponse;

TradeOrderResponse cancelResp = client.execute(
    CancelOrderRequest.newRequest(cfg.defaultAccount, orderId)
);
```

`cancel_order` is async — the order may transition through `PendingCancel` before reaching `Cancelled`.

---

## Order Queries

### List Orders (filtered)

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.OrdersRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.OrdersResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderStatus;
import java.util.Arrays;

OrdersResponse orders = client.execute(
    OrdersRequest.newRequest(cfg.defaultAccount,
        Arrays.asList(OrderStatus.Filled, OrderStatus.PartiallyFilled),
        "AAPL",                        // symbol filter
        SecType.STK.name(),
        "2025-06-01", "2025-06-30",
        100,                           // limit
        false                          // isBrief
    )
);
```

### Get a Single Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.OrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.OrderResponse;

OrderResponse one = client.execute(
    OrderRequest.newGetOrderRequest(cfg.defaultAccount, orderId)
);
```

### Open Orders / Active Orders

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.ActiveOrdersRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.OrdersResponse;

OrdersResponse open = client.execute(
    ActiveOrdersRequest.newRequest(cfg.defaultAccount, SecType.STK.name())
);
```

### Filled Orders

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.FilledOrdersRequest;

OrdersResponse filled = client.execute(
    FilledOrdersRequest.newRequest(cfg.defaultAccount,
        SecType.STK.name(),
        "2025-06-01", "2025-06-30")
);
```

### Inactive (Cancelled / Rejected / Expired)

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.InactiveOrdersRequest;

OrdersResponse inactive = client.execute(
    InactiveOrdersRequest.newRequest(cfg.defaultAccount,
        "2025-06-01", "2025-06-30")
);
```

### Transactions (per-fill detail)

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.TransactionsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TransactionsResponse;

TransactionsResponse txs = client.execute(
    TransactionsRequest.newRequest(cfg.defaultAccount,
        SecType.STK.name(),
        "AAPL",
        "2025-06-01", "2025-06-30",
        100  /* limit */)
);
// Each row: orderId, symbol, action, filledQuantity, filledPrice,
//           transactedAt, commission, fee
```

A single order can produce multiple transaction rows (one per fill). Use this for accurate average-fill-price calculation.

---

## End-to-End Example

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;
import com.tigerbrokers.stock.openapi.client.https.domain.contract.item.ContractItem;
import com.tigerbrokers.stock.openapi.client.https.domain.trade.item.PlaceModifyOrderItem;
import com.tigerbrokers.stock.openapi.client.https.request.trade.OrderRequest;
import com.tigerbrokers.stock.openapi.client.https.request.trade.PlaceOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.OrderResponse;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.ActionType;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderStatus;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderType;
import com.tigerbrokers.stock.openapi.client.struct.enums.TimeInForce;
import java.util.Arrays;

public class BuyAaplLimit {
    public static void main(String[] args) throws InterruptedException {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        ContractItem contract = ContractItem.buildStockContract("AAPL", "USD");
        PlaceModifyOrderItem item = PlaceModifyOrderItem.buildOrderItem()
            .account(cfg.defaultAccount)
            .contract(contract)
            .action(ActionType.BUY)
            .orderType(OrderType.LMT)
            .totalQuantity(100)
            .limitPrice(150.0)
            .timeInForce(TimeInForce.DAY)
            .build();

        // (Live only) confirm with user before this line
        TradeOrderResponse submitted = client.execute(PlaceOrderRequest.newRequest(item));
        long id = submitted.getId();
        System.out.println("Submitted order id=" + id);

        // Poll for terminal state
        java.util.Set<OrderStatus> terminal = new java.util.HashSet<>(Arrays.asList(
            OrderStatus.Filled, OrderStatus.Cancelled,
            OrderStatus.Inactive, OrderStatus.Expired));

        while (true) {
            OrderResponse resp = client.execute(
                OrderRequest.newGetOrderRequest(cfg.defaultAccount, id));
            OrderStatus st = OrderStatus.valueOf(resp.getStatus());
            System.out.println("status=" + st + " filled=" + resp.getFilledQuantity());
            if (terminal.contains(st)) break;
            Thread.sleep(1000);
        }
    }
}
```

For real applications, prefer order push (see [push.md](push.md)) over polling.

---

## US-Only Constraints

- Multi-leg combo orders (`MLEG`) are **not** supported.
- Algorithmic orders (TWAP / VWAP) are **not** supported.
- Trailing stop (`TRAIL`) is not in scope for the `TBUS` license.
- Only `MKT`, `LMT`, `STP`, `STP_LMT` are available.
- Currencies are `USD` only.
