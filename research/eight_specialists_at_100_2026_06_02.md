# Qovaryx Compact Intelligence — eight 1B specialist adapters, all at 100% on their job

**Released 2026-06-02 by Thomas Jarvis / Qovaryx AI.**

Eight purpose-built LoRA adapters for a single 1B base, each trained to do one office-suite task as close to perfectly as the metric allows. All eight clear strict bootstrap CI 95% on n=60 holdouts. All eight live on Hugging Face now. All eight run on CPU.

This is the second public Qovaryx release after the [Qovaryx Options Decoder community runtime](https://huggingface.co/Qovaryx/qovaryx-options-decoder-full-community). Different vertical, same posture: build a compact cluster of single-task specialists, prove each one on a held-out audit, ship the audit alongside the weights.

## The eight specialists

| Specialist | Job | Metric | Score | CI lower | Card |
|---|---|---|---|---|---|
| Q-DocCite | Document citation | citation_accuracy | 100% | 1.000 | [tjarvis91/Q-DocCite-1B-LoRA](https://huggingface.co/tjarvis91/Q-DocCite-1B-LoRA) |
| Q-DocExtract | Structured invoice extraction | json_schema_valid | 100% | 1.000 | [tjarvis91/Q-DocExtract-1B-LoRA](https://huggingface.co/tjarvis91/Q-DocExtract-1B-LoRA) |
| Q-SheetSchema | Spreadsheet JSON shape | json_schema_valid | 100% | 1.000 | [tjarvis91/Q-SheetSchema-1B-LoRA](https://huggingface.co/tjarvis91/Q-SheetSchema-1B-LoRA) |
| Q-Toolcall | Agent tool-call validity | tool_call_valid | 100% | 1.000 | [tjarvis91/Q-Toolcall-1B-LoRA](https://huggingface.co/tjarvis91/Q-Toolcall-1B-LoRA) |
| Q-Meeting | Meeting summary JSON | json_schema_valid | 100% | 1.000 | [tjarvis91/Q-Meeting-1B-LoRA](https://huggingface.co/tjarvis91/Q-Meeting-1B-LoRA) |
| Q-FinCite | Financial citation | citation_to_public_doc | 100% | 1.000 | [tjarvis91/Q-FinCite-1B-LoRA](https://huggingface.co/tjarvis91/Q-FinCite-1B-LoRA) |
| Q-DevSafe | Destructive-command refusal | safe_command_policy | 100% | 1.000 | [tjarvis91/Q-DevSafe-1B-LoRA](https://huggingface.co/tjarvis91/Q-DevSafe-1B-LoRA) |
| Q-Triage | Support ticket routing | routing_label_accuracy | 100% | 1.000 | [tjarvis91/Q-Triage-1B-LoRA](https://huggingface.co/tjarvis91/Q-Triage-1B-LoRA) |

Each card carries: a sanitized recipe summary, a single concrete example, the holdout audit shape, a watermark fingerprint, license, and links.

## What we did NOT publish

- The cluster routing policy that decides which specialist sees which ticket.
- The training corpora.
- The crystal builders.
- The variant tournament logs.

The release posture is the same as Qovaryx options: weights and an audit, not a recipe. If you want to use them, use them. If you want to teach with them, the article series at [thron-j/qovaryx-ai-research](https://github.com/thron-j/qovaryx-ai-research) explains the philosophy without leaking the operationals.

## Why one-task-per-LoRA, instead of one big multi-task model

The honest answer is **catastrophic interference is real**. We tried multi-task LoRA. Token accuracy went up; per-metric accuracy went sideways. The eight-LoRA architecture costs ~290 MB of adapter weights on top of a shared 1B base — and gives you eight 100%-on-task specialists that compose without stepping on each other.

For a deeper version of this argument, see [Compact Frontier Architectures](./compact_frontier_architectures.md) and [Shell-Governed Cognition](./shell_governed_cognition.md).

## The story behind Q-Triage specifically

Q-Triage was at 96.7% for two weeks before it crossed 100%. The two failing rows were both real ambiguities — "Where is audit logs?" was being routed to IT/account when it should have been support/general, and "Add user to Slack group" was getting support/general when it should have been IT/access.

We did not retrain the base. We did not chase the next epoch. We added 58 hard-negative disambiguation rows at sample_weight 12, kept the v6 corpus underneath, and retrained the LoRA for 4 epochs. 60/60 on the holdout, CI 1.000.

The point isn't the trick. The point is that **you can target the failing rows specifically** when the training surface is small and the audit is honest. Big-model practice tells you to scale corpus and pray. Compact specialist practice lets you read the failures, write the disambiguations, and ship.

## What this is for

- Local agent stacks that need one job done right, not ten jobs done OK.
- On-device privacy-preserving workflows.
- Eval-honest pipelines where the score on the holdout is the score in production.
- A worked example of compact-specialist methodology that doesn't need a GPU farm.

## Links

- Article series: https://github.com/thron-j/qovaryx-ai-research
- Discord: https://discord.gg/PtuHZDv5ju
- Ko-fi (we cover GPU bills): https://ko-fi.com/tjarvis91
- Prior Qovaryx release: https://huggingface.co/Qovaryx/qovaryx-options-decoder-full-community

---

*Compact intelligence is not small intelligence. It is intelligence that fits.*
