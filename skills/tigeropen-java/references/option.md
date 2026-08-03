# TradeUP OpenAPI — Options (Java, US Market)

> Reference for U.S. equity options market data and the Java SDK's option indicator (Greeks) calculator. For placing option orders, see [trade.md](trade.md).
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

> Real-time options data requires the `usOptionQuote` (OPRA) permission.

## Option Symbol Format (OCC 21-char)

```
AAPL  250829C00150000
└──┘  └────┘└┘└─────┘
 |       |   |    |
 |       |   |    └── Strike × 1000, zero-padded to 8 digits
 |       |   └─────── 'C' = Call, 'P' = Put
 |       └─────────── Expiry as YYMMDD
 └─────────────────── Underlying, padded with spaces to 6 chars
```

For **index options** other than IWM/SPY/QQQ, only **Friday-expiring** contracts are tradeable.

---

## Get Option Expirations

```java
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionExpirationQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionExpirationResponse;
import java.util.Arrays;

OptionExpirationResponse exps = client.execute(
    new OptionExpirationQueryRequest(Arrays.asList("AAPL"), Market.US));

// Each item: { symbol, optionSymbol, date (YYYY-MM-DD), timestamp (ms),
//              periodTag ("m"=monthly, "w"=weekly) }
```

---

## Get Option Briefs (Real-time)

```java
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionBriefQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionBriefResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.option.item.OptionRealTimeQuoteGroup;

// OptionBriefQueryRequest.of takes OptionCommonModel(symbol, right, strike, Long expiry)
OptionBriefResponse briefs = client.execute(
    OptionBriefQueryRequest.of(
        new OptionCommonModel("AAPL", "CALL", "150.0", 1787356800000L)));
```

Returned fields per identifier:

| Field | Description |
|-------|-------------|
| `identifier` | Full OCC identifier |
| `symbol` | Underlying |
| `expiry` | Expiry timestamp (ms) |
| `strike` | Strike |
| `right` (`putCall`) | `CALL` / `PUT` |
| `multiplier` | Contract multiplier (usually 100) |
| `askPrice`, `askSize` | Best ask |
| `bidPrice`, `bidSize` | Best bid |
| `preClose`, `latestPrice`, `latestTime` | Quote |
| `volume`, `openInterest` | Today |
| `open`, `high`, `low`, `change` | Today's OHLC and change |
| `volatility` | Historical vol |
| `ratesBonds` | Risk-free interest rate |
| `midPrice`, `midTimestamp`, `markPrice`, `markTimestamp`, `preMarkPrice` | Pricing fields |
| `sellingReturn` | Selling return |

---

## Get Option Chain

```java
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionChainQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionChainResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.option.model.OptionChainFilterModel;
import com.tigerbrokers.stock.openapi.client.https.domain.option.model.OptionChainModel;

// Plain chain — OptionChainModel(symbol, expiry, timeZoneId); no builder() exists
OptionChainResponse chain = client.execute(
    OptionChainQueryRequest.of(
        new OptionChainModel("AAPL", "2026-08-21", TimeZoneId.NewYork)));

// With filter and Greeks — OptionChainFilterModel uses fluent range setters
OptionChainFilterModel filter = new OptionChainFilterModel()
    .inTheMoney(true)
    .impliedVolatility(0.15, 0.83)
    .openInterest(100, 50000)
    .greeks(new OptionChainFilterModel.Greeks()
        .delta(0.2, 0.8));

// Filtering + Greeks go through OptionChainQueryV3Request.of(basic, filter, market)
OptionChainQueryV3Request chainRequest = OptionChainQueryV3Request.of(
        new OptionChainModel("AAPL", "2026-08-21", TimeZoneId.NewYork),
        filter, Market.US);
OptionChainResponse chainGreeks = client.execute(chainRequest);
```

`OptionChainFilterModel` uses **range methods**, not flat Min/Max fields:
`inTheMoney(boolean)`, `impliedVolatility(min, max)`, `openInterest(min, max)`,
and `greeks(new OptionChainFilterModel.Greeks().delta(min, max).gamma(...).vega(...).theta(...).rho(...))`.

When `returnGreekValue=true`, each row includes `impliedVol`, `delta`, `gamma`, `theta`, `vega`, `rho`.

---

## Get Option Depth

```java
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionDepthQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionDepthResponse;

// Takes List<OptionCommonModel> + Market, not identifier strings
OptionDepthResponse depth = client.execute(
    new OptionDepthQueryRequest(
        Arrays.asList(new OptionCommonModel("AAPL", "CALL", "150.0", 1787356800000L)),
        Market.US));
```

Each entry has `asks` / `bids` arrays of `{ price, size, exchange }`. Exchange examples: `CBOE`, `NASDAQ`, `BOX`, `MIAX`, `PHLX`, `ISE`.

---

## Get Option Trade Ticks

```java
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionTradeTickQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionTradeTickResponse;

OptionTradeTickResponse ticks = client.execute(
    OptionTradeTickQueryRequest.of(
        new OptionCommonModel("AAPL", "CALL", "150.0", 1787356800000L)));
```

Each tick: `identifier`, `symbol`, `time`, `price`, `volume`, `exchange`, `direction`.

---

## Get Option K-line

```java
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionKlineQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionKlineResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.KType;

// OptionKlineModel is built from the OCC identifier
OptionKlineModel klineModel = new OptionKlineModel("AAPL  260821C00150000");
OptionKlineResponse bars = client.execute(OptionKlineQueryRequest.of(klineModel));
```

Supported `KType`: `day`, `min1`, `min5`, `min30`, `min60`.

Each bar: `identifier`, `time`, `open`, `high`, `low`, `close`, `volume`, `openInterest`.

---

## Option Indicator Calculation (Java-only)

The Java SDK includes a local Greeks calculator that replicates the server-side Black-Scholes computation, useful for what-if analyses without an extra server call.

```java
import com.tigerbrokers.stock.openapi.client.util.OptionCalcUtils;
import com.tigerbrokers.stock.openapi.client.struct.enums.Right;
import java.time.LocalDate;
import com.tigerbrokers.stock.openapi.client.struct.OptionFundamentals;

// Inputs:
//   underlyingPrice — current price of the underlying
//   strike          — option strike price
//   timeToExpiry    — fraction of a year until expiry, e.g. 30/365 for 30 days
//   riskFreeRate    — risk-free interest rate (e.g. 0.05)
//   volatility      — implied volatility (e.g. 0.30)
//   isCall          — true for call, false for put
double underlyingPrice = 200.0;
double strike          = 210.0;
double timeToExpiry    = 30.0 / 365.0;
double riskFreeRate    = 0.05;
double volatility      = 0.30;
boolean isCall         = true;

// Real signature: calcOptionIndex(Right optionType, double underlying, double strike,
//   double riskFreeRate, double dividendRate, double impliedVolatility,
//   LocalDate settlementDate, LocalDate expirationDate)
OptionFundamentals greeks = OptionCalcUtils.calcOptionIndex(
    Right.CALL, underlyingPrice, strike, riskFreeRate,
    0.0 /* dividendRate */, volatility,
    LocalDate.parse("2026-07-22"), LocalDate.parse("2026-08-21"));

System.out.printf(
    "Delta=%.4f, Gamma=%.4f, Theta=%.4f, Vega=%.4f, Rho=%.4f, Price=%.4f%n",
    greeks.getDelta(), greeks.getGamma(), greeks.getTheta(),
    greeks.getVega(), greeks.getRho(), greeks.getPredictedValue()
);
```

Use this together with `OptionBriefQueryRequest` (which returns `volatility` and `ratesBonds`) to:

1. Fetch live IV and risk-free rate.
2. Recompute Greeks under hypothetical underlying or volatility moves.
3. Avoid a round-trip when scanning many strikes.

> The local calculator uses the same model as the server; values should match `returnGreekValue=true` results within numerical precision.

---

## End-to-End Example: Filter Calls by Delta and Recompute Under +5% Move

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;
import com.tigerbrokers.stock.openapi.client.https.request.option.OptionChainQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.option.OptionChainResponse;
import com.tigerbrokers.stock.openapi.client.https.domain.option.model.OptionChainFilterModel;
import com.tigerbrokers.stock.openapi.client.https.domain.option.model.OptionChainModel;
import com.tigerbrokers.stock.openapi.client.util.OptionCalcUtils;
import com.tigerbrokers.stock.openapi.client.struct.enums.Right;
import java.time.LocalDate;
import java.util.Arrays;

public class OptionScan {
    public static void main(String[] args) {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        OptionChainFilterModel f = new OptionChainFilterModel()
            .inTheMoney(true)
            .greeks(new OptionChainFilterModel.Greeks().delta(0.2, 0.8));

        OptionChainResponse resp = client.execute(
            OptionChainQueryV3Request.of(
                new OptionChainModel("AAPL", "2026-08-21", TimeZoneId.NewYork),
                f, Market.US));

        // Use OptionCalcUtils for what-if scenarios
        // ...
    }
}
```

> The OpenAPI does not include a multi-leg combo order. To trade a vertical / iron condor, place each leg separately.

---

## Notes

- Greeks are server-computed when `returnGreekValue=true`; the local `OptionCalcUtils` is for offline / what-if analysis.
- All option identifiers must be in the OCC 21-char format.
- Index options other than IWM / SPY / QQQ require Friday expiries.
- Permission: real-time option data needs `usOptionQuote`.
