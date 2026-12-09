# Notes — "A Taxonomy of RL Environments for LLM Agents"
**Authors:** Han-Chung Lee · **Venue/Year:** blog (Han, Not Solo), 2026-03-21 · **URL:** https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/ · **Type:** blog

## Summary
Lee writes down the parts list of an RL environment for LLM agents as a set, E = {T, H, V, S, C}: tasks, agent harness, verifier, state management and configuration. Each part gets a short design discussion and, for most, a table of options: task types from single-turn Q&A to stateful enterprise workflows, harness types from single-turn to a full agentic loop, tool categories split by whether they are deterministic and stateful, context-management strategies for long episodes, and verifier types from exact match to evolving rubrics and process reward models. The useful move is the bridge to evaluation: using Ofir Press's definition of a benchmark (request, environment, stopping criteria, scorer), he maps each benchmark part onto T, H, S, C and V and concludes that a benchmark is a frozen RL environment. Training environments differ in what they let move during a run: the task distribution (curricula), the rubric (co-evolving with the policy) and the configuration (context and turn limits that grow). The evidence is a synthesis of other papers and systems, not new experiments.

## Key points
- The definition: an environment bundles a dataset of task inputs, a harness, a reward function, the environment state and its configuration. Tasks are bundled with the environment because they are usually environment-specific (a coding task belongs with a coding environment).
- Harness, written as a record: rollout protocol (single-turn, multi-turn, agentic), tools, system prompt, context manager, turn limit, sandbox, state. The harness "controls how the model interacts, but it does not improve what it knows."
- Tools are classified by determinism and statefulness (web search: neither; file and code tools: both; browser automation: stateful but not deterministic), because non-deterministic tools make the same trajectory score differently and complicate verifier design.
- Long-horizon context management is a harness job. Four strategies are compared: recency-based retention, Markovian reconstruction, reference-preserving summarization and reference-preserving folding. A 600-turn research episode cannot fit any context window.
- Verifier table: exact match, code execution, LLM-as-judge, checklist, evolving rubric (DR Tulu's RLER), process reward model, pairwise comparison, weighted composite. Principle one is "Verifiable beats judgeable": use an LLM judge only when nothing programmatic works.
- Reward granularity (trajectory, turn, step) is a separate decision from reward type; the example is Nanbeige4.1's turn-level supervision across up to 600 tool calls.
- Noise injection: Step-DeepResearch injects 5–10% tool errors during training to make the agent robust to flaky APIs (secondhand; check the primary before relying on the number).
- State: some environments carry state across episodes. EnterpriseOps-Gym keeps 164 database tables and 512 tools, and actions in one task change what later tasks see.
- Configuration (turn limits, context budget, temperature, curriculum schedule) changes what can be learned: a turn limit of 5 against 600 trains different skills.
- Benchmark design rules carry over to training with higher stakes: task naturalness, automatic scoring, difficulty calibration (Press's launch target is top-model accuracy between 0.1% and 9%) and scorer independence (a judge from the policy's own family teaches the policy to please the judge).
- Diversity of environment types matters as much as environment quality, and more kinds beat more of the same (citing AgentScaler), and cheap generation moves the bottleneck to verifier quality (citing AutoEnv's roughly $4 per generated environment).
- Packaging trend: environments as installable packages (Prime Intellect's Environments Hub) and as managed endpoints (General Reasoning's OpenReward and its Open Reward Standard, which adds episodes, rewards and splits on top of MCP-style tool calls).

## Verified quotes
- "Reinforcement learning environments is half the system." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/
- "If you’ve built benchmarks before, you’ve already built an RL environment — just a frozen one." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/
- "Verifiable beats judgeable." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/
- "The difference between a benchmark and a training environment is that benchmarks freeze; training environments evolve." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/
- "At $4 per generated environment, cost is no longer the bottleneck. The bottleneck is verifier quality — auto-generated environments with weak reward functions will teach the wrong behaviors at scale." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/
- "You need more kinds of environments, not just more environments." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/
- "Get them wrong, and you’ve trained an expensive demo." — https://leehanchung.github.io/blogs/2026/03/21/rl-environments-for-llm-agents/

## Why it matters for RL practitioners
Use it as a checklist when you design or review an environment: for each of T, H, V, S and C, write down the choice you made and why, and you will find most of the ways environments go wrong (a verifier that an LLM judge from the same family scores, tools whose non-determinism breaks reward reproducibility, a turn limit that rules out the skill you want). The frozen-benchmark framing also tells you where to look for ready-made environments: any well-built benchmark with a programmatic scorer is a starting point, provided you add what training needs (a train split, difficulty that can move, a rubric that resists gaming). Be careful with the numbers: almost all of them are cited from other papers, so go to the primary before quoting one.

## Themes
5 (environments: design, frameworks, hubs) · 6 (verifiers and rubrics) · 4a (multi-turn, context management, credit granularity) · 7 (scorer independence, gamed rubrics)
