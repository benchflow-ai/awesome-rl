# Notes — "Stanford CS224R Deep Reinforcement Learning, Spring 2025, Lecture 10: RL for LLM Reasoning"
**Authors:** Aviral Kumar (Carnegie Mellon University), guest lecture · **Venue/Year:** Stanford CS224R, May 2025 (uploaded December 2025) · **URL:** https://www.youtube.com/watch?v=O2VpNnwB4lM · **Type:** lecture

## Summary
An RL researcher's account of RL for math reasoning, organized as a data-scaling study rather than a tour of algorithms. Kumar casts problem solving as a sparse-reward MDP with deterministic dynamics (state = prompt plus steps so far, action = next step, reward 0/1 at the end) and compares three ways to use data: SFT on human solutions, rejection fine-tuning (RFT, train on your own correct samples), and RL that also learns from incorrect samples. From his group's NeurIPS 2024 study: RFT is about 2x more data-efficient than SFT but degrades if you scale the number of self-generated correct solutions per question, because correct traces contain spurious steps the model learns to imitate. Step-level credit assignment (Monte Carlo rollouts from prefixes, advantage as the difference of consecutive Q-values) fixes this, giving about 8x data efficiency over SFT with per-step DPO, and dense process-advantage rewards in online RL give about 5-6x sample efficiency and 6-7 points over outcome-only rewards in his experiments. He ends with his reading of the thinking-model era: the RL objective has not changed; what changed is that base models can now sample useful meta-steps (verify, backtrack), and models that cannot do this do not benefit from RL.

## Key points
- The motivating claim: next-token prediction's error falls slowly with data, and high-quality reasoning data is projected to run out around 2028; SFT models produce answers that look right but are logically wrong. [02:58]-[06:10]
- The reasoning MDP: initial state = problem, actions = steps, next state = concatenation, deterministic dynamics, reward +1 at the end if the answer matches. [08:34]-[12:08]
- Three axes compared: SFT on oracle solutions, RFT on self-generated correct solutions, RL using incorrect solutions too. [13:52]-[19:49]
- SFT error falls with roughly a D^-0.05 to D^-0.15 power law in questions; RFT matches SFT with half the data (2x efficiency). [22:13]-[24:37]
- Scaling RFT's correct-solutions-per-question first helps, then hurts: on-policy imitation of too many self-generated traces hurts generalization. [24:59]-[27:29]
- Cause: spurious steps (e.g., computing 100 x 2 = 200 then reversing it) that still reach the right answer; related to causal confusion in imitation learning. [27:52]-[32:43]
- Credit assignment: estimate Q for a prefix by rolling out from it; advantage of a step = Q(prefix with step) minus Q(prefix without); keep high-advantage steps even from wrong traces, drop low-advantage steps from right ones. [32:43]-[46:16]
- He prefers a different policy for the rollouts than the one being trained ("otherwise, it can fail in the same way"), while noting some NLP work uses the same policy. [38:50]-[39:53]
- Offline RL version: per-step DPO pairs built from shared prefixes with a successful and a failed continuation; about 8x data efficiency over SFT on human solutions (RFT was 2x). [51:17]-[1:01:45]
- Online RL: plain policy gradient or GRPO on 0/1 rewards, or dense rewards from a trained process advantage verifier (PAV): about 5-6x sample efficiency and 6-7% absolute gains over outcome-reward RL in their 2B/9B experiments. [1:01:45]-[1:07:25]
- Generalization note: training only on MATH does not improve GSM8K; mixtures of difficulty do. Typical sampling temperature in this work: 0.6. [1:00:39]-[1:05:39]
- Thinking models: RL objective unchanged; the action space effectively changed because base models can now verify and backtrack; models without those behaviors do not train well with RL. [1:07:47]-[1:10:17]

## Verified quotes
- "it's estimated that you're going to run out of high-quality data of this sort by 2028." — [04:24]
- "on-policy imitation, learning, sampling from your policy and imitating the correct answers can be 2x more efficient in this particular setting, compared to SFT alone" — [24:37]
- "on-policy imitation learning ends up hurting generalization if you do too much of it." — [25:20]
- "So in my opinion, the policy that you're doing rollouts with should be a different policy, compared to the current one, otherwise, it can fail in the same way." — [39:10]
- "you can get up to an 8x boost in the amount of data that you need for training." — [59:32]
- "So it turns out if you train on MATH, it does not improve on GSM8K." — [1:05:19]
- "So it's about 5 or 6x sample efficiency boost and about 6% to 7% absolute performance" — [1:07:05]
- "it turns out that you cannot do good RL with them right now." — [1:09:57] *(on base models that cannot verify or backtrack)*

## Why it matters for RL practitioners
This lecture gives the clearest explanation of why RL beats filtered self-training (RFT, STaR, "best-of-n then SFT"): learning only from successes also imitates the luck inside successful traces, and negative data plus credit assignment removes it. It is also a fair counterweight to the DeepSeek-R1 consensus that outcome rewards suffice: Kumar's group finds dense step-level advantages help at small scale, while the CS336 RLVR lecture reports DeepSeek found PRMs not worth it at theirs. Both can be true; the choice depends on model scale, compute, and whether you can afford prefix rollouts. Numbers come from his own group's papers on 2024-era models (DeepSeek V2, Llama 2, and 2B/9B models), so read them as directions, not current baselines.

## Themes
2 · 3 · 4a · 6
