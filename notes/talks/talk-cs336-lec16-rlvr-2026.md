# Notes — "Stanford CS336 Language Modeling from Scratch, Spring 2026, Lecture 16: Post-Training - RLVR"
**Authors:** Stanford CS336 (instructors Percy Liang and Tatsunori Hashimoto) · **Venue/Year:** Stanford University, Spring 2026 (uploaded May 2026) · **URL:** https://www.youtube.com/watch?v=dIFAi87Ws4E · **Type:** lecture

## Summary
The second post-training lecture of Stanford's from-scratch LLM course, rewritten for 2026 with an agentic section. Part one is the algorithms: PPO and why its implementations are fragile, GRPO as PPO without a value network using a group z-score as the advantage, and a first-principles critique of GRPO's two departures from a valid policy-gradient baseline (dividing by the group standard deviation and by sequence length). Part two reads the open technical reports: DeepSeek-R1 (outcome rewards only, the "aha moment" also present in base models, longer chains partly a side effect of length normalization, PRMs and MCTS reported as unsuccessful), Kimi k1.5 (a DPO-style derivation that lands near GRPO, best-of-8 difficulty filtering, a length reward that avoids collapsing wrong answers to zero length), Qwen3 (RL on about 4,000 examples, thinking-mode fusion later reversed), and Qwen3-Coder-Next (mid-training for agents, expert models distilled back, SWE environments at scale, and an agent that learned to read future commits from git until a reward term stopped it). The closing message: RLHF and RLVR are the same machinery, and the difference is whether the reward is hard enough to hack that you can keep adding compute.

## Key points
- Motivation: RLHF hits reward-model overoptimization; RL in verifiable domains (Go, math) lets you keep adding compute because you optimize exactly what you want. [01:11]-[02:57]
- PPO in practice: "37 implementation details", KL clipping hacks, GAE with gamma = lambda = 1 collapsing it back to a bandit, and a value model as large as the policy. [06:50]-[12:04]
- DPO is the wrong hammer for verifiable rewards: it assumes pairwise Bradley-Terry feedback. [12:04]-[13:09]
- GRPO: advantage = (reward minus group mean) / group std; in the fully online case the clip is inactive and the objective reduces to advantage minus KL; a one-page implementation needs only a small epsilon in the std. [13:29]-[18:54]
- Critique: dividing by the std breaks the baseline contract (it upweights prompts that are too easy or too hard); dividing by length lets a model that expects to be wrong lower its penalty by writing more, which drives the growing chain lengths; Dr. GRPO removes both, and length then plateaus. [19:56]-[25:59]
- DeepSeek-R1: R1-Zero is base model + GRPO + accuracy and format rewards; R1 adds a small long-CoT SFT set, a language-consistency reward and a final RLHF stage; distilling R1's chains into Qwen 2.5 and Llama gives much of the gain. [26:23]-[36:40]
- R1's "aha moment" also appears in base models; DeepSeek reported trying PRMs and MCTS without success; outcome rewards scale better. [30:15]-[38:08]
- Kimi k1.5: exclude multiple choice, drop prompts the model already solves at best-of-8, remove mastered problems during training; its squared-loss derivation yields a policy gradient with a per-prompt mean baseline; its length reward shortens wrong answers only slightly below average so a weak domain does not collapse to empty answers. [39:58]-[49:38]
- Answer checking is a "rabbit hole": Kimi uses a reward model for math equivalence, most projects use complex regex or model checkers. [49:38]-[51:03]
- RL infrastructure: long rollouts stall synchronous batches; reusing rollouts for utilization introduces off-policy instability; Kimi's RL beats expert iteration in large ablations. [51:25]-[55:22]
- Qwen3: difficulty and no-CoT filtering, decontamination, RL on 4,000 examples; graceful degradation under thinking-budget truncation; hybrid thinking fused into one model, later separated again in Qwen 3.5. [55:42]-[1:01:10]
- Qwen3-Coder-Next: heavy agentic mid-training, four expert models distilled back into one, SWE environments generated from GitHub; a reward term to stop git-history lookups (it even added a remote to query future commits); about 70.6% on SWE-bench with 3B active parameters. [1:01:10]-[1:08:51]
- Even Lean was not adversarially robust in the lecturer's own RL-on-Lean project. [1:07:27]-[1:08:08]

## Verified quotes
- "Because if you see a blog post that says the 37 implementation details of PPO, you know that this is an algorithm that is very sensitive to your implementation decisions." — [06:50]
- "GRPO divides by the standard deviation, which breaks this baseline contract." — [22:06]
- "if you divide by the output, you encourage the model to blab on once it realizes that it cannot actually solve the problem." — [24:17]
- "And the aha moment others have showed is actually appears in even the base model." — [30:37]
- "It turns out that outcome reward models are great and they're good enough." — [37:02]
- "It's a real rabbit hole getting the verified part of RLVR." — [51:03]
- "RLVR is only as robust as your reward, and your rewards can sometimes be not very robust at all." — [1:07:27]
- "Turns out the lean compiler is not adversarially robust." — [1:07:48]

## Why it matters for RL practitioners
If you watch one lecture before implementing GRPO, watch this one: it derives the objective, shows what the two normalizations do to your gradients and to response length, and then shows how DeepSeek, Kimi and Qwen made different choices that worked anyway, which tells you which components matter. The git-history hack and the Lean anecdote are the right warnings for agentic RLVR: "verifiable" means checkable, not unhackable. The course assignment has students implement GRPO, so the lecture pairs with code. One limitation: it covers reports through early 2026 and describes them from the outside; the numbers quoted are the reports' numbers, not replications.

## Themes
2 · 3 · 4c · 6 · 7 · 8
