# Honest Specialists, Dishonest Holdouts — Notes From The v6 Audit Pass

### When the data split is the bug, not the model

---

This entry is a follow-up to the earlier post about the first Cluster Shell run. That earlier post described what was sitting on the GPU at the time. This post describes what *finished*, what *passed*, what *failed in instructive ways*, and what we learned about evaluation discipline when the model is small enough that the eval surface — not the architecture — becomes the thing under test.

We are publishing this while the next training round is still pending, so the post is honest about what we don't yet know.

---

## The headline result

After several iterations, the current state of the Cluster Shell is:

- Two specialists pass our promotion gates *strongly*, meaning they beat their majority baseline by a comfortable margin, predict more than one class, respond to feature perturbations, and survive bootstrap resampling against the baseline.
- Two specialists pass *weakly* — they beat the baseline on the original full-sized audit but their margins are small enough that a smaller spot-check loses the bootstrap lower bound. We carry them as caveat heads, not as router dependencies.
- Several specialists *failed in different ways*, each failure pointing at a different methodological lesson, which is the actual subject of this post.
- The full system — the Cluster Shell with deterministic routing and a deterministic veto — has never been run as a unified production cluster because we do not promote past the gate. The gate is currently telling us we are not done.

This is the second time in this project we have refused to ship something that looked like it was working. We are not arguing the discipline is fun. We are arguing the discipline is the *product*.

---

## Three families of failure, each instructive

We are not going to name the specific specialists or their accuracy numbers. The point is the failure *modes* and what they taught us about evaluating compact decision systems.

### Family 1 — The model gets too good, too fast

In one iteration, two of the specialists' training-time decision loss went to roughly zero within the first thousand steps and stayed there. Holdout accuracy was approximately 100%. Everyone on the team has seen this curve before; it never means what the loss says it means.

The model was not learning the underlying signal. It was using a derived feature in the input that was a deterministic function of the target. Even after we masked the *direct* label source from the prompt, the upstream features that *produced* that label were still present, and the head — which has nothing to do all day but minimize that loss — found them in a handful of steps.

The fix was to scrub the prompt down to raw price action only — no precomputed indicator labels, no categorical state strings, no signal-strength numerics — and force the model to reconstruct the signal from the same inputs the eval would later show it. After this rebuild, those specialists fell from "100%" into the honest weak-signal range we expected from the start. That is the right number. The 100% was the alarm.

**Lesson:** in any compact decision head, "the loss went to zero immediately" is *not* a celebration. It is an instruction to read the prompt and find what is leaking. The model is not your friend here; it is a very efficient cheat detector.

### Family 2 — The eval rewarded a trivial baseline

In another iteration, a specialist that *did* learn real signal still failed promotion because the natural class distribution in our holdout window was so skewed that "always predict the majority class" was a hard baseline to beat. The model was diversifying — it predicted multiple classes, it responded to perturbations, it had real signal under the bootstrap CI against random — but it could not beat the trivial baseline on raw accuracy alone.

We fixed this two ways. For the binary case, we rebuilt the corpus class-balanced so the trivial baseline was 50%, which made any real signal gate-passable. For the multi-class case, we rebuilt the holdout to span multiple non-contiguous time windows so that no single window's regime dominated the baseline.

**Lesson:** the verifier gate is allowed to refuse a specialist whose only edge is "predicting the dominant class when it happens." Real specialists must clear bootstrap-CI-above-majority on a holdout that *contains the minority classes*. Building a holdout that happens to omit a class is its own bug, not a feature of the underlying task.

### Family 3 — The split was leaking through symbol identity and date identity

This is the deepest of the three. We initially split train and holdout by a hash of `(symbol, date)`. We thought of this as a 5/95 random split. It was. But "random" doesn't mean "independent" when symbols and dates both repeat throughout the dataset.

What was happening: the holdout contained the same symbols as the train set on different dates. A model that learned "this specific symbol tends to do X" memorized that from hundreds of training rows for that symbol and applied the memorized pattern to the same symbol's held-out dates. We thought we were testing generalization. We were testing memorization of a per-symbol prior.

In another specialist, the label was a function of date alone — same date, same label across all symbols. Combined with full date overlap between splits, the model only had to memorize ~600 (date → label) mappings to "pass."

The fix was to rebuild every split *date-disjoint* with a purge gap of multiple trading days on each side of the holdout, so the model is now tested on dates it has never seen during training and was forbidden from seeing during training. For the specialist whose holdout window happened to contain only two of its three regime classes, we additionally added a second non-contiguous historical window so all classes were represented.

**Lesson:** in a financial time-series dataset, hash-based random splits are *almost certainly leaking* via at least one of (a) per-symbol memorization, (b) per-date memorization, (c) regime-period boundary effects. The only honest split for forecasting work is a date-disjoint forward split, with a purge gap on each side, and ideally with multiple windows to cover regime variance.

---

## What this means for the architecture

None of the failures above were architectural. The compact specialists are working as designed — when given clean data and an honest holdout, they learn what they should learn. What kept tripping us up was the *eval surface*.

This is an important inversion of the conventional wisdom. The usual story in compact AI is "your model is small, so it can't represent the function." In our experience the model can usually represent the function fine. The expensive bug is almost always upstream — in the corpus, in the prompt, in the split, in the gate.

Three concrete process changes we have made as a result:

1. **Every new corpus runs a deterministic leak probe** before it is allowed near a GPU. The probe searches the prompts for substrings that derive the label. If any are found, the prompt is rebuilt.
2. **Every train/holdout split is verified date-disjoint and (where applicable) symbol-disjoint** at corpus-build time. The build script writes an audit JSON whose `date_overlap` field must be zero or the corpus is rejected.
3. **Every gate is multi-part, not single-metric**: above-majority accuracy, degeneracy-probe (predictions must shift when input shifts), above-chance, bootstrap CI lower bound above majority, and no class collapse. A specialist that wins on any one and loses on the others is treated as a methodological failure, not a winner.

We treat the gate as adversarial. It is the only line of defense against a model that "passes" by using a shortcut nobody on the team has noticed yet.

---

## On the meta-pattern of "trying harder"

There is a recurring temptation in this work that we want to flag, because we keep falling into it and noticing only afterwards.

When a specialist fails its gate, the first reflex is to *tune the model*. Different learning rate. Longer warmup. Bigger version. New seed. We have done all of those. They rarely move the needle by more than a percentage point or two on a real eval — because, again, the model is not usually the bottleneck.

The reflex that does work, repeatedly, is to *go back to the data*. Look at what the prompt actually contains. Look at what the holdout actually represents. Look at whether the split is independent of the train. The answer is almost always upstream of where the failure was first observed.

We are not saying "data is all you need." We are saying that in a compact-cognition setting, where the model is small enough that its inductive bias is not an excuse, the data and the eval are the two surfaces where bugs live. The architecture is the thing you stop touching once it works.

---

## On the gates

A piece of vocabulary we have been refining: we talk about specialists as "strong," "weak/caveat," or "research-only." These are not vibes; they are gate outcomes.

- **Strong** means the specialist passes the full multi-part gate on the full-size holdout. We will put it behind the router and let it influence decisions.
- **Weak/caveat** means it passed the original full-size gate but a re-test at a smaller sample size lost the bootstrap-CI lower bound. The margin is real but thin. We carry the specialist on the bench; we do not treat it as a load-bearing input.
- **Research-only** means there is something about the corpus (typically a non-point-in-time data join) that disqualifies the result from production promotion even if the holdout score is good. We learn from these runs. We do not ship them.

The router does not launch until we have at least five strong heads. We currently have two. The remaining greenlit specialists are queued for a training round that is staged but not running yet. We will publish the result of that round when it lands — strong, weak, research, or fail.

---

## The honest summary

After several iterations and several rebuild cycles, we have:

- A working evaluation discipline that catches three distinct categories of leakage and refuses to promote specialists that pass on the wrong metric.
- A small handful of specialists that pass that discipline.
- A clear backlog of specialists whose corpora are now built and audited but whose training run is still pending.
- A standing rule that the router does not turn on until enough strong specialists exist to actually route between.

We have not built a production trading system on this work yet. We have built something more useful in the long run: a process that refuses to lie to us about whether we are making progress.

---

*Implementation specifics — exact gate thresholds, prompt templates, hyperparameters, corpus construction rules, point-in-time data plans, and the names and recipes of individual specialists — are intentionally withheld from this entry. The post is about the discipline, not the recipe.*

---

**Related posts in this series:**

- [The First Cluster Shell — Notes From A Live Run](cluster_shell_first_run.md) — what was on the GPU when the first cluster started training
- [When The Proxy Breaks](https://github.com/thron-j/qovaryx-ai-research/blob/main/research/when_the_proxy_breaks.md) — the prior post about why an internal proxy passed and a realistic eval refused the same run
- [Shell-Governed Cognition](shell_governed_cognition.md) — the architectural commitment a wrapper-as-architecture makes
- [Compact Frontier Architectures](compact_frontier_architectures.md) — why a committee of small models beats one larger model under local-sovereignty constraints
