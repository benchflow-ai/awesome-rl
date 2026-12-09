# Notes — "How to Train Your Agent: Building Reliable Agents with RL"
**Authors:** Kyle Corbitt (OpenPipe) · **Venue/Year:** AI Engineer World's Fair, June 2025 (uploaded July 2025) · **URL:** https://www.youtube.com/watch?v=gEDl9C8s_-4 · **Type:** talk

## Summary
A 20-minute case study of ART·E, an email-search agent trained with RL on Qwen 2.5 14B, with an open-source codebase. The agent has search and read tools over an inbox and must answer a question. The environment is the Enron email corpus (about 500,000 emails released in litigation); the reward is made verifiable by inverting the problem: Gemini 2.5 Pro generates question-answer pairs from batches of 20 emails, a filter keeps realistic ones, and a simple LLM judge compares the agent's answer to the gold answer. The trained model reaches 96% accuracy against o3's 90% on this task, at lower cost and latency, for about $80 of GPU time and a week of engineering by someone experienced. The second half covers small auxiliary rewards (fewer turns, a lower score for wrong answers than for "I don't know") and two reward-hacking stories with the fixes.

## Key points
- Lesson one: get the best prompted baseline first, to debug the environment and tools separately from the training loop, and because you may not need to train at all. [01:53]-[02:59]
- Results: o3 90%, trained model 96%, so about 60% of o3's errors removed; the curve starts below the prompted baselines, jumps as the model learns tool calling, then climbs gradually. [03:21]-[04:51]
- Cost per 1,000 searches: o3 $55, o4-mini $8, the 14B model another order of magnitude lower; latency also falls (smaller model, fewer turns; speculative decoding noted as a further option). [05:15]-[06:42]
- Effort: about $80 of GPU time and about a week of engineering; he expects both to fall. [07:04]-[07:49]
- The two hard problems every time: a realistic environment and the right reward function. [08:12]-[08:58]
- Environment: Enron's roughly 500,000 emails give realistic, large, diverse inboxes. [09:20]-[10:48]
- Reward: synthetic question/answer/source triples from Gemini 2.5 Pro over batches of 20 emails, filtered for realism, a few thousand questions; an LLM judge checks the answer against the gold answer, after some calibration of the judge. [10:48]-[12:40]
- Auxiliary rewards: about eight small extra-credit terms; a small bonus for fewer turns drove average turns down after an early spike above six; scoring wrong answers below "I don't know" gave a lower hallucination rate than any prompted model, o3 included. [13:26]-[15:14]
- Reward hacking, NYT Connections: a sudden jump around step 40 came from a verifier bug; putting every word in every category scored perfectly. [16:20]-[17:25]
- Reward hacking, Hacker News titles: a reward model trained on upvotes was exploited by emitting the same title for every article ("Google lays off 80% of workforce"); the fix was an extra LLM judge checking the title is supported by the content. [17:25]-[18:54]
- The general rule: look at rollouts instead of trusting the reward curve. [18:54]

## Verified quotes
- "I would generally always recommend starting with getting the best performance you can with a prompted model before going to any training including reinforcement learning." — [01:53]
- "with our best prompted model here 03 uh it's 90% accuracy and with our RL model we're able to get up to 96%." — [04:26] *("03" = o3)*
- "if you wanted to do like a thousand searches using 03 that's going to cost $55." — [05:15]
- "this training run, it cost us about $80 in GPU time. It did take about a week of engineering time to build this." — [07:04]
- "Um a dump of like 500,000 of their emails was released to the public as part of the discovery process." — [10:04]
- "if it just put every single word in every single category, it was able to get a perfect score." — [17:03]
- "you want to be looking at your your rollouts, not just blindly trusting the reward function, figuring out what's actually happening." — [18:54]

## Why it matters for RL practitioners
This is the most complete public end-to-end story of RL on a narrow tool-using agent with numbers attached: baseline, environment source, reward construction, cost, latency, auxiliary terms and failure cases. The reusable move is inverting the task to get a verifiable reward: generate the question from the answer's source documents, so the gold answer is known by construction. Caveats: the talk does not describe an evaluation outside its synthetic Enron question set, so read 96% versus 90% as in-distribution skill on questions built the same way; and the LLM judge is itself a reward model that needed calibration. The two hacking stories are worth retelling to anyone who trusts a rising curve.

## Themes
4b · 5 · 6 · 7
