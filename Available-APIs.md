# 📡 nepse-data-api — Available Endpoints

A complete reference of all methods exposed by the `nepse-data-api` library.
All methods are available on both **`Nepse`** (sync) and **`AsyncNepse`** (async).

---

## 🗂️ Categories

- [Market Overview](#-market-overview)
- [Stock Data](#-stock-data)
- [Top Performers](#-top-performers)
- [Company Information](#-company-information)
- [Market Capitalization](#-market-capitalization)
- [Trading Data](#-trading-data)

---

## 📈 Market Overview

| Method | Parameters | Returns |
|--------|-----------|---------|
| `get_market_status()` | — | Market open/close status |
| `get_market_summary()` | — | Turnover, total transactions & summary |
| `get_nepse_index()` | — | Live NEPSE main index value |
| `get_sub_indices()` | — | Live sector sub-indices |
| `get_index_history(index, start_date, end_date)` | `index`: `"NEPSE"`, `"Banking"`, `"HydroPower"`, `"all"`, etc. · `start_date` / `end_date`: `"YYYY-MM-DD"` (optional) | Historical OHLCV index data |

**Example:**
```python
status  = nepse.get_market_status()
summary = nepse.get_market_summary()
index   = nepse.get_nepse_index()
sectors = nepse.get_sub_indices()
history = nepse.get_index_history("NEPSE", start_date="2026-01-01", end_date="2026-09-01")
all_idx = nepse.get_index_history("all")
```

---

## 📊 Stock Data

| Method | Parameters | Returns |
|--------|-----------|---------|
| `get_stocks(date)` | `date`: `"YYYY-MM-DD"` (optional, defaults to live) | Live or historical prices for all stocks |
| `get_security_details(security_id)` | `security_id`: integer ID from company list | Full details for a specific security |
| `get_historical_chart(id, start_date, end_date)` | `id`: security integer ID · `start_date` / `end_date`: `"YYYY-MM-DD"` | OHLCV chart data for a stock |

**Example:**
```python
from datetime import date

stocks  = nepse.get_stocks()                                          # live
stocks  = nepse.get_stocks(date="2026-09-15")                        # historical
details = nepse.get_security_details(58)
chart   = nepse.get_historical_chart(58, start_date="2026-01-01", end_date="2026-09-01")
```

---

## 🏆 Top Performers

| Method | Parameters | Returns |
|--------|-----------|---------|
| `get_top_gainers(limit)` | `limit`: integer (default 10) | Stocks with highest % gain |
| `get_top_losers(limit)` | `limit`: integer (default 10) | Stocks with highest % loss |
| `get_top_turnover()` | — | Stocks ranked by turnover value |
| `get_top_trade()` | — | Stocks ranked by trade volume |
| `get_top_transaction()` | — | Stocks ranked by number of transactions |

**Example:**
```python
gainers  = nepse.get_top_gainers(limit=5)
losers   = nepse.get_top_losers(limit=5)
turnover = nepse.get_top_turnover()
trades   = nepse.get_top_trade()
trans    = nepse.get_top_transaction()
```

---

## 🏢 Company Information

| Method | Parameters | Returns |
|--------|-----------|---------|
| `get_company_list()` | — | Full list of all listed companies |
| `get_security_list()` | — | Full list of all securities |
| `get_company_news(symbol)` | `symbol`: e.g. `"NABIL"` | Latest news for a company |
| `get_dividends(symbol)` | `symbol`: e.g. `"NABIL"` | Dividend history for a company |
| `get_agm(symbol)` | `symbol`: e.g. `"NABIL"` | AGM announcements for a company |

**Example:**
```python
companies = nepse.get_company_list()
securities = nepse.get_security_list()
news      = nepse.get_company_news(symbol="NABIL")
dividends = nepse.get_dividends(symbol="NABIL")
agm       = nepse.get_agm(symbol="NABIL")
```

---

## 💰 Market Capitalization

| Method | Parameters | Returns |
|--------|-----------|---------|
| `get_marcapbydate(date)` | `date`: `"YYYY-MM-DD"` (optional, defaults to latest) | Market cap, sensitive market cap, float market cap |

**Example:**
```python
latest = nepse.get_marcapbydate()
specific = nepse.get_marcapbydate(date="2026-04-24")
# Returns: businessDate, marCap, senMarCap, floatMarCap, senFloatMarCap
```

---

## 📋 Trading Data

| Method | Parameters | Returns |
|--------|-----------|---------|
| `get_market_depth(symbol)` | `symbol`: e.g. `"NABIL"` | Order book (buy/sell depth) |
| `get_floorsheet(symbol)` | `symbol`: e.g. `"NABIL"` | Floorsheet transaction records |
| `get_daily_trade(date)` | `date`: `"YYYY-MM-DD"` | Daily trade statistics for a date |

**Example:**
```python
depth      = nepse.get_market_depth(symbol="NABIL")
floorsheet = nepse.get_floorsheet(symbol="NABIL")
stats      = nepse.get_daily_trade(date="2026-02-12")
```

---

## ⚡ Async Usage

Every method above works identically with `AsyncNepse`:

```python
import asyncio
from nepse_data_api import AsyncNepse

async def main():
    nepse = AsyncNepse()
    gainers, status = await asyncio.gather(
        nepse.get_top_gainers(limit=5),
        nepse.get_market_status()
    )
    print(gainers, status)

asyncio.run(main())
```

---

**← Back to [README](README.md)**

