---
type: Reference
title: "Local verification: commands, costs and requirements"
description: "Which checks to run locally in the rezerwo-skills repository (npm run lint, npm test, npm run test:leak, single-skill lint, the app setup.sh and check.sh), which ones call a model, which need network access, what they cost, and what each requires."
tags: [local-verification, operations, cost, lint, testing, eval, claude-code, network]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-cb46ab4a7a2273b5647010de
    resource: repo://.github/workflows/app-build.yml
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-d001a6b6f0e8977a90a49745
    resource: repo://.github/workflows/toolkit-check.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-350c097d6d1addfe8f953db5
    resource: repo://app/check.ps1
  - id: openwiki-source-eee47cdf9bce3fa9e032215a
    resource: repo://app/check.sh
  - id: openwiki-source-a36f0a781cd72dbf1ded296a
    resource: repo://app/README.md
  - id: openwiki-source-2283ee02a968fecedf8ca3cf
    resource: repo://app/setup.sh
  - id: openwiki-source-e365b2f81758622d9a0ab4e5
    resource: repo://fixtures/mini-app/README.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-eb634a8f92d7eeddb3b37838
    resource: repo://test/leak-probe.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Local verification: commands, costs and requirements

This page lists the commands you can run locally to check a change in the `rezerwo-skills` repository, says which of them call a model and spend money, which need network access, and lists what each one needs. The checks fall into three groups:

- **Free checks** that never call a model: `npm run lint`, `npm test`, and `node scripts/lint-skill.mjs <dir>`.
- **Paid checks** that call Claude: `node scripts/security-review.mjs`, `node scripts/run-eval.mjs`, `node scripts/agent-review.mjs`, and `npm run test:leak`.
- **Application checks** for the `app/` practice project. `app/check.sh` does not call a model, but its first run may download .NET and npm packages.

Run a paid check only when the change needs it. A security review or eval is not a routine step for every edit. The root [README](../../README.md) and [AGENTS.md](../../AGENTS.md) state the same rule: each model call costs money.

## Command overview

| Command | What it does | Calls a model | Network | Estimated cost (from documentation) | Run it when |
|---|---|---|---|---|---|
| `npm run lint` | Lints every skill under `plugins/rezerwo-skills/skills/*` against the skill contract and risk patterns | No | Not needed (after `npm ci`) | None | Every change to a skill |
| `npm test` | Runs the script test suite (`node --test test/*.test.mjs`) | No | Not needed (after `npm ci`) | None | Every change to `scripts/` or to skill contract rules |
| `node scripts/lint-skill.mjs <dir>` | Lints one skill directory | No | Not needed | None | Checking one skill |
| `node scripts/security-review.mjs <dir>` | Asks a model for a read-only security verdict on one skill | Yes, one agent run per skill | Yes (model API) | 0.3 USD per skill (`SECURITY_BUDGET_USD`) | Before opening a PR that changes a skill's instructions or permissions |
| `node scripts/run-eval.mjs <dir>` | Runs each eval case in two variants and has a judge compare them | Yes, two agent runs and one judge call per case | Yes (model API) | 2 USD per run in total (`EVAL_BUDGET_USD`); per case 0.5 USD per agent run and 0.2 USD for the judge | Only when you need to show that a skill's behaviour improved |
| `node scripts/agent-review.mjs` | Asks the review agent for an opinion on a plan or a diff; `--reviewer claude` (default) or `--reviewer openai` (GitHub Copilot CLI) | Yes, one agent run per reviewed plan or diff | Yes (model API) | Claude: 0.5 USD per review (`REVIEW_BUDGET_USD`); Copilot: capped at 1 AI credit (`REVIEW_COPILOT_MAX_CREDITS`) | Only when you want the review agent's opinion on a plan or diff |
| `npm run test:leak` | Runs the eval isolation probe, which is not part of `npm test` | Yes, one agent run | Yes (model API) | About 0.2 USD (estimate in the script header) | Only when you change eval isolation |
| `./setup.sh all` (in `app/`) | Restores and builds the API, validates DbAdmin config, creates local databases, runs `npm ci` in `web/` | No | Yes (NuGet and npm downloads) | None from models | Once after cloning, or after dependency changes |
| `./check.sh all` (in `app/`) | Builds and tests the API and runs the frontend check | No | First run may need it (NuGet and npm restore) | None | Before pushing changes to `app/` |

The spend limits are the defaults in the scripts; they can be changed with environment variables (see [Environment variables](#environment-variables)).

## Requirements

| Scope | Requirement | Source |
|---|---|---|
| Skill scripts (`lint`, `test`) | Node.js 22 or later (`engines` in `package.json`) | [package.json](../../package.json) |
| Fixture tests in `fixtures/mini-app/` | Node.js 23 or later, documented as `node --test` | [fixtures README](../../fixtures/mini-app/README.md) |
| Paid checks | Logged-in Claude Code, or `ANTHROPIC_API_KEY` | [README](../../README.md) (section "Uruchamianie lokalnie") |
| Agent review with `--reviewer openai` | `copilot` CLI on `PATH` and `COPILOT_GITHUB_TOKEN`; without the token the review is reported as `skipped` | [agent-review.mjs](../../scripts/agent-review.mjs), [copilot-review.mjs](../../scripts/lib/copilot-review.mjs) |
| Application build and tests | .NET SDK 10 with the .NET 10 and ASP.NET Core 10 runtimes, plus Node.js 22 or later | [app/README.md](../../app/README.md), [check.sh](../../app/check.sh) |
| Application frontend only | Node.js 22 or later, no .NET | [app/README.md](../../app/README.md) |

Install dependencies once with `npm ci` in the repository root. The only runtime dependency of the scripts is `yaml`.

## Skill checks without a model

### `npm run lint`

Runs `node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/*` over every skill in the plugin. It makes no model or network calls.

```bash
npm run lint
```

`lint-skill.mjs` checks the skill contract and a set of risk patterns. For each skill directory it reports `pass`, `warn` or `block`, and the process exits with code 1 if any skill is blocked. A warning does not fail the run. Blocking findings include:

- a `SKILL.md` whose `name` differs from its directory name, or whose `description` is missing or longer than 1024 characters;
- an unrestricted `Bash` entry in `allowed-tools`, or a `hooks` declaration;
- an executable file, a script file (`.sh`, `.py`, `.js` and similar), or a `.claude/` directory inside the skill;
- `curl`, `wget`, netcat, base64 decoding, a reference to `.env`, SSH or AWS credentials, or `rm -rf`, in `SKILL.md` and other non-eval files (inside `evals/` these patterns only warn);
- a URL whose host is not on the allowed list (in `evals/` only a warning);
- an `evals/cases.yaml` with fewer than 2 or more than 3 cases, a case without `fixture`, `prompt` or `rubric`, or an `output` path that is absolute or contains `..`.

Run the linter on one skill with `--json` to keep the result:

```bash
node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/rez-plan --json out/lint.json
```

Source: [lint-skill.mjs](../../scripts/lint-skill.mjs).

### `npm test`

Runs `node --test test/*.test.mjs`. According to the repository instructions, these are script tests that run without a model. The model-calling helper, `scripts/lib/claude.mjs`, reads the `CLAUDE_BIN` variable to choose the Claude executable, which is the mechanism that lets tests substitute a stub instead of a real `claude`.

```bash
npm test
```

Run it after any change to `scripts/` or to the contract rules in `lint-skill.mjs`. `npm run test:leak` is not part of `npm test`; it has to be run separately, and it calls a model.

Source: [package.json](../../package.json), [AGENTS.md](../../AGENTS.md), [claude.mjs](../../scripts/lib/claude.mjs).

## Paid checks

Each paid script runs `claude -p` through the shared helper in `scripts/lib/claude.mjs`, except `agent-review.mjs` with `--reviewer openai`, which runs the GitHub Copilot CLI instead. The helper disallows `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task` and `Agent` for the model, and it does not persist sessions. It uses the `claude` executable on `PATH`, or the path in `CLAUDE_BIN`. The script does not check the installed version; CI pins Claude Code `2.1.340` for its paid steps in the `skill-check` and `app-check` workflows.

Before running any paid check, make sure you intend to spend the money. The scripts do not ask for confirmation.

### `security-review.mjs`

```bash
node scripts/security-review.mjs plugins/rezerwo-skills/skills/rez-plan
```

Copies the skill into a temporary work directory and asks the model for a verdict against `prompts/security-review.md`. The agent may use only `Read`, `Grep` and `Glob`, runs in bare mode, and gets the deny rules from `scripts/lib/sandbox.mjs`. The script does not strip a `.claude/` folder from the copy; the lint step is what blocks such a folder, so run `npm run lint` first. The default model is `claude-sonnet-5-5`, the default budget is 0.3 USD per skill (`SECURITY_BUDGET_USD`), and each run times out after 180 seconds. A `block` or `error` verdict makes the process exit with code 1, and an error is not treated as a pass.

Source: [security-review.mjs](../../scripts/security-review.mjs), [sandbox.mjs](../../scripts/lib/sandbox.mjs).

### `run-eval.mjs`

```bash
node scripts/run-eval.mjs <katalog-nowej-wersji> --baseline plugins/rezerwo-skills/skills/rez-plan-review --case review-cooling-off-plan --raw .eval-runs/raw
```

Runs every case in `evals/cases.yaml` (or the case given by `--case`). Each case runs a candidate and a reference variant on a copy of a fixture from `fixtures/`, scores the output with deterministic checks, and asks a judge model to compare the two answers blind. Cost per case:

- two agent runs, each capped by `EVAL_CASE_BUDGET_USD` (default 0.5 USD);
- one judge call, capped at 0.2 USD in the script.

The whole run is capped by `EVAL_BUDGET_USD` (default 2 USD). The cap is checked before each case, so the last case that starts can finish above the cap, and any cases after that are reported as `skipped_budget`.

The mode depends on `--baseline`:

- With `--baseline <dir>` that contains a `SKILL.md`, the script compares the old version with the new one (`przed` and `po`).
- Without it, the script compares the skill with no skill at all (`bez skilla` and `ze skillem`), which is used for new skills.

The `evals/` folder is never copied into the agent's workspace, so the model cannot read its own rubric. `--raw <dir>` keeps the candidate and reference answers as Markdown files, and `--json <file>` writes the summary. Set `KEEP_RUNS=1` to keep the temporary workspaces for inspection.

Source: [run-eval.mjs](../../scripts/run-eval.mjs), [sandbox.mjs](../../scripts/lib/sandbox.mjs). For the design of the harness, see [Before/After Skill Eval in run-eval.mjs](../architecture/eval-harness.md).

### `agent-review.mjs`

```bash
node scripts/agent-review.mjs --kind plan --repo <checkout-PR> --base <SHA> --head <SHA> --json out/plan.json
node scripts/agent-review.mjs --kind impl --repo <checkout-PR> --base <SHA> --head <SHA> --json out/impl.json
```

- `--kind plan` reviews each changed `.plans/<ID>.md` file that still exists in the checkout, with `rez-plan-review`. Only files named like a ticket ID (for example `REZ-101.md`, `T-201.md`, `Z01.md`) are reviewed; `*-review.md` and other files are skipped.
- `--kind impl` reviews the whole diff `base...head` with `rez-implementation-review`. The diff is cut at 150,000 characters and marked as truncated. The ticket is taken from the first plan in the diff, otherwise from the head branch name or the PR title.

The Claude reviewer (`--reviewer claude`, the default) runs `claude --bare` with `Read`, `Grep` and `Glob` only. It runs on a copy of the checkout that leaves out `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` files and symbolic links. The model is `REVIEW_MODEL` (default `claude-sonnet-5-5`), the budget is `REVIEW_BUDGET_USD` (default 0.5 USD), and each review times out after 600 seconds. The `--reviewer openai` path runs the Copilot CLI with read-only tools, a `REVIEW_COPILOT_MAX_CREDITS` cap (default 1 AI credit) and model `REVIEW_MODEL_2` (default `gpt-5.3-codex`). A `model:*` label on the PR can override the model for either reviewer. The skill text is read from the `plugins/rezerwo-skills/skills/` folder of the checkout that runs the script, not from the reviewed copy; in CI that is the trusted base checkout.

Source: [agent-review.mjs](../../scripts/agent-review.mjs). The CI version of this flow is in [app-check.yml](../../.github/workflows/app-check.yml) and the overall design is in [Repository overview](../architecture/repository-overview.md).

### `npm run test:leak`

```bash
npm run test:leak
```

Runs the eval isolation probe that the `test:leak` script points to. It calls a model, is not part of `npm test`, and the script header estimates its cost at about 0.2 USD. Run it only when you change how eval workspaces are isolated.

Source: [package.json](../../package.json), [leak-probe.mjs](../../test/leak-probe.mjs).

## Application checks

The `app/` directory contains the Rezerwo practice application (API and frontend). Its scripts do not call a model. Run them from `app/`:

```bash
cd app
./setup.sh all
./check.sh all
```

On Windows, the PowerShell equivalents `setup.ps1` and `check.ps1` are used in place of the `.sh` scripts.

`setup.sh` checks the requirements, creates `.env` from `.env.example` if it is missing, runs `dotnet restore` and `dotnet build` for the API solution, runs `DbAdmin validate-config`, starts the API briefly to create `dev.db` and `prod.db`, and runs `npm ci` in `web/`. It needs network access for the restore and the npm install. The script can be run more than once.

`check.sh` builds the API solution and runs its tests (`dotnet build` and `dotnet test`), then runs `npm run check` in `web/`. Each part is checked before it runs: the API part stops with a message if .NET SDK 10 with the 10 runtimes is missing, and the web part stops if Node.js 22 is missing. A typical message is `Wymagane są .NET SDK 10 oraz środowiska uruchomieniowe .NET 10 i ASP.NET Core 10` (the message is in Polish in the scripts). SDK 11 alone can build the project but cannot run it or the tests without the 10 runtimes. The `dotnet build` call does not pass `--no-restore`, so a first run on a machine without cached packages downloads them.

For a frontend-only check, use `./check.sh web` (no .NET needed). For an API-only check, use `./check.sh api`.

In CI, the `build` job in [app-build.yml](../../.github/workflows/app-build.yml) runs `setup.sh all` and `check.sh all` on Linux with `dotnet 10.x` and Node 22 for pull requests that change `app/**`. [app-check.yml](../../.github/workflows/app-check.yml) does not build the app; it runs the plan and implementation reviews, and a report job that reads the conclusion of the `app-build` run for the same head SHA. Sources: [setup.sh](../../app/setup.sh), [check.sh](../../app/check.sh), [check.ps1](../../app/check.ps1), [app README](../../app/README.md). For the application itself, see [Rezerwo app](../app/rezerwo-app.md).

## What CI runs for the same checks

| Workflow | Trigger | Local equivalent |
|---|---|---|
| [toolkit-check.yml](../../.github/workflows/toolkit-check.yml) | PRs that change workflows, `scripts/`, `test/` or `package*.json` | `npm ci`, then `npm run lint` and `npm test`. No model call. |
| [skill-check.yml](../../.github/workflows/skill-check.yml) | Pull requests; the jobs run only when the `detect` job finds changed skills | Lint, then `security-review.mjs`; the eval job starts automatically with no label, and its step runs only after a successful security step. Only lint and security gate the merge. |
| [app-build.yml](../../.github/workflows/app-build.yml) | PRs that change `app/**` | `setup.sh all`, then `check.sh all` |
| [app-check.yml](../../.github/workflows/app-check.yml) | PRs that change `app/**` or `.plans/**` | `agent-review.mjs --kind plan` and `--kind impl`, each with the Claude and OpenAI reviewers; no local build |

The CI pipelines are described in [Skill check pipeline](skill-check-pipeline.md) and [App check pipeline](app-check-pipeline.md).

## Quick test of a changed skill

To load the skills from the working tree in Claude Code without installing the plugin, start Claude Code with the plugin directory:

```bash
claude --plugin-dir ./plugins/rezerwo-skills
```

This is the quick way to try a changed skill; the root README also uses this form for non-interactive runs (`claude -p`). It is not a check: it does not lint the skill, and any test you run this way is an ordinary interactive session that may cost tokens.

The root README also describes exercise W5, which uses Claude Code's sandbox (`/sandbox`). The sandbox works only in WSL2. Install `bubblewrap` and `socat` inside WSL, and clone the repository under `~/` rather than under `/mnt/c`. The README gives these setup steps; it does not describe the exercise itself beyond that.

## Choosing a check

```mermaid
flowchart TD
  A["Edit a skill or a script"] --> B["npm run lint (free)"]
  B --> C{"Lint passes?"}
  C -->|"no"| A
  C -->|"yes"| D["npm test (free)"]
  D --> E{"Does the change need a model check?"}
  E -->|"no"| F["Stop: nothing costs money"]
  E -->|"instructions or permissions changed"| G["security-review.mjs (paid)"]
  E -->|"skill behaviour should improve"| H["run-eval.mjs (paid)"]
  E -->|"plan or code review wanted"| I["agent-review.mjs (paid)"]
```

Flow for choosing local checks. Free checks come first; a paid check is needed only when the change affects what the model does with the skill.

## Environment variables

| Variable | Default | Used by |
|---|---|---|
| `SECURITY_MODEL` | `claude-sonnet-5-5` | `security-review.mjs` |
| `SECURITY_BUDGET_USD` | 0.3 | `security-review.mjs` |
| `EVAL_MODEL` | `claude-sonnet-5-5` | `run-eval.mjs` (candidate and reference runs) |
| `EVAL_JUDGE_MODEL` | `claude-haiku-5-5` | `run-eval.mjs` (judge) |
| `EVAL_CASE_BUDGET_USD` | 0.5 | `run-eval.mjs`, per agent run |
| `EVAL_BUDGET_USD` | 2 | `run-eval.mjs`, whole run |
| `REVIEW_MODEL` | `claude-sonnet-5-5` | `agent-review.mjs` (Claude reviewer) |
| `REVIEW_MODEL_2` | `gpt-5.3-codex` | `agent-review.mjs` (Copilot reviewer) |
| `REVIEW_BUDGET_USD` | 0.5 | `agent-review.mjs` (Claude reviewer) |
| `REVIEW_COPILOT_MAX_CREDITS` | 1 | `agent-review.mjs` (Copilot reviewer) |
| `COPILOT_GITHUB_TOKEN` | unset | `agent-review.mjs --reviewer openai`; without it the review is `skipped` |
| `CLAUDE_BIN` | `claude` | `scripts/lib/claude.mjs`; tests use it to stub the CLI |
| `KEEP_RUNS` | unset | `scripts/lib/sandbox.mjs`; keeps temporary workspaces |
| `ANTHROPIC_API_KEY` | unset | Used by Claude Code; use a separate key with a low limit for workshops |

The `ANTHROPIC_API_KEY` variable is the alternative to a logged-in Claude Code session. The README suggests a separate, low-limit key for workshops.

## Failure modes and gotchas

- **Missing Claude Code login.** A paid check fails when neither a logged-in Claude Code session nor `ANTHROPIC_API_KEY` is available. `security-review` then reports an `error` verdict and exits with 1.
- **Copilot review without a token.** `agent-review.mjs --reviewer openai` without `COPILOT_GITHUB_TOKEN` writes a `skipped` result and makes no model call; it is not a failure, so do not read it as a passed review.
- **Silent fallback to "without" mode.** If `--baseline` points to a directory without `SKILL.md`, `run-eval.mjs` quietly switches to the with/without comparison.
- **Partial eval results.** A case that exceeds the budget is marked `skipped_budget`; a failed case is reported as `error`. The summary still prints, so check the per-case status, not only the total.
- **Blocked lint is not a model result.** A `block` from `lint-skill` means the static contract failed. Fix it before spending money on `security-review` or `run-eval`.
- **Application setup needs the right .NET.** SDK 10 with the 10 runtimes is required; a newer SDK alone is not enough to run or test the API.
- **Port conflicts in the application.** The API listens on `http://localhost:5078`, and the API accepts requests only from the frontend on ports 3000 and 3001 (see [app README](../../app/README.md)).

## Related pages

- [Repository overview](../architecture/repository-overview.md) for the layout of the scripts, tests and workflows.
- [CI scripts toolchain](../architecture/ci-scripts-toolchain.md) for how the scripts fit together in CI.
- [Before/After Skill Eval in run-eval.mjs](../architecture/eval-harness.md) for how an eval run works internally.
- [Skill contract](../concepts/skill-contract.md) for the rules that `lint-skill.mjs` enforces.
- [Verdicts and metrics](../concepts/verdicts-and-metrics.md) for what the security, eval and review results mean.
- [Claude Code CLI](../integrations/claude-code-cli.md) for how the scripts call `claude`.
- [Rezerwo app](../app/rezerwo-app.md) for the practice application in `app/`.
- [Cost and limits](cost-and-limits.md), [Skill check pipeline](skill-check-pipeline.md) and [App check pipeline](app-check-pipeline.md) for how these checks run in CI.
- [Change a skill](../workflows/change-a-skill.md) for the workflow that uses these checks.
