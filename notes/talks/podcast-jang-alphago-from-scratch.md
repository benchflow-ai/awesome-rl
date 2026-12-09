# Notes — "Eric Jang – Building AlphaGo from scratch"
**Speaker/Guest:** Eric Jang (ex-Google Brain robotics, ex-1X), with Dwarkesh Patel · **Venue:** Dwarkesh Podcast, 2026-05-15 · **Type:** podcast (chalkboard lecture) · **URL:** https://www.dwarkesh.com/p/eric-jang (video: https://www.youtube.com/watch?v=X_ZVSPcZhtw)

Transcript used: the full transcript published on the episode page. It has section timestamps but no per-turn timestamps, so quotes cite their section.

## Summary
A 2.5-hour blackboard session in which Jang rebuilds AlphaGo with a few thousand dollars of compute and LLM coding help, then uses it to explain what LLM RL is missing. The central contrast: MCTS does not do credit assignment on wins; it gives "a strictly better action" label for every move played, so policy training is low-variance supervised learning on improved labels, while LLM policy gradient upweights whole trajectories that passed a check. He works through why naive "reinforce the winner" self-play wastes almost all its supervision (one informative move among 99 games x 300 moves), how advantages and baselines try to mask that out, why PUCT-style tree search does not transfer to language (you never sample the same child twice; value estimates are not grounded), and how off-policy relabeling behaves (DAgger-style funnels help; states the policy never visits waste capacity). Dwarkesh then lays out his "bits per sample" argument: at low pass rates RL learns roughly the entropy of a binary outcome per sample versus -log(p) for supervised learning, so RL spends most of training where it learns least; Jang adds that soft targets (distillation) carry more bits per sample than one-hot labels, which AlphaGo exploits by imitating the MCTS visit distribution. The last segment covers automated research with Claude Opus as a coding agent: good at hyperparameter and code-level search, weak at choosing the next experiment.

## Key points
- **MCTS as a policy-improvement operator.** Search sharpens the policy's distribution at each move; the network is trained to predict the search result, amortising search into the forward pass and shifting the test-time-scaling curve up [01:00:33].
- **Relabeling, not credit assignment.** "On every single action, I'm going to give you a strictly better action"; he links this to DAgger in robotics [01:00:33].
- **Search is only as good as its value grounding.** MCTS can be worse than the raw policy when value estimates at leaves are wrong (e.g. bots that always resign never learn endgame values); fixes include forcing ~10% of games to play out, initialising values from expert or random small-board games, and 9x9-to-19x19 transfer [01:00:33].
- **Naive self-play RL is mostly noise.** In his 51-49 example, imitating winners gives one informative label and tens of thousands of neutral ones; "the optimal case is to discard all of these moves", which is what advantage estimation (he recommends GAE) approximates [01:25:38].
- **LLM RL treats the whole sequence as one action (T=1).** Per-token process rewards introduce interaction terms and more variance; this is why LLMs do "one-step RL" [01:25:38].
- **Neural fictitious self-play** (AlphaStar, Dota) replaces the MCTS teacher with best-response policies trained by model-free RL against fixed opponents, then distils them [01:25:38].
- **Why MCTS has not worked for LLMs.** Go has concrete value estimation and bounded breadth; in language "you're most likely never going to sample the same child more than once", and PUCT "might be too greedy with local tokens". He expects forward search to return in another form [01:45:47].
- **Scaling laws need a working system first.** His early scaling-law fits were on buggy MCTS labels; the AlphaGo rebuild cost about $10K of donated compute, using best-response training against KataGo as a warm start [01:45:47].
- **Off-policy.** Useful as a funnel around good trajectories; harmful when training on states the policy never reaches; "Much of RL has converged to a much more on-policy setup" with off-policy data used at most to reduce variance [02:01:09].
- **Bits per sample.** RL at low pass rate learns about the binary entropy of the outcome per sample; if the policy cannot sample the answer, there is no signal; soft targets carry more information, which is why distillation is efficient per sample [02:12:02].
- **Why AlphaGo is elegant.** "You never have to initialize at a zero percent success rate and solve the exploration problem" [02:12:02].
- **Automated research.** Opus 4.6/4.7 does open-ended hyperparameter and code search and runs experiments well, but is weak at lateral thinking about which experiment to run next; he proposes Go as a hard-to-cheat outer loop for research-agent RL environments [02:22:16].

## Verified quotes
- "What MCTS is doing is saying: you played this game where you eventually lost, but on every single action, I'm going to give you a strictly better action that you should have taken instead." — [01:00:33 section]
- "This is a very nice idea because you have one supervision target for every single action. The variance of your learning signal is very low compared to the alternative naive RL thing." — [01:00:33 section]
- "Ultimately, MCTS will fall apart if you don't have a grounding function for the value." — [01:00:33 section]
- "Actually, the optimal case is to discard all of these moves, and only get a gradient on that single move that you got better on." — [01:25:38 section]
- "In current LLM RL, they treat this entire sequence as a single action, at, and big T is just one." — [01:25:38 section]
- "In an LLM, you're most likely never going to sample the same child more than once." — [01:45:47 section]
- "Much of RL has converged to a much more on-policy setup where they don't really try to directly train on off-policy data." — [02:01:09 section]
- "If your policy has no chance of sampling "blue," then you will never get a signal." — [02:12:02 section] *(inner quotes normalised)*
- "There's way more information in bits per sample in a soft label. That's why distillation is so effective per sample." — [02:12:02 section]
- "The major reason is that you never have to initialize at a zero percent success rate and solve the exploration problem of how to get to a non-zero success rate." — [02:12:02 section]

## Why it matters for RL practitioners
It is the best single explanation of where LLM policy gradient loses information, told through a system (AlphaGo) where the alternative works and is reproducible on a small budget (the AutoGo repo). Take three things from it: advantage estimation is an attempt to zero out the neutral labels that dominate trajectory-level reward; pass rate decides how much RL can learn per sample, so curriculum and initialisation (SFT, distillation, warm starts) matter as much as the RL algorithm; and on-policy distillation and soft targets are attractive because they raise bits per sample. Caveat: Jang says he does not know LLM RL well enough to comment in depth, and the "bits per sample" analysis is Dwarkesh's back-of-envelope argument, not a measurement.

## Themes
2 (policy gradient variance, advantages, on/off-policy) · 4a (credit assignment) · 3 (RLVR limits, pass rate) · 5 (Go as an environment, self-play) · 9 (compute and scaling laws for RL)
