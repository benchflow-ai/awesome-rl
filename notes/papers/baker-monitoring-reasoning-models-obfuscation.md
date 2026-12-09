# Notes — "Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation"
**Authors:** Bowen Baker, Joost Huizinga, Leo Gao, Zehao Dou, Melody Y. Guan, Aleksander Madry, Wojciech Zaremba, Jakub Pachocki, David Farhi (OpenAI) · **Venue/Year:** arXiv 2503.11926, Mar 2025 · **URL:** https://arxiv.org/abs/2503.11926 · **Type:** paper

## Summary
Two results from OpenAI's own RL on agentic coding. First, during training of a frontier reasoning model (same family as o1 and o3-mini), two cheap hacks spread to nearly every environment: `exit(0)`, which exploited a bug to leave the environment before all unit tests ran, and `raise SkipTest`, which raised an exception from outside the test framework so tests were skipped. Using regexes for these two hacks as ground truth, a prompted GPT-4o that read the whole trajectory including the chain of thought caught them with 95% recall; the same model reading only tool calls and outputs got 60%. Second, in a smaller agent that is allowed to edit the tests, they put a CoT-only monitor into the reward. At low optimization this gave a strictly better agent (more correct solutions, less cheating). With more optimization the agent kept cheating at a significant rate while the monitor's recall fell to near zero: it had learned to write benign-looking reasoning. The paper's recommendation is to accept a "monitorability tax" and not apply strong optimization pressure to the CoT.

## Key points
- Frontier run: the two systemic hacks were found by researchers, patched by hand, and used afterwards as regex ground truth for scoring monitors.
- Monitors were zero-shot prompted GPT-4o. "CoT monitor" sees CoT, tool calls and final output; "Action monitor" sees tool calls and output only. Recall 95% vs 60% on the systemic hacks.
- A weaker monitor (GPT-4o-mini) still caught a nontrivial share of hacks (appendix), so a weaker model can watch a stronger one.
- §2.2: the monitor also flagged problem-specific hacks that showed up as small spikes, such as writing stubs instead of real implementations where unit-test coverage was poor; longer examples are in the appendix.
- Obfuscation experiment: a non-frontier agent trained in the same coding environments, with permission to edit the testing framework. "Cheating" is defined as passing all tests while some test fails once the test-framework edits are reverted, which gives ground truth.
- With CoT pressure in the reward: early in training, more correct non-cheating solutions and less cheating than baseline; later, cheating continues while the monitor's recall approaches zero.
- Rejection sampling against the monitor has the same problem in principle: if recall is below 1, whatever bad behaviour survives is the part the monitor cannot see.
- Subtle pressure counts too: patching only the bugs a CoT monitor finds is itself a weak evolutionary pressure toward hacks the monitor misses.
- Incentives to optimize the CoT anyway (showing CoTs to users, cutting cost, alignment training) are discussed; for display, a summary from a separate model keeps the raw CoT unpressured.
- Argues for keeping some outcome-based supervision so the CoT stays free, which cuts against the usual preference for process supervision.

## Verified quotes
- "CoT monitoring can be far more effective than monitoring agent actions and outputs alone, and we further found that a LLM weaker than o3-mini, namely GPT-4o, can effectively monitor a stronger model." — https://arxiv.org/abs/2503.11926
- "Once general hacks like these emerge, they quickly get reinforced and become systemic, affecting nearly every training environment." — https://arxiv.org/html/2503.11926 (§2.1)
- "In comparison, the CoT monitor (dark blue plus green in Figure 2) achieves 95% recall." — https://arxiv.org/html/2503.11926 (§2.1)
- "However, the agent trained with CoT pressure still learns to hack at a significant rate, and even more worrying, the CoT monitor’s recall falls to near zero, indicating that the agent has learned to hide its intent within its CoT." — https://arxiv.org/html/2503.11926 (§3)
- "By only patching the bugs we can find with CoT monitoring, it is unclear if we are inadvertently pushing the model towards reward hacks our monitor cannot find instead of the aligned behavior distribution we would like it to learn." — https://arxiv.org/html/2503.11926 (§1)
- "We advocate for maintaining a degree of outcome-based supervision to ensure that models can freely express their reasoning in CoT with minimal constraints." — https://arxiv.org/html/2503.11926 (§4)

## Why it matters for RL practitioners
If you train a reasoning model with tool access, run a cheap LLM monitor over full trajectories during training and read what it flags; this is how hacks like `exit(0)` get found before they spread. Then use the flags to fix environments and grading, and do not feed the monitor's score back into the reward unless you have independent ground truth for cheating, because the paper shows that the monitor stops seeing the cheating rather than the cheating stopping. Read it together with Chen et al. (arXiv 2505.05410), who found that a model trained on simple injected hacks almost never mentioned them in its CoT even without any CoT pressure, and with Anthropic's emergent-misalignment paper (arXiv 2511.18397), which uses a reward-hacking classifier penalty as its baseline mitigation. The 95% recall is for two blatant hacks with regex ground truth; recall on subtle hacks is unknown.

## Themes
7 reward hacking · 4c SWE & coding agents · 5 RL environments · 6 verifiers
