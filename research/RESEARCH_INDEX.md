# Qovaryx AI — Research Index

*Bleeding Edge is the active research repository for Qovaryx AI: a frontier-grade decision system built on consumer hardware, under the discipline of local sovereignty, compact cognition, and execution-aware evaluation.*

---

## Philosophy

Most frontier AI work in 2026 assumes the next leap arrives from someone else's data center. Qovaryx AI is built on the opposite premise: that the binding constraint of local hardware is a design pressure, not a handicap, and that a system forced to treat its own weights, watts, and bits as scarce produces a different — and in many ways more honest — class of intelligence.

The work in this repository is organized around six themes:

- **Local sovereign AI** — the deployed system runs on hardware the operator owns, learns from a corpus the operator controls, and emits an audit trail the operator can read end to end. No silent dependency on a remote API.
- **Compact cognition** — small is not the apology. Density per stored bit, routing per active parameter, and structure per training row are the units of progress.
- **Verifier-governed inference** — the wrapper around the model is part of the architecture. Decisions are filtered, gated, and accepted by an explicit verifier shell whose behavior is measurable.
- **Adaptive compute** — the model is allowed to think harder on the inputs that deserve it and cheaper on the inputs that do not. Compute is a budget, not a constant.
- **Execution-aware intelligence** — gross alpha is not a result. A number that does not survive realistic transaction cost, slippage, and capacity is not published as if it did.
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
| 8 | [The First Cluster Shell — Notes From A Live Run](cluster_shell_first_run.md) | What was on the GPU when the first cluster started training |
| 9 | [Honest Specialists, Dishonest Holdouts](honest_specialists_dishonest_holdouts.md) | Three families of eval-surface failure caught by the gate; why the data and the split are usually the bug |
| 10 | [The Cluster Passes Its Own Gate](cluster_shell_full_cluster_passes.md) | Timestamped milestone: every designed specialist clears the multi-part promotion gate; full cluster routes end-to-end |
| 11 | [The Compact Cluster Beats The Flagship](the_compact_cluster_beats_the_flagship.md) | Timestamped crossing: the compact wrapper meets-or-exceeds the 9B reference model on every cell of the shared internal scoreboard, at both point estimate and 95% bootstrap CI lower bound |
| 12 | [Eight Sovereign Specialists At 100%](eight_sovereign_specialists_at_100_2026_06_02.md) | 2026-06-02 release: 8 sovereign 50M specialists, FFT on our scratch base (no SmolLM2/Qwen/Llama), each at 100% mean accuracy + CI 1.000 on its holdout; all live on Hugging Face |
| 13 | [Head Architecture Advances — Qovaryx 3.0](head_architecture_advances_20260720.md) | 2026-07-20 milestone: four-tier execution-authority taxonomy; batch-graded hypothesis funnel; the rehab queue and retirement discipline; the wiring around the heads |
| 14 | [The Data Moat](the_data_moat_20260720.md) | 2026-07-20 milestone: the corpora that sit behind the specialist cluster — multi-decade equity, real options-chain snapshots, app-faithful PnL labels, synthetic bridges, leakage-scrubbing discipline |

Supplementary:

- [TERMINOLOGY.md](../TERMINOLOGY.md) — concise definitions of the named concepts referenced across articles.
- [../RESEARCH_INDEX.md](../RESEARCH_INDEX.md) - root research entry point for GitHub readers.
- [../architecture_notes/](../architecture_notes/) - public-safe architecture notes and reproducibility contracts.
- [5070ti_training_speedup_summary.md](5070ti_training_speedup_summary.md) - public-safe internal RTX 5070 Ti training throughput summary.
- `audits/` — public-facing audit summaries (operational detail withheld).
- `architecture_notes/` — short technical notes on design decisions.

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
