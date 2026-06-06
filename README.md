# Crypto Signals v3

A modular signal-and-execution engine for crypto perpetual futures. Independent strategies each watch a different market setup, push signals to dedicated Telegram channels, and optionally open positions on the exchange behind a deliberate kill-switch ladder.

> Built as a research playground, not a product. Every strategy is calibrated against historical data, instrumented with end-to-end logging, and gated behind feature flags before any real money moves. Retired strategies stay in the tree with a documented reason they were dropped.

---

## How it works

### Runtime model

The whole system is **one `asyncio` process on one host** (`main.py`). On startup it:

1. Builds a Telegram bot (aiogram) and a set of **notifier adapters** — one per channel (private signals, public analytics, per-strategy channels).
2. Launches each active strategy as an independent background task: `asyncio.create_task(monitor.start(...))`.
3. Starts polling Telegram for admin commands (`/status`, `/watchlist`, …).

There is no message queue, no Redis, no ORM, no cross-process coordination. Strategies don't talk to each other. Adding one is a new module plus a single registration line in `main.py`.

```mermaid
flowchart TD
    M["<b>main.py</b><br/>aiogram bot · notifier adapters · admin command handlers"]
    M -->|asyncio.create_task| S["<b>Sawtooth</b><br/>pump runner · LIVE"]
    M -->|asyncio.create_task| W["<b>WhaleRadar</b><br/>analytics"]
    M -->|asyncio.create_task| T["<b>Trend Swing</b><br/>swing forward-test"]
    M -. disabled, kept with reasons .-> R["retired modules"]
    S --> O["each active strategy owns its own:<br/>SQLite db · Telegram channel · API keys"]
    W --> O
    T --> O

    classDef retired fill:#2b2b2b,stroke:#555,color:#888;
    class R retired;
```

### The canonical strategy loop

Every execution-capable strategy is the same shape — a self-contained loop that runs on its own cadence:

```mermaid
flowchart TD
    A["scan market data<br/>(REST klines · strategy timeframe)"] --> B{"setup<br/>detected?"}
    B -->|no| Z
    B -->|yes| C["write trade row · SQLite"]
    C --> D["notify Telegram"]
    D --> E{"execution<br/>ladder?"}
    E -->|OFF| F["log only"]
    E -->|DRY / LIVE| G["place entry → attach SL/TP"]
    F --> H["manage open positions<br/>(poll exchange / klines,<br/>resolve on SL/TP, book result)"]
    G --> H
    H --> Z["sleep to next tick"]
    Z --> A
```

Detection always runs. Whether anything reaches the exchange depends on the **kill-switch ladder** (below). Position management resolves trades — on the exchange the broker fills the resting SL/TP; in detection/dry mode a virtual layer resolves against klines.

### Data flow & isolation

- **One SQLite database per strategy** (`data/<strategy>.db`). No cross-strategy reads. Schema migrations live next to each strategy and run on `init()`, so a component can be dropped, rebuilt, or replaced in isolation.
- **One Telegram channel per audience.** Signals, order status, and public analytics never share a feed.
- **Market data** is pulled per-strategy via async HTTP from the exchange's public kline API (no key needed for detection). Only the execution path uses authenticated keys.

---

## Active strategies

| Strategy | Channel | Timeframe | Execution | Idea |
|---|---|---|---|---|
| **Sawtooth** | private | hourly detect → intra-day entry | **LIVE** (Bybit) | Pivot-based detection of significant directional moves; second-leg structural entry with dynamic R-multiple exits |
| **WhaleRadar** | public (`@WhaleRadarData`) | 4H + continuous | none (analytics) | Volume z-score anomalies, open-interest movers, liquidation cascades |
| **Trend Swing** | dedicated | multi-timeframe | forward-test (ladder) | Volatility-compression breakout gated by a standing long-term trend filter; ATR stop, fixed R-multiple target |

### Sawtooth — the live strategy

Pivot-based detection runs on the higher timeframe; a faster intra-day loop watches each candidate for a confirmed structural break and enters on the second leg. Exits are dynamic R-multiple targets calibrated to setup characteristics, no trailing. The mechanic has been hardened by live experience — multiple structural-quality and regime-aware gates added incrementally as forward-testing surfaced failure modes (false breakouts, stop-hunt SLs, regime drift mid-trade). Runs a dual-account execution (parallel branches with different fill mechanics) on Bybit USDT perpetuals for honest A/B accounting.

### Trend Swing — the newest, in forward-test

A faithful automation of a TradingView indicator validated by hand across multiple regimes (crypto majors + Russian blue chips). The setup: a volatility-compression breakout, taken only when price is on the correct side of a long-term trend filter (a standing filter, *not* a fresh cross). ATR-anchored stop, fixed R-multiple targets per side (asymmetric — longs aim higher than shorts). A small portfolio of liquid symbols across per-tier timeframes, one position per symbol, fixed small notional on a **separate exchange account**. It exists to answer the one question a backtest cannot: do live fills match the theoretical R-distance? (`sl_slippage_r` is logged per trade for exactly this.) Currently sits at the bottom of the kill-switch ladder, emitting detection signals only.

---

## Execution layer & kill-switch ladder

A strategy can either just send signals or open real positions. Real trading is gated by a three-step ladder, per strategy, via env flags:

```
OFF   →   no exchange client created at all (default)        — detection + Telegram only
DRY   →   client created, balance pre-flight checked,        — mutating ops logged, not sent
          virtual fills tracked, but NO real orders
LIVE  →   real orders, resting SL/TP on the exchange
```

A new strategy spends its first days in `OFF`/`DRY` — every order it *would* have placed is logged and compared against the indicator/signal before the flag flips to `LIVE`.

Principles enforced in the live path:

- **Sim-parity** — the live risk manager only enforces constraints that also exist in the historical simulator (exchange balance, per-symbol duplicate guard, manual emergency kill). Any extra guard would silently make live diverge from the calibration.
- **Pre-flight check** — every execution-enabled strategy verifies the exchange connection on startup and falls back to Telegram-only on failure rather than crashing the loop.
- **SL before TP** — the stop is placed first (critical), the target second (recoverable), so a partial failure never leaves a naked position.
- **Wick-aware resolution** — the position manager checks both the live and just-closed candles, so an intra-bar wick that touched SL/TP between scans isn't missed.

Shared execution code lives in `execution/` (`binance_client.py` — a Bybit/ccxt linear-perp wrapper despite the legacy name; `executor.py`; `risk_manager.py`). Each strategy passes its own API keys, so accounts stay isolated.

---

## Repo layout

```
main.py                  entry point — bot, notifiers, task launch
config.py                channels, paths, shared env
execution/               shared exchange client, executor, risk manager, kill-switches
monitors/
  sawtooth/              LIVE pump runner (monitor, entry, storage, detector, regime)
  whale_radar/           public volume/OI/liquidation analytics
  trend_swing/           swing strategy forward-test (constants, indicators, storage, monitor)
  <retired>/             market_pulse, momentum_pullback, trend_cross_5m, hot_pulse,
                         sweep_reclaim, pulse_5m, yana_trend — disabled, kept with reasons
scripts/                 one-off research, sims, backfills, runners
data/                    one SQLite db per strategy
CHANGELOG.md             dated, reasoned record of every meaningful change
```

A typical strategy module is `constants.py` (documented, calibrated parameters) + `storage.py` (SQLite + migrations) + a `scanner.py`/`monitor.py` (the loop) + `formatter.py` (Telegram messages).

---

## Engineering principles

**Documented calibration.** Every meaningful constant carries a comment with the sweep that picked it (sample size, sum PnL, drawdown). When a value changes, the old one is preserved as a comment and the rationale goes in `CHANGELOG.md`. Easy to see why each number is what it is — and to roll back.

**Failure receipts.** Retired strategies stay in the tree, disabled, with the reason (e.g. a 15-minute engine pulled after a week showed 26.7% WR / −78% net; a sweep-reclaim trader pulled at 0/8). Mistaken claims get explicit corrections as new entries, not silent edits.

**Regime honesty.** Edges are weighed against the sample they were measured in. Example: Trend Swing's short side looks strong, but that's flattered by a ~6-month bear and is *not* multi-regime validated — so shorts collect forward data but carry a written caveat before going live, while the long side (validated across ~7 years of klines) does not.

**Forward test is the only honest gate.** Simulations give direction, not magnitude; tight-TP/wide-SL edges especially inflate in bar-by-bar replays. Big sim claims are chart-validated on named trades, then proven (or killed) by live forward data.

---

## Tech stack

- Python 3.11+, fully `asyncio`
- Telegram bot via aiogram; async HTTP (aiohttp) for exchange REST, WebSocket for liquidation streams
- SQLite (one db per strategy) via `aiosqlite`
- `ccxt` for the authenticated exchange client (Bybit USDT perpetuals)
- Single-process, single-host, file-backed — no ORM, queue, or Redis

## Running

```bash
pip install -r requirements.txt
# configure .env: TG_TOKEN, channel IDs, and per-strategy BYBIT_* keys + kill-switch flags
python main.py
```

Each strategy self-gates: it starts only if its channel/keys are present, and stays at `OFF` on the execution ladder until explicitly promoted.

---

## Disclaimer

Research project, not financial advice, not production-grade trading software. The author runs small live positions to surface real-world issues (latency, fills, slippage, partial fills) that no simulator catches. Long-term net performance after realistic fees and slippage is the open question this project tries to answer — short-window results vary heavily by market regime and should not be extrapolated. Strategy specifics are deliberately abstracted in this document; tuning a real, sustainable edge takes more than reading a description.

If anything here is worth borrowing, it's the **infrastructure** — the kill-switch ladder, sim-parity discipline, wick-aware execution, per-strategy isolation, and calibration/regime honesty — not the specific strategies.
