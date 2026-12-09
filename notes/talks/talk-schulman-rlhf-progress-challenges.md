# Notes — "Reinforcement Learning from Human Feedback: Progress and Challenges"
**Authors:** John Schulman (OpenAI at the time) · **Venue/Year:** UC Berkeley EECS colloquium, April 2023 · **URL:** https://www.youtube.com/watch?v=hhiLw5Q_UFg · **Type:** talk

## Summary
The PPO author's argument for why RL, and not supervised fine-tuning, is the right tool for truthfulness. Behavior cloning cannot teach a model to say "I don't know" correctly, because the right target depends on what the network already knows, which the person writing the target cannot see: clone on correct answers and you teach guessing, clone on a labeler's "I don't know" and you teach the model to withhold what it knows. RL with a reward shaped like a proper scoring rule can learn the calibrated boundary. The evidence is an unpublished TriviaQA experiment (RL recovers the analytically optimal answer-or-abstain threshold; with a learned reward model it "basically worked" but worse than the oracle) and WebGPT, framed explicitly as an RL environment: a text DSL of search, click and quote actions, 20 to 100 steps per episode, scored by a reward model trained on human comparisons. He closes on the open problems: the Bradley-Terry reward model scores confidence that A beats B, not how much better A is, so it cannot price confident errors; labelers cannot check long answers; and RLHF optimizes approval, not truth.

## Key points
- Two kinds of hallucination: pattern-completion artifacts (the model does not know it may say "I don't know", will not challenge a premise, continues its own lie), which a little SFT data fixes, and genuine wrong guesses on fuzzy facts, which no training removes. [05:18]-[06:22]
- The core claim: with behavior cloning there is no way to avoid a hallucination problem, because the correct target depends on the network's knowledge, which the data collector cannot observe. The mirror failure is training "I don't know" from labelers who do not know, which teaches the model to withhold information it has. [12:03]-[13:49]
- Prediction stated in the talk: open models fine-tuned on ChatGPT outputs "make things up a lot more than the original", because the targets were calibrated to another model's knowledge. [14:51]
- Models know their uncertainty: next-token predictions are calibrated because log loss is a proper scoring rule. [16:55]-[18:09]
- The conceptual reward ranks confident-correct > hedged-correct > "I don't know" > hedged-wrong > confident-wrong; the optimal policy is a threshold on the top answer's probability. [19:54]-[23:05]
- TriviaQA experiment (unpublished): behavior cloning answers 100% of the time; RL on the reward learns the optimal thresholding; RL against a reward model trained to predict correctness also works but is worse than the oracle. [21:17]-[24:58]
- Long-form factuality is the hard case: every answer mixes right, wrong and misleading statements, and how bad an error is depends on context (a wrong argument in 100 lines of code may be better than a refusal). [25:18]-[28:36]
- WebGPT as an RL environment: the model emits text in a DSL (search, click, quote, back); quoting exists because of the ~4,000-token context; episodes run 20 to 100 steps; pipeline is behavior cloning, comparisons, reward model, then RL or best-of-N. [36:51]-[39:09]
- Best-of-64 on GPT-3 was preferred to human demonstrators 55% to 40%; Schulman distrusts the win over top Reddit answers because labelers may have rewarded the citation style. [40:55]-[42:01]
- An elaborate labeling UI (highlighting strong and weak support) still yielded one bit per comparison, and using the extra annotation "didn't help very much". [39:32]-[40:13]
- The ranking reward model outputs a log-odds that one answer is better, so it does not impose the right penalty for confident errors or account for hedging. [30:37]-[31:24], [46:10]-[46:55]
- Scalable oversight framed as P vs NP: a weak verifier can incentivize a strong agent. Proposed directions: decompose and fact-check per sentence, mechanism design, debate. Grounded rewards beyond approval: prediction of future events, formal deduction. [49:01]-[53:00]
- Visible inner monologue makes single actions gradeable, which allows shorter-horizon RL feedback; caveat that the monologue could be deceptive. [58:17]-[59:44]

## Verified quotes
- "say even if you clone on 100% correct answers, you're teaching the model to hallucinate because it doesn't have all of those facts." — [12:03]
- "the correct target has to actually depend on what knowledge is in the network and that's unknown to whoever's collecting the data" — [13:29]
- "I would claim that RL actually does the right thing." — [18:32]
- "we find that we indeed learn this optimal thresholding behavior." — [23:28]
- "it's not actually saying how much better one is than the other, it's just saying how confident it is that one is better than the other." — [31:04]
- "we just get a binary, we get one bit of information at the end." — [40:13]
- "it's often easier to verify that a solution is correct than to generate a correct solution." — [49:01]
- "one unsatisfying thing about RL from human feedback is it's purely optimizing on human approval." — [51:32]
- "if you have detailed inner monologues, that allows you to use shorter horizon feedback." — [58:37]

## Why it matters for RL practitioners
This is still the clearest statement of what RL buys you over SFT: the target can depend on the policy's own knowledge, because the policy generates it. The same idea sits behind abstention rewards in agent RL today (Corbitt's email agent scores a wrong answer below "I don't know"). Two cautions carry over. A Bradley-Terry reward model cannot express how bad an error is, so do not expect calibration from preference RL alone. And the WebGPT setup is the template for multi-step tool-use RL that people rediscovered in 2025; the 2023 version already shows the parts (action DSL, quoting for context limits, reward model at the end). The talk predates RLVR, so read it for the reasoning, not the recipe.

## Themes
1 · 2 · 4b · 6 · 7
