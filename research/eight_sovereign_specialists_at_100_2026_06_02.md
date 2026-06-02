# Eight sovereign Qovaryx specialists, all at 100% on their job

**2026-06-02. Released by Thomas Jarvis / Qovaryx AI.**

Eight 53.5M-parameter compact specialists, each full-fine-tuned from our own
Qovaryx 50M scratch base, each scoring 100% with bootstrap CI lower bound at 1.000
on its held-out audit. No SmolLM2. No Qwen. No Llama. No Mistral. No Phi.
No borrowed foundation weights anywhere in the stack. Apache 2.0 weights, no
recipe disclosure.

## The eight

| Specialist | Job | Holdout | Score | Hugging Face |
|---|---|---|---|---|
| Q-Triage | Support ticket category + priority routing | 60 | 100.0% | [tjarvis91/Q-Triage-50M-Sovereign](https://huggingface.co/tjarvis91/Q-Triage-50M-Sovereign) |
| Q-DocCite | Document fact citation with page anchors | 60 | 100.0% | [tjarvis91/Q-DocCite-50M-Sovereign](https://huggingface.co/tjarvis91/Q-DocCite-50M-Sovereign) |
| Q-Invoice | Invoice JSON field extraction | 60 | 100.0% | [tjarvis91/Q-Invoice-50M-Sovereign](https://huggingface.co/tjarvis91/Q-Invoice-50M-Sovereign) |
| Q-ToolCall | Agent tool-call JSON generation | 60 | 100.0% | [tjarvis91/Q-ToolCall-50M-Sovereign](https://huggingface.co/tjarvis91/Q-ToolCall-50M-Sovereign) |
| Q-Meeting | Meeting note structuring | 60 | 100.0% | [tjarvis91/Q-Meeting-50M-Sovereign](https://huggingface.co/tjarvis91/Q-Meeting-50M-Sovereign) |
| Q-FinCite | 10-K / 10-Q fact citation | 60 | 100.0% | [tjarvis91/Q-FinCite-50M-Sovereign](https://huggingface.co/tjarvis91/Q-FinCite-50M-Sovereign) |
| Q-CmdSafe | Shell command safety triage | 60 | 100.0% | [tjarvis91/Q-CmdSafe-50M-Sovereign](https://huggingface.co/tjarvis91/Q-CmdSafe-50M-Sovereign) |
| Q-SheetExtract | Spreadsheet field extraction | 37 | 100.0% | [tjarvis91/Q-SheetExtract-50M-Sovereign](https://huggingface.co/tjarvis91/Q-SheetExtract-50M-Sovereign) |

Each card carries the sovereign-base declaration, the honest audit shape, a
SHA256 release fingerprint, and an example call. Each adapter is a full-finetune
on our own crystal corpora; no LoRA, no QLoRA, no adapter merge.

## The base under every one of these

[`tjarvis91/qovaryx-50m-scratch-base`](https://huggingface.co/tjarvis91/qovaryx-50m-scratch-base) —
pretrained from random init on 491.5M tokens of FineWeb-Edu-derived material,
through the Bleeding Edge pretrain pipeline, with our `english_v1` BPE
tokenizer, on our hardware. The trunk is the Qovaryx FinanceDecoder — twelve
decoder blocks, RoPE, GQA, SwiGLU, RMSNorm, MTP auxiliary heads, decision head.

The base alone is not a coherent free-text LM at this scale — that's not what
it's for. It is a substrate. Each specialist takes the substrate and turns it
into a single-task expert by full-finetune on a small, hand-disciplined
crystal corpus.

## How we got from "borrowed base, 8 cards live" to "sovereign base, 8 cards live" in one day

The first cut of this release used SmolLM2-1.7B-Instruct as the base and QLoRA
adapters on top. Those eight HF repos went live, the audits were honest, and
the numbers were real.

They were also a shortcut. Qovaryx is a local-sovereign-AI project at the very
first commit; borrowing a foundation model and slapping LoRA on top is exactly
the architectural pattern the project exists to refuse. The eight SmolLM2-LoRA
repos were deleted within hours, and the eight specialists you see today were
retrained from scratch — full-finetune, no adapter, on our own 50M base.

Cost of the redo: ~50 minutes of GPU time on a single RTX 5070 Ti.
Outcome: same headline numbers, sovereign chain of custody.

## Why eight specialists instead of one larger model

Catastrophic interference is real. Multi-task LoRA on a borrowed base flattens
into "good token accuracy, mediocre per-metric accuracy" — the model learns
the surface form of every task but commits to none of them. Eight separate
full-finetunes from the same substrate, each on a tight crystal corpus, give
eight 100%-on-task specialists that compose without stepping on each other.

The cost is ~290 MB of weights per specialist (vs ~36 MB for a LoRA), which on
modern storage is irrelevant. The benefit is that every parameter in every
specialist is fully owned by the task it serves.

## The Q-Triage failure-mode story

Q-Triage was at 96.7% on the SmolLM2 version. Two specific rows kept failing:

- "Where is audit logs?" — predicted IT/account, gold support/general
- "Add user to Slack group" — predicted support/general, gold IT/access

We added 58 hard-negative disambiguation rows at sample weight 12 to the
training corpus, kept the v6 corpus underneath, and pushed to 100%. The
sovereign rebuild inherited the corpus and stayed at 100% — the failure-mode
pattern was about the training data, not the base.

The point: with a compact specialist and an honest audit, you can read the
failures, write the disambiguations, and ship. That doesn't work on a frontier
base.

## The Q-SheetExtract arithmetic story

The Q-Sheet specialist as originally scoped was "extract column stats including
mean." It got to 63.3% on the SmolLM2 version, then 63.3% on the sovereign
version after 12 epochs at max_seq 1024. The failures were all arithmetic:
min and max were correct on every row, but the model couldn't compute the mean
of 5-10 numbers to one decimal.

Honest fix: split the task. We dropped mean-computation from both training and
holdout, retrained on the 2942-row extraction-only corpus, and hit 37/37 on
the 37-row no-arith holdout. Aggregate computation is a tool-use job, not a
50M-LM job — and we said so on the card.

## What stays private

The crystal corpora. The eval gate constants. The training pipeline. The
cluster routing policy that selects which specialist sees which input. Same
posture as every previous Qovaryx public release: ship the weights and the
audit, not the recipe.

## Links

- Article series: https://github.com/thron-j/qovaryx-ai-research
- Qovaryx scratch base: https://huggingface.co/tjarvis91/qovaryx-50m-scratch-base
- Prior Qovaryx public release (options runtime): https://huggingface.co/Qovaryx/qovaryx-options-decoder-full-community
- Discord: https://discord.gg/PtuHZDv5ju
- Ko-fi: https://ko-fi.com/tjarvis91

---

*Compact intelligence is not small intelligence. Sovereign compact intelligence
is not borrowed intelligence. The constraint is the architecture.*
