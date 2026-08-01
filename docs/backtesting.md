# Backtesting

The backtest engine is deliberately boring: its job is to make it hard to lie to
yourself. The same temporal and benchmark contracts are used by single-factor
evaluation, so an attractive research chart cannot rely on fills the portfolio
engine would reject.

```mermaid
flowchart LR
    T0[T close: signal observed] --> T1[T+1 close: orders execute]
    T1 --> H[Holding: weights drift and cash is conserved]
    H --> R[Rebalance: turnover charged on drifted weights]
    R --> T0
```

## Execution model

- **Signal at T close, execution at T+1 close.** No same-day fills.
- **Buy-and-hold between rebalances with explicit weight drift:** holdings move
  as `w·(1+r) / (1+portfolio return)`, so the next rebalance charges turnover
  against drifted holdings, not stale targets.
- **Tradability masks apply on the execution date:** limit-up names cannot be
  bought and limit-down names cannot be sold. A blocked leg is frozen at its
  previous weight; it creates neither fictional turnover nor cost.
- **Benchmark gaps fail closed:** missing data is tolerated only before the first
  exposure date. Thereafter, the engine raises instead of fabricating excess
  returns.

## Evaluation-return convention

The factor evaluator uses the same timing in a simpler forward-return label:

```text
forward_return(T, lag, hold)
    = close[T + lag + hold] / close[T + lag] - 1
```

The standard profile uses `lag=1`. Frequency, holding horizon, annualisation and
rolling windows are configured as one profile. A weekly or monthly sampling label
can overlap the next label around holidays or short calendar periods; the evaluator
counts these overlaps and warns that square-root annualisation of ICIR assumes more
independence than the data contains. That overlap warning is scoped to the
**per-signal diagnostic layer**, where each sampled date stacks its own forward
label and adjacent labels can share trading days.

The admission Sharpe, drawdown and cost figures come from a different object and do
not double-count that shared capital. The long-only excess proxy is a single
staggered portfolio: the book is rebuilt **equal-weight** over its selected names on
the rebalance calendar and marked every trading day, so its **daily return series is
non-overlapping** by construction.
Sharpe, drawdown and turnover-scaled cost are all computed on that one NAV, never by
compounding overlapping per-signal windows. The quantile long-only portfolio used by
factor gates is therefore an admission proxy, not a claim that a full strategy was
traded. It reports membership turnover, weight concentration, long-only excess P&L
and cost margins. Final portfolio backtests reuse the same drift accounting and add
cash, blocked trades (limit moves and suspensions), risk bounds and the rest of the
execution model.

## Benchmark contract

Benchmark choice is part of the hashed evaluation specification:

- an index universe uses that index's point-in-time return;
- the full A-share universe uses a point-in-time equal-weight return;
- an `auto` policy chooses from the universe declaration, not from which data
  happened to load successfully.

There is no silent fallback from an index to equal weight. The latter can
systematically outperform or underperform a capitalisation-weighted index and
would otherwise turn an equal-weight or small-cap tilt into apparent alpha.
Missing benchmark periods invalidate excess metrics; they are never filled with
zero. The index-versus-equal-weight gap is still reported as a useful exposure
diagnostic when both are available.

## Cost and turnover

Two related but deliberately distinct turnover measures are fixed so the numbers
are reproducible (the thresholds themselves live in the hashed gate configuration):

- **Membership turnover** — the gate on structural churn — is the one-sided
  fraction of names replaced at each rebalance,
  `|names_t \ names_{t-1}| / |names_t|`. It counts identity changes only and is
  not the **admission** cost base (the diagnostic layer does use it as a proxy;
  see below).
- **Weight turnover** — the base for **admission and full-backtest** cost
  accounting — is the one-sided
  traded fraction at each rebalance, `0.5 × Σ |w_target − w_drifted|`, measured
  against the weights the book has drifted to since the previous rebalance. The
  equal-weight rebuild defines `w_target`; it does not make name replacement a
  proxy for traded volume, because held names still trade back to equal weight
  after drift and a shrinking book sells names that were never "replaced".
  Annualised weight turnover is the per-rebalance figure multiplied by the number
  of rebalances per year.
- **Cost margin** is the annualised long-only excess return per unit of annualised
  one-sided **weight** turnover, expressed as the **round-trip** cost in basis
  points it can absorb before the excess vanishes. Break-even cost is computed on
  the same weight-turnover base. Every cost figure in this document is quoted
  round-trip.

The two bases are not interchangeable, and the layers deliberately use different
ones. The **diagnostic** cost-sensitivity grid charges cost against membership
turnover, because name replacement is what a quantile report has to hand; that
proxy omits drift-rebalancing and downsizing trades, so it understates real
capital turnover and flatters net return at any given cost level. The
**admission** cost margin and fitness gates use weight turnover. A diagnostic cost
curve is an approximation for reading how a signal degrades with friction — it is
not the admission cost base, and the two must never be quoted against each other.

Single-factor evaluation reports both:

- a grid of scenario costs applied in proportion to turnover; and
- economic summaries such as break-even cost and excess-return margin per unit
  turnover.

The admission battery uses the margin measure because it connects realised excess
P&L directly to the volume actually traded. Long-short results remain a
diagnostic: for an A-share mandate the investable question is whether the long leg
survives its active benchmark and realistic friction.

## Entry-lag robustness

Execution sensitivity is tested in two modes that answer different questions:

| Mode | Entry | Exit | Primary read |
|---|---|---|---|
| persistence | T+lag | shifted to keep holding period fixed | IC/ICIR retention |
| delay cost | T+lag | fixed at the original exit | long-only return and excess-return loss |

All lag variants share the intersection of `(date, stock)` observations across
both modes, so a curve cannot improve merely because suspended or end-of-sample
names disappeared. Benchmarks are recomputed at each lag. `lag=1` must be
bit-identical between modes and is asserted as an implementation self-check.

Absolute and benchmark-relative delay costs are reported side by side. They can
move in opposite directions; that says the portfolio changed differently from the
contemporaneous benchmark, not that the benchmark necessarily rose or fell during
the delay. Heuristic economic thresholds are labelled as such and are not described
as statistical significance tests.

## Point-in-time discipline

The following rules are enforced by the pipeline's fail-closed checks and its
test suite, not by a style guide:

- **Universe membership is as-of, and missing data is an error.** Index
  constituents are snapshots queried as of the decision date. A missing snapshot
  never substitutes the full market.
- **The listed universe is date-versioned.** Delisted names remain in history,
  preventing survivorship bias.
- **Disclosure lag is modelled wherever a feature or label becomes available
  late.** Financials join on announcement date; events use the version live on
  the decision date; walk-forward combination uses only realised labels.
- **Non-PIT convenience filters are excluded from admission evidence by default.**
  A convenience filter that cannot be made point-in-time is not part of the
  admission evidence set. A run that deliberately enables one is marked non-PIT by
  the admission runner and cannot be cited as admission evidence; it is available
  for exploration only, never quietly presented as safe.

## Fair comparison rules

- **Warm-up alignment:** competing methods start at the slowest method's first
  valid date.
- **Selection windows are quarantined:** any metric used to choose a factor or
  hyper-parameter is in-sample. Admission uses a later held-out window, consumed
  once by the acceptance verdict, and a terminal holdout remains unavailable to
  promotion.
- **Same spec or no comparison:** universe, frequency, horizon, entry lag,
  benchmark, processing basis and window policy must match. The spec hash makes
  drift visible.
- **Same observations in sensitivity tables:** dates alone are not enough when
  security-level label availability changes.

## Negative results

Failed admission, missing evidence and closed strategy experiments remain in the
experiment registry with structured reasons. A dead research line is not silently
rerun under a moved window, a friendlier benchmark or a different processing basis
and then cited as the same experiment.
