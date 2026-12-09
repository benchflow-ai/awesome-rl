# Notes — "Reinforcement Learning from Human Feedback (the RLHF Book)"
**Authors:** Nathan Lambert · **Venue/Year:** rlhfbook.com and arXiv 2504.12501 (first posted April 2025, continually updated; print, ePub and liveBook editions from Manning, July 2026) · **URL:** https://rlhfbook.com/ · **Type:** book

## Summary
The standing textbook for RL on language models, written by the first author of Ai2's Tülu 3 report and kept current on the web while a printed edition exists. It is organised around the canonical RLHF pipeline (instruction tuning, reward model, RL optimizer) but now covers the whole of post-training, including RL with verifiable rewards, reasoning models, direct alignment algorithms, rejection sampling, on-policy distillation, tool use and evaluation. Its value for practitioners is chapter 6, which puts REINFORCE, RLOO, PPO, GRPO, GSPO and CISPO into one notation with implementation code, and chapters 14-15, which explain over-optimization and the regularizers used against it. Since August 2026 it has a finished, recorded lecture course (lectures 0-13 plus Q&A sessions and conversations) aimed at early graduate students.

## Key points
- Chapter 1 splits post-training into three optimization stages: instruction/supervised fine-tuning, preference fine-tuning (where RLHF lives), and RLVR; the book focuses on preference learning but explains all three.
- Chapter 6 is the core: it derives the policy gradient, then covers vanilla policy gradient, REINFORCE, RLOO (leave-one-out baseline over K samples per prompt), PPO with a value function, GRPO, GSPO and CISPO, followed by a "Comparing Algorithms" section.
- Chapter 6's implementation half includes loss-aggregation code (per-sequence vs per-token normalization), the detail that changes how long and short completions are weighted.
- It is explicit about where the KL penalty enters for each algorithm: RLOO folds a summed per-token KL into the sequence reward, PPO subtracts a per-token KL from per-token rewards, GRPO usually adds a separate per-token KL term to the loss.
- GSPO and CISPO are motivated by numerical instability of per-token importance-sampling ratios.
- Chapter 7 (reasoning) explains why RL "works now" (stability and open tooling such as TRL, Open Instruct, veRL and OpenRLHF) and that RLVR trains for many epochs over the same prompts, unlike instruction tuning's one or two.
- Chapter 7 ties RL training to inference-time scaling: RL-trained models produce longer responses, and the book stresses that extra tokens only matter if they correlate with better downstream results.
- Chapter 14 separates reward over-optimization (reward-model score keeps rising while held-out quality falls) from qualitative degradation (verbose, sycophantic or rigid models), and ends with a section on misalignment.
- Chapter 15 covers KL regularization against a reference model, pretraining gradients in RL, margin-based reward-model regularization, and the implicit-regularization results ("SFT memorizes, RL generalizes", on-policy data mitigating forgetting, RL's Razor).
- Companion course at rlhfbook.com/course: lectures 3 and 4 are the math and the implementation of RL for LLMs; lecture 10 covers regularization, why RL generalizes and why SFT forgets.
- The web edition is rebuilt continually (last built 08 December 2026 at the time of writing) and tracks errata against the printed book.

## Verified quotes
- "Reinforcement Learning with Verifiable Rewards (RLVR), the newest type of post-training that boosts performance on verifiable domains with more RL training." — https://rlhfbook.com/c/01-introduction
- "At a machine learning level, this section is the subject with the highest complexity in the RLHF process." — https://rlhfbook.com/c/06-policy-gradients
- "the largest determining factor in its success is the data provided as inputs to the process" — https://rlhfbook.com/c/06-policy-gradients
- "the per-token importance sampling ratio is often numerically unstable" — https://rlhfbook.com/c/06-policy-gradients
- "RLVR can involve hundreds or thousands of epochs over the same few data points to give the model time to learn new behaviors" — https://rlhfbook.com/c/07-reasoning
- "What is important here is the correlation between downstream performance and an increase in the number of tokens generated" — https://rlhfbook.com/c/07-reasoning
- "it is a very strong optimizer, which causes it to pull all the possible increase in reward out of the environment" — https://rlhfbook.com/c/14-over-optimization
- "RLHF is built around the fact that we do not have a universally good reward function for chatbots." — https://rlhfbook.com/c/14-over-optimization
- "This course is roughly aimed at early AI PhD or master's students, but it is designed to be accessible to anyone willing to put in the work." — https://rlhfbook.com/course

## Why it matters for RL practitioners
It is the one place where the policy-gradient variants used on LLMs today are written side by side, in one notation, with the implementation details (where the KL goes, how losses are aggregated, what the importance ratio does) that decide whether a run is stable. Read chapter 6 before choosing between PPO, GRPO, GSPO or CISPO, and chapters 14-15 before trusting a rising reward curve. Its centre of gravity is still preference learning for chat models; for agentic, multi-turn RL and environment design you will need the papers in the agentic-RL and environments sections, and the book points to them rather than replacing them.

## Themes
2 algorithms · 3 RLVR & reasoning · 6 reward models · 7 reward hacking & over-optimization · Courses & books
