# NAXAS Forex AI — Minimal App

| | |
|---|---|
| **Status** | Proposed — current design. Replaces [02](02-personal-mvp-architecture.md); [01](01-technical-assessment.md) is background research. |
| **Date** | 2026-12-07 |
| **Scope** | Fetch live prices, analyse, show BUY / SELL / WAIT signals. Nothing else. **Never trades.** |

## What it does

1. Fetches live prices and candles for **XAUUSD, EURUSD, GBPUSD, USDJPY, USDCHF, AUDUSD, NZDUSD, USDCAD**.
2. When an M15, H1 or H4 candle closes, analyses that instrument.
3. Produces a signal: **BUY / SELL / WAIT**, entry, stop loss, take profit (TP1–TP3), risk/reward and a short reason.
4. Shows everything on **one web page**, refreshed every few seconds.

## How it is built

- **One container, one Python app** (FastAPI). It serves the page itself — plain HTML with a little JavaScript and TradingView Lightweight Charts. No Node.js, no separate frontend build.
- **No database.** Current signals are kept in memory and saved to one small JSON file on a volume, so they survive a restart.
- **Settings are environment variables** in Coolify (price-feed token, AI key, AI model). Changing the AI model = changing one variable and restarting.
- **Password** for the page: Coolify's built-in basic auth in front of the app.

```
app/
  main.py        FastAPI: page, /api/state, background loop
  feed.py        OANDA price feed (read-only GET calls)
  analysis.py    indicators + ICT/SMC
  signals.py     setups, levels, risk checks
  ai.py          one AI call per candidate (OpenAI-compatible API)
  store.py       signals in memory + JSON file
  static/        index.html, app.js
tests/
Dockerfile
```

## Price feed: OANDA practice API (free)

- Needs a free **OANDA fxTrade Practice (demo) account** and a personal API token from it.
- The app only calls two read-only endpoints: current prices (`/v3/accounts/{id}/pricing`) and candles (`/v3/instruments/{instrument}/candles`).
- Polling: prices every ~5 s; candles once a minute. Well inside OANDA's limits.
- On startup the app checks that all 8 instruments exist on the account. Gold (`XAU_USD`) availability depends on OANDA's region, so this is checked first. If gold is missing, the fallback is the free **cTrader Open API** with a cTrader broker's demo account.
- Prices are OANDA's, not Exness's. They track closely, but entry/SL/TP can differ by a few pips, and spreads differ. Check the price in your Exness terminal before you trade.
- The feed is one small file (`feed.py`) behind a simple interface, so another source can replace it later without touching the rest.

## Analysis and signals (code, not AI)

- **Technical:** EMA trend per timeframe, RSI, MACD, ATR, Bollinger Bands, support/resistance from recent swings.
- **ICT / SMC:** swing structure, BOS / CHoCH, order blocks, fair value gaps, liquidity sweeps, premium / discount.
- **Setups:** e.g. trend pullback into an order block or FVG with H4/H1 agreement; liquidity sweep followed by a structure shift.
- **Levels:** code computes entry zone, SL (beyond structure + ATR buffer), TP1–TP3 (next liquidity / structure / R multiples).
- **Risk checks:** minimum R:R, sensible SL size, spread not unusually wide, data fresh. Fails → WAIT with the reason.
- Signals expire after a set number of candles. No candidate → WAIT.

## AI

- One call per candidate setup (a few per day, not per tick). The AI gets the computed numbers and writes the reasoning, and can downgrade to WAIT. It cannot change direction or levels.
- One **OpenAI-compatible** connection covers OpenAI, Gemini, DeepSeek, Qwen, OpenRouter (which also gives Claude) and Ollama. Set `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL`.
- If the AI call fails, the signal is still shown, marked "AI review unavailable".
- AI off (`AI_ENABLED=false`) → the app still works on code-only signals.

## Safety

- The app only reads prices. It contains no order, trade or position code; a test fails the build if any appears.
- It uses a **demo** account's token, so even in the worst case no real money is reachable.
- Signals are not proven to be profitable. They are decision support, not financial advice.

## Resources and cost

- About 200–400 MB RAM on the existing Hostinger VPS (it has ~4 GB free).
- Price feed: free. AI: roughly US$0–10/month at a few reviews per day on a mid-priced model.

## Build steps

| Step | Result |
|---|---|
| 1 | App skeleton, Dockerfile, OANDA feed, page with live prices for all 8 instruments |
| 2 | Analysis + signals with entry / SL / TP on the page |
| 3 | AI review |
| 4 | Deploy on Coolify with a password |

Each step is tested before the next one starts.

## Needed from you

1. OK to build this.
2. Open a free OANDA practice account and create an API token (you'll enter it in Coolify yourself — never paste it in chat).
3. Which AI provider to start with (any OpenAI-compatible one; OpenRouter is the easiest way to switch between many models with one key).
