# Notes — "Speculations on Test-Time Scaling (o1)"
**Authors:** Sasha Rush (Cornell Tech) · **Venue/Year:** self-published talk, November 2024 · **URL:** https://www.youtube.com/watch?v=6PEJ96k1kiw · **Type:** talk

## Summary
A survey talk recorded two months after o1 and two months before DeepSeek-R1, organized as a detective story: given OpenAI's few public sentences (large-scale RL, chain of thought as the test-time compute, data-efficient training) and conversations with about 25 researchers, which known method could produce o1? Rush formalizes chain of thought as a latent variable and lists four suspects: guess-and-check (rejection-sampling EM, STaR, ReST-EM), process rewards (learned step-level verifiers, trained from rollouts), search in the AlphaZero mold (expert iteration with beam search or MCTS), and learning to correct (self-correction pairs, Stream of Search linearizing a search tree into one stream). His own guess was process rewards. Read today, the talk is valuable because it lays out the hypothesis space clearly and because the answer turned out to be the simplest suspect: R1 reported that PRMs and MCTS did not pay off and plain outcome-reward RL did.

## Key points
- Setup: problem x, answer y, latent chain-of-thought steps z; the goal is maximum likelihood of verified answers, marginalizing over chains, which is intractable. [12:55]-[19:04]
- Assumptions he takes from OpenAI's text: a single model producing one long chain, no search at test time, behaviors learned via RL rather than copied from expert traces. [07:56]-[08:40]
- Baselines: majority vote over sampled chains helps but does not produce o1-level gains; a learned verifier can be gamed when the generator produces strange solutions (performance rises, plateaus, then falls with more samples). [14:26]-[16:44]
- Suspect 1, guess-and-check: sample, keep verified chains, train on them (rejection-sampling EM). "Simple but it works", should be a required baseline; the weakness is that sampling alone may never find solutions to hard problems. [21:20]-[25:31]
- Suspect 2, process rewards: step-level verifiers trained from human labels or from rollouts (Math-Shepherd); a generative verifier can merge generator and verifier into one stream, which would explain chains that say "is that a good explanation?". Rush's own best guess. [25:31]-[29:42]
- Suspect 3, search/AlphaZero: expert iteration distilling beam search or MCTS into the model; fits RL history and AlphaProof, but is complex and costly, and open-research MCTS for language had few successes. [29:42]-[38:09]
- Suspect 4, learning to correct: train on failed chains followed by corrections, staying on-policy to avoid collapse and distribution shift; Stream of Search linearizes a search tree with backtracking into a single sequence. Many experts he spoke to favored something like this. [38:09]-[43:51]
- He sets RL implementation details aside (batching, on/off-policy, KL), while noting experts call them among the most important things. [19:25]-[20:34]
- Implications: replication is the priority for open source; inference speed becomes a capability; verifiers turn prompting into formal specification; evaluations should target what we want systems to do. [43:51]-[47:15]

## Verified quotes
- "for this talk I talked to about 25 different people about what they think is going on" — [05:36]
- "when I talk to experts they say these are some of the most important things to actually learn and make these systems work" — [20:12]
- "I narrowed this down to four different suspects guess and check process rewards search or Alpha zero and learning to correct" — [20:57]
- "this method is simple but it works and it works pretty well" — [23:34]
- "if I had to guess I would say I personally think this is probably closest to what we might expect 01 to be" — [29:20] *(on process rewards; "01" = o1)*
- "it seems like simpler methods work a bit better for these problems" — [38:09]
- "we're going to try to convert from a tree to a stream" — [42:19]
- "these systems are bottlenecked by their inference time systems capabilities" — [45:22]

## Why it matters for RL practitioners
Watch it as the map of the design space that existed before R1, and as a calibration exercise: the most careful public speculation leaned toward process rewards, and the field converged on outcome rewards with GRPO-style RL. The four suspects are still the four families you will meet in papers (rejection-sampling fine-tuning, PRMs, search-distillation, self-correction), so the talk works as a taxonomy for reading 2025-2026 work. Rush's own repository for the talk keeps the bibliography. The caveat is the date: nothing here reflects what DeepSeek, Kimi or Qwen later published, so pair it with a current lecture such as Stanford CS336's RLVR lecture.

## Themes
2 · 3 · 6
