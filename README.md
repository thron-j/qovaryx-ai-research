<!-- discord-banner -->
> ### 💬 Join the community
> **Discord:** [Join the JE Horizon Discord][je-horizon-discord] — builders training their own trading/finance models. Engineering, no signals. Get install help, share work, follow the Qovaryx research devlog.
<!-- /discord-banner -->

# Qovaryx AI — Public Research & Devlog

This repository is the public research surface of **Qovaryx AI**: an ongoing effort to build a frontier-grade decision system on consumer hardware, under the discipline of local sovereignty, compact cognition, and execution-aware evaluation.

---

## 🧠 Build on Qovaryx — random-init compact bases now public

The **trainable substrate** for the Qovaryx thesis is published on Hugging Face under Apache-2.0. These are random-init checkpoints — bring your own corpus, train on your own consumer GPU.

| Repo | Params | Fits in VRAM | Use case |
|---|---:|---:|---|
| **[tjarvis91/qovaryx-50m-scratch-base](https://huggingface.co/tjarvis91/qovaryx-50m-scratch-base)** | ~47M | <1 GB train / <0.5 GB inference | Architecture probe, CPU smoke, edge experiments |
| **[tjarvis91/qovaryx-350m-scratch-base](https://huggingface.co/tjarvis91/qovaryx-350m-scratch-base)** | ~352M | ~3 GB train / ~1.5 GB inference | Serious solo training, 12 GB cards |
| **[tjarvis91/qovaryx-1b-scratch-base](https://huggingface.co/tjarvis91/qovaryx-1b-scratch-base)** | ~1.05B | ~12 GB train / ~3 GB inference | 16 GB consumer card target |

Each repo ships: HF-compatible config, the architecture source, a custom 20,242-vocab BPE tokenizer, a nanoGPT-style quickstart trainer, and a model card with full training recipes. Load with `AutoModelForCausalLM.from_pretrained(..., trust_remote_code=True)`.

---

## Compact AI is not small AI

Frontier-scale models ask *how do we build the biggest intelligence possible?* Qovaryx asks the inverse: *how much disciplined intelligence can we extract per parameter, per watt, per GPU?*

| Dimension | Frontier closed (GPT-5, Claude, Gemini) | Frontier open (DeepSeek, Llama, Mistral, Qwen) | **Qovaryx** |
|---|---|---|---|
| **Primary philosophy** | Maximum general intelligence | Open-weight general foundation | Behavioral compression + corrective intelligence |
| **Infrastructure** | Multi-datacenter clusters | Multi-GPU enterprise / cloud | ✅ **Single consumer GPU** (RTX 4080 / 4090 / 5070 Ti / 5080 / 5090) |
| **Deployment** | Cloud / API only | Cloud or local (≥1× A100-class at the larger sizes) | ✅ **Local-first**, fits in 16 GB VRAM at every size |
| **Cost model** | Very high compute + ongoing API spend | Moderate-high compute, lower at inference | ✅ **Consumer-grade** — power bill + GPU you already own |
| **License** | Closed weights, ToS-gated | Open weights (license varies) | ✅ **Apache-2.0** weights + Apache-2.0 reference trainer |
| **Behavioral control** | Mostly emergent / safety-layer | Fine-tune dependent | ✅ **Deterministic shell + crystal governance** — explicit, not emergent |
| **Specialization strategy** | One giant universal model | General foundation, fine-tune downstream | ✅ **Modular specialists** composed via the same compact base |
| **Confidence handling** | Opaque token probabilities | Token probabilities | ✅ **Calibrated 4-class decision head** (action-gate-style classifier, optional) |
| **Multi-token prediction** | Generally next-token only | Generally next-token only | ✅ **MTP-K=4** built in (4-tokens-ahead joint head) |
| **FFN options** | Dense | Dense or MoE (frontier sizes) | ✅ **Pluggable**: dense SwiGLU / ternary BitNet-style / sparse low-rank MoE — config flag |
| **Attention** | MHA / GQA | GQA | ✅ **GQA** with configurable n_head : n_kv_head ratio |
| **Training tokenizer** | Provider-controlled | Provider-controlled | ✅ **You bundle it** (20,242-vocab BPE shipped; replaceable) |
| **Vision input** | Provider plugin | Provider plugin | ✅ **Optional raw-pixel chart-patch encoder** — switchable per-row at train time |

✅ = something Qovaryx provides out of the box on the scratch-base release.

This is not a claim that Qovaryx beats GPT-5 on MMLU — it will not. **It is a claim that the right shape of small can do real work where the right shape of huge is unavailable, unaffordable, or unowned.**

### One RTX 5070 Ti. No datacenter. No investors. Built from scratch.

---

## Start here

- **[research/RESEARCH_INDEX.md](research/RESEARCH_INDEX.md)** — philosophy, full devlog article list, and a note on what is intentionally withheld.
- **[RESEARCH_INDEX.md](RESEARCH_INDEX.md)** - root map for GitHub readers.
- **[TERMINOLOGY.md](TERMINOLOGY.md)** — concise definitions of the named concepts referenced across the devlog.

## What this repository is

Qovaryx AI is an active frontier / local-AI research project. The devlog series covers:

- **Local sovereign AI** — systems that run on hardware the operator owns, on a corpus the operator controls, with an audit trail the operator can read end to end.
- **Compact cognition** — density per stored bit, routing per active parameter, structure per training row as the units of progress.
- **Verifier-governed inference** — the wrapper around the model is part of the architecture, not a deployment afterthought.
- **Adaptive compute** — the model decides how hard to think on a per-decision basis.
- **Execution-aware intelligence** — gross alpha is not a result; numbers that don't survive realistic friction are not published as if they did.
- **Intelligence per watt** — the only honest unit of progress in a power-, memory-, and bit-constrained system.

## What this repository is *not*

This is a public devlog and architecture-notes surface. **The HF scratch-base checkpoints above are the only code/weights artifacts.** No training corpus, eval gold, verifier source, or shell logic is published here.

**Implementation details and certain training procedures are intentionally withheld.** That includes — but is not limited to — exact training recipes, routing heuristics, shell logic, weighting formulas, curriculum mixing ratios, verifier internals, and the specific gating thresholds that make any given component work in practice. The framings are publishable; the internals are not.

The published surface is intended to establish timestamped research attribution and continuity. The internal repository, code, weights, and operational artifacts remain private.

## Cadence

New entries are added as the work warrants. Previously published entries may be revised when their claims are sharpened or falsified; revisions are dated.

## Support the work

If this research is useful to you and you want to support the next training run: **[ko-fi.com/tjarvis91](https://ko-fi.com/tjarvis91)** -- never gated, never required.

## License

Prose in this repository is released under [CC BY 4.0](LICENSE). You may quote and reference with attribution to *Qovaryx AI / Bleeding Edge*. The underlying implementation, training corpora, and operational artifacts are not licensed for any use. The HF scratch-base checkpoints linked above are released under Apache-2.0 on Hugging Face.

---

*Qovaryx AI is an ongoing research effort. The work is in motion. The claims are provisional. The constraint is the point.*

## Attribution

Credit for the original research prose.

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Please retain the Qovaryx AI / Bleeding Edge credit described above.

```bibtex
@misc{jarvis2026qovaryxairesearch,
  author = {Jarvis, Thomas D.},
  title = {Qovaryx AI Research},
  year = {2026},
  url = {https://github.com/thron-j/qovaryx-ai-research},
  note = {Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju
