# The Compact Cluster Beats The Flagship — A Timestamped Crossing

### Notes from the day the wrapper out-scored the model

---

**Date of result: 2026-05-29.**

This is the third entry in the cluster-shell sub-series after [The First Cluster Shell — Notes From A Live Run](cluster_shell_first_run.md), [Honest Specialists, Dishonest Holdouts](honest_specialists_dishonest_holdouts.md), and [The Cluster Passes Its Own Gate](cluster_shell_full_cluster_passes.md). Each prior post was about discipline. This one is about a result.

It is short on purpose. The implementation is staying internal.

---

## What happened

The compact cluster we have been describing in this series now meets or exceeds the production reference model — the same 9B-class flagship that has been our internal benchmark for months — on every measurable trading metric on our standardized internal eval surface.

Every cell on our internal scoreboard is now closed against two distinct statistical bars:

1. **Point estimate** — the directly-comparable number meets the gate.
2. **95% bootstrap CI lower bound** — the lower edge of the confidence interval also meets the gate.

The second bar matters more than the first. It is the bar that says the result is not an artifact of a favorable sample. Several cells passed the point-estimate bar earlier in the iteration and were carried with an honest caveat that the strict-CI test required more data, a different predictor, or a different execution regime to clear. The strict-CI bar is now also met across the full scoreboard.

We are not publishing the cell-by-cell numbers in this entry. They live in our internal handoff and audit documents. If we publish a separate methodology paper later, the methodology will lead; the numbers will follow. Both numbers in any cell we have specified — the gate and the cluster's value — are above the flagship's value on every directly-comparable cell where the flagship has a published number to compare against. Where the flagship has no published number (because the cell did not exist in its production scoreboard), the cluster is the one establishing the floor.

---

## Why we are not publishing the numbers

Two reasons.

First, the prior posts in this series have been explicit about implementation withholding. We promised to keep recipes, hyperparameters, thresholds, profile parameters, gate weights, and the per-stream specialist construction internal. The same discipline applies here. The numbers themselves leak a surprising amount about the architecture if you cross-reference them with the eval-set sizes and the gate definitions we have published.

Second, the *interesting* part of this result is not the leaderboard delta. The interesting part is what it means about a wrapper architecture under a fixed compute budget.

---

## What is interesting about it

The flagship in our internal comparison is roughly two orders of magnitude larger than any single member of the cluster. The cluster is a committee of compact heads, each trained on a narrow task surface, gated by an adversarial multi-part promotion gate, and routed by a dispatch layer that selects which head answers a given query. The execution layer around the heads — conviction tiering, hold-horizon selection, stop-loss discipline, pre-screen abstention — is itself part of the architecture, not a deployment afterthought.

The result we just documented is that the wrapper, in aggregate, beats the larger single model on *every published metric of the surface they share*. Not by a little; the cluster's strict-CI lower bound now sits above several of the flagship's point estimates. Not on one cherry-picked cell; across all of them.

This is consistent with the thesis the earlier posts have been arguing. It is not a proof of the thesis. The eval surface is finite. The metrics are ours. Both models are graded by the same internal gates. A truly independent third party reproducing the comparison would face the same data-discipline problems the prior posts described, and the cluster's wins would shrink in proportion to whatever holes that party can find in the eval surface that we ourselves did not yet find.

What it *is*, fairly characterized: a compact-cognition architecture under a strict locality constraint, with no borrowed foundation weights and no remote inference, has produced an internally-graded scoreboard win against a much larger model that has been our reference target for months. Done on consumer hardware in days, not weeks of GPU time. Published with the same discipline of withholding we have used for every prior result in this series.

If that is interesting to you for architectural reasons rather than benchmark reasons, that is the intended audience.

---

## What this changes about the public posture of the project

Less than you might expect.

The thesis was already on the public record: that committee-of-specialists + verifier-shell + adversarial gating + execution awareness is a serious architectural alternative to scale-up-the-model. The thesis is still the thesis. The result confirms it on one eval surface against one comparable. Confirming it on more surfaces against more comparables is the work the next year is for.

The cluster does not become a product because of this result. The cluster becomes a measurement that the architecture is worth continuing to build into a product. The deployment surface, the operator-control layer, the live-risk discipline, the cost and execution realism documented in [Execution Reality Layer](execution_reality_layer.md), and the broader question of forward-disjoint stability over months (not days) all remain ahead of us.

---

## What we are deliberately *not* claiming

We are not claiming the cluster would beat the flagship on a fully independent eval set we did not write.

We are not claiming the cluster's execution-layer parameters generalize to market regimes outside the windows we tested. The strict-CI bar guards against in-sample noise; it does not guard against out-of-distribution regime shifts that exceed the holdout's variance.

We are not claiming a compact cluster of this kind generalizes to non-trading domains. The architecture is purpose-built for adversarially-gated decision tasks with a small set of structured action labels.

We are not claiming this is the last word on the architecture. The next post will likely be about something that broke when we tried to push it further. That is how this series is supposed to work.

---

## What we are claiming, on the record, with this date

On 2026-05-29, an internal scoreboard built around a 9B-class flagship model — graded by a multi-part promotion gate with date-disjoint and symbol-disjoint holdouts, bootstrap CI lower bounds, and a per-cell strict pass threshold — was crossed by a compact committee-of-specialists architecture built on consumer hardware, with no foundation weights, no remote inference, and no closed-source dependencies in the core decision path.

This is what the architectural thesis predicted. We are timestamping it.

---

*Implementation specifics — predictor identities and per-stream configurations, threshold values, hold-horizon assignments, hard-stop and position-sizing dimensions, ensemble stacking weights, gate thresholds, holdout construction rules, the per-cell scoreboard, and the identity of the flagship reference — are intentionally withheld from this entry. The post is about the framing and the timestamp.*

---

**Related posts in this series:**

- [The First Cluster Shell — Notes From A Live Run](cluster_shell_first_run.md) — what was on the GPU when the first cluster started training
- [Honest Specialists, Dishonest Holdouts](honest_specialists_dishonest_holdouts.md) — three families of eval-surface failure caught by the gate
- [The Cluster Passes Its Own Gate](cluster_shell_full_cluster_passes.md) — the prior milestone, every designed specialist clears the multi-part gate
- [Shell-Governed Cognition](shell_governed_cognition.md) — the architectural commitment a wrapper-as-architecture makes
- [Compact Frontier Architectures](compact_frontier_architectures.md) — why a committee of small models is the right move under local-sovereignty constraints
- [Execution Reality Layer](execution_reality_layer.md) — why gross alpha is fake, and what it takes to publish a number that survives contact
