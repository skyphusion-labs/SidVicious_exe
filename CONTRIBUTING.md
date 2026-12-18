# Contributing to SidVicious_exe

External contributions are welcome. Please read this first.

## How to Contribute

1. **Open an issue before writing code.** Describe the bug or feature. This avoids duplicate work and lets us discuss the right approach.
2. **Fork the repo and create a branch** from `main`. Branch names: `fix/<thing>`, `feat/<thing>`, `ci/<thing>`.
3. **Write your changes.** See the development setup below.
4. **Open a pull request** against `main`. Fill in the PR template: what changed, why, and how you tested it.

## Development Setup

### Discord roadie

```bash
npm install
# reference stacks/compose.prod.yml for required env vars
# create a local .env with your Discord token + channel IDs
node bot.mjs
```

Run the smoke test with vitest:

```bash
npx vitest run
```

Verify behavioral changes by running against a test channel manually.

### sidvicious-search Worker

```bash
cd search-worker
npm install
npm run typecheck    # must pass before any PR
npm run dev          # local wrangler dev server
npm run deploy       # deploy to Cloudflare
```

**`npm run typecheck` is the CI gate.** TypeScript errors are not caught by `wrangler dev`, so always run it before pushing.

## Code Style

- **No em-dashes (U+2014) or en-dashes (U+2013).** Use commas, semicolons, or parentheses instead.
- Minimal dependencies. The roadie uses only `discord.js` and `@anthropic-ai/sdk`. Do not add framework dependencies.
- No build step (`bot.mjs` is plain ESM, runs directly with `node`).
- Secrets never in source. All runtime config via environment variables.

## Conventional Commits

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
fix(scope): short description of what was fixed
feat(scope): short description of what was added
ci(scope): CI or deployment changes
docs: documentation only
chore: dependency updates, housekeeping
```

## What We're Looking For

Good contributions:
- Bug fixes with a clear reproduction case
- New image model entries in the `IMAGE_MODELS` catalog (alias + full ID + label)
- Improvements to the `SYSTEM_PROMPT` that fit the punk rock personality
- Additional search tool integrations in the `sidvicious-search` Worker
- Documentation improvements

Less likely to merge:
- Large refactors without prior discussion
- New runtime dependencies
- Features that duplicate existing commands or Claude's autonomous capabilities
- Changes that break the ollama fallback path

## Licensing

By contributing, you agree that your contributions are licensed under AGPL-3.0, the same license as this project. See [LICENSE](LICENSE).

## Sign your work (Developer Certificate of Origin)

Sign off every commit with `git commit -s`. That appends a `Signed-off-by:` line certifying the
[Developer Certificate of Origin](https://developercertificate.org/) (DCO): a lightweight,
per-commit affirmation that you wrote the patch or otherwise have the right to submit it under the
project's license. We use the DCO instead of a CLA. The name and email must be real and match the
commit author; unsigned commits may be asked to amend with `git commit --amend -s` (or
`git rebase --signoff` for a series) before merge.

## Merging

- `main` merges through a GitHub merge queue (squash). When your PR is approved and green,
  use "Merge when ready" (add it to the queue).
- Do not rebase or update an approved PR just to bring it up to date. The queue tests it on
  the latest `main`.
- The required checks (`ci` and `coverage`) run twice: on the PR, and on the queue's merge
  group. If a merge group fails, it leaves the queue and `main` does not change.
- The required checks also include `codeql-gate / gate`, which reads the CodeQL analysis of the exact commit being merged (the pull request merge commit, or the merge queue group commit).
- An approval is required at the PR's head. A push after approval needs a new approval.
