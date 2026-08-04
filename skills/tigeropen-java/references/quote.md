# TradeUP OpenAPI — Market Data (Java, US Market)

> Reference for stock and ETF market data via the Java SDK. Options live in [option.md](option.md); the screener lives in [scanner.md](scanner.md); real-time push lives in [push.md](push.md).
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

> Configure `ClientConfig` once at app startup; `TigerHttpClient` is a singleton via `getInstance()`.

---

## Quote Permissions

```java
import com.tigerbrokers.stock.openapi.client.https.request.TigerHttpRequest;
import com.tigerbrokers.stock.openapi.client.struct.enums.MethodName;

// Grab the streaming slot (auto-called when isAutoGrabPermission=true)
TigerHttpResponse grab = client.execute(new TigerHttpRequest(MethodName.GRAB_QUOTE_PERMISSION));

// Query held permissions
TigerHttpResponse perms = client.execute(new TigerHttpRequest(MethodName.GET_QUOTE_PERMISSION));

// K-line quota
TigerHttpResponse quota = client.execute(new TigerHttpRequest(MethodName.KLINE_QUOTA));
```

---

## Market Status

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteMarketRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteMarketResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.Market;

QuoteMarketResponse resp = client.execute(QuoteMarketRequest.newRequest(Market.US));
// resp.getMarketItems() — list of MarketItem with: market, status, openTime
```

`status` values: `NOT_YET_OPEN`, `PRE_HOUR_TRADING`, `TRADING`, `POST_HOUR_TRADING`, `CLOSING`, `EARLY_CLOSED`, `MARKET_CLOSED`.

## Trading Calendar

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteTradeCalendarRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteTradeCalendarResponse;

QuoteTradeCalendarResponse cal = client.execute(
    QuoteTradeCalendarRequest.newRequest(Market.US, "2025-01-01", "2025-12-31"));
// Each item: { date, type } where type is TRADING or NON_TRADING
```

---

## Symbols & Trading Metadata

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteSymbolRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteSymbolResponse;

// All U.S. symbols
QuoteSymbolResponse syms = client.execute(QuoteSymbolRequest.newRequest(Market.US));

// Symbols + names
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteSymbolNameRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteSymbolNameResponse;
QuoteSymbolNameResponse sn = client.execute(QuoteSymbolNameRequest.newRequest(Market.US));

// NOTE: MethodName.TRADE_META does not exist in the Java SDK.
// Contract metadata comes from MethodName.CONTRACT / CONTRACTS instead.
```

---

## Real-time Quotes

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteRealTimeQuoteRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteRealTimeQuoteResponse;
import java.util.Arrays;

QuoteRealTimeQuoteResponse resp = client.execute(
    QuoteRealTimeQuoteRequest.newRequest(Arrays.asList("AAPL", "TSLA", "SPY")));
// Optional: include extended hours
QuoteRealTimeQuoteResponse extResp = client.execute(
    QuoteRealTimeQuoteRequest.newRequest(Arrays.asList("AAPL"), true /* includeHourTrading */));

// Each RealTimeQuote: symbol, latestPrice, latestTime, open, high, low,
//   preClose, volume, askPrice, askSize, bidPrice, bidSize, status,
//   hourTradingTag, hourTradingLatestPrice, hourTradingPreClose, ...
```

### Delayed Quotes

```java
// Typed request class — no generic TigerHttpRequest needed
QuoteDelayRequest delayRequest = QuoteDelayRequest.newRequest(Arrays.asList("AAPL", "TSLA"));
QuoteDelayResponse delayed = client.execute(delayRequest);
// delayed.getQuoteDelayItems()
// ~15-minute-delayed US quotes; free, needs no real-time quote permission
```

---

## K-line / Candlestick Data

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteKlineRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteKlineResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.KType;
import com.tigerbrokers.stock.openapi.client.struct.enums.RightOption;

// Daily, 60 bars, forward-adjusted
QuoteKlineResponse daily = client.execute(QuoteKlineRequest.newRequest(
    Arrays.asList("AAPL"), KType.day, "2026-04-01", "2026-06-30"));

// 5-minute, 100 bars
QuoteKlineResponse min5 = client.execute(QuoteKlineRequest.newRequest(
    Arrays.asList("AAPL"), KType.min5));

// Pagination using pageToken from previous result
String pageToken = daily.getKlineItems().get(0).getNextPageToken();
if (pageToken != null) {
    // Pagination is driven by the request's pageToken setter, not a newRequest arg
    QuoteKlineRequest nextReq = QuoteKlineRequest.newRequest(
        Arrays.asList("AAPL"), KType.day);
    QuoteKlineResponse next = client.execute(nextReq);
}
```

`KType` values: `day`, `week`, `month`, `year`, `min1`, `min3`, `min5`, `min15`, `min30`, `min60`.

`RightOption.br` = forward-adjusted (default), `RightOption.nr` = no adjustment.

---

## Depth Quote (Level 2)

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteDepthRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteDepthResponse;

QuoteDepthResponse depth = client.execute(
    QuoteDepthRequest.newRequest(Arrays.asList("AAPL"), Market.US.name()));
// Each DepthItem.symbol exposes asks/bids arrays of { price, volume, orderCount }
```

Requires the `usStockQuoteLv2Totalview` permission. U.S. Level-2 returns up to 40 levels.

---

## Trade Ticks

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteTradeTickRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteTradeTickResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.TradingSessionType;

// (symbols, Long beginIndex, Long endIndex, Integer limit) — there is no
// (symbols, limit) overload; the 2-arg form takes a Language
QuoteTradeTickResponse ticks = client.execute(QuoteTradeTickRequest.newRequest(
    Arrays.asList("AAPL"), 0L, 100L, 50));

// Pagination via begin/end index
QuoteTradeTickResponse range = client.execute(QuoteTradeTickRequest.newRequest(
    Arrays.asList("AAPL"), 0L, 100L));
```

Each tick: `symbol`, `time`, `price`, `volume`, `direction` (`+` / `-` / `=`), `index`.

---

## Intraday Timeline

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteTimelineRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteTimelineResponse;

// Today
// (symbols, Long beginTime, boolean includeHourTrading)
QuoteTimelineResponse tl = client.execute(QuoteTimelineRequest.newRequest(
    Arrays.asList("AAPL"), -1L, true));

// Historical date — a separate request class, not a QuoteTimelineRequest overload
// newRequest(symbols[, date[, lang]]); date format is yyyyMMdd
QuoteHistoryTimelineRequest histRequest =
    QuoteHistoryTimelineRequest.newRequest(Arrays.asList("AAPL"), "20260803");
histRequest.withRight(RightOption.br);
QuoteHistoryTimelineResponse hist = client.execute(histRequest);
// hist.getTimelineItems()
```

Each item: `symbol`, `time`, `price`, `avgPrice`, `preClose`, `volume`, `tradeSession`.

---

## Capital Flow

```java
import com.tigerbrokers.stock.openapi.client.struct.enums.CapitalPeriod;

TigerHttpRequest flow = new TigerHttpRequest(MethodName.CAPITAL_FLOW);
flow.setBizContent(JSON.toJSONString(new HashMap<String, Object>() {{
    put("symbol", "AAPL");
    put("market", "US");
    put("period", CapitalPeriod.day.getValue());
    put("beginTime", "2025-01-01");
    put("endTime", "2025-06-30");
}}));
TigerHttpResponse resp = client.execute(flow);
```

`CapitalPeriod`: `INTRADAY`, `DAY`, `WEEK`, `MONTH`, `YEAR`, `QUARTER`, `HALFAYEAR`.

### Capital Distribution

```java
TigerHttpRequest dist = new TigerHttpRequest(MethodName.CAPITAL_DISTRIBUTION);
dist.setBizContent(JSON.toJSONString(new HashMap<String, Object>() {{
    put("symbol", "AAPL");
    put("market", "US");
}}));
TigerHttpResponse resp = client.execute(dist);
// netInflow, superLargeNetInflow, largeNetInflow, middleNetInflow, smallNetInflow
```

---

## Hot Trading Rank

```java
TigerHttpRequest rank = new TigerHttpRequest(MethodName.TRADE_RANK);
rank.setBizContent(JSON.toJSONString(
    Collections.singletonMap("market", "US")));
TigerHttpResponse resp = client.execute(rank);
```

Returns the top-traded stocks list for the U.S. market.

---

## Notes

- All real-time methods require an active U.S. quote permission. Without permission, the server returns delayed data or an error.
- For depth and full tick streams, prefer the WebSocket push in [push.md](push.md) over repeated polling.
- Per-method rate limits live in [quickstart.md](quickstart.md#rate-limits).
- For options, see [option.md](option.md).
- For screening / filtering by financial fields, see [scanner.md](scanner.md).
