# Data pipeline

One ingestion pipeline feeds the whole platform: a rate-limited vendor client, a
declarative dataset registry, an incremental updater driven by the exchange
calendar, and Hive-partitioned Parquet with atomic writes.

```mermaid
flowchart LR
    A["Vendor API"] --> B["Dataset spec<br/>(declarative registry)"]
    B --> C["Incremental updater<br/>(diff vs trading calendar)"]
    C --> D["Atomic write<br/>(tmp + os.replace)"]
    D --> E[("Hive partitions<br/>date=YYYYMMDD, zstd")]
    E --> F["Panel builders<br/>(PIT as-of joins)"]
```

## Declarative dataset registry

Core price/volume datasets have dedicated downloaders; the other **194 datasets**
are pure declarations — partition scheme, required columns, rate limit, pagination,
empty-response semantics:

| Category | Count | Examples (category level) |
|---|---|---|
| daily | 48 | money flow, margin trading, broker seat flow, limit-move lists, chip distribution |
| reference | 37 | shareholder structure, corporate events, pledges, ownership changes |
| macro | 33 | rates, money supply, CPI/PPI, industry aggregates |
| financial | 15 | statements, indicators, forecasts (all disclosure-dated) |
| index / fund / text / other | 61 | index membership, fund portfolios, IR Q&A, research-report text, surveys |

Two registry rules do a lot of quiet work:

- **Empty responses are typed.** For sparse event datasets an empty day is recorded
  in an explicit "checked, nothing there" ledger; for dense datasets an empty
  response is a download *failure*. This one distinction eliminates a whole class
  of silent gaps.
- **Decision-availability ≠ partition date.** Text and disclosure data are
  partitioned by natural date but carry a separate publication timestamp; research
  joins on the latter. Reading raw partitions directly would look ahead — panel
  builders are the only sanctioned access path.

## Atomic writes

Every partition write is crash-safe — readers see the previous complete file or
the new one, never a truncated file:

```python
def _atomic_write_table(table: pa.Table, out_path: Path) -> None:
    """Write *table* to *out_path* atomically (tmp file + ``os.replace``).

    A crash mid-write leaves only a ``.tmp`` sibling, never a truncated
    ``part.parquet`` — readers either see the previous complete file or none.
    ``os.replace`` is atomic on same-volume paths (the tmp lives in the same
    directory), including on Windows.

    The tmp name carries a pid + random suffix so that two writers targeting
    the same partition concurrently never clobber each other's tmp file
    before their own ``os.replace``.
    """
    tmp = out_path.with_name(f"{out_path.name}.{os.getpid()}.{uuid.uuid4().hex[:8]}.tmp")
    try:
        pq.write_table(table, tmp, compression=COMPRESSION)
        os.replace(tmp, out_path)
    finally:
        if tmp.exists():
            try:
                tmp.unlink()
            except OSError:
                pass
```

Reads go through polars lazy scans with predicate pushdown — research code never
loads a full history to answer a one-month question.

## Point-in-time storage

The store keeps *versions*, not just values, wherever the vendor re-states:

- **Financials**: every disclosed version keyed by announcement date; a backtest
  in 2021 sees the 2021 disclosure, not a later restatement.
- **Announcement-driven events** (e.g. share unlocks): versioned with
  `known_date` / `supersede_date`, because issuers re-announce — naive aggregation
  by event date double-counts, and tests pin this.
- **Index membership**: monthly snapshots, always queried as-of a date. A missing
  snapshot **raises** — the loader refuses to substitute the full market, because
  that failure mode silently manufactures universes that never existed.
- **Forward-only datasets** (e.g. low-quota attention/ranking snapshots that the
  vendor exposes only as "current"): collected daily going forward and flagged as
  non-backfillable — a missed day is a permanent hole and the health layer reports
  it as such ([engineering.md](engineering.md)).

## Incremental updates

The updater diffs the local store against the trading calendar and fetches only
missing days. Rate limits come from vendor documentation, not from hammering the
endpoint; failed minute-bar downloads go to a retry buffer rather than poisoning
the partition.
