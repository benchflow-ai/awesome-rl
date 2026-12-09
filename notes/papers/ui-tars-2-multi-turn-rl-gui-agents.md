# Notes — "UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning"
**Authors:** Haoming Wang, Haoyang Zou, Huatong Song et al. (ByteDance Seed) · **Venue/Year:** technical report, arXiv September 2025 · **URL:** https://arxiv.org/abs/2509.02544 · **Type:** report

## Summary
UI-TARS-2 is ByteDance Seed's native GUI agent, and its report is the most detailed public account of multi-turn RL for computer use. Training runs through a data flywheel (continual pre-training, SFT and RL feeding each other), an all-in-one sandbox (a cluster of several thousand cloud VMs running Windows, Ubuntu and Android; a hardware-accelerated browser sandbox for games; file system and terminal access alongside the GUI), and an asynchronous, stateful rollout system that trains from a partially filled pool so long-tail episodes do not stall updates. The RL itself is PPO with the long-horizon fixes from VAPO and VC-PPO: decoupled GAE, length-adaptive GAE, value-model pretraining and clip-higher. Rewards come from function verifiers in games, an LLM judge against reference answers for browsing tasks, and UI-TARS-2 itself as a generative outcome reward model for open-ended GUI tasks. Vertical agents trained separately from one SFT checkpoint (GUI-Browsing, GUI-General, Game, GUI-SDK) are merged by parameter interpolation instead of joint RL. Reported results: 88.2 on Online-Mind2Web, 47.5 on OSWorld, 50.6 on WindowsAgentArena, 73.3 on AndroidWorld, and a mean normalised score of 59.8 across 15 games.

## Key points
- **Algorithm choice:** in their preliminary comparison PPO beat GRPO with higher and less volatile reward on GUI-Browsing and GUI-General, so the main runs use PPO with a critic.
- **Critic fixes:** value estimates from plain PPO were often negatively correlated with reward; offline value pretraining under a fixed (SFT) policy with λ = 1.0 fixed that and gave consistently higher reward. Decoupled GAE uses different λ for policy and critic; length-adaptive GAE sets λ_policy = 1 − 1/(αl) with α = 0.05.
- **Reward models:** the generative ORM reads the full text history plus the last five screenshots. On 300 human-annotated traces it scores F1 83.8, with a relatively high false-positive rate, and still trained well; the authors argue an incorrect final outcome often follows many correct steps, so false positives still reward mostly useful behaviour.
- **No visible reward hacking:** manual inspection of rewards from the generative RM and from GPT-4o-as-judge found no substantial hacking, and training reward tracked downstream benchmark gains.
- **Entropy rises:** unlike reasoning RL, where entropy usually falls, GUI and game RL often showed entropy increasing during training, which they read as continued exploration.
- **Interaction length:** on GUI-General tasks the number of steps per episode fell as reward rose. They also note agents often learn to use larger step budgets, and suggest putting step budgets into the reward.
- **Rollout system:** fully asynchronous server-based inference, streaming training once enough completed traces reach a minimum batch size (incomplete traces stay in the pool), and stateful environments that persist across tool calls.
- **Merging over joint RL:** domains differ too much in action spaces, horizons and rollout cost for joint RL to be practical; specialist models from the same checkpoint are combined by parameter interpolation.
- **Inference-time scaling:** on games, performance rises steadily as the step budget grows, while baselines flatten.
- **Caveats:** the sandbox and data flywheel are internal and the GitHub repository for the UI-TARS line is now archived, so this is a design reference more than something to reproduce.

## Verified quotes
- "However, in our preliminary evaluation, we find that PPO consistently outperforms GRPO by a clear margin." — https://arxiv.org/abs/2509.02544 (§3.3)
- "In our preliminary experimental exploration, we observed that the value estimates of PPO-trained models were often negatively correlated with the obtained rewards." — https://arxiv.org/abs/2509.02544 (§3.3)
- "Whereas reasoning RL often shows monotonic entropy reduction (reflecting a shift toward deterministic exploitation), our GUI and web-game experiments frequently exhibit rising entropy during training" — https://arxiv.org/abs/2509.02544 (§3.3)
- "On this benchmark, UI-TARS-2 achieved an F1 score of 83.8 as the generative ORM in the binary classification setting, indicating reasonably strong robustness." — https://arxiv.org/abs/2509.02544 (§3.3)
- "More broadly, interaction scaling is a common phenomenon in agent RL: models often learn to exploit larger budgets, prolonging trajectories before convergence." — https://arxiv.org/abs/2509.02544 (§3.3)
- "domains differ substantially in action/state spaces, task horizons, and rollout complexity, making large-scale joint optimization unstable and computationally prohibitive." — https://arxiv.org/abs/2509.02544 (§2.6)

## Why it matters for RL practitioners
Most open agentic-RL work uses GRPO; this report is the strongest evidence that for long, visually rich, multi-turn episodes a properly initialised critic is worth the cost, provided you pretrain the value model and use length-aware GAE. Its reward findings are equally practical: an imperfect generative judge of task success can drive RL on GUI tasks, which matters because most real computer-use tasks have no programmatic verifier. Watch two signals they report, entropy (which may rise rather than fall, and that is not necessarily a problem here) and steps per episode (which can grow because the agent learns to use its budget). The limits: the comparisons with GRPO are described as preliminary, the infrastructure is internal, and the benchmark numbers are the authors' own runs.

## Themes
4d web & computer use · 2 algorithms (PPO vs GRPO, GAE variants) · 6 reward models (generative ORM, VLM-as-verifier) · 8 infrastructure (asynchronous stateful rollouts) · 5 environments (GUI and game sandboxes)
