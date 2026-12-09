# The RL Scan — daily audit + update

This list is kept live by **the RL Scan**, a daily [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
run on GitHub Actions. It looks for new, high-signal work on RL for LLMs and agents, vets each candidate against the
[selection rubric](CONTRIBUTING.md), re-checks a sample of what is already listed, and opens one PR for a human to
review. It never pushes to `main` and never merges.

## What it does

1. **Read** `README.md`, `CONTRIBUTING.md` and the scanner state in [`.scanner/`](.scanner/): the sources to watch
   (`seeds.json`), the cursor per source (`state.json`), and everything already rejected with a reason
   (`rejected.json`). Every URL and title in the list becomes the dedup set.
2. **Discover** in parallel across source groups: authors and newsletters, lab and company blogs, arXiv and Hugging
   Face daily papers, framework releases (via the GitHub API), and podcasts and talks.
3. **Vet** each candidate with its own reviewer against the rubric. When in doubt, leave it out.
4. **Verify** survivors against the live page: quotes verbatim, numbers quotable, arXiv titles matching, repos not
   archived.
5. **Audit** 20 existing entries chosen at random: dead links, archived repos, retractions.
6. **Integrate** additions into the right section in the house format, record rejections, advance the cursors.
7. **PR** on a `scan/<date>` branch, with a body that justifies every addition and fix, and a search report of
   everything fetched and rejected. A zero-change day still produces the search report in the run log.

A separate [link check](.github/workflows/links.yml) runs on every PR that touches the list and weekly on `main`.

## Setup (runs on a Claude subscription)

The workflow is [`.github/workflows/rl-scan.yml`](.github/workflows/rl-scan.yml) (daily at 14:00 UTC, plus manual
runs). It authenticates with a **Claude subscription OAuth token**.

```bash
# 1. Generate a subscription token (opens your browser)
claude setup-token

# 2. Add it as a repo secret (paste the token when prompted)
gh secret set CLAUDE_CODE_OAUTH_TOKEN -R benchflow-ai/awesome-rl

# 3. Run it once now instead of waiting for the schedule
gh workflow run "RL Scan (audit + update)" -R benchflow-ai/awesome-rl
#   optional focus:  -f focus="agentic RL"
```

The same token powers [`respond.yml`](.github/workflows/respond.yml), a comment-only assistant that reviews
resource PRs against the rubric and answers questions on issues.

## Run it locally

```bash
claude -p "$(sed -n '/You are the daily curator/,/failed run\./p' .github/workflows/rl-scan.yml | sed 's/^ *//')"
```
