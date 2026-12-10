---
type: guide
title: Quickstart and documentation map
description: Entry point to the rezerwo-skills wiki. Explains what the repository contains (Claude Code skills, CI checks, scripts, the .plans/ hand-off files and the app/ practice application), maps each task to the wiki page that covers it, gives a reading order, and lists the local commands to run.
tags: [quickstart, overview, navigation, skills, ci, local-development]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-09160a15c85836458c6d2077
    resource: repo://.claude-plugin/marketplace.json
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
  - id: openwiki-source-cb46ab4a7a2273b5647010de
    resource: repo://.github/workflows/app-build.yml
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-d001a6b6f0e8977a90a49745
    resource: repo://.github/workflows/toolkit-check.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-ff0fc3c16fd4fc3132052fcb
    resource: repo://plugins/rezerwo-skills/.claude-plugin/plugin.json
  - id: openwiki-source-8cbc6486def5f17683dd4b5f
    resource: repo://plugins/rezerwo-skills/skills/decision-record/SKILL.md
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-eb634a8f92d7eeddb3b37838
    resource: repo://test/leak-probe.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Quickstart and documentation map

This page is the entry point to the wiki for the `rezerwo-skills` repository. Read it first, then use the task map below to choose the page for your task. Links point to wiki pages or to repository files; the generated `index.md` pages are not used as link targets.

## What this repository is

`rezerwo-skills` is a shared set of AI agent skills for the Rezerwo project, together with CI that checks the quality, security, and cost of those skills. It is also a workshop repository: it shows how a team maintains a skill set that many people edit, and how those skills support the flow from a ticket to a pull request.

The repository has four main systems:

| System | Location | What it is |
|---|---|---|
| Skills | [`plugins/rezerwo-skills/skills/`](../plugins/rezerwo-skills/skills/) | Eight skills in the `rezerwo-skills` plugin: `rez-delivery` (orchestrator for a whole ticket), `rez-plan`, `rez-plan-review`, `rez-implement`, `rez-implementation-review`, `pr-description`, `tests-from-criteria`, and `decision-record`. See [Skill catalog](skills/skill-catalog.md). |
| CI and scripts | [`.github/workflows/`](../.github/workflows/) and [`scripts/`](../scripts/) | Lint, security review, evals, agent review, reports, Langfuse export, and OpenWiki generation. Prompts and JSON schemas for model steps live in [`prompts/`](../prompts/) and [`schemas/`](../schemas/). See [CI scripts toolchain](architecture/ci-scripts-toolchain.md). |
| Plans | [`.plans/`](../.plans/) | Hand-off files for each ticket, written in English: `<TICKET>.md` (plan), `<TICKET>-review.md` (plan review), and `<TICKET>-impl-review.md` (implementation review). See [Plan and hand-off artifacts](concepts/plans-and-handoff-artifacts.md). |
| Practice application | [`app/`](../app/) | Rezerwo, a room booking application (.NET 10 API and Next.js frontend), used for implementation exercises. It has its own generated wiki in [`app/openwiki/`](../app/openwiki/). See [Rezerwo application](app/rezerwo-app.md). |

For the full layout and the owner of each area, see [Repository overview](architecture/repository-overview.md).

## Two entry points

The repository is used in two ways. Both read the same skill files.

1. **Claude Code plugin.** [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json) publishes the plugin from `./plugins/rezerwo-skills`. The root [`.claude/settings.json`](../.claude/settings.json) registers this repository as a marketplace and enables `rezerwo-skills@rezerwo-skills`. Developers run `claude` in the repository root and use the `rez-*` skills, or `rez-delivery` to take a whole ticket through the flow. The skill list is in [Skill catalog](skills/skill-catalog.md); the orchestrator is described in [rez-delivery](skills/rez-delivery.md).
2. **CI.** Workflows in [`.github/workflows/`](../.github/workflows/) run on pull requests and pushes to the protected branches (`main`, and the workshop branches `workshop-a` and `workshop-b` where the workflow lists them):
   - `skill-check` runs on pull requests that change files. Its jobs run `detect`, then `lint`, then `security` (model), then `eval` (model, once per changed skill, not gated by a label), then `report`, and finally `gate`. `gate` fails only when `detect`, `lint`, or `security` did not succeed; eval and report results do not change its outcome. See [Skill-check pipeline](operations/skill-check-pipeline.md).
   - `app-check` runs when a pull request changes `app/**` or `.plans/**`, including when labels change. Its `detect` job works out which review kinds apply: `impl` when a file under `app/` changed (implementation review) and `plan` when a top-level `.plans/*.md` changed (plan review). The review matrix runs each kind with two reviewers, Claude and Copilot. The report job waits for the result of the `app-build` workflow and posts one report comment. It does not build `app/` itself. See [App-check pipeline](operations/app-check-pipeline.md).
   - `app-build` runs on pull requests that change `app/**`. It sets up .NET 10 and Node 22, runs `app/setup.sh all` and `app/check.sh all` on Linux, uses read-only permissions and no secrets, and it is the only workflow that builds pull request application code. See [App-check pipeline](operations/app-check-pipeline.md).
   - `toolkit-check` runs `npm run lint` and `npm test` on pull requests to `main` that change `.github/workflows/**`, `scripts/**`, `test/**`, or `package*.json`. It makes no model calls. See [Local verification](operations/local-verification.md).
   - `openwiki` (`.github/workflows/openwiki.yml`) is the only OpenWiki workflow. It runs on every push to `main` (it has no path filter) and on manual dispatch. A push that changes any path outside `openwiki/`, or `openwiki/INSTRUCTIONS.md`, regenerates the wiki. The generator runs in `update` mode, or in `init` mode when `openwiki/index.md` is missing or `init` is chosen by hand. Generation does not commit to `main`: it opens or updates a pull request from the branch `openwiki/update` into `main`, and closes that pull request when the wiki has no changes. A push that changes files under `openwiki/` also redeploys GitHub Pages from `main`. There is no scheduled run. See [OpenWiki generation](operations/openwiki-generation.md).
   - `langfuse-pr-closed` adds the `merged` score to the Langfuse traces of a closed pull request. See [Langfuse tracing](integrations/langfuse-tracing.md).

CI takes the scripts, prompts, and skills from the base commit of the pull request, not from the pull request itself. The pull request is checked out only as data. See [Trust boundaries](concepts/trust-boundaries.md).

## Generated wiki pages are not edited by hand

The `openwiki/` directory is generated by the OpenWiki workflow. Do not edit generated pages by hand. Change the source files, docs, or `openwiki/INSTRUCTIONS.md` instead, and let the workflow regenerate the wiki. The rules are in [`AGENTS.md`](../AGENTS.md) and [OpenWiki generation](operations/openwiki-generation.md).

## Task-to-page map

Pick the row that matches your task. Each row names one wiki page.

### Start and orientation

| Task | Read |
|---|---|
| Learn what the repository is and where each system lives | This page, then [Repository overview](architecture/repository-overview.md) |
| Find out who owns each area and which directories the wiki covers | [Repository overview](architecture/repository-overview.md) |
| Work on the Rezerwo application in `app/` (its own wiki is in `app/openwiki/`) | [Rezerwo application](app/rezerwo-app.md) |

### Skills

| Task | Read |
|---|---|
| Take one ticket through the whole flow (plan, review, stop for approval, implementation, review, PR description) | [rez-delivery](skills/rez-delivery.md) |
| Go from a ticket to a pull request step by step with the `rez-*` skills | [Ticket to pull request](workflows/ticket-to-pr.md) |
| Find out what each of the eight skills does, its inputs, outputs, and tools | [Skill catalog](skills/skill-catalog.md) |
| Read the planning and implementation skills in detail | [Planning and review skills](skills/planning-and-review-skills.md) |
| Read the helper skills (`pr-description`, `tests-from-criteria`, `decision-record`) | [Helper skills](skills/helper-skills.md) |
| Understand what a skill must contain to pass lint and eval | [Skill contract](concepts/skill-contract.md) |
| Change a skill (edit `SKILL.md` or `evals/cases.yaml`, run lint, open a PR, read the eval report) | [Change a skill](workflows/change-a-skill.md) |

### Plans and hand-off

| Task | Read |
|---|---|
| Understand what the files in `.plans/` contain, who writes and reads them, and how CI uses them | [Plan and hand-off artifacts](concepts/plans-and-handoff-artifacts.md) |
| Follow a ticket from `app/tickets` through plan, review, implementation, and PR | [Ticket to pull request](workflows/ticket-to-pr.md) |

### CI, scripts, and operations

| Task | Read |
|---|---|
| Understand the `skill-check` workflow, its jobs, and its gate | [Skill-check pipeline](operations/skill-check-pipeline.md) |
| Understand the `app-check` and `app-build` workflows, plan review, and implementation review | [App-check pipeline](operations/app-check-pipeline.md) |
| Understand how the eval compares versions, runs checks, and uses a judge | [Eval harness](architecture/eval-harness.md) |
| Understand a CI script (`scripts/`, `scripts/lib/`) before changing it | [CI scripts toolchain](architecture/ci-scripts-toolchain.md) |
| Change CI workflows, `scripts/`, `prompts/`, or `schemas/` safely (owner review, trusted base, local tests, when not to run paid checks) | [Change CI and scripts](workflows/change-ci-and-scripts.md) |
| Understand verdicts, severity levels, and `metrics.json` | [Verdicts and metrics](concepts/verdicts-and-metrics.md) |
| Check security rules, secrets, and the trust model for CI and PRs | [Trust boundaries](concepts/trust-boundaries.md) |
| Check budgets, timeouts, models, and size limits (costs) | [Costs and limits](operations/cost-and-limits.md) |
| Run checks on your machine, and know which ones cost money | [Local verification](operations/local-verification.md) |
| Understand how the wiki is generated, refreshed, and deployed | [OpenWiki generation](operations/openwiki-generation.md) |

### Integrations

| Task | Read |
|---|---|
| Understand how scripts call `claude -p` and what tools the agent gets | [Claude Code CLI integration](integrations/claude-code-cli.md) |
| Understand the second reviewer on GitHub Copilot CLI (models, tokens, verdict parsing) | [Copilot CLI review](integrations/copilot-cli-review.md) |
| Understand GitHub checkouts, artifacts, labels, and comments | [GitHub Actions and comments](integrations/github-actions-and-comments.md) |
| Understand Langfuse traces and the `merged` score | [Langfuse tracing](integrations/langfuse-tracing.md) |

## Suggested reading order

1. This page, for the map of systems and workflows.
2. [Repository overview](architecture/repository-overview.md), for the layout and owners of each area.
3. [Skill catalog](skills/skill-catalog.md) and [Skill contract](concepts/skill-contract.md), if you work on skills.
4. [Trust boundaries](concepts/trust-boundaries.md), before you touch any workflow or script.
5. [Skill-check pipeline](operations/skill-check-pipeline.md) or [App-check pipeline](operations/app-check-pipeline.md), for the CI path your change triggers.
6. [Local verification](operations/local-verification.md) and [Costs and limits](operations/cost-and-limits.md), before you run a paid check.
7. The task page from the map above (for example [Change a skill](workflows/change-a-skill.md) or [Change CI and scripts](workflows/change-ci-and-scripts.md)).

## Local commands

Requirements: Node.js 22 or later (`engines` in [`package.json`](../package.json)). Install dependencies once, then run the checks:

```bash
npm ci            # install script dependencies (the only dependency is yaml)
npm run lint      # lint all skills; static checks only, no network, no model
npm test          # script tests; no model, no cost
npm run test:leak # eval isolation probe; runs a model and costs money
```

`npm run lint` runs [`scripts/lint-skill.mjs`](../scripts/lint-skill.mjs) on the skills in `plugins/rezerwo-skills/skills/`. `npm test` is also run by the `toolkit-check` workflow. `npm run test:leak` runs the eval isolation probe; it is not part of `npm test`.

Some checks call a model and need Claude Code or `ANTHROPIC_API_KEY`. These are the security review, the eval, and the Claude agent review. Each one has a budget and costs money, so run them only when needed. The Copilot reviewer needs `COPILOT_GITHUB_TOKEN` instead. Commands, costs, and environment requirements are in [Local verification](operations/local-verification.md). Budget variables are listed in [Costs and limits](operations/cost-and-limits.md).

For the practice application, run `cd app && ./setup.sh all` and then `./check.sh all` (on Windows, use the `.ps1` scripts). See [`app/README.md`](../app/README.md) and [Rezerwo application](app/rezerwo-app.md).
