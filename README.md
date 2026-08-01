# Quantitative Research Platform — Showcase

Documentation and sanitised artefacts from my private China A-share
quantitative research platform, published so that a technical reader can inspect
the research discipline without seeing proprietary signals or data.

**Not here, by design:** signal formulas, the factor pool, private data paths,
credentials, or runnable alpha code.

---

## Start here

**[notebooks/factor_evaluation_walkthrough.ipynb](notebooks/factor_evaluation_walkthrough.ipynb)**
is an executed walkthrough of the current single-factor protocol, run against the
private factor store on a real research-pool factor with its identity masked:

> freeze the evaluation profile → build PIT panels → compute T+1 labels →
> compare raw and neutralised bases → stress entry delay →
> apply nine gates in IS and nine in OOS → resolve `core`, `raw_only`, or `reject`
> — or no verdict at all when the evidence set is incomplete (admission fails closed)
>
> (diagnostics — IC, ICIR, quantile shape, exposure — run alongside as
> explanatory reference; the **admission battery** — the fixed set of 18
> acceptance checks, nine in-sample and nine out-of-sample, that a factor
> must clear to be admitted — is where the decision happens)

The notebook shows actual evaluation results, factor identity masked. The data
and factor values are not included in this repository, and the numbers are not a
performance claim — they demonstrate the contracts and decision logic.

## The platform in numbers

| | |
|---|---|
| Codebase | 160,000+ lines of Python, 800+ files |
| Market | China A-shares, full-market point-in-time universes |
| Datasets | 200+ registered (194 declaratively specified; core price/volume datasets have dedicated downloaders) |
| Signal families researched | 12 (price/volume, fundamentals, money flow, margin, broker flow, limit-move behaviour, text, minute-bar microstructure, corporate events, GP-mined, CNN chart, composites) |
| Automation | 31 scheduled tasks, event-chained |
| Testing | 2,100+ offline test cases in 139 modules; CI with ruff + mypy + pytest |

These figures describe the private monorepo and are stated for context (as of
July 2026). This repository is an auditable sample of the platform's engineering
and methodology, not a mirror of its source or factor archive.

## How a factor is evaluated

```mermaid
flowchart LR
    I[Idea] --> S[Frozen EvalSpec]
    S --> P[PIT panels and T+1 labels]
    P --> X[Dual-basis excess proxy portfolios]
    X --> G[IS 9 gates and OOS 9 gates]
    G --> C[core / raw_only / reject]
    G -->|incomplete evidence| E[no verdict - fail closed]
    C --> Q[Lifecycle governance]
    P -.-> D[Diagnostics: IC, ICIR, shape, exposure]
    D -. explain, do not decide .-> G
```

The decision spine runs through the admission battery; diagnostics hang off it as
a reference layer. Earlier versions of this pipeline drew diagnostics on the main
path, which overstated their role — IC and friends inform interpretation, but
every admission-relevant quantity is recomputed inside the gates themselves.

The important separation is between **diagnosis** and **admission**. Rank IC,
ICIR, decile shape and exposure charts explain what a signal is doing. Admission
is decided by the complete, fail-closed admission battery built around implementable excess
performance, turnover, cost margin, drawdown, novelty, breadth, persistence and
concentration. When required evidence is missing, the battery returns no verdict
rather than forcing one of the three tiers. The neutralised basis is primary; a
raw-only pass is retained as a style-exposure warning, not silently promoted.

The window policy is explicit: one window for research, a later held-out window
for acceptance, and a still-later frozen terminal holdout. Window boundaries live
in the evaluation profile; an analyst cannot move them after seeing results and
still claim the same experiment.

## Figures from the walkthrough

These are the walkthrough notebook's own executed figures — actual evaluation
output for the masked factor, under the same frozen evaluation spec as every
number quoted above. They are regenerated whenever the notebook is re-run.

| | |
|---|---|
| ![Evaluation protocol](assets/evaluation_protocol.png) | ![IC analysis, in-sample vs out-of-sample](assets/ic_analysis.png) |
| ![Decile excess returns and turnover](assets/quantile_analysis.png) | ![NAV against the equal-weight benchmark, with excess drawdown](assets/nav_and_drawdown.png) |

## Documentation

| Document | One-line summary |
|---|---|
| [Architecture](docs/architecture.md) | Layers, data flow, design principles |
| [Data pipeline](docs/data-pipeline.md) | Declarative dataset registry, atomic Parquet storage, PIT semantics |
| [Research framework](docs/research-framework.md) | The factor pipeline, diagnostic protocol and robustness checks |
| [Factor gating](docs/factor-gating.md) | Dual-basis IS/OOS admission and lifecycle governance |
| [Backtesting](docs/backtesting.md) | Execution, benchmark and temporal-alignment contracts |
| [Engineering](docs/engineering.md) | Tests, CI, scheduling, data health and monitoring |

## Why the alpha itself is not here

Publishing formulas destroys them, and screenshots of Sharpe ratios prove little.
What transfers is the discipline: PIT correctness enforced by fail-closed checks
and regression tests, methodology locked by hashed specs, a realistic long-only
proxy, symmetric IS/OOS structural gates, evidence-completeness checks, and every
leakage bug turned into a permanent regression test.

## Provenance and disclosure

This platform was built and is run by the author alone, outside the scope of any
employment; it is not part of any employer's intellectual property. Market data is licensed
through the author's personal vendor accounts (for example Tushare). The
publication boundary is fixed: methodology, contracts and gate configuration can
be published; signal formulas, factor identities, raw vendor market data and
private paths are never published.

## Technology

Python 3.14 · polars · pandas · PyArrow/Parquet · LightGBM · PyTorch ·
DEAP · Streamlit · matplotlib · pytest · ruff · mypy · GitHub Actions
