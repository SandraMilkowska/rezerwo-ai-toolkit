---
type: "Reference"
title: "GitHub Actions Workflows and PR Comments"
description: "Map of the GitHub Actions workflows that touch pull requests (skill-check, app-check, app-build, langfuse-pr-closed, toolkit-check, openwiki): triggers, trusted base versus PR head checkouts, job artifacts and retention, per-job token scopes, the gate and report conditions, the openwiki/update skip, the app-check reviewer matrix and model labels, and the marker-based PR comment upsert in report.mjs and app-report.mjs."
tags: [github-actions, ci, pull-requests, artifacts, pr-comments, permissions, skill-check, app-check, app-build]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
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
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# GitHub Actions Workflows and PR Comments

This page maps the GitHub Actions workflows in `.github/workflows/` that touch pull requests, and explains how their jobs pass data to each other and publish results. The two PR-check workflows are [`skill-check.yml`](../../.github/workflows/skill-check.yml) and [`app-check.yml`](../../.github/workflows/app-check.yml). The application build runs in its own workflow, [`app-build.yml`](../../.github/workflows/app-build.yml). The comment writers are [`scripts/report.mjs`](../../scripts/report.mjs) and [`scripts/app-report.mjs`](../../scripts/app-report.mjs), and they use the REST helper in [`scripts/lib/github.mjs`](../../scripts/lib/github.mjs). Fixtures, demo code, `node_modules/`, and tests are out of scope.

The main rule is that scripts, prompts, skill definitions, and schemas always come from the base commit (`trusted/`). PR content (`pr/`) is read as data. The one exception is the app build, which runs PR code in a job that has no secrets. For the threat model, see [Trust boundaries](../concepts/trust-boundaries.md).

## Workflow map

| Workflow | Trigger | Jobs | Token permissions | Artifacts | Comment or publication |
|---|---|---|---|---|---|
| `skill-check.yml` | `pull_request_target` to `main`, `workshop-a`, `workshop-b`; types `opened`, `synchronize`, `reopened`; paths `**` except `openwiki/**` (`openwiki/INSTRUCTIONS.md` kept) | `detect`, `lint`, `security`, `eval`, `report`, `gate` | Workflow `{}`. `detect`, `lint`, `security`, `eval`: `contents: read`. `report`: plus `pull-requests: write`, `issues: write`. `gate`: `{}` | `lint`, `security`, `eval` (7 days); `metrics` (30 days) | `report` upserts the `skill-check-report` comment; `metrics.json` goes to Langfuse |
| `app-check.yml` | `pull_request_target` to `main`, `workshop-a`, `workshop-b`; types `opened`, `synchronize`, `reopened`, `labeled`, `unlabeled`; paths `app/**`, `.plans/**` | `detect`, `review` (matrix over review kind and reviewer), `report` | Workflow `{}`. `detect`, `review`: `contents: read`. `report`: `contents: read`, `actions: read`, `pull-requests: write`, `issues: write` | `<kind>-<reviewer>-review` per matrix leg (7 days); `metrics` (30 days) | `report` upserts the `app-check-report` comment; `metrics.json` goes to Langfuse. No gate |
| `app-build.yml` | `pull_request` to `main`, `workshop-a`, `workshop-b`; types `opened`, `synchronize`, `reopened`; paths `app/**` | `build` | Workflow `{}`. `build`: `contents: read` | None | None. Its conclusion is read by the `app-check` report through the Actions API |
| `langfuse-pr-closed.yml` | `pull_request_target`, type `closed`, to `main`, `workshop-a`, `workshop-b`; same paths as skill-check | `score` | `contents: read`, `actions: read` | None | Adds a `merged` score to existing Langfuse traces |
| `toolkit-check.yml` | `pull_request` to `main` for `.github/workflows/**`, `scripts/**`, `test/**`, `package*.json` | `test` | `contents: read` | None | None. Runs `npm run lint` and `npm test` |
| `openwiki.yml` | `push` to `main`; `workflow_dispatch` | `changes`, `generate`, `pages` | Workflow `{}`. `changes`: `contents: read`. `generate`: `contents: write`, `pull-requests: write`. `pages`: `contents: read`, `pages: write`, `id-token: write` | Pages artifact: preview from non-main refs (`generate`), site from `main` (`pages`) | Opens or updates a PR from `openwiki/update`. Deploys Pages from `main`. No PR comment |

## Checkouts: trusted base and PR head

Every job that runs repository scripts checks out the base commit into `trusted/`. Jobs that read PR content also check out the head into `pr/`. The PR-head checkouts in the two `pull_request_target` workflows set `allow-unsafe-pr-checkout: true`. Every checkout in these workflows sets `persist-credentials: false`, so the job token is not left in the git configuration.

- `skill-check` `detect` checks out the head (`fetch-depth: 0`) and the base. It runs `trusted/scripts/changed-skills.mjs --repo pr` to diff `BASE_SHA...HEAD_SHA`.
- `skill-check` `lint`, `security`, and `eval` check out both trees and run the base scripts against `pr/<skill>`. `eval` takes its fixtures from `trusted/fixtures` and uses the base copy of a skill as the baseline when `trusted/<skill>/SKILL.md` exists.
- `skill-check` `report` checks out only `trusted/`. `gate` checks out nothing.
- `app-check` `detect` checks out only the head (`fetch-depth: 0`) and derives the `app` and `kinds` outputs from `git -C pr diff --name-only`.
- `app-check` `review` checks out both trees in every matrix leg. `agent-review.mjs` resolves its skill text and prompts from its own `ROOT`, which is the base checkout, so a PR cannot replace the reviewer's instructions. The PR is copied into a review workspace by `agent-review.mjs` itself, not by the workflow (see [App check reviewers and model labels](#app-check-reviewers-and-model-labels)).
- `app-check` `report` checks out only `trusted/`.
- `app-build` `build` checks out only `HEAD_SHA` and runs `bash app/setup.sh all` and `bash app/check.sh all` from the PR tree. Because the trigger is `pull_request`, a fork PR gets no repository secrets and a read-only token.

## Pinned actions and tool versions

All `uses:` references are pinned to full commit SHAs, with the release in a trailing comment. The workflows use `actions/checkout` v7.0.1, `actions/setup-node` v7.2.0, `actions/setup-dotnet` v6.1.0, `actions/upload-artifact` v7.0.2, `actions/download-artifact` v8.0.2, `actions/upload-pages-artifact` v5.0.0, and `actions/deploy-pages` v5.0.1. The model-calling jobs install the Claude Code CLI at the version in `CLAUDE_CODE_VERSION` (`2.1.340`). The app-check OpenAI leg installs the Copilot CLI as `@github/copilot@1.0.124`. Changing an action means changing its SHA in the workflow file, which is covered by the `.github/` ownership rule in [Repository Layout and Area Owners](../architecture/repository-overview.md).

## Permissions and secrets per job

Both PR-check workflows set `permissions: {}` at the workflow level. Each job then grants only what it needs:

| Workflow and job | Token scopes | Secrets in scope |
|---|---|---|
| `skill-check` `detect`, `lint` | `contents: read` | None |
| `skill-check` `security`, `eval` | `contents: read` | `ANTHROPIC_API_KEY`, in the model step only (the `eval` preflight step has none) |
| `skill-check` `report` | `contents: read`, `pull-requests: write`, `issues: write` | `LANGFUSE_*`, in the Langfuse step only |
| `skill-check` `gate` | `{}` | None |
| `app-check` `detect` | `contents: read` | None |
| `app-check` `review` | `contents: read` | `ANTHROPIC_API_KEY` in the review step, set to an empty value in the OpenAI leg; `COPILOT_GITHUB_TOKEN` in the same step, set to an empty value in the Claude leg |
| `app-check` `report` | `contents: read`, `actions: read`, `pull-requests: write`, `issues: write` | `LANGFUSE_*`, in the Langfuse step only |
| `app-build` `build` | `contents: read` | None |
| `toolkit-check` `test` | `contents: read` | None |
| `langfuse-pr-closed` `score` | `contents: read`, `actions: read` | `LANGFUSE_*` |

Write access to pull requests and issues exists only in the two report jobs. The report jobs never run model code: they consume JSON artifacts, post a comment with `GITHUB_TOKEN` passed through the environment, and send metrics to Langfuse.

The model-calling jobs have no same-repository condition. The only repository-identity check in these workflows is the `openwiki/update` skip described below. Because the PR-check workflows use `pull_request_target`, which runs in the base repository context, repository secrets are available to their jobs even when the PR head is a fork. Whether a fork PR may reach `ANTHROPIC_API_KEY` is therefore decided by the trigger and the step-level `env`, not by an explicit guard. If the policy is that fork PRs must not reach model calls, an explicit `same_repo` condition has to be added to those jobs.

## Artifacts between jobs

Jobs pass results to the report job through `actions/upload-artifact`. Each artifact has a fixed name and retention.

| Workflow | Artifact | Produced by | File uploaded | Retention | Upload condition |
|---|---|---|---|---|---|
| `skill-check` | `lint` | `lint` | `out/lint.json` | 7 days | `if: always()` |
| `skill-check` | `security` | `security` | `out/security.json` | 7 days | `if: always()` |
| `skill-check` | `eval` | `eval` | `out/evals/` (one JSON per skill; `eval-errors.txt` when preflight rejects a skill) | 7 days | `if: always()` |
| `skill-check` | `metrics` | `report` | `metrics.json` | 30 days | None |
| `app-check` | `<kind>-<reviewer>-review`, e.g. `plan-claude-review` | `review`, one artifact per matrix leg | `out/*.json`, which is `out/<kind>-<reviewer>.json` | 7 days | `if: always()` |
| `app-check` | `metrics` | `report` | `metrics.json` | 30 days | None |

The upload steps use `if-no-files-found: ignore`, so a missing file produces no artifact rather than a failed upload. `app-build` produces no artifact. Its result reaches `app-check` through the Actions API (see below).

The layouts differ between the two report jobs:

- `skill-check` `report` downloads each artifact by name, into `out/lint`, `out/security`, and `out/eval`. Each download is conditional on the producing job's `artifact` output being non-empty. `report.mjs` reads `out/lint/lint.json`, `out/security/security.json`, the per-skill JSON files in `out/eval/`, and `out/eval/eval-errors.txt`.
- `app-check` `report` downloads with `pattern: "*-review"` and `merge-multiple: true` into `out/`. The files therefore land directly in `out/`, named `<kind>-<reviewer>.json` for each leg that produced one. `app-report.mjs --reviews out` reads those files for every combination of `plan`/`impl` and `claude`/`openai`, and takes the `results` array from each.

The `metrics` artifact is written by the report job itself and is not downloaded back. Its file is read directly by the Langfuse step.

```mermaid
flowchart TD
  D["detect: changed skills and count"] --> L["lint: uploads lint"]
  L --> S["security: uploads security"]
  D --> E["eval: uploads eval"]
  S --> E
  L --> R["report: download-artifact into out"]
  S --> R
  E --> R
  R --> C["report.mjs: upsert PR comment"]
  R --> M["metrics.json: uploaded 30 days"]
  M --> LF["to-langfuse.mjs"]
  L --> G["gate: reads needs results"]
  S --> G
```

Caption: the `skill-check` job graph. Artifacts flow from `lint`, `security`, and `eval` into `report`. `gate` decides from job results, not from the comment, and `eval` is not in its `needs`.

```mermaid
flowchart TD
  AD["detect: app flag and kinds"] --> AR["review: matrix kind x reviewer"]
  AR --> AA["upload kind-reviewer-review"]
  AA --> AP["report: download into out"]
  AB["app-build run, polled via Actions API"] -.-> AP
  AP --> AC["app-report.mjs: upsert app-check-report"]
  AP --> AM["metrics.json to Langfuse"]
```

Caption: the `app-check` job graph. `review` runs one leg per kind and reviewer. The `app-build` conclusion is polled by the report step, not passed as an artifact.

## Skip rule for `openwiki/update`

`detect` in both PR-check workflows, `gate` in `skill-check`, and the `score` job in `langfuse-pr-closed` all carry the same condition:

```yaml
if: github.event.pull_request.head.repo.full_name != github.repository || github.head_ref != 'openwiki/update'
```

A same-repository PR whose head branch is `openwiki/update` therefore skips these jobs, and the jobs that depend on `detect` are skipped with them. A fork PR from a branch with that name still runs. The `openwiki` workflow's `generate` job writes that branch and its PR (see [Other workflows](#other-workflows)).

## Gate and report conditions

Two decisions depend on job results rather than on comment text.

`gate` (skill-check) runs with `if: always()` and the skip rule above. It needs `detect`, `lint`, and `security`, and it reads only their results. It exits in this order:

1. If `detect` did not succeed, it fails with `Nie udało się ustalić zmienionych skilli`.
2. If `count` is `0`, it passes with `PR nie zmienia skilli – przepuszczam.`
3. If `lint` did not succeed, it fails.
4. If `security` did not succeed, it fails.

Otherwise it passes. `eval` is not in `needs`, so eval results never affect the gate. There is no fork-specific branch in `gate`: a fork PR that changes skills is judged on lint and security like any other PR.

The `report` job of `skill-check` runs with `if: always() && detect succeeded && count != 0`. It has no same-repository condition, so it also runs for fork PRs. The `lint`, `security`, and `eval` jobs use the same `count != 0` guard. A PR without skill changes therefore gets a passing `gate`, no model calls, and no comment.

`report` of `app-check` runs with `if: always() && detect succeeded && kinds != '[]'`, so it runs when the PR touches a plan or `app/`. It has no gate, so its review verdicts are advisory and never change the workflow result. Before it posts, and only when `app` is `true`, it reads the build conclusion. It polls `repos/$GITHUB_REPOSITORY/actions/workflows/app-build.yml/runs?event=pull_request&head_sha=$HEAD_SHA` up to 125 times with a 10-second pause (about 21 minutes). It keeps the first run whose `head_repository.id` matches the PR head repository, whose `display_title` is `app-build PR #<number>`, and whose conclusion is a final value (`success`, `failure`, `cancelled`, `skipped`, `timed_out`, `action_required`, `neutral`, or `stale`). If no run qualifies, the comment shows `unavailable`. When `app` is `false`, the step is skipped and `BUILD_RESULT` falls back to `skipped`.

The report script does not own the gate decision. If `lint.json` is missing, `report.mjs` renders the lint verdict as `pass` (`l?.verdict ?? "pass"`), but `gate` still fails because `needs.lint.result` is not `success`. The comment is for people; `gate` is the job result.

## App check reviewers and model labels

The `review` job of `app-check` is a matrix over the kinds from `detect` (`plan` and/or `impl`) and two reviewers, `claude` and `openai`. `fail-fast` is `false`, so one leg's failure does not cancel the others. Each leg checks out `trusted/` and `pr/`, installs the trusted script dependencies, installs the Claude Code CLI or the Copilot CLI for its reviewer, and runs `agent-review.mjs --kind <kind> --reviewer <reviewer> --repo pr --base $BASE_SHA --head $HEAD_SHA --json out/<kind>-<reviewer>.json`.

- The `plan` kind reviews each changed `.plans/<ID>.md` that still exists in the PR head, one review per plan. The `impl` kind reviews the PR diff as one target, with the ticket taken from the plan, the head branch, or the PR title. `agent-review.mjs` finds the ticket file in the workspace.
- When the reviewer is `openai` and `COPILOT_GITHUB_TOKEN` is empty, `agent-review.mjs` does not call a model. It writes a `skipped` result for each target, and the report renders it as `skipped`.
- The review workspace is a file copy of the PR made by `agent-review.mjs`, not by the workflow. It omits `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` and `.env.*` files, and symbolic links, and for `impl` it writes the diff as `changes.diff`. The Claude reviewer is run with `Read`, `Grep`, and `Glob` only and with deny rules from the sandbox.

Model choice is label-driven in app-check. The workflow passes the PR's label names as `REVIEW_LABELS`. `scripts/lib/review-models.mjs` maps `model:haiku`, `model:opus`, and `model:sonnet` to Claude models, and `model:gpt-5.3-codex` and `model:gpt-5.4` to OpenAI models. When the matching labels resolve to exactly one model, that model replaces the configured one (`REVIEW_MODEL` for Claude, default `claude-sonnet-5-5`; `REVIEW_MODEL_2` for OpenAI, default `gpt-5.3-codex`). Otherwise the configured model is used. `labeled` and `unlabeled` events re-run `app-check`, so changing a label re-runs the review. `skill-check` reads no labels; its eval is not label-gated either (see [Eval in skill-check](#eval-in-skill-check)).

## Upserting one PR comment

Each report script keeps one comment per PR and updates it on later runs. The shared helpers are in [`scripts/lib/github.mjs`](../../scripts/lib/github.mjs):

- `github(path, init)` calls `https://api.github.com/repos/${GITHUB_REPOSITORY}${path}` with `Authorization: Bearer ${GITHUB_TOKEN}`, the `application/vnd.github+json` accept header, and `x-github-api-version: 2022-11-28`. It throws on any non-OK response.
- `findComment(pr, marker)` lists the PR's issue comments in pages of 100, for at most 10 pages. It returns the first comment whose `user.type` is `Bot` and whose body contains the marker. A marker pasted by a human cannot take over the report.
- `upsertComment(pr, marker, body)` sends a `PATCH` to `issues/comments/{id}` when a matching comment exists, and a `POST` to `issues/{pr}/comments` otherwise.

```mermaid
sequenceDiagram
  participant R as report.mjs
  participant G as GitHub REST API
  R->>G: GET issue comments, pages 1 to 10
  G-->>R: comment list
  alt Bot comment with marker found
    R->>G: PATCH issues comments by id
  else Not found
    R->>G: POST issue comments
  end
```

Caption: the upsert in `upsertComment`. The lookup is by marker and author type, not by stored comment id.

Markers and their owners:

- `<!-- skill-check-report -->` is written by `report.mjs` for skill-check.
- `<!-- app-check-report -->` is written by `app-report.mjs` for app-check.
- `<!-- skill-check-eval-start -->` and `<!-- skill-check-eval-end -->` delimit the eval section inside the skill-check comment.

The eval section is built only from the eval JSON files of the current run. When there are none, `report.mjs` shows one of three messages instead:

- if `eval-errors.txt` lists rejected skills, a block titled `Eval zablokowany przed wywołaniem modelu` with the reasons;
- if `EVAL_RESULT` is `failure`, `Eval zakończył się błędem. Szczegóły w przebiegu CI.`;
- if a skill is blocked by lint or security, `Eval pominięty: lint lub kontrola bezpieczeństwa nie przeszły.`

Each post replaces the whole comment body. `report.mjs` has no carry-over of an eval section from an earlier commit, and `app-report.mjs` has no eval section at all.

The app-check comment has one section per kind and target. Each section has a table with a Claude column and a GitHub Copilot column, showing verdict, model, severity counts, cost, and duration. A reviewer whose result is missing shows `brak wyniku`.

Two limits follow from the lookup. Only the first 1,000 comments on the PR are searched, so on a very long PR the script posts a new comment instead of updating the old one. A run with `--comment` and without `--post` does not read or update the PR comment. The workflows always pass `--post` and separately append `comment.md` to `$GITHUB_STEP_SUMMARY`.

The report scripts accept no fork-specific option. The options of `report.mjs` are `--lint`, `--security`, `--eval-dir`, `--eval-errors`, `--metrics`, `--comment`, and `--post`. Because the report jobs run for fork PRs as well, a fork PR gets the same kind of comment as a same-repository PR.

## Untrusted text: `safe()` and `redact()`

Lint messages, security summaries and reasons, quotes from skill files, eval case ids, and agent review summaries and findings all come from text the PR controls or from a model that read the PR. Before any of it reaches a comment, the report scripts pass it through `safe()` from [`scripts/lib/github.mjs`](../../scripts/lib/github.mjs). The function does four things, in order:

1. `redact()` masks Anthropic and Langfuse secret key patterns (`sk-ant-…`, `sk-lf-…`) and the literal values of `ANTHROPIC_API_KEY`, `LANGFUSE_SECRET_KEY`, and `GITHUB_TOKEN` when they are at least eight characters long.
2. Each `@` gets a zero-width space after it, so the text cannot mention users or teams.
3. `<` becomes `&lt;`, so the text cannot open HTML markup.
4. Newlines become spaces, so one finding stays on one list line.

`report.mjs` applies `safe()` to lint messages and locations, security summaries, reasons, and quotes (the quote is truncated to 200 characters after `safe()`), eval case ids, and eval-error reasons. `app-report.mjs` applies it to the review target, the ticket, the summary, and each finding's location and issue. Reviewer and security text is never trusted as formatting.

Skill names are interpolated without `safe()`. They appear in backticks in the table, which is safe because `changed-skills.mjs` accepts only paths matching `plugins/<plugin>/skills/<name>` with lowercase letters, digits, and hyphens, and exits with an error for any other name. Numbers and model names are formatted by the scripts themselves.

`redact()` is called only from `safe()`, so it protects comments and the step summary, which is where report text is published. The raw JSON artifacts are not redacted; they are readable only by people and jobs that can download artifacts from the run.

The `metrics.json` files carry numbers and labels, not finding text. `app-report.mjs` writes only counts and cost fields for each review, and `report.mjs` strips the per-case judge and check details from eval cases and writes only the security categories, not the security reasons. The Langfuse trace output is built from the same counts and verdicts.

## Eval in skill-check

Eval is not label-gated. `skill-check.yml` triggers on `opened`, `synchronize`, and `reopened` only, and no workflow reads or removes a `run-eval` label. `detect` outputs only `skills` and `count`. The `eval` job runs whenever `detect` succeeded and at least one skill changed, which matches the description in [CONTRIBUTING.md](../../CONTRIBUTING.md): no label and no approval step is needed.

The `eval` job works as follows:

1. `eval-preflight.mjs` runs first, in a step with no API key. It rejects any skill whose directory contains links, hidden paths, executable or non-Markdown/YAML files, dynamic command syntax, or frontmatter fields other than `name`, `description`, and `allowed-tools`. Rejections are written as a JSON list to `out/evals/eval-errors.txt`, and the job fails.
2. For each changed skill, `run-eval.mjs` compares the PR skill with the base copy when `trusted/<skill>/SKILL.md` exists. Otherwise it runs without a skill. A failure in one skill prints a `::warning::` and the loop continues.
3. The eval step runs only when `security` succeeded (`needs.security.result == 'success'`). Its budgets come from `EVAL_BUDGET_USD` (default `2`) and `EVAL_CASE_BUDGET_USD` (default `0.5`), both overridable as repository variables.

Eval results never affect `gate`.

## Concurrency

`skill-check` and `app-check` use the groups `skill-check-<PR number>` and `app-check-<PR number>`, and `app-build` uses `app-build-<PR number>`. All three set `cancel-in-progress: true`, so a newer run for the same PR cancels the one in progress. Each report finds and updates the comment on its own, by marker, so the newest result replaces the older one in the same comment. The `openwiki` `generate` job is the exception: it uses a per-ref group with `cancel-in-progress: false`.

## Other workflows

- **`toolkit-check.yml`** runs `npm run lint` and `npm test` on PRs to `main` that change workflows, scripts, tests, or package manifests. It uses `contents: read`, has no secrets, and posts no comment.
- **`langfuse-pr-closed.yml`** runs `to-langfuse.mjs --pr-closed` when a PR to `main`, `workshop-a`, or `workshop-b` is closed, except for same-repository PRs from `openwiki/update`. The script lists the `skill-check` and `app-check` runs whose title is `<workflow> PR #<number>` on the PR's head branch, recomputes the trace id for each run attempt, and posts a `merged` score of `1` or `0` to each trace. A Langfuse error only prints a warning.
- **`openwiki.yml`** runs on pushes to `main`. A `changes` job decides whether to regenerate (any change outside `openwiki/**`, or a change to `openwiki/INSTRUCTIONS.md`) and whether to publish (a change under `openwiki/**` only). The `generate` job commits to the `openwiki/update` branch and opens or updates its PR into `main`. It closes that PR when the regenerated wiki has no content change. Pages publishes from `main` only. See [OpenWiki generation](../operations/openwiki-generation.md).

## Operations and failure modes

- `GITHUB_REPOSITORY`, `GITHUB_TOKEN`, and `PR_NUMBER` must be set for the report scripts to post. `PR_NUMBER` comes from `github.event.pull_request.number`. Without it, `pr` is `null` and the comment API path is invalid.
- `HEAD_SHA` is set at workflow level in `skill-check` and `app-check`. It is used for the commit label in the comments and for the app-build run lookup.
- Changing the marker strings (`skill-check-report`, `app-check-report`, `skill-check-eval-start/end`) orphans existing comments. The next run posts a new comment, and the old one stays on the PR.
- If `app-build` has no final conclusion for the head SHA after about 21 minutes, the `app-check` comment shows that the result is unavailable. The `app-check` report still posts, and the review verdicts are still shown.
- If `COPILOT_GITHUB_TOKEN` is not configured, the OpenAI leg of `review` still runs and uploads its artifact, but the reviews are `skipped`. The Claude leg is unaffected.
- A missing lint result is shown as `pass` in the comment, while `gate` fails. Read the job result, not the comment, for merge decisions.
- If `eval-preflight.mjs` rejects a skill, the `eval` job fails, the comment explains why, and `gate` is unaffected.
- A Langfuse error never fails a job. `to-langfuse.mjs` exits successfully without keys and prints `::warning::` on send errors.
- Fork PRs reach the model-calling steps (see [Permissions and secrets per job](#permissions-and-secrets-per-job)). Keep that in mind when changing trigger types or adding same-repository conditions.

## Extension points

- To add a comment section, add a marker, render untrusted text through `safe()`, and go through `upsertComment` so it updates instead of duplicating.
- To add an artifact in skill-check, give it a name in the producing job with `if: always()` where partial output is useful, then download it in `report` under `out/<name>/`. In app-check, the `*-review` pattern and `merge-multiple` determine where files land, so a new reviewer or kind must keep the `<kind>-<reviewer>.json` naming that `app-report.mjs` reads.
- To call the PR API, use `github(path, init)`. It already applies the token, the API version, and the repository base URL.
- Any new script that reads PR text must treat it as data and pass it through `safe()` before writing it to a comment.
- To add model-calling jobs, decide explicitly whether fork PRs may reach the API key, and add a `same_repo` condition if they may not.
- To add a review model, add a `model:` label mapping in `scripts/lib/review-models.mjs`. Labels cannot select an arbitrary model.

## Related pages

- [Trust boundaries](../concepts/trust-boundaries.md) describes the trusted base and untrusted head model.
- [Skill check pipeline](../operations/skill-check-pipeline.md) and [App check pipeline](../operations/app-check-pipeline.md) describe the jobs of each workflow in more depth.
- [Verdicts, Severity Levels, and Metrics](../concepts/verdicts-and-metrics.md) defines the verdict values and the `metrics.json` schema.
- [Cost and Limits](../operations/cost-and-limits.md) describes the budget variables.
- [Repository Layout and Area Owners](../architecture/repository-overview.md) lists the ownership rules for `.github/` and `scripts/`.
