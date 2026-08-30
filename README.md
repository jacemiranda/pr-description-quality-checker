# PR Description Quality Checker

n8n + Claude API workflow that scores pull request descriptions against a fixed rubric.
Built and run — status below. Self-hosted n8n, real Anthropic API calls, real files on disk.

**Proves:** AI workflow orchestration — an LLM applying a fixed rubric as the decision step
inside a deterministic pipeline, with conditional routing and a persistent output.

## The business problem

A PR description that just says "fix bug" is a cost paid twice: once by the reviewer, who has
to reconstruct the reasoning from the diff, and once by whoever reads the history six months
later looking for why a line changed. Enforcing a description standard by hand doesn't scale
past a small team, and a naive length check rewards padding, not information.

This workflow reads a list of PRs, has an LLM score each description against four fixed
criteria — does it explain what changed, why, how it was tested, and whether it links an issue —
and writes a verdict: good (at least 3 of 4 present) or needs improvement, with a one-sentence
reason grounded in what's actually on the criteria.

## How it works

1. **Manual Trigger** starts the run.
2. **Read PRs CSV** / **Extract PRs** — reads `prs.csv` (PR number, title, description, URL) and
   turns it into one item per PR.
3. **Score with Claude** — an HTTP Request node calls the Anthropic Messages API
   (`claude-haiku-4-5-20251001`) once per PR, with a system prompt instructing a strict JSON
   reply scoring four yes/no criteria plus a verdict and reason. The prompt explicitly tells the
   model to judge only what's actually written — a repo's PR template left completely unfilled
   should not be read as content.
4. **Parse Score** — a Code node extracts that JSON from the model's text response and merges it
   back onto the original PR fields. Wrapped in a try/catch: an unparseable response defaults to
   all-no / `needs_improvement`, rather than crashing the run.
5. **Needs Improvement?** — an IF node routes on the verdict.
6. Each branch converts its items to CSV and writes a real file: `flagged.csv` for
   `needs_improvement`, `good.csv` for `good`.

## A real run, not a mock

Executed via `n8n execute --id=pr-quality-001` against 10 real, recently-closed PRs pulled live
from `microsoft/vscode`'s public repo via the GitHub API — not synthetic examples, see
[`prs.csv`](prs.csv) for the raw titles, descriptions, and URLs. Result: **4 scored good, 6
flagged needs improvement**, both files written to disk: [`good.csv`](good.csv) and
[`flagged.csv`](flagged.csv).

Sample reasoning the model gave, unedited:

> **"Fix PR context pill" → needs improvement.** "The PR only references an issue number but
> provides no description of what was changed, why it was needed, or how it was tested."

> **"agentHost: Revert stored Copilot restore metadata" → good.** "The PR clearly explains what
> was reverted, why the workaround is no longer needed, references the specific issue (#332984),
> and describes multiple validation steps including specific test runs with passing results."

The model correctly ignored the boilerplate: two PRs in the sample had the repo's default PR
template left completely unfilled (the "Thank you for submitting a Pull Request..." comment
block with nothing added underneath), and both were still scored on their actual content, not
credited for having a template present.

## Running it

```bash
npx n8n import:workflow --input=pr-quality-check.json
export ANTHROPIC_API_KEY=your_key_here
export WORKFLOW_DIR="$(pwd)"
export N8N_RESTRICT_FILE_ACCESS_TO="$(pwd)"
export N8N_BLOCK_ENV_ACCESS_IN_NODE=false
npx n8n execute --id=pr-quality-001
```

The environment overrides exist because self-hosted n8n defaults to blocking both filesystem
writes outside `~/.n8n-files` and `$env` access inside node expressions — sane defaults for a
shared or hosted instance, loosened here deliberately for a local, single-user run. The API key
is read from the environment only; it is never written into the workflow JSON or logged.

## What actually caught me out

Anthropic's console now issues two different kinds of API keys, and the first one generated for
this project was an "identity-linked" key tied to the console login rather than a plain
workspace key — it needs an `anthropic-workspace-id` header alongside `x-api-key`, which this
workflow doesn't send, so every call failed with `invalid x-api-key`/`anthropic-workspace-id is
required` until a plain workspace key was used instead. Read the actual error message before
assuming the credential itself is wrong — two completely different 4xx errors here had two
completely different fixes.

## The interview answer

"An LLM as the decision step, not the whole pipeline — deterministic trigger, deterministic
routing, deterministic file output. The rubric is fixed and auditable; the model's only job is
reading intent behind the words, which a keyword check can't do — an unfilled PR template still
technically contains words like 'description' and 'testing,' and a naive keyword match would
have scored those PRs as compliant. The model didn't."
