# Compact Frontier Architectures

### Storage-aware intelligence and the parameter systems of local AI

---

A model that needs a data center is a different category of object from a model that lives on your machine. We have been arguing throughout this series that the second category is underserved, undertheorized, and probably more important than the consensus currently admits. This entry is about the parameter systems that make it possible.

The thesis is simple: **a stored bit is not a free resource.** On consumer hardware it is the binding constraint. The architectures that win in the local-AI frontier are the ones that learn the most per stored bit, not the ones with the largest parameter count.

## Why dense FFN is the wrong default for small models

Standard transformer FFN blocks are dense matrix multiplications between two large projections. They dominate the parameter count in any modern decoder. They are also, by a wide margin, the least efficient use of stored capacity in a small-model regime.

There are three different ways to attack this, and we are pursuing all three in parallel as a tournament rather than committing to one prematurely.

## Ternary FFNs

The first lever is to make each stored weight cheaper. BitNet-style ternary forward weights collapse each FFN weight to one of three values: a negative scale, zero, and a positive scale. Training maintains full-precision masters; the forward pass uses the ternary form. At export time, the ternary weights pack far below 4-bit while preserving the same architecture.

This is not a quantization-after-the-fact trick. It is a different training contract. The model is taught from the beginning that its FFN forward pass lives in a ternary world. The optimization adapts to that constraint instead of fighting it.

The gate we hold ourselves to: ternary FFN must train stably at proxy scale and stay within a small margin of dense SwiGLU language-model loss at equal steps. If it cannot pass that bar, it does not earn a slot in the 1B trunk. The bar is high deliberately.

## Low-rank knowledge lanes

The second lever is structural. A dense FFN matrix encodes far more degrees of freedom than most small models can actually use. Low-rank SwiGLU factorizes each projection into an `input → rank → output` path, lowering the physical parameter count while preserving a real nonlinear FFN lane.

The interesting question with low-rank is not "does it work" — it does — but **how loss scales with rank**. A clean monotonic scaling means the idea is ready for production. A brittle cliff at some specific rank means there is structure the low-rank form cannot capture and you have not found it yet.

We run that scaling sweep deliberately at proxy scale before committing.

## Routed low-rank experts

The third lever is the most interesting and the least settled.

A standard sparse mixture-of-experts model stores many full experts and routes tokens between them. It buys capacity, but it stops being "small" on disk. The routed low-rank variant stores several *low-rank* expert capsules per layer and routes tokens across them. The goal is to capture the useful part of MoE — many specialist parameter subspaces — without paying for dense expert storage.

This is the closest path we know to a system that has a **1B physical footprint with a many-B specialist skill surface**. Different capsules can specialize by regime, by instrument type, by filing style, by risk pattern, by action class. The model does not pretend to be larger than it is; it gets a compact routed parameter bank that can specialize.

The discipline here is hard. Routing has to *add* capability over a same-parameter non-routed low-rank baseline, not merely match dense. If routing is just decoration on top of low-rank, it does not earn its place. The gate is strict.

## Storage-aware intelligence

The unifying frame for all three of these approaches is what we call **storage-aware intelligence**.

The traditional way to report a model is by parameter count. We treat that as misleading. Three numbers travel together in our reporting:

- **Physical trainable parameters.** What gradient descent actually touches.
- **Expected packed storage.** What the model occupies on disk after the export pipeline.
- **Active compute path.** What the model actually executes per token at inference.

A method only counts as a compact win if it improves at least one quality metric without hiding cost in the other two columns. You cannot win by reducing physical parameters while secretly inflating KV cache. You cannot win by reducing active compute while ballooning storage. The ledger is the discipline.

## Sparse MoE in the small-model regime

Beyond the three FFN-level interventions, we are running sparse mixture-of-experts at the block level for the larger configurations. Two-of-eight routing with an always-active shared expert is, increasingly, the new Pareto frontier for small-to-mid models. The pattern gives effectively several times the capacity for capability-bound tasks — filing comprehension, accounting reasoning, options arithmetic — without paying for it in VRAM, because only the active experts fire per token.

We are deliberately not publishing our routing implementation. The literature has converged on the general shape; the interesting parts are how it interacts with the rest of the stack — the adaptive compute layer, the verifier-governed inference, the shell.

## Parameter efficiency as a research direction

There is a temptation to treat parameter efficiency as engineering — something that happens after the science is done. We think this is backwards. **Parameter efficiency is a science of its own**, and it is one of the central frontiers of local AI.

The questions are open and they are interesting:

- What is the minimum rank that preserves a given capability?
- When does routing add real specialization and when is it noise?
- What capability tradeoffs are ternary forward paths actually making, beneath the loss-curve summary?
- Are there capability classes that resist compression entirely, and if so, what do they have in common?
- How do these compact systems compose? Does ternary-plus-routed work, or do they interfere?

We do not have final answers. We have a tournament, a ledger, and a set of gates that everything has to pass.

## Why this matters

The compact-architecture frontier is what determines whether the local-AI thesis is real or fantasy. If a 1B physical footprint cannot carry a many-B specialist skill surface, then sovereign local AI is forever a sacrifice category. If it can — and we are increasingly persuaded it can — then the small-model frontier is not a worse version of the big-model frontier. It is a different frontier with different competitive dynamics, and an enormous amount of useful work is hiding inside those dynamics waiting to be done.

## What comes next

The next entry covers the **EVO20 Training Genome**: the staged curriculum that teaches a compact model the right things in the right order so that its limited parameters end up storing high-signal structure rather than redundant text. Compact architectures and compact training recipes are complementary, and neither one is enough on its own.

We will also return, later in the series, to the **execution reality layer**, because compact-architecture wins do not count until they survive contact with realistic market friction. A 1B model that beats a 9B model on paper is uninteresting if both of them die at 10bps of execution cost.

For now: count your stored bits. Make them work harder. The future of local AI is not a smaller version of the data-center model. It is a different shape, and the shape rewards a different kind of discipline.

## Related

- [AI Without Big Data Centers](ai_without_big_data_centers.md) — the thesis the parameter system serves.
- [Adaptive Compute Architecture](adaptive_compute_architecture.md) — what the saved parameters are spent on.
- [EVO20 Training Genome](evo20_training_genome.md) — the curriculum that respects the storage envelope from the first row.
- [TERMINOLOGY.md](../TERMINOLOGY.md) — *compact frontier architecture*, *storage-aware intelligence*.

---

*Implementation details and certain training procedures are intentionally withheld.*

*Part 5 of an ongoing Qovaryx AI devlog series. Routing implementations and gating thresholds are intentionally not described.*
