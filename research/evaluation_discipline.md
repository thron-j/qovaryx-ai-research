# Evaluation Discipline

### Why a checkpoint is not a result

---

This is an entry about the smallest, most boring, most load-bearing part of the system: how we decide whether a model is allowed to count.

The premise of frontier AI in 2026 is that training is hard and evaluation is easy. Train the model, run a benchmark, publish the number, move on. We have come to the opposite view. In any system whose output is going to be acted on under realistic conditions — money, latency, regulation, scarcity — *evaluation is the hard part*, and training is comparatively cheap. A model that has not survived a disciplined evaluation has not produced a result. It has produced a candidate.

This entry describes the posture. The specific gating thresholds, audit schemas, and verifier internals are not described.

## What evaluation has to refuse

A model in our system is not promoted because:

- It trained without crashing.
- Loss fell.
- A narrow in-sample metric improved.
- A clever benchmark on a curated split looks good.
- It "feels right" to the operator.

Every one of those is observed in modern AI work and treated as sufficient. Every one of them is, in our setting, a candidate signal at best — and frequently a false positive.

Evaluation has to refuse all of them by default. The model has to *earn* the right to be promoted, against fresh data, against a deliberately strict comparison, and against the friction of the real world.

## What evaluation has to require

A promotion-eligible result must produce evidence on four orthogonal axes:

**Fresh data.** The data used to evaluate the model must not have been used to train it, must not have been used to tune it, and must not share lineage with anything the developer ever inspected. In a market context this also means point-in-time correct — the model must not be allowed to see information that did not exist at the moment a decision was being made. Contamination is the default failure mode, not an edge case.

**Shell-relative attribution.** The model must beat the system that surrounds it, not just an empty baseline. If a deterministic shell, a heuristic, or a rule set could have produced the same decision, the model has added no information. The publishable claim is *the model beat the shell*, not *the model beat zero*. Most candidates fail here. We consider this discovery a feature.

**Execution-cost sensitivity.** A result that survives only at zero transaction cost is not a result. We require numbers at multiple friction levels — including a realistic one for the deployment regime — and we treat the most punishing one as the headline. A model whose alpha disappears at 10 basis points is not a 10-bp model with a translation problem. It is not a model.

**Bootstrap evidence.** A point estimate is not enough. We require a confidence interval whose lower bound clears zero against the relevant comparison. Sample size has to be enough for that interval to mean something; if it is not, the verdict is *insufficient evidence*, not *passed*. We will say so.

## The promotion ladder

We use a fixed sequence of gates rather than a single benchmark. The ladder names are public:

- **G1** — proxy learning sanity. Does the data path work end to end? Can the model learn at all on a small proxy without burning the full training budget?
- **G2** — proxy beats raw baseline at equal wall-clock. Does the architecture and curriculum actually help, under a fair time budget?
- **G3** — proxy survives the strict fresh-data checks. Does the proxy have useful action behavior on fresh data, not just abstention?
- **G4** — full-scale candidate beats the proxy on fresh held-out metrics. Did scale buy us anything?
- **G5** — full-scale candidate beats the shell, under realistic friction, with the bootstrap lower bound above zero. *This is the only gate that authorizes a decision-grade claim.*

Anything below G5 is a candidate. We will not call it a win, will not promote it, and will not publish it as if it were.

## The metrics

The required metrics are public:

- Fresh directional precision.
- Acted-call count.
- Abstention quality.
- NO_TRADE dominance score — a defense against the trivial-perfect "never act" failure mode.
- Net composite at realistic friction.
- Shell-vs-model attribution.
- Bootstrap lower confidence interval.
- Calibration / ECE.
- Per-regime score — a defense against single-easy-regime dominance.
- Cost sensitivity across multiple friction levels.

The exact thresholds, the curve shapes, the weighting between metrics, and the specific shell components against which attribution is performed are intentionally not described. Those are the parts that took the longest to get right.

## What this looks like in practice

Most candidates fail. That is the entire point.

A disciplined evaluation produces a steady stream of "no" verdicts and a rare "yes." The temptation, when this happens, is to weaken the gates. The discipline is to weaken nothing. If a candidate cannot beat the shell at 10 basis points on fresh data with a bootstrap CI above zero, we have not produced a decision-grade result, no matter how much we wanted to. We log the failure, we record what would have to be true for the next candidate to pass, and we keep going.

The publishable result of an honest evaluation regime is mostly silence. The papers and the demos and the leaderboard posts are made of the few candidates that survived. The pile of failed candidates behind them is the actual evidence that the survivors are real.

## Why this is uncommon

Disciplined evaluation is structurally unrewarded. It produces fewer wins, slower wins, smaller wins. It makes the developer look less productive. It is at odds with every external incentive that rewards velocity and confidence. In a research environment optimized for cycle time, it loses.

It is also the only way we know to build a system whose outputs are worth acting on.

## What to take from this

If you are building a system whose decisions have real-world consequences, the cheap part is the model. The expensive part — the part that takes years to develop discipline around — is the evaluation. Spend the budget there. Refuse the candidate before you refuse the deployment.

## Related

- [Shell-Governed Cognition](shell_governed_cognition.md) — what the shell-vs-model attribution is attributing against.
- [Execution Reality Layer](execution_reality_layer.md) — what realistic friction means downstream.
- [The Audit Moat](audit_moat.md) — the replayable record that makes any of this verifiable.
- [TERMINOLOGY.md](../TERMINOLOGY.md) — *shell-governed cognition*, *execution reality layer*, *model-as-subsystem architecture*.

---

*Implementation details and certain training procedures are intentionally withheld.*

*Part 8 of an ongoing Qovaryx AI devlog series. Specific gating thresholds, audit schemas, and verifier internals are intentionally not described.*
