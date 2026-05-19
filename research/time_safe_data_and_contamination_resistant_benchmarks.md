# Time-Safe Data and Contamination-Resistant Benchmarks

### Why most published results are quietly broken, and what it takes not to be

---

This entry is about the failure mode that is hardest to defend against, easiest to commit by accident, and most damaging to publish: a model that looks brilliant because it was, somewhere up the pipeline, allowed to see the future.

The financial AI literature is full of this failure. So is the general-purpose AI literature, and the academic literature, and the leaderboard literature. The mechanisms vary. The outcome is the same: a number that looks like a result is in fact a measurement of leakage, and the operator who acts on it discovers — usually too late — that the brilliance does not survive contact with a world the model is no longer allowed to peek at.

We have spent more engineering energy on this single class of problem than on any other. This entry describes the posture. The specific leak-detection harnesses, the data lineage policies, and the test-set custody procedures are not described.

## The forms contamination takes

Most discussions of data leakage stop at "don't put test rows in the training set." That is the easy case. The hard cases:

**Temporal leakage.** A feature computed today using information that was not available at the historical timestamp it claims to describe. A feature that uses a 200-day moving average is fine; a feature that uses a "this stock later split" flag is not. The leakage is silent because the model trains and evaluates without ever seeing a violated boundary — the violation happens at *feature construction* time, before the data ever reaches the model.

**Survivorship leakage.** Training on a universe of symbols that existed at the end of the period, not the symbols that existed at the start. The dead companies are gone, the bankruptcies have been quietly removed, and the model has learned a market in which nothing ever fails. Its decisions in the deployed regime will be calibrated to a fiction.

**Benchmark contamination.** A held-out set that is, transitively, in the model's pretraining corpus. The most common failure of large pretrained models on small benchmarks. The model is not generalizing; it is recalling. The published number is the recall.

**Pipeline leakage.** A normalizer, a filter, or a feature transformer fitted on the entire dataset before the train/test split. The test set, by the time the model touches it, has been informed by itself. The leakage is invisible because no test row appears in the training set — yet every test row has been used to shape the inputs the model saw during training.

**Selection leakage.** The eval set was filtered by a criterion that depends on the answer. The model's job was made easier by removing the rows where it would have failed. The headline is real on the surviving set and a fiction in deployment.

**Lookahead in metadata.** A row carries a label whose construction touched future state. The cleanest version: a "winning trade" tag computed from the outcome of the trade itself. The model is asked to predict whether the trade will win, given a feature that already encodes whether the trade will win.

We have hit every one of these. We have hit several of them more than once. Almost none of them announce themselves. Each one was caught — when it was caught — by harnesses we built specifically to assume the worst about our own data.

## The posture that catches them

The defensive posture has four pillars. Each is non-negotiable.

**Point-in-time correctness as a design assumption.** Every feature, every label, every join is constructed *as of* a specific historical timestamp. The pipeline carries the timestamp explicitly and refuses any computation that would require knowledge from after it. This is a discipline, not a check — it is enforced at the type level where possible and at the policy level otherwise. A row that does not declare its as-of timestamp is malformed and is rejected.

**Universe selection that does not edit history.** The set of entities used to train and evaluate at time *t* is the set of entities that existed at time *t*. Dead companies stay in the corpus. Bankruptcies stay in the corpus. The model has to learn that failure is possible, because failure is possible.

**Contamination-resistant benchmark custody.** A benchmark is not a file. It is an artifact maintained under a strict custody regime: who created it, when, from what cutoff, with what known exclusions, and how its hash compares to every prior version. The benchmark is constructed once and locked. It is not "improved." Any modification produces a new benchmark with a new hash, and the old benchmark is retired with its history intact.

**Adversarial harnesses, by default.** The pipeline assumes that any new feature, any new transform, any new label is leaking until proven otherwise. The harness's job is not to find leakage; it is to assume leakage is present and force the engineer to prove it isn't.

The combination of these four does not eliminate the failure mode. Nothing does. What it does is *force every failure into the open* — a leak that escapes the harness is, by construction, one we will find when it produces a result we cannot reproduce. We will find it expensively, but we will find it.

## What this costs

Discipline this strict is slow. Many promising-looking experiments die at the leak-detection stage and never get reported as wins. The development cadence is slower than a less paranoid lab's. The published numbers are smaller and less impressive. Reviewers used to a different posture may find our results underwhelming relative to the literature they read.

That cost is the entire point. The literature they read is overstated. A model whose claimed result evaporates the first time it is asked to act under conditions the developer did not curate is not a contribution. It is a leakage report wearing a benchmark hat.

## What we are willing to publish

We publish results when:

- The data lineage clears the contamination harness.
- The benchmark was locked before the model was trained.
- The point-in-time assumption survives every audit pass.
- The result is reproducible by the audit moat.
- The failure modes we know about are documented.

We do not publish when any of those fail, regardless of how strong the headline looks. The cost of publishing a contaminated result is much higher, in the long run, than the cost of not publishing at all.

## Why this matters outside finance

The framing of this entry is financial, because that is the domain in which leakage is most expensive. The discipline generalizes. Any system whose outputs will be acted on in a regime the developer cannot edit — medical, legal, operational, real-time, safety-critical — faces the same class of failures, with the same defenses required. Most of those fields are at the same point the finance literature was at a decade ago: they have not yet been forced, by costly enough mistakes, to take contamination seriously.

If you are building a decision system in one of those domains, this is the part of the discipline that is worth importing first.

## What to take from this

Treat your own data pipeline as hostile. Assume every feature is leaking until proven otherwise. Lock your benchmarks. Refuse the temptation to "fix" a benchmark that the model fails. Publish the audit, not just the score. Most of the impressive numbers in the field are not as impressive as they look; the small number of honest ones are worth much more.

## Related

- [Evaluation Discipline](evaluation_discipline.md) — the promotion ladder that uses fresh, custodied data.
- [The Audit Moat](audit_moat.md) — the replayable record that makes a leakage claim verifiable.
- [Execution Reality Layer](execution_reality_layer.md) — what is left of a result when the friction is honest.
- [TERMINOLOGY.md](../TERMINOLOGY.md) — *execution reality layer*, *verifier-governed inference*.

---

*Implementation details and certain training procedures are intentionally withheld.*

*Part 10 of an ongoing Veyrion AI devlog series. The specific leak-detection harnesses, data lineage policies, and test-set custody procedures are intentionally not described.*
