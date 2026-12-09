# Notes — "Group-in-Group Policy Optimization for LLM Agent Training"
**Authors:** Lang Feng, Zhenghai Xue, Tingcong Liu, Bo An (Nanyang Technological University, Skywork AI) · **Venue/Year:** NeurIPS 2025 (arXiv May 2025, v3 Oct 2025) · **URL:** https://arxiv.org/abs/2505.10978 · **Type:** paper

## Summary
GiGPO asks whether you can get step-level credit assignment for multi-turn LLM agents without giving up what made GRPO popular: no critic, low memory, stable training. Its answer is a second, nested grouping. At the episode level it computes GRPO's usual relative advantage over a group of complete trajectories run on the same task from the same initial state. At the step level it looks back over those trajectories, finds environment states that recur (the same web page, room or game screen reached by several rollouts, often because of loops and wasted actions), groups the actions taken from each such "anchor state", and computes a relative advantage among them from discounted returns. The two advantages are summed with a weight. On ALFWorld and WebShop with Qwen2.5-1.5B and 7B Instruct it beats GRPO by roughly 9 to 13 points, beats PPO with a critic, and the extra computation is a hashmap lookup. When no state ever repeats, the step term is zero and the method reduces to GRPO. The released verl-agent codebase is where several follow-ups live (the HGPO recipe ships inside it), and later agentic credit-assignment papers (HGPO, HCAPO, SDAR) evaluate on the same two benchmarks.

## Key points
- **The problem as stated:** in agent tasks an ALFWorld episode "may include up to 50 steps and over 20k tokens", rewards are sparse, and plain group-based RL gives every step in a trajectory the same advantage.
- **Episode-level advantage:** standard GRPO-style normalisation of total returns across a group of trajectories with identical task and initial state.
- **Step-level advantage:** retroactively build groups of (action, discounted return) pairs that share an identical environment state across the group's trajectories; normalise within each group. The discount γ makes an action's credit depend on what followed it.
- **Combined advantage:** episode advantage plus ω times step advantage; a sensitivity analysis on ω is in Appendix E.5.
- **Results (Table 1, three seeds):** GiGPO without std normalisation beats GRPO by 13.3 points on ALFWorld and 10.6 on WebShop at 1.5B, and by 12.6 and 9.1 at 7B. PPO with a critic reaches 54.4% on ALFWorld at 1.5B and 80.4% at 7B, below GiGPO, and needs a separate value network.
- **Ablation:** removing either the episode or the step advantage degrades performance; the step term matters most on the harder ALFWorld subtasks (Cool, Pick2) and on WebShop. Std normalisation is task-dependent and can exaggerate gradients from very hard or imbalanced groups.
- **How often states repeat:** in ALFWorld, singleton step groups stay under 35% of groups throughout training, so most states recur. Very large groups (10 or more) are common early, when the policy loops, and shrink as it learns to avoid dead ends.
- **Cost:** anchor grouping takes about 0.01 s and the step advantage about 0.53 s per iteration, under 0.002% of iteration time.
- **Search agents:** for search-augmented QA (Search-R1 settings, group size 5, at most 4 turns) exact state matching is replaced by similarity-based grouping with a 0.9 longest-matching-subsequence threshold; the paper reports 42.1% (3B) and 47.2% (7B) average.
- **Context handling:** the verl-agent framework builds each step's input from a bounded history (2 past steps for ALFWorld and WebShop) instead of concatenating the full history as RAGEN and Search-R1 do; keep this in mind when comparing numbers across frameworks.
- **Caveat:** the method depends on detecting identical states. In open-ended environments (real web pages with dynamic content, GUIs with timestamps) exact matches are rare, and the follow-up HGPO paper from overlapping authors (arXiv 2602.22817) argues that steps grouped this way can have inconsistent histories, which biases the step advantage.

## Verified quotes
- "Naively applying existing group-based RL algorithms in such settings collapses step-level distinctions, undermining their effectiveness." — https://arxiv.org/abs/2505.10978 (§1)
- "The key insight behind GiGPO is that, under identical tasks and initial environment conditions, many trajectories within the group encounter the same states multiple times due to ineffective actions or loops, such as revisiting the same webpage, room, or game scene." — https://arxiv.org/abs/2505.10978 (§1)
- "GiGPO w/o std surpasses GRPO by 13.3% on ALFWorld and 10.6% on WebShop at 1.5B, and by 12.6% and 9.1%, respectively, at 7B." — https://arxiv.org/abs/2505.10978 (§5.2)
- "These operations account for < 0.002% of the total per-iteration training time, demonstrating that GiGPO shares the same high computational efficiency as GRPO." — https://arxiv.org/abs/2505.10978 (§5.6)
- "A potential limitation of GiGPO is its reliance on state matching for anchor group construction." — https://arxiv.org/abs/2505.10978 (§6)

## Why it matters for RL practitioners
If you already run GRPO on a multi-turn agent, GiGPO is the cheapest credit-assignment upgrade to try: it needs a state key you can hash, no value model and no extra rollouts, and it degrades gracefully to what you have. The paper's own diagnostic (how many states recur across a group) is worth logging even if you do not adopt the method, because it tells you how much your policy is looping. Be careful with three things. The benchmarks are ALFWorld and WebShop with small Qwen2.5 models, where states repeat often by construction; on live websites or GUIs you will need a similarity function, and choosing it is a design decision the paper only touches. Std normalisation of advantages can hurt on hard tasks. And because verl-agent uses a short per-step history, headline numbers are not directly comparable with full-history frameworks.

## Themes
4a multi-turn RL & credit assignment · 2 algorithms (group-relative advantages) · 8 infrastructure (verl-agent) · 5 environments (ALFWorld, WebShop)
