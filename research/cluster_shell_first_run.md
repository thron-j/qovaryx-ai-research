# The First Cluster Shell — Notes From A Live Run

### When the architecture stops being a slide and starts emitting loss curves

---

This entry is being written *during* a training run, not after it. The next time we publish on this topic, the run will be either a success or a failure, and the post-mortem will inevitably smooth out what actually happened. We want a record of the reasoning while the reasoning is still uncertain.

What is on the GPU right now is the first build of what we have started calling a **Cluster Shell**: a decision system in which the model is not a single network but a small *committee* of compact specialists, each trained on its own crystallized corpus, all coordinated by a deterministic router and gated by a deterministic verifier. The committee is sequenced as one trainable object even though the parts are separate checkpoints. The shell is the same shell we have been writing about. The change is what sits inside it.

This entry describes the posture. The specific rule tables, training hyperparameters, label-noise schedules, corpus paths, and promotion thresholds are not described.

## Why a committee instead of one bigger model

The honest answer is: because we already learned the lesson once.

A previous build of this system used a single compact model trying to handle every category of decision the runtime sees. It learned to do *one* of those categories well and silently collapsed on the others. The narrow win was real. The collapse was hidden because no per-category eval surfaced it.

We could have responded by scaling up — bigger model, more data, more steps. That is the default reflex in 2026. We did not, for two reasons:

1. **Local sovereignty.** The whole system has to fit on a consumer GPU. We cannot scale into a datacenter.
2. **Architectural symptom, not capacity symptom.** A single model that collapses one regime while excelling at another is not under-parameterized. It is being asked to encode two contradictory inductive biases in the same weights. The fix is not more weights; it is more *seats at the table*.

The Cluster Shell is the response: a small number of compact specialists, each shaped by a corpus where its category is the *only* thing being represented, plus a router that learns which seat to give which row, plus a veto governor that is allowed to refuse any seat's recommendation.

## What is actually running

Five jobs, run sequentially on a single consumer GPU.

Four of the five are decision specialists. They share a base architecture and a shared output schema. They differ in the corpus they train on — each corpus was built rule-first, then crystallized with controlled label noise so that even a strong tabular baseline tops out at a known information-theoretic ceiling.

The fifth is a routing specialist. Its job is not to make a decision; it is to choose which decision specialist should handle a given row. It is trained on a separate corpus whose labels are *which seat* a row belongs to, not what action to take.

A sixth component — the deterministic veto governor — does not train at all. It is code. It refuses unsafe rows regardless of which specialist proposed an action. It is the gate the model cannot route around.

The whole stack emits one schema. The router decision, the specialist proposal, the verifier result, the calibration bucket, the veto outcome, and the final action are all stored on the same record. That record is the unit of evaluation. The point of this architecture, as far as evaluation is concerned, is that *every link in the chain is auditable*.

## A note on the crystal corpora

The reason we crystallize the training data deserves its own paragraph, because it inverts a common practice.

Most people training compact models on small budgets grab the largest plausible corpus they can find and hope the noise floor is below the model's capacity. We do the opposite. We build the corpus from a known rule table, add a known amount of label noise on purpose, and confirm with a fast tabular baseline that the noise floor sits where we want it.

The reason: **if the data ceiling is above where a 50M-parameter network's expressive ceiling sits, training will plateau at the data ceiling and the architecture has nothing to show us.** A model that hits the data wall and stops looks identical to a model that hit its own capacity wall and stopped. We cannot tell which is which from the loss curve alone.

By setting the data ceiling deliberately, we get an architecture probe. If the network beats the tabular baseline, the architecture is doing real work the tabular method cannot do. If the network plateaus at the tabular baseline, the architecture is not adding value over a much cheaper method, and we have learned something we needed to know before scaling. Either outcome is informative. *Neither outcome is wasted compute.*

This is the same posture we take on evaluation: we do not run the experiment to validate the answer we already have; we run it to learn which world we are in.

## What the live run looks like

Watching the first specialist train is uneventful in exactly the right way.

The loss falls fast, lands in a regime around the noise floor we predicted, and stays there. The decision head specifically — the part of the network that emits an action — drops to effectively zero training loss within a few hundred steps and stays pinned. The auxiliary heads (language modeling, multi-token prediction) continue to grind down slowly across the rest of the schedule.

That decision-head behavior is the most interesting signal of the run, and it is interesting in two opposite ways at once.

It could be the **healthy outcome**: the rule table is genuinely determinable from the conditioning features the model can see, so the network learns the rule and the residual loss is the noise floor we deliberately added. The held-out test accuracy should then track the tabular baseline closely.

It could also be the **concerning outcome**: the network has more capacity than the tabular baseline and is using that extra capacity to memorize the *noise* in the training partition. In that case, the held-out accuracy will be no better than the tabular baseline — possibly worse — and the model has demonstrated nothing.

We will not know which until evaluation. The promotion ladder we have published makes this an unambiguous decision: the model has to beat its tabular baseline on fresh data, or it does not promote. There is no scenario in which a flat training loss is treated as a result.

This is the part of the discipline that costs the most psychologically. The training run is going well in every visible respect. The graphs are clean. The loss is low. The GPU is happy. And it would be the easiest thing in the world to declare victory.

Instead, we are going to wait for the evaluation, with the falsifiability gate explicit, and accept whatever the gate says.

## Why sequential, not parallel

The GPU has more headroom than this run is using. We could be training two or three specialists at once. We chose not to.

The reason is the same reason we crystallize corpora: we are not optimizing wallclock; we are optimizing *legibility*. A sequential run produces one clean log section per specialist, with no shared step counter, no cross-job dataloader contention, no race on the loss-weighting code path, no ambiguity about which specialist owned which crash if one occurs. If a specialist diverges, we want to know it diverged because of its own corpus or its own configuration, not because another job was eating bandwidth at the wrong moment.

When the same architecture has been run twice cleanly, the next build can move to parallel — and gain the wallclock we deliberately left on the table this time. The order matters: legibility before throughput. Not the other way around.

## What we will say after the run

If the specialists clear their promotion gates against fresh data, we will publish a follow-up that says so, with the relevant baselines, the relevant friction levels, and the relevant bootstrap intervals — none of which are visible to us yet.

If they do not, we will publish a follow-up that says they did not, and what we changed in response.

We will not, in either case, publish the rule tables, the corpus generators, the noise schedules, the router internals, the veto rules, or the production code path. Those are the parts of the system that would be most damaging to give away, and they are not what the public conversation needs.

What the public conversation needs is the shape — and a record, written in real time, of a team trying to run a real experiment with the falsifiability gate kept honest.

That is what this entry is.

---

*Companion entries: [shell-governed cognition](shell_governed_cognition.md), [evaluation discipline](evaluation_discipline.md), [legacy brain crystallization](legacy_brain_crystallization.md), [model as subsystem](model_as_subsystem.md), [compact frontier architectures](compact_frontier_architectures.md).*
