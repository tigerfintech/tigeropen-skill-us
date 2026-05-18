# TradeUP OpenAPI — Stock Scanner (Java, US Market)

> Reference for the U.S. stock screener via the Java SDK (`MethodName.SCAN_STOCK` and the `MarketScannerRequest` / `MarketScannerTagsRequest` typed requests).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Workflow

```
1. Pick filter conditions
2. Build a list of StockFilter / AccumulateFilter / FinancialFilter / MultiTagFilter
3. Set sort field / direction
4. Call market_scanner
5. Read pages via cursorId
```

## Initialize

```java
import com.tigerbrokers.stock.openapi.client.config.ClientConfig;
import com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient;

ClientConfig cfg = ClientConfig.DEFAULT_CONFIG;
cfg.configFilePath = "/Users/demo/props/";
TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(cfg);
```

---

## `market_scanner`

### Basic Example: Large-cap, Low PE

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.MarketScannerRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.MarketScannerResponse;
import com.tigerbrokers.stock.openapi.client.struct.enums.Market;
import com.tigerbrokers.stock.openapi.client.struct.enums.SortDir;
import com.tigerbrokers.stock.openapi.client.struct.enums.scanner.StockField;
import com.tigerbrokers.stock.openapi.client.struct.scanner.BaseFilter;
import com.tigerbrokers.stock.openapi.client.struct.scanner.StockRangeFilter;
import com.tigerbrokers.stock.openapi.client.struct.scanner.SortFieldData;
import java.util.Arrays;

StockRangeFilter cap = StockRangeFilter.newFilter(StockField.MarketValue)
    .minValue(1e10);                           // > $10B
StockRangeFilter pe = StockRangeFilter.newFilter(StockField.PeTTM)
    .maxValue(30.0);                           // PE < 30

SortFieldData sort = SortFieldData.builder()
    .field(StockField.MarketValue)
    .sortDir(SortDir.DESC)
    .build();

MarketScannerResponse resp = client.execute(
    MarketScannerRequest.newRequest(Market.US,
        Arrays.<BaseFilter>asList(cap, pe),
        sort,
        20 /* page size */, null /* cursorId */)
);

System.out.println("Total: " + resp.getTotalCount());
resp.getItems().forEach(it ->
    System.out.println(it.getSymbol() + " cap=" + it.fieldValue(cap)));
```

### Pagination via `cursorId`

```java
String cursorId = resp.getCursorId();
while (resp.getPage() < resp.getTotalPage() - 1 && cursorId != null) {
    resp = client.execute(MarketScannerRequest.newRequest(
        Market.US,
        Arrays.<BaseFilter>asList(cap, pe),
        sort, 20, cursorId
    ));
    cursorId = resp.getCursorId();
    resp.getItems().forEach(it -> System.out.println(it.getSymbol()));
}
```

### Today's Gainers

```java
StockRangeFilter change = StockRangeFilter.newFilter(StockField.current_ChangeRate)
    .minValue(3.0);
SortFieldData sortByChg = SortFieldData.builder()
    .field(StockField.current_ChangeRate).sortDir(SortDir.DESC).build();

MarketScannerResponse gain = client.execute(MarketScannerRequest.newRequest(
    Market.US, Arrays.<BaseFilter>asList(change), sortByChg, 20, null
));
```

### High Annual ROE

```java
import com.tigerbrokers.stock.openapi.client.struct.enums.scanner.AccumulateField;
import com.tigerbrokers.stock.openapi.client.struct.enums.scanner.AccumulatePeriod;
import com.tigerbrokers.stock.openapi.client.struct.scanner.AccumulateRangeFilter;

AccumulateRangeFilter roe = AccumulateRangeFilter.newFilter(AccumulateField.ROE)
    .minValue(0.15)                          // 15%
    .accumulatePeriod(AccumulatePeriod.ANNUAL);

SortFieldData sortByRoe = SortFieldData.builder()
    .field(AccumulateField.ROE)
    .sortDir(SortDir.DESC)
    .accumulatePeriod(AccumulatePeriod.ANNUAL)
    .build();

MarketScannerResponse roeResp = client.execute(MarketScannerRequest.newRequest(
    Market.US, Arrays.<BaseFilter>asList(roe), sortByRoe, 20, null
));
```

### `FinancialField` (LTM)

```java
import com.tigerbrokers.stock.openapi.client.struct.enums.scanner.FinancialField;
import com.tigerbrokers.stock.openapi.client.struct.enums.scanner.FinancialPeriod;
import com.tigerbrokers.stock.openapi.client.struct.scanner.FinancialRangeFilter;

FinancialRangeFilter roeFin = FinancialRangeFilter.newFilter(
    FinancialField.ReturnOnEquityRate)
    .minValue(0.15)
    .financialPeriod(FinancialPeriod.LTM);
```

### `MultiTagField`

```java
import com.tigerbrokers.stock.openapi.client.struct.enums.scanner.MultiTagField;
import com.tigerbrokers.stock.openapi.client.struct.scanner.MultiTagFilter;
import java.util.Arrays;

MultiTagFilter hasOptions = MultiTagFilter.newFilter(MultiTagField.OptionsAvailable)
    .tagList(Arrays.asList("1"));

MultiTagFilter notEtf = MultiTagFilter.newFilter(MultiTagField.Type)
    .tagList(Arrays.asList("0"));            // 0 = common stock
```

---

## Common Fields

### `StockField` — price / market data

| Field | Description |
|-------|-------------|
| `MarketValue` | Total market cap |
| `FloatMarketVal` | Float market cap |
| `current_ChangeRate` | Intraday change % |
| `Volume`, `Amount` | Volume, turnover |
| `TurnoverRate` | Turnover rate |
| `PeTTM` | TTM P/E |
| `CurPrice` | Latest price |
| `Week52High` / `Week52Low` | 52-week high / low |

### `AccumulateField` — period-aware

| Field | Description | Value semantics |
|-------|-------------|-----------------|
| `ChangeRate` | Change % over period | Percent (e.g. `5.0`) |
| `ROE` | Return on equity | Decimal (`0.15` = 15%) |
| `ROA` | Return on assets | Decimal |
| `NetIncome_Ratio_Annual` | Net income YoY growth | Percent |
| `GrossProfitRate` | Gross margin | Decimal |
| `Total_Revenue` | Revenue | Absolute |

`AccumulatePeriod`: `ANNUAL`, `QUARTERLY`, `SEMIANNUAL`, `Five_Days`, `Beginning_Of_The_Year_To_Now`.

### `FinancialField` (LTM)

| Field | Description |
|-------|-------------|
| `TotalRevenue` | Last twelve months revenue |
| `NetIncome` | Net income LTM |
| `EpsDiluted` | Diluted EPS LTM |
| `ReturnOnEquityRate` | ROE LTM |
| `PriceEarningRate` | P/E LTM |
| `PriceBookRate` | P/B |

### `MultiTagField`

| Field | Tag values |
|-------|------------|
| `OptionsAvailable` | `1` = has options, `0` = no options |
| `Type` | `0` = common stock, `1` = ETF, others per tag list |
| `IndustryCode` | Industry codes (use `MarketScannerTagsRequest` to enumerate) |
| `ExchangeCode` | Listing venue |

---

## `get_market_scanner_tags`

```java
import com.tigerbrokers.stock.openapi.client.https.request.quote.MarketScannerTagsRequest;
import com.tigerbrokers.stock.openapi.client.https.response.quote.MarketScannerTagsResponse;
import java.util.Arrays;

MarketScannerTagsResponse tags = client.execute(
    MarketScannerTagsRequest.newRequest(
        Market.US,
        Arrays.<MultiTagField>asList(MultiTagField.IndustryCode)
    )
);
```

Returns the list of valid tag values for each requested field.

---

## Combined Example: Big, Profitable, Cheap

```java
List<BaseFilter> filters = Arrays.asList(
    StockRangeFilter.newFilter(StockField.MarketValue).minValue(1e10),
    StockRangeFilter.newFilter(StockField.PeTTM).maxValue(30.0),
    AccumulateRangeFilter.newFilter(AccumulateField.ROE)
        .minValue(0.15).accumulatePeriod(AccumulatePeriod.ANNUAL),
    MultiTagFilter.newFilter(MultiTagField.Type).tagList(Arrays.asList("0"))
);

SortFieldData sort = SortFieldData.builder()
    .field(StockField.MarketValue).sortDir(SortDir.DESC).build();

MarketScannerResponse res = client.execute(
    MarketScannerRequest.newRequest(Market.US, filters, sort, 50, null)
);
```

---

## Notes

- `cursorId` from one page is required for the next request; pass `null` to start from page 1.
- Heavy multi-filter scans count against the medium-frequency rate bucket (60 / min). See [quickstart.md](quickstart.md#rate-limits).
- Results reflect the latest snapshot at request time; for streaming use [push.md](push.md).
