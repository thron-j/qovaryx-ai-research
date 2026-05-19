# Veyrion AI — Terminology

Concise definitions of the named concepts referenced across the Veyrion AI research devlog. Each term is internal vocabulary developed inside the Bleeding Edge research repository; the framing is publishable, the implementations are not.

For the full devlog series, see [research/RESEARCH_INDEX.md](research/RESEARCH_INDEX.md).

---

### Legacy Brain Crystallization

A training-data discipline in which the structural law of a domain is compressed into a small, high-density corpus and trained before any large, noisy replay corpus is introduced. The model learns the rules first and treats the noise as context, not as the source of structure. See [research/legacy_brain_crystallization.md](research/legacy_brain_crystallization.md).

### Shell-Governed Cognition

An architectural stance in which the verifier wrapper surrounding the model is treated as a first-class component, not a post-deployment filter. Decisions are gated, vetoed, and accepted by an explicit shell whose behavior is independently measurable. See [research/shell_governed_cognition.md](research/shell_governed_cognition.md).

### Sparse Cognition

The general principle that not every input deserves the same compute. A system practicing sparse cognition routes cheap inputs through cheap paths, reserves heavier reasoning capacity for inputs that justify it, and exposes that decision as part of the system's audit trail. See [research/adaptive_compute_architecture.md](research/adaptive_compute_architecture.md).

### Compact Frontier Architecture

A parameter system designed from the first commit for a fixed local envelope — consumer GPU, finite VRAM, finite watts. Quantization, low-rank routing, and ternary or compressed weight representations are architectural commitments, not afterthoughts. See [research/compact_frontier_architectures.md](research/compact_frontier_architectures.md).

### Storage-Aware Intelligence

The discipline of treating stored bits as a scarce, costed resource. Every parameter must justify its footprint, every cached embedding must justify its disk, and the question "what does this byte buy us?" is asked at design time, not at deployment. Closely related to compact frontier architecture.

### Verifier-Governed Inference

The runtime form of shell-governed cognition. A deployed decision is only emitted after passing an explicit verifier path that can be audited, replayed, and falsified. The verifier is not a passive monitor; it has the authority to refuse.

### Weighted Learning Density

A measure of how much useful structure a training row contributes per token consumed. High-density rows compress the law of a domain; low-density rows replay noise. The goal of curriculum design under this lens is to maximize learning density, not row count.

### Intelligence Per Watt

The headline unit of progress for a sovereign local system. Not parameter count, not token count, not benchmark score — how much useful, audited, decision-grade cognition can be extracted from a fixed envelope of stored bits, active compute, and electricity. See [research/ai_without_big_data_centers.md](research/ai_without_big_data_centers.md).

### Train The Law Before The Noise

The operational maxim behind legacy brain crystallization. Structural rules are taught first, on the smallest corpus that can carry them. Large-scale noisy replay is permitted only after the law is in place. The model never has to *recover* the law from the noise.

### Execution Reality Layer

The post-decision pipeline that subjects a model's output to realistic execution friction — transaction cost, slippage, capacity, regime — before any result is treated as alpha. Gross numbers that survive only because they ignored the execution reality layer are not published as alpha here. See [research/execution_reality_layer.md](research/execution_reality_layer.md).

### EVO20 Training Genome

A staged, verifier-first curriculum specification for growing cognition in named phases rather than dumping a shuffled token soup at a transformer. Phase boundaries, mixing ratios, and graduation conditions are explicit, falsifiable, and auditable. The published material describes the framing; phase budgets and mixing ratios are withheld. See [research/evo20_training_genome.md](research/evo20_training_genome.md).

---

*Implementation details and certain training procedures are intentionally withheld.*
