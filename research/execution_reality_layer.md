# The Execution Reality Layer

### Why gross alpha is fake, and what it takes to publish a number that survives contact

---

This is the final entry in the series and the one we have been most reluctant to write, because it is the entry where we have to be brutally honest about what most published trading-model results actually mean. Including, at times, our own.

The thesis is simple and ugly: **directional precision is not the same as tradability, and almost nobody reports the difference.** When you account for realistic execution friction — slippage, spread, market impact, fill quality, the cost of being wrong about liquidity — the vast majority of "alpha" in the academic and hobbyist literature evaporates. The model was never trading. It was scoring a paper exercise on data that does not charge for being touched.

We are not exempt from this. We have had results that looked great until we ran them through a realistic cost model, and then they did not look great anymore. The discipline of confronting that gap is what we want to describe.

## The 10bps cliff

The cost gate we hold ourselves to is 10 basis points per directional call. That is not punitive. It is the *low end* of what a real retail account will pay across spread, slippage, and execution friction on the kind of names a small-account system actually trades. Institutional execution can be tighter. Most published systems are not running institutional execution.

10bps does not sound like much. It is a cliff.

Consider a system that makes 82 directional calls over an evaluation window. Each call eats 10bps of cost. That is 820bps of friction to overcome. A system whose per-call edge is 5bps loses 5bps × 82 = 410bps and then pays 820bps in friction, for a net of negative 1230bps. The system *looked* like it had a positive directional accuracy. It still loses money.

This is the math that kills most "frontier" trading-model results. The model is correct slightly more often than chance. The cost model is not. The cost model wins.

## Directional precision vs. tradability

The distinction we now treat as load-bearing:

**Directional precision** is how often the model is right about which way the market moves. It is easy to measure and easy to make impressive. A model with 60% directional precision on a balanced dataset sounds excellent. It is also, frequently, untradable.

**Tradability** is whether the model's calls produce net positive P&L after realistic costs. It depends on directional precision, average edge per call, call frequency, and friction. Tradability is what determines whether the system is worth deploying. It is the only metric that matters.

The gap between these two is where most published trading-model alpha lives — and where most of it dies on contact.

We now report both. Directional precision is the easy number. Tradability under 10bps is the honest one. When we publish a result, the 10bps net composite is the headline. Anything reported without execution costs is, in our internal vocabulary, "paper" — and paper is not allowed to ship.

## What broke

We have written before in our internal audits that an earlier version of our system, evaluated honestly under 10bps friction, did not clear the cost gate. The directional precision was real. The tradability was not. The mechanism was simple and instructive: too many directional calls, each with too little per-call edge, eaten alive by cumulative friction.

The repairs that survived were specific:

- An out-of-distribution detector that abstains on the calls least likely to carry edge. Far fewer trades, much higher per-call precision, net positive at 10bps.
- An event-surprise gate that refuses to trade against large adverse moves already in progress. Removes a small number of calls, but they were the worst-EV calls in the set.

What did not survive: most of the variants we tried. We ran a 90-point grid search over policy parameters. Most points did not clear 10bps. The cost gate is unforgiving, and the unforgiving nature is the point.

## Market friction as truth

We have come to think of execution cost not as an obstacle but as **a truth-telling layer**. It is the thing that distinguishes systems that found a real pattern from systems that found a statistical artifact. Spurious signals do not survive 10bps. Real ones, if they exist at all, do.

This is similar in spirit to how the **shell governs cognition** at inference time and how **verifiers govern training**. The execution layer is the runtime version of the same discipline: deterministic, mechanical, unflattering, and impossible to argue with. The friction does not care how impressive the loss curve was. The friction charges the same regardless.

That hardness is valuable. A research culture that publishes only gross alpha is a research culture that has no way to tell its real discoveries from its overfit ones. A research culture that publishes net-of-friction numbers — and that holds itself to those numbers as the only number that ships — has a much better falsification discipline.

## Adversarial evaluation

The execution reality layer is the runtime test. There is a training-time analogue: adversarial market evaluation.

An adversary is trained with the explicit objective of generating plausible-but-pathological market trajectories on which the policy fails. "Plausible" is enforced by a discriminator. "Pathological" is the reward. The policy is then scored not just on historical data but on the adversary's worst-case rollouts.

This catches a class of failure that historical evaluation cannot: scenarios that never appeared in history but are physically realistic, and that the policy will eventually encounter. Most trading systems break in exactly these regions, because they were never trained to handle them.

We will not publish the adversary's internals. The principle is publishable: **the policy must survive contact with scenarios that were not in the training distribution, and the adversary is what generates them.**

## What honesty actually costs

Adopting the execution reality layer as a hard constraint has been expensive. Many things we wanted to ship did not pass. Many ideas that looked beautiful on the loss curve did not generate net edge under cost. A meaningful fraction of our 350M and 1B candidate variants got killed by the cliff.

We think this is the correct cost to pay. The alternative — publishing paper alpha that does not survive deployment — is worse for the field and worse for the operator who tries to use it. The number of trading systems in the world that look impressive on screenshots and lose money in practice is, charitably, most of them. We refuse to be one of them.

## Why this matters

The execution reality layer is the bridge between research and consequence. Without it, every other piece of the system is a beautiful exercise in pattern fitting. With it, the system either survives contact with the actual market or it does not, and the answer is mechanical and honest.

This is the discipline that distinguishes a serious frontier effort from a stylized one. Anyone can show a loss curve. Anyone can show directional precision. The interesting question is: **what is the net composite under 10bps of friction, on fresh data, after correcting for the number of variants you tried?** Most published systems will not answer that question. Most of them cannot.

A system that can answer it honestly — even when the honest answer is uncomfortable — is the only kind of system worth building.

## What comes next

This is the closing entry of the current series, but the work is far from finished. The pieces we have described — compact cognition, crystallized memory, shell-governed inference, adaptive compute, compact architectures, the EVO20 genome, and the execution reality layer — are *components* of an ongoing research effort, not a finished product.

The next phase of public writing will move from architectural devlogs to result devlogs. We will publish the bootstrap tests. We will publish the 10bps net composites. We will publish the failures alongside the wins, because the discipline only matters if the failures are visible.

We expect some of what we believe today to turn out wrong. We expect the cost cliff to keep killing variants. We expect the shell to keep being load-bearing in ways the model does not yet replicate. We expect the curriculum to keep being more important than the parameter count.

We do not expect to give up the constraint. AI without big data centers is not a sacrifice. It is a research frontier with its own discoveries, its own discipline, and — if we are right — its own future. We will keep building inside it, and we will keep writing about what we find.

Thanks for reading.

## Related

- [Shell-Governed Cognition](shell_governed_cognition.md) — the upstream filter whose decisions reach this layer.
- [EVO20 Training Genome](evo20_training_genome.md) — execution-aware phases at the curriculum level.
- [AI Without Big Data Centers](ai_without_big_data_centers.md) — why a sovereign system has to own its execution surface as well.
- [TERMINOLOGY.md](../TERMINOLOGY.md) — *execution reality layer*, *intelligence per watt*.

---

*Implementation details and certain training procedures are intentionally withheld.*

*Part 7 of an ongoing Veyrion AI devlog series. The work is in progress, the results are provisional, and the failures are part of the record.*
