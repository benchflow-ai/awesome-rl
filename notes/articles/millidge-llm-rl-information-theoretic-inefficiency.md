# Notes — "How can LLM RL Work Despite Information-Theoretic Inefficiency"
**Authors:** Beren Millidge · **Venue/Year:** beren.io, 26 Jul 2026 · **URL:** https://www.beren.io/2026-07-26-How-Can-LLM-RL-Work-Despite-Information-Theoretic-Inefficiency/ · **Type:** blog

## Summary
Millidge starts from the puzzle that the Ord and Patel arguments leave open. By bits per token, policy-gradient RL should be orders of magnitude less efficient than pretraining, and rollouts are also costlier to generate than prefill. Yet in practice LLM RL moves a model from barely solving a task to solving it reliably in hundreds to thousands of steps, sometimes with visible gains in about ten, while iterative SFT on the model's own successful traces (which has pretraining-level bits per token) does worse. His explanation is about the objective rather than the data: RL's few bits all point at the loss you actually care about, while next-token prediction spends most of its bits on incidental tokens that act as noise with respect to task success. He frames this as signal-to-noise. Pretraining plateaus at an SNR-limited resolution (the same effect a learning-rate drop briefly relieves), and RL raises SNR sharply for one narrow objective, which produces fast, narrow, jagged gains. The bit poverty is still real, so RL only works on top of a strong base and can only move it a short distance in parameter space; that is why mid-training, which gets pass@k off zero and shortens the distance, has become central. The essay closes with a bias-variance account of why LLM RL is so sensitive to off-policy data and trainer/inference mismatch when Atari-era RL tolerated replay buffers, and a restatement of the bitter lesson in those terms.

## Key points
- The empirical facts the information argument must explain: fast RL gains on LLMs, RL beating iterative self-SFT, simple policy gradients beating value functions and replay buffers, and extreme sensitivity to staleness and numerical mismatch.
- Central claim: RL bits are few but "precisely targeted"; the RL loss is the loss you care about.
- SNR view: pretraining gradients include the task signal, but it is swamped by gradients for predicting every incidental token.
- Analogy: annealing the learning rate in pretraining also gives sudden gains within hundreds to thousands of steps, but spread over all of next-token prediction; RL concentrates the same effect on one task.
- Jaggedness follows from the objective: RL gives signal only on the rewarded tasks and none elsewhere.
- Patel's pass-rate point is accepted: RL needs a non-trivial starting pass rate, hence the rise of mid-training on data close to the target behaviour.
- Mid-training has two jobs: make pass@k non-zero, and minimise the number of bits RL must move.
- Classical RL from scratch had to supply every bit, which explains its sample inefficiency, why parameter scaling did not help it, and its exploration problems; LLM RL inherits a huge default policy from off-policy pretraining and "simply does not (yet) have to explore".
- Footnotes worth reading: PRMs "mostly add bias" in his reading of open releases; on-policy distillation gives many bits but many of them correct minor token choices, which is why it is mostly used to merge RL-trained specialists.
- Bias-variance: classical RL accepts off-policy bias to cut variance; a heavily pretrained LLM sits in a narrow valley where any bias is costly, so practice becomes variance reduction around an unbiased objective.
- Status: a personal hypothesis with no new experiments; he says "At least this is broadly how I am thinking about these things now."

## Verified quotes
- "However, empirically, reality works essentially the opposite way. Far from using information inefficiently, RL is vastly more sample efficient than pretraining." — https://www.beren.io/2026-07-26-How-Can-LLM-RL-Work-Despite-Information-Theoretic-Inefficiency/
- "Moreover, strong gains can be seen with RL in often as few as ten steps." — same URL
- "This means that RL gives vastly fewer bits, but these bits are precisely targeted." — same URL
- "An RL rollout only gives a single bit of information, but that bit is all signal" — same URL
- "This also explains why RL performance is ‘jagged’. The objective itself is jagged." — same URL
- "Firstly, it needs to propel the model into a regime where there is a reasonable pass@k success for RL to begin with." — same URL
- "LLM RL simply does not (yet) have to explore" — same URL
- "The bitter lesson essentially says that variance can be handled with more compute or data, while bias cannot." — same URL

## Why it matters for RL practitioners
It gives a working model for several things practitioners see daily and usually treat as folklore: why a few hundred RL steps change behaviour so much, why gains are narrow, why self-SFT on your own good rollouts underperforms RL, why small trainer/inference numeric mismatches can wreck a run, and why the quality of mid-training data decides whether RL starts at all. It is a hypothesis, not a result; nothing in it is measured. Use it to design checks (does a learning-rate drop on the task mixture recover part of the RL gain? does mid-training that raises pass@k shorten RL?) rather than as settled theory.

## Themes
1 (why RL now), 2 (algorithms: on-policy vs off-policy, PRMs), 8 (train/inference mismatch), 3 (elicitation and mid-training)
