# Notes — "Stabilizing Reinforcement Learning with LLMs: Formulation and Practices"
**Authors:** Chujie Zheng, Kai Dang, Bowen Yu, Mingze Li et al. (Qwen Team, Alibaba) · **Venue/Year:** arXiv, December 2025 · **URL:** https://arxiv.org/abs/2512.01374 · **Type:** paper

## Summary
The paper asks a question most algorithm papers skip: why should a token-level surrogate loss improve a reward given per sequence at all? Its answer is that the usual token-level objective (REINFORCE with per-token importance weights) is a first-order approximation of the sequence-level objective, and the approximation holds only when the rollout policy and the policy being trained are close. Two things push them apart: numerical differences between the inference engine and the training engine, and policy staleness when a large batch is split into several gradient steps. That single condition explains why importance-sampling correction, clipping and, for MoE models, Routing Replay help. The authors test it on a cold-start model from Qwen3-30B-A3B-Base with FP8 inference and BF16 training (a deliberately large mismatch), using a minimal algorithm called MiniRL, over hundreds of thousands of GPU hours. On-policy, plain policy gradient with the training-inference IS correction was the most stable; adding length normalization lowered scores and removing the IS correction collapsed training. Off-policy, clipping and Routing Replay were both needed.

## Key points
- **Formulation:** the true objective uses a sequence-level IS weight π_θ(y|x)/μ_old(y|x); the token-level surrogate replaces it with per-token weights and is valid to first order only when π_θ is close to the rollout policy μ_old.
- **Two gaps:** for MoE, the token IS weight factors into a training-inference discrepancy term and a policy-staleness term (Eq. 6), and expert routing enters both.
- **MiniRL:** REINFORCE with a stop-gradient token IS weight, a group-mean baseline as the advantage (reward minus the group's mean, no std division), and a PPO-style mask that zeroes a token's gradient when its ratio leaves [1 − ε_low, 1 + ε_high] in the direction of its advantage (ε_high 0.27, ε_low 0.2), plus TIS with threshold 5 on the training-inference weight.
- **Setup:** binary math rewards, mini-batch of 1,024 responses (64 prompts × 16), maximum generation length 32,768, about 5 to 6 GPU hours per gradient step.
- **On-policy result:** MiniRL "achieves the best performance and training stability"; adding length normalization gives "suboptimal performance" though it stays stable; removing the training-inference IS correction "causes rapid training collapse and a sharp drop in entropy".
- **Length normalization is a bias:** the authors argue it breaks the first-order approximation, which matches Dr. GRPO's conclusion from a different argument and clashes with GRPO's and CISPO's original objectives.
- **Off-policy result:** with global batch 2, 4 and 8 times the mini-batch, Routing Replay and clipping are both needed for stability. R2 (replay the training engine's old routing) wins at low off-policiness and R3 (replay the inference engine's routing) at high.
- **Routing Replay has a cost:** it changes the target policy (Table 1), so it trades bias for a valid approximation; the paper does not claim it is free.
- **Cold start washes out:** once training is stable, long runs reach similar final performance regardless of cold-start initialization, which the authors use to argue effort belongs in RL stability rather than SFT details.
- **Monitoring:** track the training-inference KL and token entropy; collapses come with a sharp rise in the former.
- **Caveats:** one task family (math with binary reward), Qwen MoE models only, and comparisons to GRPO and CISPO are in an appendix under the authors' own formulation. The R3 conclusion contradicts an earlier paper, which the authors attribute to that paper's small scale and BF16 inference.

## Verified quotes
- "Specifically, through a first-order approximation, we show that this surrogate becomes increasingly valid only when both the training–inference discrepancy and policy staleness are minimized." — https://arxiv.org/html/2512.01374
- "MiniRL, i.e., the basic policy gradient algorithm with IS correction, achieves the best performance and training stability." — https://arxiv.org/html/2512.01374
- "Removing the training–inference IS correction causes rapid training collapse and a sharp drop in entropy." — https://arxiv.org/html/2512.01374
- "When off-policiness is small ( gbs = 2 × mbs ), R2 outperforms R3, while when off-policiness is large ( gbs = 4 × mbs and gbs = 8 × mbs ), R3 surpasses R2." — https://arxiv.org/html/2512.01374
- "In summary, we find that Routing Replay and clipping are necessary for stable off-policy training." — https://arxiv.org/html/2512.01374
- "Notably, once training is stabilized, prolonged optimization consistently yields comparable final performance regardless of cold-start initialization." — https://arxiv.org/html/2512.01374

## Why it matters for RL practitioners
This is the paper that turns the zoo of stability tricks into one rule: keep the policy you train close to the policy that sampled, in both numerics and staleness, and correct for whatever gap remains. Read it before choosing between GRPO, GSPO, CISPO and DAPO-style losses, because it explains which of their parts matter (IS correction and clipping) and which are biases (length normalization). Its practical defaults are cheap: always apply the training-inference IS correction (with truncation), drop length normalization, clip when you take several gradient steps per batch, and use Routing Replay for MoE when off-policy. Treat the specifics (R2 vs R3, thresholds) as results for Qwen MoE models on math until someone reproduces them elsewhere.

## Themes
2 (algorithms: objective, IS correction, clipping) · 8 (train/inference mismatch, MoE routing, async and off-policy training) · 9 (stable scaling)
