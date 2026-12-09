# Notes — "RL is even more information inefficient than you thought"
**Authors:** Dwarkesh Patel · **Venue/Year:** dwarkesh.com, 17 Nov 2025 · **URL:** https://www.dwarkesh.com/p/bits-per-sample · **Type:** blog

## Summary
Patel splits learning efficiency into samples per FLOP and bits per sample. The first term was already known to be bad for RL (a whole trajectory of tens of thousands of tokens before one reward), a point Toby Ord had made. His addition is the second term. With supervised learning a sample at pass rate p teaches -log(p) bits; with a binary reward it can teach at most the entropy of a coin with bias p. Plotted on a log scale of pass rate (since each order of magnitude of pass rate costs about the same compute under power-law scaling), RL is information-dense only in a thin slice near the end of training when the model already passes often. Early in training the gradient is also high-variance: either no rollout succeeds or one success produces a spike. From this one model he derives several familiar facts: curriculum matters for RL but not pretraining, self-play works because it holds the pass rate near 50%, value functions and process rewards are attempts to raise sample or bit density, and RLVR looks like it only elicits base-model capabilities because without a decent starting pass rate it cannot learn at all. He ends with a worry about jaggedness, that policy gradients amplify simple heuristics that get sampled and lose the general strategy that rarely does, and with the observation that humans learn far more from an episode than its one-bit outcome.

## Key points
- Decomposition: Bits/FLOP = Samples/FLOP × Bits/Sample; RL loses on both terms, and the second has been under-discussed.
- Bound: at most Entropy(p) bits per sample from a binary reward, versus -log(p) for a supervised label.
- On a linear pass-rate axis RL looks competitive for half the range; on a log axis (the compute-weighted view) its useful region is "this tiny slice at the very end of training".
- Low pass rates also mean noisy gradients; pretraining has the mirror problem late in training, when irreducible loss dominates (he guesses this is why batch sizes grow during pretraining).
- Practical reading: keep models in the pass-rate band where RL learns; pretraining and inference scaling both raise the pass rate.
- Curriculum: "often essential for RL" while not especially helpful in pretraining.
- Self-play keeps the opponent near your level, so the pass rate sits near 50%.
- Dense proxies: value functions improve samples/FLOP; process reward models improve bits/sample (he notes DeepSeek-R1 §4.2 on why PRMs have been hard).
- The bits RL does deliver are valuable: they target the task directly and include the thinking trace that recovers from mistakes, which pretraining text lacks.
- Elicitation: RLVR can only amplify what the base model already samples at some rate; Move 37 (self-play AlphaGo) is the counterexample he grants.
- Jaggedness hypothesis: simple heuristics get sampled and reach fixation while the general policy of "stepping back and making tasteful judgements" is rarely sampled.
- Caveat: the argument is an upper bound on information, not a measurement of what models learn; Beren Millidge's 2026 reply argues the targeted bits have much higher signal-to-noise than next-token bits.

## Verified quotes
- "What I haven’t heard people talk about is the other term in our equation: Bits/Sample. And for most of training, the information density per sample is way way lower for RL." — https://www.dwarkesh.com/p/bits-per-sample
- "The regime where RL has comparable information density per sample to pre-training is this tiny slice at the very end of training, when you’ve got a pretty reasonable model anyways." — https://www.dwarkesh.com/p/bits-per-sample
- "It’s been noted that curriculum learning in not especially helpful for pretraining, but often essential for RL." — https://www.dwarkesh.com/p/bits-per-sample *(sic: "in" for "is" in the original)*
- "By the way, now we can understand all these claims about how RLVR is only eliciting the capabilities already latent in the pretrained model. Of course that’s the case. If the pretrained model didn’t have a high enough pass rate to begin with, then RL would have atrocious bits/sample, and thus not be able to learn at all." — https://www.dwarkesh.com/p/bits-per-sample
- "When you’re doing policy gradient rollouts, this more complex general policy is extremely unlikely to be ever be sampled, whereas the simple heuristic policy does get sampled and grows in frequency until it reaches fixation." — https://www.dwarkesh.com/p/bits-per-sample
- "Maybe we should be asking, how do humans wring out the buckets of information from the environment?" — https://www.dwarkesh.com/p/bits-per-sample

## Why it matters for RL practitioners
It turns a slogan ("RL is sample-inefficient") into a rule you can use when building data: a task that the policy never solves, or always solves, teaches almost nothing per rollout. That is the theory behind filtering prompts to intermediate pass rates, dynamic sampling that drops all-correct and all-wrong groups, and curricula that track the model's level. Be careful with the stronger reading. The bound says how much a binary reward can carry, not how much the model actually learns, and it ignores that the reward is aimed at the behaviour you care about. Read it together with Ord (the compute side) and Millidge (the reply).

## Themes
1 (why RL now), 2 (algorithms: variance, dense rewards), 5 (curricula and difficulty), 3 (the elicitation debate)
