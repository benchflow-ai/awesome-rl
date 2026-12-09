# Notes — "Don't teach. Incentivize."
**Authors:** Hyung Won Chung (OpenAI) · **Venue/Year:** MIT EI seminar, 2024 (uploaded September 2024) · **URL:** https://www.youtube.com/watch?v=kYWUEV_e2ss · **Type:** talk

## Summary
A 35-minute talk on how to think about scaling by an OpenAI researcher, posted a week after o1's release. Chung argues that because compute cost falls exponentially, the researcher's job is to find the modeling assumption that bottlenecks further scaling and replace it with something less structured. He reframes next-token prediction as "massive implicit multitask learning": the explicit signal is the next token, but with trillions of task types the cheapest way to lower loss is to learn general skills, so general skills are the induced incentive. The RL-relevant move is the generalization: any dataset and objective has an explicit signal and induced incentives, so you should design rewards that induce the capability you want instead of teaching it directly. His worked example is a hallucination reward (+1 correct and unhedged, 0.5 correct but hedged, 0 for "I don't know", -2 hedged and wrong, -4 confidently wrong), adapted from Schulman, which over enough questions should induce the general skill of knowing what you do not know. He adds the condition that makes this work now: incentive structures only pay off above a threshold of base-model capability.

## Key points
- Scaling, in his definition, means identifying the inductive bias that bottlenecks further scaling and replacing it with a more scalable one; SVM to deep learning is his example. [09:53]-[10:38]
- "What is good in the long run almost necessarily looks bad in the short term": less-structured methods start worse and win with more compute. [05:42]-[07:37]
- Next-token prediction as implicit multitask learning: each token is a task, trillions of task types make memorization intractable, so general skills (language, reasoning) are the lowest-effort solution. [18:22]-[21:50]
- General statement: for a dataset and objective, there is an explicit learning signal and a set of induced incentives. AlphaGo Zero: explicit signal is winning, induced incentive is learning what good moves are. [22:14]-[23:20]
- Hallucination reward: +1 correct unhedged, 0.5 correct hedged, 0 "I don't know", -2 hedged wrong, -4 confidently wrong; the induced incentive over trillions of questions is a general notion of what it means to know something, which he calls the only fundamental way to solve hallucination. [23:42]-[25:17]
- "Teach the taste of fish and make him hungry": incentive-based learning takes more time for humans, but for machines the scarce resource is compute, and compute keeps getting cheaper. [25:17]-[26:50]
- The specialist-vs-generalist trade-off is a human artifact of a fixed time budget; machines do not share it, so he expects generalists to be better at special things. [26:50]-[28:20]
- Threshold condition: "no amount of bananas can incentivize monkeys to do mathematical reasoning"; GPT-4-class models have crossed the threshold for many tasks, which is why incentive structures make sense now. [28:43]-[29:29]
- Too-small models give up on general skills and accept high loss, so what emerges depends on scale. [29:29]
- Research practice: say an idea "doesn't work yet"; the most capable model is the field's changing axiom, and intuitions built on old models must be unlearned. [30:58]-[33:17]
- Work on abilities just past the current inflection point, not ones small models already do. [33:39]-[34:49]
- No experiments or new results; this is a framing talk, and he says so at the start. [01:30]

## Verified quotes
- "the only feasible way to get to general intelligence in my view is to weekly incentivize the model so that uh the models themselves figure out themselves" — [01:08] *(caption "weekly" = "weakly")*
- "what is good in the long run almost necessarily looks bad in the short short uh short term" — [07:14]
- "for a given data set and learning objective there is an explicit learning signal and a set of induced incentives" — [22:14]
- "that I think is the only fundamental way to solve hallucination" — [24:52]
- "trade-off exists at all if anything generalists are actually better at special things" — [28:20]
- "no amount of bananas can incentivize monkeys to do mathematical reasoning" — [28:43]
- "instead of saying this idea doesn't work we should say this idea doesn't work yet" — [30:58]

## Why it matters for RL practitioners
This is the conceptual case for outcome rewards over process supervision, stated months before DeepSeek-R1 showed it in public: specify what counts as success, not how to get there, and let the policy find the general skill. It also gives the right mental check for reward design: ask what the reward induces at scale, not only what it scores on one example. Two limits are worth keeping in mind. The talk has no data, and Denny Zhou's CS25 lecture pushes back on the "incentivize" vocabulary in favor of plain "define a metric and take its gradient", which is the same algorithm described with less mystique. And the capability threshold he names is the same one Aviral Kumar's lecture finds empirically: RL helps when the base model can already sample useful steps.

## Themes
1 · 3 · 6
