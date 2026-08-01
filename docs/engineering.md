# Engineering

## Testing

2,100+ offline test cases in 139 modules (as of July 2026): synthetic panels, temporary stores, no
tokens, no network. The organising principle: **every point-in-time or correctness
bug ever found becomes a structural regression test** — universe PIT guards,
backtest weight-drift accounting, evaluation rigour (masks and benchmarks
fail-closed), announcement double-count protection, combiner no-look-ahead
(bit-exact walk-forward replay), and a drift test that cross-checks the
scheduler's task specs against the registration scripts so documentation and
reality cannot diverge silently.

CI runs ruff, mypy and pytest on every push. Dependencies are pinned with a lock
file; the environment is reconstructable to the exact version set.

## Scheduling: an event-chained task graph

```mermaid
flowchart LR
    D1["Post-close data batch"] --> D2["Pre-open gap-fill"]
    D1 -- "completion event" --> F1["Factor recomputation<br/>(price/sentiment group)"]
    D1 -- "completion event" --> F2["Fundamental / event /<br/>domain factor groups"]
    F1 --> G1["Factor card<br/>snapshot refresh"]
    F2 --> G1
    G1 --> G2["Governance audit"]
    D1 --> H1["Data-health check<br/>(nightly)"]
    H1 --> A1["Alerting +<br/>auto-remediation"]
```

31 scheduled tasks. Factor jobs are not time-scheduled — they are **triggered by
the completion event of their upstream data job**, so a late vendor delivery
delays recomputation instead of racing it. The machine runs in a different time
zone from the market; every task's clock discipline is explicit.

## Data health: audited, not assumed

A read-only audit layer checks the whole store nightly, per-dataset:

- **Dense datasets**: day-by-day comparison against the exchange calendar with a
  publication-lag window — missing within the lag is AMBER, missing past the
  catch-up window is RED.
- **Sparse event datasets**: freshness against the explicit "checked-and-empty"
  ledger, capped at AMBER when the ledger itself is absent (an unverifiable gap
  must not masquerade as a verified one).
- **Non-backfillable datasets** (forward-only snapshots): their own section — a
  missed day is a permanent hole, and the report distinguishes "job did not run"
  from "ran, nothing to record".
- **Job logs**: parsed for exit codes, failed steps and hangs.

The first full run of this layer found five real, previously-invisible incidents
in the store — which is the point.

## Alerting, auto-remediation, dashboards

A unified notification layer routes RED findings to the researcher; an
auto-remediation service retries the class of failures that historically
self-heal and files the rest for human action, with a watchdog on the service
itself. Every dashboard and report UI (portfolio cockpit, factor leaderboards,
data health, simulator, governance) is registered in a single UI hub with a web
control panel. Dashboards are exception-driven: anomalies surfaced with
plain-language suggested actions, healthy sections collapsed to counts.

## Reproducibility

- Evaluation methodology is hash-stamped per snapshot; leaderboards refuse to
  compare numbers whose specs differ.
- Reports and notebooks are generated artefacts — rebuilt from scripts, never
  hand-edited.
- Output collision guards: a run under a non-default spec is automatically routed
  to a suffixed output path, so it cannot silently overwrite the canonical result
  (enforced by a contract test).
- Paths are anchored to the repo root via `pathlib`; no machine-specific absolute
  paths anywhere.

## AI-assisted development with an adversarial review gate

The platform is developed with LLM assistance under a strict protocol: every
substantive change goes to an **independent second model** for adversarial review
before merging — diff, constraints (PIT, platform, environment) and test results
as context. Findings are triaged, accepted fixes implemented by the primary
assistant, rejections recorded with reasons, and the loop is capped at five
rounds before human escalation. The review gate exists for the same reason the
governance gates do: a single agent — human or machine — grading its own work is
a known failure mode.
