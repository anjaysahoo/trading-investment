# TraderMercury Trading Resources

## Knowledge

- Video 1 — [The Foundation of Trading (YouTube)](https://www.youtube.com/watch?v=pUflMCUpVuo&list=PLHtuYb7r27pQ)
  Transcript: `tradermercury/transcript`.
  Use for: market structure, Rule of Fours, 4-second rule, multi-timeframe context, momentum. Primary source for Lesson 1.
- [TraderMercury 2026 playlist (YouTube)](https://www.youtube.com/playlist?list=PLHtuYb7r27pQ)
  Source channel/playlist for all transcripts. Use for: live chart walkthroughs.

## Wisdom (Communities)

- TraderMercury Discord (free, public — linked in his video descriptions).
  Use for: testing your live analysis against other traders, plateau troubleshooting.

## Operational (live prices)

Not teaching sources — agent plumbing. Full procedure: `.cursor/rules/live-token-prices.mdc`.

- [Yahoo Finance v8 chart](https://query1.finance.yahoo.com/v8/finance/chart/BTC-USD?interval=1m&range=1d)
  Local curl works on corp net. Live: `meta.regularMarketPrice`. History: `period1`/`period2` unix UTC + `interval=1d`, use that day's close. Yahoo `v7/quote` is 401 — skip. Series starts at `meta.firstTradeDate` (ETH Yahoo = 2017-11-09, SOL = 2020-04-10).
- [Coinbase spot](https://api.coinbase.com/v2/prices/HYPE-USD/spot)
  Local curl RST on corp net; Cursor `WebFetch` works. Use for: live only when Yahoo 404s (HYPE). Field: `data.amount`. No working history endpoint from here.

## Older transcripts (added 2026-09-30)
`tradermercury/old/` — 3 playlists, 100 files, 66 unique (~275k words). Distilled into
`CURRICULUM.md` (12-lesson roadmap). Covers the gaps below.

- **Sizing:** `Position = Risk$ ÷ Stop%` (from *Why Was Leverage Created*). Fixed risk per trade.
- **Stop-loss:** *Mastering Stop Loss Placements* — entry = invalidation, stop below structure/demand/MA.
- **Take profit:** *The Art of Taking Profit Pt.1*, *Stop Giving Back Profit* — scale out by level significance.
- **S/R + MAs:** *Explaining My System* / *The BEST Strategy* — market structure + 200 MA/EMA cloud + gray boxes.
- **Trend proxy (L3):** *Why Price Action is a Snowball* (0–3 min snowball; ~7 min "ask BTC what it respects"),
  *Scaling Assumptions* (~6–9 min "4H portrays daily, daily portrays weekly").
- **Altcoin selection:** watchlist playlist — reverse-engineered checklist in `CURRICULUM.md` L2/L12.
- **Same-trade / basket (L4 overlay):** [The BEST Trading Patterns for Beginners](https://www.youtube.com/watch?v=7rKp9wOFeqg&t=515s) 8:35–11:08 — 3 alt continuations = same trade 3×; exception = outperformers/outliers; mix continuation vs reversal to change baskets. Transcript: `tradermercury/old/mercury-education-playlist/The BEST Trading Patterns for Beginners.txt`.
- **Higher beta ≠ relative strength:** Market Therapy 30 Sep 2026, 24:35–29:05 (Popcat bounce vs HYPE independent trend). Transcript: `tradermercury/2026/transcript/stream/Mercury's Market Therapy - Sep. 30th, 2026.txt`.
