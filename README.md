# OrbitAlgo — Autonomous Algorithmic Trading System

**A clean-slate, multi-timeframe trading research and execution platform — built around statistical discipline, fail-closed engineering, and measured claims.**

[![CI — private production repo: 377 tests](https://img.shields.io/badge/CI_%C2%B7_private_production_repo-377_tests-brightgreen)](https://github.com/kopekijay11-hub/OrbitAlgo)

> This repository is a **showcase**. The production codebase is private; what is documented here is the engineering: the architecture, the validation discipline, and the verified state of the system. No strategy code, parameters, configuration, or credentials are published.

---

## Public vs private

**Public (this repository):** architecture and system design · validation methodology and philosophy · engineering standards · verified system state and roadmap.

**Private (never published):** production implementation and execution code · strategy logic and parameters · trade configuration and risk internals · broker bridge implementation · operational data.

The boundary is deliberate: the engineering discipline is the portfolio piece, and it can be documented honestly without exposing the system it governs.

## Project at a glance

| | |
|---|---|
| **System type** | Autonomous multi-timeframe algorithmic trading research + demo execution platform |
| **Universe** | 39 symbols — precious metals (GOLD, SILVER, PLATINUM, PALLADIUM, COPPER), energy, equity indices, and FX majors/crosses |
| **Timeframes** | M5 · M10 · M15 · M30 · H1 · H2 · H3 · H4 · H6 · D1 (390 canonical series) |
| **Discovery design** | One frozen manifest of 189 feasible cells; cell-by-cell checkpointed screening; pooled false-discovery-rate control and admission decided once, at the end, over all charges |
| **Admission lanes** | Lane 1: demo admission on pre-holdout evidence. Lane 2: live promotion only after sustained demo qualification and a single sealed holdout confirmation |
| **Holdout** | Sealed, embargoed, zero looks spent |
| **Execution** | Demo runner with hard money controls, reconciliation against broker records, supervision and kill switches; currently disarmed pending discovery |
| **Verification** | 377 tests · 14 deterministic gates · 154 pinned constants (measured 2026-12-14) |
| **Status** | Discovery machinery complete and rehearsed on scratch state; first full discovery run pending operator candidate-budget decision. Profitability is **unproven** and is not claimed. |

## The clean-slate rebuild

OrbitAlgo was rebuilt from scratch in late November 2026 beside its predecessor, which was sealed whole. Nothing carried over by default: no historical results, labels, tuned parameters, or seen-data state. Market data and selected components entered only through an explicit bring-over list, each item re-validated.

The rebuild was driven by independent audits. Audit findings became repair priorities; each priority landed with tests, was graded against the repository of record, and only then merged. Scores were ignored — findings were treated as a to-do list with a PASS / FAIL / BLOCKED bar and evidence required.

## Architecture

```
Canonical series (390) ──► Validation & exclusion masks ──► Discovery driver
                                                              │  frozen 189-cell manifest
                                                              │  cell-by-cell checkpoints
                                                              │  no-peek operational pause
                                                              ▼
                                              Pooled FDR + Lane 1 admission (once, at end)
                                                              │
                                                              ▼
                              Demo roster ──► Demo runner ──► Broker bridge (demo)
                                                │  money controls · reconciliation
                                                │  supervision · kill switches
                                                ▼
                                     Demo evidence ──► Lane 2 qualification
                                                        + sealed holdout confirmation
```

**Data layer.** Native bars per symbol/timeframe, validated series by series, with exclusion intervals for gaps and outages. Flagged series are usable only outside their exclusion intervals and inside the sealed partition. First consumption of a series locks its data version globally.

**Discovery layer.** Strategy families are admitted one at a time through a recorded intake procedure. A run is defined by a frozen manifest of feasible cells (symbol × generating timeframe × reference timeframe). Cells are screened one at a time with durable checkpoints; operational summaries expose runtime and reconciliation only — no statistics are inspected mid-run. False-discovery control pools over the run's charges, never per cell, and admission is decided once at the end. Charges are permanent in an append-only ledger; reruns require a protocol or config version bump and explicit operator approval.

**Cost model.** Per-symbol measured spreads, modelled slippage, swap by actual broker swap mode (percentage-of-price), and commission from account terms. Missing cost inputs fail closed — a candidate is never admitted on assumed-free trading.

**Demo execution.** A runner with operator-set money controls: per-trade risk, hard per-order cap, total open-risk budget, daily and cumulative loss stops, one position per symbol, closing always allowed. Orders persist intent before sending; unknown post-send states require reconciliation, never assumption. Broker records are reconciled by identity with gross, cost, and net kept separate.

**Supervision.** Global and per-strategy kill switches, date-scoped daily stop, append-only alerting, and a must-resolve-before-arming list that gates unattended operation: heartbeat, dead-man switch, alert-delivery verification, locked-down order path, and operator activation records.

## Validation discipline

- **Sealed holdout.** The most recent window per symbol is embargoed from discovery. Confirmation looks are budgeted cumulatively; a looked-at window is never reused.
- **Multiplicity honesty.** Screening thousands of candidates manufactures false positives unless the error rate is controlled across the whole run. Discovery uses pooled FDR control; confirmation uses a family-wise correction over the small survivor set.
- **Null and power checks.** Before real data, the assembled pipeline was run on synthetic random-walk series (zero admissions across 200 seeds) and planted-edge series (above-cost edge admitted, sub-cost edge rejected) — proving the machinery rejects noise and detects signal at the configured bar.
- **Equivalence proofs.** Checkpointed, resumable, and parallel execution paths must reproduce the single-call result exactly on synthetic candidates before they touch real data.
- **Fail closed.** Missing costs, stale data, currency mismatch, disabled algo trading, incomplete manifests, and torn checkpoint writes all refuse rather than proceed.
- **Pinned constants.** Protocol text, validation records, and critical files are hash-pinned in a manifest verified by gate on every run. Frozen records are corrected by new dated records, never edited in place.

## Engineering standards

- Deterministic gate suite: tests, lint, secret scan, import discipline, duplicate detection, ledger-write discipline, null calibration, genesis smoke, container closure, symbol registry, pinned constants.
- Hermetic tests proven with the data corpus genuinely absent, not merely flagged off.
- Structured data throughout: timestamped JSON event logs, declared state schemas, machine-readable results blocks ending every job report.
- Counts labelled measured or derived; hashes copied programmatically and length-checked; verification from the repository of record, never builder summaries.
- Resource-aware execution on modest hardware: streaming, checkpointing, per-cell memory release, parallel workers within a stated memory cap.

## Roadmap

1. **First discovery run** — trend family across the frozen 189-cell manifest, pooled admission at the end.
2. **Demo qualification** — admitted candidates trade on demo under money controls; evidence accumulates toward the Lane 2 bar.
3. **Family rotation** — additional strategy families through intake and admission, one at a time, each with detectability analysis before queueing.
4. **Execution hardening** — supervised first order, heartbeat and alerting, locked-down order path before unattended running.
5. **Live promotion** — only through demo qualification plus sealed holdout confirmation, or recorded operator override.

## Honest status

As of 2026-12-14: discovery machinery complete, cost model reconciled against broker specifications for all 39 symbols, manifest frozen at 189 cells, scratch rehearsal in progress. No real discovery charges yet, holdout untouched, demo disarmed. No profitability is claimed; the system's first job is to find out, honestly, whether a detectable edge exists.

---

*Built and operated by Joshua Normandin, Ottawa, Canada.*
