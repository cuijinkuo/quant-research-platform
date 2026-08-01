# Architecture

A single private monorepo, positioned as a **reproducible research platform** for
China A-shares — not a production trading system. Three concerns that research
codebases usually entangle are kept separate: data ingestion, factor research,
and operations.

## Data flow

```mermaid
flowchart LR
    V["Vendor APIs +<br/>supplementary scrapers"] --> P["Ingestion pipeline<br/>declarative dataset registry<br/>rate limit / retry / gap-fill"]
    P --> RAW[("Raw Parquet<br/>Hive-partitioned by date")]
    RAW --> PB["Panel builders<br/>(all PIT alignment here)"]
    PB --> FS[("Factor store<br/>one Parquet per factor")]
    FS --> EV["Evaluation → cards<br/>→ governance"]
    EV --> CB["Combination → portfolio<br/>→ backtest"]
    CB --> REP["Reports / dashboards"]
```

Layers communicate only through data structures — no layer reaches into another's
internals. Raw data, factor panels and reports are regenerable products and stay
out of git; what is versioned is code, dataset specifications, factor metadata and
evaluation snapshots.

## Monorepo layout

```
monorepo/
├── stock_pipeline/     # ingestion: client, storage, calendar, loader, updater
│                       #   + declarative registry for 194 extra datasets
├── alpha_research/     # the 8-layer research framework
├── quant_core/         # shared primitives (cards, attribution, eval specs)
├── simulator/          # paper-trading simulator (event-sourced journal)
├── scripts/            # research entry points (compute / eval / backtest / report)
├── scheduler/          # scheduled-task registration (event-chained)
├── data_health/        # read-only partition/job audit layer
├── uihub/              # registry + control panel for every dashboard
├── factor_cards/       # factor archive: human metadata + machine snapshots
└── tests/              # offline test suite, synthetic data only
```

## Design principles

**Point-in-time by construction, fail-closed by default.** Every join against
slowly-arriving data (disclosures, index membership, announcements, text) is an
as-of join against the version public on the decision date. Where a guarantee
cannot be met, the API raises — or documents the limitation loudly at the call
site. Details in [backtesting.md](backtesting.md).

**Declarative over imperative for breadth.** 194 of the 200+ datasets are entries
in one specification registry, not hand-written downloaders. Adding a dataset is a
~10-line review. Details in [data-pipeline.md](data-pipeline.md).

**Methodology is versioned data.** Every evaluation is stamped with a hash of its
full spec; numbers are comparable only when hashes match, so methodology drift is
machine-detectable. Details in [research-framework.md](research-framework.md).

**Promotion is gated, not vibes-based.** Factors move
research → watchlist → candidate → production only through machine-audited gates,
with an append-only audit trail. Details in [factor-gating.md](factor-gating.md).

**Negative results are first-class.** Failed research lines are closed with a
written verdict in an experiment registry — a dead end is never re-explored by
accident, and a stale claim is never cited as still valid.

**One person, auditable automation.** Everything that must happen daily
(ingestion, factor recomputation, health checks, governance audit) runs unattended
as an event-chained task graph, and every automated decision leaves a record a
human can review the next morning.
