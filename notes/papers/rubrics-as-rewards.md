# Notes — "Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains"
**Authors:** Anisha Gunjal, Anthony Wang, Elaine Lau, Vaskar Nath, Yunzhong He, Bing Liu, Sean Hendryx (Scale AI) · **Venue/Year:** ICLR 2026 poster (arXiv July 2025, v2 October 2025) · **URL:** https://arxiv.org/abs/2507.17746 · **Type:** paper

## Summary
RaR takes the instance-specific rubrics that benchmarks like HealthBench use for grading and uses them as the reward in on-policy RL. For each prompt, a strong model (o3-mini or GPT-4o) writes 7-20 self-contained rubric items from a reference answer, each tagged Essential, Important, Optional or Pitfall; an LLM judge (gpt-4o-mini) scores GRPO rollouts against them, either item by item with a weighted sum (explicit) or by reading the whole rubric and giving one 1-10 score (implicit). Trained from Qwen2.5-7B on about 20k medical and 20k science prompts, the implicit variant beats Likert-scored LLM-judge rewards by up to 31% relative on HealthBench and 7% on GPQA-Diamond, and edges out a judge that compares against the reference answer directly. The ablations matter more than the headline: generic rubrics underperform, rubrics generated without a reference answer lose most of the gain, and synthetic rubrics written from references match human-written ones.

## Key points
- Reward formulas: explicit aggregation is a normalised weighted sum of binary per-item judgments; implicit aggregation hands all items to the judge and asks for one score. They frame plain RLVR as the special case of one essential item checked by exact match.
- Rubric design rules they use: grounded in expert guidance (a reference answer as proxy), broad coverage including negative "pitfall" items, importance weights, and items that can be judged in isolation.
- Data released: RaR-Medicine and RaR-Science, about 20k prompts each, with rubrics.
- Training: GRPO, 16 samples per prompt, Qwen2.5-7B base, one node of 8 H100s; gpt-4o-mini as the reward judge.
- Baselines: Direct-Likert (judge scores 1-10 with no reference), Reference-Likert (judge compares to the reference), RaR-Predefined (one generic rubric for every prompt), plus SFT on expert answers.
- Headline: RaR-Implicit beats Direct-Likert with relative gains up to 31% on HealthBench and 7% on GPQA-Diamond; the predefined generic rubric underperforms.
- On a HealthBench-1k hold-out (training on 3.5k HealthBench prompts with human rubrics available): expert-answer SFT 20.4%, simple Likert 23.9%, reference Likert 31.7%, synthetic rubrics without a reference 32.0%, synthetic rubrics with a reference 35.9%, human-written rubrics 34.8%.
- Rubric-design ablation: dropping weights or dropping pitfall items made little difference (37.2-38.8% against 37.2% for all items); keeping only essential items lost a few points (34.9%). Their explanation for pitfalls: synthetic negative criteria are hard to make specific.
- Rubric generator quality matters: without references, GPT-4o rubrics did best (34.2%) and open Qwen models trailed (31.1-32.7%), all below o3-mini with references (35.9%).
- Judge alignment: on perturbed HealthBench pairs, rubric-guided judging raised pairwise accuracy at every judge size, most for small judges.
- Explicit weighted sums gave more control but were "brittle"; the implicit judge did best overall.
- Their own limitation: medicine and science only; dialogue, tool use and agentic tasks are untested.

## Verified quotes
- "The best RaR variant achieves relative improvements of up to 31% on HealthBench and 7% on GPQA-Diamond over popular LLM-as-judge baselines that rely on direct Likert-based rewards." — https://arxiv.org/abs/2507.17746
- "Synthetic rubrics generated without access to reference answers perform notably worse, highlighting the importance of human-grounded guidance." — https://arxiv.org/html/2507.17746
- "Notably, human-authored rubrics and synthetic rubrics with access to references yield comparable performance." — https://arxiv.org/html/2507.17746
- "Purely synthetic rubrics, while scalable, currently fall short in capturing the subtle criteria required for robust training in high-stakes domains." — https://arxiv.org/html/2507.17746

## Why it matters for RL practitioners
If you have reference answers, you can turn them into per-prompt rubrics with a strong model and get a reward that beats asking a judge for a 1-10 score, with no human rubric writing. The part that carries the result is the reference answer, not the rubric format, so budget for good references before clever aggregation. Two cautions: the same judge family (gpt-4o-mini) scores both training rewards and the HealthBench evaluation, so some of the gain may be the policy learning that judge's taste; and the policy is a 7B model on two domains, so nothing here shows how rubric rewards hold up under long training or against a stronger policy that can game the judge (see §7 for rubric-reward hacking).

## Themes
6 (rubric rewards, LLM judges), 7 (judge gaming risk), 10 (science and medicine as non-verifiable domains)
