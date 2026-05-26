# Agent Zero — Product Requirements Document

> **Version**: 0.1.0 (Living Document)
> **Last Updated**: 2026-04-30
> **Author**: Algo Traders Club
> **Status**: Draft → In Development
> **License**: MIT

---

## 1. Vision

### 1.1 One-Liner

Agent Zero is a deliberately tiny Hyperliquid trading agent — **one Python file, one strategy file, two dependencies, ~200 lines total** — designed to be cloned, configured, run, and **read in a single sitting**.

### 1.2 The Problem It Solves

Most "starter" trading agents aren't starter at all. They ship with web servers, CLI frameworks, plugin systems, deployment configs, observability stacks, and abstract base classes — _before_ the user has executed a single trade. The cognitive overhead drowns the lesson.

Agent Zero strips trading down to its essential concepts: **fetch market data, compute a signal, check a risk gate, log to a database, repeat.** That's it. If a developer can't read every line of Agent Zero in 30 minutes, we've failed.

### 1.3 The "Aha" Moment

A developer clones the repo, sets two environment variables, runs `python agent_zero.py`, and within 60 seconds sees a dry-run trade execute against Hyperliquid testnet — with full visibility into the signal that triggered it, the risk check that approved it, and the SQLite row that recorded it. They then open `agent_zero.py`, read the entire file, and understand exactly what just happened.

That moment converts a curious developer into an operator.

### 1.4 Design Principles

1. **Readable in one sitting.** The entire codebase fits in a single browser tab. No file in the project exceeds 250 lines. If a feature requires more, it doesn't belong in Agent Zero — it belongs in the Hyperliquid Operator.
2. **No magic.** No metaclasses, no decorators that hide behavior, no plugin auto-discovery, no `__init_subclass__` cleverness. If you can't trace what a function does by reading it top to bottom, it's wrong.
3. **Synchronous by default.** No `async/await`. Synchronous code is slower but vastly easier to reason about — and Agent Zero's loop runs every 60 seconds, so async buys nothing.
4. **Dry-run is the default.** `DRY_RUN=true` ships in `.env.example`. The agent must _do everything_ — generate signals, check risk, log to SQLite — but never submit a real order until the user explicitly opts in.
5. **Testnet first.** Agent Zero defaults to Hyperliquid testnet. Mainnet is a deliberate, separate flag.
6. **One strategy, one file.** No strategy registry, no abstract base class, no plugin loader. A function in `strategy.py`. Want a new strategy? Edit the function. Want two strategies? Fork the project.
7. **Fail loud, fail early.** Exceptions propagate. No silent retries, no fallback paths. The user needs to see when something breaks.

### 1.5 What Agent Zero Is NOT

This list is as important as anything else in this document. **Each absence is a deliberate design choice**, not a missing feature.

- **Not a framework.** It's a working agent. Fork it, modify it, throw it away.
- **Not a production trading system.** It runs on your laptop, in dry-run, against testnet. Going to mainnet with real capital is a deliberate next step, not an accident.
- **Not async.** Synchronous CCXT calls. Reads top-to-bottom like a recipe.
- **No web server.** No FastAPI. No HTTP endpoints. No `/health` route.
- **No CLI framework.** No Typer, no Click, no argparse subcommands. Just `python agent_zero.py`.
- **No multiple strategies.** One function. One strategy. If you want more, that's the Hyperliquid Operator.
- **No emergency tooling.** No `close-all`, no kill switch, no panic button. You stop it with Ctrl+C and close positions manually if needed. (This is the single most important reason to start in dry-run.)
- **No drawdown tracking, no daily loss limits, no peak-equity state machine.** Just a position-size cap and dry-run default. The full risk manager lives in the Hyperliquid Operator.
- **No agent integration files.** No `CLAUDE.md`, no `SKILL.md`, no MCP server. Agent Zero is for humans reading code.
- **No deployment story.** Run it on your laptop. Cloud deployment is a Hyperliquid Operator concern.
- **No backtesting.** Use a dedicated tool.

If any of these absences becomes a real pain point during your first 10 hours with Agent Zero, **that's the signal to graduate to the Hyperliquid Operator** — not to add features to Agent Zero.

---

## 2. Architecture

```
┌──────────────────────────────────────────────────────────┐
│                       YOU (laptop)                        │
│                                                          │
│   $ python agent_zero.py                                 │
│                                                          │
└─────────────────────────┬────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│                      AGENT ZERO                          │
│                                                          │
│   while True:                                            │
│       candles  = exchange.fetch_ohlcv(...)   ──┐         │
│       signal   = strategy(candles)             │         │
│       approved = risk_check(signal, balance)   │         │
│       if approved and signal.type != HOLD:     │         │
│           order = exchange.create_order(...) ──┤         │
│       log_to_sqlite(signal, order)             │         │
│       sleep(60)                                │         │
│                                                │         │
└────────────────────────────────────────────────┼─────────┘
                                                 │
                                                 ▼
                                    ┌────────────────────┐
                                    │   Hyperliquid      │
                                    │   (testnet by      │
                                    │   default, via     │
                                    │   CCXT)            │
                                    └────────────────────┘
```

That's the entire system. The loop is the program.

---

## 3. Technology Stack

| Technology        | Version | Why                                                                                           |
| ----------------- | ------- | --------------------------------------------------------------------------------------------- |
| **Python**        | 3.10+   | Modern enough for type hints + match statements; available everywhere.                        |
| **CCXT**          | 4.4+    | Unified exchange API. Mature Hyperliquid integration.                                         |
| **python-dotenv** | 1.0+    | Load `.env` into environment. ~50 lines of code, no surprises.                                |
| **coincurve**     | 20.0+   | CCXT auto-detects this for ECDSA signing. ~900x faster than fallback. Required, not optional. |
| **orjson**        | 3.10+   | CCXT auto-detects this for JSON parsing. Required, not optional.                              |
| **sqlite3**       | stdlib  | Built into Python. Zero install. Single file.                                                 |

**Total dependency count: 4** (CCXT, dotenv, coincurve, orjson). Everything else is standard library.

No FastAPI. No Pydantic. No Typer. No Rich. No async runtime. No ORM. No structured logging library. The standard library `logging` module is enough.

---

## 4. Project Structure

```
agent-zero/
├── agent_zero.py           # The entire agent (~150 lines)
├── strategy.py             # The strategy function (~40 lines)
├── pyproject.toml          # Dependencies and project metadata
├── .env.example            # Configuration template
├── .gitignore              # Excludes .env and data/
├── README.md               # Quick-start guide
├── LICENSE                 # MIT
└── data/                   # SQLite lives here (gitignored)
    └── agent_zero.db
```

**Eight files. Two of them are code.** That's it. No `app/`, no `core/`, no `tests/` directory in the v0.1 release (tests come in v0.2 once the API surface stabilizes).

---

## 5. The Code

### 5.1 `agent_zero.py` — The Whole Agent

The structure of the main file. **This is reference pseudocode** — the actual implementation will be in the repo and may differ in small ways.

```python
"""
Agent Zero — the simplest possible Hyperliquid trading agent.
Reads .env, runs a strategy on a loop, logs to SQLite. That's it.
"""
import os
import sqlite3
import time
import logging
from dataclasses import dataclass
from datetime import datetime
from enum import Enum

import ccxt
from dotenv import load_dotenv

from strategy import generate_signal, REQUIRED_CANDLES, TIMEFRAME

# ─── Setup ───────────────────────────────────────────────────────────
load_dotenv()
logging.basicConfig(level=logging.INFO, format="%(asctime)s  %(message)s")
log = logging.getLogger("agent_zero")

WALLET_ADDRESS = os.environ["WALLET_ADDRESS"]
PRIVATE_KEY    = os.environ["PRIVATE_KEY"]
SYMBOL         = os.getenv("SYMBOL", "BTC/USDC:USDC")
DRY_RUN        = os.getenv("DRY_RUN", "true").lower() == "true"
TESTNET        = os.getenv("TESTNET", "true").lower() == "true"
LOOP_SECONDS   = int(os.getenv("LOOP_SECONDS", "60"))
MAX_POSITION_USD = float(os.getenv("MAX_POSITION_USD", "100"))
DB_PATH        = os.getenv("DB_PATH", "data/agent_zero.db")

# ─── Data model ──────────────────────────────────────────────────────
class SignalType(str, Enum):
    BUY = "buy"; SELL = "sell"; HOLD = "hold"

@dataclass
class Signal:
    type: SignalType
    strength: float    # 0.0 – 1.0
    reason: str

# ─── Database ────────────────────────────────────────────────────────
def init_db():
    os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)
    conn = sqlite3.connect(DB_PATH)
    conn.executescript("""
        CREATE TABLE IF NOT EXISTS signals (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            symbol TEXT, type TEXT, strength REAL, reason TEXT,
            risk_approved INTEGER, risk_reason TEXT,
            executed INTEGER DEFAULT 0,
            created_at TEXT DEFAULT (datetime('now'))
        );
        CREATE TABLE IF NOT EXISTS trades (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            symbol TEXT, side TEXT, size REAL, price REAL,
            is_dry_run INTEGER,
            created_at TEXT DEFAULT (datetime('now'))
        );
    """)
    conn.commit()
    return conn

# ─── Risk ────────────────────────────────────────────────────────────
def risk_check(signal: Signal, price: float, size: float) -> tuple[bool, str]:
    notional = price * size
    if notional > MAX_POSITION_USD:
        return False, f"notional ${notional:.2f} > max ${MAX_POSITION_USD}"
    return True, "approved"

# ─── Exchange ────────────────────────────────────────────────────────
def make_exchange():
    ex = ccxt.hyperliquid({
        "walletAddress": WALLET_ADDRESS,
        "privateKey": PRIVATE_KEY,
        "enableRateLimit": True,
        "options": {"defaultType": "swap"},
    })
    if TESTNET:
        ex.set_sandbox_mode(True)
    return ex

# ─── Main loop ───────────────────────────────────────────────────────
def main():
    log.info(f"Agent Zero starting · symbol={SYMBOL} · dry_run={DRY_RUN} · testnet={TESTNET}")
    conn = init_db()
    ex = make_exchange()

    # Fail fast: confirm we can talk to the exchange and have keys set up
    balance = ex.fetch_balance().get("USDC", {}).get("free", 0.0)
    log.info(f"USDC balance: {balance:.2f}")

    size = 0.001  # tiny default — override via strategy or env in your fork

    while True:
        try:
            since = int((time.time() - REQUIRED_CANDLES * 60) * 1000)
            candles = ex.fetch_ohlcv(SYMBOL, TIMEFRAME, since=since,
                                     limit=REQUIRED_CANDLES)
            signal = generate_signal(candles)

            price = candles[-1][4]  # last close
            approved, reason = risk_check(signal, price, size)

            log.info(f"{signal.type.value.upper()}  "
                     f"strength={signal.strength:.2f}  "
                     f"reason={signal.reason}  risk={reason}")

            executed = 0
            if approved and signal.type != SignalType.HOLD:
                if DRY_RUN:
                    log.info(f"[DRY RUN] would {signal.type.value} {size} {SYMBOL} @ ~{price:.2f}")
                else:
                    side = "buy" if signal.type == SignalType.BUY else "sell"
                    px = ex.price_to_precision(SYMBOL, price)
                    order = ex.create_order(SYMBOL, "limit", side, size, float(px))
                    log.info(f"submitted: {order['id']}")
                    conn.execute(
                        "INSERT INTO trades (symbol, side, size, price, is_dry_run) "
                        "VALUES (?, ?, ?, ?, ?)",
                        (SYMBOL, side, size, float(px), 0))
                executed = 1

            conn.execute(
                "INSERT INTO signals (symbol, type, strength, reason, "
                "risk_approved, risk_reason, executed) VALUES (?, ?, ?, ?, ?, ?, ?)",
                (SYMBOL, signal.type.value, signal.strength, signal.reason,
                 int(approved), reason, executed))
            conn.commit()

        except Exception as e:
            log.exception(f"loop error: {e}")
            # Fail loud: don't swallow. Sleep and try again.

        time.sleep(LOOP_SECONDS)

if __name__ == "__main__":
    main()
```

That is the _whole agent._ Roughly 100 lines of substantive code.

### 5.2 `strategy.py` — The One Strategy

```python
"""SMA-20 crossover. The reference strategy. Forks welcome."""
from agent_zero import Signal, SignalType  # circular-ish but fine for v0.1

REQUIRED_CANDLES = 21
TIMEFRAME        = "1m"

def generate_signal(candles: list) -> Signal:
    """candles = [[ts, open, high, low, close, volume], ...] oldest-first."""
    closes = [c[4] for c in candles]
    sma = sum(closes[-20:]) / 20
    prev_sma = sum(closes[-21:-1]) / 20

    curr, prev = closes[-1], closes[-2]
    crossed_up   = curr > sma and prev <= prev_sma
    crossed_down = curr < sma and prev >= prev_sma

    if crossed_up:
        spread = (curr - sma) / sma
        return Signal(SignalType.BUY,  min(spread * 10, 1.0),
                      f"price crossed above SMA-20 ({curr:.2f} > {sma:.2f})")
    if crossed_down:
        spread = (sma - curr) / sma
        return Signal(SignalType.SELL, min(spread * 10, 1.0),
                      f"price crossed below SMA-20 ({curr:.2f} < {sma:.2f})")
    return Signal(SignalType.HOLD, 0.0, "no crossover")
```

40 lines. The strategy is a pure function from candles to signal. **No state, no class, no inheritance.** A new strategy is a new function.

---

## 6. Configuration

`.env.example` — every setting Agent Zero understands:

```bash
# ═══ EXCHANGE (required) ═══
WALLET_ADDRESS=0x...               # Your Hyperliquid main wallet (holds funds)
PRIVATE_KEY=0x...                  # API wallet private key — NEVER your main wallet's key

# ═══ TRADING ═══
SYMBOL=BTC/USDC:USDC               # Default trading pair
LOOP_SECONDS=60                    # Seconds between loop ticks
MAX_POSITION_USD=100               # Single risk parameter — keep it small while learning

# ═══ SAFETY (defaults are deliberately conservative) ═══
DRY_RUN=true                       # Paper trading. Flip to false ONLY when you're ready.
TESTNET=true                       # Hyperliquid testnet. Flip to false for mainnet.

# ═══ DATABASE ═══
DB_PATH=data/agent_zero.db
```

**Eight settings. Six of them have sensible defaults.** A new user only needs to fill in `WALLET_ADDRESS` and `PRIVATE_KEY` to be running.

### 6.1 The Two Safety Switches

`DRY_RUN` and `TESTNET` are independent on purpose. Their combinations:

| `TESTNET` | `DRY_RUN` | Behavior                                                                        |
| --------- | --------- | ------------------------------------------------------------------------------- |
| `true`    | `true`    | **Default.** Loop runs, signals generated, nothing submitted, nothing on chain. |
| `true`    | `false`   | Real orders on testnet. Free fake money. **Use this to validate end-to-end.**   |
| `false`   | `true`    | Loop runs against mainnet data, but no orders. Useful for shadow-trading.       |
| `false`   | `false`   | **Real money on mainnet.** Earn the right to flip both flags.                   |

---

## 7. Database

Two tables. That's it.

```sql
CREATE TABLE signals (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    symbol TEXT,
    type TEXT,                 -- buy | sell | hold
    strength REAL,             -- 0.0–1.0
    reason TEXT,
    risk_approved INTEGER,     -- 0 | 1
    risk_reason TEXT,
    executed INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE trades (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    symbol TEXT,
    side TEXT,                 -- buy | sell
    size REAL,
    price REAL,
    is_dry_run INTEGER,
    created_at TEXT DEFAULT (datetime('now'))
);
```

No `bot_state`, no `peak_equity`, no `daily_pnl_reset_date`. Agent Zero doesn't have crash recovery — when it dies, you restart it. The `signals` table is the audit log; the `trades` table is the receipt book.

Querying it is just SQL:

```bash
$ sqlite3 data/agent_zero.db
sqlite> SELECT type, COUNT(*) FROM signals GROUP BY type;
sqlite> SELECT * FROM trades ORDER BY id DESC LIMIT 5;
sqlite> SELECT * FROM signals WHERE risk_approved = 0;   -- why we didn't trade
```

---

## 8. Risk Management

A single function. A single check. **The position-size cap, plus the `DRY_RUN` default, are the entire risk story.**

```python
def risk_check(signal, price, size) -> tuple[bool, str]:
    notional = price * size
    if notional > MAX_POSITION_USD:
        return False, f"notional ${notional:.2f} > max ${MAX_POSITION_USD}"
    return True, "approved"
```

**Why this is enough for Agent Zero:**

- The `MAX_POSITION_USD` default is `$100`. Even a 100% loss is recoverable while you're learning.
- `DRY_RUN=true` is the actual primary defense — every trade is paper until you change one variable.
- `TESTNET=true` is the secondary defense — even if you flip `DRY_RUN`, you're on free fake money until you change a second variable.
- Position-size cap catches the most common bug: a strategy that asks for a way-too-large size due to a math error.

**Why this is not enough for real money:** No drawdown circuit breaker. No daily loss limit. No max open positions. No correlation checks. **That's why graduating to the Hyperliquid Operator exists.**

---

## 9. Hyperliquid Gotchas (The Short Version)

These come from the broader Operator project. Agent Zero handles them; you should know them anyway.

1. **`coincurve` is required.** Without it, every API call takes ~45 ms for ECDSA signing. With it: < 0.05 ms. CCXT auto-detects.
2. **Symbol format is `BTC/USDC:USDC`.** Base/Quote:Settlement. All perps settle in USDC.
3. **`fetch_ohlcv` without `since` is slow.** It defaults to `startTime=0` (the dawn of time) and takes ~3 seconds. Always pass `since`. Agent Zero does.
4. **Price precision is 5 significant figures.** Use `exchange.price_to_precision(symbol, price)` before submitting orders. Agent Zero does.
5. **No native market orders.** CCXT simulates market orders as 5% slippage limit orders. Agent Zero uses limit orders explicitly.
6. **API wallets expire after 180 days.** Set a calendar reminder. They can trade but can never withdraw — that's the entire point of using them.

---

## 10. Quick Start

```bash
# 1. Clone
git clone https://github.com/algo-traders-club/agent-zero.git
cd agent-zero

# 2. Install (UV is recommended; pip works too)
uv sync     # or: pip install -e .

# 3. Get a Hyperliquid testnet API wallet
#    → https://app.hyperliquid-testnet.xyz/API
#    → Generate API wallet, save the private key

# 4. Configure
cp .env.example .env
# Edit .env: paste your WALLET_ADDRESS and PRIVATE_KEY

# 5. Run
uv run python agent_zero.py
```

Within 60 seconds you'll see your first signal logged. Watch it for a few minutes. Then open `agent_zero.py` and read the whole file.

---

## 11. Graduation Path → Hyperliquid Operator

When does Agent Zero stop being enough? When you find yourself wanting any of these:

| You want to...                                | Graduate to the Operator because it has...                           |
| --------------------------------------------- | -------------------------------------------------------------------- |
| Run multiple strategies and swap between them | A real strategy registry with `@register` decorator and hot-swap     |
| Stop trading after losing X% in a day         | Daily loss limit, drawdown circuit breaker, peak-equity tracking     |
| Run on a server you can SSH into              | Cloud deployment guide (DigitalOcean), Docker, `render.yaml`         |
| Have an AI agent operate it for you           | `CLAUDE.md` + `SKILL.md` files, structured CLI with `--json` flags   |
| Query bot status from another tool            | FastAPI server with `/health`, `/status`, `/positions`, `/trades`    |
| Recover from crashes without losing state     | `bot_state` table with `peak_equity`, `is_running`, `last_heartbeat` |
| Hit an emergency kill switch from your phone  | `hype trade close-all --yes` via Claude Code over SSH                |

**Agent Zero teaches the verbs (fetch, compute, gate, log, repeat). The Hyperliquid Operator is what those verbs look like at production scale.**

The graduation isn't a rewrite — the concepts transfer 1:1. Same CCXT call patterns. Same SQLite philosophy. Same dry-run-first discipline. The Operator just adds the layers Agent Zero deliberately omitted.

---

## 12. Success Metrics

For Agent Zero to succeed:

| Metric                                                                     | Target                              |
| -------------------------------------------------------------------------- | ----------------------------------- |
| Time from `git clone` to first dry-run signal logged                       | < 10 minutes                        |
| Total lines of Python (excluding comments / blank lines)                   | < 200                               |
| Number of dependencies                                                     | ≤ 4                                 |
| Number of files a reader must understand                                   | 2 (`agent_zero.py` + `strategy.py`) |
| Time for a competent Python dev to read and understand the entire codebase | < 30 minutes                        |
| Steps to add a new strategy                                                | Edit one function in `strategy.py`  |
| External services required to run                                          | 1 (Hyperliquid; testnet by default) |

If any of these targets drift in a future version, that version is no longer Agent Zero.

---

## 13. Versioning Philosophy

Agent Zero's `0.x` releases will refine the existing surface. **`0.x` will never add a feature** — only correct bugs, improve clarity, or update for upstream CCXT/Hyperliquid changes.

A `1.0` release means we've held the line on simplicity through real community use. If we feel pressure to add a CLI framework, web server, or plugin system, that pressure is the signal to point users at the Hyperliquid Operator — **not to rebuild Agent Zero into a smaller version of the Operator.**

The whole point of Agent Zero is what it doesn't have.

---

## Appendix A — File Listing (v0.1.0 target)

| File             | Purpose                                  | Approx. lines |
| ---------------- | ---------------------------------------- | ------------- |
| `agent_zero.py`  | The agent                                | ~150          |
| `strategy.py`    | The strategy function                    | ~40           |
| `pyproject.toml` | Project metadata                         | ~20           |
| `.env.example`   | Configuration template                   | ~15           |
| `.gitignore`     | Excludes `.env`, `data/`, `__pycache__/` | ~10           |
| `README.md`      | Quick-start, what-it-is, what-it-isn't   | ~150          |
| `LICENSE`        | MIT                                      | —             |

**Total Python: ~190 lines.** Total project files a reader needs to open to understand the system: 2.

---

## Appendix B — `pyproject.toml`

```toml
[project]
name = "agent-zero"
version = "0.1.0"
description = "The simplest possible Hyperliquid trading agent — by Algo Traders Club"
requires-python = ">=3.10"
license = { text = "MIT" }
dependencies = [
    "ccxt>=4.4.0",
    "python-dotenv>=1.0.0",
    "coincurve>=20.0.0",   # CCXT auto-detects; ~900x faster ECDSA signing
    "orjson>=3.10.0",      # CCXT auto-detects; faster JSON parsing
]

[tool.uv]
package = false
```

That's the whole build config.

---

## Appendix C — Changelog

| Version | Date       | Notes                                                                      |
| ------- | ---------- | -------------------------------------------------------------------------- |
| 0.1.0   | 2026-04-30 | Initial PRD. Architecture, code reference, configuration, graduation path. |

---

_Agent Zero is open source under the MIT license. Built by the [Algo Traders Club](https://www.algotradersclub.com) community._

_"The whole point of Agent Zero is what it doesn't have."_
