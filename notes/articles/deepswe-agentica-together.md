# Notes — "DeepSWE: Training a Fully Open-sourced, State-of-the-Art Coding Agent by Scaling RL"
**Authors:** Michael Luo, Naman Jain, Jaskirat Singh, Sijun Tan et al. (Agentica team and Together AI; Ce Zhang, Raluca Ada Popa, Koushik Sen, Ion Stoica among the authors) · **Venue/Year:** Together AI blog, July 2025 · **URL:** https://www.together.ai/blog/deepswe · **Type:** blog

## Summary
DeepSWE-Preview is Qwen3-32B trained as a SWE agent with reinforcement learning alone, no distillation SFT, on 4.5K tasks from R2E-Gym, using Agentica's rLLM framework on 64 H100s for six days. It reaches 42.2% Pass@1 on SWE-bench Verified (averaged over 16 runs), 71.0% Pass@16, and 59% with hybrid test-time scaling that combines an execution-free verifier with execution-based test generation. The post earns its place through what it discloses: the reward (pass a sample of fail-to-pass and pass-to-pass tests within five minutes, else zero), the infrastructure failure that forced a move from a Docker daemon to Kubernetes, every change to GRPO and why, the behaviours RL produced, and a section on experiments that did not work. The team released the dataset, code, and training and evaluation logs.

## Key points
- **Task data.** 4.5K problems from a subset of R2E-Gym, with repositories that overlap SWE-bench Verified (for example sympy) removed. Each problem maps to its own Docker image.
- **Action space.** Four tools from R2E-Gym: execute bash, search, a file viewer/editor, and finish/submit.
- **Reward.** Binary outcome: 1 if the patch passes a selected sample of pass-to-pass and fail-to-pass tests within 5 minutes (the official SWE-bench limit is 30), 0 on any failure or timeout.
- **Infrastructure.** Each RL iteration of the final run started 512 containers (batch 64, 8 rollouts each); with parallel experiments this crashed the Docker daemon. They added Kubernetes support to R2E-Gym, with worker nodes of about 200 CPU cores and over 6 TB of NVMe holding preloaded images, autoscaling past 1,000 cores.
- **GRPO++.** Clip-high and no KL loss (from DAPO); no reward standard deviation and loss normalised by maximum context length (from Dr. GRPO); a leave-one-out baseline (from RLOO); no entropy loss; and their own compact filtering.
- **Compact filtering.** Trajectories that hit the context limit, the step limit or the 20-minute generation timeout are masked from the loss. The stated reason: an agent can pass the tests by accident and then keep editing files, and rewarding that reinforces bad multi-step behaviour; masking also rewards deliberate submission.
- **Curves.** The post says 200 RL steps took SWE-bench Verified Pass@1 from 23% to 42%. Over training, response length per step falls while the number of environment steps rises.
- **Test-time scaling.** Raising the context limit beyond 32K adds 2% or less. Hybrid verification over 16 rollouts reaches 59%, and most of the gain is already there at 8 rollouts.
- **Emergent behaviour.** The agent learns to look for edge cases and to run the repository's existing regression tests, and to spend about 2K thinking tokens on localisation steps against about 100 to 200 on routine navigation.
- **What failed.** RL on top of SFT checkpoints trained on Claude Sonnet 3.7/4 trajectories did not improve within 100 iterations; RL on SWE-smith and SWE-Gym showed limited gains with many tasks that no rollout solved; RL in Qwen3's non-thinking mode gave little improvement.
- **Caveats.** The reward runs only a sample of tests under a shorter timeout than the official harness, the headline 59% depends on a trained verifier and 16 rollouts, and the results are on SWE-bench Verified alone.

## Verified quotes
- "To keep things simple, our reward function employs a sparse Outcome Reward Model (ORM):" — https://www.together.ai/blog/deepswe
- "During our final training run each RL iteration spawned 512 (BS=64, 8 passes) Docker containers in parallel." — https://www.together.ai/blog/deepswe
- "LLM agents may stumble upon correct patches and pass all tests without knowing." — https://www.together.ai/blog/deepswe
- "Entropy loss introduces higher instability and eventually leads to exponentially increasing entropy, which collapses training." — https://www.together.ai/blog/deepswe
- "For all attempts, the model performance did not improve after 100 iterations." — https://www.together.ai/blog/deepswe
- "Overall, we found that R2E-Gym works best for RL training, since it provided sufficient curriculum learning for the agent to solve increasingly more difficult problems over time." — https://www.together.ai/blog/deepswe
- "For SWE-related tasks, scaling the number of output tokens does not seem to be effective." — https://www.together.ai/blog/deepswe

## Why it matters for RL practitioners
It is the closest thing to a reproducible lab notebook for SWE RL: one base model, one public gym, a binary reward, a named list of objective changes, and the failures, with logs to check against. Three lessons carry beyond this model. Task difficulty matters more than task count; the gym that gave a curriculum beat larger ones where most tasks were never solved. Infrastructure is part of the method, since container orchestration capped how fast they could run. Masking truncated or timed-out trajectories decides which behaviour gets credit, so treat it as reward design as well as a stability fix. Be careful generalising the negative result on SFT-then-RL; it is four attempts at 100 iterations on one base model, and later open and frontier recipes (Kimi-Dev, CWM, Composer 2) do run RL after SFT or continued pretraining.

## Themes
4c SWE & coding agents · 2 algorithms (GRPO variants) · 5 environments (R2E-Gym, container scale) · 8 infrastructure (Kubernetes for rollouts) · 6 verifiers (hybrid test-time scaling)
