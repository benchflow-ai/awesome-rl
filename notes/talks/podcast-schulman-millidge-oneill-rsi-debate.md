# Notes — "AI researchers debate how close we are to recursive self-improvement"
**Speaker/Guest:** John Schulman (Thinking Machines), Beren Millidge (Zyphra), Charlie O'Neill (Baseten), with Dwarkesh Patel · **Venue:** Dwarkesh Podcast, 2026-09-11 · **Type:** podcast (panel) · **URL:** https://www.dwarkesh.com/p/john-beren-charlie (video: https://www.youtube.com/watch?v=PrSf7IOYu-I)

Transcript used: the full transcript published on the episode page. It has section timestamps but no per-turn timestamps, so quotes cite their section.

## Summary
Three practitioners from open-ish labs (the RLHF lead behind ChatGPT, a model-lab CTO, and a head of model training) discuss what is happening in post-training in 2026, nominally framed around recursive self-improvement. The RL content is dense and specific. Schulman separates environments along two axes, difficulty (the easy-to-verify "benchmaxxing distribution") and realism (multi-turn, multi-objective, rubric- or human-feedback-graded), and uses it to explain why distilled students match teachers on benchmarks but not in use. O'Neill describes how online RL from product traffic works without GRPO groups (one rollout per user, heuristic advantage estimates, deploy only if an internal benchmark improves), and why small iterative SFT updates cause forgetting while RL "changes a very, very small amount about the model". Millidge answers the "RL learns one bit per episode" objection: mid-training gets the model most of the way, and RL's one bit has a far higher signal-to-noise ratio than SFT, which must match every reasoning token. They also discuss curricula (RL cannot climb if 128 rollouts never succeed), horizon generalisation versus cross-domain generalisation, and whether entropy collapse is a property of RL or of narrow verifiers and judges.

## Key points
- **Generalisation is the field's bet.** Schulman: "the most important advances are often types of generalization that we have no right to expect", including from verifiable to less verifiable tasks [00:00:00].
- **Humans keep the objective.** Schulman expects the longest-lasting human role to be specifying objectives (RLHF targets, constitutions, model specs), the reason post-training teams are large [00:00:00].
- **RL behaviour is cheap to distil.** "Anything that can be learned through RL can be distilled very easily, because it's a small number of bits", but distillation needs a realistic prompt distribution [00:18:39].
- **Difficulty versus realism.** Hard, easy-to-verify environments are easy to create; realistic ones need rubrics or human feedback. Naive distillation "end[s] up just matching the teacher on the benchmaxxing distribution" [00:18:39].
- **How research agents will be trained.** Schulman: a mix of human feedback for researchers' taste and practice environments for multi-step research projects, patched each iteration; O'Neill: labs turn recent internal bugs and fixes into environments [00:28:06].
- **Sim-to-real is the current paradigm.** Labs build simulated environments domain by domain (coding, then finance, then slides); Schulman doubts it will dominate forever because interactions with humans are hard to simulate [00:33:51].
- **Online RL from deployment.** O'Neill on Cursor's approach: no groups, one rollout per user, heuristic advantage, REINFORCE updates, ship only if an internal benchmark improves. Schulman: the bigger problem is "not knowing what the reward function should be for natural data" [00:33:51].
- **Forgetting under micro-updates.** Iterative SFT on successful traces causes catastrophic forgetting over hundreds of small updates; on-policy distillation delays it; RL adds capabilities but not explicit knowledge [00:45:24].
- **Curricula are necessary.** "If the model can't get it in 128 rollouts, it's very unlikely to get signal to progress" (Millidge); O'Neill cites RL failing to jump from grade-school to college math without intermediate rungs [01:00:33].
- **Environment asymmetries.** Environments where generating the hidden process is easier than recovering it, or where a bug found by many people becomes a compact task, are the cheap source of hard tasks; O'Neill expects diminishing returns in building them [01:00:33].
- **Model size under RL.** Rollout cost pushes down active parameters; ideally you size the model for "a decent pass@1" on your hardest environments [01:00:33].
- **Why RL works better than one bit per episode suggests.** Mid-training "takes the model almost 80% of the way"; RL's single bit is not drowned out by the noise of matching every token as in SFT [01:18:03].
- **Horizon generalisation.** O'Neill: RL did not give broad cross-domain transfer (math does not make you a great coder), but it did teach models to keep making progress over longer horizons [01:18:03].
- **Entropy collapse.** Schulman: RL cut stylistic diversity (recurring themes, names), and wide distillation from one model creates a monoculture; Millidge: collapse comes from exploiting simple verifiers and judges, "a problem with the judge" [01:24:54].

## Verified quotes
- "But the most important advances are often types of generalization that we have no right to expect." — John Schulman, [00:00:00 section]
- "Basically anything that can be learned through RL can be distilled very easily, because it's a small number of bits." — John Schulman, [00:18:39 section]
- "You could say this is the benchmaxxing distribution, because a lot of the most prominent benchmarks just involve doing some very hard puzzle-like task that's easy to verify." — John Schulman, [00:18:39 section]
- "It's really easy to screw up post-training in some way that doesn't show up in benchmarks." — John Schulman, [00:18:39 section]
- "I think your biggest problem is actually just not knowing what the reward function should be for natural data." — John Schulman, [00:33:51 section]
- "RL is good at getting capabilities in, but it's not as good at getting knowledge in, this very explicit knowledge of, "Ah, okay, this person does this at this law firm, and this is a very specific process we find."" — Charlie O'Neill, [00:45:24 section] *(inner quotes normalised)*
- "If the model can't get it in 128 rollouts, it's very unlikely to get signal to progress." — Beren Millidge, [01:00:33 section]
- "This takes the model almost 80% of the way to the final RL checkpoint often." — Beren Millidge, on mid-training, [01:18:03 section]
- "It's really a super dramatic increase in the signal-to-noise ratio during training, which is why RL is so dramatically efficient in terms of steps." — Beren Millidge, [01:18:03 section]
- "So I think that kind of diversity has definitely been cut down by RL a lot." — John Schulman, [01:24:54 section]

## Why it matters for RL practitioners
It is the most concrete 2026 conversation about post-training practice from people who can speak on the record: how to think about environment portfolios (difficulty and realism are different axes, and realism is what transfers), what online RL from product traffic looks like and why its reward is the hard part, why mid-training quality sets RL's ceiling, and why curricula matter when pass rates are near zero. Caveats: most claims are experience reports without data; some refer to other labs second-hand (Cursor's online RL, distillation by Chinese labs, the "80%" mid-training figure is Millidge's estimate); and the RSI and timeline framing is speculative. Read the RL sections (00:18:39 to 01:28:32) and skip the rest if short on time.

## Themes
3 (RLVR, why RL works) · 5 (environment design, curricula, sim-to-real) · 6 (rubrics, rewards from natural data) · 7 (entropy collapse, judge exploitation) · 8 (online RL from deployment) · 9 (model size for RL rollouts)
