# NAXAS Forex AI — Technical Assessment & Architecture Decision

| | |
|---|---|
| **Status** | **Superseded in part** by [02-personal-mvp-architecture.md](02-personal-mvp-architecture.md) after the scope changed to single-user personal use. The repository audit (§2–3), MT5 findings (§6) and read-only security analysis (§10.1) remain valid. |
| **Date** | 2026-12-07 |
| **Scope** | Research, repository audit, architecture, roadmap |
| **Hard constraint** | The platform **never** places, modifies or closes trades. Analysis and signals only. |

---

## 0. Executive summary

1. **Build a custom application** (option C). None of the six candidate repositories is a safe or suitable base. Three contain live order-execution code (one lets the LLM call `order_send` directly), one ships no source code at all, one has no license, and the one read-only project uses Yahoo Finance data and JSONL files. We will take **ideas**, not code, from two MIT projects.
2. **The single biggest technical risk is the MT5 connection, not the AI.** The `MetaTrader5` Python package works only on Windows, by talking to a running MT5 terminal. On the Linux VPS this means running the Exness terminal under Wine in a container. This must be proven in a spike **before** anything else is built. A small Windows VPS is the fallback.
3. **Read-only is enforced by the broker, not only by our code.** The Exness MT5 account is logged in with its **investor (read-only) password**. With that password the trade server rejects every order, so even a bug or a compromised container cannot trade. Code-level guards (function allowlist, CI scan, no write endpoints, network isolation) sit on top.
4. **Numbers come from code; LLMs only interpret.** Deterministic engines compute every price, indicator, structure point, level and risk figure into a versioned, hashed *feature snapshot*. LLM agents read the snapshot and write structured opinions. A validator rejects any LLM output that contains a number not present in the snapshot. Entry, stop loss and take profit levels are computed by code. The LLM can **downgrade** a setup to WAIT but can never create or upgrade one.
5. **The AI must prove its value.** The MVP ships deterministic signals with full outcome tracking and no LLM. The multi-agent layer is then added and measured against that baseline on the same signals (forward test). If the LLM layer does not improve outcomes after costs, the dashboard shows that.
6. **AI provider strategy: a thin in-house gateway with three protocol adapters** (OpenAI-compatible, Anthropic, Gemini). The OpenAI-compatible adapter alone covers OpenAI, DeepSeek, Qwen, OpenRouter, Ollama, vLLM, Groq and others. OpenRouter is supported as *one provider*, not as the architecture.
7. **Stack:** Python 3.12 + FastAPI, PostgreSQL 16 + TimescaleDB, Redis (justified: tick fan-out, pub/sub to WebSockets, job queue), Next.js + TypeScript + TradingView Lightweight Charts, all deployed with Docker on Coolify.
8. **VPS:** a Hostinger KVM2 (2 vCPU / 8 GB) can run the MVP but is tight once Coolify, PostgreSQL, the Wine MT5 terminal and Next.js share it. KVM4 (4 vCPU / 16 GB) is recommended for production. **No local LLM inference on this VPS** — there is no GPU and CPU inference of useful models is too slow.
9. **Expected LLM cost:** about US$10–150 per month depending on the model tier and how often analysis triggers (§12). Event-gated triggering, not per-tick calls, is what keeps this bounded.
10. **Expectation setting:** no strategy, indicator set or LLM is known to produce a durable edge in FX. One of the audited projects (OpenForexAI) documents 207 rule-based parameter combinations on USDJPY with **none** profitable even in-sample. The platform is designed to *measure honestly* whether its signals have an edge, not to assume one.

---

## 1. Recommended overall architecture

### 1.1 Principles

| Principle | Consequence |
|---|---|
| Broker-enforced read-only | Investor password; no execution code anywhere; CI fails if any appears. |
| Deterministic core, LLM periphery | Engines are pure functions over bars and are unit-tested. LLMs never produce numbers that are used. |
| Event-driven, not tick-driven | Ticks update state cheaply; analysis runs on closed bars and on detected market events; LLMs run only when a deterministic candidate setup exists. |
| One code path for live and backtest | The same engine code processes historical bars in backtests and live bars in production. This removes a whole class of "works in backtest" bugs. |
| Provider independence | `MarketDataProvider` and `LLMProvider` are interfaces; Exness/MT5 and each AI vendor are adapters. |
| Everything is recorded | Every snapshot, LLM call, decision, signal state change and outcome is stored and reproducible. |

### 1.2 Component diagram

```mermaid
flowchart LR
  subgraph Broker["Exness (external)"]
    TS[(MT5 trade server)]
  end

  subgraph GW["mt5-gateway container (Wine + MT5 terminal + Python)"]
    T[MT5 terminal<br/>investor login]
    G[Gateway service<br/>allowlisted read calls only]
    T <--> G
  end
  TS <-->|quotes only| T

  subgraph Core["Core services (Linux containers)"]
    ING[Ingestor<br/>tick validation, bar sync, gap repair]
    ENG[Analysis engines<br/>technical · SMC · quant · regime]
    EVT[Event detector<br/>bar close, BOS, sweep, vol spike, news window]
    SIG[Signal engine<br/>candidate setups, levels, deterministic risk gate]
    AG[Agent orchestrator<br/>LLM analysts + adjudicator]
    AIG[AI gateway<br/>providers, fallback, cost, logging]
    TRK[Signal tracker<br/>lifecycle, MFE/MAE, outcomes]
    CAL[Calendar & news ingestor]
    BT[Backtest / walk-forward runner]
    API[FastAPI<br/>REST + WebSocket, read-only]
  end

  G -->|Redis Streams: ticks, bars| ING
  ING --> DB[(PostgreSQL + TimescaleDB)]
  ING --> R[(Redis)]
  R --> EVT --> ENG --> SIG
  SIG -->|candidate| AG --> AIG --> LLM[(LLM providers)]
  AG --> SIG
  SIG --> TRK
  CAL --> DB
  DUKA[(Dukascopy history)] -.research only.-> BT
  BT --> DB
  ENG & SIG & TRK & AG --> DB
  API --> DB
  R --> API
  API <--> WEB[Next.js dashboard]
```

### 1.3 Runtime flow (one instrument)

1. Gateway polls ticks (`copy_ticks_from` since last `time_msc`) every ~250 ms per symbol and publishes them to a Redis Stream.
2. Ingestor validates ticks (monotonic time, bid ≤ ask, spike filter, stale-feed detection) and updates the live price and spread for the UI.
3. On each M1 close the ingestor fetches the **broker's own closed bars** (`copy_rates_from_pos`) for every timeframe that just closed. Broker bars are the source of truth, so our candles match the Exness chart. Forming candles built from ticks are for display only.
4. On a closed bar, the event detector runs cheap checks. If something meaningful happened, the engines recompute a feature snapshot for that instrument.
5. The signal engine looks for candidate setups using deterministic rules and computes levels. Most bars produce no candidate, which means WAIT and no LLM call.
6. If a candidate exists and passes the deterministic risk gate, the agent orchestrator runs the LLM analysts and the adjudicator on the snapshot.
7. A validated BUY/SELL becomes an **ACTIVE** signal. It is pushed to the dashboard over WebSocket and tracked tick by tick until TP, SL, expiry or invalidation.

---

## 2. Open-source starting point — decision

**Decision: C — custom build.** We reuse ideas and patterns (credited in code comments) from MIT-licensed projects, and copy no code from repositories that contain execution logic or lack a license.

What we borrow, as ideas only:

| From | Idea | Where it goes |
|---|---|---|
| SignalDesk (MIT) | Triple-barrier outcome resolution; cost-aware stop floor (a stop may not be so tight that spread and commission eat a large fraction of R); every claim in a report carries a source citation | Signal tracker, risk gate, report schema |
| ForexAI_signal_generator (no license — idea only, no code) | A "grounding violation" check that zeroes an agent's confidence when it cites an indicator or date that is absent from its evidence; drop the forming candle before analysis | LLM output validator; engine input contract |
| OpenForexAI (MIT) | MT5 calls are blocking and not thread-safe, so they run in one dedicated worker and are awaited from async code; explicit broker timestamp conversion; a disciplined train / validate / holdout research log | Gateway design; research process |

**Why not A (adopt a base):** every candidate fails at least one non-negotiable requirement (read-only, license, MT5, maintainability). Removing execution paths from a codebase built around execution leaves a fork we would have to audit forever and could never merge upstream.

**Why not B (combine components):** the reusable parts are small (a few hundred lines each). The integration and audit cost is higher than writing them cleanly against our own interfaces, and they use incompatible stacks (.NET + Python, Go, Flask, a desktop app with pywebview).

**What could go wrong:** a custom build takes longer to reach a first screen. We mitigate this by putting the deterministic MVP and a minimal dashboard early (§14), and by keeping scope tight.

---

## 3. Repository comparison

Audited on 2026-12-07 by cloning each repository and reading the source, not the README. "Execution code" means a code path that can send orders to a broker.

| | **OpenForexAI** | **SignalDesk** | **ForexAI_signal_generator** | **daily_forex_analysis** | **quantdinger (Community)** | **Clawtrade** |
|---|---|---|---|---|---|---|
| Repo | mcGeorge66 | vendoriaai | MBKNgcobo | 0xgetz | QuantDinger-Community (upstream: brokermr810/QuantDinger) | Paparusi |
| License | MIT (+ CLA) | MIT | **None** (all rights reserved) | — | Apache-2.0 | MIT |
| Stack | Python, React/TS | Python, FastAPI, React, SQLite/JSONL | .NET 9 + Python 3.14 (LangGraph) + React | — | Community repo: **ships prebuilt Docker images only, 10 stub .py files**. Upstream: Python/Flask, Vue | Go, React |
| Activity | 117 commits, one author, Jul–Sep 2026 | 15 commits in 3 days (Sep 28 – Oct 1 2026), one author | 30 commits in 9 days (Oct 2026), one author | **Not accessible** (repo private or removed; HTTP 403) | Community: 4 "upload" commits. Upstream: active, large (~1,850 .py files) | 137 commits in 2 days (Mar 13–15 2026), then nothing for 9 months |
| MT5 | Yes — `MetaTrader5` adapter, M5 bars only | No (Yahoo Finance) | Yes — connection, data provider, sync, **executor** | — | No native MT5 (only TradingView-alert webhook strategies) | Yes — Python stdin bridge |
| Live data | M5 polling | No (daily/intraday Yahoo pulls) | MT5 polling | — | Crypto exchanges, some brokers | Exchange websockets + MT5 bridge |
| AI providers | Anthropic, OpenAI, Ollama, LM Studio | LiteLLM (many), OpenRouter BYOK | OpenAI, OpenRouter, HTTP generic | — | Multi-provider | Multiple |
| Multi-agent | Yes, configurable LLM agents with tools | Planner + workflows (single agent) | Yes, 6-node LangGraph (tech, fund, quant, risk, decision) | — | Research agents + MCP | Main agent + sub-agents |
| Signals | Agents decide and **trade** | Ranked, cited signal reports with entry/SL/TP | Entry/SL/TP with risk gate | — | Strategy signals → orders | Agent decisions → orders |
| Dashboard | React UI, fairly complete | React desktop-style UI | React + lightweight-charts | — | Vue web + mobile H5 | React web |
| Tests | 72 test files | 32 | 51 | — | ~540 (upstream) | 64 |
| **Execution code** | **Yes.** `place_order`, `modify_position`, `close_position`, `auto_place_order` are **LLM-callable tools**; MT5 `order_send` in the adapter | **No.** Read-only by design (its `sandbox/executor.py` runs analysis code, not orders) | **Yes.** `mt5_executor.py` calls `mt5.order_send`; also `signal_bridge`, `paper_broker` | — | **Yes.** Live trading module across many exchanges/brokers | **Yes.** Agent tool `execPlaceOrder`; MT5 bridge `order_send` |
| Production readiness | Beta per its own README ("do not run unattended real-money") | Early, desktop/single-user oriented | Demo-grade; Render free tier deployment | — | Upstream is mature but is a trading OS, not a signal desk | Abandoned |
| Fit for NAXAS | Low — execution is central to the design | Medium for ideas, low as a base (wrong data source, wrong storage, crypto-first) | Low — no license, execution present, three-language stack | Cannot evaluate | Low — execution-centric, crypto-first, community repo has no source | Very low |

Notable findings:

- **OpenForexAI's own research log** (`research/algo_discovery/EXPERIMENT_LOG.md`) reports that four hypothesis families and 207 parameter combinations on USDJPY were all unprofitable on the training set. Its recent commit messages also investigate why a practice account kept losing after a restart. This is honest and useful evidence: autonomous LLM trading is not a solved problem, and it supports our design choice to measure before believing.
- **The quantdinger Community repo is a distribution, not source.** Its `docker-compose.yml` pulls `quantdinger/backend:stable`; the backend directory contains only a Flask app factory and startup hooks. Building on it would mean running unaudited binaries, which conflicts with the "audit any reused code for execution" rule.
- **Four of the five accessible projects can trade**, in three cases with the LLM itself holding the trigger. That pattern is exactly what this platform must exclude.

---

## 4. AI models and provider strategy

### 4.1 Gateway: custom thin gateway vs OpenRouter vs LiteLLM

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **OpenRouter only** | One key, hundreds of models, easy switching, unified billing | Extra party sees every prompt; platform fee on credit purchases; single point of failure; not every provider feature is exposed (prompt caching, structured output and thinking controls vary) | Supported as *one provider*, not the core |
| **LiteLLM SDK/proxy** | 100+ providers, cost tables built in | Very large, fast-moving dependency; had a malicious PyPI release in 2026, which is the exact supply-chain risk a finance tool should avoid; the proxy is another service to run | Rejected as a dependency |
| **Custom gateway with 3 protocol adapters** | Small, auditable, no extra hop; full access to native features (caching, structured output, thinking effort); we own cost and logging | We maintain adapters and a price table | **Chosen** |

Three adapters cover everything on the list:

| Adapter | Providers |
|---|---|
| `openai_compatible` (Chat Completions / Responses over HTTP) | OpenAI, DeepSeek, Qwen (DashScope), OpenRouter, Groq, Together, Mistral, **Ollama**, **vLLM**, LM Studio |
| `anthropic` (official `anthropic` SDK) | Claude models |
| `gemini` (official `google-genai` SDK) | Gemini models |

Gateway responsibilities: provider registry, encrypted API key storage, per-role model assignment, fallback chains, timeouts and retries, structured-output enforcement (JSON schema), token and cost accounting from a versioned price table, full request/response logging with prompt hashes, per-day budget caps with a hard stop, and a "shadow mode" that runs extra models on the same input for comparison without affecting the decision.

### 4.2 Models per task (initial assignment — all configurable from the dashboard)

The tasks are interpretive: read a structured snapshot and argue for or against a setup. They do not need the largest model, except for the adjudicator. Model choice per role is a setting, and the shadow mode lets us compare models on real cases before switching.

| Role | Need | Default (example) | Fallback (different vendor) |
|---|---|---|---|
| Technical / SMC / Quant analysts | Accurate reading of structured JSON, schema-valid output, low cost | Claude Haiku 5.5 or Sonnet 5.5; Gemini Flash-class; DeepSeek | A model from a different vendor |
| Fundamental analyst | Summarise calendar and headlines, judge USD/currency bias, no hallucinated data | Sonnet 5.5-class | GPT/Gemini mid-tier |
| Adjudicator (final decision) | Weigh disagreement, challenge assumptions, decide WAIT vs proceed | Claude Opus 5.5 or another top-tier reasoning model | Top-tier model from another vendor |
| Explanations for the dashboard | Plain-language summaries | Cheapest adequate model | Any |

Claude prices used for estimates (Anthropic list, Nov 2026, per million tokens input/output): Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Haiku 5.5 $0.10/$0.50. Other vendors' prices change often and are stored in the price table, not in code.

**Local / self-hosted models:** the KVM2 has no GPU and 2 vCPU. A 3–8 B model on CPU would take tens of seconds to minutes per analysis and would compete with the MT5 terminal and the database for CPU. Not recommended on this VPS. If self-hosting is wanted later (privacy or cost), run **vLLM** or **Ollama** on a separate GPU machine (a rented GPU, or an office workstation with a 24 GB card for ~14–32 B models) and connect it through the `openai_compatible` adapter. No code change is needed.

### 4.3 What could go wrong
- Vendors change model names, prices and behaviours → models and prices are data in the database, and every model has a fallback from another vendor.
- Structured output differs between vendors → we validate every response against our own JSON schema and retry once, then fall back.
- Costs drift up when triggers fire more than expected → per-day budget cap with a hard stop; when the cap is reached the system degrades to deterministic-only signals and says so on the dashboard.

---

## 5. Multi-agent workflow

### 5.1 Changes to the proposed agent structure

| Proposed | Change | Reason |
|---|---|---|
| Agents analyse "the market" | Agents analyse a **feature snapshot** produced by code | Stops agents from inventing prices or indicators; makes every run reproducible |
| Agent 4 Quant (LLM) | Quant is **mostly deterministic** (regime, volatility, statistics, historical performance of this setup type). An LLM only writes the narrative | These are calculations, not opinions |
| Agent 5 Risk (LLM) | Risk is a **deterministic hard gate** in code (R:R, stop vs ATR and cost, spread, news blackout, session, correlation, stale data). An LLM only explains a rejection | A safety gate must not be probabilistic |
| Agent 6 Final decision | **Adjudicator with veto only.** It receives the candidate setup and the analyst reports and can return PROCEED or WAIT (with reasons). It cannot create a trade idea, change direction or change levels | Prevents the LLM from forcing signals; keeps numbers deterministic |
| — | **New: Devil's advocate** pass inside the adjudicator prompt: "give the strongest case against this setup" before deciding | Counters agreement bias between analysts |
| — | **New: Output validator** (code) | Enforces the schema and rejects any number not present in the snapshot |

### 5.2 Pipeline

```mermaid
sequenceDiagram
  participant E as Event detector (code)
  participant F as Engines (code)
  participant S as Setup finder + levels (code)
  participant R as Risk gate (code)
  participant A as LLM analysts (parallel)
  participant V as Validator (code)
  participant J as Adjudicator (LLM, veto only)
  participant T as Signal store/tracker

  E->>F: meaningful event on closed bar
  F->>S: feature snapshot (hash, versions)
  S-->>T: no candidate → WAIT (no LLM call)
  S->>R: candidate setup (direction, entry zone, SL, TP1-3)
  R-->>T: rejected → WAIT + reason (no LLM call)
  R->>A: snapshot + candidate
  A->>V: Technical, SMC, Fundamental, Quant reports (JSON)
  V->>J: validated reports (+ disagreement matrix)
  J->>V: PROCEED / WAIT + reasons
  V->>T: ACTIVE signal or WAIT, with full trace
```

### 5.3 Contracts

- **Feature snapshot** (JSON, stored): instrument, timestamp of the last closed bar per timeframe, OHLC tails, indicator values, market structure (swings, BOS/CHoCH/MSS with prices and times), order blocks, FVGs, liquidity pools, premium/discount zone, session, spread statistics, ATR, regime label, upcoming events, `engine_version`, `snapshot_hash`.
- **Analyst report** (JSON schema): `stance` (supports / opposes / neutral), `strength` (0–3), `key_points[]` each with `evidence_refs[]` (paths into the snapshot), `concerns[]`, `invalidation_notes`. Free-text fields may only contain numbers that appear in the referenced snapshot fields; the validator checks this.
- **Adjudicator output:** `decision` ∈ {PROCEED, WAIT}, `agreement_summary`, `strongest_counterargument`, `reasons[]`, `warnings[]`.
- **Confluence score** (0–100) is computed by code from a weighted checklist (timeframe alignment, structure, level quality, R:R, regime fit, news, agent stance). It is labelled as a *score*, never as a probability. Once there are enough resolved signals, the dashboard also shows the **observed** hit rate and expectancy of signals in each score band, with confidence intervals.

### 5.4 Cost control
- LLMs are called only for candidates that already passed the risk gate.
- Analysts run in parallel with prompt caching on the fixed system prompt and schema.
- A per-instrument cooldown and duplicate detection prevent repeated analysis of the same setup.
- A daily budget cap degrades gracefully to deterministic-only mode.

---

## 6. Exness MT5 live-data strategy

### 6.1 Options evaluated

| Option | Assessment |
|---|---|
| **`MetaTrader5` Python package** (official) | Talks to a running MT5 terminal over local IPC. **Windows only.** Polling API (no push). Gives ticks, bars, symbol info, spreads, history. This is the only first-party programmatic route to Exness prices. **Chosen.** |
| MT5 terminal on Linux via **Wine in Docker** | Community-proven (Wine + MT5 + a Windows Python inside Wine; the Linux side reaches it through an RPC bridge such as `mt5linux`/RPyC, or we run our gateway itself under Wine Python). Works, but terminal updates, fonts and Wine versions can break it. Needs a spike. **Primary plan for MVP.** |
| **Windows VPS** running the terminal + gateway | Most reliable for MT5. Costs ~US$10–30/month extra and adds a second machine. **Fallback, and recommended for production if the Wine spike is unstable.** |
| Exness REST/WebSocket market-data API | Exness does not offer a public retail market-data API. Its web terminal is not an API. Scraping is fragile and likely against terms. Rejected. |
| MQL5 Expert Advisor streaming over sockets/ZeroMQ | Push-based and fast, but needs MQL5 code inside the terminal, and an EA *can* trade unless the account is read-only. Not needed: polling at 250 ms is enough for signal work. Kept as an option for the economic calendar (below). |
| Third-party feeds (Polygon, Twelve Data, OANDA, etc.) | Not Exness prices; spreads and quotes differ. Useful only as a cross-check of data health. |

### 6.2 Gateway design

- One container: Wine, the Exness MT5 terminal, Windows Python with `MetaTrader5`, and our gateway process.
- The terminal logs in with the **investor password** of the chosen account. AutoTrading is disabled in the terminal settings.
- The gateway wraps MT5 behind an **allowlist**: `initialize`, `login`, `shutdown`, `terminal_info`, `account_info` (read-only fields only, no balance shown in UI unless wanted), `symbols_get`, `symbol_info`, `symbol_info_tick`, `symbol_select`, `copy_ticks_from`, `copy_ticks_range`, `copy_rates_from`, `copy_rates_from_pos`, `copy_rates_range`, `last_error`. **Any other attribute access raises.** Functions such as `order_send`, `order_check`, `positions_*`, `orders_*` and `history_deals_*` are not reachable through the wrapper.
- All MT5 calls run on one dedicated thread (the library is not thread-safe) with timeouts.
- Output: ticks and closed bars to Redis Streams; health heartbeat (terminal connected, last tick age per symbol, server time offset).
- No inbound network exposure. The gateway only *pushes* to Redis on an internal Docker network; nothing can call into it from outside.

### 6.3 Symbols and accounts
- Exness symbol names depend on account type (e.g. a suffix such as `EURUSDm` on Standard accounts). A `symbol_map` table maps our canonical names (`EURUSD`, `XAUUSD`) to each provider's names. Adding an instrument means adding a row, not code.
- **Use the account type you actually trade** for signals, because spreads and commissions differ by account type (Standard, Pro, Raw Spread, Zero). Using the **real** account's investor password is safe, because it cannot trade, and gives the prices you will actually execute against. The demo account is acceptable for development.
- Record each symbol's `digits`, `point`, contract size and trading-session times from `symbol_info` so pip values and spreads are computed correctly (gold differs from FX pairs).

### 6.4 Reliability and recovery
- Watchdog: no tick for N seconds during market hours (per-symbol threshold), or `terminal_info().connected == False` → reconnect with backoff. Container restart if the terminal hangs.
- After any gap, **backfill** ticks and bars with `copy_ticks_range` / `copy_rates_range` for the missing window, idempotently (unique keys on time + symbol + timeframe).
- Server-time handling: MT5 timestamps are in broker server time. We measure and store the offset to UTC at connect and on every heartbeat, and store everything in UTC.
- Weekend and holiday sessions are recognised so a quiet market is not reported as a fault.

### 6.5 What could go wrong
- Wine/terminal breakage after an automatic MT5 update → pin the terminal build where possible, snapshot the Wine prefix, and keep the Windows VPS fallback ready.
- Exness changes symbol names or contract specs → symbol sync job compares `symbol_info` daily and alerts on change.
- Terminal history limits → see §7.

---

## 7. Historical data strategy

| Source | Use | Notes |
|---|---|---|
| **Exness MT5 bars** (`copy_rates_*`) | Authoritative for everything live; recent backtests; calibration | Depth varies by symbol and timeframe and must be measured (the terminal's "Max bars in chart" setting also limits it). Pulled on first start and kept forever in our DB. |
| **Exness MT5 ticks** (`copy_ticks_*`) | Spread model, intrabar SL/TP resolution, MFE/MAE | Usually much shorter history. **We start recording all ticks on day one** — our own tick archive becomes the most valuable dataset over time. |
| **Dukascopy** (free tick and M1 data, many years) | Long-horizon research and walk-forward on the deterministic layer | Different liquidity, different spreads, possibly small price offsets. **Never mixed into live data.** |

Normalization and validation rules:
- Every bar and tick row carries a `source` column. Live analysis reads only `source = exness`. Backtests declare their source explicitly, and reports show it.
- For Dukascopy research, we calibrate against the overlap period: per-symbol mid-price offset distribution, spread distribution by hour of day, and bar-agreement rate. If agreement is below a threshold, the data is flagged unfit for that symbol.
- Backtests on Dukascopy data apply the **Exness spread model** (measured from our tick archive, by hour and weekday), not Dukascopy's spread.
- Validation on ingest: no duplicate timestamps, OHLC consistency (low ≤ open/close ≤ high), no negative spreads, spike detection (move > k·ATR that reverts within one bar), gap detection outside known market closures, and timezone sanity. Rejected rows go to a quarantine table, not silently dropped.

---

## 8. Database design

**PostgreSQL 16 + TimescaleDB** (hypertables with compression for ticks and bars, continuous aggregates for spread statistics). One database is enough for this scale and keeps operations simple on a small VPS. Migrations with Alembic.

Volume estimate: 8 symbols produce roughly 1–3 million ticks per day in total (gold is the busiest). Raw this is about 0.3–1 GB/day; Timescale compression typically reduces tick data by around 10x. Policy: keep raw ticks for 180 days compressed, then downsample to per-second or M1 bid/ask/spread aggregates; keep bars forever.

Core tables (abbreviated):

| Domain | Table | Key fields |
|---|---|---|
| Reference | `instruments` | canonical symbol, asset class, pip size, enabled |
| | `data_providers` | name, type, status |
| | `symbol_map` | instrument_id, provider_id, provider_symbol, digits, point, contract_size, sessions |
| Market data | `ticks` (hypertable) | time (UTC, ms), instrument_id, source, bid, ask, last, flags |
| | `bars` (hypertable) | time, instrument_id, timeframe, source, OHLC, tick_volume, spread; unique (instrument, tf, source, time) |
| | `spread_stats` (continuous aggregate) | instrument, hour-of-week, p50/p90/p99 spread |
| | `data_quarantine` | raw payload, reason |
| Macro | `economic_events` | time, currency, title, impact, actual/forecast/previous, source, revision |
| | `news_items` | time, source, headline, url, instruments[], hash |
| Analysis | `feature_snapshots` | instrument, as_of, engine_version, payload (jsonb), hash |
| | `analysis_runs` | trigger type, snapshot_id, candidate (jsonb), status, timings |
| | `agent_reports` | run_id, agent role, model_id, report (jsonb), validation status |
| AI | `llm_providers`, `llm_models` | adapter, base URL, model name, prices, capabilities |
| | `model_role_assignments` | role, primary model, fallback chain, params |
| | `llm_calls` | run_id, model, tokens in/out/cached, cost, latency, status, error, request/response (jsonb) |
| | `secrets_refs` | provider, encrypted key reference (values never returned by the API) |
| Signals | `signals` | instrument, direction, timeframe, setup type, entry zone low/high, SL, TP1–3, R:R, confluence score, reasoning (jsonb), warnings, created_at, expires_at, invalidation rules (jsonb), status, dedup_key, strategy_version, model set |
| | `signal_events` | signal_id, time, from_status, to_status, price, note |
| | `signal_outcomes` | entry fill price/time, exit reason, R result gross/net, MFE, MAE (in R and pips), spread at entry, cost estimate, bars to outcome |
| Research | `strategy_versions` | name, params, code version (git SHA) |
| | `backtest_runs`, `backtest_trades` | data source, period, split, cost model, metrics |
| Ops | `heartbeats`, `audit_log`, `users` | service health, every config change, login |

The signal lifecycle is a state machine:
`PENDING` (waiting for price to reach the entry zone) → `TRIGGERED` → one of `TP1 → TP2 → TP3`, `SL`, `CLOSED_AT_EXPIRY`; or `EXPIRED` (never triggered) or `INVALIDATED` (an invalidation rule fired before entry). When TP and SL are touched inside the same bar, tick data decides; without ticks, the result is recorded pessimistically (SL first) and flagged.

Duplicate prevention: `dedup_key = instrument + direction + setup_type + timeframe + entry-zone bucket`. A new candidate with the same key as an open signal updates that signal's trace instead of creating another.

---

## 9. Dashboard structure

**Tech:** Next.js (App Router) + TypeScript, TanStack Query for REST, a single WebSocket for live prices/signals/health, TradingView **Lightweight Charts** (Apache-2.0; requires the TradingView attribution link) with overlay primitives for order blocks, FVGs, liquidity and signal levels, Tailwind + shadcn/ui. Mobile-first layout: a bottom tab bar on phones, a sidebar on desktop.

| # | Page | Content | Notes |
|---|---|---|---|
| 1 | Overview | Active signals, market status per instrument (trend, regime, spread, next high-impact event), system health strip, today's AI spend | Landing page |
| 2 | Live Market Monitor | Grid of the 8 instruments: live bid/ask, spread vs normal, session, last event | Ticks throttled to ~4 updates/s per symbol in the browser |
| 3 | All Trading Pairs | Table with sort/filter; links to instrument detail | |
| 4 | Gold Analysis | The instrument-detail page preset to XAUUSD, plus gold-specific panels (USD index proxy, real-yield context if available) | Same component as every instrument detail |
| 5 | AI Analysis | Per run: snapshot summary, each agent's report, the disagreement matrix, adjudicator decision, model and cost | Full trace for every decision |
| 6 | ICT / SMC Analysis | Chart overlays for structure, OBs, FVGs, liquidity, premium/discount, per timeframe | |
| 7 | Fundamental Analysis | Economic calendar with blackout windows, currency strength, headline digest with sources | |
| 8 | Live Signals | Signal cards with all required fields, the countdown to expiry, invalidation conditions, live distance to entry/SL/TP | |
| 9 | Signal History | Filterable table of all signals and WAIT decisions, with outcomes | |
| 10 | Signal Performance | Expectancy in R (net of cost) with confidence intervals; hit rate; MFE/MAE distributions; breakdowns by instrument, timeframe, setup, score band, model set; deterministic baseline vs AI-filtered comparison | The page that tells you whether the system works |
| 11 | AI Model Manager | Providers, models, prices, role assignment, fallback chains, budgets, shadow-mode comparisons, call log | Keys are write-only in the UI |
| 12 | API & Data Provider Settings | MT5 gateway status and account (shows "investor / read-only" badge), symbol map, calendar/news sources | |
| 13 | System Health | Per-service heartbeats, tick latency per symbol, gaps and backfills, queue depth, error log, DB size | |
| 14 | Backtesting & Evaluation | Run configuration, walk-forward folds, equity curve in R, cost sensitivity, out-of-sample results | |

Access: single owner account with a strong password and TOTP, plus optional Cloudflare Access in front. All API routes are read-only except settings; there is no endpoint that could reach the broker.

---

## 10. Security architecture

### 10.1 Read-only enforcement — defence in depth

| Layer | Control |
|---|---|
| 1. Broker | MT5 login with the **investor password**. The Exness trade server rejects trade requests from investor sessions. The master (trading) password is never stored anywhere in the system. |
| 2. Terminal | AutoTrading/Algo Trading disabled in terminal settings; no Expert Advisors installed (except an optional read-only calendar exporter, reviewed). |
| 3. Gateway code | Allowlist wrapper around the `MetaTrader5` module; any non-allowlisted attribute raises and is logged as a security event. |
| 4. Repository | CI job fails the build if any of `order_send`, `order_check`, `OrderSend`, `positions_get`, `orders_get`, `TRADE_ACTION`, `ORDER_TYPE_` (and similar) appear outside the test that asserts their absence. Dependencies are scanned the same way on upgrade. |
| 5. API | No trade-related endpoints exist. An automated test enumerates the OpenAPI schema and fails if a route name or body field suggests execution. |
| 6. LLM | Agents have **no tools**. They receive a snapshot and return JSON. There is nothing they can call. |
| 7. Network | The gateway runs on an internal Docker network, exposes no ports, and only pushes to Redis. |
| 8. Audit | Every settings change and every security event is written to `audit_log`. |

### 10.2 General security
- Secrets: in Coolify environment secrets / Docker secrets only, never in Git. LLM keys entered from the dashboard are encrypted with a key held outside the database (envelope encryption) and are write-only through the API.
- TLS everywhere via Coolify's Traefik; HSTS; secure cookies; CSRF protection; rate limiting on login.
- Prompt injection: news headlines are untrusted input. They go into a clearly delimited data field, the agents have no tools, and agent output cannot affect levels or direction — the worst an injected headline can do is cause a WAIT.
- Dependency hygiene: pinned versions with hashes (`uv` lockfile, `pnpm` lockfile), Dependabot/Renovate, image scanning (Trivy) in CI.
- Backups: nightly `pg_dump` (or pgBackRest) to off-VPS storage, with a restore test each month.

---

## 11. VPS resource requirements

Hostinger KVM2: 2 vCPU, 8 GB RAM, 100 GB NVMe (check the current plan). Coolify itself uses roughly 1–1.5 GB.

| Service | RAM (typical) | CPU | Notes |
|---|---|---|---|
| Coolify + Traefik | 1–1.5 GB | low | Already present |
| MT5 terminal (Wine) + gateway | 0.6–1.2 GB | spiky; moderate when 8 symbols are open | Largest unknown — measure in the spike |
| PostgreSQL + TimescaleDB | 1–2 GB | low–moderate | `shared_buffers` ~1 GB |
| Redis | 0.1–0.3 GB | low | Stream max length capped |
| FastAPI API + WebSocket | 0.2–0.4 GB | low | |
| Workers (ingestor, engines, tracker, agents, calendar) | 0.5–1 GB | moderate on bar closes | pandas/numpy |
| Next.js (standalone build) | 0.2–0.4 GB | low | Can also be a static export behind the API |
| **Total** | **~4–7 GB** | **~2 cores busy at peaks** | |

Assessment:
- **KVM2 is enough for development and the MVP** if it is not also running other heavy NAXAS workloads. Backtests and walk-forward jobs should run off-peak or on a separate machine (a laptop is fine), because they are CPU-bound.
- **Production recommendation: KVM4 (4 vCPU / 16 GB)**, or KVM2 plus moving the MT5 terminal to a small Windows VPS. Storage: about 30–60 GB in the first year with compression; 100 GB is adequate, monitor it.
- **No GPU** is needed for anything in this design. Local LLMs are excluded on this VPS (§4.2).

---

## 12. Estimated operational costs (monthly)

LLM cost model. Assumptions: analysts receive ~6k input tokens and return ~0.8k; the adjudicator receives ~10k and returns ~1.5k (reasoning tokens are billed as output, so these are padded). Prompt caching on the fixed prompt reduces input cost further but is ignored here to stay conservative.

| Tier | Analysts (×4) | Adjudicator | Cost per full run | 20 runs/day | 60 runs/day |
|---|---|---|---|---|---|
| Economy | Haiku 5.5 | Sonnet 5.5 | ≈ $0.04 | ≈ $25/mo | ≈ $70/mo |
| Balanced | Sonnet 5.5 | Opus 5.5 | ≈ $0.15 | ≈ $90/mo | ≈ $270/mo |
| Premium + shadow comparisons | Sonnet 5.5 + 2 shadow models | Opus 5.5 + 1 shadow | ≈ $0.38 | ≈ $230/mo | ≈ $680/mo |

How many runs to expect: 8 instruments × closed M15/H1/H4 bars produce ~400–700 deterministic evaluations per day, which are free. Only candidates that pass the risk gate reach the LLMs; we expect on the order of 10–40 per day. **Recommended start: Economy tier with a US$3/day hard cap**, move to Balanced once the AI layer shows measured value.

| Item | Monthly (USD) |
|---|---|
| Hostinger KVM2 (existing) / KVM4 upgrade | existing / ~+10–15 |
| Optional Windows VPS for MT5 | 0 / ~10–30 |
| LLM APIs | ~25–150 (tier and trigger rate) |
| Economic calendar / news | 0 (free sources) – ~50 (paid API) |
| Off-site backups (object storage) | ~1–5 |
| Exness data | 0 (included with the account) |
| **Total (typical)** | **~US$30–200** |

All prices are estimates to be confirmed with each vendor at purchase time.

---

## 13. Major technical risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | MT5 terminal under Wine is unstable on Linux | Medium | High | Spike first (Phase 2); Windows VPS fallback; watchdog and auto-restart; data backfill on reconnect |
| 2 | No real edge: signals lose after costs | **High** | High | Honest measurement from day one; deterministic baseline; walk-forward; costs included; dashboard shows negative results plainly |
| 3 | LLM look-ahead in backtests (models were trained on historical prices and news) | High if ignored | High | **LLM layer is never judged on historical backtests**; it is judged by forward testing only (or on data after the model's training cutoff) |
| 4 | LLM hallucinated numbers or reasons | Medium | Medium | Snapshot-only inputs; numeric grounding validator; LLM can only veto |
| 5 | Over-fitting during strategy research | High | High | Train / validate / holdout splits, walk-forward, limits on parameter searches, multiple-testing awareness (deflated Sharpe), minimum sample sizes before any claim |
| 6 | Data inconsistency (Exness vs Dukascopy, timezones, symbol suffixes) | Medium | Medium | `source` column, calibration, UTC everywhere, symbol map, validation and quarantine |
| 7 | Exness account or terminal change (symbols, specs, server) | Low–Medium | Medium | Daily spec sync with alerting |
| 8 | LLM cost overruns | Medium | Low–Medium | Event gating, cooldowns, daily hard cap, degrade to deterministic mode |
| 9 | Under-sized VPS shared with other NAXAS services | Medium | Medium | Resource limits per container; monitoring; KVM4 or split MT5 host |
| 10 | Economic calendar source unreliable (scraped/unofficial feeds) | Medium | Medium | Two sources with reconciliation; optional MT5 built-in calendar via a reviewed read-only MQL5 exporter |
| 11 | Users read the confluence score as a win probability | Medium | Medium | Label it a score; show observed results per score band with intervals |
| 12 | Scope creep (14 pages, 6 agents) delays a usable product | High | Medium | Strict phase gates; deterministic MVP first |

---

## 14. Roadmap — MVP to production

### 14.1 Phase order (revised for dependencies and risk)

Changes from the proposed order: the MT5 spike moves first because it is the riskiest unknown; storage comes before live processing because live processing writes into it; **signal tracking and a minimal dashboard come before the AI**, so the AI layer can be measured against a working baseline; the AI gateway and agents come after the deterministic signal engine.

| Phase | Deliverable | Exit criteria (must be tested, not assumed) |
|---|---|---|
| **1. Foundation** | Monorepo (`services/` Python, `apps/web` Next.js, `infra/`), Docker Compose for dev, Coolify config, CI (lint, type check, tests, **execution-code scan**), ADR folder, config and secrets handling | CI green; the execution scan fails on a planted `order_send` |
| **2. MT5 gateway spike → service** | Wine + Exness MT5 container, investor login, allowlisted gateway, ticks/bars to Redis, health heartbeat. Decision: Wine on VPS vs Windows VPS | 72 h unattended run on 8 symbols; reconnect after forced disconnect; a trade attempt with the investor login is rejected by the server (tested once, manually, on demo) |
| **3. Storage & history** | Timescale schema, Alembic, symbol map, history backfill from MT5, validation + quarantine, tick archive, Dukascopy importer (research only) | Bars match the MT5 chart for sampled periods; no duplicates; gaps reported |
| **4. Live processing** | Ingestor, tick validation, closed-bar sync per timeframe, forming candles for UI, gap backfill, data-health metrics | Live bars equal MT5 bars on every timeframe for 5 trading days |
| **5. Technical engine** | Indicators (EMA, RSI, MACD, ATR, Bollinger), swings, S/R, Fibonacci, candlestick patterns, multi-timeframe alignment, regime detection | Indicator values match TA-Lib reference within tolerance; property-based tests |
| **6. SMC engine** | Swings, BOS/CHoCH/MSS, order blocks, FVGs, liquidity pools and sweeps, inducement, premium/discount — with written, testable definitions | Golden-file tests on hand-labelled chart segments for each concept |
| **7. Calendar & events** | Economic calendar ingest (two sources), blackout windows, currency mapping, headline ingest | Events appear within minutes of publication; blackout windows applied in tests |
| **8. Signal engine + risk gate + tracker** | Setup rules, level computation (entry zone, SL, TP1–3), deterministic risk gate, dedup, expiry, invalidation, lifecycle state machine, MFE/MAE, cost model | Replay of recorded live data produces identical signals and outcomes (determinism test) |
| **9. Dashboard MVP** | Overview, Live Monitor, Pairs, Instrument detail with chart overlays (incl. Gold), Live Signals, Signal History, System Health; auth + TOTP; WebSocket | Works on a 375 px phone and desktop; lighthouse/accessibility pass |
| **→ MVP release** | Deterministic signals live, tracked and visible | Run for at least 4 weeks to collect a baseline |
| **10. AI gateway** | Three adapters, model registry, role assignment, fallback, budget caps, cost tracking, call logging, Model Manager page | Fallback works when the primary is forced to fail; costs match vendor invoices within 5% |
| **11. Multi-agent layer** | Snapshot contract, 4 analyst prompts + schemas, validator, adjudicator (veto only), AI Analysis / SMC / Fundamental pages, shadow mode | Validator rejects planted hallucinated numbers; every decision has a full trace |
| **12. Performance analytics** | Signal Performance page: expectancy (R, net), CIs, breakdowns, baseline vs AI-filtered A/B | Numbers reproduce from raw tables |
| **13. Backtesting & forward testing** | Event-driven backtester using the same engines, Exness spread model, slippage, commission, intrabar resolution, walk-forward, holdout, Backtesting page | Backtest of a recorded live period matches live outcomes |
| **14. Hardening & production** | Security review, load and soak tests, backups and restore drill, monitoring/alerts, resource limits, KVM4 or split deployment, documentation | Restore drill succeeds; 2-week soak without manual intervention |

Rough effort (one developer working with AI assistance; to be refined after Phase 2): Phases 1–9 (MVP) about 8–12 weeks; Phases 10–14 about 6–10 weeks more. The Phase 2 outcome is the largest source of uncertainty.

### 14.2 Proposed repository layout

```
naxas-forex-ai/
  apps/web/                 Next.js dashboard
  services/
    core/                   Python package: domain models, engines, signal logic (pure, tested)
    api/                    FastAPI (REST + WebSocket), read-only
    workers/                ingestor, event detector, signal tracker, calendar, agents
    mt5_gateway/            runs under Wine; allowlisted MT5 access
    ai_gateway/             provider adapters, registry, cost, logging
    backtest/               runner, walk-forward, reports
  infra/                    docker, coolify, migrations
  docs/architecture/        this assessment + ADRs
  tests/                    cross-service and security tests
```

---

## 15. Final architecture decision

1. **Custom build** on Python 3.12/FastAPI, PostgreSQL+TimescaleDB, Redis, Next.js/TypeScript, Lightweight Charts, Docker on Coolify.
2. **Exness MT5 via the official Python package**, in an isolated gateway container running the terminal under Wine, logged in with the **investor password**, with an allowlisted wrapper. Windows VPS as the fallback.
3. **Deterministic engines** compute all numbers; **LLM agents interpret** a validated snapshot; the **adjudicator can only veto**; the **risk gate is code**.
4. **Custom AI gateway** with three protocol adapters, per-role models, cross-vendor fallback, cost caps and shadow comparisons.
5. **Measure before believing:** deterministic MVP with outcome tracking ships first; the AI layer must beat it in forward testing; the LLM is never evaluated on historical backtests.
6. **Read-only by construction** at eight layers, starting with the broker itself.

### Prioritised implementation plan

1. Phase 1 foundation with the CI execution-code scan.
2. **Phase 2 MT5 spike** — the go/no-go for Wine on the VPS.
3. Phases 3–4: storage, history and live processing; start recording ticks immediately.
4. Phases 5–6: technical and SMC engines with golden tests.
5. Phases 7–8: calendar, signal engine, risk gate, tracker.
6. Phase 9: dashboard MVP → **MVP release** and baseline collection.
7. Phases 10–12: AI gateway, agents, performance A/B.
8. Phases 13–14: backtesting/walk-forward, hardening, production.

### Decisions needed from the owner before coding

1. **Approve the architecture** (custom build, deterministic core, veto-only AI).
2. **MT5 host:** try Wine on the Hostinger VPS first (recommended), or go directly to a Windows VPS?
3. **Which Exness account type** should be the price source (Standard / Pro / Raw / Zero)? Its **investor password** will be needed in Phase 2 (entered as a secret in Coolify, never in chat or Git).
4. **LLM budget:** start on the Economy tier with a US$3/day cap?
5. **VPS:** is the KVM2 dedicated to this project, or shared with other NAXAS services? (Decides whether to plan for KVM4 now.)
6. **Repository host:** this GitHub repository as the main one, with GitLab as a mirror, or the reverse?

---

*This platform produces analysis, not financial advice. It never executes trades. All trading decisions and their consequences remain with the user.*
