# Notes — "Ilya Sutskever — We're moving from the age of scaling to the age of research"
**Speaker/Guest:** Ilya Sutskever (Safe Superintelligence; OpenAI co-founder), with Dwarkesh Patel · **Venue:** Dwarkesh Podcast, 2025-11-25 · **Type:** podcast · **URL:** https://www.dwarkesh.com/p/ilya-sutskever-2

Transcript used: the full transcript published on the episode page (speaker turns carry `hh:mm:ss` timestamps).

## Summary
Sutskever's first long interview since founding SSI. For RL practitioners three threads matter. First, a diagnosis of the gap between eval scores and real-world usefulness: pretraining needed no data choices, but RL does, so labs build RL environments and "people take inspiration from the evals", which, combined with weak generalisation, produces models like a competitive programmer who practised 10,000 hours on contest problems. Second, an explanation of naive outcome-reward RL (o1 and R1 "ostensibly") and of value functions as the way to "short-circuit the wait until the very end"; he expects value functions to be used and dismisses the objection that intermediate value is hard to learn as "lack of faith in deep learning". Third, the claim that RL now consumes more compute than pretraining (per public reports), yields "a relatively small amount of learning per rollout", and that the real bottleneck is generalisation, which he will not discuss in detail. He also says self-play "did find a home" in debate, prover-verifier games and adversarial LLM judges.

## Key points
- **Jaggedness explained by environment choice.** "All the companies have teams that just produce new RL environments and just add it to the training mix", and environment design is inadvertently inspired by public evals [00:01:38].
- **RL may narrow models.** A "whimsical" explanation for bug-flip-flopping coding agents is that RL makes models "too single-minded and narrowly focused" [00:01:38].
- **The two-students analogy.** Training on every contest problem plus augmentation makes a great contest programmer that does not generalise; models "are much more like the first student, but even more" [00:06:08, 00:06:57].
- **Naive RL described.** The score of a finished solution trains every action in the trajectory, so a long task gives "no learning at all until you come up with the proposed solution" [00:13:39].
- **Value functions.** Like losing a piece in chess, a value estimate lets the agent learn that a direction was bad "a thousand timesteps previously"; he expects them to be used "in the future, if not already" [00:13:39, 00:16:12].
- **Emotions as a robust, simple value function.** A patient who lost emotional processing could still solve puzzles but could not make decisions; he reads human emotions as an evolved value function that is simple and therefore robust [00:10:40, 00:17:15].
- **RL compute.** Labs reportedly "spend more compute on RL than on pre-training at this point" because rollouts are long and learning per rollout is small [00:22:38].
- **Value functions are efficiency, generalisation is the problem.** "Anything you can do with a value function, you can do without, just more slowly" [00:24:35].
- **Human learning is not just priors.** Because people learn math and coding (domains too new for evolution) reliably and fast, he infers people "might have just better machine learning, period", and links a teenager learning to drive to an internal value function [00:28:32, 00:30:24].
- **Continual learning reframes AGI.** Pretraining made models uniformly better ("Pre-training gives AGI"), RL is "maybe undoing the conceptual imprint of pre-training", and a superintelligence would be a fast learner deployed into jobs, not a finished mind [00:46:47].
- **Self-play.** Valuable because it trades data for compute, but classic self-play is narrow (negotiation, strategy); its modern form is debate, prover-verifier and LLM judges incentivised to find mistakes [01:30:49].
- **Diversity comes from RL.** Pretrained models are alike because they share data; "RL and post-training is where some differentiation starts to emerge" [01:30:06].

## Verified quotes
- "From what I hear, all the companies have teams that just produce new RL environments and just add it to the training mix." — [00:01:38]
- "One thing you could do, and I think this is something that is done inadvertently, is that people take inspiration from the evals." — [00:01:38]
- "I like this idea that the real reward hacking is the human researchers who are too focused on the evals." — Dwarkesh Patel, [00:05:00]
- "And then the score is used to provide a training signal for every single action in your trajectory." — [00:13:39]
- "The value function lets you short-circuit the wait until the very end." — [00:13:39]
- "This sounds like such lack of faith in deep learning." — [00:16:12]
- "Then you get a relatively small amount of learning per rollout, so you really can spend a lot of compute." — [00:22:38]
- "But I think anything you can do with a value function, you can do without, just more slowly." — [00:24:35]
- "The thing which I think is the most fundamental is that these models somehow just generalize dramatically worse than people." — [00:24:35]
- "Actually, I think that self-play did find a home, but just in a different form." — [01:30:49]

## Why it matters for RL practitioners
The environment-mix diagnosis is the actionable part: if your RL environments are reverse-engineered from the benchmarks you report, expect benchmark gains that do not transfer, and build held-out evaluations that no environment was modelled on. His value-function remarks give a clean statement of what critic-free GRPO-style training gives up, and his "efficiency, not capability" framing is a useful prior when deciding whether to invest in critics or process rewards. Caveats: much is opinion, the RL-compute claim is explicitly second-hand ("based on what people say on Twitter"), and he declines to describe the generalisation idea SSI is pursuing.

## Themes
1 (why RL now, limits) · 2 (value functions vs outcome reward) · 5 (environment mix, evals as environments) · 7 (overfitting to evals) · 9 (RL compute share)
