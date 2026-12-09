# Notes — "Stanford AI Club: Jason Wei on 3 Key Ideas in AI in 2025"
**Authors:** Jason Wei (Meta Superintelligence Labs; previously OpenAI, where he co-created o1 and deep research) · **Venue/Year:** Stanford AI Club, October 2025 · **URL:** https://www.youtube.com/watch?v=b6Doq2fz81U · **Type:** talk

## Summary
A 30-minute talk built on three ideas: intelligence becomes a commodity once adaptive test-time compute works; Verifier's Law; and the jagged edge of intelligence. The middle idea is the one RL practitioners need. Verifier's Law says the ability to train AI on a task is roughly proportional to how easily the task can be verified, so any solvable, easily verifiable task will eventually be solved. Wei breaks verifiability into five properties (objective truth, speed, scalability to a million candidates, low noise, continuous reward), plots tasks on a generation-versus-verification plane, and notes that you can move a task on that plane by adding privileged information such as answer keys or test cases. AlphaEvolve is his example of a system built entirely on the asymmetry. The third idea argues against a fast takeoff: improvement rates differ per task, and he gives three heuristics (digital, easy for humans, data-abundant) with RL as the escape from the data requirement when a single objective metric exists.

## Key points
- Adaptive compute: until o1, compute per problem was fixed regardless of difficulty; varying it is what keeps driving down the cost of a given capability. [03:50]-[04:58]
- BrowseComp: answers easy to verify but slow to find; many questions took humans more than two hours or went unsolved; OpenAI's deep research solves around half. o3 could not find Busan marriages in 1983, Operator could by navigating the KOSIS database. [06:48]-[08:18]
- Asymmetry of verification runs both ways: Sudoku and "the code to run Twitter" are easier to verify than produce; a factual essay or a claimed best diet is easier to produce than verify. [10:16]-[12:35]
- Privileged information moves tasks toward easy verification: answer keys for competition math, test cases as in SWE-bench. [12:58]-[13:43]
- Verifier's Law and its five factors: objective truth, fast to verify, scalable to many candidates, low noise, continuous reward rather than pass/fail. Benchmarks are easy to verify by construction, which is why they fall quickly. [13:43]-[15:15]
- AlphaEvolve: sample candidates, grade them, feed the best back as inspiration; the hexagon-packing problem meets all five criteria. Its trick is picking problems where train equals test, which sidesteps generalization. [15:15]-[17:58]
- Implication: tasks trivial to verify get automated first; "coming up with ways to measure things that can then be optimized by AI" is a growth area. [17:58]-[18:44]
- Jagged edge: self-improvement is a spectrum and is task-specific, so no single takeoff moment. [20:18]-[22:35]
- Heuristics for which tasks improve fastest: digital (iteration speed), easy for humans, data-abundant; RL on a single objective metric (AlphaEvolve, AlphaZero) is the exception that generates its own data. He quotes Denny Zhou: any benchmark with a clear evaluation metric usable as reward can be rapidly solved. [23:25]-[25:46]
- Self-described made-up dates: competition math done in 2024, AI research around 2027, making a movie around 2029, hairdressing and rug-making not soon. [25:46]-[28:17]

## Verified quotes
- "it's the first time in the history of deep learning that adaptive compute uh actually like truly works." — [03:50]
- "03 was not able to do this uh but OpenAI operator can do this" — [06:48] *("03" = o3)*
- "there are certain tasks where you can do some work beforehand and increase um the asymmetry of verification." — [13:20]
- "the ability to train AI to solve a task is uh basically proportional to how easily verifiable the task is." — [13:43]
- "do you get continuous reward? So do you differentiate only between passing and non-passing or do you give like the entire spectrum of response quality?" — [14:29]
- "Any benchmark can be rapidly solved as long as the task provides a clear evaluation metric that can be used as a reward signal during fighting." — [25:24] *(Wei quoting Denny Zhou; caption "fighting" = "training")*
- "verifiers law, measurement is a driving factor of AI progress." — [28:40]

## Why it matters for RL practitioners
Use the five factors as a design review for any environment before training on it: is there an objective answer, can you check a million rollouts cheaply, is the signal low-noise, and does the reward distinguish degrees of quality? The "privileged information" point is the practical lever: much of environment engineering is doing work up front (hidden tests, answer keys, simulated state) so that verification is cheap at rollout time. The talk is a framing talk with no training data of its own, and it says nothing about reward hacking; a verifier that is easy to run is not the same as one that is hard to game, which the CS336 RLVR lecture and Corbitt's talk both show.

## Themes
1 · 5 · 6 · 9
