# Architecture Note — Promotion Gate Ladder

**Date:** 2026-05-19
**Status:** active
**Supersedes:** none

## Decision

A checkpoint is promoted only by climbing a fixed sequence of named gates. No gate is skipped, no gate is reordered, and no gate is weakened to accommodate a candidate that fails it.

## Constraint

A single end-to-end benchmark conflates too many failure modes. A candidate that fails for the wrong reason — pipeline bug, data leak, schema violation, NO_TRADE collapse, regime concentration — needs to be caught early enough that the failure is informative. A ladder lets each gate test one thing.

## Ladder

| Gate | Posture |
|---|---|
| **G1** | Proxy learning sanity — can the data path and loss stack learn at all? |
| **G2** | Proxy beats raw baseline at equal wall-clock — is the architecture / curriculum worth the time? |
| **G3** | Proxy survives strict fresh-data checks — is the action behavior real, or just abstention? |
| **G4** | Full-scale candidate beats the proxy on fresh held-out metrics — did scale add anything? |
| **G5** | Full-scale candidate beats the shell, under realistic friction, with bootstrap lower CI above zero — *the only gate that authorizes a decision-grade claim*. |

The metric names that feed each gate are public:

- fresh directional precision
- acted-call count
- abstention quality
- NO_TRADE dominance score
- net composite at realistic friction
- shell-vs-model attribution
- bootstrap lower confidence interval
- calibration / ECE
- per-regime score
- cost sensitivity across multiple friction levels

## What was rejected

- A single composite "model score." Rejected because it hides which axis is failing and incentivizes weighting the metrics the model is already good at.
- A "promote on best benchmark" policy. Rejected because the most-cherry-pickable benchmark is the one most likely to be selected.
- A "the developer decides" rule. Rejected because the developer is biased toward their own work; the ladder is the rule the developer has to obey too.

## What is withheld

- The numerical thresholds attached to each gate.
- The exact composition of the shell against which attribution is performed at G5.
- The bootstrap configuration (resamples, comparison construction).
- The set of regimes used in the per-regime score.
- The friction levels used as headline at G5.

The ladder structure is public because the framing is the contribution. The numbers are not.

## Supporting material

- [Evaluation Discipline](../evaluation_discipline.md) — the full devlog framing.
- [Time-Safe Data and Contamination-Resistant Benchmarks](../time_safe_data_and_contamination_resistant_benchmarks.md) — what "fresh data" means in practice.
- [The Audit Moat](../audit_moat.md) — the replayable record G5 requires.

---

*Implementation details and certain training procedures are intentionally withheld.*
