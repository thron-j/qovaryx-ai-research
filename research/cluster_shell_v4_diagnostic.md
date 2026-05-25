# Cluster Shell V4 — A Live Diagnostic Journal

### When the first specialists ran, three of them passed and two stalled. This is the journal of finding out why.

---

This is a follow-up to [The First Cluster Shell](cluster_shell_first_run.md), and it is being written under the same discipline: in real time, while the work is still uncertain, with the falsifiability gate explicit.

The first run produced a result we did not predict. Three of the specialists cleared their promotion gates cleanly. Two stalled in a way that did not match either of our pre-registered hypotheses. The two that stalled were the ones we expected the architecture to find easiest. The three that passed were the ones we expected to be hardest.

We are going to be deliberately quiet about which specialist is which, and about the exact training tables we are testing against. The diagnostic posture is what we want on the record. The recipe stays in-house.

## The shape of the puzzle

A working Cluster Shell needs every seat to clear its own gate against fresh data. A failing seat is not a partial result; it is an architectural signal. When two seats fail in similar ways, the failure mode is more interesting than either failure alone.

The two seats that stalled share three properties:

1. Their corpora were the largest. Both passed the rule-table audit, both had healthy class balance, and both produced clean tabular baselines well above the majority floor.
2. Their decision heads pinned to effectively zero training loss within the first few hundred steps and stayed there for the rest of the schedule, the same behavior we flagged as ambiguous in the first run.
3. Their held-out evaluations sat at or below the tabular baseline. Not catastrophically below. Just not above.

The three seats that passed are the ones with smaller, more deliberately shaped corpora, where the rule table was tighter and the noise floor was placed where we could be sure the network was learning structure rather than memorizing the partition.

When the easy seats fail and the hard seats pass, the temptation is to blame the easy seats. The temptation is wrong. The information is in the contrast.

## The hypothesis we are now testing

We have written elsewhere about a posture we call *training the law before the noise*: a phase where compressed structural rows lead, and broader replay is held back until the rule is internalized.

The current hypothesis is that the seats which stalled were trained on the **opposite** ordering by accident. Their corpora were so cleanly balanced that the rule was diluted across so many surface variants that no single batch of rows ever delivered the rule clearly enough to be learned. The network had to extract structure from breadth, not from compression. The decision head appeared to converge because the input distribution was easy enough for a flat policy to drop loss, while the actual decision boundary never moved.

If that hypothesis is correct, then a small front-loaded crystal phase — same architecture, same gate, same evaluation, only the *order* of training rows changed — should unlock the stalled seats without requiring more data, more parameters, or more compute.

We have one experiment queued that tests exactly this, on one stalled seat. The total wall time on a single consumer GPU is well under an hour. The promotion gate is unchanged: beat the tabular baseline on fresh data, or do not promote.

We will know which world we are in by the end of that hour.

## What this work actually produced this week

We are writing this in the middle of a builder pass that produced ten new corpus artifacts, a per-corpus audit for each, and a launcher script for the first diagnostic experiment. We are not publishing the corpora, the audits, the rules they encode, or the launcher. The publishable parts are the *posture*:

- **Every corpus has its own audit.** Class counts, balance, holdout determinism, label-rule check. A corpus that fails its audit does not enter the training queue.
- **Every label-rule bug we found, we caught at audit time, not at training time.** Two bugs were caught and fixed in this pass — one in a bucketing rule, one in a categorical that the source data labels with different vocabulary than the rule expected. Both were silent until the audit told us the class distribution was wrong.
- **Every specialist that ships gets its own falsifiable gate.** No seat is allowed to be promoted on training loss alone. No seat is allowed to be promoted on a benchmark whose answer key it has seen.
- **Every substitution is logged.** We had categorical specialists on the original plan that the source data does not support. We did not synthesize them. We substituted seats whose rules are grounded in fields the data actually contains, and we wrote down the substitution in the journal so future readers know which seats are first-generation and which are second-generation.

The journal itself, the per-corpus audits, the per-seat training launchers, and the per-seat promotion gates exist as artifacts on disk. They will be referenced in future devlogs when each seat either clears its gate or does not.

## What we are not going to do

The reflex move when two seats stall is to make the model bigger, throw more data at the problem, change the optimizer, or quietly relax the evaluation gate. We will not do any of these.

- **Bigger model.** We are inside a consumer-GPU envelope and the architectural question is whether the seat can be made to work at its current size. A bigger model that passes is not the experiment.
- **More data.** The corpora that stalled are already the largest in the build. Throwing more rows at a seat that is not learning the rule from the rows it has is unlikely to change the failure mode.
- **Different optimizer.** Same reason. The signal is not in the optimizer; it is in the input distribution and the order it arrives in.
- **Relax the gate.** The gate is the entire point. A seat that passes a relaxed gate is a seat we cannot trust at the runtime. The shell cannot govern decisions it cannot verify.

## What you will see next from this thread

If the first diagnostic experiment clears its promotion gate, the next entry will say so, briefly, with the residual being applied as the recipe for the other stalled seat and then to seats yet to be trained. The change will be a one-line reordering of training phases. The size of the change will be inversely proportional to the size of the result.

If it does not clear the gate, the next entry will describe the second hypothesis on the list and the experiment that tests it. We have five hypotheses ranked by cost and four experiments designed to discriminate between them. We will work down the list until the seats either pass or we exhaust the architecturally-honest options for making them pass at this size.

If we exhaust the list without a passing seat, that is also a result. A Cluster Shell with three working seats and two confirmed-broken seats is a different research artifact than one with five working seats, but it is still a research artifact, and the failure modes of the broken seats become the next entry's subject.

The discipline does not change with the outcome. It is the same shell, the same gate, the same posture: *we are not running the experiment to validate the answer we already have; we are running it to learn which world we are in.*

The journal is open. The first experiment is queued. The hour is short.

---

*Companion entries: [the first cluster shell](cluster_shell_first_run.md), [legacy brain crystallization](legacy_brain_crystallization.md), [evaluation discipline](evaluation_discipline.md), [shell-governed cognition](shell_governed_cognition.md), [when the proxy breaks](when_the_proxy_breaks.md).*

*Implementation details, exact rule tables, corpus paths, training hyperparameters, and the audit JSON schemas are intentionally withheld. The findings will be published when the experiments resolve.*
