# Notes — "SWE-RL: Advancing LLM Reasoning via Reinforcement Learning on Open Software Evolution"
**Authors:** Yuxiang Wei, Olivier Duchenne, Jade Copet, Quentin Carbonneaux, Lingming Zhang, Daniel Fried, Gabriel Synnaeve, Rishabh Singh, Sida I. Wang (FAIR at Meta, UIUC, CMU) · **Venue/Year:** arXiv 2502.18449, February 2025 (NeurIPS 2025) · **URL:** https://arxiv.org/abs/2502.18449 · **Type:** paper

## Summary
SWE-RL bills itself as "the first approach to scale RL-based LLM reasoning for real-world software engineering", and it does so without executing anything. From GitHub's public event history the authors build about 11M pull-request instances, keep 273k high-quality seeds, and train Llama-3.3-70B-Instruct with GRPO to produce a repair edit for each issue given its code context. The reward is −1 for a malformed answer and otherwise the difflib sequence similarity between the predicted patch and the patch that was merged. The resulting Llama3-SWE-RL-70B solves 41.0% of SWE-bench Verified inside Agentless Mini, a pipeline scaffold that samples many patches and reranks them with model-written reproduction tests and regression tests. RL on issue data alone also improved five out-of-domain tasks (function coding, library use, code reasoning, maths, general language understanding), where an SFT baseline built from the same seeds got worse on average.

## Key points
- **Data.** All GitHub events in GHArchive from January 2015 to August 2024, 4.6M cloned repositories, about 11M PR instances after aggregation, decontamination and filtering, and 273k seeds for RL.
- **Task format.** One step: given the issue and relevant files, reason and output search/replace edits. Localisation, test generation and reranking are separate pipeline steps at inference time, handled by the same model.
- **Reward.** −1 for wrong format; otherwise `difflib.SequenceMatcher` similarity in [0, 1] against the oracle patch. No tests run during training.
- **Optimisation.** GRPO; 1,600 steps at 16k context; global batch 512 made of 32 problems with 16 rollouts each.
- **Reward ablation.** A discrete exact-match reward gets similar format accuracy but lower oracle-file repair (29.0 against 34.8 for the continuous reward), and its average stays near zero because merged patches are rarely matched exactly.
- **Headline result.** 41.0% on SWE-bench Verified, generating 500 patches per issue at temperature 1.0 and reranking with the top 30 reproduction tests. With 30 test samples, resolve rate climbs from 33.6 at 20 patches to 40.0 at 160, then only to 41.0 at 320 and 500.
- **Generalisation.** RL improves out-of-domain benchmarks; the SFT baseline built from the same seeds degrades on average. The paper also reports "aha moments" such as self-reflection and exploring alternatives.
- **Limitations, stated by the authors.** Similarity is not semantic equivalence, so functionally correct alternatives are under-rewarded; the pipeline scaffold blocks learning from interaction; and the method needs a large sampling budget.
- **Legacy.** Later recipes kept the idea and added execution: Meta's CWM falls back to a thresholded version of this similarity reward when hidden tests fail, Kimi-Dev switched to execution-based rewards, and the same first author's Self-play SWE-RL removes human issues altogether.

## Verified quotes
- "Eventually, we successfully cloned and processed 4.6M repositories." — https://arxiv.org/html/2502.18449v1
- "Finally, this gives us around 11M unique PR instances." — https://arxiv.org/html/2502.18449v1
- "To prepare the initial dataset for RL, we extract 273k high-quality PR seeds from the raw PR dataset we collected from GitHub." — https://arxiv.org/pdf/2502.18449v2
- "We use a global batch size of 512, sampling 16 rollouts from each of the 32 problems in every batch." — https://arxiv.org/html/2502.18449v1
- "This is because real-world patches are highly diverse and often cannot be easily matched." — https://arxiv.org/html/2502.18449v1
- "First, our reward implementation compares the sequence similarity between the predicted and oracle patch rather than their semantic equivalence." — https://arxiv.org/html/2502.18449v1
- "Furthermore, our approach requires a substantial sampling budget to achieve optimal results, which may be impractical for projects with high execution costs." — https://arxiv.org/html/2502.18449v1
- "Surprisingly, despite performing RL solely on software evolution data, Llama3-SWE-RL has even emerged with generalized reasoning skills." — https://arxiv.org/abs/2502.18449

## Why it matters for RL practitioners
SWE-RL shows how much signal sits in software history before you build a single container: a cheap, dense similarity reward over millions of real PRs was enough to teach a 70B model useful repair and some transferable reasoning. It is also a clear case of a proxy reward with a known bias, since a correct fix that differs from the merged patch scores low, which is why later work moved to hidden tests and kept similarity only as a fallback. Treat the 41.0% as a system number (500 samples plus test-based reranking), and compare it with agentic results such as DeepSWE's 42.2% single-run Pass@1 only with that in mind. If you lack execution environments for a codebase, this is the recipe to start from; if you have them, read it for the data pipeline and the reward ablation.

## Themes
4c SWE & coding agents · 3 RLVR & reasoning (out-of-domain transfer, aha moments) · 6 rewards (proxy similarity reward) · 7 reward hacking (proxy bias)
