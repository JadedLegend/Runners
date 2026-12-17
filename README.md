# Runners

This repo holds one shared check that any of my repos can run on GitHub's machines, on every pull request and every push to `main`. It catches agent-written code that doesn't install, build or pass its tests, and keys that got committed by mistake.

A failure doesn't block merging. It shows up as a red check on the pull request and in Slack.

## What it checks

Each item is a separate check, so you can see at a glance which one failed. It only runs what a repo already has: if there's no lint script or no tests folder, that step is skipped, not failed.

| Check | Runs when the repo has | What it does |
|---|---|---|
| **Node** | `package.json` | Installs with npm, pnpm or yarn (whichever lockfile is there). Then runs the `typecheck` (or `check`), `lint`, `test` and `build` scripts, if they exist. |
| **Python** | `requirements.txt` or `pyproject.toml` | Installs and checks every file for syntax errors. Runs `ruff` if the repo configures it, and `pytest` if there are tests. |
| **Secrets scan** | always | Runs gitleaks over every file. A found key is shown by file and line, never printed. |
| **Dependency audit** | a lockfile or `requirements.txt` | Reports packages with known high or critical vulnerabilities. |

## Add a repo

1. Copy [`templates/check.yml`](templates/check.yml) to `.github/workflows/check.yml` in that repo.
2. If the code lives in a subfolder (like `frontend/`), uncomment `with:` and set `node-dir` or `python-dir`.
3. Commit it on a branch and open a pull request. The checks run straight away.

| Setting | Default | Use it when |
|---|---|---|
| `node-dir` | repo root | `package.json` lives in a subfolder |
| `python-dir` | repo root | `requirements.txt` lives in a subfolder |
| `node-version` | `22` | the project needs another Node version |
| `python-version` | `3.12` | the project needs another Python version |
| `apt-packages` | none | tests need an Ubuntu package (e.g. `poppler-utils`) |
| `pip-extra` | none | tests need a pip package that isn't in requirements (e.g. `httpx`) |
| `pytest-args` | none | pytest should only run some tests (e.g. `tests` to skip an `archive/` folder) |

## When the secrets scan flags something that isn't a secret

Tests sometimes contain fake keys on purpose. The log shows the file and line, with the value hidden. If the value is fake, add a `gitleaks:allow` comment at the end of that line (`# gitleaks:allow` in Python, `// gitleaks:allow` in JS/TS). The scan then skips that line. If it is a real key, rotate it with the provider first, because it's already in the repo's history.

## Get failures in Slack

This uses GitHub's own Slack app, so there are no tokens to set up.

1. In Slack, open **Apps**, search for **GitHub** and add it. Sign in to GitHub when it asks.
2. Make a channel for it, for example `#ci`, and invite the app there: `/invite @GitHub`.
3. In that channel, subscribe each repo:

   ```
   /github subscribe JadedLegend/Coherent-Cabal workflows:{name:"Check" event:"pull_request","push" branch:"main"}
   ```

The app posts one message per run and updates it when the run passes or fails. To stop: `/github unsubscribe JadedLegend/<repo> workflows`.

## How this repo tests itself

[`self-test.yml`](.github/workflows/self-test.yml) runs the shared check against the small projects in `tests/fixtures/`: an npm project, one without a lockfile, a pnpm project, a Python project and an empty folder. It also plants a fake AWS key to prove the secrets scan catches it without printing it. Any change to `check.yml` should go through a pull request so the self-test runs first, because every repo uses `@main`.

## The old runner on the PC

Coherent-Cabal used to point at a self-hosted runner on this PC (the Windows service `actions.runner.Coherent-Cabal.*`). It's stopped and no longer registered with GitHub, so it isn't needed. To remove it, open PowerShell **as administrator** in the runner's install folder and run `.\config.cmd remove`. If that folder is gone, run `sc.exe delete <service name>` instead.
