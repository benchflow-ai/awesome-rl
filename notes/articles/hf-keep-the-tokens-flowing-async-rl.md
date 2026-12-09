# Notes — "Keep the Tokens Flowing: Lessons from 16 Open-Source RL Libraries"
**Authors:** Amine Dirhoussi, Quentin Gallouédec, Kashif Rasul, Lewis Tunstall, Edward Beeching, Albert Villanova del Moral, Nouamane Tazi, Leandro von Werra, Sergio Paniego (Hugging Face) · **Venue/Year:** Hugging Face blog, 2026-03-10 · **URL:** https://huggingface.co/blog/async-rl-training-landscape · **Type:** blog

## Summary
The TRL team surveyed 16 open-source RL libraries (AReaL, ART, Atropos, Miles, NeMo-RL, OAT, open-instruct, PipelineRL, PRIME-RL, ROLL, SkyRL, slime, TorchForge, Tunix, verl, verifiers-rl) to design TRL's asynchronous trainer, and published the comparison. The starting point is a worked calculation of why synchronous GRPO wastes GPUs: generation dominates wall-clock time, and the slowest completion in a group gates the step. Every library has converged on the same answer, separate inference and training pools joined by a rollout buffer with asynchronous weight pushes, and the post compares how each one handles the problems that design creates, along seven axes: orchestration, buffer design, weight-sync protocol, staleness management, partial-rollout handling, LoRA support, and distributed backend and parallelism. It closes with where the design is heading (critic-free algorithms, process rewards, multi-agent stragglers, MoE routing mismatch, distillation) and with the concrete choices for TRL's async trainer.

## Key points
- The generation bottleneck, in numbers: on one H100, a 7B model pushes about 6,300 output tokens/s and a 32B model about 1,200; a 512-rollout GRPO step with 32K-token outputs on a 32B model takes hours on one GPU and about 28 minutes on eight.
- The straggler problem: a GRPO group cannot score or train until its longest completion finishes, and continuous batching only partly hides it.
- Orchestration: Ray is the most common primitive (8 of 16), but several libraries use plain asyncio, threads or their own controllers.
- Weight sync is "the most architecturally consequential axis": the post separates the transport (NCCL broadcast at roughly 100 to 500 ms, bucketed NCCL in verl at about 20 ms, CUDA IPC, filesystem, HTTP) from the interrupt model (when generation pauses for new weights).
- PipelineRL is the only library that swaps weights between decode steps without stopping generation; the others pause at a request, batch or step boundary.
- Staleness is handled three ways, often combined: per-sample version rejection, bounded queue depth, and importance-sampling correction (usually truncated), each trading wasted compute against gradient variance.
- Partial rollouts: implicit continuation (PipelineRL), abort and resume from prefix (SkyRL, slime), explicit save and resume (verl fully async), group cancellation (PRIME-RL), soft pause (AReaL), or none (verifiers-rl, OAT, Atropos, Tunix).
- LoRA is "sparsely supported", but where it exists, syncing only adapter deltas makes the weight-sync problem nearly disappear; PRIME-RL alone trains several adapters in one run.
- Expert parallelism is the emerging dividing line: only the Megatron-backed libraries and PRIME-RL's FSDP2+EP path handle it correctly.
- The DeepSeek-V3.2 case study names two mismatch sources IS correction cannot fix: MoE routing that differs between engines (fixed by replaying the sampled routes, "Keep Routing") and top-p/top-k truncation masks that differ between sampler and trainer.
- TRL's design choices: no heavy orchestrator, a bounded queue where every token carries the model_version that produced it, packed NCCL weight transfers, and partial-rollout support for agentic workloads.
- Dated snapshot: star counts and feature tables are from March 2026. Several stacks have since added routing replay (Miles, verl, NeMo RL), and TRL's AsyncGRPOTrainer has since graduated to the stable API.

## Verified quotes
- "Ray dominates orchestration (8/16 surveyed distributed computing libraries)." — https://huggingface.co/blog/async-rl-training-landscape
- "so generation never stops and training never waits" — https://huggingface.co/blog/async-rl-training-landscape
- "Scaling to 8 inference GPUs divides these times by roughly 8× (assuming linear throughput scaling), but even then, 32K-token rollouts on a 32B model still take ~28 minutes per step." — https://huggingface.co/blog/async-rl-training-landscape
- "PipelineRL is the outlier: it never stops generating at all." — https://huggingface.co/blog/async-rl-training-landscape
- "Eight of the thirteen libraries support pushing only the LoRA adapter deltas to the inference server." — https://huggingface.co/blog/async-rl-training-landscape
- "Only Megatron-backed libraries (verl, SLIME, MILES, ROLL, NeMo-RL) and PRIME-RL's FSDP2+EP path handle EP correctly." — https://huggingface.co/blog/async-rl-training-landscape
- "For any team training MoE models (DeepSeek-V3 class, Mixtral, future open MoEs), this is a correctness issue, not a performance issue." — https://huggingface.co/blog/async-rl-training-landscape

## Why it matters for RL practitioners
This is the fastest way to understand what an async RL trainer has to decide, and therefore how to read any trainer's docs: ask how it syncs weights, when it interrupts generation, how it bounds or corrects staleness, what happens to half-finished rollouts, and whether it supports expert parallelism and LoRA-only sync. The seven axes make the trade-offs explicit (dropping stale samples wastes compute, IS correction adds variance, aborting rollouts wastes tokens), so you can match a library to your workload: long agentic rollouts favour partial-rollout support and fine-grained interrupts, MoE models need EP and routing replay, and LoRA runs care less about transport speed. Treat the feature tables as a March 2026 snapshot and check the current release before choosing.

## Themes
8 (async and partial rollouts, trainers, weight sync, train/inference mismatch), 4 (multi-turn agentic rollouts), 2 (staleness and off-policy correction)
