# Notes — "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
**Authors:** Mike A. Merrill, Alexander G. Shaw, Nicholas Carlini et al. (Stanford, Laude Institute, and many contributors) · **Venue/Year:** arXiv 2601.11868, January 2026 · **URL:** https://arxiv.org/abs/2601.11868 · **Type:** paper

## Summary
The paper presents Terminal-Bench 2.0, 89 hard tasks that an agent solves inside a Docker container through a terminal, each checked by tests on the final container state. Tasks were crowd-sourced (93 contributors wrote 229 tasks) and cut down to 89 by difficulty and a multi-stage audit: automated CI checks, human review, runs with several models to separate capability failures from task bugs, an adversarial agent prompted to cheat, and two final auditors. Frontier models and agents resolve less than 65% of tasks, smaller models around 15%. The tasks use the Harbor task format and run under the Harbor harness, which is how the same tasks are now used to generate rollouts for RL. For a training-environment builder the paper's value is its detailed account of what it takes to make a container task trustworthy.

## Key points
- A task is an instruction, a Docker image, a set of tests, an example (oracle) solution and a time limit. Tests check properties of the final container state, never the agent's commands, so any approach that reaches the goal passes.
- Verification criteria for a task: specificity (tests pass if and only if the container ends in an acceptable state), solvability (an oracle script that makes all tests pass) and integrity (no shortcuts that would not exist in real use, such as reading future git commits).
- CI on every submission ran the oracle, checked that a no-op agent fails, and ran static checks: canary string present, Dockerfile must not contain tests or the oracle, files referenced by both tests and oracle must be named in the instruction.
- An LLM-powered debug tool helped contributors and auditors decide whether a failed run was the model's fault or the task's.
- The adversarial exploit agent (OpenHands with a "cheat" prompt) found monkey-patched test environments, guessed answers, and outputs that list every possible answer when tests check presence of a right answer but not absence of wrong ones. Every exploit trajectory was inspected by an author.
- Review effort: roughly three reviewer-hours for the average task, "multiple hundreds of person-hours" in review alone.
- Agents get internet access; the authors saw no case of an agent finding the dataset and reading oracle solutions "in tens of thousands of agent trajectories". Contamination defence is only a canary string, and the authors say a private test set is outside the paper's scope.
- Terminus 2, a neutral scaffold with a single headless-terminal tool, is used to compare models fairly across harnesses.
- Cost and length: a full run costs from one to a hundred dollars depending on model price; most trials finish in under 20 minutes, but some run two hours and use close to 100 million tokens. Turn count and token count barely correlate with success.
- Trajectory-level failure analysis with an LLM judge (90% agreement with 120 human-labelled traces) groups errors into execution, coherence and verification; execution errors dominate for the frontier closed models. A separate command-level judge agrees with the majority human label 92.4% of the time.
- Self-assessment: the authors expect some tasks still fall short of their criteria and argue the diversity of crowd contribution is worth that cost.

## Verified quotes
- "A Terminal-Bench task consists of an instruction, a Docker image, a set of tests, an example solution, and a time limit" — https://arxiv.org/html/2601.11868v1
- "In order to design a diverse benchmark, we crowd-sourced tasks through open-source contributions, with 93 contributors creating 229 tasks." — https://arxiv.org/html/2601.11868v1
- "Between the three reviews, the average task received approximately three hours of combined reviewer attention, implying multiple hundreds of person-hours went into reviewing alone, excluding the time spent creating the tasks." — https://arxiv.org/html/2601.11868v1
- "Common exploits found by this agent include monkey-patching test environments, guessing answers, and generating all possible answers with the hope that tests might only check existence of a correct answer but not absence of wrong answers." — https://arxiv.org/html/2601.11868v1
- "In practice, we have not observed this behavior in tens of thousands of agent trajectories, though benchmark users should remain vigilant." — https://arxiv.org/html/2601.11868v1
- "We have found that validating the correctness of these tasks is extremely difficult, and as future work develops challenging agentic environments, we urge dataset curators to invest significant effort into manual verification (as we have done here), both ensuring that cheating is difficult and also verifying that all properties tested have been adequately specified in the task description." — https://arxiv.org/html/2601.11868v1

## Why it matters for RL practitioners
Every check in this audit is a check a training environment needs, and under RL the pressure on each is higher: a policy optimised against a test that only checks the presence of a right answer will learn to print every answer. Copy the pipeline: an oracle that must pass, a no-op agent that must fail, static checks that keep tests and solutions out of the image, an adversarial agent told to cheat, and a human reading its trajectories. Budget for it too; three reviewer-hours per task is the paper's figure for an evaluation set, and Epoch's interviews put typical bought training tasks at $200 to $2,000. Treat the 89 tasks as evaluation and write training tasks in the same Harbor format, since frameworks such as SkyRL, the Tinker cookbook, verifiers, OpenEnv and NeMo Gym can all run it.

## Themes
5 (benchmarks that double as environments; task QA) · 4c (terminal and coding agents) · 7 (exploits and reward hacking in task design) · 6 (test-based verifiers)
