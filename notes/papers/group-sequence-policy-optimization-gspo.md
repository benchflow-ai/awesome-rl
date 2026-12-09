# Notes — "Group Sequence Policy Optimization"
**Authors:** Chujie Zheng, Shixuan Liu, Mingze Li, Xiong-Hui Chen, Bowen Yu, Chang Gao, Kai Dang, Yuqiong Liu, Rui Men, An Yang, Jingren Zhou, Junyang Lin (Qwen Team, Alibaba) · **Venue/Year:** arXiv, July 2025 · **URL:** https://arxiv.org/abs/2507.18071 · **Type:** paper

## Summary
GSPO argues that GRPO's instability on large models and long responses comes from its importance weights, not from tuning. GRPO multiplies a sequence-level advantage by per-token importance ratios computed from a single sample each, which adds noise that grows with length and is amplified by clipping; the authors observed collapses that reverting checkpoints and retuning could not undo. GSPO replaces the token ratios with one length-normalized sequence ratio, s_i = (π_θ(y_i|x)/π_old(y_i|x))^(1/|y_i|), and clips, rewards and optimizes per sequence. On a cold-start model from Qwen3-30B-A3B-Base it trains more efficiently than a tuned GRPO baseline even though it clips about two orders of magnitude more tokens, and it removes the need for Routing Replay when training MoE models. The authors credit it for gains in the Qwen3 models, and it is now an option in verl and TRL; Qwen's later SAPO builds on it.

## Key points
- **Diagnosis:** the GRPO objective is called "ill-posed" because a token-level importance weight from one sample cannot perform the distribution correction importance sampling is meant to do; the noise "progressively accumulates with increased response length".
- **Principle:** "the unit of optimization objective should match the unit of reward". Rewards are given per response, so the ratio and the clip should be per response too.
- **Length normalization:** the sequence ratio is the geometric mean of token ratios, so a few large token changes do not swing it and responses of different lengths can share one clip range.
- **Clip ranges are tiny:** 3e-4 (left) and 4e-4 (right) for GSPO, versus 0.2 and 0.27 for the tuned GRPO baseline, because the sequence ratio is length-normalized.
- **Clipping paradox:** GSPO clips far more tokens yet learns faster, which the authors take as evidence that GRPO's token-level gradients are noisy.
- **Token weighting:** GSPO weights all tokens of a response equally, removing GRPO's uneven per-token weights as a source of instability.
- **MoE:** after each update about 10% of experts activated for the same rollout change in the 48-layer Qwen3-30B-A3B-Base, which makes token ratios volatile. GRPO needed Routing Replay (caching the old policy's routing) to converge; GSPO did not.
- **Infrastructure:** sequence likelihoods tolerate training/inference precision differences better, so GSPO could in principle use the inference engine's likelihoods and skip recomputation, which helps partial rollouts and multi-turn RL.
- **GSPO-token:** a variant that keeps the sequence-level ratio's value but allows token-specific advantages, for settings such as multi-turn RL; with equal advantages it matches GSPO.
- **Setup:** each rollout batch is split into four mini-batches, so most updates are off-policy relative to the sampler, which is the regime where the ratio matters.
- **Caveats:** the comparisons are Qwen-internal (Qwen3 MoE models, Qwen-chosen benchmarks) and the paper links no code, though verl and TRL implement it; independent comparisons such as ScaleRL found GSPO and CISPO close to each other and both above DAPO, and later Qwen work (SAPO) replaces GSPO's hard sequence clip with a soft gate because one off-policy token can zero out a whole sequence's gradient.

## Verified quotes
- "In this paper, we identify that the instability of GRPO stems from the fundamental misapplication and invalidation of importance sampling weights in its algorithmic design." — https://arxiv.org/html/2507.18071
- "The failure of the token-level importance weight points to a core principle: the unit of optimization objective should match the unit of reward ." — https://arxiv.org/html/2507.18071
- "Once the collapse occurs, resuming training is unavailing, even when reverting to a previous checkpoint and meticulously tuning hyperparameters (e.g., the clipping ranges), extending generation length, or switching the RL queries." — https://arxiv.org/html/2507.18071
- "In GSPO, we set the left and right clipping ranges in Equation ( 5 ) to 3e-4 and 4e-4, respectively." — https://arxiv.org/html/2507.18071
- "This counter-intuitive finding — that clipping a much larger fraction of tokens leads to superior training efficiency — further indicates that GRPO’s token-level gradient estimates are inherently noisy and inefficient for sample exploitation." — https://arxiv.org/html/2507.18071
- "For example, with the 48-layer Qwen3-30B-A3B-Base model, after each RL gradient update and for the same rollout sample, there are roughly 10% of the experts activated under the new policy π θ that are different from those under the old policy π θ old ." — https://arxiv.org/html/2507.18071

## Why it matters for RL practitioners
If you train MoE models or long responses and see GRPO collapse, GSPO is the first thing to try: switching is one setting in verl or TRL (`importance_sampling_level="sequence"`), and it removes the Routing Replay machinery. The deeper lesson is the unit-matching principle, which also explains why sequence-level and token-level corrections behave differently under train/inference mismatch (see the Qwen formulation paper in 2c). Two cautions. The clip range has a different scale than GRPO's, so do not reuse 0.2. And a hard sequence-level clip discards every token of a sequence that drifts, which is what SAPO and CISPO each address in different ways; ScaleRL's controlled comparison put GSPO and CISPO close together.

## Themes
2 (algorithms) · 8 (MoE RL infrastructure, train/inference mismatch) · 9 (scaling RL compute)
