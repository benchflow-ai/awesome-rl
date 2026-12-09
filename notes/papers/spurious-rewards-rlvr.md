# Notes — "Spurious Rewards: Rethinking Training Signals in RLVR"
**Authors:** Rulin Shao, Shuyue Stella Li, Rui Xin, Scott Geng et al. (University of Washington, Ai2, UC Berkeley) · **Venue/Year:** arXiv June 2025, revised February 2026 · **URL:** https://arxiv.org/abs/2506.10947 · **Type:** paper

## Summary
The paper replaces the ground-truth reward in a standard GRPO run with progressively worse signals (majority vote, a format reward for any `\boxed{}` answer, a reward for one specific incorrect answer, and a coin flip) and finds that all of them lift Qwen2.5-Math on MATH-500, with random rewards giving 21.4 points against 29.1 for the real reward. The same signals give little or negative change on Llama3 and OLMo2. The explanation has two parts. First, a behaviour Qwen2.5-Math already favours, "code reasoning" (writing the solution as Python without executing it), is strongly predictive of accuracy, and every reward, even random, pushes its frequency from 65% to over 90%. Second, GRPO's clipping term is biased toward tokens the model already finds likely, so even zero-information rewards produce a consistent update in the direction of the model's prior; without clipping, random rewards give no average gain. The paper's own conclusion is practical: test RLVR methods on several model families and use spurious rewards as a dummy baseline, because Qwen-only gains may not reflect any new capability.

## Key points
- **Reward ladder:** ground truth, majority vote over 64 rollouts, format reward, a majority-voted incorrect label, and a reward of 1 half the time at random; trained on DeepScaleR data for 300 steps with otherwise identical settings.
- **Headline numbers:** on Qwen2.5-Math-7B, random rewards give +21.4 points on MATH-500 against +29.1 for ground truth.
- **AIME:** on AIME 2024 the format reward (+10.3) approaches ground truth (+15.3) and random and incorrect rewards both give +10.2; on AIME 2025, written after every tested model's knowledge cutoff, ground truth shows a clear advantage and other rewards give between -0.4 and 4.5 points.
- **Model dependence:** the same weak and spurious rewards fail to help at least one other family each, and are flat or harmful on Llama3 and OLMo2; models already RL post-trained gain little from any reward (Appendix J).
- **Code reasoning:** answers that reason in Python reach 60.9% accuracy against 28.0% without it; spurious-reward training drives code-reasoning frequency from 65% to over 90%.
- **Causal check:** prompting or rewarding code reasoning directly also raises Qwen2.5-Math accuracy, and compound rewards that refuse any answer containing Python cut some of the spurious gains on Qwen2.5-Math-7B (the format reward stops helping) but not all of them (Appendix F).
- **Mechanism:** the expected gradient of the unclipped GRPO loss under random rewards is zero; the clipping term introduces a bias toward high-probability tokens, and runs with clipping disabled show no consistent improvement, only high variance across seeds.
- **Collateral finding:** the authors reran test-time RL (TTRL) and one-shot RL and found the same pattern: strong on Qwen2.5-Math, often weak elsewhere.
- **What it does not show:** it does not show RLVR is useless; ground-truth rewards still win on clean, post-cutoff benchmarks, and Wu et al. (arXiv 2507.10532) show Qwen2.5 has memorised much of MATH-500, which explains part of the effect.

## Verified quotes
- "For example, RLVR training with GRPO improves MATH-500 performance for Qwen2.5-Math-7B by 21.4 percentage points using randomly assigned rewards, nearly matching the 29.1-point gain from ground-truth rewards." — https://arxiv.org/abs/2506.10947 (abstract)
- "In practice, spurious rewards that are effective for Qwen models often fail to produce gains for other model families, such as Llama3 or OLMo2." — https://arxiv.org/abs/2506.10947 (abstract)
- "Code reasoning is highly predictive of overall performance; answers with it have an accuracy of 60.9%, much higher than without (28.0% accuracy)." — https://arxiv.org/abs/2506.10947
- "Ground truth labels show a clear advantage compared to other rewards on AIME2025, which contains questions written after the knowledge cutoff of all models we consider." — https://arxiv.org/abs/2506.10947
- "Models without clipping show no meaningful performance improvement on average, while models with clipping demonstrate consistent performance gains using random rewards." — https://arxiv.org/abs/2506.10947 (Figure 10)
- "Thus, we suggest that future RLVR research should be confirmed on other models and using spurious rewards as dummy baselines." — https://arxiv.org/abs/2506.10947

## Why it matters for RL practitioners
Treat this as a required control. If you propose a reward, a data filter or a training trick for RLVR, run it on at least one non-Qwen base and include a random-reward baseline; a method that only beats random on Qwen2.5-Math has not shown much. Evaluate on a benchmark released after the base model's cutoff, where the paper's own AIME 2025 results separate real rewards from spurious ones. The mechanism also matters for algorithm choices: clipping in GRPO-style objectives is not neutral, and it nudges the policy toward what it already does. Read it next to Wu et al. on contamination and Olmo 3's RL-Zero release, which gives a base with public pretraining data for exactly this kind of test.

## Themes
3 RLVR & reasoning · 2 Algorithms (clipping bias) · 6 Reward models & verifiers (weak and noisy rewards) · 7 Reward hacking & failure modes
