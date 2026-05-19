# Veyrion AI — Public Audit Summaries

This directory holds the public-facing audit summaries that accompany the [Veyrion AI research devlog](../RESEARCH_INDEX.md).

## What lives here

Each entry is a concise, dated audit summary that establishes timestamped attribution for a finding or a milestone. Audits answer four questions:

1. **What was claimed.** The publishable framing.
2. **What was measured.** The metric, the sample, the comparison.
3. **What was withheld.** The implementation surface that is intentionally not published.
4. **What changed as a result.** The downstream decision or revision.

Operational logs, raw artifacts, and the internal audit corpus live in the parent repository's `/audits` directory. This subdirectory is the public surface only.

## File convention

```
YYYY-MM-DD_short_topic.md
```

Filenames are dated to preserve research continuity. Once published, an audit summary is not deleted; it is revised in place with a dated revision note when the underlying claim sharpens or is falsified.

## Adding a new audit

1. Copy the template structure (claim / measurement / withheld / consequence).
2. Cross-link the related research article(s) under [`../`](../).
3. Append the standard disclaimer.

---

*Implementation details and certain training procedures are intentionally withheld.*
