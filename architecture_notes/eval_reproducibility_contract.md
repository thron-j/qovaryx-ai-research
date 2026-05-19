# Eval And Reproducibility Contract

Promotion-ready runs must be reconstructable without loading private implementation details into public docs. Every serious run should have enough metadata to answer:

- what model configuration was trained;
- what tokenizer and data shard were used;
- what corpus and shard hashes anchor the input data;
- what optimizer, precision mode, batch settings, and curriculum phase were active;
- what hardware envelope was used;
- what checkpoints were produced;
- what audit file records the run;
- what eval status, if any, exists.

This contract supports the promotion ladder:

- small proxy learning sanity before larger runs;
- equal wall-clock comparisons before architecture promotion;
- fresh heldout directional checks before trusting action behavior;
- shell-relative bootstrap gates before claiming decision-grade improvement.

The contract does not publish exact formulas, thresholds, routing rules, or phase ratios. It records enough to make internal work reproducible and public claims falsifiable.

Implementation details and certain training procedures are intentionally withheld.
