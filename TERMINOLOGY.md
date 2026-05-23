# Qovaryx AI - Terminology

Concise definitions of the named concepts referenced across the Qovaryx AI research devlog. Each term is internal vocabulary developed inside the Bleeding Edge research repository; the framing is publishable, the implementations are not.

For the full devlog series, see [research/RESEARCH_INDEX.md](research/RESEARCH_INDEX.md).

## Core Architecture Terms

### Legacy Brain Crystallization

A training-data discipline in which the structural law of a domain is compressed into a small, high-density corpus and trained before any large, noisy replay corpus is introduced. The model learns the rules first and treats the noise as context, not as the source of structure.

Related: [Train The Law Before The Noise](#train-the-law-before-the-noise), [Weighted Learning Density](#weighted-learning-density), [EVO20 Training Genome](#evo20-training-genome). See [research/legacy_brain_crystallization.md](research/legacy_brain_crystallization.md).

### Shell-Governed Cognition

An architectural stance in which the verifier wrapper surrounding the model is treated as a first-class component, not a post-deployment filter. Decisions are gated, vetoed, and accepted by an explicit shell whose behavior is independently measurable.

Related: [Verifier-Governed Inference](#verifier-governed-inference), [Model-As-Subsystem Architecture](#model-as-subsystem-architecture), [Execution Reality Layer](#execution-reality-layer). See [research/shell_governed_cognition.md](research/shell_governed_cognition.md).

### Execution Reality Layer

The post-decision pipeline that subjects a model's output to realistic execution friction before any result is treated as alpha. Gross numbers that survive only because they ignored transaction cost, slippage, capacity, or regime are not promoted as decision-grade results.

Related: [Verifier-Governed Inference](#verifier-governed-inference), [Shell-Governed Cognition](#shell-governed-cognition), [Intelligence Per Watt](#intelligence-per-watt). See [research/execution_reality_layer.md](research/execution_reality_layer.md).

### EVO20 Training Genome

A staged, verifier-first curriculum specification for growing cognition in named phases rather than dumping a shuffled token soup at a transformer. Phase boundaries, source roles, and graduation conditions are explicit, falsifiable, and auditable. The published material describes the framing; phase budgets and mixing ratios are withheld.

Related: [Legacy Brain Crystallization](#legacy-brain-crystallization), [Weighted Learning Density](#weighted-learning-density), [Train The Law Before The Noise](#train-the-law-before-the-noise). See [research/evo20_training_genome.md](research/evo20_training_genome.md).

### Adaptive Compute Architecture

A runtime architecture in which compute is allocated according to input difficulty and decision stakes rather than spent uniformly. Cheap cases take cheap paths; uncertain or high-impact cases are allowed more reasoning budget and leave a compute trace.

Related: [Sparse Cognition](#sparse-cognition), [Intelligence Per Watt](#intelligence-per-watt), [Shell-Governed Cognition](#shell-governed-cognition). See [research/adaptive_compute_architecture.md](research/adaptive_compute_architecture.md).

### Compact Frontier Architecture

A parameter system designed from the first commit for a fixed local envelope: consumer GPU, finite VRAM, finite watts. Quantization, low-rank routing, sparse activation, and compressed weight representations are architectural commitments, not afterthoughts.

Related: [Storage-Aware Intelligence](#storage-aware-intelligence), [Sparse Cognition](#sparse-cognition), [Local Sovereign AI](#local-sovereign-ai). See [research/compact_frontier_architectures.md](research/compact_frontier_architectures.md).

### Storage-Aware Intelligence

The discipline of treating stored bits as a scarce, costed resource. Every parameter must justify its footprint, every cached artifact must justify its disk, and the question "what does this byte buy us?" is asked at design time, not at deployment.

Related: [Compact Frontier Architecture](#compact-frontier-architecture), [Intelligence Per Watt](#intelligence-per-watt).

### Sparse Cognition

The general principle that not every input deserves the same compute. A system practicing sparse cognition routes cheap inputs through cheap paths, reserves heavier reasoning capacity for inputs that justify it, and exposes that decision as part of the system's audit trail.

Related: [Adaptive Compute Architecture](#adaptive-compute-architecture), [Compact Frontier Architecture](#compact-frontier-architecture).

### Weighted Learning Density

A measure of how much useful structure a training row contributes per token consumed. High-density rows compress the law of a domain; low-density rows replay noise. The goal of curriculum design under this lens is to maximize learning density, not row count.

Related: [Legacy Brain Crystallization](#legacy-brain-crystallization), [EVO20 Training Genome](#evo20-training-genome), [Train The Law Before The Noise](#train-the-law-before-the-noise).

### Local Sovereign AI

An AI system whose deployment, training data, runtime behavior, and audit trail remain under the operator's control. The working assumption is local ownership first: no silent dependency on a remote model API, hidden telemetry path, or unavailable cloud service.

Related: [Intelligence Per Watt](#intelligence-per-watt), [Compact Frontier Architecture](#compact-frontier-architecture). See [research/ai_without_big_data_centers.md](research/ai_without_big_data_centers.md).

### Intelligence Per Watt

The headline unit of progress for a sovereign local system: how much useful, audited, decision-grade cognition can be extracted from a fixed envelope of stored bits, active compute, and electricity.

Related: [Local Sovereign AI](#local-sovereign-ai), [Adaptive Compute Architecture](#adaptive-compute-architecture), [Storage-Aware Intelligence](#storage-aware-intelligence). See [research/ai_without_big_data_centers.md](research/ai_without_big_data_centers.md).

### Train The Law Before The Noise

The operational maxim behind legacy brain crystallization. Structural rules are taught first, on the smallest corpus that can carry them. Large-scale noisy replay is permitted only after the law is in place.

Related: [Legacy Brain Crystallization](#legacy-brain-crystallization), [Weighted Learning Density](#weighted-learning-density).

### Model-As-Subsystem Architecture

The model is treated as one component inside a governed decision system rather than the whole intelligence. The surrounding shell, data contracts, verifiers, monitors, ledgers, and execution layer are part of the architecture and must be measured independently.

Related: [Shell-Governed Cognition](#shell-governed-cognition), [Verifier-Governed Inference](#verifier-governed-inference), [Execution Reality Layer](#execution-reality-layer).

### Verifier-Governed Inference

The runtime form of shell-governed cognition. A deployed decision is only emitted after passing an explicit verifier path that can be audited, replayed, and falsified. The verifier is not a passive monitor; it has the authority to refuse.

Related: [Shell-Governed Cognition](#shell-governed-cognition), [Execution Reality Layer](#execution-reality-layer), [Model-As-Subsystem Architecture](#model-as-subsystem-architecture).

---

Implementation details and certain training procedures are intentionally withheld.
