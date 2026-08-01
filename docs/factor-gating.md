# Factor gating

A research programme produces far more signals than survivors. The hard problem
is not generating ideas; it is keeping admission evidence, lifecycle status and
human judgement separate and auditable.

## Two decisions, deliberately separated

The platform makes two different decisions:

1. **Admission:** does the current evidence package qualify as `core`,
   `raw_only`, or `reject`?
2. **Lifecycle:** given that evidence, should the factor be in `research`,
   `watchlist`, `candidate`, `production`, or a terminal state?

`core` is an evidence tier, not a deployment state. Clearing the admission
battery does not authorise production.

## Dual-basis admission

Both bases use the same dates, labels, direction, universes and gate count.

They do **not** necessarily carry the same number of observations. Neutralisation
regresses out industry and log market capitalisation, and a cross-section with too
few names to identify that regression is failed closed to `NaN` rather than passed
through unadjusted. The neutralised basis therefore has an equal or smaller sample
than the raw basis, and the gap can be substantial. Any raw-versus-neutralised
comparison must report both sample sizes: a metric that improves after
neutralisation may reflect the removal of style exposure, or simply a different
(surviving) sample, and those two explanations cannot be separated from the metric
alone.

| Tier | Condition | Result |
|---|---|---|
| `core` | neutralised basis: all 18 manifest slots accounted for, every applicable gate passes, only whitelisted exemptions present | eligible for lifecycle promotion |
| `raw_only` | neutralised basis falls short of that standard, but the raw basis meets it across all 18 slots | retained and flagged for industry/size exposure review |
| `reject` | neither basis meets the standard on complete evidence | not admitted; negative result recorded |

The neutralised basis is winsorised, z-scored and residualised against industry
and log market capitalisation. The raw basis stops after winsorisation and
z-scoring. A raw-only survivor may still be economically useful as a deliberate
style factor, but it is not silently relabelled as idiosyncratic stock-selection
alpha.

## Eighteen gates: IS nine + OOS nine

The table below shows the gate structure. The numeric values are the **active gate
configuration** — thresholds are methodology rather than proprietary alpha, and the
walkthrough notebook prints the live threshold next to every executed check. They
are the decision standard for this configuration, not universal investment claims.
The spec hash records the active gate configuration, the factor direction and the
novelty comparison-pool snapshot alongside the evaluation profile, so two runs are
comparable only when all of those inputs match.

| Gate | IS threshold | OOS treatment | What it prevents |
|---|---|---|---|
| Excess Sharpe | ≥ 1.0 | OOS/IS retention ≥ 0.70 | pooled averages hiding OOS decay |
| Fitness proxy | ≥ 0.50 | same floor | high Sharpe with weak return/turnover economics |
| Membership turnover | ≤ 0.95 per rebalance | same ceiling | a proxy portfolio that replaces nearly everything |
| Cost margin | ≥ 10 bps per unit turnover | same floor | apparent alpha below friction |
| Excess max drawdown | no worse than -25% | same floor | attractive averages with intolerable paths |
| Novelty | max absolute correlation < 0.80 | recomputed OOS | duplicates of the qualified library |
| Sub-universe robustness | each required PIT sub-universe clears a breadth-scaled floor | recomputed OOS | full-market results carried by an untradeable tail |
| Year ladder | positive-year fraction ≥ 60% | recomputed OOS | one-regime or one-year windfalls |
| Weight concentration | max name weight ≤ 10% | recomputed OOS | a factor that is really a few-stock bet |

For the primary neutralised basis, novelty is measured as correlation of excess
P&L against the qualified comparison pool. For the raw basis, the duplicate check
uses cross-sectional Spearman correlation of factor values so that common style
exposure cannot masquerade as a novel raw signal. The novelty gate is a
deduplication screen, not a claim of marginal value: whether a factor adds
anything on top of the existing pool is assessed at the walk-forward combination
layer (L5), not here.

Sub-universe floors scale the **excess-Sharpe** threshold with breadth: a
sub-universe must clear `full_floor × sqrt(N_sub / N_full)`, where `N_sub` and
`N_full` are the average point-in-time membership counts of the sub-universe and
the full market. Point-in-time membership is mandatory. A missing required
sub-universe is missing evidence, not permission to skip a difficult test.

Three gate inputs have fixed, reproducible definitions (the thresholds themselves
live in the hashed gate configuration):

- **Fitness proxy** rewards return quality per unit of trading, defined as
  `excess_sharpe × sqrt(abs(annual_excess_return) / max(turnover, turnover_floor))`,
  where `turnover` is the **annualised one-sided weight turnover** — the
  per-rebalance traded fraction `0.5 × Σ |w_target − w_drifted|`, measured against
  drifted weights, multiplied by the number of rebalances per year, so it shares
  the annual time scale of `annual_excess_return` — and `turnover_floor` is a
  small constant that keeps the ratio finite for near-static books. It is a
  dimensionless number.
- **Membership turnover** — the gate on structural churn — is the one-sided
  fraction of names replaced at each rebalance,
  `|names_t \ names_{t-1}| / |names_t|`, reported per rebalance. It counts
  identity changes only and is deliberately not the admission cost base: held
  names still trade as they are rebalanced back to target weight after drift, and
  a shrinking book sells names that were never replaced. Diagnostic
  cost-sensitivity tables do charge cost against this membership proxy, since it
  is what a quantile report has to hand; that makes them an approximation which
  understates true capital turnover. Diagnostic cost curves and the admission cost
  margin therefore rest on different bases and must never be mixed.
- **Cost margin** is the annualised long-only excess return divided by annualised
  one-sided **weight** turnover, quoted as the **round-trip** cost in basis points
  it can absorb before the excess is erased. All cost figures in this document are
  round-trip bps.

The admission battery uses the full A-share market plus required large-, mid- and
small-cap PIT index universes (for example CSI 300/500/1000 coverage).

A note on where these thresholds come from. They are the house configuration,
recorded in the hashed gate configuration (`gate_config_hash`), so any change
between runs is visible in the digest. The margin
floor is a minimum economic requirement per unit of turnover, not an estimate of
realised trading costs; small-cap capacity and market impact are handled at the
portfolio layer, not by this battery.

## Completeness and sample eligibility

`all_pass=True` requires:

- every applicable check to pass;
- every slot in the explicit 18-gate manifest (nine named IS gates plus nine named
  OOS gates per basis) to report a record — a gate that never reports is missing
  evidence, not a silent pass;
- a valid qualified comparison pool for novelty;
- all required sub-universe panels and benchmark periods;
- sufficient observations under the profile's minimum-period rule;
- a non-empty applicable gate set: a battery in which every gate is exempt
  certifies nothing and can never grade as a pass;
- exemptions confined to the whitelist: only a small set of structural gates is
  exemptable at all (for example sub-universe robustness under a single-index
  mandate). Core gates — excess Sharpe, fitness, turnover, cost margin, drawdown,
  novelty, year ladder and concentration — can never be waived, and an exemption
  recorded against a non-exemptable gate is an illegal configuration that blocks
  any verdict. The whitelist is part of the hashed gate configuration, so widening
  it is a visible spec change rather than a quiet waiver.

A gate can also be *structurally* undefined rather than waived: weight
concentration, for instance, is only meaningful against a faithful weight anchor,
and an equal-weight proxy book has no weight distribution to test. Concentration is
deliberately **not** whitelisted despite that, because the pipeline can always
supply a faithful anchor — an absent one describes a run configured in a way that
cannot support certification. Such a gate is therefore recorded as **absent
evidence** (a missing manifest slot, so the battery fails closed), never as a
waiver and never as a trivial pass on a book where every weight is `1/N`.

Crucially, an exemption is legitimate only when the **run's own configuration**
sanctions it — never because of which gate it is. The breadth ladder may be retired
when the configuration declares no required sub-universes, as under a single-index
mandate; but when a run demands specific PIT pools and the breadth gate still comes
back not-applicable, those pools failed to materialise and that is missing evidence,
not a waiver. Anything that cannot be traced to an explicit configuration decision
is illegal by default, so no gate can acquire a waiver through its identity alone.

These non-passing outcomes must not be conflated, and none of them is a `reject`:

- **Incomplete evidence (fail-closed):** the applicable checks may all be green,
  but a manifest gate is absent, or a required gate or structural block has no
  evidence. Admission withholds a tier and returns `incomplete_evidence`; it never
  collapses this into a reject, nor lets an incomplete primary basis fall through
  to a `raw_only` label.
- **Not certifiable (fail-closed):** the evidence package itself is malformed or
  gamed rather than merely missing — a record with an unknown status, an unknown
  exemption reason or a missing/non-boolean `evidence_complete` flag; an exemption
  recorded against a non-exemptable gate; an exemption set that differs between
  the neutralised and raw bases; or an empty applicable gate set. Admission
  returns `not_certifiable` and no tier.
- **Not applicable, two kinds:** a configuration-level exemption — honoured only
  for whitelisted exemptable gates — is explicitly skipped, recorded and excluded
  from the pass judgement. Insufficient sample on a required gate is not an
  exemption: it makes the whole basis unjudgeable, and the run produces no
  admission verdict rather than estimating Sharpe from a handful of periods.

A tier is resolved only once both bases carry complete, well-formed and
symmetrically exempted evidence. This distinction is carried in structured fields
(`fail_closed_reason`, `sample_scope`, applicable counts), not left to a human
reading logs.

## Diagnosis is not another gate set

Rank IC, ICIR, hit rate, decile shape, industry exposures, raw/neutralised ratios
and entry-lag curves remain essential diagnostics. They explain *why* a gate
passed or failed and whether the signal is likely linear, tail-driven, style-led
or execution-sensitive. They do not become extra informal gates after the
18-check verdict.

That rule avoids a common failure mode: changing the decision standard after
seeing an attractive chart.

## Lifecycle governance

```mermaid
flowchart LR
    R[research] --> W[watchlist] --> C[candidate] --> P[production]
    P -.-> F[frozen / closed]
    C -.-> F
    W -.-> F
```

States are evidence levels, not time served. The governance run resolves the
highest level supported by the current canonical evidence and then applies three
guard rails:

1. **Auto-promotion stops at `candidate`.** Entry into or exit from production
   is a human decision.
2. **Upgrades move one rung per run; downgrades can jump directly to the
   supported level.** Recovery is observable; degradation is acted on quickly.
3. **Borderline evidence produces a proposal, not a state change.** A tolerance
   band prevents threshold noise from causing daily flip-flops.

Terminal `frozen` and `closed` states are human-only. Recovery is flagged for
review rather than silently reviving a previously closed research line.

## Audit trail and factor cards

Carded, candidate and admitted are three different populations, and the funnel
between them is deliberate. Every researched signal — including dead ends — gets
a factor card, because the card store is an append-only audit trail, not a
trophy shelf. A curated subset of carded signals is promoted to candidate and
enters the admission battery; only candidates that clear it join the qualified
pool. Factor counts quoted anywhere in this repository refer to the qualified
pool unless stated otherwise.

Every transition appends a structured event containing date, factor alias, prior
state, resolved state, reason and spec hash. Human-authored hypothesis and review
notes are stored separately from machine-appended evaluation snapshots. The
automation modifies status and its evidence block; it never rewrites human notes.

Exploratory notebooks cannot publish canonical gate artefacts. The batch runner
owns the qualified comparison pool, canonical window policy and factor-card
snapshot, so an analyst cannot promote a convenient one-off rerun by saving it
under the official filename.
