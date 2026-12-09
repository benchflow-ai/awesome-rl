# Notes — "Large Language Model Reasoning" (Stanford CS25 V5)
**Authors:** Denny Zhou (Google DeepMind) · **Venue/Year:** Stanford CS25 Transformers United V5, 2025 (uploaded May 2025) · **URL:** https://www.youtube.com/watch?v=ebnX5Ur1hBk · **Type:** talk

## Summary
The founder of Google Brain's reasoning team (chain-of-thought prompting, self-consistency) gives a one-hour argument that runs from decoding to RL. Reasoning is defined narrowly as intermediate tokens between input and output. He shows that pre-trained models already contain chain-of-thought paths further down the decoding tree (chain-of-thought decoding), that prompting reshapes the output distribution to surface them, that SFT on human solutions does not generalize, and that the fix is to train on the model's own verified solutions, which iterated is RL fine-tuning. His two claims for practitioners: the verifier matters more than the algorithm, and the model's own samples are better training data than human-written ones because you should "directly optimize what we want". He then covers self-consistency as marginalization over reasoning paths, retrieval plus reasoning, and closes with the open problem of non-verifiable tasks.

## Key points
- Theory cited: problems solvable by Boolean circuits of size T can be solved by constant-size transformers generating O(T) intermediate tokens. [05:11]-[05:54]
- Chain-of-thought decoding: greedy decoding on a base model answers "5 apples"; branching on the 2nd to 5th first-token candidates yields correct step-by-step answers, and the correct answer token gets much higher confidence (about 98% on the example). [07:03]-[11:29]
- SFT on human step-by-step solutions (2017 DeepMind, GSM8K in 2021) does not generalize well; scaling it does not fix a wrong paradigm. [16:13]-[19:38]
- Self-improvement: generate solutions with the model, keep those with the correct final answer (rejection sampling, STaR), fine-tune, repeat; iterated, this is RL fine-tuning. He credits a January 2024 ByteDance paper (ReFT) as the earliest academic publication he noticed on it. [20:50]-[24:20]
- "A reliable verifier is the most crucial in RL fine-tuning", not the algorithm; he asks to be told if anyone finds a PPO variant significantly better than another. Quotes Sutton's 2001 "Verification, the key to AI". [24:42]-[25:57]
- Why model-generated data beats human data: performance, not cost; it follows the first principle of directly optimizing the metric you care about (policy gradient on the reward). [25:57]-[29:29]
- He declines the "incentivize the model to think" vocabulary: define the metric, compute the gradient, backpropagate. [29:07]
- What to scale in RL fine-tuning is the length of the chain of thought; he says realizing this was even less obvious than realizing RL beats SFT. [29:49]-[31:20]
- Gemini 2.0 thinking-mode example (make 2025 from 1 to 10) as evidence that RL-trained reasoning looks like human heuristics, not exhaustive search; "learning is scalable, we just need learning". [32:29]-[37:06]
- Limits: RL fine-tuning generalizes well for automatically verifiable tasks; non-verifiable tasks (creative writing, real software design) remain open; competitive programming is not daily programming. [37:06]-[38:58]
- Self-consistency: greedy decoding maximizes the probability of the reasoning path, not the answer; sampling and majority vote marginalizes over paths. PaLM + CoT 58% on GSM8K, 75% with self-consistency; consistency above 80% implies accuracy near 100%. [40:02]-[47:45]
- Summary ranking: reasoning beats no reasoning, RL fine-tuning beats SFT, aggregation beats one answer, retrieval plus reasoning beats reasoning alone. [56:13]-[56:54]

## Verified quotes
- "So pre-trained LLMs are ready to reason, and all we need is a decoding." — [07:03]
- "For this example, actually for the token 8, the model's confidence is nearly 98%." — [10:47]
- "don't scale blindly. Once the paradigm is wrong, no matter how you scale, it doesn't work." — [19:16]
- "a reliable verifier is the most crucial in RL fine-tuning" — [25:04]
- "It's not about saving cost. It's about performance." — [25:57]
- "I don't use those words. I just use a standard machine learning words. Define your metric," — [29:07]
- "for this RL fine-tuning approach we scale the output length or scale the length of CoT." — [29:49]
- "after applying self-consistency, the accuracy jumped to 75%." — [45:07]
- "reasoning is always better than no reasoning, and RL fine-tuning is better than SFT. Aggregating multiple answers is better than one answer." — [56:34]

## Why it matters for RL practitioners
The talk gives the shortest defensible path from "LLMs can't reason" to "run RL on verified answers": the paths exist in the base model, RL makes them the mode, and the verifier decides what you get. Take two operational points from it. Spend effort on the verifier and answer parser before the algorithm (his answer to a question about program outputs is "write a very careful parser"). And remember that greedy decoding and majority voting optimize different things; self-consistency is a cheap test-time baseline every RL result should report against. The talk is Google-centric in its examples and light on training details; it will not teach you how to run RL, only why it works.

## Themes
3 · 6 · 2
