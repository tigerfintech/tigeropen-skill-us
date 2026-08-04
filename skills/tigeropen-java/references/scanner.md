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
import com.tigerbrokers.stock.openapi.client.https.domain.quote.model.BaseFilter;
import com.tigerbrokers.stock.openapi.client.https.domain.quote.model.SortFieldData;
import com.tigerbrokers.stock.openapi.client.struct.enums.Market;
import com.tigerbrokers.stock.openapi.client.struct.enums.SortDir;
import com.tigerbrokers.stock.openapi.client.struct.enums.StockField;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

// Filters are built with BaseFilter.builder(): fieldName + filterMin/filterMax
List<BaseFilter> baseFilters = new ArrayList<>();
baseFilters.add(BaseFilter.builder()
        .fieldName(StockField.StockField_MarketValue)
        .filterMin(1e10D)                       // > $10B
        .build());
baseFilters.add(BaseFilter.builder()
        .fieldName(StockField.StockField_PeTTM)
        .filterMax(30.0D)                       // PE < 30
        .build());

SortFieldData sort = SortFieldData.builder()
        .fieldName(StockField.StockField_MarketValue.getIndex())
        .sortDir(SortDir.SortDir_Descend)
        .build();

// newRequest(market, baseFilters, accumulateFilters, financialFilters,
//            multiTagFilters, sortFieldData, page, pageSize[, cursorId])
MarketScannerResponse resp = client.execute(MarketScannerRequest.newRequest(
        Market.US, baseFilters, null, null, null, sort, 1, 20));

System.out.println("Total: " + resp.getMarketScannerBatchItem().getTotalCount());
```

> There are no `StockRangeFilter` / `AccumulateRangeFilter` / `FinancialRangeFilter` /
> `MultiTagFilter` classes, and no `struct.scanner` / `struct.enums.scanner` packages.
> Filters live in `https.domain.quote.model` (`BaseFilter`, `AccumulateFilter`,
> `FinancialFilter`, `MultiTagsRelationFilter`) and the field enums in
> `struct.enums` (`StockField`, `AccumulateField`, `FinancialField`, `MultiTagField`).
> `SortDir` values are `SortDir_No` / `SortDir_Ascend` / `SortDir_Descend`.

### Pagination via `cursorId`

```java
List<BaseFilter> pageFilters = new ArrayList<>();
pageFilters.add(BaseFilter.builder()
        .fieldName(StockField.StockField_MarketValue)
        .filterMin(1e10D)
        .build());
SortFieldData pageSort = SortFieldData.builder()
        .fieldName(StockField.StockField_MarketValue.getIndex())
        .sortDir(SortDir.SortDir_Descend)
        .build();

MarketScannerResponse pageResp = client.execute(MarketScannerRequest.newRequest(
        Market.US, pageFilters, null, null, null, pageSort, 1, 20));

String cursorId = pageResp.getMarketScannerBatchItem().getCursorId();
int page = 1;
int totalPage = pageResp.getMarketScannerBatchItem().getTotalPage();
while (page < totalPage && cursorId != null) {
    page++;
    pageResp = client.execute(MarketScannerRequest.newRequest(
            Market.US, pageFilters, null, null, null, pageSort, page, 20, cursorId));
    cursorId = pageResp.getMarketScannerBatchItem().getCursorId();
}
```

> `page` / `totalPage` / `totalCount` / `cursorId` are read from
> `resp.getMarketScannerBatchItem()`.

### Today's Gainers

```java
List<BaseFilter> changeFilters = new ArrayList<>();
changeFilters.add(BaseFilter.builder()
        .fieldName(StockField.StockField_current_ChangeRate)
        .filterMin(3.0D)
        .build());

SortFieldData sortByChg = SortFieldData.builder()
        .fieldName(StockField.StockField_current_ChangeRate.getIndex())
        .sortDir(SortDir.SortDir_Descend)
        .build();

MarketScannerResponse gain = client.execute(MarketScannerRequest.newRequest(
        Market.US, changeFilters, null, null, null, sortByChg, 1, 20));
```

### High Annual ROE

```java
import com.tigerbrokers.stock.openapi.client.https.domain.quote.model.AccumulateFilter;
import com.tigerbrokers.stock.openapi.client.struct.enums.AccumulateField;
import com.tigerbrokers.stock.openapi.client.struct.enums.AccumulatePeriod;

// AccumulateFilter.builder() uses .period(...), not .accumulatePeriod(...)
List<AccumulateFilter> accFilters = new ArrayList<>();
accFilters.add(AccumulateFilter.builder()
        .fieldName(AccumulateField.AccumulateField_ROE)
        .filterMin(0.15D)                       // 15%
        .period(AccumulatePeriod.ANNUAL)
        .build());

MarketScannerResponse roeResp = client.execute(MarketScannerRequest.newRequest(
        Market.US, null, accFilters, null, null, null, 1, 20));
```

### `FinancialField` (LTM)

```java
import com.tigerbrokers.stock.openapi.client.https.domain.quote.model.FinancialFilter;
import com.tigerbrokers.stock.openapi.client.struct.enums.FinancialField;
import com.tigerbrokers.stock.openapi.client.struct.enums.FinancialPeriod;

// FinancialFilter.builder() uses .quarter(...), not .financialPeriod(...)
List<FinancialFilter> finFilters = new ArrayList<>();
finFilters.add(FinancialFilter.builder()
        .fieldName(FinancialField.FinancialField_ReturnOnEquityRate)
        .filterMin(0.15D)
        .quarter(FinancialPeriod.LTM)
        .build());

MarketScannerResponse finResp = client.execute(MarketScannerRequest.newRequest(
        Market.US, null, null, finFilters, null, null, 1, 20));
```

### `MultiTagField`

```java
import com.tigerbrokers.stock.openapi.client.https.domain.quote.model.MultiTagsRelationFilter;
import com.tigerbrokers.stock.openapi.client.struct.enums.MultiTagField;

List<MultiTagsRelationFilter> tagFilters = new ArrayList<>();
tagFilters.add(MultiTagsRelationFilter.builder()
        .fieldName(MultiTagField.MultiTagField_Concept)
        .tagList(Arrays.asList("BK1549", "BK1541"))
        .build());

MarketScannerResponse tagResp = client.execute(MarketScannerRequest.newRequest(
        Market.US, null, null, null, tagFilters, null, 1, 20));
```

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
| `MultiTagField_Industry` | Industry codes (use `MarketScannerTagsRequest` to enumerate) |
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
        Arrays.asList(MultiTagField.MultiTagField_Industry)
    )
);
```

Returns the list of valid tag values for each requested field.

---

## Combined Example: Big, Profitable, Cheap

Base / accumulate / financial / multi-tag filters are **separate lists**, each
passed in its own `newRequest` slot — they cannot be mixed into one `List<BaseFilter>`.

```java
List<BaseFilter> comboBase = new ArrayList<>();
comboBase.add(BaseFilter.builder()
        .fieldName(StockField.StockField_MarketValue).filterMin(1e10D).build());
comboBase.add(BaseFilter.builder()
        .fieldName(StockField.StockField_PeTTM).filterMax(30.0D).build());

List<AccumulateFilter> comboAcc = new ArrayList<>();
comboAcc.add(AccumulateFilter.builder()
        .fieldName(AccumulateField.AccumulateField_ROE)
        .filterMin(0.15D)
        .period(AccumulatePeriod.ANNUAL)
        .build());

List<MultiTagsRelationFilter> comboTags = new ArrayList<>();
comboTags.add(MultiTagsRelationFilter.builder()
        .fieldName(MultiTagField.MultiTagField_Type)
        .tagList(Arrays.asList("0"))
        .build());

SortFieldData comboSort = SortFieldData.builder()
        .fieldName(StockField.StockField_MarketValue.getIndex())
        .sortDir(SortDir.SortDir_Descend)
        .build();

MarketScannerResponse res = client.execute(MarketScannerRequest.newRequest(
        Market.US, comboBase, comboAcc, null, comboTags, comboSort, 1, 50));
```

---

## Notes

- `cursorId` from one page is required for the next request; pass `null` to start from page 1.
- Heavy multi-filter scans count against the medium-frequency rate bucket (60 / min). See [quickstart.md](quickstart.md#rate-limits).
- Results reflect the latest snapshot at request time; for streaming use [push.md](push.md).
