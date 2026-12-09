# Notes — "On the Interplay of Pre-Training, Mid-Training, and RL on Reasoning Language Models"
**Authors:** Charlie Zhang, Graham Neubig, Xiang Yue (Carnegie Mellon University) · **Venue/Year:** arXiv December 2025 · **URL:** https://arxiv.org/abs/2512.07783 · **Type:** paper

## Summary
The debate over whether RL adds reasoning ability stalls on one problem: nobody knows what a public base model saw in pretraining. This paper removes the unknown by training 100M-parameter Qwen2.5-architecture models from scratch on a synthetic corpus built with GSM-Infinite, where every problem is a dependency graph of arithmetic operations, difficulty is the number of operations, and the surface "context" (zoo, school, and so on) can be varied independently. Pre-training, mid-training and RL data come from disjoint splits, and a sample counts as correct only if both its reasoning steps and its answer are right. With that control the paper reconciles the two camps: RL on problems the model already handles raises pass@1 but never pass@128, RL on problems far past its range does nothing, and RL on problems just past its range (the "edge of competence") raises pass@128 substantially. RL also transfers to a new surface context only if pretraining included at least a sliver (about 1%) of it, mid-training on bridging data beats spending the same compute on RL alone, and adding process checks to the outcome reward reduces reward hacking.

## Key points
- **Setup:** 100M-parameter models, a 30B-token synthetic corpus, 10B pretraining tokens on problems with 2 to 10 operations, which takes pass@128 near saturation in-distribution while leaving room for deeper problems.
- **Process-verified scoring:** every pass@k is computed under a strict criterion that requires the parsed reasoning graph and the final answer to both be correct, which limits answer-guessing at large k.
- **Extrapolation experiment:** GRPO on 200K samples from four regimes: 7-10 operations (in-distribution), 9-12 (mixed), 11-14 (edge) and 17-20 (hard).
- **Result 1:** in-distribution RL improves pass@1 with no gain at pass@128; RL aimed at the edge gives up to +42% pass@128 on harder problems; RL on problems that are too hard gives no gain.
- **Result 2:** for a new surface context, RL fails with near-zero pretraining exposure and generalises robustly once exposure is at least about 1%, with up to +60% pass@128.
- **Result 3:** a mid-training stage on data that bridges pretraining and RL improves out-of-distribution reasoning at fixed compute, with mid-training plus RL beating RL alone by +10.8% on the hardest out-of-distribution tasks.
- **Compute split advice:** for reliability on tasks near the training distribution, spend most compute on mid-training and keep RL light; for harder out-of-distribution tasks, use mid-training to install priors and spend the rest on heavier RL.
- **Result 4:** mixing process-level verification into the outcome reward reduces structural errors and reward hacking.
- **How it explains the literature:** the authors attribute the "RL only refines" results (Yue et al., Wu et al.) and the "RL extends" results (Wen et al., Yuan et al.) to different, uncontrolled overlaps between pretraining data and RL data.
- **Caveat:** these are small models on synthetic arithmetic; the paper tests mechanisms, and transfer to frontier-scale models with natural data is argued, not shown.

## Verified quotes
- "RL produces true capability gains (pass@128) beyond base models only when two conditions hold: (i) The task is not heavily covered during pre-training, leaving sufficient headroom for exploration; and (ii) the RL data is calibrated to the model's edge of competence, neither too easy (in-distribution) nor too hard (out-of-distribution)." — https://arxiv.org/abs/2512.07783 (Takeaway 1)
- "RL cannot synthesize capabilities from a void; it requires latent "seeds" to amplify." — https://arxiv.org/abs/2512.07783 (Practical Guidance 2)
- "We recommend filtering the RL dataset to target tasks where the model fails at pass@1 but succeeds at pass@k." — https://arxiv.org/abs/2512.07783 (Practical Guidance 1)
- "Without minimal pre-training exposure to a new context, RL cannot induce transfer. However, even sparse exposure (e.g., ≥1%) provides a sufficient seed that RL can reinforce during post-training, yielding robust cross-context generalization." — https://arxiv.org/abs/2512.07783 (Takeaway 2)

## Why it matters for RL practitioners
This is the paper to hand anyone who asks whether RL "really" teaches reasoning, because it turns a yes-or-no argument into a data-design rule: filter your RL prompts to the ones the current model fails at pass@1 but solves at pass@k, refresh that pool as the model improves, and make sure the primitives your target task needs are somewhere in pretraining or mid-training, even rarely. It also gives a reason to stop treating RL as the only lever, since a well-targeted mid-training stage bought more out-of-distribution accuracy than the same compute in RL. Be careful with the numbers: they come from 100M-parameter models on synthetic arithmetic, and the paper's value is the controlled direction of each effect, which agrees with what ProRL, POPE and the Qwen contamination studies see at real scale.

## Themes
3 RLVR & reasoning · 5 RL environments (difficulty calibration, curricula) · 6 Verifiers (process-level checks) · 7 Reward hacking · 9 Scaling RL compute (mid-training versus RL budget)
