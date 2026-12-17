# Shared Check Runners Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One reusable GitHub Actions workflow in `JadedLegend/Runners` that any of the owner's repos can call to install, type-check, lint, test, build, scan for secrets and audit dependencies.

**Architecture:** A `workflow_call` workflow (`.github/workflows/check.yml`) with four independent jobs: `node`, `python`, `secrets` and `audit`. Each job detects whether it applies and skips cleanly if not. The repo tests itself: `self-test.yml` calls `check.yml` against small fixture projects. Repos opt in by copying `templates/check.yml`.

**Tech Stack:** GitHub Actions on `ubuntu-24.04`, `actions/checkout@v4`, `actions/setup-node@v4`, `actions/setup-python@v5`, `pnpm/action-setup@v4`, the gitleaks release binary, and `pip-audit`.

**Spec:** `docs/superpowers/specs/2026-12-16-shared-check-runners-design.md`

## Global Constraints

- Runners: GitHub-hosted only, `runs-on: ubuntu-24.04`. Never `self-hosted`.
- Defaults: `node-version` 22, `python-version` "3.12".
- Run only what the repo defines. A missing script, tests or ruff config means that step is skipped, not failed.
- Secrets output is always redacted (`--redact`). Logs are public on public repos.
- Caller permissions: `contents: read` only. No secrets passed.
- Failures report only. No branch protection or required checks.
- Callers reference `JadedLegend/Runners/.github/workflows/check.yml@main`. For the pilot test only, they reference the feature branch.

## Review Focus

1. **A repo with no Node or Python code** (for example the HTML-only CrypticPrompt): `node`/`python`/`audit` skip and `secrets` runs, so the run is green. Covered by fixture `tests/fixtures/empty` in Task 1.
2. **`package.json` with npm's placeholder test** (`echo "Error: no test specified" && exit 1`): skipped, not failed. Covered by fixture `node-npm` in Task 1.
3. **`package.json` without a lockfile**: uses `npm install`, not `npm ci`. Covered by fixture `node-nolock`.
4. **Project in a subfolder** (ParadoxTrader `frontend/`): every command and the cache path honor `node-dir`. Covered by all fixtures, which live in subfolders.
5. **A committed secret**: gitleaks fails and the secret text never appears in the log. Covered by the `secrets-detects` job in Task 4. That job writes the fake key at runtime, so the repo's own scan stays clean.

---

### Task 1: Fixtures and self-test harness

**Files:**
- Create: `tests/fixtures/node-npm/package.json` (scripts `typecheck`, `lint` and `build` each `node -e "process.exit(0)"`, plus the placeholder `test`), with a `package-lock.json` from `npm install --package-lock-only`
- Create: `tests/fixtures/node-nolock/package.json` (script `test`: `node -e "process.exit(0)"`, no lockfile)
- Create: `tests/fixtures/node-pnpm/package.json` (`packageManager: pnpm@10.4.1`, script `check`), with a `pnpm-lock.yaml` from `npx pnpm@10.4.1 install --lockfile-only`
- Create: `tests/fixtures/python/requirements.txt` (empty), `tests/fixtures/python/app.py` and `tests/fixtures/python/tests/test_app.py` (one passing assert)
- Create: `tests/fixtures/empty/.gitkeep`
- Create: `.github/workflows/self-test.yml`

**Interfaces:**
- Produces: `self-test.yml` runs on `pull_request`, on `push` to `main` and on `workflow_dispatch`. It has one job per fixture, each `uses: ./.github/workflows/check.yml` with `node-dir` and `python-dir` set to that fixture's path.

- [ ] **Step 1:** Write the fixtures and `self-test.yml`.
- [ ] **Step 2:** Commit. There is nothing to run locally. The harness fails on GitHub until Task 2 adds `check.yml`.

### Task 2: `check.yml`, inputs and `node` job

**Files:** Create `.github/workflows/check.yml`

**Interfaces:**
- Produces: `on.workflow_call.inputs`, all `type: string`: `node-dir` (default `.`), `python-dir` (default `.`), `node-version` (default `22`), `python-version` (default `3.12`), `apt-packages` (default `""`), `pip-extra` (default `""`). Job ids are `node`, `python`, `secrets` and `audit`.
- `node` job: `working-directory: ${{ inputs.node-dir }}`. A detect step sets outputs `present` (package.json exists) and `pm` (`pnpm` if `pnpm-lock.yaml`, `yarn` if `yarn.lock`, else `npm`) and `lock` (true or false). The remaining steps run only if `present`.
- pnpm setup: use `pnpm/action-setup@v4` with no version when `package.json` has `packageManager`, otherwise `version: 10`.
- Install: `npm ci` if npm has a lock, `npm install` if not. pnpm uses `--frozen-lockfile` and yarn uses `--frozen-lockfile`.
- Scripts run in order, each only if defined: `typecheck`, else `check`; then `lint`; then `test` (skipped if it contains `no test specified`); then `build`.

- [ ] **Step 1:** Implement inputs and the `node` job. Leave `python`, `secrets` and `audit` out for now.
- [ ] **Step 2:** Commit.

### Task 3: `python` job

**Files:** Modify `.github/workflows/check.yml`

- `working-directory: ${{ inputs.python-dir }}`. It is present if `requirements.txt` or `pyproject.toml` exists.
- Steps:
  - Install `apt-packages` if non-empty.
  - `setup-python` with pip cache. The dependency path is `requirements.txt` if it exists, else `pyproject.toml`.
  - `pip install -r requirements.txt`, or `pip install .` for pyproject-only. Then install `pytest` plus `pip-extra`.
  - `python -m compileall -q .` excluding `.venv` and `node_modules`.
  - Run `ruff check .` (via `pipx run ruff`) only if `ruff.toml`, `.ruff.toml` or `[tool.ruff]` in `pyproject.toml` exists.
  - Run `python -m pytest -q -p no:cacheprovider` only if a `tests/` folder or a `test_*.py` file exists.

- [ ] **Step 1:** Implement.
- [ ] **Step 2:** Commit.

### Task 4: `secrets` and `audit` jobs

**Files:** Modify `.github/workflows/check.yml` and `.github/workflows/self-test.yml`

- `secrets`: download the pinned gitleaks release tarball (v8.x linux_x64) from `github.com/gitleaks/gitleaks/releases` and verify its checksum from that release's `checksums.txt`. Then run `gitleaks dir . --redact --no-banner --exit-code 1`, always from the repo root.
- `audit`: runs `npm audit --audit-level=high` (or `pnpm audit --audit-level high`) in `node-dir` if Node is present. It runs `pipx run pip-audit -r requirements.txt` in `python-dir` if that file exists. Node audit runs only for npm/pnpm; yarn is skipped with a notice.
- `self-test.yml` gets a `secrets-detects` job. It writes `AKIA` + 16 uppercase chars into `$RUNNER_TEMP/leak/key.txt`, then runs the same gitleaks command there and asserts exit code 1. It also asserts the log file has no `AKIA` line, using `--report-path` and grep.

- [ ] **Step 1:** Implement both jobs and the self-test job.
- [ ] **Step 2:** Commit.

### Task 5: Caller template and README

**Files:** Create `templates/check.yml` and `README.md`

- Template: `name: Check`. Triggers are `pull_request`, `push` with `branches: [main]` and `workflow_dispatch`. It sets `permissions: contents: read` and `concurrency: { group: check-${{ github.ref }}, cancel-in-progress: true }`. It has one job, `check`, that `uses:` the `@main` reference, with commented `with:` examples.
- README: what it checks, how to add a repo (copy the template), the inputs table, the Slack setup (install the GitHub app, `/invite @GitHub`, the subscribe command from the spec) and how to remove the old self-hosted runner service.

- [ ] **Step 1:** Write both.
- [ ] **Step 2:** Commit.

### Task 6: Publish and verify the self-test

- [ ] **Step 1:** `gh repo edit JadedLegend/Runners --visibility public --accept-visibility-change-consequences` (owner approved).
- [ ] **Step 2:** Push the branch and open a PR to `main`.
- [ ] **Step 3:** Watch the self-test with `gh run watch`. Expected: every fixture job is green; for `empty`, the node/python/audit steps are skipped; `secrets-detects` is green.

### Task 7: Pilot PRs

- [ ] **Step 1:** In Coherent-Cabal, on branch `ci/shared-check`, replace `.github/workflows/check.yml` with the template, referencing the feature branch. Open a PR.
- [ ] **Step 2:** In ParadoxTrader, on branch `ci/shared-check`, add `.github/workflows/check.yml` from the template with `node-dir: frontend`, `apt-packages: poppler-utils` and `pip-extra: httpx`, referencing the feature branch. Open a PR.
- [ ] **Step 3:** Watch both runs. A failure from the repo's own code is a real finding to report, not something to fix. A failure from the workflow itself gets fixed in Runners, then re-run.
- [ ] **Step 4:** Switch both callers to `@main` and push. Tell the owner the merge order: Runners PR first, then the pilots.
