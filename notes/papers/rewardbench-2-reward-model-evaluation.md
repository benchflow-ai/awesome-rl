# Notes — "RewardBench 2: Advancing Reward Model Evaluation"
**Authors:** Saumya Malik, Valentina Pyatkin, Sander Land, Jacob Morrison, Noah A. Smith, Hannaneh Hajishirzi, Nathan Lambert (Ai2 and collaborators) · **Venue/Year:** ICLR 2026 (arXiv June 2025, v2 April 2026) · **URL:** https://arxiv.org/abs/2506.01937 · **Type:** paper (benchmark)

## Summary
RewardBench 2 is Ai2's second reward-model benchmark, built because the first one no longer separated good reward models from great ones and because benchmark accuracy had stopped predicting what an RM does in training. It draws mostly unseen human prompts from WildChat, scores each prompt best-of-4 (one correct completion against three rejected ones, so chance is 25%), and covers six domains: Factuality, Precise Instruction Following, Math, Safety, Focus and a new Ties domain that checks whether an RM stays calibrated among several equally valid answers. The authors evaluate more than 100 reward models and train their own to study what makes a good one. The part RL practitioners need is §5: accuracy on the benchmark tracks best-of-N gains closely, but in PPO it only separates bad RMs from decent ones, and the factor that matters most is whether the RM shares a lineage and prompt distribution with the policy.

## Key points
- Format: four completions per prompt with one chosen, so the random baseline is 25%, against 50% for pairwise benchmarks; final score is an unweighted average over six domains.
- Difficulty: models score about 20 points lower on average than on the first RewardBench; at release, leading models were below 40% on Precise IF and below 70% on Math.
- Ties is new: questions like "Name a color of the rainbow" with many correct answers; the score rewards ranking all correct answers above all incorrect ones and keeping the margin between correct and incorrect larger than the spread among correct answers.
- Construction leans on checks rather than taste: Precise IF uses verifier functions over IFBench-style constraints, Math is manually verified after majority voting, Factuality labels need two LLM judges to agree.
- Training findings from their own Bradley-Terry RMs: the post-trained base model matters even within one model family, and, against the usual practice, more than one training epoch can help.
- Best-of-N: benchmark accuracy correlates strongly with downstream best-of-N performance across all RMs tested.
- PPO: 17 RMs, Tulu 3 8B SFT as the starting policy, Tulu 3 preference prompts, KL coefficient 0.05 (rechecked at 0.0325). For in-lineage RMs, post-PPO scores saturate at about Tulu 3 8B DPO level for every RM between 49.8 and 68.5 on the benchmark.
- The big drop comes from mismatch: an RM built on a different base (a Llama-Instruct RM for a Tulu SFT policy) or trained on a different prompt distribution (Skywork data only, used with Tulu prompts) hurts PPO badly, and top-scoring off-lineage RMs often fail to improve the policy at all.
- The authors check that this is not specific to their benchmark: other RM benchmarks also correlate with best-of-N and poorly with RLHF outcomes, which they attribute to the on-policy versus off-policy factor.
- In the v2 leaderboard table, Skywork-Reward-V2-Llama-3.1-8B leads with an 84.1 average, with LM-as-a-judge models from Contextual AI close behind.
- Data, models and leaderboard are on Hugging Face; the code is the actively maintained allenai/reward-bench repo.

## Verified quotes
- "For RLHF, the reward model should be based on a model of the same lineage as the policy model or else downstream performance can degrade significantly, so simply taking the highest scoring reward model on a benchmark will not ensure a good post RLHF model." — https://arxiv.org/html/2506.01937
- "PPO performance quickly saturates to a similarly good performance matching that of Tulu 3 8B DPO for all decent-to-good reward models whose RewardBench 2 scores range from 49.8 to 68.5." — https://arxiv.org/html/2506.01937
- "contrary to the accepted best practice, training for more than one epoch can be beneficial." — https://arxiv.org/html/2506.01937
- "While the benchmark can be used as a guide for picking a reward model off-the-shelf to be used in some settings like best-of-N sampling, for policy-gradient algorithms like PPO, the results of the benchmark should be considered in the context of one’s training setup." — https://arxiv.org/html/2506.01937

## Why it matters for RL practitioners
Use RewardBench 2 to rule reward models out, not to pick the winner for RL. If you rerank samples, the leaderboard is a fair guide. If you run PPO or GRPO against a learned RM, a mid-table RM trained from your own policy's base model and on your prompt distribution is likely to beat a leaderboard leader from another lineage, so the cheapest good decision is often to train your own RM on top of your SFT checkpoint and check it on RB2 for gross failures. The caveats: the PPO study is one policy (Tulu 3 8B) on one prompt mix, and "lineage" is shown by contrast rather than mapped in detail.

## Themes
6 (reward models), 2 (PPO and the RM's role in policy optimisation), 7 (the RM-policy mismatch is a quieter cousin of over-optimisation)
