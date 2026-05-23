# EVO20 Training Genome

### Growing cognition in stages, not pouring tokens into a hole

---

The standard recipe for training a model is, roughly: collect as much text as you can, shuffle it, and feed it to a transformer until the loss stops moving. This is fine for general language models with effectively infinite supply. It is a poor fit for everything else.

This devlog is about the alternative we are using: a staged, verifier-first curriculum that we call the **EVO20 Training Genome**. It is the connective tissue between every other piece of the system we have published in this series. The crystals from the second entry, the compact architectures from the fifth, the shell from the third, and the adaptive compute from the fourth all only work because they sit on top of a deliberate growth process — not a token avalanche.

## Curriculum as architecture

The first move is to stop treating the corpus as one undifferentiated bucket. Every data source we use plays a role. We inventory the role, the token count, the provenance, and the gate status of every source. Nothing enters the training process whose purpose we cannot name.

The roles we care about, named explicitly:

- **Finance spine.** Filings, earnings language, finance instruction. Teaches market vocabulary.
- **Language spine.** General clean English. Teaches syntax and basic literacy, not chat persona.
- **Math spine.** Math reasoning and quant reasoning. Teaches payoff, sizing, options arithmetic.
- **Crystal layer.** Compressed state-action atoms (see the second entry in this series). Teaches the law.
- **Chart anchors.** Raw pixel-grounded chart rows. Keeps visual competence honest.
- **Replay rows.** Real trade rows. Teaches the schema and the noise.

A model trained on a uniform shuffle of these sources will learn each of them more weakly than it could. A model trained on them in the wrong order will learn surface features before structural ones. The discipline is to spend each phase teaching what that phase is for.

We deliberately do not publish the exact mixing ratios. What is publishable is the **principle**: each role has a budget, each phase has a goal, and the budgets are set by the role's purpose at that phase, not by how much data we happen to have lying around.

## The twenty-step ladder

The system is organized as a twenty-step ladder. We will not enumerate all of it, because some of the steps are the recipe. The structural points are:

**Dataset genome first.** Before any training, every corpus is inventoried by role, token count, provenance, and gate status. A row that cannot be classified does not enter the pipeline.

**Packability gate.** Rows that do not parse do not count toward the training budget. Sounds obvious. In practice this single step has surfaced more silent data bugs than every other check combined.

**Crystal bootcamp.** The early phase teaches compressed trade law before broad replay. The model develops a prior over structural setups before it sees noisy long-form data. This is "train the law before the noise" made operational.

**Spines in sequence.** Language, finance, and math spines arrive in a deliberate order, each with its own budget. The model is not asked to learn syntax and accounting and options pricing simultaneously from a shuffled stream.

**Action balance.** Directional capacity is reserved deliberately so no-trade dominance cannot erase alpha. The model has to learn when to act, not just when to abstain.

**Temporal ramp.** Old broad text first. Recent trade rows later. Fresh evaluation data never trained on, ever, at any phase, under any circumstance.

**Difficulty router.** Short clean rows first. Longer noisy filings later. The curriculum is also a difficulty curriculum, not just a topical one.

**Anti-memorization cap.** Total tokens are held below a ceiling that prevents the model from simply memorizing the corpus. This is a hard constraint, not a soft target.

**Contrast twins and abstention immunity.** Near-identical states with different actions become disambiguation rows. Ambiguous high-cost contexts train no-trade as a skill, not as a collapse.

**Verifier shadow.** Every checkpoint is scored by deterministic verifiers and by a fresh-data bootstrap. The training process never gets to grade its own homework.

**Replay anneal.** The final phase mixes crystals, raw trade rows, chart anchors, and language at low learning rate. This is where the model integrates everything it has learned into a coherent decision system.

**Memory distillation.** Fresh failures become new crystals. The curriculum is not static; it grows from its own mistakes.

**G5 closure.** Success is defined by a strict bootstrap test against a held-out evaluation under realistic execution costs. Nothing else counts.

## Verifier-first evolution

The unifying principle is that **training is governed by verifiers, not by losses**.

A falling loss curve is not evidence of progress. It is evidence that the optimizer is doing what it was told. Progress is defined by:

- Schema validity verifiable by deterministic code.
- Arithmetic correctness verifiable by deterministic code.
- Risk-limit compliance verifiable by deterministic code.
- Timestamp legality verifiable by deterministic code.
- Realized outcome correlation against fresh held-out data.

These verifiers run alongside the training process. They are how each phase decides whether it has succeeded. A phase that produces a beautiful loss curve but fails its verifiers does not get to promote.

This composes with the **shell-governed cognition** frame from the third entry in this series. The shell at inference time is the runtime version of the verifier-first training discipline. The same checks that grade the training also grade the deployed model. The system is consistent end to end.

## Replay annealing

The last phase deserves its own moment.

After the spines and the bootcamps and the contrast twins, after the model has been built up in deliberate layers, the **replay anneal** mixes everything together at a low learning rate. This is where the structural priors meet the messy real rows. It is where the law learned from crystals has to survive contact with noisy historical data.

The lessons here have been counterintuitive. A model that does well in the early phases but cannot survive replay annealing has typically learned a clean version of the world that does not generalize to the actual one. A model that struggles in early phases and stabilizes during anneal has typically learned the right structural priors and is now integrating them. We have learned to read the anneal phase as the most honest signal of whether the rest of the curriculum worked.

## What we are not publishing

We are not publishing dataset mixing ratios, per-phase token budgets, learning-rate schedules, or the exact composition of crystal sets. These are the parts of the recipe that took the most work to find and that would be the most directly damaging to give away.

What we are publishing is the **shape**: that curriculum is a first-class architectural choice, that staged training beats undifferentiated replay, that verifiers govern training the way the shell governs inference, and that growth is the right metaphor — not pouring.

## Why this matters

Two reasons.

**Economic.** A 25B-token undifferentiated corpus is a different cost class from a deliberately staged curriculum that achieves the same skill surface with much less weighted token mass. The genome lets a small lab train a serious model inside a real budget.

**Epistemic.** The exercise of building the genome forces you to make explicit what each part of your corpus is supposed to teach. If you cannot name the role of a data source, it does not belong in the training process. If you cannot name the goal of a phase, the phase does not exist. The discipline of naming is most of the value.

## What comes next

The final entry in this series is about the **execution reality layer**: why gross alpha is fake, why 10bps of friction is the cliff that most published trading-model results fall off of, and what it takes to publish numbers that survive contact with the actual market.

The EVO20 genome only matters if the model it produces can clear that gate. None of the rest of the architecture is real until it has been measured under realistic friction.

For now: stop pouring tokens. Grow your model. Name every phase. Let verifiers govern the training the same way the shell governs the inference.

## Related

- [Legacy Brain Crystallization](legacy_brain_crystallization.md) — the data discipline that makes a staged curriculum possible.
- [Shell-Governed Cognition](shell_governed_cognition.md) — the inference-time analog; verifiers govern both training and serving.
- [Execution Reality Layer](execution_reality_layer.md) — the final phase a serious curriculum graduates into.
- [TERMINOLOGY.md](../TERMINOLOGY.md) — *EVO20 training genome*, *train the law before the noise*.

---

*Implementation details and certain training procedures are intentionally withheld.*

*Part 6 of an ongoing Qovaryx AI devlog series. Mixing ratios, phase budgets, and verifier internals are intentionally not described.*
