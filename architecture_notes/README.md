# Architecture Notes

Public-safe architecture notes for Bleeding Edge / Veyrion AI.

These notes describe the system shape without exposing exact shell logic, routing thresholds, weighting formulas, curriculum ratios, private dataset paths, or live training internals.

## Notes

- [model_as_subsystem.md](model_as_subsystem.md) - why the model is a subsystem rather than the whole intelligence.
- [eval_reproducibility_contract.md](eval_reproducibility_contract.md) - audit expectations for promotion-ready runs.

Related public canon:

- [../RESEARCH_INDEX.md](../RESEARCH_INDEX.md)
- [../TERMINOLOGY.md](../TERMINOLOGY.md)
- [../research/RESEARCH_INDEX.md](../research/RESEARCH_INDEX.md)

Implementation details and certain training procedures are intentionally withheld.
