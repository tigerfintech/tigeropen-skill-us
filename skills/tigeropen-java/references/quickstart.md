# TradeUP OpenAPI — Java SDK Quickstart

## Overview

The TradeUP OpenAPI Java SDK provides trading and market data APIs for the U.S. market — stocks, ETFs (including fractional shares on Live), and options.

- Docs: <https://tradeupopenapi.readme.io/>
- Developer Platform: <https://developer.tradeup.com/>
- GitHub: <https://github.com/tigerbrokers/openapi-java-sdk>
- SDK Version: 2.4.3 | Java: JDK 1.7+ (64-bit); JDK 1.8+ recommended

### Supported Markets and Products

| Market | Stocks / ETFs | Options | Live | Paper |
|--------|---------------|---------|------|-------|
| US     | ✅ (incl. fractional, Live only) | ✅ | ✅ | ✅ |

## Installation

### Maven (Recommended)

```xml
<dependency>
  <groupId>io.github.tigerbrokers</groupId>
  <artifactId>openapi-java-sdk</artifactId>
  <version>2.4.3</version>
</dependency>
```

If the dependency cannot be resolved, add the Sonatype OSS repository:

```xml
<repositories>
  <repository>
    <id>sonatype-public</id>
    <name>sonatype-public</name>
    <url>https://oss.sonatype.org/content/groups/public/</url>
  </repository>
</repositories>
```

### Gradle

```groovy
dependencies {
    implementation 'io.github.tigerbrokers:openapi-java-sdk:2.4.3'
}
```

### Build from Source

```bash
git clone https://github.com/tigerbrokers/openapi-java-sdk.git
cd openapi-java-sdk
mvn clean install
```

We recommend [IntelliJ IDEA](https://www.jetbrains.com/idea/) as your IDE.

## Prerequisites

1. Open and fund a TradeUP account.
2. Apply for OpenAPI access:
   - Individual investors: <https://developer.tradeup.com/profile>
   - Institutional investors: log in via the TradeUP Institutional Hub → *Trade Setting* → *OpenAPI Authority*
3. Generate / download the RSA key pair from the Developer Platform.
4. Note your `tiger_id`, `account` (Live or Paper), and `license=TBUS`.
5. Download the `tiger_openapi_config.properties` file.

> The private key is **not stored on TradeUP's server** and disappears when the page is refreshed. Save it locally and securely. If lost, regenerate it.
> **Java SDK uses PKCS#8** (the `private_key_pk8` field). Python SDK uses PKCS#1.

## Account Types

| Type | Description |
|------|-------------|
| Live (Cash / RegT Margin) | Real funds. U.S. stocks, ETFs (incl. fractional), options. Extended hours and overnight orders supported. |
| Paper Trading | Simulated. Same APIs and order types but no real money. Use for development and strategy validation. |

## Configuration

### Properties File Format

Place `tiger_openapi_config.properties` in the directory referenced by `clientConfig.configFilePath`:

```properties
tiger_id=YOUR_TIGER_ID
account=12345678
license=TBUS
private_key_pk1=MIICXgIBAAKBgQC.....your_pkcs1_private_key
private_key_pk8=MIICeAIBADANBgk.....your_pkcs8_private_key
env=PROD
# Institutional users also need:
# secret_key=your_secret_key
```

> **License must be `TBUS`** for U.S. accounts. Some example screens in older docs show `TBHK`; that is wrong for the U.S. product.
>
> The Java SDK reads `private_key_pk8` first; `private_key_pk1` is a fallback.

### Client Initialization (Properties File)

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;
import com.tigerbrokers.stock.openapi.client.struct.enums.Language;
import com.tigerbrokers.stock.openapi.client.struct.enums.License;
import com.tigerbrokers.stock.openapi.client.struct.enums.TimeZoneId;
import com.tigerbrokers.stock.openapi.client.util.ApiLogger;

public class TradeUpClient {
    public static ClientConfig clientConfig = ClientConfig.DEFAULT_CONFIG;
    public static TigerHttpClient client;

    static {
        ApiLogger.setEnabled(true, "/var/log/tradeup_openapi/");

        clientConfig.configFilePath = "/Users/demo/props/";
        // Optional overrides
        // clientConfig.isSslSocket = true;
        // clientConfig.isAutoGrabPermission = true;
        // clientConfig.failRetryCounts = 2;            // up to 5
        // clientConfig.timeZone = TimeZoneId.NewYork;
        // clientConfig.language = Language.en_US;
        // clientConfig.license = License.TBUS;
        // clientConfig.secretKey = "xxxxxx";           // institutional only

        client = TigerHttpClient.getInstance().clientConfig(clientConfig);
    }
}
```

### Without a Properties File

```java
import com.tigerbrokers.stock.openapi.client.util.builder.AccountParamBuilder;
import com.tigerbrokers.stock.openapi.client.util.ConfigFileUtil;

ClientConfig clientConfig = ClientConfig.DEFAULT_CONFIG;
clientConfig.tigerId = "your_tiger_id";
clientConfig.defaultAccount = "your_account";
clientConfig.privateKey = ConfigFileUtil.readPrivateKey("/path/to/rsa_private_key_pkcs8.pem");
clientConfig.license = License.TBUS;
// clientConfig.secretKey = "xxx"; // institutional users only

TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(clientConfig);
```

### Configuration Reference

| Field | Description |
|-------|-------------|
| `configFilePath` | Directory containing `tiger_openapi_config.properties` |
| `tigerId` | Developer ID (overrides properties file) |
| `defaultAccount` | Account ID (Live or Paper); overrides properties file |
| `privateKey` | PKCS#8 RSA private key |
| `secretKey` | Institutional trader secret; not used by individuals |
| `license` | `License.TBUS` |
| `isSslSocket` | Whether the long-connection (push) socket uses SSL |
| `isAutoGrabPermission` | Auto-grab quote streaming slot on startup |
| `failRetryCounts` | Retries on failed requests (max 5) |
| `timeZone` | Default time zone (e.g. `TimeZoneId.NewYork`) |
| `language` | Default language |

## Complete Quickstart Example

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteMarketRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteMarketResponse;
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteRealTimeQuoteRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteRealTimeQuoteResponse;
import com.tigerbrokers.stock.openapi.client.https.request.quote.QuoteKlineRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.QuoteKlineResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.Market;
import com.tigerbrokers.stock.openapi.client.struct.enums.KType;
import com.tigerbrokers.stock.openapi.client.struct.enums.RightOption;
import java.util.Arrays;
import java.util.List;

public class TradeUpQuickstart {
    public static void main(String[] args) {
        ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
        cfg.configFilePath = "/Users/demo/props/";
        TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);

        // 1. Market status
        QuoteMarketResponse status =
            client.execute(QuoteMarketRequest.newRequest(Market.US));
        System.out.println("Market status: " + status);

        // 2. Real-time quotes
        List<String> symbols = Arrays.asList("AAPL", "TSLA", "SPY");
        QuoteRealTimeQuoteResponse rtq =
            client.execute(QuoteRealTimeQuoteRequest.newRequest(symbols));
        System.out.println("Quotes: " + rtq);

        // 3. Daily K-line for AAPL
        QuoteKlineResponse klines = client.execute(
            // (symbols, KType, beginDate, endDate) — there is no
            // (..., limit, RightOption) overload
            QuoteKlineRequest.newRequest(
                Arrays.asList("AAPL"), KType.day, "2026-06-01", "2026-06-30")
        );
        System.out.println("K-lines: " + klines);
    }
}
```

## Core Concepts

The Java SDK uses a request/response pattern with a single client:

| Component | Purpose |
|-----------|---------|
| `ClientConfig` | Auth + global settings |
| `TigerHttpClient` | Issues HTTPS requests |
| `WebSocketClient` | Real-time push via WebSocket — see [push.md](push.md) |
| `TigerHttpRequest` | Generic untyped request (uses `MethodName` enum) |
| Typed request classes (e.g. `QuoteKlineRequest`, `PlaceOrderRequest`) | Strongly typed wrappers; preferred |
| Typed response classes (e.g. `QuoteKlineResponse`) | Parsed responses |

## Enum Reference

```java
import com.tigerbrokers.stock.openapi.client.struct.enums.*;

Market.US                                       // ALL, US
SecType.STK                                     // STK, OPT, FOP
Currency.USD                                    // USD
Language.en_US                                  // zh_CN, zh_TW, en_US
License.TBUS                                    // TBUS

OrderType.MKT                                   // MKT, LMT, STP, STP_LMT
OrderStatus.Filled                              // Initial, PendingSubmit, Submitted,
                                                // PartiallyFilled, Filled, Cancelled,
                                                // Inactive, PendingCancel, Invalid,
                                                // Expired, Rejected
ActionType.BUY                                  // BUY, SELL
TimeInForce.DAY                                 // DAY, GTC, GTD
TradingSessionType.PRE_RTH_POST                 // PRE_RTH_POST, RTH, OVERNIGHT, FULL

KType.day                                       // day, week, month, year, min1, min3, min5,
                                                // min15, min30, min60
RightOption.br                                  // br (forward-adjusted), nr (no adjustment)
SegmentType.SEC                                 // SEC (Securities), C (Cash)
```

### `OrderStatus` semantics

Terminal states: `Filled`, `Cancelled`, `Inactive` / `Rejected`, `Expired`. Even when the final status is non-`Filled`, `filledQuantity > 0` may indicate a partial fill before termination.

### `TradingSessionType`

| Value | Description |
|-------|-------------|
| `PRE_RTH_POST` | Pre-market + Regular + Post-market |
| `RTH` | Regular Trading Hours only |
| `OVERNIGHT` | Overnight session |
| `FULL` | All sessions |

## `MethodName` Enums (for `TigerHttpRequest`)

Where strongly typed request classes do not exist, use `TigerHttpRequest` with a `MethodName`:

```java
import com.tigerbrokers.stock.openapi.client.https.request.TigerHttpRequest;
import com.tigerbrokers.stock.openapi.client.struct.enums.MethodName;

TigerHttpRequest req = new TigerHttpRequest(MethodName.MARKET_STATE);
TigerHttpResponse resp = client.execute(req);
```

Common method names: `MARKET_STATE`, `TRADING_CALENDAR`, `QUOTE_REAL_TIME`, `KLINE`, `OPTION_EXPIRATION`, `OPTION_CHAIN`, `OPTION_BRIEF`, `OPTION_KLINE`, `SCAN_STOCK`, `ORDERS`, `ACTIVE_ORDERS`, `CANCEL_ORDER`, `MODIFY_ORDER`, `PLACE_ORDER`, `PREVIEW_ORDER`, `TRANSACTIONS`, `CONTRACT`, `CONTRACTS`, `PRIME_ASSETS`, `POSITIONS`, `SEGMENT_FUND_AVAILABLE`, `FUNDING_HISTORY`, `FUND_DETAIL`, `ACCOUNTS`, `ASSETS_HISTORY_ANALYTICS`, `INTERNAL_FUND_TRANSFER_HISTORY`, `MAX_TRADABLE_QUANTITY`, `DEPOSIT_WITHDRAWAL_RECORD`.

## Object Reference

### `Account` / `AccountProfile`

| Field | Description |
|-------|-------------|
| `account` | Trading account ID |
| `accountType` | `PAPER` or `STANDARD` |
| `capability` | `CASH` (cash) or `MGRN` (Reg T margin) |
| `status` | `New` / `Funded` / `Open` / `Pending` / `Abandoned` / `Rejected` / `Closed` / `Unknown` |

### `PortfolioAccount` (Prime Assets)

`PrimeAssetsResponse.getResponse()` exposes a `PortfolioAccount`:

| Field | Description |
|-------|-------------|
| `getSegments()` | Map of `SegmentType` → `Segment` (typically `SEC` and `C`) |
| `Segment.netLiquidation` | Net liquidation value |
| `Segment.cashBalance` | Cash balance |
| `Segment.cashAvailableForTrade` | Available funds |
| `Segment.buyingPower` | Buying power |
| `Segment.grossPositionValue` | Gross position value |
| `Segment.unrealizedPL`, `realizedPL` | P&L |
| `Segment.initMargin`, `maintainMargin` | Margins |
| `Segment.currencyAssets` | Map of `currency` → `CurrencyAsset` |

### `Position`

| Field | Description |
|-------|-------------|
| `contract` | `Contract` object |
| `position` (`quantity`) | Quantity |
| `averageCost` | Cost basis |
| `latestPrice` | Latest price |
| `marketValue` | Market value |
| `unrealizedPnl` / `realizedPnl` | P&L |
| `salableQuantity` | Salable quantity |

### `Order`

| Field | Description |
|-------|-------------|
| `id`, `orderId` | Server / user IDs |
| `symbol` | Symbol |
| `action` | `BUY` / `SELL` |
| `orderType` | `MKT`, `LMT`, `STP`, `STP_LMT` |
| `status` | `OrderStatus` |
| `totalQuantity`, `filledQuantity` | Quantities |
| `limitPrice`, `auxPrice` | Prices |
| `avgFillPrice` | Average fill price |
| `tradeTime` | Trade timestamp |
| `timeInForce` | `DAY` / `GTC` / `GTD` |
| `outsideRth` | Extended-hours flag |

### `Contract`

| Field | Description |
|-------|-------------|
| `symbol` | Symbol |
| `secType` | `STK` / `OPT` / `FOP` |
| `currency` | `USD` |
| `exchange` | Exchange |
| `name` | Display name |
| `expiry` | Options expiry |
| `strike` | Options strike |
| `right` (`putCall`) | `CALL` / `PUT` |
| `multiplier` | Multiplier |
| `lotSize` | Lot size |
| `shortable` | Whether shortable |
| `minTick` | Minimum tick |

## Quote Permissions

API quote permissions are independent of the TradeUP app and must be subscribed separately.

| Permission | Purpose |
|------------|---------|
| `usQuoteBasic` | U.S. Level-1 quotes (Nasdaq Basic) |
| `usStockQuoteLv2Totalview` | U.S. Level-2 quotes (Nasdaq TotalView, 40 levels) |
| `usOptionQuote` | U.S. options quotes (OPRA) |

Use `MethodName.GRAB_QUOTE_PERMISSION` to claim the streaming slot, and `MethodName.GET_QUOTE_PERMISSION` to inspect what your account holds. For market data fee questions, contact <service@tradeup.com>.

## Rate Limits

60-second rolling window:

| Limit | APIs |
|-------|------|
| 120 / min | Place / cancel / modify / query orders, real-time quotes, intraday, ticks, option quotes |
| 60 / min | Option chains, depth, contracts, K-lines, assets, positions, transactions |
| 10 / min | Quote permission, market status, symbol list, stock detail |

Exceeding the limit returns `code=4` or `code=5` (HTTP 429).

## Error Codes

See <https://tradeupopenapi.readme.io/docs/error-codes>. Common codes:

| Code | Description |
|------|-------------|
| `0` | Success |
| `1` | Server error |
| `2` | Network timeout |
| `4` | Access denied |
| `5` | Rate limit |
| `1000` | Common parameter error |
| `1010` | Business parameter error |
| `1100` | Live account trade error |
| `1300` | Paper account trade error |
| `4000` | Permission denied |
| `4001` | Kicked out by a new connection |

## FAQ

### PKCS#8 vs PKCS#1

Java SDK requires PKCS#8 for `private_key_pk8`. Convert PEM → DER base64:

```bash
# PKCS#1 PEM → PKCS#8 DER base64
openssl pkcs8 -topk8 -inform PEM -outform DER -nocrypt \
    -in pk1.pem | base64 | tr -d '\n'
```

### `ConfigFileUtil.readPrivateKey`

`ConfigFileUtil.readPrivateKey("/path/to/rsa_private_key_pkcs8.pem")` reads a PEM file and returns the DER-base64 string ready to assign to `clientConfig.privateKey`.

### Logging

```java
ApiLogger.setEnabled(true, "/var/log/tradeup_openapi/");
```

Then `tail -F /var/log/tradeup_openapi/api.log` for request / response traces.

## Notes

- `ClientConfig.DEFAULT_CONFIG` is a singleton; configure it once, reuse the same `TigerHttpClient`.
- `private_key_pk8` is read first; `private_key_pk1` is the fallback.
- Quote permissions are purchased separately from the app.
- Trading commissions follow the TradeUP app pricing — no extra OpenAPI fee.
- Official docs: <https://tradeupopenapi.readme.io/>
- Support: <service@tradeup.com>
