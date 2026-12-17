# Shared check runners: design

## Why

Agents push code to many repos. Kody reviews the diff, but nothing actually installs, builds and tests that code. The goal is a second check that does, and that tells the owner in Slack when something breaks.

The first attempt failed because `runs-on: self-hosted` pointed at a runner on the owner's PC that was stopped and unregistered. Jobs queued for 24 hours and were then cancelled.

## Decisions (owner's)

- **Failures tell, they don't block.** No branch protection or required checks.
- **`JadedLegend/Runners` becomes public**, so both public and private repos can call one shared workflow. GitHub only lets public repos call reusable workflows that live in public repos.

## Approaches considered

1. **GitHub-hosted runners with one shared reusable workflow (chosen).** Runners are throwaway and free for public repos. There's one place to update.
2. **Self-hosted runner on the owner's PC.** Rejected: it runs agent-written code and install scripts on the owner's machine, and on public repos it runs fork PR code too. It is also what failed last time.
3. **A full copy of the workflow in each repo.** Rejected: there would be N copies to keep in sync.

The org (`Cryptic-Syndicate`) isn't needed: all repos are on the personal account. Moving them there is a separate, optional decision.

## Design

**`JadedLegend/Runners/.github/workflows/check.yml`**, a `workflow_call` reusable workflow. It runs only what a repo already defines and never invents rules the repo doesn't have. It has four jobs, each a separately named check:

| Job | Runs when | What it does |
|---|---|---|
| `node` | `package.json` in `node-dir` | Picks npm, pnpm or yarn from the lockfile. Installs, then runs whichever of `typecheck`/`check`, `lint`, `test` and `build` the scripts define. It skips npm's placeholder test script. |
| `python` | `requirements.txt` or `pyproject.toml` in `python-dir` | Installs, byte-compiles everything (a syntax check), runs `ruff` if the repo configures it, and runs `pytest` if there are tests. |
| `secrets` | always | Runs `gitleaks` over the checked-out files with `--redact`, so secrets never print in logs, which are public on public repos. |
| `audit` | when node or python is present | `npm`/`pnpm audit` at high severity, and `pip-audit`. |

The inputs have sensible defaults: `node-dir`, `python-dir`, `node-version` (22), `python-version` (3.12), `apt-packages` and `pip-extra`.

**`templates/check.yml`** is the caller each repo copies to `.github/workflows/check.yml`. It runs on `pull_request`, on pushes to `main` and on `workflow_dispatch`, with `permissions: contents: read` and concurrency that cancels superseded runs. It calls `JadedLegend/Runners/.github/workflows/check.yml@main`.

**Slack**: the GitHub app for Slack, with no secrets to handle. The owner installs it and runs, in a channel like `#ci`:
`/github subscribe JadedLegend/<repo> workflows:{name:"Check" event:"pull_request","push" branch:"main"}`.
It posts each run and updates it to pass/fail. It has no failure-only filter. If that proves too noisy, a later upgrade is a failure-only webhook step.

## Pilot

- **Coherent-Cabal** (private, pnpm): replace the stuck self-hosted `check.yml` with the caller.
- **ParadoxTrader** (public, Python + `frontend/` Node): add the caller with `node-dir: frontend`, `apt-packages: poppler-utils` and `pip-extra: httpx`. Its existing `tests.yml` stays until the owner chooses to drop it.

Both go in as PRs. The owner merges.

## Non-goals

- Blocking merges, or AI review (Kody already does review).
- Self-hosted runners, or moving repos into the org.
- Fixing existing failures the new checks surface. They get reported, not fixed.

## Left to the builder

The exact lint and audit command flags, the gitleaks version pin, and the README wording.
