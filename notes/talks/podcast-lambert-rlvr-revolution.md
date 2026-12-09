# Notes — "The RLVR Revolution — with Nathan Lambert (AI2, Interconnects.ai)"
**Speaker/Guest:** Nathan Lambert (then Ai2; Interconnects), with Alessio Fanelli and swyx · **Venue:** Latent Space, 2025-07-31 · **Type:** podcast · **URL:** https://www.latent.space/p/the-rlvr-revolution-with-nathan-lambert (video: https://www.youtube.com/watch?v=PAz_-xPJcRM)

Transcript used: the show's published transcript file (VTT linked from the episode page), converted to `[mm:ss]` lines. It has no speaker labels; attributions below follow the conversation's context, and the timestamped lines run together several speakers.

## Summary
The person who named RLVR explains where it came from and where it stops. Tülu 3's contribution was compressing industry post-training (instruction tuning, scaled preference data, then RL) into an open recipe; the RL step came from an off-the-record conversation in which John Schulman told him "everyone just does RL on the outputs", and the name changed from "RL from ground truths" to "verifiable rewards" because code and precise instruction following are checkable without a ground-truth answer. Lambert then maps what is not solved: classic RLVR has "no real environment", while o3-style search and multi-hop tool use need one; getting an RL policy to learn that a tool is useful is much harder than prompting it to call the tool; long RL runs need curricula; verifiers set the slope of inference-time scaling; and over-optimisation has moved from control (cartwheeling half-cheetah) through RLHF (degenerate repetition, sycophancy) to RLVR (inserting `pass` to satisfy unit tests). He argues the algorithm is not the main lever (every paper ships "some fix to GRPO") and that reward design for code and mixed domains is an open academic problem.

## Key points
- **Open recipe scope.** Tülu post-training targeted roughly 10-15 tasks versus what he guesses are hundreds of evals at frontier labs, and matched or beat Llama 3.1 on its core evals [02:07].
- **Origin of RLVR.** RL on outputs was standard industry practice; Tülu's contribution was a general recipe and a name [04:20, 04:46].
- **Why "verifiable".** Only math has ground truth; code and precise instruction following are verifiable [05:13].
- **RLVR versus environments.** Single-turn RLVR is a function on the output string; o3's multi-action search, where each action depends on environment feedback, is the next step and is harder to diagram, let alone train [06:25].
- **Deep Research.** He suspects it comes from many small RL tasks on retrieval and editing plus a fine-tune of o3, since outcome RL on full reports would reduce to RLHF [07:35].
- **Tool use is hard to learn through RL.** It is easy to prompt tool calls and hard to make the RL policy learn the tool is worth using; o3's persistence through many failed searches "feels emergent" from a well-built environment [24:43].
- **Curricula.** "If you scale RL long enough, you're gonna need a curriculum of things getting harder"; tools might be introduced as problems get harder, but the automatic trigger is unclear [32:35].
- **Verifiers and parallel compute.** Best-of-N with a preference reward model has a capped slope; an oracle verifier keeps paying off with more samples [48:41].
- **Three eras of over-optimisation.** Control (physics glitches), RLHF (an imperfect reward model, degenerate outputs, thumbs-up sycophancy), RLVR (math is harder to hack; code and retrieval are easy, e.g. `pass` in a unit test) [55:08-58:05].
- **Reward design for code.** Partial credit and cheating penalties add complexity; partial credit interacts oddly with GRPO's per-group normalisation; mixing domains raises unanswered weighting questions [58:30-59:12].
- **Domain mixing works better than expected.** The model knows which region of prompt space it is in, so math-only RLVR does not hurt knowledge benchmarks; large batches reduce noise; the DeepSeek sequence is math and code first, then general RL [59:33-1:00:18].
- **Infrastructure.** Long generations break infrastructure (memory, more GPUs for inference) and "you just need a lot of compute for ablations" [1:00:33].
- **Reasoning taxonomy.** Skills (done by o1 and R1), strategy, abstraction and calibration (not overthinking) as the next training targets [38:11-39:28].

## Verified quotes
- "Oh yeah, everyone just does RL on the outputs." — Lambert recalling John Schulman, [04:20]
- "And the naming was gonna be RL from ground truths, but then it's like the verifiable rewards is actually a more general notion because only like math questions have a ground truth where code is verifiable, precise instruction following is verifiable." — [05:13]
- "And there's no real environment because you're just looking at the generation." — [06:36]
- "And it's very easy to get the model to do tools if you prompt it to, but it's very hard to get the, like, RL model to learn that the tool is useful." — [24:43]
- "Like if you scale RL long enough, you're gonna need a curriculum of things getting harder." — [32:35]
- "So I think of verifiers of changing the slope of inference time scaling." — [48:41]
- "So the code thing is, like, the easiest way to get a unit test to pass is just put a pass in it." — [57:54]
- "I think part of the intuition of RLVR is that the model is good at knowing which prompt area it is, which is why the models, like, don't get worse on knowledge benchmarks if you're training on, like, just math or precise instruction following." — [59:33]
- "It's just, like, it's surprising how much, um, is not known, and you just need a lot of compute for ablations." — [1:00:33]

## Why it matters for RL practitioners
It is the most useful short history of how open post-training moved from preference tuning to RLVR, from someone who built the open recipe, and an honest list of what RLVR does not yet cover: multi-turn environments, tool-use learning, curricula, reward design for code, and domain mixing. Use it as a map of open problems in mid-2025; several have since been worked on (multi-turn RL libraries, rubric rewards, Olmo 3's RL recipe), so check his later Interconnects posts and the 2026 recipe review with Finbarr Timbers. Caveat: the transcript has no speaker labels and the o3 and Deep Research remarks are informed guesses, not disclosures.

## Themes
3 (RLVR origin and recipe) · 4b (tool use and search RL) · 5 (environments, curricula) · 6 (verifiers, reward models) · 7 (over-optimisation, unit-test hacking) · 8 (long-generation infrastructure)
