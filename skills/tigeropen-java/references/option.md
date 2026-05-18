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
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionExpirationQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionExpirationQueryResponse;
import java.util.Arrays;

OptionExpirationQueryResponse exps = client.execute(
    OptionExpirationQueryRequest.newRequest(Arrays.asList("AAPL"), "US"));

// Each item: { symbol, optionSymbol, date (YYYY-MM-DD), timestamp (ms),
//              periodTag ("m"=monthly, "w"=weekly) }
```

---

## Get Option Briefs (Real-time)

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionBriefQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionBriefQueryResponse;
import com.tigerbrokers.stock.openapi.client.struct.OptionRealTimeQuoteGroup;

OptionBriefQueryResponse briefs = client.execute(
    OptionBriefQueryRequest.newRequest(
        Arrays.asList(OptionRealTimeQuoteGroup.builder()
            .symbol("AAPL")
            .expiry("2025-08-29")
            .strike("150.0")
            .right("CALL")
            .build())
    ));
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
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionChainQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionChainQueryResponse;
import com.tigerbrokers.stock.openapi.client.struct.OptionChainFilter;
import com.tigerbrokers.stock.openapi.client.struct.OptionChainModel;

// Plain chain
OptionChainQueryResponse chain = client.execute(
    OptionChainQueryRequest.newRequest(Arrays.asList(
        OptionChainModel.builder()
            .symbol("AAPL")
            .expiry("2025-08-29")
            .build())
    ));

// With filter and Greeks
OptionChainFilter filter = OptionChainFilter.builder()
    .impliedVolatilityMin(0.3)
    .deltaMin(0.2)
    .openInterestMin(100)
    .inTheMoney(true)
    .build();

OptionChainQueryResponse chainGreeks = client.execute(
    OptionChainQueryRequest.newRequest(
        Arrays.asList(OptionChainModel.builder()
            .symbol("AAPL").expiry("2025-08-29").build()),
        filter, true /* returnGreekValue */, "US"
    )
);
```

`OptionChainFilter` fields: `impliedVolatilityMin/Max`, `deltaMin/Max`, `gammaMin/Max`, `thetaMin/Max`, `vegaMin/Max`, `rhoMin/Max`, `openInterestMin/Max`, `volumeMin/Max`, `inTheMoney`.

When `returnGreekValue=true`, each row includes `impliedVol`, `delta`, `gamma`, `theta`, `vega`, `rho`.

---

## Get Option Depth

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionDepthQuoteRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionDepthQuoteResponse;

OptionDepthQuoteResponse depth = client.execute(
    OptionDepthQuoteRequest.newRequest(
        Arrays.asList("AAPL  250829C00150000"), "US")
);
```

Each entry has `asks` / `bids` arrays of `{ price, size, exchange }`. Exchange examples: `CBOE`, `NASDAQ`, `BOX`, `MIAX`, `PHLX`, `ISE`.

---

## Get Option Trade Ticks

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionTradeTickRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionTradeTickResponse;

OptionTradeTickResponse ticks = client.execute(
    OptionTradeTickRequest.newRequest(
        Arrays.asList("AAPL  250829C00150000")
    )
);
```

Each tick: `identifier`, `symbol`, `time`, `price`, `volume`, `exchange`, `direction`.

---

## Get Option K-line

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionKlineQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionKlineQueryResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.KType;

OptionKlineQueryResponse bars = client.execute(
    OptionKlineQueryRequest.newRequest(
        Arrays.asList("AAPL  250829C00150000"),
        KType.day,
        "2025-06-01",
        "2025-06-30"
    )
);
```

Supported `KType`: `day`, `min1`, `min5`, `min30`, `min60`.

Each bar: `identifier`, `time`, `open`, `high`, `low`, `close`, `volume`, `openInterest`.

---

## Option Indicator Calculation (Java-only)

The Java SDK includes a local Greeks calculator that replicates the server-side Black-Scholes computation, useful for what-if analyses without an extra server call.

```java
import com.tigerbrokers.stock.openapi.client.util.OptionCalcUtils;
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

OptionFundamentals greeks = OptionCalcUtils.calcOptionFundamentals(
    underlyingPrice, strike, timeToExpiry,
    riskFreeRate, volatility, isCall
);

System.out.printf(
    "Delta=%.4f, Gamma=%.4f, Theta=%.4f, Vega=%.4f, Rho=%.4f, Price=%.4f%n",
    greeks.getDelta(), greeks.getGamma(), greeks.getTheta(),
    greeks.getVega(), greeks.getRho(), greeks.getOptionPrice()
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
import com.tigerbrokers.stock.openapi.client.https.request.quote.OptionChainQueryRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.OptionChainQueryResponse;
import com.tigerbrokers.stock.openapi.client.struct.OptionChainFilter;
import com.tigerbrokers.stock.openapi.client.struct.OptionChainModel;
import com.tigerbrokers.stock.openapi.client.util.OptionCalcUtils;
import java.util.Arrays;

public class OptionScan {
    public static void main(String[] args) {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        OptionChainFilter f = OptionChainFilter.builder()
            .deltaMin(0.3).deltaMax(0.7)
            .openInterestMin(200)
            .build();

        OptionChainQueryResponse resp = client.execute(
            OptionChainQueryRequest.newRequest(
                Arrays.asList(OptionChainModel.builder()
                    .symbol("AAPL").expiry("2025-08-29").build()),
                f, true, "US"
            )
        );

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
