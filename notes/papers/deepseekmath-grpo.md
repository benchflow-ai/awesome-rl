# Notes — "DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models"
**Authors:** Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, Haowei Zhang, Mingchuan Zhang, Y. K. Li, Y. Wu, Daya Guo (DeepSeek) · **Venue/Year:** arXiv, February 2024 · **URL:** https://arxiv.org/abs/2402.03300 · **Type:** paper

## Summary
Most of the paper is about math pretraining (a 120B-token web-mined corpus on top of DeepSeek-Coder-Base-v1.5 7B), but §4 introduces Group Relative Policy Optimization (GRPO), the algorithm that DeepSeek-R1 later made the default for RL on reasoning. GRPO keeps PPO's clipped surrogate and drops the value model: for each question it samples a group of outputs and uses their normalized rewards as the advantage, so the baseline is the group mean instead of a learned critic. It also moves the KL regularizer from the reward into the loss, using Schulman's k3 estimator. With a learned reward model and only GSM8K- and MATH-style chain-of-thought questions, RL lifts DeepSeekMath-Instruct 7B on in-domain and out-of-domain math. §5.2 then writes SFT, rejection-sampling fine-tuning, DPO, PPO and GRPO as one gradient that differs in data source, reward function and per-token gradient coefficient, and uses that view to run small ablations (online vs offline sampling, outcome vs process rewards, iterative reward-model updates).

## Key points
- **Objective (§4.1.1):** PPO's clipped ratio objective averaged over the G outputs of a group and over each output's tokens (1/|o_i| per output), minus β·KL to a reference model. The 1/|o_i| per-response averaging is the term Dr. GRPO and DAPO later identified as a length bias.
- **No critic:** the advantage for outcome supervision is the reward normalized within the group, r̃_i = (r_i − mean(r)) / std(r), applied to every token of output i. The std division is the second term Dr. GRPO removes.
- **KL in the loss, k3 estimator:** "instead of adding KL penalty in the reward, GRPO regularizes by directly adding the KL divergence between the trained policy and the reference policy to the loss", estimated with π_ref/π_θ − log(π_ref/π_θ) − 1 and attributed to Schulman (2020). Later work (Tang & Munos 2025) shows that differentiating such estimates is not the KL gradient; DeepSeek-V3.2 and TRL now apply a correction.
- **Hyperparameters:** policy learning rate 1e-6, KL coefficient 0.04, 64 samples per question, max length 1024, training batch size 1024. The reward model is a learned model (trained from DeepSeekMath-Base 7B), not a rule-based verifier; rule-based rewards came with R1.
- **Data:** about 144K chain-of-thought questions related to GSM8K and MATH from the SFT set; the RL stage uses only this subset of English instruction data.
- **Results:** DeepSeekMath-Instruct to DeepSeekMath-RL 7B goes from 82.9% to 88.2% on GSM8K and 46.8% to 51.7% on MATH, with out-of-domain CMATH from 84.6% to 88.8%.
- **Process supervision (§4.1.3):** with a process reward model, each token's advantage is the sum of normalized step rewards after it; GRPO+PS beat GRPO+OS in their runs.
- **Iterative RL (§4.1.4):** the reward model is retrained on fresh policy samples with a replay buffer of 10% historical data; most of the gain comes in the first iteration.
- **Unified paradigm (§5.2.1, Table 10):** every method is a gradient on log π weighted by a "gradient coefficient"; methods differ in whether data comes from the SFT model or the current policy (offline vs online) and in how the coefficient is computed. Online RFT significantly outperformed offline RFT in their ablation.
- **Early warning on what RL does:** "RL enhances Maj@K but not Pass@K", which the authors read as RL making the output distribution more robust rather than adding fundamental capability. This predates the 2025 pass@k debate (section 3).
- **Caveat:** the GRPO experiments are at 7B with a learned reward model and short (1024-token) outputs; the length and std biases only became visible at R1-style long-CoT scale.

## Verified quotes
- "we propose Group Relative Policy Optimization (GRPO), which obviates the need for additional value function approximation as in PPO, and instead uses the average reward of multiple sampled outputs, produced in response to the same question, as the baseline." — https://arxiv.org/html/2402.03300
- "Also note that, instead of adding KL penalty in the reward, GRPO regularizes by directly adding the KL divergence between the trained policy and the reference policy to the loss" — https://arxiv.org/html/2402.03300
- "For GRPO, we set the learning rate of the policy model as 1e-6. The KL coefficient is 0.04. For each question, we sample 64 outputs." — https://arxiv.org/html/2402.03300
- "As shown in Figure 7 , RL enhances Maj@K’s performance but not Pass@K." — https://arxiv.org/html/2402.03300
- "These findings indicate that RL enhances the model’s overall performance by rendering the output distribution more robust, in other words, it seems that the improvement is attributed to boosting the correct response from TopK rather than the enhancement of fundamental capabilities." — https://arxiv.org/html/2402.03300

## Why it matters for RL practitioners
GRPO is the default because it is PPO without the most expensive and fragile part, the critic, and because R1 showed it scales. Read §4.1 for the exact objective and §5.2 for the frame that makes every later variant legible: each one changes the data source, the reward, or the per-token coefficient. Be careful copying it literally. The per-response length averaging and the std normalization bias long-CoT training (see Dr. GRPO and DAPO), the KL estimator in the loss does not give the KL gradient, and most current recipes drop the KL term entirely (TRL's default β is 0). The original setting used a learned reward model and 1024-token outputs, far from today's verifier-rewarded long reasoning runs.

## Themes
2 (algorithms) · 3 (RLVR & reasoning: Maj@K vs Pass@K) · 6 (reward models, process supervision)
