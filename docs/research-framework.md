# Research framework

The research framework is an 8-layer pipeline. Layers are coupled only through
data structures, so any layer can be exercised in isolation with synthetic data —
which is exactly how the test suite works.

```mermaid
flowchart TB
    L1[L1 Panel builders — PIT research panels]
    L2[L2 Factor library — cross-sectional values]
    L3[L3 Processing — raw and neutralised bases]
    L4[L4 Evaluation — diagnostics and admission evidence]
    L5[L5 Combination — walk-forward weighting]
    L6[L6 Portfolio — risk and capacity]
    L7[L7 Backtest — T+1 execution and weight drift]
    L8[L8 Reporting — cards, reports and dashboards]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8
```

## L1: panel builders own point-in-time alignment

Each data family (fundamentals, money flow, text, minute-bar summaries,
corporate events, index membership) has a dedicated panel builder whose job is
to answer one question correctly: *what did the market know on date T?*
Disclosure-versioned as-of joins, publication-timestamp alignment for text and
announcement-version handling for events all live in this layer, so factor code
above it can be simple.

Evaluation and neutralisation may use different universes. The factor is computed
on the history required by its rolling definition, then filtered cross-sectionally
with point-in-time membership masks. A union of index members is only a loading
optimisation; it is never accepted as the date-specific evaluation universe.

## L2: the factor library

The research programme spans 12 signal families (price/volume, fundamentals,
money flow, margin trading, broker/institutional flow, limit-move behaviour,
text, minute-bar microstructure, corporate events, GP-mined expressions, CNN
chart patterns, and composites built from gate survivors). Construction details
are private. Architecturally, every factor implements one interface and lands in
a factor store with whole-day-replace semantics and shrink guards.

## L3: processing produces two evidence bases

Processing deliberately keeps two aligned versions of every signal:

1. **Raw basis** — cross-sectional MAD winsorisation followed by z-scoring.
2. **Neutralised basis** — the raw basis residualised against industry and
   log market capitalisation on the declared neutralisation universe.

The same sample dates, labels, direction and benchmark are used for both — but not
necessarily the same observations. A cross-section with too few names to identify
the industry/size regression is failed closed to `NaN` rather than passed through
unadjusted, so the neutralised basis is a subset of the raw one and the gap can be
material. Both counts are reported wherever the bases are compared. The
neutralised basis is the primary admission basis because it asks whether stock
selection survives after common style exposures are removed. The raw basis is
still evaluated through the complete battery: if raw passes while neutralised
fails, the signal is retained as `raw_only` and flagged for exposure review.

This is stronger than showing a single attribution chart after the fact. A
raw/neutralised comparison is made on the same metrics, and a sign flip or large
collapse is treated as evidence about the signal's economic identity. It is read
with the sample gap in view: a metric that improves after neutralisation is
consistent both with style exposure having been stripped and with the surviving
sample simply being different, and the comparison alone cannot separate the two.

Cross-universe diagnostics recompute neutralisation inside each comparison
universe. Reusing residuals fitted in one index for a different index would turn
the second universe's names into missing values or measure the wrong exposure.

## L4: evaluation methodology

### 1. Freeze one coherent evaluation profile

Frequency, forward horizon, entry lag, annualisation factors, rolling diagnostic
window, evaluation universe, neutralisation universe, quantile count and benchmark
form one `EvalSpec`. A monthly/20-day/T+1 profile is a bundle; changing only its
horizon while leaving annualisation or rolling windows behind creates a different
and internally inconsistent experiment.

```python
@dataclass(frozen=True)
class EvalSpec:
    profile: str
    freq: str
    fwd_days: int
    entry_lag: int
    icir_periods_per_year: int         # ICIR annualised at the sampling frequency (e.g. 12)
    nav_annualisation_days: int        # admission Sharpe annualised on the daily NAV (e.g. 252)
    rolling_window: int                # rolling ICIR diagnostic window, in samples
    eval_universe: str | None
    neutralize_universe: str | None
    benchmark: str                     # the benchmark actually used: 'index' or 'ew'
    benchmark_policy: str              # what was declared: 'auto', 'index' or 'ew'
    n_quantiles: int
    is_window: tuple[str, str]
    oos_window: tuple[str, str]
    holdout_start: str
    required_sub_universes: tuple[str, ...]   # pools the breadth ladder must clear
    # A verdict is only comparable when the decision inputs match too, so the hash
    # covers more than the sampling profile:
    factor_direction: int              # +1 or -1, frozen before evaluation
    gate_config_hash: str              # digest of the active thresholds, the 18-slot
                                       # gate manifest and the exemption whitelist
    novelty_pool_snapshot: str         # digest of the sorted qualified-pool membership

    def spec_hash(self) -> str:
        payload = json.dumps(asdict(self), sort_keys=True, ensure_ascii=True)
        return hashlib.sha1(payload.encode('ascii')).hexdigest()[:12]
```

The two annualisation factors are deliberately separate. Rank-IC/ICIR diagnostics
are annualised at the sampling frequency (`icir_periods_per_year`, 12 in a monthly
profile), while the admission Sharpe is computed on the daily staggered proxy NAV
and annualised with `nav_annualisation_days` (252 trading days in the example). A
single shared factor would necessarily mis-annualise one of the two series.

Because `spec_hash` digests the gate configuration, factor direction and novelty
comparison-pool snapshot alongside the sampling profile, two runs are comparable
only when all of those inputs match — not merely when their frequency and windows
agree. `gate_config_hash` deliberately covers more than the numeric thresholds: it
also fixes the 18-slot gate manifest and the exemption whitelist, because widening
either changes which evidence is required and therefore how the same measurements
grade. `novelty_pool_snapshot` digests the sorted membership of the qualified pool,
so a pool that has gained or lost a factor produces a different hash without the
snapshot ever naming a member.

The benchmark is recorded twice on purpose. `benchmark_policy` is what the profile
declared, and `benchmark` is what that policy resolved to. A change of universe is
already caught by `eval_universe`; what the second field adds is independence from
the **resolution rule itself**. `auto` is an instruction, not a value, and the
mapping from instruction to benchmark lives in code that can change. Recording the
resolved value means that if that mapping is ever revised — the same policy on the
same universe now selecting a different benchmark — the digest moves with it.
Hashing the instruction alone would leave the run looking identical to its
predecessor while it was in fact measured against a different comparison.

The factor card's declared profile is authoritative for admission. If an
exploratory notebook uses another frequency, it must label the two results as
non-comparable rather than quietly mixing them.

### 2. Construct labels and benchmarks fail-closed

For a signal observed at T close, the standard forward label enters at T+1:

```text
r(T; lag, hold) = close[T + lag + hold] / close[T + lag] - 1
```

An index-universe evaluation uses the corresponding point-in-time index return as
its active benchmark. Full-market work uses a point-in-time constituent
equal-weight benchmark. `auto` selects between those policies from the universe;
it does not mean fall back to equal weight if index data is missing. Missing
benchmark periods invalidate excess metrics rather than being filled with zero.

Sampling at week- or month-end does not guarantee non-overlapping labels. The
pipeline counts actual trading-day gaps between sampled dates and reports overlap.
When labels overlap, the usual square-root annualisation of ICIR is explicitly
described as optimistic because adjacent observations share returns. This overlap
diagnostic applies only to the per-signal IC/ICIR layer, where each sampled date
carries its own stacked forward label.

The admission Sharpe, drawdown and cost figures are not exposed to that overlap.
They are read off a single staggered long-only excess portfolio that holds on the
rebalance calendar and is marked daily, so its day-by-day return series is
non-overlapping and its capital is counted once. Overlap detection governs the ICIR
diagnostic; the staggered admission NAV governs the Sharpe, drawdown and cost gates,
and the two are kept on separate accounting.

### 3. Diagnostics run alongside the verdict — they explain, they do not decide

Diagnostics explain the signal; they do not substitute for the admission battery:

- **Predictive ordering:** cross-sectional Spearman rank IC, mean, dispersion,
  annualised ICIR, positive rate, time series, distribution and rolling ICIR.
- **Quantile economics:** quantile mean returns, long-short and long-only NAV,
  excess return, Sharpe/IR, drawdown, Calmar and win rate.
- **Shape:** monotonic Spearman/t-stat plus linear and quadratic shares. This
  distinguishes a usable linear ladder from a U-shape that a linear combiner
  would cancel, or from a noisy non-monotonic spread.
- **Tradability:** membership turnover by quantile, implied holding period,
  scenario costs, cost break-even and cost margin per unit turnover.
- **Exposure:** raw-versus-neutralised metrics, current industry exposure and
  point-in-time cross-universe comparisons.
- **Sample quality:** actual IC and quantile period counts, missing label slices,
  mask coverage, OLS eligibility and benchmark completeness.

IC remains an important diagnostic, but the admission decision is centred on an
implementable long-only excess-return proxy. A high IC attached to an untradeable
short tail, excessive turnover or a concentrated book is not sufficient evidence.

### 4. Stress entry timing in two different ways

Two different questions are asked here: does the signal still predict when entry
is delayed, and how much P&L does a late entry cost?

| Mode | Entry | Exit | Interpretation |
|---|---|---|---|
| persistence | T+lag | moves with entry; holding period fixed | remaining predictive life |
| delay cost | T+lag | fixed at the original T+1+hold exit | economic cost of late execution |

Every mode/lag is evaluated on the global intersection of `(date, stock)` pairs,
not merely common dates. Its benchmark is recomputed at the same lag. The report
separates absolute long-only return changes from benchmark-relative changes and
does not call an economic heuristic statistically significant, especially with
few, overlapping periods and multiple lag comparisons.

### 5. Apply the same admission battery to IS and OOS

Admission uses nine gates in the research window and nine in the held-out
acceptance window, which is consumed once by the acceptance verdict. OOS is not a small set of performance checks: novelty,
sub-universe breadth, yearly ladder and concentration are recomputed there too.
The OOS Sharpe gate is expressed as retention relative to IS, preventing a weak
out-of-sample result from being hidden by a strong pooled average. Retention well
above 1 is treated as a known consideration rather than good news: an
out-of-sample window that far outperforms the selection window suggests regime
dependence. The year-ladder and sub-universe checks partially cover this, and the
terminal holdout is the final arbiter.

The current standard split uses 2020–2022 for IS and 2023–2025 for OOS; data from
2026 onwards is a frozen terminal holdout and is not available to admission. Those
boundaries are part of the profile, so changing them produces a different spec.

The full gate table and the dual-basis decision are documented in
[factor gating](factor-gating.md). Window boundaries are policy, not convenient
constants: a later terminal holdout remains unavailable to selection and
promotion.

### 6. Separate exploratory and authoritative artefacts

An exploratory notebook may change universes or windows and often lacks the
qualified comparison pool required for the novelty gate. It may save a local
diagnostic JSON, but it cannot update canonical factor-card evidence or the
qualified-pool summary. Authoritative admission is produced by the shared batch
runner, which supplies the complete comparison pool and reuses the same gate
assembly functions as the notebook.

Evidence incompleteness is fail-closed. A result can show that every computed
metric passed and still have `all_pass=False` because novelty or an OOS structural
block was unavailable. By contrast, a genuinely insufficient sample is marked
`not_applicable`: it is not eligible to judge, rather than a failed factor.

## L5: combination without look-ahead

All multi-factor weighting is walk-forward. An IC realised over days T to T+h is
not knowable until T+h, and factor data itself may arrive with publication lag.
Combiners therefore truncate their trailing history by a trading-calendar-aware
availability rule. Tree and neural-network combiners retrain on a schedule with
an embargo of one full horizon between training labels and the first prediction
date.

## Factor mining

A genetic-programming miner searches expression space over a typed operator set,
with novelty-based deduplication against the existing library. Search metrics are
selection data by definition. Only evidence from a terminal holdout that no search
iteration saw can support a final performance claim.
