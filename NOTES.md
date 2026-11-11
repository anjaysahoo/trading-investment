# Working Notes

## User context
- Working professional, minimal time. Reviews trades ~bi-weekly → lessons & routines must
  fit a low-frequency cadence. Bias toward swing/position, not intraday.
- Wants principles compressed **one lesson per video**, then applied to own trading,
  then codified for AI + MCP (Notion + TradingView already configured in `.cursor/mcp.json`).

## Teaching preferences
- **Reporting: extremely concise. Sacrifice grammar for concision.** Applies to chat replies.
- **Visuals > text.** User wants to *see & remember*, not read. Mermaid flowcharts = too weak.
  For chart concepts (trading), draw the real thing: inline **SVG candlestick / price-wave
  sketches** annotated with HH/HL, LH/LL, ranges, timeframe context. A structure lesson should
  *look like a chart*, not a box-and-arrow diagram. Keep prose minimal, let the picture carry it.
- Each lesson: max ~1 short paragraph per idea, rest is visual + labels.

## Cadence idea (tie to mission)
- Bi-weekly ritual: run the 4-second watchlist scan → shortlist strong uptrends →
  write entry/invalidation/exit → set triggers. This is the real-world loop each lesson feeds.
- **Tools split (2026-10-01):** CryptoRank = universe only (Binance USDT + volume, never gainers).
  Binance/TV = spacebar USDT then `COIN/BTC`. Card: `reference/scan-relative-strength.html`.

## Watchlist — 2026-09-30 (L2 scan output)

Context: BTC $83.8k (7d −0.7%, 30d +7.9%) · ETH $2,690 (+0.2/+11.2). BTC flat-to-mild → risk-on for strong alts.
Ranked by relative strength vs BTC (data: Yahoo v8 daily). Free TradingView = view these charts only.

| # | Coin | Price | Structure | vs BTC 7d | vs BTC 30d | Note |
|---|------|-------|-----------|-----------|------------|------|
| 1 | NEAR | $5.29 | uptrend | +23.0 | +183.0 | strongest; +191% 30d, verified real |
| 2 | AVAX | $11.14 | uptrend | +9.2 | +48.8 | liquid major |
| 3 | OP | $0.132 | uptrend | +8.4 | +45.1 | |
| 4 | DOT | $1.22 | uptrend | +12.0 | +41.9 | |
| 5 | HBAR | $0.107 | uptrend | +19.1 | +37.9 | |

Alt/bench: LTC $67 (up, vsBTC +32.6, very liquid) = #6. Cut: SOL/LINK/DOGE (chop), TRX/TON (lag/down).
Dropped — bad Yahoo ticker (wrong-token price): ARB, TON; missing on Yahoo: APT, SUI. Verify these on TradingView free before use.

## Live token prices (standing — do not rediscover)

Whenever a lesson, watchlist, or chat needs a live **or historical** USD price, follow
`.cursor/rules/live-token-prices.mdc`. Verified 2026-09-30 on this machine
(Flipkart corp net). Yahoo v8 live + daily history; Coinbase WebFetch live-only if Yahoo 404 (HYPE).
Do not re-probe CoinGecko/Binance/Kraken/Apify Google Finance.
