# TradeUP OpenAPI — Stock Scanner (Python, US Market)

> Reference for the U.S. stock screener (`market_scanner` and `get_market_scanner_tags`).
>
> Source docs: <https://tradeupopenapi.readme.io/>

## Workflow

```
1. Pick filter conditions
2. Build a list of StockFilter objects
3. Set sorting via SortFilterData
4. Call market_scanner
5. Read results page-by-page via cursor_id
```

## Initialize

```python
from tigeropen.quote.domain.filter import StockFilter, SortFilterData
from tigeropen.common.consts.filter_fields import (
    StockField, AccumulateField, FinancialField, MultiTagField,
    AccumulatePeriod, FinancialPeriod,
)
from tigeropen.common.consts import Market, SortDirection
from tigeropen.quote.quote_client import QuoteClient
from tigeropen.tiger_open_config import TigerOpenClientConfig

quote = QuoteClient(TigerOpenClientConfig(props_path='/path/to/config/'))
```

---

## `market_scanner`

### Basic Example: Large-cap, Low PE

```python
f_cap = StockFilter(StockField.MarketValue, filter_min=1e10)   # > $10B
f_pe  = StockFilter(StockField.PeTTM, filter_max=30)           # PE TTM < 30
sort  = SortFilterData(StockField.MarketValue, sort_dir=SortDirection.DESC)

result = quote.market_scanner(
    market=Market.US,
    filters=[f_cap, f_pe],
    sort_field_data=sort,
    page_size=20,
)

print(f"Total: {result.total_count}")
for item in result.items:
    print(f"{item.symbol}: cap={item[f_cap]:.2e}, PE={item[f_pe]:.1f}")
```

### Pagination

```python
cursor_id = result.cursor_id
while result.page < result.total_page - 1 and cursor_id:
    result = quote.market_scanner(
        market=Market.US,
        filters=[f_cap, f_pe],
        sort_field_data=sort,
        page_size=20,
        cursor_id=cursor_id,
    )
    cursor_id = result.cursor_id
    for item in result.items:
        print(item.symbol, item[f_cap])
```

### Today's Gainers

```python
f_change = StockFilter(StockField.current_ChangeRate, filter_min=3)
sort     = SortFilterData(StockField.current_ChangeRate, sort_dir=SortDirection.DESC)

result = quote.market_scanner(
    market=Market.US, filters=[f_change],
    sort_field_data=sort, page_size=20,
)
for item in result.items:
    print(f"{item.symbol}: +{item[f_change]:.1f}%")
```

### High Annual ROE

`AccumulateField.ROE` requires an `accumulate_period`. ROE values are decimals (`0.15` = 15%).

```python
f_roe = StockFilter(
    AccumulateField.ROE,
    filter_min=0.15,
    accumulate_period=AccumulatePeriod.ANNUAL,
)
sort = SortFilterData(
    AccumulateField.ROE,
    sort_dir=SortDirection.DESC,
    period=AccumulatePeriod.ANNUAL,
)
result = quote.market_scanner(
    market=Market.US, filters=[f_roe],
    sort_field_data=sort, page_size=20,
)
for item in result.items:
    print(f"{item.symbol}: ROE={item[f_roe]*100:.1f}%")
```

### `FinancialField` (LTM)

```python
f_roe_fin = StockFilter(
    FinancialField.ReturnOnEquityRate,
    filter_min=0.15,
    financial_period=FinancialPeriod.LTM,
)
result = quote.market_scanner(
    market=Market.US, filters=[f_roe_fin], page_size=20,
)
```

### `MultiTagField`: Has Options, Not an ETF

```python
f_opts = StockFilter(MultiTagField.OptionsAvailable, tag_list=['1'])
f_etf  = StockFilter(MultiTagField.Type, tag_list=['0'])  # 0 = common stock

result = quote.market_scanner(
    market=Market.US,
    filters=[f_opts, f_etf],
    page_size=20,
)
```

---

## Field Types

| Type | Import | Use case | Period required? |
|------|--------|----------|------------------|
| `StockField` | `filter_fields.StockField` | Real-time price, volume, market cap, PE | No |
| `AccumulateField` | `filter_fields.AccumulateField` | Period-aware metrics (ROE, revenue growth, change rate) | Yes (`accumulate_period`) |
| `FinancialField` | `filter_fields.FinancialField` | LTM financial metrics (margins, ROE) | Fixed `FinancialPeriod.LTM` |
| `MultiTagField` | `filter_fields.MultiTagField` | Industry, theme, options-availability tags | No (`tag_list`) |

---

## Common Fields

### `StockField` — price / market data

| Field | Description |
|-------|-------------|
| `MarketValue` | Total market cap |
| `FloatMarketVal` | Float market cap |
| `current_ChangeRate` | Intraday change % |
| `Volume` | Volume |
| `Amount` | Turnover amount |
| `TurnoverRate` | Turnover rate |
| `PeTTM` | TTM P/E ratio |
| `CurPrice` | Latest price |
| `Week52High` / `Week52Low` | 52-week high / low |

### `AccumulateField` — period-aware (requires `accumulate_period`)

| Field | Description | Value semantics |
|-------|-------------|-----------------|
| `ChangeRate` | Change % over period | Percent (e.g. `5.0`) |
| `ROE` | Return on equity | Decimal (`0.15` = 15%) |
| `ROA` | Return on assets | Decimal |
| `NetIncome_Ratio_Annual` | Net income YoY growth | Percent |
| `GrossProfitRate` | Gross margin | Decimal |
| `Total_Revenue` | Revenue | Absolute |

### `AccumulatePeriod` common values

`ANNUAL`, `QUARTERLY`, `SEMIANNUAL`, `Five_Days`, `Beginning_Of_The_Year_To_Now`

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
| `IndustryCode` | Industry codes (use `get_market_scanner_tags` to enumerate) |
| `ExchangeCode` | Listing venue |

---

## `get_market_scanner_tags`

```python
tags = quote.get_market_scanner_tags(
    field=MultiTagField.IndustryCode,
    market=Market.US,
)
# Returns the list of valid tag values for the given field.
# Use the result to build tag_list= filters dynamically.
```

---

## Combined Example: Big, Profitable, Cheap

```python
filters = [
    StockFilter(StockField.MarketValue, filter_min=1e10),                            # > $10B
    StockFilter(StockField.PeTTM, filter_max=30),                                    # PE < 30
    StockFilter(
        AccumulateField.ROE, filter_min=0.15,
        accumulate_period=AccumulatePeriod.ANNUAL,
    ),                                                                               # ROE > 15%
    StockFilter(MultiTagField.Type, tag_list=['0']),                                 # exclude ETFs
]
sort = SortFilterData(StockField.MarketValue, sort_dir=SortDirection.DESC)

result = quote.market_scanner(
    market=Market.US, filters=filters,
    sort_field_data=sort, page_size=50,
)
print(f"Found {result.total_count} candidates")
for it in result.items:
    print(it.symbol)
```

---

## Notes

- Accessing a filter's value on a returned item uses `item[filter]` (the filter object is the key), not `item['MarketValue']`.
- `cursor_id` returned by one page is required for the next call to advance.
- Heavy multi-filter scans count against the medium-frequency rate bucket (60 / min). See [quickstart.md](quickstart.md#rate-limits).
- Results reflect the latest snapshot at request time; for streaming use [push.md](push.md).
