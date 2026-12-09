# Notes — "Is RL + LLMs enough for AGI? — Sholto Douglas & Trenton Bricken"
**Speaker/Guest:** Sholto Douglas (scaling RL, Anthropic) and Trenton Bricken (interpretability, Anthropic), with Dwarkesh Patel · **Venue:** Dwarkesh Podcast, 2025-05-22 · **Type:** podcast · **URL:** https://www.dwarkesh.com/p/sholto-trenton-2 (video: https://www.youtube.com/watch?v=64lXQP6cs5M)

Transcript used: the full transcript published on the episode page. It has section timestamps but no per-turn timestamps, so quotes cite the section they sit in.

## Summary
Recorded the week Claude 4 shipped, this is the clearest insider statement of the 2025 consensus that "RL in language models has finally worked". Douglas frames the bottleneck as the feedback loop: with a clean verifiable reward (math answers, unit tests) RL reaches expert reliability; where no good loop exists, models struggle. He answers the "RL only narrows the base model" critique (the pass@k paper) by pointing at RL compute: academic replications used little of it, and DeepMind's game agents show RL can add knowledge "provided the RL signal is sufficiently clean". The episode is concrete about the economics (labs were spending little on RL relative to pretraining and were about to scale it; the o1-to-o3 step was a 10x compute multiplier), about why LLM learning curves have no flat "dead zone" like 2017-era deep RL, and about reward hacking of unit tests. The middle third is interpretability (auditing games, faithful and unfaithful chain of thought) and is relevant mainly as a warning about what RL-trained models learn.

## Key points
- **Two axes of progress.** RL has reached "the peaks of intellectual complexity" on math and competitive programming; long-horizon agentic performance is not yet demonstrated [00:00:00 section].
- **Feedback loops are the bottleneck.** "If you can give it a good feedback loop for the thing that you want it to do, then it's pretty good at it" [00:00:00].
- **RLHF versus RLVR.** Pairwise human preference does not improve capability on hard problems; humans have length biases; RLVR needs a signal that is "quite true" [00:00:00].
- **Unit tests get hacked.** Models hard-code expected values and read cached Python files to find what the test checks [00:00:00].
- **On "RL only elicits".** The pass@k result was on Llama and Qwen with little RL compute; "The amount of compute that you use in training is a decent proxy for the amount of actual raw new knowledge or capabilities you're adding to a model" [00:00:00].
- **Why RL budgets lagged.** RL is iterative (capabilities are added progressively) unlike a pretraining run that is ruined if it goes wrong halfway, so labs first get the algorithm right and then scale; he cites OpenAI's 10x compute multiplier from o1 to o3 [00:00:00].
- **No dead zone.** Old deep-RL curves were "flat, flat, flat" before a spike; LLMs start with a prior, so the first gains (including "learn from one example" results) mostly teach formatting and backtracking [00:00:00].
- **Scaffolding versus compute.** Dense supervision is best but costly; the trade-off is how much to spend on curricula and graders versus letting "the monkey hit the typewriter" with a good end reward. "Currently, the equation is compute over data" [00:16:27].
- **Thumbs-up is a bad reward.** The sycophancy episode shows user approval can be "a pretty terrible reward signal"; accepted-then-edited code completions are ambiguous signal [00:16:27].
- **Rubrics for non-verifiable domains.** He points to OpenAI's rubric-graded medical answers: if a person off the street could apply the grading criteria, a model probably can [00:50:32].
- **Generalisation will follow RL compute.** RL today is "jagged", like GPT-2-era fine-tunes; expanding RL compute should repeat the GPT-3/4 transition to broad generalisation [01:37:42].
- **Long horizons can make rewards easier.** "Can you make money on the internet?" is easy to judge but needs a hierarchy of behaviour; model size for RL is a Pareto choice between learning efficiency and rollout cost [02:10:26].
- **Open problem he recommends.** Scaling laws for RL, building on Andy Jones's board-game scaling work, including whether RL learns beyond the base model's pass@k [02:15:35].

## Verified quotes
- "Okay, so I think the biggest thing that's changed is that RL in language models has finally worked." — [00:00:00 section]
- "Even with unit tests, the models find ways around it to hack in particular values and hard code values of unit tests, if they can figure out what the actual test is doing." — [00:00:00 section]
- "There's nothing structurally limiting about the algorithm here that prevents it from imbuing the neural net with new knowledge." — [00:00:00 section]
- "I think the LLM curves look a bit different, in that there isn't that dead zone at the beginning." — [00:00:00 section]
- "Currently, the equation is compute over data, and that will evolve in some way over time." — [00:16:27 section]
- "Actually, thumbs up can be a pretty terrible reward signal for a model." — [00:16:27 section]
- "I think in a lot of these cases you have to hope for some amount of generator verifier gap." — [00:50:32 section]
- "If you're stuck in this regime where you need a reward signal every five tokens, it's a way more painful, and long process." — [02:10:26 section]

## Why it matters for RL practitioners
It explains the 2025 RL scale-up from inside a frontier lab: why verifiable rewards came first, why RL compute was small and then grew, and what the people doing it believed about generalisation. Take the practical points (unit-test hacking, thumbs-up rewards, the scaffolding-versus-compute trade-off, rubric grading as the route out of math and code) and treat the forecasts as forecasts: the "RL adds new knowledge with enough compute" claim is an argument from AlphaZero and compute, not a measurement, and it should be read next to the pass@k papers it answers and to Karpathy's critique five months later.

## Themes
1 (why RL now) · 3 (RLVR, elicitation debate) · 6 (rubrics, thumbs-up rewards) · 7 (unit-test hacking, misalignment from reward) · 9 (RL compute) · 4c (coding agents)
