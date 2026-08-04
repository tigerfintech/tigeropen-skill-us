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
2. **Preview order**: call `TradeOrderPreviewRequest` and show the estimated commission and margin impact to the user.
3. **Wait for explicit user confirmation**: display order details in a table (symbol, action, quantity, price, account, `outsideRth`, estimated commission), then **stop and wait**. Do **NOT** submit the `TradeOrderRequest` until the user explicitly replies to confirm (e.g. "yes", "confirm", "go ahead").
4. **Submit**: `client.execute(tradeOrderRequest)`. A successful response means *submitted*, not *filled*.
5. **Confirm fill**: poll `QuerySingleOrderRequest` or subscribe to order push (see [push.md](push.md)) until terminal state.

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
// Signature is (symbol, expiry, strike, right) — there is no currency overload
ContractItem opt2 = ContractItem.buildOptionContract(
    "AAPL", "20260821", 150.0D, "CALL");
```

### Fetch a Contract from the Server

```java
import com.tigerbrokers.stock.openapi.client.https.request.contract.ContractsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.contract.ContractsResponse;
import java.util.Arrays;

import com.tigerbrokers.stock.openapi.client.https.domain.contract.model.ContractsModel;

// newRequest takes a ContractsModel
ContractsResponse stocks = client.execute(
    ContractsRequest.newRequest(
        new ContractsModel(Arrays.asList("AAPL", "TSLA"), SecType.STK.name())));

import com.tigerbrokers.stock.openapi.client.https.request.contract.ContractRequest;
import com.tigerbrokers.stock.openapi.client.https.response.contract.ContractResponse;

import com.tigerbrokers.stock.openapi.client.https.domain.contract.model.ContractModel;

// newRequest takes a ContractModel
ContractResponse oneContract = client.execute(
    ContractRequest.newRequest(new ContractModel("AAPL", SecType.STK.name())));
```

---

## Place an Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.TradeOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.contract.item.ContractItem;
import com.tigerbrokers.stock.openapi.client.struct.enums.ActionType;
import com.tigerbrokers.stock.openapi.client.struct.enums.TimeInForce;

ContractItem contract = ContractItem.buildStockContract("AAPL", "USD");

// Limit BUY — TradeOrderRequest.buildLimitOrder(account, contract, action, qty, limitPrice)
TradeOrderRequest request = TradeOrderRequest.buildLimitOrder(
        cfg.defaultAccount, contract, ActionType.BUY, 100, 150.0);
request.setTimeInForce(TimeInForce.DAY).setOutsideRth(false);

TradeOrderResponse resp = client.execute(request);
if (resp.isSuccess()) {
    System.out.println("Submitted order id: " + resp.getItem().getId());
}
```

> There is no `PlaceModifyOrderItem` builder and no `PlaceOrderRequest` class.
> Orders are built with the `TradeOrderRequest.buildXxxOrder(...)` static factories,
> then adjusted through fluent setters (`setTimeInForce`, `setOutsideRth`,
> `setUserMark`, `setLang`, `setSecretKey`). The order id is read from
> `resp.getItem().getId()`.

### Order Type Cookbook

```java
// Market BUY
TradeOrderRequest mkt = TradeOrderRequest.buildMarketOrder(
        cfg.defaultAccount, contract, ActionType.BUY, 100);

// Stop SELL (trigger 140, becomes market when triggered)
TradeOrderRequest stp = TradeOrderRequest.buildStopOrder(
        cfg.defaultAccount, contract, ActionType.SELL, 100, 140.0);

// Stop-Limit SELL (trigger 140, limit 139.5)
TradeOrderRequest stpl = TradeOrderRequest.buildStopLimitOrder(
        cfg.defaultAccount, contract, ActionType.SELL, 100, 139.5, 140.0);

// Fractional / cash-amount BUY (Live only)
TradeOrderRequest cash = TradeOrderRequest.buildAmountOrder(
        cfg.defaultAccount, contract, ActionType.BUY, 5000.0);

// Extended hours (LMT only) — set outsideRth on the request
TradeOrderRequest ext = TradeOrderRequest.buildLimitOrder(
        cfg.defaultAccount, contract, ActionType.BUY, 100, 150.0);
ext.setOutsideRth(true);
```

`buildStopLimitOrder` takes `(account, contract, action, quantity, limitPrice, auxPrice)` —
the limit price comes **before** the stop trigger price.

### Cautions

1. `MKT` and `STP` do not support extended hours. `outsideRth=true` is rejected.
2. `MKT` and Paper Trading do not support `TimeInForce.GTC`.
3. Cannot directly flip from long to short. Close existing position first.
4. Index options other than IWM / SPY / QQQ allow only Friday expiries.

---

## Preview Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.TradeOrderPreviewRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderPreviewResponse;

// Same buildXxxOrder factories as TradeOrderRequest, on the preview class
TradeOrderPreviewRequest previewRequest = TradeOrderPreviewRequest.buildLimitOrder(
        cfg.defaultAccount, contract, ActionType.BUY, 100, 150.0);
TradeOrderPreviewResponse preview = client.execute(previewRequest);

// Read the estimate from getItem():
// preview.getItem().getCommission()
// preview.getItem().getInitMarginBefore() / getInitMargin() — margin impact
```

> The classes are `TradeOrderPreviewRequest` / `TradeOrderPreviewResponse`;
> there is no `PreviewOrderRequest`. Values live under `getItem()`.

Use this before live submissions to print expected commission and margin requirements.

---

## Modify Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.TigerHttpRequest;
import com.tigerbrokers.stock.openapi.client.https.response.TigerHttpResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.MethodName;
import com.tigerbrokers.stock.openapi.client.util.builder.TradeParamBuilder;
import com.alibaba.fastjson.JSON;
import com.alibaba.fastjson.JSONObject;

long orderId = 100000000000000001L;

// Modify goes through TigerHttpRequest(MethodName.MODIFY_ORDER) + TradeParamBuilder
TigerHttpRequest modRequest = new TigerHttpRequest(MethodName.MODIFY_ORDER);
modRequest.setBizContent(TradeParamBuilder.instance()
        .account(cfg.defaultAccount)
        .id(orderId)
        .totalQuantity(200)      // new quantity
        .limitPrice(151.0)       // new limit
        .buildJson());
TigerHttpResponse modResp = client.execute(modRequest);
Long modifiedId = JSON.parseObject(modResp.getData()).getLong("id");
```

> There is no `ModifyOrderRequest` class and no `PlaceModifyOrderItem` builder.

You can modify orders while they are still working (e.g. `Submitted`).
Note the SDK's `OrderStatus` enum has no `PartiallyFilled` or `Expired` member;
its values are `Invalid`, `Initial`, `PendingCancel`, `Cancelled`, `Submitted`,
`Filled`, `Inactive`, `PendingSubmit`.

## Cancel Order

```java
long orderId = 100000000000000001L;

// Cancel goes through TigerHttpRequest(MethodName.CANCEL_ORDER)
TigerHttpRequest cancelRequest = new TigerHttpRequest(MethodName.CANCEL_ORDER);
cancelRequest.setBizContent(TradeParamBuilder.instance()
        .account(cfg.defaultAccount)
        .id(orderId)
        .buildJson());
TigerHttpResponse cancelResp = client.execute(cancelRequest);
```

> There is no `CancelOrderRequest` class.

`cancel_order` is async — the order may transition through `PendingCancel` before reaching `Cancelled`.

---

## Order Queries

### List Orders (filtered)

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.QueryOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.BatchOrderResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.trade.item.BatchOrderItem;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderStatus;
import com.tigerbrokers.stock.openapi.client.struct.enums.SecType;
import com.tigerbrokers.stock.openapi.client.util.builder.AccountParamBuilder;
import java.util.Arrays;

// All order-list queries use QueryOrderRequest(MethodName.X) + AccountParamBuilder
QueryOrderRequest ordersRequest = new QueryOrderRequest(MethodName.ORDERS);
ordersRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .secType(SecType.STK)
        .symbol("AAPL")
        .states(Arrays.asList(OrderStatus.Filled.name(), OrderStatus.Submitted.name()))
        .limit(100)
        .isBrief(false)
        .buildJson());
BatchOrderResponse orders = client.execute(ordersRequest);
BatchOrderItem orderPage = orders.getItem();
```

> There are no `OrdersRequest` / `ActiveOrdersRequest` / `FilledOrdersRequest` /
> `InactiveOrdersRequest` / `TransactionsRequest` classes. Every list query is
> `QueryOrderRequest` with a different `MethodName`, and the response is
> `BatchOrderResponse` (data under `getItem()`).

### Get a Single Order

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.QuerySingleOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.SingleOrderResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.trade.item.TradeOrder;

long orderId = 100000000000000001L;

QuerySingleOrderRequest singleRequest = new QuerySingleOrderRequest();
singleRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .id(orderId)
        .buildJson());
SingleOrderResponse one = client.execute(singleRequest);
TradeOrder order = one.getItem();
```

### Open Orders / Active Orders

```java
QueryOrderRequest activeRequest = new QueryOrderRequest(MethodName.ACTIVE_ORDERS);
activeRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .secType(SecType.STK)
        .buildJson());
BatchOrderResponse open = client.execute(activeRequest);
```

### Filled Orders

```java
QueryOrderRequest filledRequest = new QueryOrderRequest(MethodName.FILLED_ORDERS);
filledRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .secType(SecType.STK)
        .startDate("2026-06-01")
        .endDate("2026-06-30")
        .buildJson());
BatchOrderResponse filled = client.execute(filledRequest);
```

### Inactive (Cancelled / Rejected / Expired)

```java
QueryOrderRequest inactiveRequest = new QueryOrderRequest(MethodName.INACTIVE_ORDERS);
inactiveRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .startDate("2026-06-01")
        .endDate("2026-06-30")
        .buildJson());
BatchOrderResponse inactive = client.execute(inactiveRequest);
```

### Transactions (per-fill detail)

```java
// Transactions go through the generic TigerHttpRequest
TigerHttpRequest txRequest = new TigerHttpRequest(MethodName.ORDER_TRANSACTIONS);
txRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .secType(SecType.STK)
        .symbol("AAPL")
        .startDate("2026-06-01")
        .endDate("2026-06-30")
        .limit(100)
        .buildJson());
TigerHttpResponse txs = client.execute(txRequest);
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
import com.tigerbrokers.stock.openapi.client.https.domain.trade.item.TradeOrder;
import com.tigerbrokers.stock.openapi.client.https.request.trade.QuerySingleOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.request.trade.TradeOrderRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.SingleOrderResponse;
import com.tigerbrokers.stock.openapi.client.https.response.trade.TradeOrderResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.ActionType;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderStatus;
import com.tigerbrokers.stock.openapi.client.struct.enums.TimeInForce;
import com.tigerbrokers.stock.openapi.client.util.builder.AccountParamBuilder;
import java.util.Arrays;

public class BuyAaplLimit {
    public static void main(String[] args) throws InterruptedException {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        ContractItem contract = ContractItem.buildStockContract("AAPL", "USD");
        TradeOrderRequest request = TradeOrderRequest.buildLimitOrder(
                cfg.defaultAccount, contract, ActionType.BUY, 100, 150.0);
        request.setTimeInForce(TimeInForce.DAY);

        // (Live only) confirm with user before this line
        TradeOrderResponse submitted = client.execute(request);
        Long id = submitted.getItem().getId();
        System.out.println("Submitted order id=" + id);

        // Poll for terminal state. OrderStatus has no Expired/PartiallyFilled value.
        java.util.Set<OrderStatus> terminal = new java.util.HashSet<>(Arrays.asList(
                OrderStatus.Filled, OrderStatus.Cancelled,
                OrderStatus.Inactive, OrderStatus.Invalid));

        while (true) {
            QuerySingleOrderRequest q = new QuerySingleOrderRequest();
            q.setBizContent(AccountParamBuilder.instance()
                    .account(cfg.defaultAccount)
                    .id(id)
                    .buildJson());
            SingleOrderResponse resp = client.execute(q);
            TradeOrder order = resp.getItem();
            System.out.println("status=" + order.getStatus()
                    + " filled=" + order.getFilledQuantity());
            if (terminal.contains(order.getStatus())) {
                break;
            }
            Thread.sleep(2000);
        }
    }
}
```

---

## US-Only Constraints

- Multi-leg combo orders (`MLEG`) are **not** supported.
- Algorithmic orders (TWAP / VWAP) are **not** supported.
- Trailing stop (`TRAIL`) is not in scope for the `TBUS` license.
- Only `MKT`, `LMT`, `STP`, `STP_LMT` are available.
- Currencies are `USD` only.
