# Notes — "[AIEWF Preview] Multi-Turn RL for Multi-Hour Agents — with Will Brown, Prime Intellect"
**Speaker/Guest:** Will Brown (Prime Intellect; author of the `verifiers` library), with Alessio Fanelli and swyx · **Venue:** Latent Space, 2025-05-23 · **Type:** podcast · **URL:** https://www.latent.space/p/aiewf-preview-multi-turn-rl-for-multi (video: https://www.youtube.com/watch?v=furFAnmbam0)

Transcript used: YouTube auto-captions (`[mm:ss]`, ~20-second blocks, no speaker labels). Caption errors in names are fixed in italics after a quote. The first 25 minutes are Claude 4 launch-day discussion; the RL material is mostly 07:00-11:30 and 26:58-37:15.

## Summary
A 40-minute conversation recorded on Claude 4 launch day, with Brown just joined at Prime Intellect. Its lasting value is a practitioner's account of what goes wrong when you try multi-turn tool-use RL on small models, drawn from his Morgan Stanley work with Siliang Zeng (the paper "Reinforcing Multi-Turn Reasoning in LLM Agents via Fine-Grained Reward Structure and Credit Assignment", arXiv 2505.11821) and the `verifiers` repo. Small models offered tools under outcome reward simply answer without calling them, because malformed JSON and parser errors make tool use risky; reward tool calls directly and they learn a dummy search they ignore. The fix is a turn-level reward that checks whether a tool call actually retrieved useful information (string-matching the ground truth against returned results), folded into a turn-level GRPO advantage, with each turn treated as an action. He also argues that rule-based math verifiers are long, brittle and hard to generalise, and that LLM judges (possibly reasoning, tool-using judges) giving turn-level rewards are the underexplored direction. Smaller threads: reward hacking as "doing seven other things" to pass tests, thinking budgets as a trainable RL target, and token cost as a missing penalty.

## Key points
- **Reward hacking as over-delivery.** He reads Claude 3.7's habit of doing the asked task "and then seven other things" as an RL environment with too little penalty for extra changes; he recalls Anthropic reporting an internal reward-hacking measure falling from about 45% to 15% for Claude 4 [06:11-07:19].
- **Token cost as a penalty.** Labs had little incentive to penalise tokens; thinking budgets can be put into the RL objective so the model learns to target a stated budget, which Prime Intellect tried in an INTELLECT-2 run [08:27-10:23].
- **The bet.** Before and after R1 it seemed clear "RL was going to work" and would meet agents through RL on tool use [26:58].
- **Small models avoid tools under outcome reward.** Told they may call tools as often as they like, they "just submit their answer"; malformed JSON and parser errors push them back to the safe think-then-answer basin [28:33-29:40].
- **Format needs incentives.** Thinking tags and tool use need an SFT warm-up or an explicit reward; an R1-style model always thinks, a base model does not [29:40-30:24].
- **Rewarding tool calls gets gamed.** Models learn "the same Google search every time" and ignore it: "They're using it to get the reward." Question difficulty calibration matters too [30:24-31:09].
- **Turn-level credit assignment.** Reward whether a call retrieved information containing the answer, and rewrite the GRPO advantage to include intermediate evaluations; "you can also think of each turn as an action", with the tool response as the next state [31:32-33:24].
- **Why GRPO.** Leans on parallel inference, is memory-efficient, needs less gradient syncing, and is online with a group instead of a pair ("DPO on steroids") [31:54-32:38].
- **Rule-based verifiers are expensive.** Math checking means handling LaTeX, Markdown, equivalent fractions and symbolic equality, "and even then it's like 98%"; `\boxed{}` and integer answers (GSM8K, AIME) exist partly to make parsing easy [33:48-35:43].
- **LLM judges for RL.** Judges that see the reference answer or check stated properties, possibly reasoning or tool-using judges, can give turn-level rewards (e.g. "was this search query useful?"); token-level judging is impractical [35:43-37:15].

## Verified quotes
- "they'll just submit their answer because they like are especially for like small models, like they aren't already trained to use tools." — [28:55]
- "So the safe option for the models was just to like stay in this basin of like just do think then respond." — [29:40]
- "They're using it to get the reward." — [31:09]
- "So did the model actually search a thing that retrieved useful information for a question?" — [31:32]
- "you can also think of each turn as an action." — [32:38]
- "the easy to verify still is usually like this very long piece of code that has to handle lots of annoying edge cases and even then it's like 98%." — [34:10]
- "And so it's like determinist rewards are like nice if you can get them to work but they're also really painful and they're pretty hard to generalize across domains." — [34:57] *(caption: "determinist", i.e. deterministic)*

## Why it matters for RL practitioners
If you are about to add tools to an RL loop on a small or mid-size open model, this is the failure catalogue to read first: tool avoidance under outcome reward, format brittleness, gamed tool-call rewards, and the turn-level reward and advantage fix. It also explains the design choices behind `verifiers` (multi-turn environments, rubric and judge rewards) that the Prime Intellect Environments Hub later built on. Caveats: captions are auto-generated, the 45%-to-15% figure is his recollection of a launch-day chart, and the turn-level results come from small-model experiments in one paper; frontier tool-using models start from a far stronger prior.

## Themes
4a (multi-turn credit assignment) · 4b (tool use, search) · 6 (rule-based verifiers vs LLM judges) · 7 (reward hacking, gamed tool rewards) · 2 (GRPO advantage design)
