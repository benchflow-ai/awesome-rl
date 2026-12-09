# Notes — "Defeating Nondeterminism in LLM Inference"
**Authors:** Horace He, in collaboration with others at Thinking Machines Lab · **Venue/Year:** Connectionism (Thinking Machines Lab blog), 2025-09-10 · **URL:** https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/ · **Type:** blog

## Summary
Even at temperature 0, LLM inference endpoints return different outputs for the same prompt. The common explanation, "concurrency plus floating point" (atomic adds finishing in a random order), is shown to be beside the point: the forward pass of a typical engine is run-to-run deterministic, but its kernels are not batch-invariant, so a request's numerics depend on how many other requests share its batch, and that depends on server load. The post walks through making RMSNorm, matrix multiplication and attention batch-invariant (fixing the reduction order regardless of batch size, including under chunked prefill and split-KV decoding), releases the kernels, and measures the result: 1,000 greedy completions of one prompt go from 80 distinct outputs to one, at a usable but real slowdown. It ends with the RL payoff: with identical numerics in sampler and trainer, an RLVR run is exactly on-policy, with zero KL between the two, where an uncorrected run collapses.

## Key points
- Floating-point addition is not associative, so any change in reduction order changes results; the question is what changes the order.
- Atomic adds are rarely used in an LLM forward pass, so thread-completion order does not explain inference nondeterminism.
- Matmul, RMSNorm and attention kernels pick different reduction strategies (split-K, split-KV, different tile sizes) for different batch sizes, which makes a request's output depend on its batchmates.
- Batch invariance means fixing those strategies independent of batch size, at some cost in parallelism for small batches.
- Attention is the hardest case: the KV cache layout and chunked prefill must reduce in the same order as a single full pass, which needs a fixed split size rather than a fixed number of splits.
- Experiment: Qwen3-235B-A22B-Instruct-2507, 1,000 temperature-0 completions of "Tell me about Richard Feynman", 1,000 tokens each: 80 unique completions, first divergence at token 103 (992 say "Queens, New York", 8 say "New York City"); with batch-invariant kernels, all 1,000 are identical.
- Cost on Qwen3-8B, one GPU, 1,000 requests: 26 s with default vLLM, 55 s unoptimized deterministic, 42 s with an improved attention kernel; much of the gap is unoptimized FlexAttention integration.
- RL experiment: RLVR on Bigmath from Qwen 2.5-VL instruct 8B, max rollout length 4096. Without off-policy correction the reward collapses (loss and KL spike around step 318); with importance weighting it trains with KL around 0.001 and occasional spikes; with bitwise-identical sampler and trainer, KL is flat at 0 and training is smooth.
- The kernels are released as thinking-machines-lab/batch-invariant-ops, with a vLLM example of running in deterministic mode; SGLang and vLLM later shipped deterministic modes and bitwise train/inference RL demos built on this idea.

## Verified quotes
- "Surprisingly, we generate 80 unique completions, with the most common of these occuring 78 times." — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
- "Confusingly, although this can lead to nondeterministic kernels, concurrency (and atomic adds) end up being completely uninvolved in LLM inference nondeterminism!" — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
- "In other words, the primary reason nearly all LLM inference endpoints are nondeterministic is that the load (and thus batch-size) nondeterministically varies!" — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
- "On the other hand, when we enable our batch-invariant kernels, all of our 1000 completions are identical." — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
- "Much of the slowdown comes from the fact that the FlexAttention integration in vLLM has not been heavily optimized yet." — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
- "And, of course, when running “True On-Policy RL”, our KL-divergence stays flat at 0, indicating that there is no divergence between the training policy and sampling policy." — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
- "We reject this defeatism." — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/

## Why it matters for RL practitioners
This post gives the mechanism behind the train/inference mismatch that the off-policy and "When Speed Kills Stability" posts measure: the same weights produce different numbers because kernels choose reduction orders by batch shape, and RL amplifies those differences. It also gives you a debugging tool: a deterministic, batch-invariant sampler lets you reproduce a rollout exactly and tell whether a collapse comes from numerics or from the algorithm. Do not read it as a production recipe. The RL run is a single 8B experiment, bitwise matching also needs a trainer built from the same kernels (the later vLLM/TorchTitan demo reports a 2.4x slower run), and most large runs will still rely on importance-sampling corrections, FP16, or routing replay rather than full determinism.

## Themes
8 (train/inference mismatch, numerics, inference engines), 2 (on-policy versus off-policy correction), 7 (collapse from numerical mismatch)
