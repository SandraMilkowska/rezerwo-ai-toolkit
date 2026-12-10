---
type: architecture-overview
title: Repository Overview
description: Map of the rezerwo-skills repository systems (the skills plugin, CI workflows and scripts, prompts and schemas, the app/ practice application), how they connect, who approves changes to each, and which directories are out of scope.
tags: [repository, architecture, skills, ci, ownership, plans, prompts, schemas, code-owners]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-09160a15c85836458c6d2077
    resource: repo://.claude-plugin/marketplace.json
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
  - id: openwiki-source-1307a98427393d045f958ba3
    resource: repo://.github/CODEOWNERS
  - id: openwiki-source-cb46ab4a7a2273b5647010de
    resource: repo://.github/workflows/app-build.yml
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-18652bc88a7327118ebe199f
    resource: repo://.github/workflows/langfuse-pr-closed.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-d001a6b6f0e8977a90a49745
    resource: repo://.github/workflows/toolkit-check.yml
  - id: openwiki-source-3179092312442aa243bfd17c
    resource: repo://.plans/.gitkeep
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-566e993351b4fc9de152907f
    resource: repo://app/AGENTS.md
  - id: openwiki-source-a36f0a781cd72dbf1ded296a
    resource: repo://app/README.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-ff0fc3c16fd4fc3132052fcb
    resource: repo://plugins/rezerwo-skills/.claude-plugin/plugin.json
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-0b57bff0f6f791bc99537cdc
    resource: repo://prompts/judge.md
  - id: openwiki-source-f7ffb1e3ca59664feab330fc
    resource: repo://prompts/security-review.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-bdd61b3c0e6684d623ba06a4
    resource: repo://schemas/judge-verdict.json
  - id: openwiki-source-2bd009b5887553af45204b4d
    resource: repo://schemas/metrics.json
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-0c46795906c98e75e014e395
    resource: repo://schemas/security-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-dbe2b6f2079c698a9f922357
    resource: repo://scripts/openwiki/langfuse-preload.mjs
  - id: openwiki-source-80d079355f2d0d0d52371e1b
    resource: repo://scripts/openwiki/package.json
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
  - id: openwiki-source-6424660703e36ee75d6f59cc
    resource: repo://test/lint.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Repository Overview

This repository is a workshop playground. It holds a shared set of Claude Code skills (the `rezerwo-skills` plugin), the CI that lints, security-reviews and evaluates those skills, the scripts, prompts and JSON schemas behind that CI, a `.plans/` directory for ticket plans and reviews, and a practice application under `app/`. This page maps these systems, shows how they connect, and states who must approve a change to each.

Scope: the skills plugin, the CI workflows and `scripts/`, the plugin and agent configuration, and a short summary of `app/`. The directories `fixtures/`, `demo/`, `node_modules/` and `test/` are out of scope for this wiki and are not described here. The application has its own wiki in [app/openwiki/](../../app/openwiki/); the application summary is in [Rezerwo App](../app/rezerwo-app.md).

## System map

| System | Path | Responsibility | Approval (CODEOWNERS) |
|---|---|---|---|
| Skills plugin | `plugins/rezerwo-skills/skills/` | Eight skills: five `rez-*` skills (the four SDLC steps plus the `rez-delivery` orchestrator) and three helpers (`pr-description`, `tests-from-criteria`, `decision-record`). Each has a `SKILL.md` and `evals/cases.yaml`. | Not listed; the `skill-check` gate applies |
| Plugin registration | `.claude-plugin/marketplace.json`, `plugins/rezerwo-skills/.claude-plugin/plugin.json`, `.claude/settings.json` | Marketplace and plugin manifests; project settings that enable the plugin inside this repository | `.claude/` owned by `@matwiatrzyk @jploskonka` |
| CI workflows | `.github/workflows/` | `skill-check`, `app-check`, `app-build`, `toolkit-check`, `langfuse-pr-closed`, `openwiki` | `.github/` owned by `@matwiatrzyk @jploskonka` |
| Scripts | `scripts/` (Node 22 ESM) | Skill lint and security review, eval, agent review, reports, Langfuse export, eval input preflight | `scripts/` owned by `@matwiatrzyk @jploskonka` |
| Package manifest | `package.json`, `package-lock.json` | Node package for the scripts; ESM, one runtime dependency (`yaml`) | Owned by `@matwiatrzyk @jploskonka` |
| Prompts | `prompts/` | Instructions for the security reviewer, the eval judge and the CI agent reviewer | `prompts/` owned by `@matwiatrzyk @jploskonka` |
| Schemas | `schemas/` | JSON schemas for model verdicts and the metrics artifact | `schemas/` owned by `@matwiatrzyk @jploskonka` |
| Plans | `.plans/` (repository root) | Ticket plans and reviews (`<TICKET>.md`, `<TICKET>-review.md`, `<TICKET>-impl-review.md`); currently only `.gitkeep` | Not listed |
| Practice app | `app/` | Rezerwo application (API and web) used for implementation exercises | `app/.claude/` owned by `@matwiatrzyk @jploskonka`; the rest not listed |
| Wiki | `openwiki/` | Generated OpenWiki pages and `INSTRUCTIONS.md` | Not listed; generated by CI |

The repository-level instructions in [AGENTS.md](../../AGENTS.md) and [CONTRIBUTING.md](../../CONTRIBUTING.md) describe the same layout and team rules. Where this page and those files disagree with the code, the workflows and scripts are authoritative.

## How the systems connect

```mermaid
flowchart TD
  PR["Pull request to main"] --> SC["skill-check"]
  PR --> AC["app-check: app/ or .plans/ changes"]
  PR --> TC["toolkit-check: scripts, workflows, tests, package files"]
  SC --> DET["detect: changed skill directories"]
  DET --> LINT["lint: lint-skill.mjs"]
  DET --> SEC["security: security-review.mjs"]
  SEC --> EVAL["eval: preflight, then run-eval.mjs"]
  LINT --> GATE["gate: pass or fail"]
  SEC --> GATE
  LINT --> REP["report: comment, metrics.json"]
  SEC --> REP
  EVAL --> REP
  REP --> LF["to-langfuse.mjs"]
  AC --> AB["app-build: setup.sh and check.sh, no secrets"]
  AC --> REV["review: agent-review.mjs per kind (plan, impl) and reviewer (claude, openai)"]
  REV --> AR["app-report.mjs comment"]
  AB --> AR
  BASE["scripts, prompts, schemas, review skill bodies from base commit"] --> DET
  BASE --> SEC
  BASE --> EVAL
  BASE --> REV
  MAIN["push to main"] --> OW["openwiki: generate PR or publish Pages"]
```

Caption: `skill-check` handles PRs that change skills, `app-check` handles PRs that change `app/` or `.plans/`, `toolkit-check` tests the CI tooling itself without a model, and `openwiki` runs on pushes to `main`. The checkers take scripts, prompts, schemas and review skill bodies from the base commit; PR content is read as data or is the object under test.

The skills are the content. The scripts, prompts and schemas are the checking machinery. The workflows decide which checks run for a PR and which of them feed the `gate` job.

## Skills plugin

The plugin is registered in two places. [`marketplace.json`](../../.claude-plugin/marketplace.json) points its single plugin entry at `./plugins/rezerwo-skills`. Inside the repository, [`.claude/settings.json`](../../.claude/settings.json) declares a directory marketplace (`source: directory`, `path: "."`) and enables `rezerwo-skills@rezerwo-skills`. Outside this repository the plugin is installed through `/plugin marketplace add`, as described in the root README.

Each skill is a directory with `SKILL.md` and `evals/cases.yaml`. The static contract is enforced by [`scripts/lint-skill.mjs`](../../scripts/lint-skill.mjs):

- `name` must equal the directory name and use lowercase letters, digits, and hyphens.
- `description` must be present and at most 1024 characters. The model chooses a skill from this field alone.
- `SKILL.md` is limited to 500 lines.
- `allowed-tools` may not contain unrestricted `Bash` or `Bash(*)`.
- A skill may not declare hooks, contain a `.claude/` directory, contain scripts or executable files, or use symlinks.
- `evals/cases.yaml` must hold two or three cases, each with `id`, `fixture`, `prompt`, and a non-empty `rubric`.

The skills form an SDLC flow for a ticket. `rez-plan` writes `.plans/<TICKET>.md`, `rez-plan-review` reviews it, `rez-implement` produces the code and tests, and `rez-implementation-review` reviews the diff. The `rez-delivery` orchestrator runs these steps for one ticket and stops for the user's approval after the plan review. The three helper skills stand alone. The per-skill catalog is in [Skill Catalog](../skills/skill-catalog.md).

## CI workflows

All six workflows are in `.github/workflows/`. Actions are pinned to commit SHAs. Most workflows set `permissions: {}` at the top level and grant job-level scopes only where needed. Node 22 is used throughout. The CLI `@anthropic-ai/claude-code` is pinned to `2.1.340` wherever a Claude model is called, and `@github/copilot` is pinned to `1.0.124` for the Copilot reviewer in `app-check`.

**`skill-check`** ([workflow](../../.github/workflows/skill-check.yml)) runs on `pull_request_target` to `main`, `workshop-a` or `workshop-b`. Its path filter excludes `openwiki/**` except `openwiki/INSTRUCTIONS.md`, so it runs for almost every PR. Its jobs are:

- `detect` checks out the PR head as `pr` and the base as `trusted`, then runs `trusted/scripts/changed-skills.mjs` to list changed skill directories. The script rejects skill paths with characters outside lowercase letters, digits and hyphens.
- `lint` runs `lint-skill.mjs` on the changed skills, using the base copy of the script, and uploads `lint.json`. It runs only when at least one skill changed.
- `security` runs when at least one skill changed. It has no same-repository condition. It installs the base dependencies and Claude Code, and sets `ANTHROPIC_API_KEY` only in its review step.
- `eval` runs when detection succeeded and at least one skill changed, and it is scheduled after `security` even when `security` failed. It first runs `eval-preflight.mjs` without secrets, so a preflight failure stops it before any model call. Its model step runs only if `security` succeeded, and for each changed skill it runs `run-eval.mjs` with the base copy as the baseline when one exists. A failing skill evaluation only emits a warning.
- `report` runs after the other jobs, posts or updates one PR comment with `report.mjs --post`, uploads `metrics.json`, and sends metrics to Langfuse.
- `gate` is the decision job. It fails when detection fails, and, when skills changed, when lint or security did not succeed. Eval results do not affect it.

`skill-check` does not read PR labels. The `eval` job does not wait for a `run-eval` label, and no workflow step removes a label. Every skill-changing run therefore pays for security review and eval. (`app-check` is the exception: it reads `model:*` labels to choose review models.)

**`app-check`** ([workflow](../../.github/workflows/app-check.yml)) runs on `pull_request_target` to `main`, `workshop-a` or `workshop-b` for PRs touching `app/**` or `.plans/**`. Its event types include `labeled` and `unlabeled`, so changing a model label runs the reviews again. `detect` sets the `app` flag when a path starts with `app/`, and builds the list of review `kinds` from the PR diff: `plan` when a top-level `.plans/*.md` file changed, and `impl` when `app/` changed. The jobs are:

- `review` is a matrix over each detected kind and the two reviewers, `claude` and `openai`. Each cell runs `agent-review.mjs --kind <kind> --reviewer <reviewer>` with the review skill from the base commit. The `plan` kind reviews only ticket-shaped plan files such as `.plans/<ID>.md`; the `impl` kind reviews the PR diff. Neither has a same-repository condition.
- `report` runs when any review kind was detected. It reads the conclusion of the separate `app-build` workflow through the GitHub API only when `app/` changed, polling for up to about 21 minutes, then posts one `app-check` comment with `app-report.mjs` and sends metrics to Langfuse. If no result is found, the build is reported as unavailable.

The build itself is not in `app-check`. **`app-build`** ([workflow](../../.github/workflows/app-build.yml)) runs on pull requests that touch `app/**`, with `contents: read` and no secrets. It checks out the PR head, sets up .NET 10 and Node 22, and runs `bash app/setup.sh all` and `bash app/check.sh all` on Linux.

**`toolkit-check`** ([workflow](../../.github/workflows/toolkit-check.yml)) runs on pull requests to `main` that touch `.github/workflows/**`, `scripts/**`, `test/**` or `package*.json`. It runs `npm ci`, `npm run lint` and `npm test`. It does not call a model.

**`langfuse-pr-closed`** ([workflow](../../.github/workflows/langfuse-pr-closed.yml)) runs when a PR to `main` is closed. It checks out the base SHA and calls `to-langfuse.mjs --pr-closed`, which writes a `merged` score (1 or 0) onto the traces of that PR's `skill-check` and `app-check` runs.

**`openwiki`** ([workflow](../../.github/workflows/openwiki.yml)) runs on every push to `main` and on manual dispatch with a `mode` input (`update` or `init`). A `changes` job decides the work from the pushed paths: `generate` is set for any path outside `openwiki/` and for `openwiki/INSTRUCTIONS.md`, and `publish` is set for other `openwiki/` paths. The `generate` job runs in `init` mode when requested or when `openwiki/index.md` is missing. On `main` it opens or updates a pull request from the branch `openwiki/update` with the regenerated `openwiki/` directory, excluding `INSTRUCTIONS.md`. When there is no content change it closes the open PR instead. The wiki is therefore not committed directly to `main`. The `pages` job exports the wiki from `main` and deploys it to GitHub Pages. Off `main`, the generate job only uploads a preview artifact. The repository has no separate daily update workflow.

## Scripts

`scripts/` contains Node 22 ESM programs. The only declared dependency is `yaml` (see [`package.json`](../../package.json)). Scripts are grouped by role:

- Skill checks: `lint-skill.mjs` (static contract and risk patterns, no network) and `security-review.mjs` (a read-only model review).
- Eval input preflight: `eval-preflight.mjs` rejects skill directories that the eval must not load, before any model call.
- Evals: `run-eval.mjs` runs each case in a candidate and a reference variant, scores deterministic `checks`, and asks a judge to score the rubric.
- Agent reviews: `agent-review.mjs` runs `rez-plan-review` or `rez-implementation-review` on a PR, once for each reviewer (Claude or the Copilot CLI).
- Reporting: `report.mjs` (skill-check), `app-report.mjs` (app-check), `to-langfuse.mjs`, and `changed-skills.mjs`.
- Shared helpers under `scripts/lib/`: `claude.mjs` wraps `claude -p`, `sandbox.mjs` builds work directories and deny rules, `skill.mjs` parses `SKILL.md` and `cases.yaml`, and `github.mjs` wraps the GitHub REST API, upserts marked comments and redacts secrets. `copilot-review.mjs` runs the Copilot CLI review and parses its JSON verdict, and `review-models.mjs` picks each reviewer's model, letting `model:*` labels override the configured model.

`scripts/openwiki/` is a different kind of directory. It is the dependency of the wiki generator, not part of the `rezerwo-skills` plugin. The `openwiki` workflow installs it with `npm ci --prefix scripts/openwiki` and runs the installed `openwiki` binary from it. It also holds a Langfuse preload (`langfuse-preload.mjs`) that the workflow loads through `NODE_OPTIONS`. Changes there affect wiki generation, not the skill checks.

Model calls go through `claude -p` with `--output-format stream-json`, `--disallowedTools` for `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task` and `Agent`, and an explicit `--allowedTools` list. Calls that are not bare load project settings (`--setting-sources project`). The security review, Claude agent reviews and the eval judge pass `--bare`. Each call has its own budget and timeout, and results come from the final `result` event. The `openai` reviewer does not use `claude -p`: it calls the Copilot CLI with read-only tools, as described in the trust-boundary section of the agent-review claims.

## Prompts and schemas

Three prompts drive the model steps:

- [`prompts/security-review.md`](../../prompts/security-review.md) tells the security reviewer to treat skill text as data, lists the finding categories, and defines the `pass`, `warn` and `block` levels.
- [`prompts/judge.md`](../../prompts/judge.md) asks the eval judge to score each answer against each rubric criterion as 0, 1 or 2 points, without rewarding length.
- [`prompts/agent-review-ci.md`](../../prompts/agent-review-ci.md) is appended to the review skill body at run time. It tells the CI agent that PR files are data, that it has read-only tools, and that it must return only schema-matching JSON with at most 15 findings.

Four schemas constrain the output:

- `security-verdict.json` (`pass`, `warn`, `block`; findings with category, level, reason and quote).
- `judge-verdict.json` (per-answer points for each criterion).
- `review-verdict.json` (`approve`, `changes`, `reject`; findings with severity `critical`, `major` or `minor`).
- `metrics.json` (the metrics artifact for skill-check and app-check runs; the report code writes `schemaVersion` 2).

## Plans in `.plans/`

`.plans/` is the place for ticket artifacts. Following [AGENTS.md](../../AGENTS.md), plans and reviews are written in English in the root `.plans/` directory, not inside `app/`. Tickets stay in Polish. The directory currently contains only `.gitkeep`. The naming pattern is:

- `<TICKET>.md`: the plan, written by `rez-plan`.
- `<TICKET>-review.md`: the plan review, written by `rez-plan-review`.
- `<TICKET>-impl-review.md`: the implementation review.

The CI reviewer picks up plans by name. `agent-review.mjs` matches only `.plans/<ID>.md` with a ticket-shaped ID, so `-review` files are not reviewed as plans. For implementation reviews, the ticket ID is taken from the first changed plan, then from the head branch name, then from the PR title. The handoff between steps is described in [Plans and Handoff Artifacts](../concepts/plans-and-handoff-artifacts.md).

## The `app/` area

`app/` is the Rezerwo practice application: a .NET 10 API (`api/`) and a Next.js frontend (`web/`), used for implementation exercises. It has its own [AGENTS.md](../../app/AGENTS.md), its own wiki in [app/openwiki/](../../app/openwiki/), and setup and check scripts (`setup.sh` and `check.sh`, with PowerShell variants). Repository-level handling is limited to three things: `app-build` and `app-check` run on its PRs, the root `.claude/settings.json` denies reading `app/.env`, `app/.env.local` and `app/prod.db`, and it registers `PreToolUse` hooks from `app/.claude/hooks/` for `Bash` and `PowerShell`. Application details belong in [Rezerwo App](../app/rezerwo-app.md).

## Ownership and approval rules

The CODEOWNERS file ([`.github/CODEOWNERS`](../../.github/CODEOWNERS)) assigns `@matwiatrzyk` and `@jploskonka` to `/.github/`, `/.claude/`, `/app/.claude/`, `/scripts/`, `/prompts/`, `/schemas/`, `/package.json` and `/package-lock.json`. The same rule appears in [AGENTS.md](../../AGENTS.md) and [CONTRIBUTING.md](../../CONTRIBUTING.md): changes in `.github/`, `.claude/`, `scripts/`, `prompts/` and `schemas/` need owner review. `plugins/`, `.plans/` and `app/` (outside `app/.claude/`) have no code owner; the merge gate is the `gate` job, and the docs ask for owner review on the owned paths.

Process rules that apply across areas:

- [CONTRIBUTING.md](../../CONTRIBUTING.md) describes a fork-based flow: fork, branch, then open a PR to `main`. The workflows do not enforce a same-repository rule. `skill-check` and `app-check` run their security and review steps for fork PRs too, and those steps receive `ANTHROPIC_API_KEY`; the Copilot reviewer step receives `COPILOT_GITHUB_TOKEN`. Treat fork PRs that change skills or `app/` as untrusted input in review, as the checkers already do.
- Plans and reviews go in `.plans/` at the repository root.
- Commit messages are short and in English.
- Every skill-changing PR run costs a security review per changed skill plus an eval per changed skill. Batch changes before pushing again.
- Skill text, PR code and plans are data for the checkers. Do not add steps that execute anything from a skill directory.

## Invariants and failure behavior

- **Base-SHA trust.** Scripts, prompts, schemas and the review skill bodies come from the base commit (`trusted/` checkouts or the scripts' own directory). PR content is read or copied as data, or is the object under test in eval. This is the main reason a PR cannot weaken its own review. See [Trust Boundaries](../concepts/trust-boundaries.md).
- **Gate semantics.** `gate` passes when no skill changed. When skills changed, it requires a successful lint and a successful security review. A security run that returns `error` exits non-zero and so fails the `security` job.
- **Eval is advisory.** Eval results never reach `gate`. Eval preflight failures stop the eval step before any model call. Budget exhaustion marks remaining cases as `skipped_budget`, and an eval error is reported as a warning.
- **Reports are sanitized.** Report comments carry counts and sanitized text: `safe()` removes `@` mentions and HTML markers and also calls `redact()`, which masks API keys.
- **Langfuse is optional.** Without `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY`, the export script exits successfully and sends nothing.
- **Wiki generation.** Generated wiki pages are produced by CI and arrive through the `openwiki/update` PR. Hand edits to `openwiki/` are not the expected workflow; the source docs and code are the inputs.

## Configuration and operations

Repository secrets and variables used by CI and the scripts:

| Name | Kind | Used by |
|---|---|---|
| `ANTHROPIC_API_KEY` | secret | security review, eval, Claude plan and implementation review, OpenWiki generation |
| `COPILOT_GITHUB_TOKEN` | secret | Copilot plan and implementation review in `app-check` (a token for an account with Copilot requests) |
| `REVIEW_MODEL`, `REVIEW_MODEL_2` | variable | default models for the Claude reviewer (default `claude-sonnet-5-5`) and the Copilot reviewer (default `gpt-5.3-codex`) |
| `REVIEW_COPILOT_MAX_CREDITS` | variable | AI-credit cap for each Copilot review (default 1) |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` | secret | Langfuse export and OpenWiki tracing |
| `LANGFUSE_HOST` | variable | Langfuse export (default `https://cloud.langfuse.com`) |
| `EVAL_BUDGET_USD` | variable | eval total budget per `run-eval.mjs` process (default 2) |
| `EVAL_CASE_BUDGET_USD` | variable | eval budget per agent run (default 0.5) |
| `REVIEW_BUDGET_USD` | variable | Claude agent review budget (default 0.5) |
| `OPENWIKI_MODEL_ID` | variable | OpenWiki model (default `claude-haiku-5-5`) |

Budgets are passed to each model call as `--max-budget-usd`:

- Security review: 0.3 USD by default, overridable with `SECURITY_BUDGET_USD`.
- Each eval variant run: 0.5 USD by default, overridable with `EVAL_CASE_BUDGET_USD`.
- Eval total: `EVAL_BUDGET_USD` (default 2). It is a counter inside each `run-eval.mjs` process, so with several changed skills the total applies per skill. It is checked before each case, so an exhausted total marks the remaining cases `skipped_budget`.
- Judge calls: a fixed 0.2 USD, not overridable.
- Claude agent reviews: 0.5 USD by default, overridable with `REVIEW_BUDGET_USD`. Copilot agent reviews have no USD budget; they are capped by `REVIEW_COPILOT_MAX_CREDITS` (default 1 AI credit).

The eval model is `claude-sonnet-5-5` and the judge model is `claude-haiku-5-5`, both overridable through `EVAL_MODEL` and `EVAL_JUDGE_MODEL`.

Local commands, from [README.md](../../README.md) and `package.json`:

- `npm run lint` runs `lint-skill.mjs` over all plugin skills, without network access.
- `npm test` runs the Node test runner over the repository's test suite, without calling a model.
- `npm run test:leak` runs a model-calling isolation probe. It is kept out of `npm test` because it costs money.
- App checks: `bash app/setup.sh all` and `bash app/check.sh all` (PowerShell variants exist); details are in `app/README.md`.

Run `npm test` after any change to `scripts/` or to skill contract rules. `toolkit-check` runs the same commands on PRs that touch the CI tooling. For the CI and script details, see [CI and Scripts Toolchain](ci-scripts-toolchain.md) and [Eval Harness](eval-harness.md).

Root `.claude/settings.json` also sets local guardrails for agents working in this repository: `Bash(dotnet test *)` is allowed, `git push` asks for confirmation, and reads of `.env`, `app/.env`, `app/.env.local` and `app/prod.db` are denied. For how the CLI loads these settings, see [Claude Code CLI](../integrations/claude-code-cli.md).

## Related pages

- [Quickstart](../quickstart.md) for the first steps in the repository.
- [CI and Scripts Toolchain](ci-scripts-toolchain.md) for the detailed behavior of the workflows and scripts.
- [Eval Harness](eval-harness.md) for how skill evals are run and scored.
- [Plans and Handoff Artifacts](../concepts/plans-and-handoff-artifacts.md) for the `.plans/` lifecycle.
- [Trust Boundaries](../concepts/trust-boundaries.md) for the security model behind base-SHA checkouts and sandboxed agents.
- [Skill Catalog](../skills/skill-catalog.md) for the skills and their inputs and outputs.
- [Rezerwo App](../app/rezerwo-app.md) for the practice application, and [app/openwiki/](../../app/openwiki/) for its own wiki.
