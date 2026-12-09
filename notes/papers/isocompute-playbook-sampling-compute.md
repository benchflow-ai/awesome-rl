# Notes — "IsoCompute Playbook: Optimally Scaling Sampling Compute for LLM RL"

**Authors:** Zhoujun Cheng, Yutao Xie, Yuxiao Qu, Amrith Setlur, Shibo Hao, Varad Pimpalkhute, Tongtong Liang, Feng Yao, Zhengzhong Liu, Eric Xing, Virginia Smith, Ruslan Salakhutdinov, Zhiting Hu, Taylor Killian, Aviral Kumar (UC San Diego, MBZUAI, CMU) · **Venue/Year:** arXiv, March 2026 · **URL:** https://arxiv.org/abs/2603.12151 · **Type:** paper

## Summary
Where ScaleRL asks how far a recipe goes with more compute, this paper asks how to spend a fixed sampling budget. It writes the budget as C = B_p · n · M (problems per batch, rollouts per problem, sequential update steps) and searches for the compute-optimal split, using on-policy, GRPO-style RL with binary outcome rewards. Experiments cover three base models (Qwen2.5-7B-Instruct, Qwen3-4B-Instruct, Llama 3.1-8B-Instruct) and Easy, Hard and mixed splits of Guru-Math, about 120,000 H200-hours in all. The central result: the compute-optimal number of rollouts per problem rises with the budget along a sigmoid and then saturates, while problems per batch mostly decides whether training is stable. The mechanism differs by difficulty: on easy problems more rollouts sharpen what the model can already do, on hard problems they find rare successful trajectories.

## Key points
- **A stable recipe comes first.** Scaling trends only show up once training is stable across budgets. Easy sets need KL and entropy regularization to avoid collapse; Hard sets train best with both removed; mixed sets are most stable with neither.
- **Learning rate:** set it as a function of total batch size B = B_p · n; square-root scaling worked best among the rules tried, from a base rate of 1e-6 at B = 1,024.
- **Difficulty splits:** Easy has base-model avg@16 between 0.3 and 0.6 (6k problems); Hard has avg@16 between 0 and 0.0625 (5k problems); each with 300 validation problems.
- **Main rule:** the compute-optimal n increases with C and is well fit by a sigmoid on every dataset; its absolute value depends on model, data size and difficulty.
- **Two mechanisms:** large n improves worst@4 (sharpening) on Easy and best@4 (coverage) on Hard, so the metric you optimise changes the optimum.
- **Fixed total batch:** with B fixed, small budgets favour more problems per batch and large budgets favour more rollouts per problem.
- **B_p as a stability knob:** within a moderate range it hardly moves performance, but Hard sets need a larger minimum B_p than Easy ones.
- **Multi-epoch caveat:** small training sets saturate early through overfitting, which pushes the optimum toward more problems and fewer rollouts and steps.
- **Interference:** with a mixture of problems, progress on some interferes with others; larger n reduces this, one reason the single-problem intuition does not transfer.
- **Contrast with ScaleRL:** ScaleRL found generations per prompt second-order at fixed moderate batch; here n is the main lever once total compute grows. BroRL's N = 512 result on a saturated ProRL model points the same way at the far end.
- **Scope:** single-turn math with binary rewards and 4B to 8B models; agentic and multi-turn settings are not tested.

## Verified quotes
- "We find that the compute-optimal number of parallel rollouts per problem increases predictably with compute budget and then saturates." — https://arxiv.org/abs/2603.12151
- "This trend holds across both easy and hard problems, though driven by different mechanisms: solution sharpening on easy problems and coverage expansion on hard problems." — https://arxiv.org/abs/2603.12151
- "This means that as more compute becomes available, performance improves by allocating more rollouts per problem rather than simply training longer." — https://arxiv.org/abs/2603.12151 (§1)
- "Easy tasks benefit from KL divergence and entropy constraints to prevent premature collapse, whereas Hard tasks achieve peak performance when these loss terms are removed to enable stable training." — https://arxiv.org/abs/2603.12151 (§3, Key Takeaways)
- "If multi-epoch training on the same problem set is possible, it is preferable to train on fewer problems with a larger per-problem sampling budget 𝑛." — https://arxiv.org/abs/2603.12151 (§4.2, Workflow Prescriptions)

## Why it matters for RL practitioners
This is the paper to open when setting up a run's group size, batch and step count under a fixed GPU budget. The usable workflow: first make training stable on your prompt set, then diagnose whether your gains come from sharpening or from coverage, then set n as a function of the budget and give the remainder to steps, keeping B_p above the stability floor. Treat the absolute numbers as specific to the three base models and math data tested. The transferable part is the direction of the trends and the habit of comparing allocations at equal compute.

## Themes
9 scaling RL compute · 2 algorithms (group size, regularization) · 3 RLVR & reasoning (sharpening versus coverage)
