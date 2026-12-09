# Notes — "DAPO: An Open-Source LLM Reinforcement Learning System at Scale"
**Authors:** Qiying Yu, Zheng Zhang, Ruofei Zhu, Yufeng Yuan, Xiaochen Zuo, Yu Yue et al. (ByteDance Seed; Institute for AI Industry Research (AIR), Tsinghua University; The University of Hong Kong) · **Venue/Year:** arXiv, March 2025 · **URL:** https://arxiv.org/abs/2503.14476 · **Type:** paper

## Summary
DAPO (Decoupled Clip and Dynamic sAmpling Policy Optimization) starts from the observation that a naive GRPO run on Qwen2.5-32B base reached only 30 on AIME 2024, against 47 for DeepSeek's reported R1-Zero-Qwen-32B, and that the published R1 report did not give enough detail to close the gap. The authors diagnose entropy collapse, reward noise from truncated samples and unstable length growth, and add four changes to GRPO: a decoupled, higher upper clip (Clip-Higher), dynamic sampling that keeps only groups with mixed outcomes, a token-level loss average, and overlong reward shaping. They also drop the KL term. Table 1 adds the changes one at a time and reaches 50 on AIME 2024 (avg@32) in half the training steps of the R1-Zero-Qwen-32B result. The code (on verl) and the DAPO-Math-17K dataset are released, which is why most later papers use DAPO as their baseline and why TRL's GRPO trainer uses its loss aggregation as the default.

## Key points
- **Starting point:** "In our initial GRPO run, we achieved only 30 points on AIME — a performance significantly below DeepSeek’s RL (47 points)."
- **Clip-Higher:** decouples ε_low = 0.2 from ε_high = 0.28. The argument is that the upper clip caps how far a low-probability "exploration" token can be raised in one update while barely limiting already likely tokens; raising ε_high slows entropy collapse.
- **Dynamic sampling:** groups where every response is right or every response is wrong have zero advantage under group normalization and contribute no gradient. DAPO keeps sampling until the batch is filled with groups whose accuracy is neither 0 nor 1; the paper reports it reaches the same performance faster despite the extra sampling.
- **Token-level loss:** GRPO averages the loss within each sample and then across samples, so a token in a long response gets less weight. DAPO averages over all tokens in the batch, which the authors say stops long gibberish or repetitive samples from escaping penalty and gives healthier length growth. This is the aggregation TRL now ships as `loss_type="dapo"` (its default).
- **Overlong reward shaping:** truncated samples are first masked out of the loss (Overlong Filtering), then given a length-aware penalty inside a 4,096-token buffer before the 20,480-token cap (expected maximum 16,384).
- **No KL:** "during training the long-CoT reasoning model, the model distribution can diverge significantly from the initial model, thus this restriction is not necessary."
- **Ablation (Table 1, AIME 2024 avg@32):** naive GRPO 30; + overlong filtering 36; + Clip-Higher 38; + soft overlong punishment 41; + token-level loss 42; + dynamic sampling 50. The token-level loss adds the fewest points but is credited with stability.
- **Hyperparameters:** AdamW, constant LR 1e-6 with 20-step warm-up; 512 prompts × 16 responses per rollout step; mini-batch 512, so 16 gradient updates per rollout step.
- **Data:** DAPO-Math-17K, 17K prompts whose answers were transformed to integers so a rule-based checker can grade them.
- **Monitoring advice (§4.3):** watch response length, reward, generation entropy and mean probability; training reward "often exhibits little correlation" with validation accuracy, a sign of overfitting.
- **Caveats:** one base model (Qwen2.5-32B), one domain (math with integer answers), and a single headline benchmark. Later controlled studies (Tricks or Traps, ScaleRL) find several of these tricks matter less, or differently, on other models and at larger compute; ScaleRL's CISPO and GSPO runs reached a higher asymptote than its DAPO loss.

## Verified quotes
- "In our initial GRPO run, we achieved only 30 points on AIME — a performance significantly below DeepSeek’s RL (47 points)." — https://arxiv.org/html/2503.14476
- "We identify that the upper clip can restrict the exploration of the policy, where making an ‘exploitation’ token more probable is much easier yet the probability of an unlikely ‘exploration’ token is too tightly bounded to be uplifted." — https://arxiv.org/html/2503.14476
- "Before training, we keep sampling until the batch is fully filled with samples whose accuracy is neither 0 nor 1." — https://arxiv.org/html/2503.14476
- "However, during training the long-CoT reasoning model, the model distribution can diverge significantly from the initial model, thus this restriction is not necessary." — https://arxiv.org/html/2503.14476
- "As for the Clip-Higher mechanism, we set the clipping parameter ε low to 0.2 and ε high to 0.28, which effectively balance the trade-off between exploration and exploitation." — https://arxiv.org/html/2503.14476
- "However, we find that the final reward on the training set often exhibits little correlation with the accuracy on the validation set, which indicates overfitting to the training set." — https://arxiv.org/html/2503.14476

## Why it matters for RL practitioners
DAPO is the reference open recipe for critic-free RL on verifiable rewards: every change is a few lines, each has an ablation, and the code and data are public. Take the ideas, not the exact numbers. Clip-Higher and dynamic sampling address problems you will see on any group-normalized run (entropy collapse and zero-gradient groups), the token-level average fixes a real length bias, and dropping the KL term is now common practice. But the gains in Table 1 come from one model family on integer-answer math, and later work shows the value of each trick depends on the model (base vs aligned) and on compute. Use DAPO as the baseline to beat, and monitor the four curves its §4.3 recommends.

## Themes
2 (algorithms) · 3 (RLVR & reasoning, open recipes) · 7 (overlong responses, reward noise) · 9 (compute efficiency)
