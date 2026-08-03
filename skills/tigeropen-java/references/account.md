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
import com.tigerbrokers.stock.openapi.client.https.request.TigerHttpRequest;
import com.tigerbrokers.stock.openapi.client.https.response.TigerHttpResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.MethodName;
import com.tigerbrokers.stock.openapi.client.util.builder.AccountParamBuilder;
import com.alibaba.fastjson.JSON;
import com.alibaba.fastjson.JSONArray;
import com.alibaba.fastjson.JSONObject;

// There is no UserAccountRequest/UserAccountResponse; use the generic
// TigerHttpRequest with MethodName.ACCOUNTS.
TigerHttpRequest request = new TigerHttpRequest(MethodName.ACCOUNTS);
request.setBizContent(AccountParamBuilder.instance().buildJson());
TigerHttpResponse resp = client.execute(request);

JSONArray items = JSON.parseObject(resp.getData()).getJSONArray("items");
for (int i = 0; i < items.size(); i++) {
    JSONObject a = items.getJSONObject(i);
    System.out.println(a.getString("account")
        + " type=" + a.getString("accountType")
        + " capability=" + a.getString("capability")
        + " status=" + a.getString("status"));
}
```

`accountType`: `PAPER` or `STANDARD`. `capability`: `CASH` or `MGRN` (Reg T margin).

---

## Account Positions

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.PositionsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.PositionsResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.SecType;

import com.tigerbrokers.stock.openapi.client.util.builder.AccountParamBuilder;

// PositionsRequest has no static factory: construct it and set bizContent
// built with AccountParamBuilder.
PositionsRequest posRequest = new PositionsRequest();
posRequest.setBizContent(AccountParamBuilder.instance()
        .account(cfg.defaultAccount)
        .secType(SecType.STK)
        .buildJson());
PositionsResponse pos = client.execute(posRequest);
pos.getItem().getPositions().forEach(p ->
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

// Factory is buildPrimeAssetRequest(...), not newRequest(...)
PrimeAssetResponse asset = client.execute(
    PrimeAssetRequest.buildPrimeAssetRequest(cfg.defaultAccount, Currency.USD));

// getItem().getSegments() returns List<Segment>, not a Map
asset.getItem().getSegments().forEach(seg -> {
    System.out.println("Segment " + seg.getCategory() + ":");
    System.out.println("  netLiquidation=" + seg.getNetLiquidation());
    System.out.println("  cashBalance=" + seg.getCashBalance());
    System.out.println("  cashAvailable=" + seg.getCashAvailableForTrade());
    System.out.println("  buyingPower=" + seg.getBuyingPower());
    System.out.println("  initMargin=" + seg.getInitMargin());
    System.out.println("  maintainMargin=" + seg.getMaintainMargin());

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
import com.tigerbrokers.stock.openapi.client.https.request.trade.PrimeAnalyticsAssetRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.PrimeAnalyticsAssetResponse;

// The real classes are PrimeAnalyticsAssetRequest / PrimeAnalyticsAssetResponse;
// build with the buildPrimeAnalyticsAssetRequest factory, then set the date range.
PrimeAnalyticsAssetRequest histRequest =
    PrimeAnalyticsAssetRequest.buildPrimeAnalyticsAssetRequest(cfg.defaultAccount);
PrimeAnalyticsAssetResponse hist = client.execute(histRequest);

// HistoryItem exposes getDate() (epoch ms) and getAsset()
hist.getItem().getHistory().forEach(it ->
    System.out.println(it.getDate() + " asset=" + it.getAsset()));

// Summary totals: getPnl() / getPnlPercentage() / getAnnualizedReturn()
System.out.println("pnl=" + hist.getItem().getSummary().getPnl());
```

Returns daily snapshots of net liquidation, deposits, market value, and P&L, useful for performance attribution and equity curves.

---

## Transferable Funds

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.SegmentFundAvailableRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.SegmentFundAvailableResponse;

import com.tigerbrokers.stock.openapi.client.https.domain.trade.model.SegmentFundModel;

// newRequest takes a SegmentFundModel; the accessor is
// getSegmentFundAvailableItems(), not getItems()
SegmentFundModel availModel = new SegmentFundModel();
availModel.setAccount(cfg.defaultAccount);
SegmentFundAvailableResponse avail =
    client.execute(SegmentFundAvailableRequest.newRequest(availModel));
avail.getSegmentFundAvailableItems().forEach(it -> System.out.println(it));
```

Tells you how much cash can be moved between segments (e.g. `SEC` ↔ `C`) right now.

---

## Internal Fund Transfer History

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.SegmentFundHistoryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.SegmentFundsResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.trade.model.SegmentFundModel;

// Response type is SegmentFundsResponse (not SegmentFundHistoryResponse);
// newRequest takes a SegmentFundModel.
SegmentFundModel histModel = new SegmentFundModel();
histModel.setAccount(cfg.defaultAccount);
SegmentFundsResponse segHist = client.execute(
    SegmentFundHistoryRequest.newRequest(histModel));

segHist.getSegmentFundItems().forEach(it ->
    System.out.println(it.getId() + " " + it.getFromSegment()
        + "→" + it.getToSegment() + " amount=" + it.getAmount()
        + " status=" + it.getStatus()));
```

### Cancel Internal Fund Transfer

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.SegmentFundCancelRequest;

// buildRequest takes the transfer id
Long transferId = 30359957871001600L;
client.execute(SegmentFundCancelRequest.buildRequest(transferId));
```

Cancels a pending internal transfer between segments. Use the `id` field returned by `SegmentFundsResponse`.

---

## Max Tradable Quantity

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.EstimateTradableQuantityRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.EstimateTradableQuantityResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.ActionType;
import com.tigerbrokers.stock.openapi.client.struct.enums.OrderType;
import com.tigerbrokers.stock.openapi.client.struct.enums.SecType;

import com.tigerbrokers.stock.openapi.client.https.domain.trade.model.EstimateTradableQuantityModel;

// newRequest takes an EstimateTradableQuantityModel; the accessor is
// getTradableQuantityItem()
EstimateTradableQuantityModel estModel = new EstimateTradableQuantityModel();
estModel.setAccount(cfg.defaultAccount);
estModel.setSymbol("AAPL");
estModel.setSecType(SecType.STK);
estModel.setAction(ActionType.BUY);
estModel.setOrderType(OrderType.LMT);
estModel.setLimitPrice(150.0);

EstimateTradableQuantityResponse est =
    client.execute(EstimateTradableQuantityRequest.newRequest(estModel));
System.out.println("Max BUY qty at $150: "
    + est.getTradableQuantityItem().getTradableQuantity());
```

Use this before placing an order to size correctly without exceeding buying power.

---

## Deposit / Withdrawal Records

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.DepositWithdrawRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.DepositWithdrawResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.trade.model.DepositWithdrawModel;

// There is no FundingHistoryRequest/Response; the real classes are
// DepositWithdrawRequest / DepositWithdrawResponse, built from a model.
DepositWithdrawModel fundingModel = new DepositWithdrawModel();
fundingModel.setAccount(cfg.defaultAccount);
DepositWithdrawResponse funding =
    client.execute(DepositWithdrawRequest.newRequest(fundingModel));
```

Returns deposits, withdrawals, and other funding events.

---

## Get Fund Details

```java
import com.tigerbrokers.stock.openapi.client.https.request.trade.FundDetailsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.FundDetailsResponse;

// Factory is buildFundDetailsRequest(account, segTypes, ...);
// the response exposes a single page item via getItem()
FundDetailsResponse details = client.execute(
    FundDetailsRequest.buildFundDetailsRequest(
        cfg.defaultAccount, Arrays.asList("SEC"), 0L, 100L));

System.out.println(details.getItem());
```

Returns detailed cash-flow rows: commissions, dividends, interest, fees, transfers — useful for accounting reconciliation.

---

## End-to-End Example: Daily P&L Summary

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;
import com.tigerbrokers.stock.openapi.client.https.request.trade.PrimeAnalyticsAssetRequest;
import com.tigerbrokers.stock.openapi.client.https.response.trade.PrimeAnalyticsAssetResponse;

public class DailyPnL {
    public static void main(String[] args) {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        PrimeAnalyticsAssetResponse hist = client.execute(
            PrimeAnalyticsAssetRequest.buildPrimeAnalyticsAssetRequest(cfg.defaultAccount));

        // Response exposes a single item via getItem(); read its history list
        // for the per-day series.
        System.out.println(hist.getItem());
    }
}
```

---

## Notes

- All amounts are in the requested `baseCurrency` (USD for U.S. accounts).
- `secretKey` is required only for institutional users when calling these endpoints; individual users do not need it.
- Pagination on history endpoints uses `(page, pageSize)`.
- Per-method rate limits live in [quickstart.md](quickstart.md#rate-limits).
