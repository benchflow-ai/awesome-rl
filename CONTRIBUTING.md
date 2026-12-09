# Contributing to Awesome RL

Thanks for helping keep this the best **non-BS** library on reinforcement learning for LLMs and agents.

## What belongs here

Resources for **training LLMs and agents with RL**: papers, blog posts, talks, podcasts, courses, frameworks,
environments and benchmarks that a practitioner who trains models with RL would actually send a colleague.
Evaluation-first material (judges, benchmarks as measurement, eval infrastructure) belongs in the sibling list,
[Awesome Agent Evals](https://github.com/benchflow-ai/awesome-evals), unless it matters for training.

## The selection rubric

Every entry has to pass all of it. The daily scan and the PR assistant apply the same rubric.

1. **Shows its work.** Real data, code, ablations, training curves, a released recipe, a war story, or a genuinely
   new method or framing. Not "RL is the future" takes, SEO listicles, vendor marketing or thin recaps of a paper.
2. **Primary over secondary.** The paper, the post by the people who did the work, the repo. A recap only when it
   adds something the primary does not: a clearer explanation, a replication, a critique with evidence.
3. **Earns its place.** You can write one line saying what a reader learns from it that the entries next to it do
   not give them. If you can't write that line, it doesn't go in.
4. **Verified.** The URL resolves; an arXiv ID matches the title; a GitHub repo is not archived; every number and
   quote in the annotation appears verbatim in the linked source. Numbers that only exist on a live leaderboard are
   pinned to a dated run or dropped.
5. **Alive.** Tools and frameworks need evidence that people outside the authoring org use them (stars, outside
   issues and PRs, a third-party write-up, a model trained with it) and commits in the last six months. Archived or
   paused projects are removed, not listed with a warning.
6. **Canon and frontier.** Classics stay when current methods are built on them (REINFORCE, PPO, InstructGPT). New
   work needs early traction (citations, adoption in the major trainers, a released model or code) or comes from a
   group whose earlier work earned it, and it clears the same bar.
7. **When in doubt, leave it out.** Rejections are recorded with a reason in `.scanner/rejected.json`.

**Disclose affiliation.** If you wrote or maintain the resource, say so in the PR body. Self-submissions are welcome
and held to the same bar. BenchFlow maintains this list; its own work is marked "ours" and makes no comparative
claims.

## Format

```
- **[Title](https://url)** — Author(s) or Org — <https://url> · *type* — one-line why. 🆕
```

- `type`: *paper*, *blog*, *post*, *newsletter*, *book*, *course*, *lecture*, *talk*, *podcast*, *tool/repo*,
  *library*, *model*, *dataset*, *benchmark*, *environment*, *docs*, *thread* or *report*.
- The one-line why says what it is and why it belongs, with an opinion: what to take from it, what is surprising,
  what the caveat is, or when to use it. Quote the source verbatim where a quote says it best.
- 🆕 marks work released or updated in 2026. Caveats go last as `⚠️ short reason.`
- When in doubt, copy the shape of the nearest entry in the section you are adding to.

## How

Open a PR that edits `README.md`, one resource per PR where possible, in the section that fits by topic. For a
substantive source, consider adding a deep note under `notes/` (summary, key points, **verbatim** quotes, why it
matters, themes). Be ready to say why it clears the bar; the PR assistant will check every number against the
source.
