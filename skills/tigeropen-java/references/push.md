# TradeUP OpenAPI — Real-time Push (Java, US Market)

> Reference for `WebSocketClient` and `ApiComposeCallback` — real-time push of stock and option quotes, depth, ticks, minute K-lines, and account events (orders, positions, assets, transactions).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Create the WebSocketClient

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.socket.WebSocketClient;
import com.tigerbrokers.stock.openapi.client.socket.ApiAuthentication;
import com.tigerbrokers.stock.openapi.client.socket.ApiComposeCallback;

ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
cfg.configFilePath = "/Users/demo/props/";

ApiAuthentication auth = ApiAuthentication.build(cfg);
ApiComposeCallback callback = new MyComposeCallback();

WebSocketClient ws = WebSocketClient.getInstance()
    .clientConfig(cfg)
    .apiComposeCallback(callback);

ws.connect();
```

Implement `ApiComposeCallback` (or extend the convenience adapter `ApiComposeCallbackAdapter`) to receive events. See callback list below.

---

## Subscribe APIs

```java
import com.tigerbrokers.stock.openapi.client.struct.enums.Subject;
import java.util.Arrays;

// Stock quotes
ws.subscribeQuote(new HashSet<>(Arrays.asList("AAPL", "TSLA", "SPY")));
// QuoteBBOData (best bid / offer)
ws.subscribeQuote(new HashSet<>(Arrays.asList("AAPL")));
// Level-2 depth (requires usStockQuoteLv2Totalview)
ws.subscribeDepthQuote(new HashSet<>(Arrays.asList("AAPL")));
// Trade ticks
ws.subscribeTradeTick(new HashSet<>(Arrays.asList("AAPL")));

// Minute K-line — Java SDK only
ws.subscribeKline(new HashSet<>(Arrays.asList("AAPL")));

// Option quotes (use OCC identifier)
ws.subscribeQuote(new HashSet<>(Arrays.asList("AAPL  250829C00150000")));

// Top movers — stocks
ws.subscribeStockTop(Market.US, new HashSet<>(Arrays.asList(
    StockRankingIndicator.ChangeRate, StockRankingIndicator.Amount)));
// Top movers — options
ws.subscribeOptionTop(Market.US, new HashSet<>(Arrays.asList(
    OptionRankingIndicator.Volume, OptionRankingIndicator.OpenInt)));

// Account events (no symbol list needed — bound to authenticated account)
ws.subscribe(Subject.OrderStatus);
ws.subscribe(Subject.Position);
ws.subscribe(Subject.Asset);
ws.subscribe(Subject.OrderTransaction);
```

`Subject` values: `Quote`, `QuoteBBOData`, `QuoteDepthData`, `TradeTick`, `Kline`, `OrderStatus`, `Position`, `Asset`, `TradeTransaction`, `StockTop`, `OptionTop`.

### Unsubscribe / Cancel

```java
ws.cancelSubscribeQuote(new HashSet<>(Arrays.asList("AAPL")));
ws.cancelSubscribe(Subject.OrderStatus);
```

---

## `ApiComposeCallback` Interface

Override the methods relevant to your subscriptions. A minimal example:

```java
import com.tigerbrokers.stock.openapi.client.socket.ApiComposeCallback;
import com.tigerbrokers.stock.openapi.client.socket.data.pb.*;

public class MyComposeCallback implements ApiComposeCallback {

    // Connection lifecycle
    // ---- Connection lifecycle ----
    @Override public void connectionAck()                  { System.out.println("Connected"); }
    @Override public void connectionAck(int serverSendInterval, int serverReceiveInterval) { }
    @Override public void connectionClosed()               { System.out.println("Disconnected"); }
    @Override public void connectionKickout(int errorCode, String errorMsg) { }
    @Override public void hearBeat(String heartBeatContent) { }
    @Override public void serverHeartBeatTimeOut(String channelId) { }

    // ---- Errors ----
    @Override public void error(String errorMsg)           { System.err.println("Error: " + errorMsg); }
    @Override public void error(int id, int errorCode, String errorMsg) { }

    // ---- Subscription confirmations ----
    @Override public void subscribeEnd(int id, String subject, String result) { }
    @Override public void cancelSubscribeEnd(int id, String subject, String result) { }
    @Override public void getSubscribedSymbolEnd(SubscribedSymbol subscribedSymbol) { }

    // ---- Quote pushes ----
    @Override public void quoteChange(QuoteBasicData data) {
        System.out.println(data.getSymbol() + " price=" + data.getLatestPrice());
    }
    @Override public void quoteAskBidChange(QuoteBBOData data) { }
    @Override public void optionChange(QuoteBasicData data) { }
    @Override public void optionAskBidChange(QuoteBBOData data) { }
    @Override public void futureChange(QuoteBasicData data) { }
    @Override public void futureAskBidChange(QuoteBBOData data) { }
    @Override public void ccChange(QuoteBasicData data) { }
    @Override public void ccAskBidChange(QuoteBBOData data) { }
    @Override public void depthQuoteChange(QuoteDepthData data) { }
    @Override public void klineChange(KlineData data) { }
    @Override public void tradeTickChange(TradeTick data) { }
    @Override public void fullTickChange(TickData data) { }
    @Override public void stockTopPush(StockTopData data) { }
    @Override public void optionTopPush(OptionTopData data) { }

    // ---- Account pushes ----
    @Override public void orderStatusChange(OrderStatusData data) { }
    @Override public void orderTransactionChange(OrderTransactionData data) { }
    @Override public void positionChange(PositionData data) { }
    @Override public void assetChange(AssetData data) { }
}
```

Use `ApiComposeCallbackAdapter` (a no-op base class) and override only the callbacks you care about, if available in your SDK version.

---

## Subscribe to Minute K-line (Java-only)

The Java SDK exposes a per-minute K-line stream that the Python SDK does not.

```java
ws.subscribeKline(new HashSet<>(Arrays.asList("AAPL", "TSLA")));

// Receive frames in MyComposeCallback.quoteKlineChange:
// frame.getSymbol(), frame.getOpen(), frame.getHigh(), frame.getLow(),
// frame.getClose(), frame.getVolume(), frame.getTime()
```

Useful for chart-driven strategies that need 1-minute bars without polling `QuoteKlineRequest`.

---

## Reconnection Pattern

`WebSocketClient` auto-reconnects after a network drop. **Subscriptions are not auto-restored.** Re-subscribe in `connectionAck()`:

Verified against the SDK: `WebSocketClient` records subscriptions in an internal
`subscribeList` but never replays them after a reconnect, so re-subscribing in
`connectionAck()` is required (unlike the Go/Rust/TypeScript SDKs, which do
auto-restore).

```java
// Inside your ApiComposeCallback implementation, with the client as a field:
class MyCallback extends DefaultApiComposeCallback {
    private final WebSocketClient ws = WebSocketClient.getInstance();

    @Override
    public void connectionAck() {
        System.out.println("(Re)connected; resubscribing...");
        ws.subscribeQuote(new HashSet<>(Arrays.asList("AAPL", "TSLA")));
        ws.subscribe(Subject.OrderStatus);
        ws.subscribe(Subject.Position);
        ws.subscribe(Subject.Asset);
    }
}
```

---

## Disconnect

```java
ws.disconnect();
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

## Notes

- Only **one push connection per `tigerId`**. A new connection on the same tigerId kicks the old one (`error` callback fires with the kicked-out reason).
- Quote and depth subscriptions require corresponding market-data permissions.
- The `Quote` subject can carry option quotes when you pass OCC identifiers; alternatively, dedicated option subscription helpers exist on some SDK builds.
- Use `getSubscribedSymbolEnd` callback or call `ws.getSubscribedSymbols()` to enumerate active subscriptions on the current connection.
- Re-subscribe inside `connectionAck()` to survive auto-reconnects.
