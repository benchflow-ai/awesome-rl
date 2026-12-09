# Notes — "How Well Does RL Scale?"

**Authors:** Toby Ord · **Venue/Year:** tobyord.com, 20 October 2025 · **URL:** https://www.tobyord.com/writing/how-well-does-rl-scale · **Type:** blog

## Summary
Ord estimates the return on RL training compute from the only frontier curves OpenAI has shown. In the o1 announcement's twin plots, both x-axes span about two orders of magnitude, and the RL-training panel's slope is about half the inference-scaling panel's. Inference scaling takes AIME from about 20% to 80% over 100x, so RL training would need about 10,000x for the same climb. He checks this against the o3 training curve (o1 and o3 together go from about 26% to 88% over four orders of magnitude) and against OpenAI's o1-to-o3 and o3-to-GPT-5 token-efficiency charts. His conclusion is that RL was a bargain only because it started from a tiny fraction of pre-training compute, and that once RL compute matches pre-training, each further 10x of RL costs close to 10x total training. A companion essay, "The Extreme Inefficiency of RL for Frontier Models" (September 2025), gives the information-theoretic mechanism: pre-training gives a few bits of signal per token, while RL on long episodes gives at most about one bit per episode of thousands to millions of tokens. Epoch AI's reply (Jean-Stanislas Denain, February 2026) accepts the framing and disputes the strength of the 10,000x figure.

## Key points
- **Method:** compares slopes on log-x plots whose axis numbers were removed; the reasoning is geometric, not a fitted law.
- **Rule of thumb he derives:** 10x RL is worth about 3x inference; 10,000x RL is worth about 100x inference; RL needs twice as many orders of magnitude for the same gain.
- **Cross-check:** o3 is said to use about 10x o1's RL compute, which should equal about half an order of magnitude more inference on o1; he reads OpenAI's performance-per-token charts as consistent with that.
- **Extrapolation to a GPT-generation jump:** combining his ratio with estimates that 1,000x inference matches 100x training, he puts a GPT-level jump at roughly 1,000,000x RL compute, which he calls infeasible.
- **Why it paid so far:** RL started from a small fraction of pre-training compute; in his illustrative example, going from 1% to 10% of pre-training compute (1.01x to 1.1x total) is a 10x RL increase that raises total training cost only slightly.
- **Grok 4:** he reads xAI's launch chart as showing RL compute near pre-training compute, the point where further RL scaling becomes expensive.
- **Mechanism (companion essay):** for episodes of 10,000 tokens or more, RL yields less than 0.0001 bits per generated token, against about 3 bits per token late in pre-training.
- **Epoch's objections:** the data are a few points read off unlabelled plots; algorithms change the slope (ScaleRL's recipe has more than twice GRPO's slope in ScaleRL's comparison); early o-series RL was probably not tuned for compute efficiency; and the per-use inference cost of a given capability falls by very roughly 5 to 10x per year.
- **Where the 2026 evidence stands:** Cursor reports Composer 1.5's RL compute exceeded its base model's pre-training compute with continued gains, and Reflection's Beam report says capabilities kept improving with RL compute with no plateau. Neither gives a slope, so neither settles the 10,000x question.

## Verified quotes
- "a 10,000x scaling of RL is required to get the same performance boost as a 100x scaling of inference" — https://www.tobyord.com/writing/how-well-does-rl-scale
- "In general, to get the same benefit from RL-scaling as from inference-scaling required twice as many orders of magnitude." — https://www.tobyord.com/writing/how-well-does-rl-scale
- "Yet despite the poor scaling behaviour, RL training has so far been a good deal. This is solely because the scaling of RL compute began from such a small base compared with the massive amount of pre-training compute invested in today’s models." — https://www.tobyord.com/writing/how-well-does-rl-scale
- "In contrast, training models using RL on machine-checkable tasks requires a long chain of thousands or even millions of tokens before revealing to the model a single bit of information." — https://www.tobyord.com/writing/inefficiency-of-reinforcement-learning
- "The x-axis numbers are removed, we’re reading slopes off a small number of data points, and scaling trends are frequently sensitive to details we don’t have access to from the outside." — Jean-Stanislas Denain, https://epoch.ai/gradient-updates/how-persistent-is-the-inference-cost-burden
- "And the RL scaling data we have is still thin, so I would treat the 10,000x figure with a grain of salt." — Jean-Stanislas Denain, https://epoch.ai/gradient-updates/how-persistent-is-the-inference-cost-burden

## Why it matters for RL practitioners
Read it for the question it forces, not for the 10,000x number: what does a 10x increase in RL compute buy, measured in the inference tokens you would otherwise spend at test time? Practitioners can answer this for their own runs, which Ord could not do for OpenAI's. Plot the RL training curve on a log-compute axis next to a test-time scaling curve on the same benchmark, and compare the slopes. ScaleRL-style fits make that comparison cheap. Epoch's reply is the right check on over-reading: the slope depends on the recipe, and the only frontier data points are from 2024 and early 2025.

## Themes
9 scaling RL compute · 1 why RL now · 3 RLVR & reasoning (RL versus inference scaling)
