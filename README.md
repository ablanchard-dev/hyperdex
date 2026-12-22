<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/hyperdex-mobile.gif">
  <img src="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/hyperdex.gif" alt="HyperDex · Two moving tracks represent a source account and a simulated copy" width="100%">
</picture>

<sub>[DXT Research](https://github.com/ablanchard-dev) &nbsp; / &nbsp; Hyperliquid · Paper trading &nbsp; · &nbsp; [3D animation](https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/hyperdex.gif) &nbsp; · &nbsp; [Still image](https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/cd426122b922af6f1e0abc06374e0a621677ce43/assets/titanium/hyperdex.jpg)</sub>

[Architecture](#architecture) &nbsp; · &nbsp; [Highlights](#highlights) &nbsp; · &nbsp; [Known limitations](#known-limitations)

HyperDex studies copy trading on [Hyperliquid](https://hyperliquid.xyz). A separate validation pipeline checks candidate strategies before the paper runner simulates orders.

> **Status: paper-only / research.** This repository runs in paper / dry-run only —
> there is no live trading runner. The order-submission client (`execution/exchange.py`)
> contains a live branch, but it is not wired into any entry point; the only runner
> (`scripts/p2/launch_paper.py`) forces `dry_run=True`. Since 18/09/2026 the live branch is
> also **closed at runtime**: building a live client raises unless the environment carries
> `HYPERDEX_ALLOW_LIVE` set to one exact sentence that nothing in this repo ever sets. The
> check lives in the constructor — the one place every live path must pass through — so a
> fresh script, a notebook or a stray `python -c` is refused too, not just the entry points
> the static guard reads. Paper mode is never asked for anything: a protection that makes
> research tedious ends up switched off.
>
> That constructor cannot be side-stepped either: a test enforces that `hyperliquid.exchange` —
> the SDK module that can place orders — is imported by that one file and nowhere else, so no
> script can reach the order API directly. Every other module imports `hyperliquid.info`, which
> is read-only.
> The repo showcases the data pipeline, the faithful simulation engine, the risk layer
> and the validation methodology — not a live system and not a claim of profitability.

<details>
<summary><strong>Two separate workflows</strong> · Diagram and example</summary>

```mermaid
flowchart TD
A[Research scripts] --> B[Holdout and statistical checks]
B --> C[Manual review]
D[Market and account events] --> E[Runtime risk checks]
E --> F[Paper simulation]
classDef core fill:#191920,stroke:#FF509E,color:#FFF7FB
class C,F core
```

The research scripts and the simulator run separately. A simulated copy can appear in the runtime log without having passed the research checks. See the [architecture](#architecture) for the module boundaries.

**Suggested next check**  
Compare a brief mark-price move with the ten-second liquidation polling interval. A move entirely between polls can disappear from the simulation.

</details>

## Why it's built this way

Most retail trading bots are built first and validated never. HyperDex inverts that:
the **discovery + validation work comes first**, in the research scripts (`scripts/`) and
the standalone [edge-factory](https://github.com/ablanchard-dev/edge-factory) harness. It is a manual research workflow, not a runtime gate
wired into the orchestrator — `app/` does not import the research code. An edge is only
taken seriously after it survives a real temporal **out-of-sample holdout** *and* a
**multiple-testing correction** (Bonferroni / FDR-BH, sized to the candidate universe).
Exchange leaderboards are treated as survivorship-biased and never taken at face value.

## Highlights

- **Real-time ingestion** — sharded WebSocket client (Hyperliquid limits: 1000 subs/IP),
  with a watchdog that reconnects on data silence (per-shard 180 s, global 1800 s) rather
  than just on socket death.
- **Faithful paper engine** — fills are simulated by *walking the real on-chain order book*
  (`l2Book` snapshots), never via mid-price shortcuts, so paper fills stay close to what a
  live order would have gotten.
- **Risk layer** — per-coin liquidation price (Hyperliquid maintenance margin), enforced
  every 10 seconds from the exchange mark prices (one API call for every coin) and flagged on open when tight, a drawdown breaker that halves new
  position sizes past 10% drawdown, funding-sign gate, depth guard, and automatic muting
  of underperforming or HFT-like tracked wallets.
- **Resilience** — boot preflight checks, a position reconciler that detects closes the
  WebSocket missed (and exits them by walking the book, like any other paper fill), and a
  fill backfiller that recovers fills missed during WebSocket drops.
- **Data engineering at scale** — historical analysis pipeline over Hyperliquid event data
  on AWS S3 (boto3 / IAM), with memory-bounded, checkpoint-resumable processing for
  multi-gigabyte datasets, deployed multi-region (Paris + Tokyo Lightsail) for latency.

## Stack

`Python 3.12` · `FastAPI` · `SQLModel` / `SQLite` · `hyperliquid-python-sdk` ·
`websockets` · `numpy` · `pytest` · `systemd` (VPS) · `AWS S3 / Lightsail`

## Quickstart (dev)

Requires **Python 3.12+** (see `pyproject.toml`).

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp backend/.env.template backend/.env   # set HL_ACCOUNT_ADDRESS + HL_API_PRIVATE_KEY
uvicorn app.main:app --reload --app-dir backend
curl http://127.0.0.1:8000/health
```

> Secrets (`.env`), the API wallet key, the SQLite DB and all data dumps are **never**
> committed — see `.gitignore`. The API wallet is kept separate from the funding wallet
> (Hyperliquid best practice).

## Architecture

```
backend/
├── app/
│   ├── config.py            # env-driven config (no secrets in code)
│   ├── main.py              # FastAPI entrypoint
│   ├── models.py
│   └── services/
│       ├── hl_api/          # Info client + sharded WebSocket client
│       ├── copy/            # copy orchestrator + position sizer
│       ├── execution/       # order submission (paper/live via dry_run flag)
│       └── paper/           # order-book-walking fill simulator, PnL,
│                            #   funding, reconcile, risk guards, wallet perf
├── scripts/                 # discovery + validation research pipeline
│   ├── p1/, p1_6/           # candidate discovery, out-of-sample holdout
│   └── p2/                  # multiple-testing correction (DSR/PBO), paper launch
└── tests/                   # unit tests on the critical bricks
```

## Engineering principles

1. Paper-only by design — there is no live runner here. Live execution would only be
   built after measured proof (profit factor, max drawdown, minimum sample, beats baseline).
2. Paper aims to be a truthful mirror of a live fill — real order book, never mid-price.
3. Validation = real out-of-sample holdout **with** multiple-testing correction, run as a
   manual research workflow (not coupled into the orchestrator).
4. On a live path, PnL would be taken from the exchange's reported `closedPnl`, not
   reconstructed. In this paper repo, PnL is reconstructed from simulated fills.
5. Watchdogs on every stream; no orphan positions; high-water-mark ratchet; clean
   shutdown on SIGINT/SIGTERM.

## Known limitations

- **Liquidation is watched every 10 seconds on mark prices**, not tick by tick. A copy is closed
  at its liquidation price as soon as the mark crosses it, even if the tracked trader (often on
  lower leverage) still holds. The mark is what Hyperliquid liquidates on; a wick shorter than
  10 seconds can still be missed.
- No live runner, and no claim of profitability.

---

*Solo project — autodidact. Built end-to-end: data pipeline, simulation, risk, deployment.*

---

<a href="https://github.com/ablanchard-dev"><img width="100%" src="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/edb1c33353f4785d3991c06272c768fb8bdbb7b2/assets/motion-hd/signature.gif" alt="DXT Research · Alexandre Blanchard"></a>

[Profile](https://github.com/ablanchard-dev) &nbsp; / &nbsp; [Polyoracle](https://github.com/ablanchard-dev/polyoracle#readme) &nbsp; · &nbsp; [Edge Factory](https://github.com/ablanchard-dev/edge-factory#readme) &nbsp; / &nbsp; [All repositories](https://github.com/ablanchard-dev?tab=repositories)
