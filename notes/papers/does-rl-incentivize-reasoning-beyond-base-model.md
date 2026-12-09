# Notes — "Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?"
**Authors:** Yang Yue, Zhiqi Chen, Rui Lu, Andrew Zhao, Zhaokai Wang, Yang Yue, Shiji Song, Gao Huang (Tsinghua LeapLab, SJTU) · **Venue/Year:** NeurIPS 2025 (oral; best-paper runner-up), arXiv April 2025, v5 November 2025 · **URL:** https://arxiv.org/abs/2504.13837 (project page: https://limit-of-RLVR.github.io) · **Type:** paper

## Summary
The paper asks whether RLVR teaches a model to solve problems its base model cannot, and answers mostly no, for the RL recipes of 2025. Its tool is pass@k at large k: sample the base model and the RL model up to 1,024 times per problem and compare how many problems each can solve at all. RL models win at k=1, but the base models catch up and overtake them as k grows, across Qwen2.5 and LLaMA-3.1 bases, math, code (LiveCodeBench, HumanEval+, MBPP+) and visual reasoning, and six RL algorithms. Problem-level coverage shows the RL model's solved set is nearly a subset of the base model's, perplexity analysis shows the RL model's outputs are high-likelihood under the base model, and longer GRPO training shrinks pass@256 while raising pass@1. Distillation from a stronger teacher, by contrast, does expand pass@k. The authors read this as RL sharpening the distribution inside the base model's prior, and argue that better exploration, more data, process signals and multi-turn interaction are what RL for LLMs still needs.

## Key points
- **Protocol:** temperature 0.6, top-p 0.95, up to 16,384 generated tokens, and no few-shot prompts for base models, so both models are sampled the same way.
- **Crossover:** "base models achieve higher pass@k score when k is large", holding across the model families and benchmarks in Table 1 (SimpleRL-Zoo, Oat-Zero and DAPO checkpoints for math; Code-R1 and DeepCoder for code; EasyR1 on Qwen2.5-VL-7B for visual reasoning).
- **Problem-level coverage (Table 2):** on AIME24 at k=1024, 63.3% of problems are solved by both the base model and the SimpleRL-Zoo model, 13.3% only by the base, 0.0% only by the RL model, and 23.3% by neither; on MATH500 at k=128 the split is 92.4%, 3.6%, 1.0% and 3.0%.
- **Accuracy histograms:** RLVR raises the share of problems solved near 100% of the time and also raises the share solved 0% of the time.
- **Guessing check:** on the hardest solvable GSM8K problems, the base model had a correct chain of thought for 24 of 25 and the RL model for 23 of 25; on AIME24, 5 of 6 base-model solves and 4 of 6 RL solves had a correct chain of thought.
- **Perplexity:** the base model assigns low perplexity to the RL model's responses, and that perplexity falls further as RL training continues.
- **Algorithms barely differ:** PPO, GRPO, Reinforce++, RLOO, ReMax and DAPO all leave a large sampling-efficiency gap (RL pass@1 against base pass@256). DAPO gets slightly higher pass@1 but needs about 3 to 6 times more samples per batch and drops at k=256.
- **Training length:** in Figure 1, GRPO checkpoints at steps 150, 300 and 450 on Qwen2.5-7B show pass@1 rising and pass@256 falling.
- **Distillation is different:** DeepSeek-R1-Distill-Qwen-7B's pass@k curve sits above the base model's at all k, which the authors read as new reasoning patterns transferred from the teacher.
- **Explanation offered:** the vast action space makes exploration from scratch impossible, so RLVR relies on the pretrained prior, and policy gradients then push probability toward rewarded responses already inside that prior.
- **Stated limitation:** the strongest RL-trained models and pipelines are proprietary and the field moves fast, so the conclusion is about "the current state of RLVR".

## Verified quotes
- "We observe that while RLVR-trained models outperform their base models at smaller values of k (e.g., k=1), base models achieve higher pass@k score when k is large." — https://arxiv.org/abs/2504.13837
- "Moreover, we observe that the reasoning capability boundary of LLMs often narrows as RLVR training progresses." — https://arxiv.org/abs/2504.13837
- "As a result, the trained policy tends to produce responses already present in the prior, constraining its reasoning ability within the boundaries of the base model." — https://arxiv.org/abs/2504.13837
- "In contrast, distillation can transfer new reasoning patterns from a stronger teacher to the student." — https://arxiv.org/abs/2504.13837
- "This paper delivers a masterfully executed and critically important negative finding on a widely accepted, foundational assumption in Large Language Model (LLM) research: that Reinforcement Learning with Verifiable Rewards (RLVR) elicits genuinely new reasoning capabilities." — NeurIPS 2025 selection committee, https://blog.neurips.cc/2025/11/26/announcing-the-neurips-2025-best-paper-awards/

## Why it matters for RL practitioners
Report pass@k at several k next to pass@1 for every RL run; this paper is why. If your pass@1 rises while pass@64 or pass@256 falls, RL is trading coverage for reliability, and the problems you lose are the ones a later exploration-heavy stage would need. The paper's evidence is strongest for short GRPO-style runs on Qwen2.5 bases with math data that the base has probably seen. Read it with its rebuttals in 3b: Wen et al. (CoT-pass@k on AIME 2025), ProRL (long runs from a distilled start), the f(g(x)) composition study, and Zhang, Neubig and Xiang Yue's controlled study (a different Yue), which finds RL extends pass@128 only when the training data sits at the model's edge of competence. The practical reading is that RL extends a model where the data demands something the base can almost do, and sharpens it everywhere else.

## Themes
3 RLVR & reasoning · 2 Algorithms (six algorithms compared) · 9 Scaling RL compute (training length shrinks coverage) · 6 Verifiers (guessing at large k)
