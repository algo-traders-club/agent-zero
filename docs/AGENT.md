# Agent Zero — AI Engineer Guide

This file is the entry point for **AI coding assistants** (Cursor, Claude Code, Copilot, etc.) and developers who want a guided scaffold of the trading agent from the spec.

**Canonical inputs (read both in full before writing code):**

| File | Role |
| ---- | ---- |
| [`docs/PRD.md`](PRD.md) | Product requirements — architecture, reference code, config, Hyperliquid gotchas |
| [`docs/PROMPT.md`](PROMPT.md) | Build discipline, phased workflow, pause points |

Do not invent requirements that are not in the PRD. If something is ambiguous, stop and ask the human.

---

## One-shot instruction

Copy and paste this to your assistant:

```
Read docs/PRD.md and docs/PROMPT.md in full.

Follow docs/PROMPT.md exactly — including the Discipline section and phase pauses.
The canonical spec is docs/PRD.md. Do not add features not in the PRD.

Before writing code:
1. Summarize the PRD in 5–7 bullets (philosophy, omissions, dry-run/testnet defaults, graduation to Hyperliquid Operator).
2. Confirm Python 3.10+, uv, and git are available.
Wait for my confirmation before Phase 1.

Pause after each phase and show diffs before continuing.
```

---

## Tool-specific notes

### Cursor

- Open the repository root as the workspace.
- Attach or reference `@docs/PRD.md` and `@docs/PROMPT.md` in the first message.
- Use the one-shot instruction above as your initial prompt.

### Claude Code

```bash
cd agent-zero   # your clone or template copy
claude
```

Then:

```
read docs/PROMPT.md and follow it exactly
```

The PRD path inside the prompt is `docs/PRD.md` (not `agent-zero-prd.md` at the repo root).

### Other assistants

Point them at this file, then `docs/PROMPT.md` and `docs/PRD.md`. Same discipline applies regardless of vendor.

---

## What NOT to add

The PROMPT **Discipline** section is non-negotiable. In short:

- No async, FastAPI, Typer/Click, Pydantic, Rich/Loguru
- No `app/`, `core/`, or sub-packages — flat root: `agent_zero.py`, `strategy.py`
- No tests, CI, Dockerfile, or GitHub Actions in v0.1
- No extra risk checks beyond position-size cap
- No extra strategies — SMA-20 crossover only
- Keep substantive Python under **200 lines** total (`agent_zero.py` + `strategy.py`)
- Exactly **four** dependencies: ccxt, python-dotenv, coincurve, orjson

If the model wants to add something "for completeness," it belongs in the **Hyperliquid Operator**, not Agent Zero.

---

## Human checkpoints

The human operator must:

1. **Confirm** the PRD summary before any code is written
2. **Review** file tree and diffs after Phases 1–4
3. **Supply** Hyperliquid testnet `WALLET_ADDRESS` and `PRIVATE_KEY` when ready (never commit `.env`)
4. **Run** the Phase 5 smoke test and approve handoff

Do not skip pauses to "finish faster." The pauses are the product.

---

## PRD philosophy (echo back before coding)

Your assistant should be able to answer:

1. Agent Zero is deliberately tiny so a developer can read the entire codebase in one sitting.
2. It omits frameworks, web servers, async, multi-strategy plugins, emergency tooling, and production risk machinery.
3. `DRY_RUN=true` and `TESTNET=true` defaults mean paper trading on fake infrastructure until the human opts out twice.
4. One risk function: position-size cap; real money needs the Operator's full risk stack.
5. Graduation to the Hyperliquid Operator is the intended path when simplicity becomes a constraint, not a bug.
6. The loop is the program: fetch OHLCV → signal → risk gate → log → sleep.
7. v0.1 defers tests and deployment; 0.x releases fix bugs and clarity, not scope creep.

---

## Output checklist (after successful build)

| Artifact | Location |
| -------- | -------- |
| Agent entrypoint | `agent_zero.py` |
| Strategy | `strategy.py` |
| Dependencies | `pyproject.toml` (4 deps per PRD Appendix B) |
| Config template | `.env.example` |
| Git ignores | `.gitignore` (`.env`, `data/`, etc.) |
| SQLite directory | `data/.gitkeep` |
| License | `LICENSE` (MIT, Algo Traders Club) |
| Operator README | `README.md` at repo root — **replaces** template README (PROMPT Phase 4) |

**Template vs runtime README:** This repository ships a **template README** (how to get started and where the docs live). PROMPT Phase 4 writes the **runtime README** (quick start for someone who already has the built agent). Replacing the root README is expected; the template intent lives in git history and in `docs/`.

---

## Build phases (summary)

Full detail is in [`docs/PROMPT.md`](PROMPT.md):

1. **Skeleton** — `pyproject.toml`, `.env.example`, `.gitignore`, `data/`, `LICENSE`, `uv sync`
2. **`strategy.py`** — SMA-20 crossover, &lt;50 lines
3. **`agent_zero.py`** — loop, SQLite, risk, CCXT Hyperliquid
4. **`README.md`** — operator-facing quick start (&lt;150 lines)
5. **Smoke test** — dummy `.env`, verify clean failure, delete `.env`
6. **Handoff** — line counts, dependency count, first dry-run commands

---

## When something goes wrong

- **Dependency install fails** (especially `coincurve`): surface the error; do not swap libraries without asking.
- **PRD ambiguity**: quote the passage and ask the human.
- **Temptation to add scope**: stop and propose; default answer is "Operator, not Agent Zero."

---

_For humans reading code, start with [`docs/PRD.md`](PRD.md). For assistants building code, start here._
