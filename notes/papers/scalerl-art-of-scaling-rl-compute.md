# Notes — "The Art of Scaling Reinforcement Learning Compute for LLMs"

**Authors:** Devvrit Khatri, Lovish Madaan, Rishabh Tiwari, Rachit Bansal, Sai Surya Duvvuri, Manzil Zaheer, Inderjit S. Dhillon, David Brandfonbrener, Rishabh Agarwal (Meta, UT Austin, UCL, UC Berkeley, Harvard, Periodic Labs) · **Venue/Year:** arXiv, October 2025 · **URL:** https://arxiv.org/abs/2510.13786 · **Type:** paper

## Summary
The paper borrows the method of pre-training scaling laws for RL on LLMs. It fits a sigmoid of validation pass rate against log compute, with three parameters: the asymptote A, the steepness B and the midpoint C_mid. It then uses that fit to compare RL design choices by where each run would end up and how fast it gets there, instead of by where it stands after a short run. The ablations cost more than 400,000 GB200 GPU-hours, mostly on an 8B dense model trained on verifiable math (Polaris-53k, with 1,000 prompts held out for validation). The resulting recipe, ScaleRL, combines PipelineRL with 8 steps of off-policyness, the CISPO loss, FP32 logits, prompt-level loss averaging, batch-level advantage normalization, zero-variance filtering, dropping prompts the model already solves (pass rate ≥ 0.9) and forced length interruptions. A fit on the first 50k GPU-hours of an 8B run predicted where the run was at 100k, and the same holds on a Llama-4 17B×16 MoE.

## Key points
- **Functional form:** sigmoid in log compute instead of a power law, because the authors found it "much more robust and stable"; fits start after about 1.5k GPU-hours, since the earliest regime is noisy.
- **Two kinds of improvement:** most choices (loss aggregation, advantage normalization, curriculum, off-policy setup) change B, the speed of the climb, without moving the ceiling A. The loss type and FP32 precision at the LM head move A.
- **Size of the effects:** the FP32 logits fix took A from 0.52 to 0.61; CISPO and GSPO both clearly beat DAPO on the asymptote; PipelineRL matched PPO-off-policy's asymptote and reached it faster.
- **Small-scale winners can lose:** methods that look best early can extrapolate worse, which is the case for fitting curves instead of comparing checkpoints.
- **Noise floor:** three independent ScaleRL runs put the error margin on A at about ±0.02, so smaller differences between recipes are not established by these fits.
- **Model size:** the 17B×16 MoE reaches a much higher asymptote and beats the 8B dense model's final performance with one sixth of the RL compute.
- **Generation length:** going from 14k to 32k tokens slows early progress and raises the asymptote, so long context needs a larger budget before it pays.
- **Batch size:** larger batches (up to 2,048 prompts) are slower early and reach a higher ceiling; small batches stall on downstream benchmarks while validation still improves.
- **Generations per prompt at fixed total batch** (8, 16, 24, 32) barely changed the fits at moderate batch. IsoCompute (arXiv 2603.12151) reaches a different conclusion when the total budget is allowed to grow.
- **Compute context in the introduction:** DeepSeek-R1-Zero's RL is put at 3.75% of its pre-training compute, the o1-to-o3 step at more than ten times, and Grok 3 to Grok 4 as a similar leap.
- **Caveats the authors state:** validation is in-distribution; generalization to held-out tasks is reported but not fitted; multi-task (math and code) results are preliminary; agentic and multi-turn RL are left for future work. A minimal curve-fitting code release is linked from the paper.

## Verified quotes
- "We present the first large-scale systematic study, amounting to more than 400,000 GPU-hours, that defines a principled framework for analyzing and predicting RL scaling in LLMs." — https://arxiv.org/abs/2510.13786
- "Details such as loss aggregation, normalization, curriculum, and off-policy algorithm primarily modulate compute efficiency without materially shifting the asymptote" — https://arxiv.org/abs/2510.13786
- "Methods that appear superior at small compute budgets can be worse when extrapolated to large-compute regimes (Figure 2)." — https://arxiv.org/abs/2510.13786 (§1)
- "the precision fix dramatically improves the asymptotic performance A from 0.52 to 0.61." — https://arxiv.org/abs/2510.13786 (§3.2)
- "Moreover, the larger 17B×16 MoE exhibits much higher asymptotic RL performance than the 8B dense model, outperforming the 8B’s performance using only 1/6 of its RL training compute." — https://arxiv.org/abs/2510.13786 (§5)
- "This validates long-context RL as a ceiling-raising knob rather than a mere efficiency trade-off." — https://arxiv.org/abs/2510.13786 (§5)
- "Deepseek-R1-Zero used 100,000 H800 GPU hours for RL training – 3.75% of its pre-training compute (Guo et al., 2025)." — https://arxiv.org/abs/2510.13786 (§1)
- "The RL scaling laws are most useful for ablating design choices, relative to pointing to something fundamental about the nature of models." — Nathan Lambert, https://www.interconnects.ai/p/the-new-rl-scaling-laws

## Why it matters for RL practitioners
Use it as a method before using it as a recipe. Fit A, B and C_mid on your own base model and data from a few short runs, and judge a change by where it moves the asymptote instead of by the checkpoint after a few hundred steps. The recipe itself reflects one model family, one math dataset and one infrastructure, and the paper's own variance runs (about ±0.02 on A) set how small a difference the fits can resolve. Lambert's reading is the right one: these curves rank design choices for a given base model; unlike pre-training scaling laws, they do not tell you how large a model to train or how much data to collect. The open questions sit outside the paper's scope: whether the same sigmoid holds for multi-turn agentic RL, where rollouts cost minutes instead of seconds, and how the asymptote depends on the base model's pre-training.

## Themes
9 scaling RL compute · 2 algorithms (CISPO, loss aggregation, normalization) · 8 infrastructure (PipelineRL, FP32 logits, train/inference mismatch) · 3 RLVR & reasoning
