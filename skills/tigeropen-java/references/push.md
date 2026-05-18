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

ApiAuthentication auth = ApiAuthentication.build(cfg.tigerId, cfg.privateKey);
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
ws.subscribe(Subject.Quote, Arrays.asList("AAPL", "TSLA", "SPY"));
// QuoteBBO (best bid / offer)
ws.subscribe(Subject.QuoteBBO, Arrays.asList("AAPL"));
// Level-2 depth (requires usStockQuoteLv2Totalview)
ws.subscribe(Subject.QuoteDepth, Arrays.asList("AAPL"));
// Trade ticks
ws.subscribe(Subject.TradeTick, Arrays.asList("AAPL"));

// Minute K-line — Java SDK only
ws.subscribe(Subject.Kline, Arrays.asList("AAPL"));

// Option quotes (use OCC identifier)
ws.subscribe(Subject.Quote, Arrays.asList("AAPL  250829C00150000"));

// Top movers — stocks
ws.subscribeStockTop("US", Arrays.asList(
    com.tigerbrokers.stock.openapi.client.struct.enums.StockRankingIndicator.ChangeRate,
    com.tigerbrokers.stock.openapi.client.struct.enums.StockRankingIndicator.Amount));
// Top movers — options
ws.subscribeOptionTop("US", Arrays.asList(
    com.tigerbrokers.stock.openapi.client.struct.enums.OptionRankingIndicator.Volume,
    com.tigerbrokers.stock.openapi.client.struct.enums.OptionRankingIndicator.OpenInt));

// Account events (no symbol list needed — bound to authenticated account)
ws.subscribe(Subject.OrderStatus, null);
ws.subscribe(Subject.Position, null);
ws.subscribe(Subject.Asset, null);
ws.subscribe(Subject.TradeTransaction, null);
```

`Subject` values: `Quote`, `QuoteBBO`, `QuoteDepth`, `TradeTick`, `Kline`, `OrderStatus`, `Position`, `Asset`, `TradeTransaction`, `StockTop`, `OptionTop`.

### Unsubscribe / Cancel

```java
ws.cancelSubscribe(Subject.Quote, Arrays.asList("AAPL"));
ws.cancelSubscribe(Subject.OrderStatus, null);
```

---

## `ApiComposeCallback` Interface

Override the methods relevant to your subscriptions. A minimal example:

```java
import com.tigerbrokers.stock.openapi.client.socket.ApiComposeCallback;
import com.tigerbrokers.stock.openapi.client.socket.data.pb.*;

public class MyComposeCallback implements ApiComposeCallback {

    // Connection lifecycle
    @Override public void connectionAck()                  { System.out.println("Connected"); }
    @Override public void connectionAck(int serverSendInterval, int serverReceiveInterval) { }
    @Override public void connectionClosed()               { System.out.println("Disconnected"); }
    @Override public void error(String errorMsg)           { System.err.println("Error: " + errorMsg); }
    @Override public void hearBeat(String heartBeatContent){ }
    @Override public void serverHeartBeatTimeOut(String channelIdAsLongText) { }

    // Subscription confirmations
    @Override public void subscribeEnd(Response frame) { }
    @Override public void cancelSubscribeEnd(Response frame) { }
    @Override public void getSubscribedSymbolEndWithError(String errorMsg) { }
    @Override public void getSubscribedSymbolEnd(SocketCommon.SubscribedSymbol frame) { }

    // Stock quote / BBO / depth / tick / k-line
    @Override public void quoteChange(QuoteBasicData.QuoteBasic frame) {
        System.out.println(frame.getSymbol() + " price=" + frame.getLatestPrice());
    }
    @Override public void quoteBBOChange(QuoteBBOData.QuoteBBO frame) {
        System.out.println(frame.getSymbol() + " bid=" + frame.getBidPrice() + " ask=" + frame.getAskPrice());
    }
    @Override public void quoteDepthChange(QuoteDepthData.QuoteDepth frame) { }
    @Override public void quoteTradeTickChange(TradeTickData.TradeTick frame) { }
    @Override public void quoteKlineChange(KlineData.Kline frame) {
        System.out.println(frame.getSymbol() + " O=" + frame.getOpen()
            + " H=" + frame.getHigh() + " L=" + frame.getLow() + " C=" + frame.getClose());
    }

    // Account events
    @Override public void orderStatusChange(OrderStatusData.OrderStatusEvent frame) {
        System.out.println("Order " + frame.getId() + " status=" + frame.getStatus()
            + " filled=" + frame.getFilledQuantity());
    }
    @Override public void positionChange(PositionData.PositionEvent frame) {
        System.out.println("Position " + frame.getSymbol() + " qty=" + frame.getPosition()
            + " pnl=" + frame.getUnrealizedPnl());
    }
    @Override public void assetChange(AssetData.AssetEvent frame) {
        System.out.println("Asset net=" + frame.getNetLiquidation()
            + " avail=" + frame.getCashAvailableForTrade());
    }
    @Override public void tradeTransactionChange(TradeTransactionData.TradeTransaction frame) {
        System.out.println("Tx order=" + frame.getOrderId()
            + " filled " + frame.getFilledQuantity() + " @ " + frame.getFilledPrice());
    }

    // Top movers
    @Override public void stockTopPushData(StockTopData.StockTopEvent frame) { }
    @Override public void optionTopPushData(OptionTopData.OptionTopEvent frame) { }
}
```

Use `ApiComposeCallbackAdapter` (a no-op base class) and override only the callbacks you care about, if available in your SDK version.

---

## Subscribe to Minute K-line (Java-only)

The Java SDK exposes a per-minute K-line stream that the Python SDK does not.

```java
ws.subscribe(Subject.Kline, Arrays.asList("AAPL", "TSLA"));

// Receive frames in MyComposeCallback.quoteKlineChange:
// frame.getSymbol(), frame.getOpen(), frame.getHigh(), frame.getLow(),
// frame.getClose(), frame.getVolume(), frame.getTime()
```

Useful for chart-driven strategies that need 1-minute bars without polling `QuoteKlineRequest`.

---

## Reconnection Pattern

`WebSocketClient` auto-reconnects after a network drop. **Subscriptions are not auto-restored.** Re-subscribe in `connectionAck()`:

```java
@Override
public void connectionAck() {
    System.out.println("(Re)connected; resubscribing...");
    ws.subscribe(Subject.Quote, Arrays.asList("AAPL", "TSLA"));
    ws.subscribe(Subject.OrderStatus, null);
    ws.subscribe(Subject.Position, null);
    ws.subscribe(Subject.Asset, null);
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
