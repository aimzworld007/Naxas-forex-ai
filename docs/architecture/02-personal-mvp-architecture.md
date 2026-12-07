# NAXAS Forex AI — Simplified Architecture (Personal Use)

| | |
|---|---|
| **Status** | Proposed — awaiting owner approval. No application code until approved. |
| **Date** | 2026-12-07 |
| **Supersedes** | Sections 1, 4–5 and 8–15 of [01-technical-assessment.md](01-technical-assessment.md). That document's repository audit (§2–3), MT5 findings (§6) and read-only security analysis (§10.1) remain valid and are summarised here. |
| **Scope** | One personal user. Analysis and signals only. **No trade execution, ever.** |

---

## 1. What changed and why

The first assessment was sized for a product. For one person's decision support, most of that machinery costs more to run and maintain than it returns.

| Removed | Replaced by | Why it is safe to remove |
|---|---|---|
| PostgreSQL + TimescaleDB | **SQLite** (WAL mode) | One user, one writer process, ~3 M bar rows a year. SQLite handles this easily. SQLAlchemy + Alembic keep a later move to PostgreSQL to a config change. |
| Redis (streams, pub/sub, queue) | In-process memory + `asyncio` tasks | Everything runs in one process, so there is nothing to fan out between. |
| Separate ingestor / worker / tracker / agent services | **One FastAPI process** with background tasks (modular monolith) | Fewer containers, one log, one deploy. |
| WebSocket server | **Server-Sent Events** (one-way stream to the browser) | The dashboard only receives updates; SSE is plain HTTP and simpler. |
| Next.js server | **Next.js static export served by FastAPI** | No Node.js process in production; the dashboard is a folder of files. |
| Six LLM agents + adjudicator + shadow models | **One AI review call** per candidate setup | Technical, SMC and fundamental numbers already come from code. One well-structured prompt can review all three. |
| Three AI adapters | **Two**: OpenAI-compatible + Anthropic | The OpenAI-compatible adapter also covers Gemini (Google's OpenAI-compatible endpoint), DeepSeek, Qwen, OpenRouter, Ollama, vLLM. |
| Raw tick archive, Dukascopy, walk-forward framework | Deferred | Added only when a real need appears (§10). |
| 14 dashboard pages | **6 pages** | Gold is an instrument page; health and model settings fit on one Settings page. |
| TOTP, envelope encryption, audit tables | Password login over HTTPS; secrets in Coolify environment variables | Single user on their own server. |

What did **not** change, because it is what makes the system trustworthy:

1. **Read-only at the broker:** MT5 logs in with the account's **investor password**, so Exness's server rejects any order whatever our code does.
2. **Code computes every number.** Prices, indicators, structure, entry, stop loss and take profits come from deterministic, tested code.
3. **AI can only veto.** The AI review can turn a candidate into WAIT and explain why. It cannot create a signal, flip its direction or move its levels.
4. **Every signal is tracked to its outcome**, net of spread, so you can see whether it works.

---

## 2. Architecture

**One container** on the existing Hostinger VPS, deployed with Coolify. It holds the app and its database (a SQLite file on a mounted volume):

```mermaid
flowchart LR
  EX[(Exness MT5 server)] <-->|quotes only<br/>investor login| T

  subgraph C["Container: naxas-forex-ai"]
    T[MT5 terminal<br/>under Wine] <--> COL[price reader<br/>allowlisted read calls]
    COL -->|in-process queue| API[FastAPI app<br/>market data · analysis · signals · AI]
    API --- DB[(SQLite file<br/>on a volume)]
    API -->|serves| UI[Static Next.js dashboard]
  end

  API -->|only for candidate setups| LLM[(AI provider)]
  API -->|free calendar feed| NET[(Internet)]
  UI <-->|REST + SSE| API
```

The one unavoidable extra inside the container is the **MT5 terminal**. Exness prices are only available through it, and the official `MetaTrader5` Python library only runs on Windows next to a running terminal. So the container image includes Wine (a Windows compatibility layer) with the terminal and a Windows Python that runs the price reader. The FastAPI app runs as normal Linux Python in the same container. A small process supervisor (`supervisord`) starts both and restarts either if it stops.

The price reader hands ticks and closed bars to the app over `localhost` only; no port other than the dashboard's HTTPS port is exposed by Coolify.

If Wine ever proves unreliable, the same price reader can run on a Windows PC or Windows VPS instead and send data to the app over HTTPS with a token. The app doesn't change; only where the reader runs does.

### 2.1 Backend modules (one Python package)

```
backend/
  app/
    main.py              FastAPI app, startup tasks, static dashboard
    config.py            settings from environment
    db.py                SQLAlchemy + SQLite (WAL), Alembic migrations
    market_data/         ingest from the reader, bar storage, data checks, live price cache
    analysis/
      technical.py       EMA, RSI, MACD, ATR, Bollinger, swings, S/R, Fibonacci, candle patterns
      smc.py             BOS, CHoCH/MSS, order blocks, FVGs, liquidity sweeps, premium/discount
      fundamental.py     calendar events, news blackout windows, currency exposure
      snapshot.py        builds the per-instrument analysis snapshot
    signals/
      setups.py          rules that propose BUY/SELL candidates and compute levels
      risk.py            deterministic checks (R:R, stop vs ATR and spread, news, session, stale data)
      tracker.py         lifecycle: PENDING → TRIGGERED → TP1/TP2/TP3 / SL / EXPIRED / INVALIDATED
      performance.py     win rate, average R, expectancy, MFE/MAE
    ai_gateway/
      providers.py       OpenAI-compatible + Anthropic adapters
      review.py          one review call, schema check, number-grounding check
    api/                 REST routes + SSE stream (all read-only except settings)
  tests/
price_reader/
  reader.py              runs under Wine Python in the same container; MT5 → app (localhost)
dashboard/               Next.js (static export)
```

Rules that keep it a monolith and not a tangle: modules talk through plain function calls and Pydantic models; `analysis` never imports `signals`; nothing except `market_data` writes bars; nothing except `ai_gateway` talks to AI providers.

### 2.2 Runtime flow

1. The price reader polls `symbol_info_tick` for 8 symbols about every 500 ms and sends a batch once per second. The app keeps the latest bid/ask/spread in memory and streams it to the dashboard.
2. Each minute, the price reader fetches the **broker's own closed bars** for M1, M5, M15, H1, H4 and D1 and sends any new ones. Broker bars are the source of truth, so our candles match the Exness chart. Each M1 bar also stores minimum, average and maximum spread for that minute.
3. When an M15, H1 or H4 bar closes, the app rebuilds the snapshot for that instrument and runs the setup rules. Most of the time there is no candidate, and the result is WAIT with no AI call.
4. A candidate goes through the deterministic risk checks. If it passes, the AI review runs once (if enabled). PROCEED → an **active signal**; WAIT → recorded with the reason.
5. The tracker checks every incoming tick against active signals' entry zone, SL and TPs, and records MFE/MAE. If the app was down, it catches up from M1 bars, and resolves a bar that touched both SL and TP as SL (pessimistic) with a flag.

Single process, single uvicorn worker: background tasks run with `asyncio` inside the app. CPU-heavy work (recomputing a snapshot) runs in a thread so the API stays responsive. That is all the concurrency this needs.

---

## 3. MT5 hosting: is a separate Windows VPS necessary?

| Option | Cost | Reliability | Effect on other NAXAS services | Maintenance |
|---|---|---|---|---|
| **A. MT5 under Wine inside the app container** | US$0 | Good once working; Wine and MT5 terminal updates can occasionally break it | Uses ~0.7–1.2 GB RAM and short CPU bursts; capped with Docker limits | Container rebuild if an MT5 update breaks it |
| **B. Small Windows VPS** running MT5 + price reader only | ~US$10–20/month | Best: MT5 runs natively | None | Windows updates; one more server |
| **C. Your own Windows PC** running MT5 + price reader | US$0 | Data only while the PC is on; misses moves overnight and while away | None | None extra |

**Measured headroom on the existing VPS** (Hostinger API, KVM 2, Ubuntu 24.04 + Coolify, trailing 7 days to 2026-12-07, hourly points):

| | Average | 95th percentile | Peak | Capacity |
|---|---|---|---|---|
| CPU (2 vCPU) | 20 % | 27 % | 49 % | 100 % |
| Memory used | 3.5 GB | 3.8 GB | 4.35 GB | 8 GB |
| Disk used | 42 GB | — | — | 100 GB |

Adding this project's ~1.2–1.8 GB puts expected memory at about 5–6 GB at peak, leaving ~2 GB spare, and CPU has ample room. **The VPS can carry it.** One caution: the server's reverse DNS is `mailserver.naxasit.com`, so it appears to also run NAXAS email. That is why the MT5 container gets hard memory and CPU limits: if Wine misbehaves, it is killed and restarted instead of starving the other services.

**Recommendation: start with A, with clear exit criteria.** A separate Windows VPS is **not necessary up front**, but it may become necessary, and the design makes switching cheap (the price reader moves; the app does not change).

Switch to B if any of these happen during the Phase 1 test or later:
- the Wine terminal cannot run 72 hours unattended without manual fixes;
- the container needs more than ~1.5 GB RAM, or its CPU use slows other NAXAS services;
- an MT5 update breaks the container more than about once a month.

Options B and C keep the server down to the app and database only, with the price reader moved off it. Option C is useful for development and as an emergency fallback, not as the main source, because signals need data 24 hours a day, 5 days a week.

Resource limits on the shared VPS (Coolify): the container gets at most 2 GB RAM and 1.5 CPU. Expected use: roughly 1.2–1.8 GB RAM.

---

## 4. Data storage (SQLite)

Settings: WAL mode, `synchronous=NORMAL`, one writer (the app process). Size: M1 bars for 8 symbols are about 3 million rows (~300–400 MB) a year; higher timeframes are tiny. Raw ticks are **not** stored long-term; spread per minute is kept on each M1 bar, which covers spread analysis and outcome tracking.

| Table | Purpose |
|---|---|
| `instruments` | canonical symbol (XAUUSD, EURUSD, …), Exness symbol name (e.g. with account suffix), digits, point, contract size, enabled |
| `bars` | instrument, timeframe, time (UTC), OHLC, tick volume, spread min/avg/max; unique (instrument, timeframe, time) |
| `economic_events` | time, currency, title, impact, forecast, previous, actual |
| `analysis_runs` | instrument, time, trigger, snapshot (JSON), candidate (JSON), risk-check result, final decision, reason |
| `ai_calls` | run id, provider, model, tokens in/out, cost, latency, status, request and response (JSON) |
| `signals` | instrument, direction, timeframe, setup type, entry zone, SL, TP1–3, R:R, confluence score, reasoning (technical / SMC / fundamental / AI), warnings, created, expires, invalidation rules, status |
| `signal_events` | status changes with time and price |
| `signal_outcomes` | entry price/time, exit reason, result in R (gross and after spread), MFE, MAE, bars to outcome |
| `settings` | AI providers, models, prices, primary/fallback model, daily AI budget, feature switches |

Adding an instrument = adding a row to `instruments`.

History: on first start the price reader backfills whatever bar history the Exness terminal provides (often months to a few years of M1, depending on symbol and terminal settings). That is enough for live analysis and for later rule checks. Dukascopy is not used in the MVP.

Data checks on ingest: duplicates, OHLC consistency, zero/negative spreads, gaps outside market closures, stale feed (no ticks for N seconds during market hours). Problems are shown on the Settings page and logged; bad rows are skipped and counted, not silently accepted.

Backup: a nightly job runs SQLite's online backup to a dated file and keeps 14 days; copy it off the VPS (for example with `rclone` to storage you already use). The database is also rebuildable from Exness history, except for signal history, which is what the backup protects.

---

## 5. Analysis and signals

### 5.1 Deterministic analysis (code, tested)

- **Technical:** trend per timeframe (EMA alignment and swing structure), RSI, MACD, ATR, Bollinger Bands, support/resistance from swing clusters, Fibonacci of the last impulse, a short list of candlestick patterns, multi-timeframe alignment (H4 → H1 → M15).
- **ICT / SMC:** swing highs/lows, BOS, CHoCH/MSS, order blocks, fair value gaps, equal highs/lows as liquidity, liquidity sweeps, premium/discount of the current range. Each concept has a written definition in code comments and a test on a hand-labelled chart segment, because these terms are used loosely and differently by different traders.
- **Fundamental:** high-impact events per currency from a free calendar feed, a blackout window around them (e.g. 30 min before to 15 min after), and which instruments each event affects (USD events affect all eight). Headlines are deferred (§10).

Indicator code: implemented with numpy/pandas and checked against reference values in tests. No TA library dependency unless a test shows we need one.

### 5.2 Setups and levels (code)

A small number of explicit setups to start, for example:
1. **Trend pullback:** H4 and H1 trend agree; price retraces into an M15/H1 order block or FVG in the discount (buy) or premium (sell) zone; M15 shows a CHoCH back in trend direction.
2. **Liquidity sweep reversal:** sweep of a clear H1 high/low into an H4 level, followed by an M15 market structure shift.

For each candidate, code computes: entry zone (the OB/FVG range), SL (beyond the structure point plus a buffer of max(ATR fraction, typical spread × k)), TP1/TP2/TP3 (next liquidity / opposing structure / fixed R multiples, whichever comes first and is valid), R:R to each TP, expiry (e.g. 4–12 bars of the signal timeframe), and invalidation rules (e.g. "M15 closes beyond SL level before entry", "high-impact event starts").

The setups are starting points to be adjusted from tracked results, not claims of an edge.

### 5.3 Risk checks (code — hard rules)

Reject with a stated reason if: R:R to TP1 < 1.5 (configurable); SL distance < X × average spread or outside an ATR band; current spread > p90 for this hour; high-impact event inside the blackout window or before expiry; data stale or gaps in the last bars; an active signal with the same instrument, direction and zone already exists (duplicate).

### 5.4 Confluence score

A 0–100 score from a fixed checklist (timeframe alignment, structure, zone quality, R:R, spread, news, AI verdict). It is labelled a *score*, not a probability. After enough signals, the Performance page shows actual results per score band.

### 5.5 Signal output

Every signal has: instrument, BUY/SELL (or WAIT with reason), entry zone, SL, TP1–3, R:R, confluence score, timeframe, trend summary, technical reasoning, SMC reasoning, fundamental context, AI review summary, risk warnings, created time, expiry time and invalidation conditions.

---

## 6. AI: simple provider gateway and one review step

### 6.1 Gateway

- **Two adapters:**
  - `openai_compatible` — base URL + key + model name. Covers OpenAI, Gemini (Google's OpenAI-compatible endpoint), DeepSeek, Qwen, OpenRouter, Groq, and self-hosted Ollama or vLLM if you ever run one.
  - `anthropic` — official SDK, for Claude models.
- **Model switching from the Settings page:** choose primary and fallback model; enable/disable the AI review; set a daily budget.
- **Fallback:** on error or timeout, try the fallback model once; if that also fails, the signal proceeds on deterministic checks only and is marked "AI review unavailable".
- **Logging and cost:** every call stores tokens, cost (from the price you enter per model), latency and the full request and response.
- **Budget cap:** when today's spend reaches the cap, AI review pauses until tomorrow and the dashboard says so.
- **On-demand second opinion:** a button on a signal re-runs the review with another chosen model and shows both side by side. Manual, so it costs nothing unless used.

### 6.2 Review step

One call per candidate that passed the risk checks. Input: the snapshot (numbers from code), the candidate with its levels, and upcoming events. Output (JSON schema): `verdict` (PROCEED / WAIT), `technical_view`, `smc_view`, `fundamental_view`, `strongest_case_against`, `warnings[]`.

Checks in code:
- The response must match the schema; otherwise retry once, then fall back.
- **Grounding check:** any number in the text must appear in the snapshot or the candidate (within rounding). If not, the review is discarded and logged as a grounding failure.
- The AI cannot change direction or levels; the response has no fields for them.
- The AI has **no tools**; it receives data and returns text. Calendar text is passed as data, so a malicious headline can at worst cause a WAIT.

Because the AI is only a reviewer, the system works fully with AI switched off. That also lets the Performance page compare "all candidates that passed the risk checks" with "those the AI approved", which shows whether the AI is adding value.

### 6.3 Model suggestions

Start with a mid-priced model (for example Claude Sonnet 5.5, a Gemini Flash-class model or DeepSeek) as primary and a model from a different vendor as fallback. Switch freely; the call log records which model reviewed each signal.

---

## 7. Dashboard (6 pages, static Next.js)

Next.js + TypeScript with `output: 'export'`, served by FastAPI; Tailwind; TradingView Lightweight Charts (with its required attribution link). Live prices and signal updates arrive by SSE. Phone-friendly layout.

| Page | Contents |
|---|---|
| **Overview** | 8 instruments with live bid/ask, spread, trend per timeframe, next high-impact event; active signals; AI spend today; data-feed status |
| **Instrument** (`/instrument?symbol=XAUUSD`) | Chart with overlays (OBs, FVGs, structure, S/R, signal levels); tabs for Technical, SMC, Fundamental, AI review; latest analysis runs and why they were WAIT. Gold is this page with `XAUUSD`. |
| **Signals** | Active signals with distance to entry/SL/TP and time to expiry; history with filters |
| **Performance** | Count, win rate, average R and expectancy after spread, by instrument and setup; MFE/MAE; score bands; AI-approved vs all candidates |
| **Calendar** | Upcoming events with impact and blackout windows |
| **Settings** | AI providers, models, prices, fallback, budget; AI call log; MT5 connection and per-symbol last tick; instrument list |

Login: one password (hash stored in an environment variable), session cookie, HTTPS through Coolify.

---

## 8. Security: read-only by construction

1. **Investor password** for the Exness login. The trading (master) password is never stored anywhere.
2. **AutoTrading disabled** in the MT5 terminal; no Expert Advisors installed.
3. **Price-reader allowlist:** the price reader imports `MetaTrader5` through a wrapper that exposes only `initialize`, `login`, `shutdown`, `terminal_info`, `symbol_info`, `symbol_select`, `symbol_info_tick`, `copy_rates_from_pos`, `copy_rates_range` and `last_error`. Any other attribute raises an error.
4. **CI scan:** a GitHub Actions job fails if `order_send`, `order_check`, `positions_get`, `orders_get`, `TRADE_ACTION`, `ORDER_TYPE_` or similar appear anywhere outside the test that checks for them.
5. **No trade endpoints** in the API, checked by a test over the OpenAPI schema.
6. **AI has no tools.**
7. **No inbound access to MT5.** The price reader talks to the app only over localhost; Coolify exposes only the dashboard port.

Secrets (Exness investor password, AI keys, ingest token, login hash) live in Coolify environment variables, never in Git.

---

## 9. Resources and costs

| | Estimate |
|---|---|
| Extra RAM on the shared VPS | ~1.2–1.8 GB (MT5 terminal under Wine 0.7–1.2 GB; app 0.3–0.5 GB); the VPS currently uses 3.5 GB of 8 GB on average (§3) |
| CPU | Low on average; short bursts on bar closes and in the MT5 terminal |
| Disk | < 1 GB in year one (SQLite + backups) |
| Hostinger VPS | Existing — no extra cost |
| Windows VPS | US$0 unless option A fails (then ~US$10–20/month) |
| Economic calendar | Free feed (unofficial; may need replacing if it changes) |
| AI | ~US$1–40/month: about 10–30 reviews a day; ~US$0.03 each on a Sonnet-class model (≈ $10–25/month), less than US$0.002 each on a Haiku/Flash-class model, ~US$0.06 on an Opus-class model. Capped by the daily budget. |
| GitHub, Coolify | Free / existing |

AI prices are estimates from current list prices and must be checked when you choose models.

---

## 10. Roadmap

### MVP (v0.1 → v0.2)

| Phase | Work | Done when (tested, not assumed) |
|---|---|---|
| **0. Skeleton** | GitHub repo layout, FastAPI app, SQLite + Alembic, static Next.js shell, Dockerfiles, Coolify config, GitHub Actions (tests + **execution-code scan**) | CI green; the scan fails on a planted `order_send` |
| **1. MT5 inside the container** | Wine + Exness MT5 terminal in the app image, investor login, allowlisted price reader, live prices in the app, bar backfill | 72 h unattended on 8 symbols; reconnects after a forced disconnect; RAM/CPU within limits; **go/no-go on Windows VPS** |
| **2. Market data** | Bar storage per timeframe, data checks, feed status | Stored bars match the MT5 chart on sampled periods for 5 trading days |
| **3. Analysis** | Technical, SMC, calendar + blackout; snapshot | Unit tests on each indicator and SMC concept |
| **4. Signals** | Setups, levels, risk checks, tracker, outcomes, performance | Replaying stored bars produces the same signals and outcomes every time |
| **5. Dashboard** | Overview, Instrument, Signals, Performance, Calendar, Settings; login; SSE | Usable on a phone and desktop |
| **→ v0.1** | **Deterministic signals live and tracked, no AI** | Runs for ~2–4 weeks to build a baseline |
| **6. AI review** | Gateway (2 adapters), review step, grounding check, fallback, budget, model switching, call log, second-opinion button | Fallback works when the primary is forced to fail; grounding check rejects a planted invented number |
| **→ v0.2** | **Full MVP** | |

Rough effort for one developer with AI assistance: v0.1 in about 4–6 weeks, v0.2 about 1–2 weeks more. Phase 1 is the main uncertainty.

### Later — only when a real need appears

| Add | Trigger |
|---|---|
| Rule replay / simple backtest on stored history | You want to change a setup rule and check it on past data before going live with it |
| Dukascopy history | Exness history is too short for the backtest you need |
| Windows VPS | Phase 1 exit criteria fail, or Wine breaks repeatedly |
| News headlines in fundamental analysis | The calendar alone misses moves you care about |
| PostgreSQL | SQLite becomes a measured bottleneck (unlikely at this scale) |
| More instruments | A row in `instruments` |
| Notifications (e.g. Telegram, email) | You want alerts when away from the dashboard |

---

## 11. Decisions needed before coding

1. **Approve this simplified architecture** (one container: app + SQLite + MT5 terminal; one AI review that can only veto).
2. **Approve MT5 plan A** (Wine on the shared Hostinger VPS) with the switch-to-Windows-VPS criteria in §3.
3. **Exness account type** for prices (Standard / Pro / Raw / Zero). Its investor password goes into Coolify's environment variables in Phase 1, never into chat or Git.
4. **Starting AI model and daily budget** (suggested: a Sonnet-class primary, another vendor as fallback, US$1/day cap).

---

*Analysis and decision support only. Not financial advice. The system never executes trades.*
