# Architecture Note — Public Boundary Discipline

**Date:** 2026-05-19
**Status:** active
**Supersedes:** none

## Decision

The project maintains two roadmaps, two release surfaces, and one explicit boundary between them. The internal roadmap covers exact methods, experiments, data, gates, and thresholds. The public roadmap covers research direction, named framings, and responsible evaluation themes. Nothing crosses the boundary except by deliberate, named decision.

## Constraint

Frontier work in a regulated, capacity-constrained, latency-sensitive decision domain has two failure modes around publication:

1. **Saying nothing.** The work is unrecognized, the timestamps go unestablished, and credit accrues to whoever does talk publicly.
2. **Saying too much.** The competitive surface is given away, the internals are commoditized, and the cost of inventing the system is transferred to anyone who reads the post.

Neither is acceptable. The discipline below is how the project navigates between them.

## What may appear in the public record

- Time-safe data principles.
- Point-in-time replay.
- Contamination-resistant benchmark posture.
- Calibration and abstention as design goals.
- Auditability as a design goal.
- Responsible release posture.
- General small-model and intelligence-per-watt themes.
- Named framings (e.g., *shell-governed cognition*, *legacy brain crystallization*, *execution reality layer*) with the *reframing* as the publishable contribution.
- Gate names, metric names, and pass/fail posture.

## What does not appear in the public record

- Proprietary data lineage.
- Local file paths.
- Exact row counts tied to private corpora.
- Training recipes developed in-house.
- Implementation details behind any named framing.
- Action-weighting formulas.
- Sampling policies.
- Memory / retrieval mechanics.
- Runtime routing policies.
- Curriculum mixing ratios and phase budgets.
- Verifier internals and gating thresholds.
- Live trading or signal-generation details.
- Any financial performance number without full methodology and caveats.

## Public messaging frame

The project may be described publicly as:

> Research toward trustworthy local-first decision systems: point-in-time data
> handling, leak-resistant benchmarks, calibration, abstention, audit trails,
> verifier-governed inference, and responsible release discipline.

It is not described publicly as:

> A proprietary trading model with specific internal methods that can generate
> superior trades.

The first is what the project is. The second is what the project refuses to claim, regardless of internal evidence, because the framing invites misuse and overstates what a research surface can responsibly assert.

## Release hygiene checklist

Applied to every public artifact before publication:

- No absolute local paths.
- No private corpus references in public model cards.
- No API keys, account names, machine paths, or credentials.
- No unpublished method names treated as if they had been published.
- No benchmark numbers without a locked benchmark manifest.
- No financial performance claims without full methodology and explicit caveats.
- Every article carries the standard withholding clause.

## What was rejected

- A single "open" or "closed" stance. Rejected because both lose information — open gives away the moat, closed gives away the timestamps.
- "Decide case by case." Rejected because it produces inconsistent boundaries and a slow drift toward over-disclosure.
- "Publish after the work is done." Rejected because timestamped attribution requires publishing while the work is in motion.

## Supporting material

- [RESEARCH_INDEX](../RESEARCH_INDEX.md) — the public surface this discipline produces.
- [The Audit Moat](../audit_moat.md) — the internal surface this discipline protects.
- [Evaluation Discipline](../evaluation_discipline.md) — why the internal numbers cannot be casually published.

---

*Implementation details and certain training procedures are intentionally withheld.*
