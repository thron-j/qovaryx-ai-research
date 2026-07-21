# Head Architecture Advances — Qovaryx 3.0

*2026-07-20 · Qovaryx Team*

Between the beta public build in June and the 3.0 milestone in July, the Qovaryx specialist cluster went through a level of restructuring we hadn't attempted before. The count went up. The *authority* went down. Both were the point.

## The core change: authority tiers, not just heads

In earlier versions, every specialist head that scored a signal was, implicitly, allowed to influence an order. That was fine when we had a small handful of heads. It stopped being fine as the cluster grew, because a head with good in-sample metrics but weak out-of-sample transfer could silently distort dispatch.

3.0 introduces an explicit four-tier authority taxonomy. Every head is classified into one of these tiers — and the tier is what determines whether a head can influence a live order, block one, or only be logged for telemetry:

- **REAL_VALIDATED_SCOPED.** Full order authority, but only over a named consumer strategy. Has to pass out-of-sample tests on real market data across multiple regimes. The bar is high; not many heads clear it.
- **SYNTH_VALIDATED_SHADOW.** Passed on high-quality synthetic-data proxies but not yet on real forward samples. Runs in shadow: logged, compared to the live decision, never mutating orders. Automatically promotable when the drift ledger accumulates enough real observations.
- **VERIFIED_FORECAST_CONTEXT.** Head produces a forecast signal (volatility distribution, breakout probability, etc.) that other strategies can consume as feature input, but the head itself cannot dispatch or block anything.
- **OFFLINE_FORECAST_ADVISORY.** Research-only. Written to telemetry, visible in the app for humans reviewing decisions, but touches no live path whatsoever.

Nothing overrides an order without a signed head → consumer → mutation contract. That contract is written down, versioned, and enforceable at code review time.

## What changed in the training tempo

Over roughly six weeks we ran a large batch of new head hypotheses through a batch-graded testing pipeline. Every hypothesis had to survive the same funnel:

1. **CPU screen** on a fixed feature snapshot. Cheap. Kills a majority of ideas in an hour.
2. **Paired-lift test** against the current-best head for its slot. If it doesn't add unique lift over the existing head, it dies.
3. **Consumer-space replay** — simulate what would have happened if this head had been in the dispatch pipeline for the last five years of real-market conditions. This is where most of the survivors get demoted from execution-authority candidate to shadow.
4. **Regime-conditioned stress** — does the head hold up in bull, bear, high-vol, and low-vol regimes? A head that's phenomenal in one regime and neutral-to-bad in the others gets scoped to only fire in its regime.

The heads that survived all four gates are what ship in 3.0. The heads that died along the way are documented, dated, and archived off the active model path — because knowing what didn't work is as much of the moat as knowing what did.

## The rehab queue

A subtler advance: we now formally rehab heads that failed the first time. Some of the most valuable production heads today are v2 or v3 of an idea whose v1 was rejected. The rehab-queue methodology is deliberate — take a failed head, analyze *why* it failed (feature coverage gap? overfit regime? label leakage? contract mismatch?), rebuild with the specific fix, and re-run the full funnel. Some rehabs get promoted. Some get permanently retired with documented cause of death.

## The retirement discipline

3.0 also retired heads. Specifically: heads whose out-of-sample edge collapsed once we finished a proper leakage audit; heads whose training data turned out to be contaminated by split-adjustment glitches; heads whose signal only worked in synthetic labels and evaporated on real-chain replay. Every retirement is dated and reasoned in the internal registry.

What's on the outside — a "sovereign cluster" that dispatches across a set of shipping strategies — is the survivor set. What isn't on the outside is the count of what we tried and killed. That count is much larger, and it is the reason we trust the survivor set.

## The wiring around the heads

3.0 also wired up previously-dormant safety features that had been sitting in the codebase unused. Earnings blackout, event-impact blackout, options-flow disagreement gate, VIX regime priority multiplier, head-voted-no-trade veto, cheap volume/gap scanner pre-filter, symbol tier exclusions. Each one had been coded but never plumbed to the dispatch pipeline. 3.0 plumbed them all, and deleted a large amount of dead-code paths that made the codebase harder to audit.

## The through-line

> The best head architecture isn't the one with the most heads. It's the one with the most heads that *earned their spot* and the most retired heads whose failures you can point to.

Model architecture is a photocopiable commodity. A cluster with a written, dated retirement history is not.

The next post covers [the data moat](the_data_moat_20260720.md) — the corpora we built to grade all of this on.

---

*Framing published; recipes withheld. Not financial advice.*
