# Changelog

## Unreleased

### v0.5.0 - What would my money be worth?

- New dashboard section: enter an amount and a start date, and I replay my
  automatic buy and sell reactions from that day with real daily candles,
  fees, slippage and the tax model. I show the value today, every reaction
  (buy, sell, still held) with its result, and the comparison with buying on
  day 1 and holding. Channels are warmed up on the history before the start
  date, so I react from the first day.
- `POST /api/whatif` (`start`, `amount`); history is cached for 10 minutes.

### v0.4.0 - German crypto tax model

- I model § 23 EStG for the paper account and the backtest: sales within one
  year are taxable, after one year tax-free; yearly Freigrenze
  (`TAX_FREE_LIMIT`, EUR 1,000, whole amount taxed at or above it), loss
  carryforward, flat `TAX_RATE` (default 30%). The tax of a finished year is
  deducted at the year change.
- Dashboard: estimated tax of the current year, equity after tax, holding
  period and taxable/tax-free per trade, "tax-free from" per position.
- Backtest: results before and after tax, taxes paid.

### v0.3.0 - one realistic strategy instead of three intraday variants

- I replaced the three 15-minute EMA portfolios (long-only, long/short, 2x)
  with **one** Donchian trend-following strategy on daily candles (buy above
  the 55-day high, sell below the 20-day low), long only, spot, no leverage.
- Reason: on one year of real Fusion 15-minute data with the real 0.25% fee,
  every intraday variant tested (EMA crossover, Opening Range Breakout 09:00
  and 15:30) lost money in both half-years; on four years of daily data the
  Donchian rule returned ~+39%/year with 30% max drawdown vs. +38%/year and
  70% drawdown for buy-and-hold (details in the README).
- Realism: default fee 0.25% per order (Fusion entry tier, was 0.10%), live
  fills walk the real read-only Fusion order book, one spot account that can
  never spend more than its cash, exchange minimum order sizes respected.
- Universe: BTC, ETH, SOL, XRP (ADA dropped: ~18 bp spread, low volume).
- Backtest: up to 1,440 daily candles (~4 years) instead of 1,000 15-minute
  candles (~10 days); reports CAGR, fees paid and time invested.
- Removed: short selling, leverage, daily loss limit, 10% emergency lock,
  session close, cooldown, ADX/RSI/EMA filters and their variables.
- Data: new `tf_*` SQLite tables; the old `dt_*` tables are left untouched.

- I added an ADX trend-strength filter (`ADX_WINDOW`, `ADX_THRESHOLD`, 1h
  timeframe) that gates the EMA crossover signal on genuine trend strength
  instead of just EMA order. Backtested against ~10 days of real Fusion
  15-minute data across ADX thresholds 0/15/20/25/30: return and max drawdown
  improved monotonically with the threshold for every strategy variant (e.g.
  long-only 1x: -2.83% return / 3.93% max drawdown / 15 trades unfiltered vs.
  -1.97% / 3.09% / 12 trades at ADX 20). Defaulted to 20, the standard
  "trending" convention - backtesting only ~10 days is not enough to prove an
  edge on its own, but the pattern was consistent and directionally the same
  across all three strategy variants.
- I added a high-resolution transparent PNG app icon, linked its direct raw URL
  from the Unraid template, and serve the same asset from the container for
  private-installation caching on Unraid.
- I added an English/German dashboard language selector with localized numbers,
  times, scanner results, portfolio details, controls, and known event messages.
- I persist the selected language per browser and expose `APP_LANGUAGE=en|de`
  as the default for new browsers.
- I changed the Unraid template so the bot configuration is managed directly
  from the Unraid form instead of requiring a separate `.env` file.
- I expose the main defaults directly in the template: German UI, demo/Fusion
  data source, masked Fusion read API key, €1000 starting paper capital, 0.5%
  per-trade risk, 1% aggregate risk, 2% maximum daily loss, two open positions,
  three trades per day, the five EUR pairs, 15-minute candles, and a 1-hour
  trend filter.
- I expose the remaining strategy, scheduling, timezone, persistence, fee,
  slippage, backtest, and paper-only safety settings in the advanced Unraid
  configuration while preserving the hardened non-root/read-only runtime.
- I documented that existing Unraid containers keep a locally saved template,
  so adding fields to the repository XML may require recreating or refreshing
  the container template before the new form fields appear.
- I display sub-euro market prices with four to six decimal places while I keep
  portfolio currency values at two decimal places.
- I explain that scanner prices are closed 15-minute Fusion candle values, so
  they can differ slightly from Bitpanda's continuously changing app quote.
- I document a clean paper-data reset when I switch from demo data to Fusion,
  preventing saved demo snapshots from being mistaken for live market prices.
- I prepared the complete repository for a public English-language release.
- I added a hardened native Unraid template and a matching icon.
- I documented image updates, persistent storage, backup, and digest rollback.
- I added the MIT License, disclaimer, security, support, contribution, and
  conduct policies.
- I added issue forms, a pull-request template, CODEOWNERS, and Dependabot.
- I expanded CI with pull-request tests, Python compilation, XML validation,
  release-asset checks, and a complete container build.
- I added OCI metadata and semantic container tags for versioned releases.
- I translated the dashboard, API messages, and event log to English.

## 0.2.0 – Multi-coin day trading

- I added BTC-EUR, ETH-EUR, SOL-EUR, XRP-EUR, and ADA-EUR as the verified
  default universe.
- I added 15-minute entries with a 1-hour trend filter.
- I applied shared risk, position, and daily limits across every coin.
- I implemented Bitpanda Fusion OHLCV access through read-only GET requests.
- I added the scanner, positions, and multi-coin backtest dashboard.
- I documented the Git and Unraid update flow.
- I excluded gold and silver because their intraday costs do not fit this model.

## 0.1.0 – First paper version

- I created a daily single-asset trend simulation.
- I added three comparison strategies with long/short and leverage variants.
- I added the local SQLite journal and Unraid Docker package.
