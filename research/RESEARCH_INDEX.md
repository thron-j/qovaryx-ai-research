# Qovaryx AI — Research Index

*Bleeding Edge is the active research repository for Qovaryx AI: a frontier-grade decision system built on consumer hardware, under the discipline of local sovereignty, compact cognition, and execution-aware evaluation.*

---

## Philosophy

Most frontier AI work in 2026 assumes the next leap arrives from someone else's data center. Qovaryx AI is built on the opposite premise: that the binding constraint of local hardware is a design pressure, not a handicap, and that a system forced to treat its own weights, watts, and bits as scarce produces a different — and in many ways more honest — class of intelligence.

The work in this repository is organized around these themes:

- **Local sovereign AI** — the deployed system runs on hardware the operator owns, learns from a corpus the operator controls, and emits an audit trail the operator can read end to end. No silent dependency on a remote API.
- **Compact cognition** — small is not the apology. Density per stored bit, routing per active parameter, and structure per training row are the units of progress.
- **Verifier-governed inference** — the wrapper around the model is part of the architecture. Decisions are filtered, gated, and accepted by an explicit verifier shell whose behavior is measurable.
- **Adaptive compute** — the model is allowed to think harder on the inputs that deserve it and cheaper on the inputs that do not. Compute is a budget, not a constant.
- **Execution-aware intelligence** — gross alpha is not a result. A number that does not survive realistic transaction cost, slippage, and capacity is not published as if it did.
- **Evaluation discipline** — a checkpoint is not a result. Promotion requires fresh data, shell-relative attribution, execution-cost sensitivity, and bootstrap evidence. Most candidates fail. That is the point.
- **Model-as-subsystem** — the model is one component, not the whole intelligence. Data contracts, verifier shells, monitors, ledgers, and execution surfaces are part of the architecture and must be measured independently.
- **Audit moat** — every decision the system emits is replayable, inspectable, and structured enough that a third party can disagree with any step in it.
- **Intelligence per watt** — the only honest unit of progress in a power-, memory-, and bit-constrained system.

These commitments are not deployment optimizations. They are first-class architectural decisions made at the very first commit.

---

## Articles

Each entry below is a standalone devlog. Together they form a coherent attempt to build frontier-grade cognition inside consumer-hardware constraints. All dates and audit references are preserved from the working repository.

| # | Title | Theme |
|---|---|---|
| 1 | [AI Without Big Data Centers](ai_without_big_data_centers.md) | The thesis — local sovereign AI, intelligence per watt, why the constraint is the architecture |
| 2 | [Legacy Brain Crystallization](legacy_brain_crystallization.md) | Compressing the law before replaying the noise — a training data discipline |
| 3 | [Shell-Governed Cognition](shell_governed_cognition.md) | The verifier wrapper as part of the architecture, not a deployment afterthought |
| 4 | [Adaptive Compute Architecture](adaptive_compute_architecture.md) | Sparse cognition, latent reasoning, the right to think harder |
| 5 | [Compact Frontier Architectures](compact_frontier_architectures.md) | Storage-aware intelligence and the parameter systems of local AI |
| 6 | [EVO20 Training Genome](evo20_training_genome.md) | Growing cognition in stages, not pouring tokens into a hole |
| 7 | [Execution Reality Layer](execution_reality_layer.md) | Why gross alpha is fake, and what it takes to publish a number that survives contact |
| 8 | [Evaluation Discipline](evaluation_discipline.md) | Why a checkpoint is not a result — promotion gates, fresh data, bootstrap evidence |
| 9 | [The Audit Moat](audit_moat.md) | Why every decision the system makes has to be replayable |
| 10 | [Time-Safe Data and Contamination-Resistant Benchmarks](time_safe_data_and_contamination_resistant_benchmarks.md) | The leakage modes that quietly break most published results, and the posture that catches them |
| 11 | [Model-As-Subsystem](model_as_subsystem.md) | The model is one component, not the whole intelligence |
| 12 | [The First Cluster Shell — Notes From A Live Run](cluster_shell_first_run.md) | Committee of compact specialists under a deterministic shell — written during the run |
| 13 | [When The Proxy Breaks](when_the_proxy_breaks.md) | The cluster trained cleanly and failed at the realistic eval gate — why, and what we changed |
| 14 | [Cluster Shell V4 — A Live Diagnostic Journal](cluster_shell_v4_diagnostic.md) | Three specialists passed and two stalled — the hypotheses, the experiment queue, the falsifiability gate kept honest |

Supplementary:

- [TERMINOLOGY.md](../TERMINOLOGY.md) — concise definitions of the named concepts referenced across articles.
- [../RESEARCH_INDEX.md](../RESEARCH_INDEX.md) — root research entry point for GitHub readers.
- [5070ti_training_speedup_summary.md](5070ti_training_speedup_summary.md) — public-safe internal RTX 5070 Ti training throughput summary.
- [architecture_notes/](architecture_notes/) — short, dated technical notes on design decisions.
- [audits/](audits/) — public-facing audit summaries (operational detail withheld).

---

## A note on what is withheld

These devlogs are written to be useful to other researchers. They are not written to be reproducible without our cooperation.

Implementation details and certain training procedures are intentionally withheld. That includes — but is not limited to — exact training recipes, routing heuristics, shell logic, weighting formulas, curriculum mixing ratios, verifier internals, and the specific gating thresholds that make any given component work in practice. Where a piece of the system is named, it is named because the *framing* is worth publishing. The internals are not.

This is a deliberate choice, not a marketing one. The constraints we work under are real. The architecture has commercial implications. The published surface is intended to establish research continuity and timestamped attribution without giving away the parts that took the longest to get right.

---

## Cadence

New entries are added as the work warrants. The cadence is irregular by design — devlog entries land when there is a finding or a reframing worth publishing, not on a calendar. Previously published entries may be revised when their claims are sharpened or falsified; revisions are dated.

Earlier audit material, including operational logs and decision records, lives in the broader Bleeding Edge repository. The `/research` directory is the public surface.

---

*Qovaryx AI is an ongoing research effort. The work is in motion. The claims are provisional. The constraint is the point.*
