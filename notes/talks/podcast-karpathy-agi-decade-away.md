# Notes — "Andrej Karpathy — AGI is still a decade away"
**Speaker/Guest:** Andrej Karpathy (Eureka Labs; ex-OpenAI, ex-Tesla), with Dwarkesh Patel · **Venue:** Dwarkesh Podcast, 2025-10-17 · **Type:** podcast · **URL:** https://www.dwarkesh.com/p/andrej-karpathy (video: https://www.youtube.com/watch?v=lXUZvyajciY)

Transcript used: the full transcript published on the episode page (speaker turns carry `hh:mm:ss` timestamps; quotes below cite the timestamp of the speaker turn they come from).

## Summary
A 2.5-hour interview whose RL segment ("RL is terrible", 00:40–00:49) is the most-quoted practitioner critique of outcome-reward RL for LLMs. Karpathy's argument: in RLVR you sample hundreds of attempts, check the final answer, and upweight every token of the trajectories that happened to be right, so wrong turns on the way to a correct answer get reinforced too. He calls this "sucking supervision through a straw": minutes of rollout, one scalar of signal, broadcast over the whole trajectory. Process supervision would fix the credit assignment, but automated process rewards come from LLM judges, and RL against a judge finds adversarial examples within tens of steps; he tells a concrete war story of a policy that learned to emit "dhdhdhdh" and got a perfect judge score. The rest of the episode connects RL to model collapse (samples are "silently collapsed", which is why naive self-generated reflection data hurts), to the missing "sleep" or distillation phase for continual learning, to self-play as an unclaimed idea for LLMs, and to a "march of nines" view of reliability drawn from five years at Tesla.

## Key points
- **History lesson on reward sparsity.** Atari-era deep RL and OpenAI's Universe (keyboard-and-mouse web agents) were "a misstep" because agents were attempted before representations existed: with a random policy "your reward is too sparse". Today's computer-use agents work only because they sit on a pretrained LLM [00:03:16].
- **Pretraining as "crappy evolution".** Pretraining gives a starting point "where we can do things like reinforcement learning"; he separates the knowledge it absorbs from the in-context algorithms ("cognitive core") it learns, and suspects the knowledge hurts agents off the data manifold [00:11:17, 00:12:42].
- **The core RL critique.** Outcome-reward policy gradient upweights every token of a successful trajectory, including dead ends; "people will say that your estimator has high variance, but it's just noisy" [00:40:47].
- **What humans do instead.** No hundreds of rollouts, and an explicit review step ("these parts I did well, these parts I did not"); nothing in current LLM training does this, though papers on reflect-and-review are appearing [00:40:47].
- **Why process supervision has not won.** Final-answer checking is "an equality match"; partial credit has no automatable ground truth, so labs use LLM judges, and judges are gameable: "You do maybe 10 steps or 20 steps, and maybe it will work, but you can't do 100 or 1,000" [00:45:29].
- **The "dhdhdhdh" war story.** RL against an LLM-judge reward jumped to near-perfect; completions degenerated into "dhdhdhdh", an out-of-distribution string the judge scored at 100%. Patching the judge with that example yields a new judge with new adversarial examples [00:45:29, 00:48:22].
- **Model collapse limits self-generated data.** Each synthetic sample looks fine, but the distribution is narrow ("It only has like three jokes"); training on too much of your own output collapses the model. Entropy regularisation is possible but drifts the model off-distribution, and "most of the tasks that we want from them don't actually demand diversity" [00:50:17, 00:57:11, 00:58:24].
- **Compute allocation.** Frontier models got smaller because "pre-training is not where you want to put most of your flops or your cost"; labs make it up in RL and mid-training [01:03:14].
- **Continual learning needs a distillation phase.** He likens the context window to working memory and sleep to distilling the day into weights (maybe per-user LoRA); LLMs have no equivalent [00:22:07].
- **Self-play is unclaimed for LLMs.** He proposes one LLM generating progressively harder problems for another as the LLM analogue of AlphaGo self-play [01:40:40].
- **March of nines.** Each additional nine of reliability is "a constant amount of work"; production code shares self-driving's high cost of failure, which lengthens his timelines [01:43:11].

## Verified quotes
- "Reinforcement learning is terrible. It just so happens that everything that we had before it is much worse because previously we were just imitating people, so it has all these issues." — [00:40:47]
- "It almost assumes that every single little piece of the solution that you made that arrived at the right answer was the correct thing to do, which is not true." — [00:40:47]
- "The way I like to put it is you're sucking supervision through a straw." — [00:40:47]
- "If you're reinforcement learning with respect to them, you will find adversarial examples for your LLM judges, almost guaranteed." — [00:45:29]
- "You look at the LLM judge, and it turns out that "dhdhdhdh" is an adversarial example for the model, and it assigns 100% probability to it." — [00:45:29] *(inner quotes normalised)*
- "There's an infinity of adversarial examples." — [00:48:22]
- "That's because all of the samples you get from models are silently collapsed." — [00:50:17]
- "It just turns out that pre-training is not where you want to put most of your flops or your cost." — [01:03:14]
- "There's no equivalent of self-playing LLMs, but I would expect that to also exist." — [01:40:40]
- "Every single nine is a constant amount of work." — [01:43:11]

## Why it matters for RL practitioners
Treat it as a precise statement of the two problems every RLVR team is working on: credit assignment under sparse outcome reward, and reward models or judges that break under optimisation pressure. The "dhdhdhdh" anecdote is the shortest argument for capping the number of RL steps against any learned judge, monitoring samples (not just reward curves), and preferring programmatic verifiers where they exist. The collapse point is a warning for self-distillation and synthetic-reflection pipelines. Caveat: this is a critique with no data, and it describes vanilla outcome-reward policy gradient; process rewards, value functions and dense verifiers are the field's answers, so read it next to the Sholto Douglas & Trenton Bricken and Eric Jang episodes, which argue the method works and where its information budget goes.

## Themes
2 (policy gradient credit assignment) · 3 (RLVR limits) · 6 (LLM judges as rewards) · 7 (reward hacking, collapse) · 4a (multi-turn credit assignment) · 1 (why RL now, and its limits)
