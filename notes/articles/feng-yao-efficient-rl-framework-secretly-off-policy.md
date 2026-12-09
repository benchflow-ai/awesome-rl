# Notes — "Your Efficient RL Framework Secretly Brings You Off-Policy RL Training"
**Authors:** Feng Yao, Liyuan Liu (equal contribution), Dinghuai Zhang, Chengyu Dong, Jingbo Shang, Jianfeng Gao · **Venue/Year:** blog (Notion), first published 2025-08-05, last updated 2025-10-13 · **URL:** https://fengyao.notion.site/off-policy-rl · **Type:** blog

## Summary
Modern RL trainers sample rollouts with a fast inference engine (vLLM, SGLang) and compute gradients with a separate training backend (FSDP, Megatron). The post shows that the two implementations, loaded with the same weights, assign noticeably different probabilities to the same tokens, sometimes contradicting each other, so "on-policy" GRPO/PPO is quietly off-policy. The authors first try to remove the gap at the system level (returning vLLM's true sampling probabilities, forcing an FP32 lm_head) and find the mismatch remains. They then correct for it in the update instead: weight each token's gradient by the learner/sampler probability ratio, truncated at a constant C (truncated importance sampling, TIS). On DAPO with Qwen2.5-32B, TIS lifts performance within the first 250 steps; with INT8 or FP8 rollouts, where the gap is large, plain PPO degrades badly while PPO with TIS tracks the BF16 run. Later updates add an ablation against two other IS variants, and a controlled study of what makes the gap larger: parallelism differences between sampler and learner, and response length.

## Key points
- The gap is between two implementations of the same policy: π_sampler (vLLM) and π_learner (FSDP). Experiments default to vLLM and FSDP.
- Two system patches were upstreamed or offered (return the actual sampling probabilities; cast vLLM's lm_head to FP32, the same issue the MiniMax-M1 report flagged), and neither removed the mismatch.
- The fix is algorithmic: multiply the gradient by min(π_learner/π_sampler, C). The PPO version clips the learner's own old/new ratio as usual and applies the truncated sampler correction separately.
- Main evidence: Qwen2.5-32B with the DAPO recipe on 4 nodes of 8 H100s, only the first 250 steps finished for resource reasons, TIS clearly ahead.
- Controlled test on Qwen2.5-0.5B GSM8K: maximum token-probability difference is about 0.4 in normal training and 1.0 with INT8 rollouts; PPO collapses with INT8 rollouts and TIS restores BF16-level accuracy.
- TIS does not always help: on DeepSeek-R1-Distill-Qwen-1.5B with BF16 rollouts the gap is small and TIS brings no gain.
- Against vanilla IS and "PPO-IS" (folding the sampler ratio into the PPO clip), TIS wins consistently, most clearly for FP8/INT8 rollouts; vanilla IS blows up variance when the sampler assigns a token low probability, and PPO-IS clips too often because the ratio is no longer 1 at the start of an update.
- Failure signatures of an unaddressed gap: entropy collapse, abnormally long responses, and negative values from the logged KL estimator, which should never be negative when sampler and learner agree.
- A trap for anyone reading dashboards: logged rewards come from the sampler, so a run with TIS can show lower logged reward and better downstream AIME accuracy.
- The worst-case (max) mismatch grows when sampler and learner use different parallelism (TP2 vLLM against SP8 FSDP), and shrinks when both shard the same way; mean mismatch and KL barely move.
- Longer responses raise the max mismatch even at equal token counts (one 20K-token response against five 4K ones), and the gap accumulates within a sequence.
- Swapping the sampler (vLLM, SGLang, SGLang deterministic) does not decide the gap; neither engine wins on both models tested.
- Adoption listed on the page: TIS integrated in slime, verl, SkyRL and OpenRLHF, and verified by OAT and REINFORCE++.

## Verified quotes
- "This unexpected behavior implicitly breaks the on-policy assumption, secretly making the RL training become off-policy." — https://fengyao.notion.site/off-policy-rl
- "However, as shown in Figure 1, the mismatch problem still exists after applying both patches." — https://fengyao.notion.site/off-policy-rl
- "We also observed that, in cases where the probability difference is relatively small, introducing the additional Truncated Importance Sampling term cannot bring performance gain." — https://fengyao.notion.site/off-policy-rl
- "Our INT8 rollout experiments revealed severe entropy collapse." — https://fengyao.notion.site/off-policy-rl
- "An interesting phenomenon of integrating TIS is that it may lead to worse reward logging while bringing better downstream performance." — https://fengyao.notion.site/off-policy-rl
- "This suggests that longer sequences provide more opportunities for a single, large probability divergence, even when the average per-token difference remains stable." — https://fengyao.notion.site/off-policy-rl
- "The results show that the sampler backend alone does not have a decisive impact." — https://fengyao.notion.site/off-policy-rl

## Why it matters for RL practitioners
If you train with any hybrid stack, log the per-token difference between sampler and learner logprobs from the first step, and treat entropy collapse, runaway length or negative KL estimates as possible symptoms of the gap before blaming the algorithm. TIS is cheap and now a flag in most trainers, but it is a correction, not a cure: it helps most when the gap is large (quantized rollouts, long responses, mismatched parallelism) and does nothing when it is small. Note also its limits, which later work picked up: token-level reweighting does not fix the distribution of prefixes in long multi-turn runs ("When Speed Kills Stability" moves to sequence-level masking), MoE routing differences need routing replay, and FP16 or bitwise-matched kernels attack the cause rather than the symptom. The experiments are partial (250 steps on the 32B run), so read the result as a strong diagnosis with a pragmatic fix, not a converged benchmark.

## Themes
8 (train/inference mismatch, async), 2 (importance sampling and off-policy correction), 7 (failure modes: entropy collapse, misleading logged reward)
