# Notes — "Scaling Laws for Reward Model Overoptimization"
**Authors:** Leo Gao, John Schulman, Jacob Hilton (OpenAI) · **Venue/Year:** arXiv 2210.10760, Oct 2022; ICML 2023 · **URL:** https://arxiv.org/abs/2210.10760 · **Type:** paper

## Summary
The paper measures Goodhart's law for RLHF reward models. Collecting enough human labels to watch overoptimization happen is expensive, so it builds a synthetic world: the 6B InstructGPT reward model plays the role of the human ("gold" RM), its labels train smaller proxy RMs (3M to 3B parameters), and a policy initialised from GPT-3-family SFT models is optimised against the proxy with either PPO or best-of-n sampling. Gold score is then tracked as a function of d = sqrt(KL(π‖π_init)). For both methods gold reward first rises and then falls while proxy reward keeps climbing. Two functional forms fit the curves: R_bon(d) = d(α − βd) for best-of-n and R_RL(d) = d(α − β log d) for RL. Their coefficients move smoothly with proxy-RM size, and the best-of-n form predicted a run out to about 10 nats after being chosen on data up to about 6 nats. The paper also sweeps RM data, policy size and the KL penalty. The headline for practitioners is that overoptimization is predictable, that a bigger or better-trained RM delays it without removing it, and that in this setup a KL penalty did not move the gold-vs-KL frontier at all.

## Key points
- Setup: InstructGPT environment; gold RM = the 6B InstructGPT RM; proxy RMs from 3M to 3B, trained on gold-labelled comparisons (90,000 in the RM-size sweep); policies start from GPT-3-series SFT checkpoints.
- Distance measure: d = sqrt(KL) from the initial policy. For best-of-n, KL is analytic in n and grows roughly with log n; for RL it grows roughly quadratically with step when there is no KL penalty.
- Functional forms: best-of-n gold score d(α_bon − β_bon d); RL gold score d(α_RL − β_RL log d). The RL form is flagged as likely wrong near the origin (infinite slope).
- Advance prediction: the best-of-n form was fit on n ≤ 1,000 (about 6 nats) and then validated on n up to 60,000 (about 10 nats).
- RM size: α and β for best-of-n change smoothly with proxy size; for RL they can hold α fixed and fit a clean scaling curve in β. Larger RMs reach higher gold scores and overoptimize later.
- RM data: below about 2,000 comparisons the proxy RMs barely beat chance; above it, more data gives better gold scores and less Goodharting. Running 4 epochs on the same data did nothing, while 4x the data helped a lot.
- Policy size: larger policies gain less from optimization against the RM but overoptimize by about the same amount (similar proxy-gold gap, similar KL at peak gold).
- RL vs best-of-n: RL spends far more KL for the same optimization and overoptimization, so KL is a poor common yardstick across methods; plotted proxy vs gold, the two methods look similar.
- KL penalty (§3.6): varying the penalty changed how far training went but not the gold-vs-KL frontier, so its effect was "akin to early stopping", and it widened the proxy-gold gap at a given KL. They set it to 0 elsewhere and note the result may be sensitive to hyperparameters. The implicit KL control in PPO's surrogate objective seemed to cause less overoptimization than an explicit penalty, which they could not explain.
- Discussion maps the effects onto Goodhart variants (regressional, extremal, causal, adversarial).
- Stated limitation: the synthetic setup measures RM-vs-labels error only. The gap between human labels and what humans actually intend, the other source of overoptimization, is outside it.

## Verified quotes
- "Because the reward model is an imperfect proxy, optimizing its value too much can hinder ground truth performance, in accordance with Goodhart's law." — https://arxiv.org/abs/2210.10760
- "As this experiment was conducted after the functional form was hypothesized based on data up to 6 nats, this was a true advance prediction." — https://arxiv.org/html/2210.10760 (§3.1)
- "Larger policies see less benefit from optimization against an RM, but don’t overoptimize more." — https://arxiv.org/html/2210.10760 (§3.4 heading)
- "Viewing KL distance as a resource to be spent, we observe that RL "consumes" far more KL than BoN." — https://arxiv.org/html/2210.10760 (§3.5)
- "so the effect of the penalty on the gold score is akin to early stopping" — https://arxiv.org/html/2210.10760 (§3.6)
- "running 4 epochs instead of 1 yields no change in gold score whatsoever, whereas 1 epoch of 4 times as much data performs substantially better" — https://arxiv.org/html/2210.10760 (footnote in §3.3)
- "The main limitation of this work is that this additional source of overoptimization is not captured in the setting of this paper." — https://arxiv.org/html/2210.10760 (§4.5)

## Why it matters for RL practitioners
This is the reason to log a held-out grader next to the training reward and to stop on the held-out curve: the proxy keeps rising after the true objective has turned. The fitted forms tell you overoptimization has a predictable shape, so a few points early in a run say a lot about where the peak will be. Two findings are easy to miss. In this setup the KL penalty acted like early stopping, so tuning β is not a substitute for watching a gold signal. And more RM data, not more epochs, is what bought robustness. The caveats: everything is measured against a 6B RM standing in for humans, in one environment (WebGPT looked similar, per a footnote), with PPO at mostly default settings. For verifiable rewards the same logic applies with a test suite as the proxy, which is where §7c picks up.

## Themes
7 reward hacking · 6 reward models · 2 algorithms (KL regularisation) · 9 scaling
