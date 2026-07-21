# The Data Moat — Qovaryx 3.0

*2026-07-20 · Qovaryx Team*

People ask us: "how do you compete with the frontier labs on model quality when your training budget is 1% of theirs?" The honest answer is that model architecture is not where the fight is won. The fight is won on *data that nobody else has bothered to collect, curate, and grade*. That's the moat.

## The corpora that sit behind the specialist cluster

Every head Qovaryx ships was trained and graded against a stack of proprietary corpora we assembled over the last year. In broad strokes:

- **Multi-decade daily equity corpus.** Thousands of US stocks and hundreds of ETFs, daily OHLCV going back multiple decades. Tens of millions of bars. Enough coverage to grade a strategy across every regime that has actually happened, not just the last five bull years.
- **Real options-chain snapshots.** Multi-year full-chain history for a targeted set of highly liquid names. Contract-level detail: bid/ask/sizes, IV, all Greeks, open interest. The kind of data that is normally paywalled at $300+ per symbol-year.
- **Multi-symbol option-PnL labels.** We take real chains and label them with app-faithful payoff outcomes for each of our strategy templates: what would this iron condor have paid? what would this long call have paid? Every candidate signal has a ground-truth PnL to grade against — not a synthetic proxy, not a Black-Scholes approximation.
- **Synthetic bridges.** Where real chain data doesn't exist (older years, less-liquid names), we generate synthetic option prices with a properly calibrated model — and then run a *label-bridging* validation to confirm the synthetic distribution matches the real one where they overlap. Heads that pass on synthetic get flagged `SYNTH_VALIDATED_SHADOW` until real forward samples confirm.
- **Intraday minute-bar snapshots.** Selected symbols with minute-resolution OHLCV going back several years for intraday-sensitive heads.
- **Chart composites.** Rendered chart PNGs used for vision-adapter training on our earlier vision lineage — a training input that most competitors don't have because they don't ship a vision head at all.
- **Decision-outcome corpus.** Every autonomous decision the app makes for consenting users writes an outcome record to a local anonymous training corpus. It never leaves the machine. Weekly, that corpus can be re-aggregated in a privacy-preserving way to grade whether the deployed heads are drifting.

What we're not going to publish: the exact snapshot dates, the specific symbol enumeration, the label functions, or the label-bridging validation code. Those are the moat.

## The grading discipline

Data is only a moat if you use it properly. Two rules govern every training run:

- **Leakage scrubbing.** Every training set is audited for label leakage before a single training epoch runs. When we found in June that a chunk of our earlier synthetic labels was contaminated by split-adjustment glitches, we retracted the affected heads and re-labeled the corpus. The heads that survived the re-audit are the ones running in 3.0.
- **Holdouts stay holdouts.** We keep multiple holdout slices reserved solely for final eval. If a training script even reads a holdout file during a training loop, our CI catches it. This is boring engineering discipline — and it is what separates a research artifact from a production model.

## Why the moat compounds

Every week we spend adding new labeled samples, new regimes, new failure cases into the corpora is a week that a competitor who is fine-tuning a foundation model on public data cannot make up. Public options data ends where somebody paywalled it. Our corpora start with what's public, add what we've paid for, and add what we've labeled ourselves — the last of which is not for sale at any price.

This is why we take the "no recipe leakage" policy so seriously in our writeups. We publish the framing (what we tried, what we retired, why). We do not publish the labeling function, the specific eval slices, or the exact feature sets that survived the funnel. That's the recipe. The recipe is the moat.

> Model architecture is a photocopiable commodity. A well-graded corpus of things that actually happened is not.

See the companion post on [how the specialist cluster evolved](head_architecture_advances_20260720.md) using this data foundation.

---

*Framing published; recipes withheld. Not financial advice.*
