# Notes — "Modern Post-Training: A Deep Dive"
**Authors:** Will Brown (Prime Intellect) · **Venue/Year:** AI Engineer workshop, 2026 (uploaded July 2026) · **URL:** https://www.youtube.com/watch?v=V-EDrhIhHzQ · **Type:** talk

## Summary
A 47-minute workshop by the author of the verifiers library on how Prime Intellect now structures post-training, centered on the "V1" rewrite of verifiers and on prime-rl. The organizing claim is that environments are the unit of post-training: an environment specifies what you want the model to do, and the same object serves evals, SFT data generation, RL and on-policy distillation. Environments decompose into a task set (data and rules, agent-agnostic, with adapters for Hugging Face datasets, Harbor, NeMo Gym and others), a harness (anything from a system prompt and tools in a loop to Codex, Claude Code or a recursive language model) and a runtime (local, Docker or sandboxes). An interception server gives each harness a fake OpenAI- or Anthropic-compatible endpoint so real harnesses can be trained without modification. The second half covers why tokenization round-trips cause trainer-inference mismatch (and the standalone "renderers" library built to manage it), why prime-rl is asynchronous by design (about 16 steps off-policy on average), concrete scale numbers on GLM-5, and an algorithm abstraction that treats SFT, on-policy distillation, self-distillation and GRPO as choices of rollout source and advantage.

## Key points
- Post-training revolves around environments; evals are the entry point, and environments and evals are the same object. [05:46]-[07:15]
- Modern recipe noted: SFT then RL, with on-policy distillation widely used; for many skills, train separate RL experts on the same base and distill them into one checkpoint, which "generally ends up being more reliable". [07:38]-[08:22]
- Environment = task set + harness + runtime; things like tools, skills and system prompts can live on either side, which is why the split took months of iteration. [09:28]-[16:18]
- Task sets integrate with Hugging Face datasets, Harbor, NeMo Gym and other environment formats; harnesses can be Codex, Claude Code, OpenCode, mini-SWE-agent, LangChain or DSPy programs. [13:16]-[15:11]
- Rewards are functions over rollout records; metrics are logged separately; group-level rewards (pairwise judging, ranking, bonus for the shortest correct answer) are first-class because conciseness targets cannot be known per problem, so you shape with in-group variance. [17:25]-[20:24]
- User simulators and tools are exposed via MCP; the model sees the simulator as a user, not a tool. [20:24]-[21:54]
- Interception server: each rollout gets a fake base URL; requests are intercepted to collect log-probs and set temperature, then routed to the RL inference server; the harness does not know it is doing RL. [21:54]-[23:02]
- Trace graph and renderers: re-tokenizing text is many-to-one, which causes subtle numerical problems late in large runs and forces off-policy corrections or spurious branches; renderers turn chat templates into programmable artifacts for token-in, token-out bookkeeping. [24:07]-[28:15]
- prime-rl is async from the ground up: inference and trainer are separate services joined by an orchestrator; fully on-policy training means always waiting for the slowest rollout, and coding-agent rollouts range from 30 seconds to hours. [29:20]-[34:58]
- Scale numbers given: a GLM-5 step on 28 nodes in under 5 minutes for long-horizon coding at 131K context, a 1,000-step run in 3 days, about $50K at rental prices; stable to thousands of steps with work toward 10,000. [32:00]-[35:21]
- Algorithm abstraction: rollout source (policy vs teacher) times advantage (1 for SFT, teacher log-probs for on-policy distillation, reward minus baseline for RL); GRPO and OPD can be mixed per environment. [38:02]-[42:20]
- Hosted training: multi-tenant LoRA RL live, full fine-tuning announced. Team size given: under 10 researchers maintain prime-rl, under 40 at the company. [42:35]-[45:22]

## Verified quotes
- "environments are a language for specifying what you want your model to do." — [05:46]
- "like evals are the thing that opens the door to post-training. And so environments and evals are essentially the same thing." — [06:53]
- "train individual RL experts on top of the same base model and then do distillation from those teachers into the same uh, checkpoint. Uh, that just generally ends up being more reliable." — [07:59]
- "And the key pieces we broke things down into were a task set, a harness, and a runtime." — [12:54]
- "And the only way you can do it is take advantage of variance." — [19:16] *(on length penalties)*
- "And so the the harness doesn't know that it's doing RL." — [22:39]
- "And so this causes lots of very subtle numerical problems, especially late in large scale training runs." — [24:54] *(on re-tokenization)*
- "you can't be fully on policy unless you want to kind of accept always waiting on your slowest rollout." — [29:48]
- "Like I think 16 is where we typically are often operating is like an average." — [34:14] *(steps off-policy)*

Caption fixes used when reading: "Primed and Loaded" = Prime Intellect; "Primer RL" / "Primary L" = prime-rl; "Laura" = LoRA; "JLM" = GLM.

## Why it matters for RL practitioners
This is the most detailed public account of how an open agentic-RL stack is designed in 2026, from the people running it at frontier-model scale. Three ideas transfer regardless of framework: keep task data, harness and runtime separable so the same environment serves eval and training; intercept the harness's model calls instead of rewriting the harness for RL; and track tokens, not text, across turns, or the trainer and inference engine will quietly disagree. The cost figures are a useful sanity anchor for budgeting a large agentic RL run. The talk is also a product walkthrough for Prime Intellect's platform, and the V1 API was described as pre-release at the time, so check the current verifiers docs before copying code.

## Themes
5 · 8 · 4c · 2 · 9
