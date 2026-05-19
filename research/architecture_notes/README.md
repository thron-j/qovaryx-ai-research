# Veyrion AI — Architecture Notes

Short technical notes on design decisions made inside the [Veyrion AI research](../RESEARCH_INDEX.md) program.

## What lives here

Architecture notes are smaller and more focused than devlog articles. Each note documents a single decision, the constraint that forced it, the alternative that was rejected, and the audit reference that supports it. They are the connective tissue between the long-form devlog and the working repository.

A useful architecture note answers:

1. **What was decided.**
2. **Under what constraint.**
3. **What was rejected, and why.**
4. **What evidence supports the decision.** (audit reference, internal log, or bootstrap result)
5. **What is intentionally not described.** (implementation surface, threshold, recipe)

## File convention

```
YYYY-MM-DD_short_topic.md
```

Notes are dated and revised in place with a dated revision note when superseded. Superseded notes are not deleted — research continuity matters more than tidiness.

## Adding a new note

1. State the decision in one sentence at the top.
2. State the constraint.
3. State what was rejected.
4. Link the supporting audit or research article in `../` or `../audits/`.
5. Append the standard disclaimer.

---

*Implementation details and certain training procedures are intentionally withheld.*
