# StockLens Tool Reference

All **73 installed tools** are listed here (as of 1.2.0). Tools added later are
collected under [Newer tools](#-newer-tools). For the product overview and setup, see the [README](../../README.en.md).

[🇰🇷 한국어](../ko/TOOLS.md)

---

## 🇰🇷 Korean Stocks (32)

Data source: Naver Finance (public data, no API key).

### Basic Lookup (7)

#### `get_market_clock`
Returns KRX and US market status, weekend/holiday state, last trading day, and next open day in one call.
- No parameters
- Use before stock analysis to anchor price, chart, and flow data to the correct market session
- Includes KRX and NYSE/NASDAQ pre-market, regular, after-hours, and closed states

⚠️ Call this before interpreting current prices, charts, or investor flow when date freshness matters.

#### `search` / `search_stock`
Find stocks by name or code (same tool, two names).

- `query` (str): company name (Korean/English) or 6-digit code
- Examples: `"Samsung Electronics code"`, `"search SK Hynix"`

⚠️ If you only know the name, **always call this first** — never guess 6-digit codes.

#### `get_price`
Current price + open/high/low/volume snapshot.
- `code` (str): 6-digit Korean ticker
- Example: `"Samsung current price?"`

#### `get_chart`
OHLCV time series (daily/weekly/monthly).
- `code` (str), `timeframe` (`day|week|month`, default `day`), `count` (int, default 120, max 500)
- Example: `"SK Hynix 120-day candles"`, `"Kakao 60 weekly bars"`

#### `get_flow`
Investor flow (foreign/institutional net buying, daily).
- `code` (str), `days` (int, default 20, max 60)
- Note: Naver does not provide retail investor flow column.

#### `get_financial`
Financial metrics (PER, PBR, market cap, EPS, BPS).

#### `get_index`
KOSPI / KOSDAQ index snapshot, market-wide investor net buying, and KOSPI 200 futures (live value, recent closes, futures investor net buying).

---

### Technical Indicators (2)

#### `get_indicators`
15 indicators for a single stock (MA/RSI/MACD/Bollinger/Stochastic/OBV/support-resistance, etc.).
- `code` (str), `days` (int, default 260), `include` (list), `timeframe` (`day|week|month`)
- Available: `ma`, `ma_phase`, `ma_slope`, `ma_cross`, `rsi`, `macd`, `bollinger`, `stochastic`, `obv`, `volume`, `position`, `candle`, `support_resistance`, `volume_profile`, `price_channel`

⚠️ For scoring/screening. Use `get_chart` for chart visualization.

#### `get_indicators_bulk`
Parallel indicators across multiple stocks (core screening tool).
- `codes` (list, max 50), `days`, `include`

---

### Intraday bars (2) - broker connection

Connect a broker Open API in LeetKit Manager to unlock Korean and US
intraday bars. **One broker is enough** - Korea Investment & Securities
(KIS) and Kiwoom Securities both serve KR and US intraday. Only
quotation-scope App Key and App Secret are used. Account numbers and order
features are not supported and never will be connected.

- Intervals: `1m` `3m` `5m` `10m` `15m` `30m` `60m` `120m` `240m`
- Markets: `KR` (KRX regular session 09:00-15:30), `US` (NYSE/NASDAQ/AMEX
  regular session 09:30-16:00). Regular session only for now
- Broker data is always aggregated by StockLens from raw 1-minute bars,
  anchored to the exchange session
- 120m/240m produce a shorter session-tail bar (e.g. KR 240m = one full
  09:00-13:00 bar plus a 150-minute 13:00-15:30 tail). Do not compare tail
  volume directly with full bars
- In-progress bars are excluded by default (`completed_only=False` to include)
- Daily/weekly/monthly stay on the existing `get_chart` / `get_us_chart`
  (Naver/Yahoo). Broker daily history is not offered until adjusted-price
  handling is verified

Data source modes (chosen in Manager): automatic (recommended),
broker-first, and legacy (zero broker calls, identical to pre-connection
behavior). Once a broker is connected, intraday requests stay on the
broker: there is NO silent switching to Yahoo on failure (volume basis
differs between sources). Errors are reported honestly; pass
source="yahoo" explicitly if you want Yahoo instead. Sources are never
mixed inside one response; the meta always records `provider` and
`fallback_used`.

US intraday volume basis (measured): broker US minute volume counts only
the listing exchange's trades (NYSE/NASDAQ), while Yahoo reports the
consolidated tape (9-31% vs consolidated in our measurement). Prices
match. Interpret volume indicators only within one source; never compare
volume numbers across the two sources.

#### `get_intraday_chart`
Intraday OHLCV series.
- `symbol`, `market` (`KR|US`), `interval` (default `5m`), `date`,
  `row_limit` (default 120, max 500), `venue` (`NYS|NAS|AMS` required for
  a broker on US), `completed_only` (default true),
  `source` (`auto|kis|naver|yahoo`; `kis` is strict with no fallback)

#### `get_intraday_indicators`
Indicator judgments computed from the same bars as the chart (JSON).
- `symbol`, `market`, `interval` (default `60m`), `bars` (bar count,
  default 260), `include`, `completed_only`, `source`
- Measured in **bars**, not calendar days. Insufficient history is
  reported as not-computable instead of a silent wrong value

---

### Detailed supply and demand (2) - broker connection

Data available only through a broker Open API. Korean stocks only; this
data does not exist for US symbols.

**The brokers do not offer the same things**, and neither is a superset
of the other. They split in opposite directions:

| | Korea Investment | Kiwoom |
|---|---|---|
| Investor categories | 3 (individual, foreign, institution total) | 13 (institution breakdown included) |
| Buy/sell split | Yes | No (net only) |
| Lending, credit, foreign holding | No | Yes |

So every response carries **what it returned and what it could not**,
with a reason. A missing item is never filled in with zero or a blank.

**What `foreign` means**: what KRX, Korea Investment and Naver call
"foreign" is registered foreign investors plus resident foreigners.
Kiwoom reports those two separately as `foreign_registered` and
`domestic_foreign`, so StockLens reports `foreign` as their sum, making
the name mean **the same thing on both brokers** (verified against live
data). Use `foreign_registered` if you specifically want Kiwoom's
narrower figure.

#### `get_detailed_investor_flow`
Daily net flow by investor category (JSON). A different tool from
`get_flow` (Naver, 3 categories); `get_flow` keeps working with no broker
connected.
- `code` (single) or `codes` (up to 30), `days` (default 20, max 120),
  `measure` (`net_quantity` / `net_amount`), `source`
  (`auto|kis|kiwoom`)
- **Quantity and amount are different numbers.** Measured up to 3.7x
  apart for the same item. Never quote a figure without the `unit`
- An item listed in `unsettled` is **not yet settled**, which is not the
  same as 0 (no trading)
- `institution_total` already contains its sub-items. Adding them
  together double-counts
- Example: `"Samsung Electronics investor flow, last 20 days"`

#### `get_supply_pressure`
Program trading, short selling, credit, securities lending, foreign
holding (JSON).
- `code`/`codes`, `kind` or `kinds`
  (`program_trading|short_selling|credit|securities_lending|`
  `foreign_holding|cfd`), `days` (default 30), `source`
- The response is **split into one block per kind**, each with its own
  `status`, `provider`, `granularity`, `data_as_of` and warnings.
  Different kinds are never merged into a single score
- Check `granularity`. Program trading is an **intraday series** from
  Korea Investment and **daily** from Kiwoom, so the two cannot be
  compared on the same basis
- **A lending balance is not short-selling execution.** Lending is the
  balance of borrowed shares; short selling is an actual sell fill
- Example: `"Samsung short selling and program trading, past month"`

**Items still in verification**: only items whose data contract has been
verified return real values. The rest report `verifying`, which is a
different state from "unsupported". LeetKit Manager's broker screen and
`stocklens-doctor` show which item is in which state.

---

### Screening (7)

#### `list_themes`
Naver theme list sorted by change %.
- `page` (int, default 1, max 7)

#### `get_theme_stocks`
Stocks within a theme.
- `theme_name` (str, partial match), `count` (int, default 30, max 500), `include_reason` (bool), `page` (int, default 1)
- Sorted by change %, so the biggest losers are on later pages. The header shows the theme's total and which rows this page holds, and the next `page` if more remain.

#### `list_sectors`
Sector list (~79 sectors).

#### `get_sector_stocks`
Stocks within a sector.
- `sector_name` (str, partial match), `count` (int, default 30, max 500), `page` (int, default 1)
- Sorted by change %, so the biggest losers are on later pages. The header shows the sector's total and which rows this page holds (e.g. "175 total, rows 1-30").

#### `get_volume_ranking` / `get_change_ranking` / `get_market_cap_ranking`
Top stocks by volume / change / market cap.
- `market` (`KOSPI|KOSDAQ|ALL`; market cap has no ALL), `count` (int, default 50, max 500), `direction` (for `change_ranking`: `up|down`)
- `sort_by` (`get_volume_ranking` only, `volume|trade_value`, default `volume`): `trade_value` is the market-wide trading value ranking. High-priced stocks like Samsung Electronics and SK hynix rarely show up by share volume but usually top the trading value list. Volume and trading value count KRX trades only (Nextrade excluded).
- `page` (`get_market_cap_ranking` only, int, default 1): rank 501 and beyond starts at `count=500, page=2`. The result also shows the market's total and marks REITs, funds and halted stocks.

---

### Bulk Query (2)

#### `get_multi_stocks`
Basic info for many stocks in parallel (current price, volume).
- `codes` (list, max 30)
- Much faster than N individual `get_price` calls.

#### `get_multi_chart_stats`
Chart stats for many stocks (52-week high/low/drawdown/return/avg volume).
- `codes` (list, max 100), `days` (int, default 252). 52 weeks means the latest 252
  trading days everywhere (same window as `position.high_52w/low_52w`); any other `days`
  is labelled as that window, not as 52 weeks.

---

### ETF (2)

#### `get_etf_list`
1,000+ Korean ETFs with category filter and sorting.
- `category` (one of 7), `keyword`, `sort_by` (`marketSum` market cap, default | `quant` volume | `threeMonthEarnRate` 3-month return | `nav` per-share NAV — all largest first), `limit`
- 3-month return puts gainers first and the biggest losers last. ETFs without a 3-month return are left out, and the count is shown below the list.
- 1/6/12-month returns and dividends are not in the list, so they can't be sort keys. Check them per ETF with `get_etf_info`.
- Before the market opens Naver's list has blank change % and volume: rows show "등락률 없음" (no change data), and a volume sort falls back to market cap with a note saying so.

#### `get_etf_info`
Single ETF detail (underlying index, total expense ratio, top holdings, 1/3/6/12M returns).

---

### Analysis & Disclosure (3)

#### `get_consensus`
Sell-side consensus (price target, recommendation distribution, earnings estimates).

#### `get_reports`
Sell-side reports with summaries + PDF links.
- `code`, `limit` (int)

#### `get_disclosure`
DART disclosure list (title, date, source).
- `code`, `limit`

---

### Excel Export (3)

#### `export_to_excel`
Save a single stock's data to Excel (for uploading to Gemini/GPT).
- `data_type` (`chart|flow|financial`), `code`, `days`, `filename`

#### `scan_to_excel`
Snapshot many stocks to Excel. Scan once (10~20s) → repeat queries via `query_excel` (sub-ms).
- `codes` (list, max 500), `days`, `include_financial` (bool), `filename`

#### `query_excel`
Filter / sort a saved snapshot.
- `file_path`, `filters` (dict), `sort_by`, `descending`, `limit`

---

### Diagnostics (1)

#### `get_metrics_summary`
Tool usage + token statistics.
- `days` (int, default 1, max 30)
- Log location: `~/Downloads/kstock/logs/metrics_YYYYMMDD.jsonl`

---

## 🇺🇸 US Stocks (20)

Data source: **Yahoo Finance (yfinance)**. No API key, up to 15-minute delay.
Ticker auto-detected: 1~5 alphabetic characters (with optional `.`/`-`) = US. BRK.B is normalized to `BRK-B` internally.

### Discovery & Market (4)

#### `get_us_search`
Company name → ticker lookup.
- `query` (str)
- Examples: `"Apple ticker"`, `"search NVIDIA"`
⚠️ Call this first if you only know the name.

#### `get_us_market`
Major index snapshot (S&P 500, Dow, Nasdaq, Russell 2000, VIX) plus index futures (ES, NQ, YM, RTY). No parameters.

#### `get_us_screener`
10 Yahoo predefined screeners.
- `preset`: `day_gainers`, `day_losers`, `most_actives`, `most_shorted_stocks`, `aggressive_small_caps`, `growth_technology_stocks`, `undervalued_growth_stocks`, `undervalued_large_caps`, `small_cap_gainers`, `conservative_foreign_funds`
- `count` (int)

#### `get_us_sector`
Sector overview + top companies.
- `sector_key`: `technology`, `healthcare`, `financial-services`, `consumer-cyclical`, `consumer-defensive`, `communication-services`, `industrials`, `energy`, `basic-materials`, `utilities`, `real-estate`
- `top_n` (int)

---

### Basic Data (6)

#### `get_us_price`
Price + daily change + 52-week range + beta + market cap + market state.
- `ticker` (str): e.g. `"AAPL"`, `"TSLA"`, `"BRK.B"`

#### `get_us_info`
Company profile (sector, industry, market cap, business summary).

#### `get_us_chart`
OHLCV time series. **Capped at 500 rows (auto-truncated, token protection)**.
- `ticker`, `period` (`1d/5d/1mo/3mo/6mo/1y/2y/5y/10y/ytd/max`, default `3mo`), `interval` (`1m/5m/15m/30m/1h/1d/1wk/1mo`, default `1d`), `prepost` (bool, pre/post-market)

#### `get_us_financials`
Valuation (P/E, Forward P/E, PEG, P/B) + Profitability (ROE, margins) + Dividend ratios.

#### `get_us_financial_statement`
Three core financial statements.
- `ticker`, `statement_type` (`income|balance|cash_flow`), `period` (`annual|quarterly`)
- Key rows only (Total Revenue, Net Income, Total Assets, Free Cash Flow, etc.)

#### `get_us_multi_price`
Batch price snapshot, parallel (~1~2s for 30 tickers).
- `tickers` (list, max 30)

---

### US-specific Data (10)

#### `get_us_earnings`
Next earnings date + recent EPS surprise history (last 8 quarters).

#### `get_us_analyst`
Price targets (mean/median/high/low) + buy/hold/sell distribution + upgrade/downgrade history + EPS/revenue estimates.

#### `get_us_dividends`
Dividend history + ex-date + yield + payout ratio + 5-year avg.
- `ticker`, `limit` (int, default 12)

#### `get_us_options`
Options chain (calls/puts, IV, OI).
- `ticker`, `expiration` (date, defaults to nearest), `strikes_around_spot` (int, default 10)
- ⚠️ No Greeks (Δ/Γ/Θ) — yfinance doesn't provide them.

#### `get_us_insider`
Form 4 insider transactions + 6-month net purchases summary + current insider roster.

#### `get_us_holders`
Institutional holders (13F) + mutual funds + breakdown (insiders % / institutions %).

#### `get_us_short`
Short interest metrics (% of float, days to cover).
- ⚠️ FINRA bi-monthly filings, so 2~4 weeks stale. Response includes `date_short_interest` marker.

#### `get_us_filings`
SEC filings list (10-K, 10-Q, 8-K) + EDGAR URLs.
- `ticker`, `limit` (int, default 15)

#### `get_us_news`
Latest news headlines.
- `ticker`, `limit` (int, default 10)

#### `get_us_etf_info`
ETF-specific detail (top holdings, sector weightings, asset allocation, expense ratio, YTD return).
- `ticker`: SPY, QQQ, SCHD, VTI, etc.

---

## 📁 File Storage

Excel snapshots + metric logs:
- Windows: `%USERPROFILE%\Downloads\kstock\`
- macOS/Linux: `~/Downloads/kstock/`

Stored locally only. Nothing leaves your machine.

---

## ➕ Newer tools

### Status and watchlist

#### `stocklens_status`
One-shot status: version, license, KR/US market state, recent successes and failures, cache writability. Reads only existing logs and caches, so it is fast and makes no new network calls. Works even without an active license so problems can be diagnosed; points users to LeetKit Manager's [Diagnose] or [Support], never to terminal commands.

#### `watchlist`
"My stocks" list: view, add, remove, clear. Shared by all three LeetKit Lenses. Pass the `codes` from `list` straight into `get_multi_stocks` / `get_flow_batch` / `get_indicators_bulk`.
- `action`: "list" (default) / "add" / "remove" / "tidy" / "history" / "rename_list" / "delete_list" / "clear"
- `query`: stock name or 6-digit code for add/remove; several stocks separated by commas
- `list_name`: list name (the same as a LeetKit Chart watchlist tab). Adding several stocks without one asks which list first. Limits: 50 per list, 300 in total
- `action="history"` (with `list_name`, optional `date`): stocks added to or removed from that list on a day, with their change since
- `list` shows the date added, the regular-session close of that day, the current price, the change since then and the highest regular-session high

### Korean stocks

#### `screen_chart`
Chart condition screening. Moving-average convergence, bullish/bearish alignment, volatility contraction, price vs. MA, golden/dead cross, volume multiple, MA trend, N-day highs/lows, period change, position within a range, MACD and RSI, scanned across the top stocks by market cap in one call.
- `market`, `universe_top`, `preset`, condition arguments (`ma_set`, `cross`, `volume_ratio_min`, `new_high_days`, `change_days`, ...), `count`, `page`
- `refine="60m"` narrows with daily bars first, then re-checks the leaders on intraday bars (broker connection required; takes minutes)
- Excludes by default: administrative-issue stocks, preferred shares, halted, SPACs, REITs, caution/warning/danger designations, and market cap under KRW 100 billion, and reports what was excluded
- Condition definitions match Kiwoom's condition search
- Also covers common broker-screen conditions: a signal bar within N bars (`event_within`, with its change %, volume vs. the previous day, and where price is now vs. that bar), several MAs at once (`above_mas="5,200"`), candles (`candle`: long bull, lower shadow, hammer, doji, gap up, ...), consecutive up/down candles, an open gapping over an MA (`gap_over_ma`), slow stochastic (`stoch`), DMI/ADX (`dmi`, `adx_min`), Ichimoku (`ichimoku`: above cloud, conversion-line cross, ...), a market-cap ceiling (`market_cap_max`), trading value (`turnover_min`, KRW 100M, estimated as close × volume), disparity (`disparity_min`/`max`), Bollinger position and width (`bollinger`, `bb_width_max`), highs on the high price (`new_high_basis="고가"`), conditions N bars ago (`prev_bars` + `prev_conditions`), and limit-up history (`event_min_ago`, `event_none_before` for a first limit-up)
- Weekly, investor-flow and financial filters in the same call: `weekly_conditions` (e.g. weekly bullish alignment), foreign/institutional consecutive net-buy days and N-day net buying in KRW 100M, and financials (`per_max`/`pbr_max` on the current price, `roe_min`, `debt_ratio_max`, `op_margin_min`, `sales_growth_min`). Financial filters work for today's screen only; flow filters in backtests cover roughly the last 250 trading days
- Closes used in calculations are regular-session (15:30) closes; Naver daily closes after 2026-09-14 are 20:00 after-market prices and are replaced
- With `after_days`, it runs the same conditions on every trading day of the past ~4 years and reports, for days the condition newly matched, the share of up / flat / down moves and the median return N trading days later, next to an "any day" baseline
- `split_by` compares groups: `이평위치` (close above/below an MA), `이평지지` (held above an MA for a few days after the signal), `배열` (MA alignment), `거래량` (volume multiple). Thresholds: `up_pct` / `down_pct` (default ±5%)

#### `find_similar_chart`
Similar chart search. Finds past windows whose daily close path resembles a stock's recent (or chosen) window, in that stock's own history and across the top stocks by market cap over ~4 years, then reports what happened next (up / flat / down shares and medians). No broker connection needed.
- `code`, `end_date`, `window` (bars, default 20), `scope` (`시장` market / `종목` same stock), `after_days` (default 20), `min_corr` (default 0.8)
- Similarity is the correlation of the close paths; only windows whose range is 0.5–2x the template's are kept
- From a chart screenshot, Claude reads the name and date and passes them here. Daily bars only
- `anchor_date`, `bars_before`, `bars_after`: find spots like the N bars around a chosen day (e.g. a buy date)
- Searches the top stocks by market cap first; `small_caps=True` then widens to small caps, skipping what was already searched and adding to the results
- `conditions`: anchor-bar conditions. Keeps only matches whose anchor bar also meets `screen_chart` conditions (e.g. `"above_ma=240"`, `"above_ma=20, volume_ratio_min=2"`). Same rules as `screen_chart`; a 'condition-only days' row is added for comparison
- Results also go to the [찾은 자리] (found spots) tab in LeetKit Chart
- Past records only; not a forecast

#### `get_move_context`
Why did it move today. Price, volume multiple, articles, exchange filings and broker reports in time order. It does not judge the cause; it lays out facts by time. Zero filings does not mean no news. A failing source is marked "lookup failed" while the rest still returns.
- `code`: 6-digit code

#### `get_news`
Recent articles for a Korean stock (Naver stock-tagged news plus a name search).
- `code`, `limit` (default 10, max 30), `today_only`
- Times from the name search are approximate and marked as such

#### `get_event_reaction`
Aligns price, volume and investor-flow reaction around a date. Pass a DartLens filing date to see "filing → price/flow". Not a cause or a trading call; windows that cannot be analyzed return a reason instead of numbers.
- `code`, `event_date`, `before` (default 5, max 60), `after` (default 20, max 60)

#### `get_event_reactions`
How the stock has reacted to its recent filings, computed in one pass.
- `code`, `max_events` (default 8, max 15), `before`, `after`, `include_types` / `exclude_types` (earnings/contract/financing/governance/administrative/IR/other)
- Past reactions are history, not a forecast

#### `get_flow_batch`
Investor flows for many stocks at once, in parallel.
- `codes` (up to 30), `days` (default 5; daily mode max 20, summary mode max 60), `summary` (5/20/60-day totals and net-buy day counts)

#### `screen_by_flow`
From the top N by trading value or volume, keeps only stocks foreigners and/or institutions net-bought for the last N days in a row.
- `top_n` (default 100, max 500), `market`, `foreign_days`, `inst_days`, `exclude_etf`, `sort_by`

#### `get_sector_valuation`
Sector/theme PER, PBR and ROE aggregates (median-based) and where each stock sits at a premium or discount.
- `sector_name` or `code` (a stock code finds its sector), `top_n`, `kind`
- Loss-making companies' PER is excluded from the aggregate, with the count noted

#### `get_report_content`
Reads the PDF body of one broker report. One at a time; `mode` = `summary` (first 4,000 chars, default) / `full` (up to 50,000) / `link`.
- `nid`, `mode`, `max_chars`

#### `get_financial_soundness`
Capital soundness for financial companies (banks, insurers, brokers): regulatory capital and asset quality instead of a manufacturing-style cash runway. Figures only in official filings (CET1, LCR) are not invented; it says which report to check.
- `symbol`: Korean code or US ticker

#### `get_ipo_schedule`
IPO calendar by stage (review, book-building, subscription, listing). Final offer price and demand figures appear only after that stage; missing values are left blank.

#### `get_investor_deposit`
Market-wide waiting money: customer deposits, margin balances, funds.
- `days` (default 20, max 100)

#### `save_analysis_to_excel`
Saves a table the AI assembled from several tools to Excel. Numbers must come from tool output; the tools used (`sources`) and reasoning and limits (`notes`) are saved alongside. No buy/sell calls or price targets.
- `title`, `rows`, `notes`, `sources`, `filename`, ...

### US stocks

#### `get_us_event_reaction`
Aligns the price reaction to US earnings by session: pre-market reports react on the same day, after-hours reports on the next trading day.
- `ticker`, `event_date`, `session` (auto/pre/post), `after` (default 5, max 20)

#### `get_us_filing_detail`
SEC filing body: keyword excerpts (`find`) and structured dilution/contract clauses (`analyze`). Categories not found are "unconfirmed", not "absent".
- `ticker`, `accession_no`, `find`, `analyze`, `document`

#### `get_us_liquidity`
Usable liquidity ledger from SEC XBRL: short-term investments, restricted cash, undrawn revolvers, debt maturities, by as-of date. Unreported items stay "not reported", never zero.
- `ticker`

#### `get_us_multi_diagnosis`
Chart stats and technical state (MA20/60, crosses, RSI14) for many US tickers on completed bars. No scores or grades; raw values are kept.
- `tickers` (up to 20), `include` ("estimates", "earnings", "short")

#### `export_us_to_excel`
Saves long US price history to Excel with no row cap (get_us_chart stops at 500 rows).
- `ticker`, `period` (default 10y), `interval`, `filename`

## 🕐 Result metadata (`RESULT_META_JSON` / `_meta`) - contract v3

Most tools append a `RESULT_META_JSON_START…END` block (JSON tools put it under the
`_meta` key). `meta_v` is the contract version, currently **3**.

**Every field added in v3 is optional.** Tools that have no such concept simply omit
the key, and a v2-only consumer can ignore them. The meaning of the existing keys
(`as_of`, `data_as_of`, `data_basis`, `data_completeness`, `warnings`, `entity`) is
unchanged.

### `data_completeness` is measured against the **requested** range

It does not say "everything returned is intact". It says "did we cover what you
asked for". Ask for 60 days, get 20, and it is `partial` even if those 20 are clean.

| Value | Meaning |
|---|---|
| `complete` | The requested range was fully covered |
| `partial` | Only part of it. Do not fill the gap with estimates |
| `none` | Nothing applies. Not a fetch failure, there simply is no data |

`coverage.coverage_complete=false` together with `data_completeness=complete` is
rejected at validation time, so it cannot appear.

### `coverage` - requested range vs. what actually came back

```json
"coverage": {
  "requested": {"unit": "day", "value": 60},
  "effective": {"unit": "day", "value": 20},
  "returned_count": 20,
  "total_count": null,
  "truncated": true,
  "coverage_complete": false,
  "reason": "server_cap"
}
```

`reason` is an enum: `server_cap` / `pagination` / `source_limit` /
`incomplete_tail` / `mixed_periods` / `unknown`.

**Example: `get_flow_batch(codes=[...], days=60)`**
This tool caps at 20 days. Asking for 60 returns 20, says so in the first line of the
body, and reports `requested=60 / effective=20 / partial`.
`per_entity_returned_count` gives the real row count per stock and `short_entities`
lists the ones that came back shorter than the requested window. **If any stock is
short the whole batch is `partial`** (`reason=source_limit`): 3 days out of a requested
20 for one name is not "we got everything".

**Example: `get_disclosure(code=...)`**
Naver never reports a total, so this is always `coverage_complete=false`,
`total_count=null`, `reason=source_limit`. You cannot conclude "there are no recent
filings" from it. Use DartLens `list_disclosures` for exhaustive coverage.

### `bar_state` - is the last bar finished?

```json
"bar_state": {
  "timeframe": "week",
  "last_bar_date": "2026-08-26",
  "last_bar_complete": false,
  "last_completed_bar_date": "2026-08-21",
  "calculation_includes_incomplete": true
}
```

`data_basis=in_progress_bar` only appears **during** a session. On a Wednesday evening
the market is closed but that week's bar still has two trading days to go, and any MA
or RSI computed on it will change by Friday. When `last_bar_complete=false` you also
get `coverage.reason=incomplete_tail` and `partial`. **A `null` (could not determine)
is also `partial`** with `reason=unknown`: an unknown is never reported as settled. Exchange holidays are honoured, so
a Chuseok week that closes on Wednesday ends its weekly bar there. If the exchange
calendar cannot be resolved the value is `null` rather than a guess.

Applies to `get_chart`, `get_indicators`, `get_indicators_bulk`, `get_multi_chart_stats`.

### `price_adjustment` - what is this price adjusted for?

```json
"price_adjustment": {
  "status": "unknown",
  "corporate_actions_checked": false,
  "cross_event_comparison_safe": false
}
```

Naver does not state its adjustment basis, so the value is `unknown` today: do not
stitch periods across splits or rights issues. `status` is one of `raw`,
`split_adjusted`, `total_return_adjusted`, `unknown`.
When five or more consecutive bars carry prices off the KRX tick grid (prices of
2,000 KRW and above are always multiples of 5), the source has back-adjusted them and
the status is `split_adjusted` with `basis: "inferred_from_prices"`,
`corporate_actions_checked: false`, and an `evidence` block (`adjusted_through`, example
prices). Multi-stock tools put the per-stock verdicts under `per_entity`.

### `period_coverage` - are all stocks on the same reporting period?

`get_financial_batch` only. When `consistency` is `mixed`, the stocks closed different
quarters and their PER or ROE cannot be lined up directly. **Both `mixed` and `unknown`
(no basis could be read at all) return `partial`**, with `coverage.reason` set to
`mixed_periods` or `unknown` respectively.

```json
"period_coverage": {
  "consistency": "mixed",
  "periods": {"005930": "2026.06", "096770": "2026.03"},
  "oldest": "2026.03",
  "newest": "2026.06"
}
```

### `indicator_coverage` - indicators that had too little history

`get_indicators` and `get_indicators_bulk`. Ask for `ma120` on 104 weekly bars and the
value is simply absent, which reads as "no such signal" when it means "not enough
history yet".

```json
"indicator_coverage": {
  "available_bars": 104,
  "required_bars": {"ma5": 5, "ma20": 20, "ma60": 60, "ma120": 120, "ma240": 240},
  "insufficient": ["ma120", "ma240"]
}
```

Batch calls use the **shortest** stock as the baseline so nothing is over-claimed.

`bar_state` is likewise computed **per stock and then merged.** If any single name still
holds an unfinished bar, the batch calculation includes one, and
`last_completed_bar_date` is the most recent settled bar the stocks actually have.

---

## ⚠️ Known Limitations

- **Naver HTML structure changes** may break some fields — re-verified each release
- **Yahoo Finance 15-minute delay** — no real-time quotes, dark pool, or Level 2
- **No options Greeks** — yfinance doesn't provide them
- **BRK.B SEC filings** — yfinance data gap, query `BRK-A` instead
- **Short interest is 2~4 weeks stale** — FINRA filing schedule

Full quality verification: [QUALITY.md](../../QUALITY.md)
