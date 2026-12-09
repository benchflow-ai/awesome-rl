# Notes — "Experimenting with Reinforcement Learning with Verifiable Rewards (RLVR)"
**Authors:** Nathan Lambert (Ai2) · **Venue/Year:** AI seminar talk, posted April 2025 · **URL:** https://www.youtube.com/watch?v=zYeIqzULzr0 · **Type:** talk

## Summary
The Ai2 post-training lead, whose Tülu 3 work named RLVR, walks through what RLVR is, how it grew out of RLHF, and what Ai2's own experiments did and did not show. RLVR replaces the reward model with a checking function (math answer match, instruction constraints such as "all lowercase", unit tests), and in practice the "environment" for single-turn RLVR barely exists: a prompt, a completion, a score. The talk's value is its candor about variance: RL gains on top of SFT and DPO were small and inconsistent, iterating RLVR from an RL checkpoint kept adding points, seeds matter more than in SFT or DPO, switching PPO to GRPO helped substantially but he attributes that to variance control as much as to the algorithm, and Dr. GRPO's normalization fixes made no visible difference in their runs. He ends by asking whether post-training compute could approach pre-training compute.

## Key points
- RLHF was "necessary but not sufficient" for ChatGPT and laid the infrastructure that RLVR runs on; he still argues for more RLHF research because it addresses harder, less benchmark-aligned problems. [03:27]-[06:03]
- Post-training stages as three objectives: SFT teaches format and features, preference tuning captures style and some reasoning, RL fine-tuning is the most open-ended. He subscribes to the elicitation view: behaviors exist after pre-training at low probability and RL upweights the useful ones. [10:15]-[12:57]
- For single-turn RLVR, the environment "doesn't really exist": the next state is an unrelated new prompt. [13:20]-[14:08]
- Verifiers in practice: math-verify style answer checks, LLM-as-judge for softer factual checks, code sandboxes; many equivalent ways to write the same quantity make answer checking non-trivial; multi-domain RL will need reward weighting and shaping. [15:17]-[18:17]
- First reaction from RL people: curves look like textbook RL and are stable across a KL-penalty sweep from 0.1 to 0.001. [20:11]-[21:21]
- Iterated RLVR (restart RL from the RL checkpoint, same prompts) kept raising scores for OLMo 2; he calls these exploratory, not rigorous. [21:21]-[22:28]
- Variance: RL gains over DPO ranged from roughly none to about two points on average with no intuition for when; SFT and DPO show about one point of seed variation; industry reportedly launches many RL runs and kills the worse early curves; Ai2 ran 2 to 5 seeds for 1 to 2 days. [22:28]-[25:58]
- GRPO dissected: no value function; KL in the loss rather than the reward; per-token length normalization; DAPO and Dr. GRPO change the normalization and drop the standard deviation; his reading is that removing the std term trades one weighting of easy and hard prompts for another, with no free lunch. [26:22]-[34:30]
- In Ai2's runs Dr. GRPO showed no big difference from the default; implementation and data matter more than these variants. [34:30]-[36:04]
- PPO to GRPO gave large gains from Tülu 3 to 3.1, which he attributes partly to controlling variance across seeds. [36:28]-[37:39]
- Next directions: length control (L1), reasoning on/off, RL directly on base models, multiplication-table RL that improved downstream math benchmarks, and rewards partway between verifiable and preference (factual answer checking). [37:39]-[41:32]
- Provocation: DeepSeek V3 spent a tiny fraction of its compute on post-training, while team members said R1's RL took a few weeks, so post-training compute could approach pre-training; RL is currently the most popular way to buy inference-time scaling. [42:18]-[46:10]

## Verified quotes
- "the way to think about this is RHF was necessary but not sufficient for models like chat GPT" — [03:27] *(caption "RHF" = RLHF)*
- "subscribe to the elicitation view of post- training which is at pre-training most of these behaviors exist." — [12:34]
- "And the environment is is the most contrived part where the environment doesn't really exist." — [13:20]
- "in industry they would do something where they start many RL runs at once and then they look at the early learning curves and kill the ones that are worse" — [24:02]
- "And it's like, I know, we don't really see any big difference." — [34:55] *(on Dr. GRPO vs default GRPO in Ai2's runs)*
- "implementation and the data that it's interacting with is very much more important than some of these subtle differences." — [35:40]
- "RL is the most popular way to do inference time scaling" — [38:03]

## Why it matters for RL practitioners
Watch this before reading the next GRPO-variant paper. An open lab that ships full recipes reports that the loss tweaks barely moved its numbers while seed variance and data dominated, and it shows how much of "RL works" in 2025 was getting stable curves at all. Budget for multiple seeds, compare to a strong DPO checkpoint, and be skeptical of single-run deltas of a point or two. The talk dates from April 2025, before multi-turn tool-use RL and Olmo 3; for the current open recipe, read Ai2's later reports.

## Themes
2 · 3 · 6 · 9
