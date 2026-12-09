# Notes — "Frontier post-training recipe review with Finbarr Timbers"
**Speaker/Guest:** Finbarr Timbers (then Ai2; ex-DeepMind), with Nathan Lambert (Interconnects) · **Venue:** Interconnects interview #18, 2026-06-16 · **Type:** podcast (with slide deck) · **URL:** https://www.interconnects.ai/p/frontier-post-training-recipe-review (video: https://www.youtube.com/watch?v=sbXEPxIazqY)

Transcript used: the full transcript and the written technical summary published on the episode page (speaker turns carry `hh:mm:ss` timestamps; the published transcript skips from 00:39:12 to 00:45:51).

## Summary
A 57-minute walk through how post-training recipes changed from InstructGPT to mid-2026, by two people who built Olmo 3's post-training. The arc: InstructGPT's SFT, reward model, PPO; Llama 2/3's multi-round rejection sampling, SFT and DPO; Tülu 3's SFT, DPO, RLVR; DeepSeek R1 making large-scale RL the centrepiece with SFT as a cold start; and the 2026 pattern, multi-teacher on-policy distillation (MOPD): train several domain-specialist teachers with SFT then RL, then train one student on its own rollouts with a token-level reverse-KL loss to the relevant teacher (MiMo-V2-Flash introduced it; DeepSeek V4 and Nemotron 3 Ultra scale it to more than ten teachers). The page's summary gives the reasons: mixing math, code and agentic RL in one run trades capabilities off, specialists are cheap and organisationally parallel, and on-policy distillation matured. The discussion adds practical texture: Olmo 3 "ported reasoning into our existing recipe", which was faster but has "a lower ceiling"; recipes mirror org charts; DPO is disappearing from frontier recipes, though Nemotron 3 Super still saw large gains from an RLHF stage; Nemotron 3 Ultra reports that teachers from very different pipelines cannot be merged by naive on-policy distillation; Kimi K2.5 and GLM-5 use opposite temperature schedules; and hosted fine-tuning APIs (Tinker) make sense for academics and new labs.

## Key points
- **Four canonical recipes.** InstructGPT (with Llama 2/3 and Tülu 3 as practical variants), DeepSeek R1 (RL-first, SFT as cold start), and the 2026 multi-teacher distillation recipes [00:06:16].
- **MOPD defined.** The student samples its own trajectories, routes them to domain teachers, and is trained with a per-token distillation KL loss; it slots into existing RL frameworks and can be combined with verifiable-reward losses [00:23:00, 00:24:45].
- **Why MOPD (page summary).** Mixed-domain RL becomes "expensive and conflict-prone", specialists are parallelisable across teams, and on-policy distillation know-how matured.
- **DeepSeek's path.** V3 (SFT + GRPO), R1 (multi-stage RL), V3.1 (hybrid think/non-think, described by everyone who does it as hard to train), V3.2 (six RL specialists, SFT distillation, one mixed GRPO run), V4 (10+ experts, MOPD) [00:19:18-00:22:21].
- **SFT's role changed.** In R1-style recipes SFT is mainly a cold start for RL; DPO drops out of frontier recipes [00:14:11].
- **Why DPO lingers in open recipes.** Lambert's hypothesis: when SFT data comes from much stronger outside models, DPO cleans up the rough distribution; cleaner industrial on-policy pipelines lose the need [00:15:27].
- **Preference learning still pays.** Nemotron 3 Super saw "pretty massive gains" from a traditional RLHF stage; some recipe changes follow fashion more than ablations [00:17:05].
- **Teacher compatibility.** Nemotron 3 Ultra found teachers trained with substantially different pipelines could not be merged by straightforward on-policy distillation, because student rollouts fall out of distribution for the teacher; Timbers cites work suggesting distilling from intermediate checkpoints in stages [00:28:10-00:30:17].
- **Conservative recipes can win.** MAI-Thinking-1 used three specialist RL climbs, trace-distillation SFT and a final RL climb; "if you try to make too many changes at once, it's really easy for the recipe to collapse under its own complexity" [00:31:48].
- **Contradictory details.** Kimi K2.5 and GLM-5 report opposite temperature schedules; GLM-5 describes difficulty curricula and filtering that other reports omit [00:35:43-00:36:12].
- **Hosted RL training.** Cursor trained with Fireworks, whose fast weight transfer scales RL inference; Tinker-style APIs are a sensible start for academics and new post-training labs, and training on the provider's inference engine removes train/inference mismatch [00:45:51-00:47:11].

## Verified quotes
- "Multi-teacher On-Policy Distillation (MOPD) is the pattern showing up across the 2026 frontier." — technical summary on the episode page
- "RL got expensive and conflict-prone. Mixing math, code, and agentic RL in one run eventually trades capabilities off against each other." — technical summary on the episode page
- "But what we did was we, like, ported reasoning into our existing recipe-" — Nathan Lambert, [00:05:12]
- "... which is a simpler task, but has, like, a lower ceiling, in my opinion." — Nathan Lambert, [00:05:22]
- "And then the other interesting bit is, you know, DPO, uh, starts to disappear at this point from the leading recipes." — Finbarr Timbers, [00:14:11]
- "So I think some of these changes are more, you know, driven by what's in fashion rather than perhaps like a fully rigorous, you know, set of ablations." — Finbarr Timbers, [00:17:05]
- "So the paper that kind of, that named this term was the MimoFlash V2 paper." — Nathan Lambert, [00:23:00] *(MiMo-V2-Flash)*
- "'cause I think, you know, if you try to make too many changes at once, it's really easy for the recipe to collapse under its own complexity, and I've seen that a bunch of times, you know, across my career." — Finbarr Timbers, [00:31:48]

## Why it matters for RL practitioners
This is the shortest reliable map of where RL sits in frontier post-training as of mid-2026: RL trains domain specialists, and on-policy distillation (not one giant mixed RL run) merges them. If you are designing a recipe, it tells you which papers to read (DeepSeek V3.2/V4, MiMo-V2-Flash, Nemotron 3 Super/Ultra, MAI-Thinking-1, Kimi K2.5, GLM-5), what open recipes like Olmo 3 leave out, and which details are still contested (teacher compatibility, temperature schedules, whether DPO or RLHF stages are worth keeping). Caveats: it is a review of technical reports, not new experiments, the slide summary was "created with AI assistance" per the page, and the reports themselves disclose selectively.

## Themes
2 (on-policy distillation, DPO vs RL) · 3 (open and frontier recipes) · 8 (hosted RL training, train/inference mismatch) · 4 (agentic RL stages in recipes)
