# When The Proxy Breaks

### What happens when a model trains cleanly and still cannot generalize

---

This is the follow-up to **The First Cluster Shell** entry. The run finished. The eval cleared the synthetic gate and failed the realistic gate. The follow-up is the more interesting article, because the failure is the kind that the published surface of AI research almost never describes honestly.

We are writing it because the discipline matters more than the outcome.

## What the loss curves said

Every specialist in the committee trained without crashing. The decision head's loss fell from its uniform-class baseline to a low, stable value within a few hundred steps. The auxiliary heads (language modeling, multi-token prediction) continued to grind down on a longer schedule. The throughput stayed pinned around 50,000 tokens per second on a single consumer GPU. From the inside of the training run, the architecture looked like it was working.

On the held-out synthetic split — the same corpus the model trained on, with rows the model had never seen — accuracy on every specialist landed between 66 and 77 percent. Comfortably above the majority-class baseline. Comfortably above the cheap-tabular baseline we used as the data ceiling.

That is what the loss curves and the synthetic eval said. We packaged it, ran the next gate, and discovered that the loss curves were lying.

## What the realistic eval said

The realistic eval used the same task — the same set of decisions, the same label space — but the rows came from the actual data the deployed system would see. Different in distribution. Different in casing and vocabulary and feature density. Same underlying decision.

Accuracy collapsed. Every directional specialist, every gating specialist, every routing specialist landed *below* the majority-class baseline on realistic data. The committee did not just fail to add value over the deterministic shell — it failed to clear the floor a coin flip with a class prior would clear.

The system trained perfectly and produced an unusable model.

## Diagnosing the failure honestly

The instinct, after a result like that, is to look for a bug. We did. There wasn't one — the architecture trained, the heads converged, the contracts validated, the checkpoints saved. The pipeline did everything it was supposed to do.

The bug was upstream. It was in the data.

The synthetic corpus we used as a "ceiling check" had encoded its features in a *vocabulary* the deployed corpus does not share. Casing differences. Pattern names. The relative frequency of categorical fields. Numeric precisions. Field names. The two corpora described the same decision space, but the *tokens* the model could read off the page were almost completely disjoint between training and reality.

When we measured the overlap between feature bins seen in training and feature bins seen in the realistic eval, the answer was approximately zero. The training data and the eval data shared the same schema name but did not share the same support. The model had learned a perfectly competent mapping from synthetic prompt tokens to class labels. That mapping was not the wrong thing to learn — it just had no application outside the synthetic distribution.

This is the kind of failure that synthetic-data training catches reliably, and the kind that loss-curve-only diagnostics miss completely.

## Why this is worth publishing

There is a quiet pattern in modern AI work where a team trains a model on a curated corpus, publishes results from a curated evaluation, and ships a checkpoint that is never tested in the regime where it is supposed to be useful. The checkpoint is real. The evaluation is real. The gap between them is real. The publication erases the gap by simply not measuring it.

We thought we had built the architecture's discipline around catching that gap. The promotion ladder we use requires fresh data, requires shell-relative attribution, requires friction-aware cost gating, and requires bootstrap evidence. We sat in front of a screen that said "G1 passed" and shipped to G3. Then G3 failed.

The ladder caught what the loss curves had hidden. That is the whole point of the ladder. The system worked exactly as it was supposed to: a candidate that looked promotion-eligible on the proxy got tested against reality and was refused before any decision-grade claim was made.

What we will publish externally about this candidate is: *it failed at the gate that matters, and we did not promote it.*

## What we are doing about it

The fix is not bigger models. The fix is not a more clever architecture. The fix is matching the training distribution to the eval distribution at every level — schema, casing, vocabulary, numeric formatting, label space, feature density. We are rebuilding the corpus from real-world data, with a precondition audit gate that refuses to start a training run if the feature distributions do not overlap.

We are also adding a per-checkpoint responsiveness probe: feed each checkpoint a handful of rows under deliberate feature perturbations, and confirm that predictions shift in response to features and not just to the prompt template. A model that predicts the same class regardless of any feature change is, by definition, not learning the features. Catching that at step 1,000 is a 30-second eval. Catching that after a full training run is hours of compute wasted.

Both of these are upstream changes: data discipline and during-training validation. Neither requires the architecture to change. The architecture is fine. The pipeline is fine. The discipline was right, but the *inputs* the discipline was guarding were not what we thought they were.

## What this changes about how we will train compact specialists

A compact AI cluster only works if every specialist has its own clean, in-distribution data, AND the training of that specialist is monitored against reality, not against the proxy. The cluster shell is a deployment architecture, not a magic averaging trick that fixes underlying data problems.

We will train one specialist end-to-end against real, in-distribution data. We will verify that the recipe holds — distribution overlap, responsiveness probe, fresh-data accuracy above the baseline, friction-aware cost gating positive at the realistic cost level. If that one specialist passes, we will port the recipe to the next. If it does not, we will revise the recipe before scaling.

This is slower than training all the specialists in parallel on a curated proxy. It is also the only protocol that produces a cluster that survives contact with reality.

## A note on what we still believe

The reason this article is honest about the failure is not that we have abandoned the architectural thesis. It is exactly the opposite. We believe the compact-AI-cluster-under-a-shell-governed-promotion-ladder thesis is sound. We believe a small disciplined committee of specialists, with a deterministic shell around them, is the right shape for a frontier-grade decision system on consumer hardware. The architecture is well-formed. The discipline caught the data problem. The next iteration of the training cycle has the audit in place to refuse the same failure mode before it reaches GPU.

What broke was a corpus assumption, not an architectural one. The fix lives in data discipline, not in scaling laws. That is, in our view, a *better* problem to have, because it has a known solution. Bigger models do not become more honest. Better training data does.

## A note on what we are not publishing

We will not publish the rule tables, the synthetic-corpus generator, the prompt template that the specialists were trained on, the precondition audit thresholds, the responsiveness probe details, or the specific real-data corpus we are pivoting to. Those are the parts of the system that took the longest to get right, and they are the parts that an external team would need to build for themselves anyway. The shape of the failure and the shape of the fix are publishable; the recipe is not.

This is the same line we have drawn in every prior entry: the *framing* is public, the *internals* are not. The point of publishing the framing is to establish how we think and what we hold ourselves to. The point of withholding the internals is that the internals are the multi-year asset we will not give away to make a research point.

## What comes next

The next entry in this series will describe what the training-time audit gate looks like in practice, and what the responsiveness probe measures. Both are protocol-level changes to the cluster training pipeline that should ship into the long-running build sequence regardless of which specific specialists we are training. They are, in a sense, the actual upgrade that came out of this failed run — not a new model, but a stricter version of the discipline that produced the failure.

If the next training cycle with these gates in place produces a specialist that clears the realistic-eval gate, we will say so, with the gate output, the friction-level number, and the bootstrap interval. If it does not, we will say that too.

The architecture roadmap remains: small disciplined committee, deterministic governance, friction-aware promotion, audit trail for every decision. What the failed run added is that we now know exactly what the audit trail is supposed to refuse before any GPU launches. That is a useful thing to know.

---

*Companion entries: [the first cluster shell run](cluster_shell_first_run.md), [evaluation discipline](evaluation_discipline.md), [shell-governed cognition](shell_governed_cognition.md), [model-as-subsystem](model_as_subsystem.md), [legacy brain crystallization](legacy_brain_crystallization.md).*
