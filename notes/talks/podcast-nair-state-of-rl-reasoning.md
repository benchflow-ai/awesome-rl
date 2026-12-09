# Notes — "[State of RL/Reasoning] IMO/IOI Gold, OpenAI o3/GPT-5, and Cursor Composer — Ashvin Nair, Cursor"
**Speaker/Guest:** Ashvin Nair (Cursor; previously OpenAI reasoning and code teams, Berkeley RL PhD with Sergey Levine), with swyx · **Venue:** Latent Space (recorded at NeurIPS 2025), 2025-12-30 · **Type:** podcast · **URL:** https://www.latent.space/p/state-of-rlreasoning-imoioi-gold (video: https://www.youtube.com/watch?v=4JHXU1Cpcsc)

Transcript used: YouTube auto-captions (`[mm:ss]`, ~20-second blocks, speaker turns marked only by `>>`). Caption errors in names are fixed in italics after a quote.

## Summary
A 45-minute hallway interview with someone who was on OpenAI's reasoning work from before o1 through o3 and then moved to lead model work on Cursor's Composer. Three points carry it. First, his reading of RL for LLMs in late 2025: it is "a weird funny tool" that can master its training distribution with little effort but "doesn't really generalize beyond the training distribution that much", so progress means bringing economically useful tasks, with their full context, into the training distribution by co-designing product and model; that is his stated reason for moving to Cursor, where online RL on Tab ships a policy update roughly every two hours. Second, a first-hand version of the o1 origin story: conviction from leadership that RL would work once pretraining was good enough, and a small-model prototype whose reasoning traces and math scores justified scaling. Third, a lesson from the 2017-2022 deep RL era: off-policy methods and value functions largely did not pan out because the community overfit to benchmarks through many tunable knobs, and academia rewards complicated ideas over simple ones that scale.

## Key points
- **Benchmark wins versus real-world change.** If told in 2022 that models would reach IOI gold he would have assumed AI was solved; "life is still the same" [07:07].
- **Lessons from deep RL 2017-2022.** Off-policy learning and value functions "hasn't really panned out"; the community "overfit to the benchmarks pretty heavily" via new knobs tuned at a meta level; academia rewards math-heavy ideas with knobs over simple ideas that scale [09:24-11:17].
- **RL is peaky.** RL on LLMs can be best in the world on its training distribution "with like not that much effort", but generalises little, so the task distribution must be brought in-distribution [12:25-12:46].
- **Context is the bottleneck for automating jobs.** His own OpenAI job (hyperparameter-scaling research for RL) was mostly accumulated knowledge from a year of sweeps and plots, not code; a product must capture that context before RL can use it [15:22-16:30].
- **RLHF as a side branch.** Human feedback mostly elicits personality because "you can't really pour that much compute into it"; the conviction (he credits Ilya Sutskever and Jakub Pachocki) was that RL beyond imitation was the path [22:33-23:42].
- **The o1 prototype.** RL on "a pretty small model" produced unusually accurate reasoning traces and surprisingly good math scores, after which resources went to scaling the new curve; by early 2024 "this recipe like really works" and IMO/IOI-level results looked predictable [24:51, 27:28].
- **Progress feels smooth inside labs.** Many inconclusive experiments are stacked; the internal-to-external lead is now "about one to two months" (swyx's estimate, which he accepts) [25:59-27:04].
- **Labs converged.** "A lot of the labs have kind of like converged onto some similarish way of doing RL" and are back at the same frontier [31:36].
- **Online RL at Cursor.** The Tab model gets a policy update about every two hours from user interactions, easier at a small company where product and ML sit together [33:55-34:39].
- **Continual learning.** Models are "a few orders of magnitude" of data efficiency away from never repeating a mistake; deployment tokens are a tiny fraction of pretraining tokens, so capacity is not the obstacle [35:22-42:02].
- **Interview question.** "Why is off policy RL unstable" is his question for RL candidates; Cursor's need is "data and rewards for code" [44:14-44:36].

## Verified quotes
- "I think in retrospect, I had to say that um we probably kind of overfit to the benchmarks pretty heavily." — [09:47]
- "I think my view it is something like RL the way it's applied to LMS right now is kind of a weird funny tool where it doesn't really generalize beyond the training distribution that much." — [12:25] *(caption: "LMS", i.e. LLMs)*
- "So I think what we had to do is bring the world of economically useful tasks in distribution for RL" — [12:46]
- "I think human feedback is kind of like a a bit of like a side branch because you can't really pour that much compute into it, right?" — [23:19]
- "just this like you know like uh like running RL on even like a pretty small model producing like very interesting reasoning traces and like getting like uh surprisingly good scores on math." — [24:51]
- "it does seem like basically um a lot of the labs have kind of like converged onto some similarish way of doing RL" — [31:36]
- "Like like a policy update every two two hours or something." — [34:17]
- "why is off policy RL unstable is kind of I think like a good uh question to like yeah dive into." — [44:14]

## Why it matters for RL practitioners
This is the clearest insider statement of the "RL does not generalise much, so bring the work in-distribution" view that motivates product-side RL (Cursor's Composer and online Tab RL, company-specific environments). Combined with his account of the deep-RL era overfitting to benchmarks, it argues for judging RL methods on held-out, realistic tasks and for investing in the environment and context layer more than in new algorithms. Caveats: auto-captions with unlabeled turns; the o1 history is one participant's recollection and contains no numbers; and "doesn't generalise" is his judgement, which others on this list (Douglas, Millidge) dispute.

## Themes
1 (why RL now, o1 history) · 3 (RLVR generalisation debate) · 4c (coding agents, Composer) · 5 (environments from product context) · 8 (online RL from deployment)
