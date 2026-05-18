# TradeUP OpenAPI — Account & Asset Queries (Java, US Market)

> Reference for account list, prime / paper assets, asset history analysis, transferable funds, internal fund transfers, max tradable quantity, and deposit / withdrawal records via the Java SDK.
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Initialize

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;

ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
cfg.configFilePath = "/Users/demo/props/";
TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);
```

---

## Account List

```java
import com.tigerbrokers.stock.openapi.client.https.request.user.UserAccountRequest;
import com.tigerbrokers.stock.openapi.client.https.response.user.UserAccountResponse;

UserAccountResponse resp = client.execute(UserAccountRequest.newRequest());
resp.getUserAccountItems().forEach(a ->
    System.out.println(a.getAccount() + " type=" + a.getAccountType()
        + " capability=" + a.getCapability() + " status=" + a.getStatus()));
```

`accountType`: `PAPER` or `STANDARD`. `capability`: `CASH` or `MGRN` (Reg T margin).

---

## Account Positions

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.PositionsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.PositionsResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.SecType;

PositionsResponse pos = client.execute(
    PositionsRequest.newRequest(cfg.defaultAccount, SecType.STK.name())
);
pos.getPositionItems().forEach(p ->
    System.out.println(p.getSymbol() + " qty=" + p.getPosition()
        + " avgCost=" + p.getAverageCost() + " pnl=" + p.getUnrealizedPnl()));
```

Filterable parameters include `secType` (`STK` / `OPT`), `symbol`, `expiry`, `strike`, `right`.

---

## Prime / Paper Asset Query

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.PrimeAssetRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.PrimeAssetResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.SegmentType;

PrimeAssetResponse asset = client.execute(
    PrimeAssetRequest.newRequest(cfg.defaultAccount,
        "USD" /* baseCurrency */,
        false /* consolidated */)
);

asset.getSegments().forEach((segType, seg) -> {
    System.out.println("Segment " + segType + ":");
    System.out.println("  netLiquidation=" + seg.getNetLiquidation());
    System.out.println("  cashBalance=" + seg.getCashBalance());
    System.out.println("  cashAvailable=" + seg.getCashAvailableForTrade());
    System.out.println("  buyingPower=" + seg.getBuyingPower());
    System.out.println("  initMargin=" + seg.getInitMargin());
    System.out.println("  maintainMargin=" + seg.getMaintainMargin());

    // Per-currency breakdown
    seg.getCurrencyAssets().forEach((ccy, ca) ->
        System.out.println("  " + ccy + ": cash=" + ca.getCashBalance()
            + " grossPos=" + ca.getGrossPositionValue()));
});
```

For U.S. accounts, segments are typically `SEC` (Securities) and `C` (Cash).

### Object Attributes

| `Segment` field | Description |
|-----------------|-------------|
| `netLiquidation` | Net liquidation value |
| `cashBalance` | Cash balance |
| `cashAvailableForTrade` | Available funds |
| `buyingPower` | Buying power |
| `grossPositionValue` | Gross position value |
| `unrealizedPL` / `realizedPL` | P&L |
| `initMargin`, `maintainMargin` | Margins |
| `currencyAssets` | Map of currency → `CurrencyAsset` |

---

## Asset History Analysis

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.AssetsHistoryAnalyticsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.AssetsHistoryAnalyticsResponse;

AssetsHistoryAnalyticsResponse hist = client.execute(
    AssetsHistoryAnalyticsRequest.newRequest(
        cfg.defaultAccount,
        "USD",
        "2025-01-01",
        "2025-06-30"
    )
);

hist.getAssetHistoryItems().forEach(it ->
    System.out.println(it.getDate()
        + " netLiquidation=" + it.getNetLiquidation()
        + " netDeposit=" + it.getNetDeposit()
        + " marketValue=" + it.getMarketValue()));
```

Returns daily snapshots of net liquidation, deposits, market value, and P&L, useful for performance attribution and equity curves.

---

## Transferable Funds

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.SegmentFundAvailableRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.SegmentFundAvailableResponse;

SegmentFundAvailableResponse avail = client.execute(
    SegmentFundAvailableRequest.newRequest(cfg.defaultAccount, "USD")
);
avail.getItems().forEach(it ->
    System.out.println(it.getFromSegment() + " → " + it.getToSegment()
        + " amount=" + it.getAmount() + " " + it.getCurrency()));
```

Tells you how much cash can be moved between segments (e.g. `SEC` ↔ `C`) right now.

---

## Internal Fund Transfer History

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.SegmentFundHistoryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.SegmentFundHistoryResponse;

SegmentFundHistoryResponse hist = client.execute(
    SegmentFundHistoryRequest.newRequest(
        cfg.defaultAccount,
        "USD",
        1, 50,                     // page, pageSize
        null /* statusList */)
);

hist.getItems().forEach(it ->
    System.out.println(it.getRequestTime() + " " + it.getFromSegment()
        + "→" + it.getToSegment() + " amount=" + it.getAmount()
        + " status=" + it.getStatus()));
```

### Cancel Internal Fund Transfer

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.SegmentFundCancelRequest;

client.execute(SegmentFundCancelRequest.newRequest(cfg.defaultAccount, transferId));
```

Cancels a pending internal transfer between segments. Use the `id` field returned by `SegmentFundHistoryResponse`.

---

## Max Tradable Quantity

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.EstimateTradableQuantityRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.EstimateTradableQuantityResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.ActionType;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderType;
import com.tigerbrokers.stock.openapi.client.struct.enums.SecType;

EstimateTradableQuantityResponse est = client.execute(
    EstimateTradableQuantityRequest.newRequest(
        cfg.defaultAccount,
        "AAPL",
        SecType.STK.name(),
        ActionType.BUY.name(),
        OrderType.LMT.name(),
        150.0
    )
);
System.out.println("Max BUY qty at $150: " + est.getMaxQuantity());
```

Use this before placing an order to size correctly without exceeding buying power.

---

## Deposit / Withdrawal Records

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.FundingHistoryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.FundingHistoryResponse;

FundingHistoryResponse funding = client.execute(
    FundingHistoryRequest.newRequest(
        cfg.defaultAccount,
        "USD",
        "2025-01-01",
        "2025-06-30",
        1, 50
    )
);

funding.getItems().forEach(it ->
    System.out.println(it.getDate() + " " + it.getType()
        + " amount=" + it.getAmount() + " " + it.getCurrency()
        + " status=" + it.getStatus()));
```

Returns deposits, withdrawals, and other funding events.

---

## Get Fund Details

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.FundDetailsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.FundDetailsResponse;

FundDetailsResponse details = client.execute(
    FundDetailsRequest.newRequest(
        cfg.defaultAccount,
        "USD",
        "2025-01-01",
        "2025-06-30",
        1, 100
    )
);

details.getItems().forEach(it ->
    System.out.println(it.getEventTime() + " " + it.getType()
        + " amount=" + it.getAmount() + " desc=" + it.getDescription()));
```

Returns detailed cash-flow rows: commissions, dividends, interest, fees, transfers — useful for accounting reconciliation.

---

## End-to-End Example: Daily P&L Summary

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;
import com.tigerbrokers.stock.openapi.client.https.request.trade.AssetsHistoryAnalyticsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.AssetsHistoryAnalyticsResponse;

public class DailyPnL {
    public static void main(String[] args) {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        AssetsHistoryAnalyticsResponse h = client.execute(
            AssetsHistoryAnalyticsRequest.newRequest(
                cfg.defaultAccount, "USD",
                "2025-01-01", "2025-06-30"
            )
        );

        double prev = 0.0;
        for (var it : h.getAssetHistoryItems()) {
            double net = it.getNetLiquidation();
            double pnl = prev == 0 ? 0 : net - prev - it.getNetDeposit();
            System.out.printf("%s NetLiq=%.2f DailyPnL=%.2f%n",
                it.getDate(), net, pnl);
            prev = net;
        }
    }
}
```

---

## Notes

- All amounts are in the requested `baseCurrency` (USD for U.S. accounts).
- `secretKey` is required only for institutional users when calling these endpoints; individual users do not need it.
- Pagination on history endpoints uses `(page, pageSize)`.
- Per-method rate limits live in [quickstart.md](quickstart.md#rate-limits).
