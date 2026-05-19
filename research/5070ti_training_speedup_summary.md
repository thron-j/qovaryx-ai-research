# RTX 5070 Ti Training Throughput Summary

Date: 2026-05-19

This is a public-safe summary of an internal apples-to-apples training throughput improvement on the same local machine, same GPU class, and same 350M own-base training path.

## Result

- Baseline stable throughput: 2,392.5 tokens/sec.
- Best sustained full-shard throughput: 13,617.1 tokens/sec.
- Speedup: 5.69x.
- 1B-token ETA at the sustained rate: about 20.4 hours.

This is not a public inference benchmark comparison. It is not a claim that this card outperforms larger GPUs, hosted systems, or quantized inference stacks. The result is narrower: for this internal training stack, the local path moved from underfed and brittle to stable and high-utilization.

## Improvement Categories

The speedup came from categories of engineering improvements:

- more stable chart/non-chart handling;
- better packed-shard data flow;
- token-budget batching that keeps the device fed;
- lower-memory optimizer state;
- efficient attention backend selection;
- cheaper auxiliary heads;
- early length curriculum for stability and throughput.

The data-efficiency side also improved through Legacy Brain Crystallization. That does not make each optimizer step faster; it makes each useful training token carry more structure.

Exact implementation details, routing internals, fragile thresholds, and certain training procedures are intentionally withheld.

## Interpretation

The useful conclusion is internal and operational: a consumer GPU can now run meaningful proxy and 350M-scale method validation inside a practical local time budget. The project still requires strict heldout evaluation, shell-vs-model attribution, and the G5 bootstrap gate before any model checkpoint is treated as decision-grade.
