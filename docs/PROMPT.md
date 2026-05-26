# Claude Code Prompt — Build Agent Zero from the PRD

> **How to use this:**
>
> 1. Clone or use the [Agent Zero template](https://github.com/algo-traders-club/agent-zero) — PRD and prompt already live in `docs/`.
> 2. Read [`docs/AGENT.md`](AGENT.md) for tool-specific setup (Cursor, Claude Code, etc.).
> 3. Open Claude Code in the repo: `cd agent-zero && claude`
> 4. In Claude Code, type: `read docs/PROMPT.md and follow it exactly`
>
> Claude Code will read both `docs/PRD.md` and this file, summarize what it understands, and walk you through the build. Your job is to verify each step and provide your Hyperliquid keys when prompted.

---

You are helping me build **Agent Zero** — the simplest possible Hyperliquid trading agent — from scratch. The complete specification is in `docs/PRD.md`. **That document is canonical.** Everything you build must trace back to it. If something is ambiguous or missing in the PRD, **stop and ask me before inventing an answer.**

Before writing any code, do these three things in order:

1. **Read `docs/PRD.md` in full.**
2. **Summarize it back to me in 5-7 bullets.** I want to know you understood the philosophy, not just the file structure. Specifically address: what Agent Zero deliberately omits, why dry-run + testnet defaults exist, and what "graduation to the Hyperliquid Operator" means.
3. **Confirm my system is ready.** Run: `python --version` (need 3.10+), `uv --version` (install via `curl -LsSf https://astral.sh/uv/install.sh | sh` if missing), and `git --version`. If any are missing or wrong, surface that and stop.

Once I confirm your summary is accurate, proceed to the build phases below.

---

## The Discipline (Read This Twice)

Agent Zero's value is in what it **doesn't** have. Your natural instinct as a coding agent will be to add structure, abstractions, tests, async, type wrappers, helper modules, and "best practices." **Resist all of that.** Specifically:

- ❌ **No async.** The PRD specifies synchronous CCXT calls. Do not introduce `async/await`, `aiohttp`, `aiosqlite`, or any async runtime.
- ❌ **No web framework.** No FastAPI. No Flask. No HTTP endpoints. The agent is a script.
- ❌ **No CLI framework.** No Typer, no Click, no argparse subcommands. The entry point is `python agent_zero.py`. Period.
- ❌ **No Pydantic.** Use `@dataclass` from the standard library for `Signal`. Pydantic is overkill for two fields and one enum.
- ❌ **No Rich, no Loguru, no structlog.** Use the stdlib `logging` module. The PRD shows the exact format.
- ❌ **No `app/`, no `core/`, no `__init__.py`, no sub-packages.** The PRD specifies a flat layout: `agent_zero.py` and `strategy.py` in the project root. Honor it.
- ❌ **No tests, no CI, no Dockerfile, no GitHub Actions.** The PRD explicitly defers tests to v0.2. We are building v0.1.0.
- ❌ **No additional risk checks.** The PRD specifies one risk check: position-size cap. Do not add drawdown tracking, daily loss limits, or trailing stops "for completeness."
- ❌ **No additional strategies.** One strategy. One file. SMA-20 crossover. Period.
- ❌ **No long docstrings.** A one-line summary per function is enough. The code should be self-explanatory.
- ❌ **No premature refactoring.** If a function is 30 lines and clear, leave it. Do not extract three helpers "for testability."

✅ **Do** match the reference code in section 5 of the PRD as closely as is sensible. It's not a strict copy-paste — you can fix bugs, improve naming, add a missing import — but the _shape and size_ should match.

✅ **Do** keep the entire project under 200 lines of substantive Python.

✅ **Do** verify, after each phase, that the count is still within budget. Use `wc -l agent_zero.py strategy.py` or equivalent.

---

## Build Phases

Work through these in order. **After each phase, show me the diff and pause for me to confirm before moving on.** Don't try to do it all in one shot.

### Phase 1 — Project Skeleton

Create the following files. Do not write Python yet beyond stubs.

```
agent-zero/
├── pyproject.toml          # The four deps from PRD §3 + Appendix B
├── .env.example            # The exact env vars from PRD §6
├── .gitignore              # Ignore .env, data/, __pycache__/, .venv/, *.pyc
├── README.md               # 100-150 lines: what it is, what it isn't, quick start
├── LICENSE                 # MIT, current year, "Algo Traders Club"
└── data/
    └── .gitkeep
```

Then run:

```bash
git init
uv sync
```

Verify the install with:

```bash
uv run python -c "import ccxt; import coincurve; import orjson; from dotenv import load_dotenv; print('deps OK')"
```

If `coincurve` fails to install (it sometimes needs build tools on macOS/Linux), surface the error and the recommended fix. Do **not** silently swap it for a fallback — `coincurve` is required per PRD §9.

**Pause and show me the file tree before continuing.**

### Phase 2 — `strategy.py`

Implement `strategy.py` per PRD §5.2. Keep it under 50 lines including the docstring and constants.

The function signature is fixed:

```python
def generate_signal(candles: list) -> Signal: ...
```

Where `candles` is the raw CCXT OHLCV format: `[[timestamp_ms, open, high, low, close, volume], ...]`, oldest-first.

Important: the PRD's reference imports `Signal` from `agent_zero` to keep the data model in one place. That circular-ish import is fine for v0.1 — do not "fix" it by creating a `models.py` or similar. The PRD is explicit about this being acceptable.

**Pause and show me the file before continuing.**

### Phase 3 — `agent_zero.py`

Implement the agent per PRD §5.1. Sections, in order:

1. Module docstring (one paragraph)
2. Imports (stdlib first, then third-party, then local)
3. `load_dotenv()` and config loading from environment
4. Logging setup
5. `SignalType` enum and `Signal` dataclass
6. `init_db()` function
7. `risk_check()` function
8. `make_exchange()` function — **must call `set_sandbox_mode(True)` when `TESTNET=true`**
9. `main()` function — the loop
10. `if __name__ == "__main__": main()`

Critical implementation requirements (these come from PRD §9 — the Hyperliquid gotchas):

- ✅ `fetch_ohlcv` MUST pass a `since` parameter. Calculate it from `REQUIRED_CANDLES * timeframe_seconds`.
- ✅ Order prices MUST go through `exchange.price_to_precision(symbol, price)` before submission.
- ✅ Use limit orders only. Never market orders (CCXT simulates them dangerously for Hyperliquid).
- ✅ The exception handler in the loop should log the full traceback and continue — do not exit on a single failure, but do not silently swallow either.
- ✅ The first thing `main()` does after `init_db()` and `make_exchange()` is fetch the balance. This is a fail-fast smoke test for the user's keys.

After implementing, run:

```bash
wc -l agent_zero.py strategy.py
```

Both files combined should be **under 200 lines**. If you're over, show me what's there and we'll trim together — do not silently strip features to fit the budget.

**Pause and show me both files before continuing.**

### Phase 4 — `README.md`

Write a README that mirrors the PRD's structure but is aimed at someone who just cloned the repo. Required sections:

1. **What Agent Zero is** (2-3 sentences, lifted from PRD §1.1)
2. **What it isn't** (the bulleted list from PRD §1.5 — keep this prominent)
3. **Quick start** (the 5-step block from PRD §10)
4. **The two safety switches** (the table from PRD §6.1 — this is critical for a new user)
5. **What to read next** (link to the PRD for design rationale, link to the Hyperliquid Operator repo for the graduation path)

Keep it under 150 lines. No marketing language. No emoji except for ⚠️ on the testnet/dry-run warning.

**Pause and show me before continuing.**

### Phase 5 — Smoke Test (No Keys Required)

Create a temporary `.env` with **dummy values** so we can verify the agent at least starts and produces the expected error path:

```bash
cp .env.example .env
# Leave WALLET_ADDRESS and PRIVATE_KEY as the placeholder 0x...
uv run python agent_zero.py
```

Expected behavior: the agent should fail with a clear, actionable error — either CCXT rejecting the dummy private key, or a specific "configure your keys" message if you added one. **The error must mention `WALLET_ADDRESS` or `PRIVATE_KEY` by name.** If the error is opaque ("ValueError: invalid input" with no context), improve the config validation.

After verifying the failure mode is clean, **delete the `.env` file** so I can add real keys. Do not commit it — verify `.gitignore` is doing its job: `git status` should not list `.env`.

**Show me the smoke test output and the current `git status`.**

### Phase 6 — Handoff

Once Phase 5 is clean, write me a short handoff message containing:

1. **Final line counts:** `agent_zero.py`, `strategy.py`, total. (Confirm < 200.)
2. **Dependency count:** verify it's exactly 4 (ccxt, python-dotenv, coincurve, orjson).
3. **The exact commands I need to run to do my first dry-run trade**, assuming I now go to https://app.hyperliquid-testnet.xyz/API and generate an API wallet. List them in order, including how to fund the testnet account.
4. **Anything you weren't sure about** during the build that I should review before pushing this to a public repo.
5. **Anything you're tempted to add** that you held back on per the discipline rules above. (Useful signal for the v0.2 roadmap.)

---

## How to Handle Friction

- **If a dependency fails to install:** surface the exact error and the fix. Do not switch dependencies without asking.
- **If the PRD is unclear on something specific:** stop, quote the ambiguous passage, and ask me how to interpret it. Better to ask three times than to guess once.
- **If I push back on a design choice:** if your choice came from the PRD, point me at the section and let me decide whether to override. If it didn't come from the PRD, change it freely.
- **If you find a bug in the PRD's reference code (§5):** flag it, propose a fix, and wait for my confirmation before applying. The PRD is canonical but not infallible.
- **If you find yourself wanting to add something not in the PRD:** stop. Tell me what you want to add and why. We'll decide together whether it's an Agent Zero concern or a Hyperliquid Operator concern.

---

## Final Reminder

The whole point of this exercise is for the developer (me) to **read and understand every line** of what gets built. If you produce something correct but unreadable, you have failed even if the tests pass. After the build, I should be able to scroll through `agent_zero.py` from top to bottom and follow it without scrolling back. That is the only quality bar that matters.

When in doubt: **simpler, shorter, more obvious.**
