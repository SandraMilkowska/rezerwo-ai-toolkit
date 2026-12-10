---
type: operations
title: Skill-check pipeline in GitHub Actions
description: How the skill-check workflow runs on pull_request_target, which jobs decide a PR (detect, lint, security, eval, report, gate), when each job runs, what each lint, security and eval outcome means for the gate and the PR comment, which scripts and PR files it trusts, what artifacts it produces, and how fork PRs are handled. Read before changing the workflow or its gate.
tags: [ci, github-actions, skill-check, operations, gate, artifacts, fork-prs, timeouts, pull-request-target]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-18652bc88a7327118ebe199f
    resource: repo://.github/workflows/langfuse-pr-closed.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-d001a6b6f0e8977a90a49745
    resource: repo://.github/workflows/toolkit-check.yml
  - id: openwiki-source-0c46795906c98e75e014e395
    resource: repo://schemas/security-verdict.json
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
  - id: openwiki-source-6424660703e36ee75d6f59cc
    resource: repo://test/lint.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Skill-check pipeline in GitHub Actions

The `skill-check` workflow (`.github/workflows/skill-check.yml`) checks the skills that a pull request changes against `main`. It runs six jobs: `detect`, `lint`, `security`, `eval`, `report`, and `gate`. `gate` is the only job that decides the PR result, and it is the job meant to be a required status check. `lint` and `security` are its inputs. `eval` runs model-based before/after comparisons and reports the scores, but its result never feeds `gate`. `report` builds and posts the PR comment and the metrics.

Two points differ from older descriptions of this pipeline. There is no opt-in label: the `eval` job starts for every PR with changed skills, and only its model step waits for a passing `security` result. And the workflow has no fork check: model steps run for fork PRs as well (see [Fork pull requests](#fork-pull-requests)).

This page describes the job graph, the conditions under which each job runs, what each lint, security and eval outcome means for the gate and the comment, the timeouts, the artifacts, and the common failures. For the trust rules behind the checkout layout, see [Trust boundaries](../concepts/trust-boundaries.md). For what each script does internally, see [CI scripts toolchain](../architecture/ci-scripts-toolchain.md).

## Triggers, concurrency, and permissions

The workflow runs on `pull_request_target` events of types `opened`, `synchronize`, and `reopened` for pull requests that target `main`, `workshop-a`, or `workshop-b`. It does not listen for `labeled`, `unlabeled`, or `pull_request` events. It has a paths filter with three entries: `**`, `!openwiki/**`, and `openwiki/INSTRUCTIONS.md`. In practice, a PR that touches only files under `openwiki/` (apart from `openwiki/INSTRUCTIONS.md`) does not start a run. Any other PR starts a run, even one that changes no skill. Then `detect` counts zero skills and `gate` passes, so the required check still gets a result.

The `detect` and `gate` jobs both carry the condition `github.event.pull_request.head.repo.full_name != github.repository || github.head_ref != 'openwiki/update'`. A same-repository PR from the branch `openwiki/update` therefore skips `detect` and `gate` entirely, and the documentation bot's branch gets no skill-check decision. `gate` uses `always()`, so it is not skipped by a failed upstream job. Its only other skip path is this branch condition.

Concurrency uses the group `skill-check-<PR number>` with `cancel-in-progress: true`. A new event for the same PR cancels the run in progress, including a run that is in the middle of `eval`.

The top-level `permissions` is `{}`. Each job then sets its own permissions:

- `detect`, `lint`, `security`, and `eval` have only `contents: read`.
- `report` also has `pull-requests: write` and `issues: write`, because it posts the comment.
- `gate` has `permissions: {}`.

Environment variables are pinned at the workflow level: `CLAUDE_CODE_VERSION` is `2.1.340`, `NODE_VERSION` is `22`, and `BASE_SHA` and `HEAD_SHA` come from the PR's base and head commit SHAs. The Claude Code CLI is installed globally with `npm i -g "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}"`, and only in the `security` and `eval` steps that call the model. Every checkout sets `persist-credentials: false`, and every action reference is pinned to a full commit SHA with the release tag in a trailing comment.

## Job graph

```mermaid
flowchart TD
    detect["detect: changed-skills.mjs"] --> lint["lint: lint-skill.mjs"]
    detect --> security["security: security-review.mjs"]
    lint --> security
    detect --> eval["eval: preflight and run-eval.mjs"]
    security --> eval
    detect --> report["report: report.mjs"]
    lint --> report
    security --> report
    eval --> report
    detect --> gate["gate: decision"]
    lint --> gate
    security --> gate
```

Caption: the `needs` graph of the skill-check jobs. `gate` depends only on `detect`, `lint`, and `security`, so `eval` never affects the required check.

| Job | Needs | Runs when | Timeout (min) | Output or artifact |
|---|---|---|---|---|
| `detect` | none | not a same-repository `openwiki/update` branch | 5 | outputs `skills` and `count` |
| `lint` | `detect` | `count != '0'` | 5 | artifact `lint` (`out/lint.json`), 7 days |
| `security` | `detect`, `lint` | `count != '0'` and `lint` succeeded | 10 | artifact `security` (`out/security.json`), 7 days |
| `eval` | `detect`, `security` | `always()`, `detect` succeeded, and `count != '0'`; the run-eval step only when `security` succeeded | 30 | artifact `eval` (`out/evals/`), 7 days |
| `report` | `detect`, `lint`, `security`, `eval` | `always()`, `detect` succeeded, and `count != '0'` | 5 | artifact `metrics` (`metrics.json`), 30 days; PR comment; step summary; Langfuse upload |
| `gate` | `detect`, `lint`, `security` | `always()` and not a same-repository `openwiki/update` branch | 2 | the required check result |

`security` has no `always()`, so it is skipped when `lint` fails. `eval` does have `always()`, so it still starts when `security` failed or was skipped. Inside `eval`, the preflight step runs first and the model step runs only when `security` succeeded. `report` uses `always()` too, but it needs `detect` to have succeeded.

## Where scripts and PR content come from

Every job that runs a script checks out two trees:

- `trusted/` at `BASE_SHA`. All scripts, prompts, schemas, and fixtures come from here.
- `pr/` at `HEAD_SHA`. This tree is read only as data. The PR checkouts set `allow-unsafe-pr-checkout: true`, so the PR head is checked out inside a `pull_request_target` run. The workflow passes skill directories from it to the scripts as arguments.

A PR that changes only `scripts/`, `prompts/`, `schemas/`, or `.github/` does not run the new code. Its skill count is `0`, so `gate` passes without checking those changes. Changes to the pipeline take effect only after they reach `main`. Until then, the PR is checked by the pipeline that is already on `main`.

The `detect` job runs `changed-skills.mjs` from `trusted/` against the `pr/` checkout. It diffs `base...head` and keeps only paths that match `plugins/<plugin>/skills/<skill>/...`. A skill is kept only when its directory still exists at head. A directory that exists but has no `SKILL.md` is still kept, so that `lint` can block it. Names must match a strict lowercase pattern, and any name that does not match fails the job.

## Jobs

### detect

`detect` produces two outputs that the other jobs use:

- `skills`: a JSON array of skill directories, for example `["plugins/<plugin>/skills/<name>"]`.
- `count`: the length of that array. Later jobs test `count != '0'`.

No job reads a `same_repo` or `run_eval` output. The workflow has neither.

### lint

`lint` runs when `count` is not `0`. It has no fork condition, so it runs for fork PRs too. It installs trusted script dependencies with `npm ci --ignore-scripts` and runs `lint-skill.mjs` on each `pr/<skill>` directory. The script makes no model call and needs no secrets. It blocks contract violations, such as a missing or mismatched `name`, a missing `description`, a skill that declares hooks, an unrestricted `Bash` in `allowed-tools`, a script file or a `.claude/` directory inside the skill, or an `evals/cases.yaml` with fewer than 2 or more than 3 cases. It also blocks risk patterns such as `curl`, `wget`, `.env` references, `rm -rf`, and URL hosts outside the allowed list. Some findings are warnings only. The result is written to `out/lint.json` and uploaded as the `lint` artifact, even when the step fails.

### security

`security` runs when `count` is not `0` and `lint` succeeded. It has no same-repository condition. The job installs trusted dependencies and the pinned Claude Code CLI, then runs `security-review.mjs` on each changed skill directory.

`ANTHROPIC_API_KEY` appears only in this step's `env`, next to `SKILLS`, `TRUSTED_DIR`, and `PR_DIR`. For each skill, the script copies the skill into a work directory, writes agent settings with deny rules, and calls the model with `prompts/security-review.md` and `schemas/security-verdict.json`. The model may only use `Read`, `Grep`, and `Glob`. Each call is capped at `SECURITY_BUDGET_USD` (default `0.3` USD) and a 180-second timeout. The `security` artifact is uploaded with `if: always()`.

### eval

`eval` starts when `detect` succeeded and `count` is not `0`. It does not look at a label, and it has no same-repository condition. It runs in two steps:

1. **Preflight.** `eval-preflight.mjs` checks each skill from `trusted/` against the `pr/` tree, without secrets. It rejects symlinks, hidden path components, executable files, non-Markdown and non-YAML files, `claude.md` configuration files, dynamic command syntax, a `SKILL.md` with unparseable frontmatter, and frontmatter fields other than `name`, `description`, and `allowed-tools`. On failure it writes the reasons to `out/evals/eval-errors.txt` and exits with `1`.
2. **Eval.** This step runs only when `security` succeeded. It loops over the changed skills in order and runs `run-eval.mjs` once per skill. If `trusted/<skill>/SKILL.md` exists, the script compares the PR version with the base version (`--baseline trusted/<skill>`). For a new skill, no baseline is passed, and the script compares the skill with and without itself. Each call writes `out/evals/<name>.json`. If one call exits non-zero, the loop prints `::warning::Eval <name> zakończył się błędem` and moves on to the next skill.

The budget comes from `EVAL_BUDGET_USD`, which defaults to `2` when the repository variable is unset. Each `run-eval.mjs` process keeps its own spend counter starting at zero. The budget therefore applies per skill, not to the whole job. Inside one process, each case variant is capped at `EVAL_CASE_BUDGET_USD` (default `0.5` USD), and each judge call is capped at `0.2` USD. Eval results appear in the PR comment and in `metrics.json`. They never affect `gate`.

### report

`report` runs under `always()` when `detect` succeeded and the PR has skill changes. It downloads the `lint`, `security`, and `eval` artifacts only when the corresponding job produced an artifact ID. It then calls `report.mjs` with `--lint out/lint/lint.json`, `--security out/security/security.json`, `--eval-dir out/eval`, `--eval-errors out/eval/eval-errors.txt`, `--metrics metrics.json`, `--comment comment.md`, and `--post`. The workflow sets `EVAL_REQUESTED` to `"true"` in every run, so `metrics.json` always records `evalRequested: true`.

The comment is created or updated by a hidden marker, `<!-- skill-check-report -->`. `upsertComment` updates only a comment that a bot wrote and that contains the marker. Otherwise it creates a new comment. An update replaces the whole body. The comment text is also appended to `GITHUB_STEP_SUMMARY`.

After the comment step, `report` uploads `metrics.json` as the `metrics` artifact and runs `to-langfuse.mjs metrics.json`. The Langfuse step is described under [Artifacts and metrics](#artifacts-and-metrics).

### gate

`gate` is the only job that turns lint and security results into a PR failure. It runs with `if: always()`, so it always produces a result, except for the same-repository `openwiki/update` branch. Its decision runs in this order:

```mermaid
flowchart TD
    a["detect result"] --> b{"detect succeeded?"}
    b -- no --> f1["fail: skills could not be determined"]
    b -- yes --> c{"count is 0?"}
    c -- yes --> p1["pass: PR changes no skills"]
    c -- no --> e{"lint succeeded?"}
    e -- no --> f3["fail: lint blocked a skill"]
    e -- yes --> g{"security succeeded?"}
    g -- no --> f4["fail: security review blocked a skill"]
    g -- yes --> p2["pass: lint and security passed"]
```

Caption: the decision logic of the `gate` step. Eval and report results are not inputs.

If `detect` did not succeed, `gate` fails. If `count` is `0`, it passes. Otherwise it fails if `lint` did not succeed, and then if `security` did not succeed. Because `security` is skipped after a `lint` failure, the first failing message is always the lint message. The failure messages are Polish: `Nie udało się ustalić zmienionych skilli` for detect, `Lint zablokował skill – szczegóły w komentarzu w PR-ze` for lint, and `Kontrola bezpieczeństwa zablokowała skill – szczegóły w komentarzu w PR-ze` for security.

## What each result means for the gate and the comment

The gate reads only the job results of `detect`, `lint`, and `security`. The comment is built from the JSON files and the eval section. The table below combines both views.

| Stage | Result | Effect on `gate` | Effect on the PR comment |
|---|---|---|---|
| `lint` | `pass` (no findings) | none | ✅ in the Lint column |
| `lint` | `warn` (warning findings only, for example a short description or a risky-looking eval rule) | passes; `lint-skill.mjs` exits `0` | ⚠️ in the Lint column; findings listed under the skill |
| `lint` | `block` | fails with `Lint zablokował skill` | ⛔ in the Lint column; the skill is marked `zablokowany`; the Security column shows `– (pominięte)` |
| `security` | `pass` | none | ✅ in the Security column |
| `security` | `warn` | passes; the script exits `0` | ⚠️ in the Security column; the skill still counts as `przepuszczony` |
| `security` | `block` | fails with `Kontrola bezpieczeństwa zablokowała skill` | ⛔ and `zablokowany`; the eval model step does not run for the PR (preflight still runs) |
| `security` | `error` (no structured verdict from the model, for example after the 180-second timeout or the budget cap) | fails, the same as `block` | ❓ in the Security column; the report treats it as `block` |
| `security` | skipped because `lint` failed | already failed by `lint` | `– (pominięte)` |
| `eval` | preflight errors | none | `### Eval zablokowany przed wywołaniem modelu` with the reasons; no scores |
| `eval` | per-skill results | none | scores per case (see below) |
| `eval` | no results and `security` blocked | none | `Eval pominięty: lint lub kontrola bezpieczeństwa nie przeszły.` |
| `detect` | failed (for example, an unsafe skill name) | fails with `Nie udało się ustalić zmienionych skilli` | `report` is skipped, so the comment from an earlier run stays as it is |

The per-case statuses in the eval table mean the following. `ok` shows both scores and the cost. `skill_not_invoked` shows a warning that the model did not invoke the skill, and suggests rewriting `description` so that it names the words a user would use. `error` shows an error mark next to the scores that were recorded. `skipped_budget` shows dashes and appears when the process budget was spent before that case started. None of these statuses changes the gate. Their values appear in `metrics.json`, which is covered in [Artifacts and metrics](#artifacts-and-metrics).

Because the report step needs `detect` to have succeeded, a failed `detect` leaves the previous comment in place while `gate` fails. Read the Actions log for the current cause.

## Conditions at a glance

| Condition | Effect |
|---|---|
| `count == 0` (no changed skills) | `lint`, `security`, `eval`, and `report` are skipped. `gate` passes. |
| Same-repository `openwiki/update` branch | `detect` and `gate` are skipped. The other jobs depend on `detect` and are skipped with it. |
| Fork PR with changed skills | `lint`, `security`, `eval`, and `report` run. The workflow passes `ANTHROPIC_API_KEY` to the `security` and `eval` model steps, with no fork check. |
| `detect` fails | `lint`, `security`, `eval`, and `report` are skipped. `gate` fails. |
| `lint` blocks | `security` is skipped, so the eval model step never runs. Preflight still runs in `eval`. `report` runs. `gate` fails. |
| `security` blocks or errors | The eval model step is skipped for every skill in the PR. `report` runs. `gate` fails. |
| `run-eval` label is absent or present | No effect. The workflow does not read the label. |
| PR touches only `openwiki/` files, except `openwiki/INSTRUCTIONS.md` | The workflow does not run. |

## Fork pull requests

The current workflow has no same-repository condition on `lint`, `security`, `eval`, or `report`. A PR from a fork that changes skills therefore runs the same model checks as a same-repository PR, with the workflow's `ANTHROPIC_API_KEY`. The workflow runs under `pull_request_target`, which is the event that runs with the base repository's context. The workflow file does not add a fork check, so this is a trust decision that the workflow makes implicitly.

The controls that limit the risk are these. The scripts, prompts, and schemas come from the base commit, and the PR tree is read only as data. The model review works on a copy of the skill with deny rules, and its tools are limited to `Read`, `Grep`, and `Glob`. Preflight rejects symlinks, hidden paths, executables, and dynamic command syntax before the model runs. `lint-skill.mjs` blocks network commands and secret references. A PR from a fork that changes no skill gets `count == 0` and passes.

No gate or report path produces a fork-specific message. `gate` has only the three failure messages listed above. `scripts/report.mjs` accepts the flags listed in its header and does not read a fork option. Older descriptions of fork PRs that mention a fork gate failure, a `--fork` report mode, or a fork exclusion do not match this workflow. Any change that adds a fork check changes the trust model, so decide it on purpose and update this page with it.

## Artifacts and metrics

| Artifact | Produced by | Retention | Contents |
|---|---|---|---|
| `lint` | `lint` | 7 days | `lint.json` with per-skill verdicts and findings |
| `security` | `security` | 7 days | `security.json` with per-skill verdicts, findings, categories, cost, and duration |
| `eval` | `eval` | 7 days | one JSON per skill in `out/evals/`, plus `eval-errors.txt` when preflight failed |
| `metrics` | `report` | 30 days | `metrics.json` with run metadata, per-skill summaries, and totals |

`metrics.json` carries schema version `2`. It contains the run identifiers, the PR number, the head SHA, the author, `evalRequested`, per-skill lint and security counts and categories, and eval scores and costs. It does not contain finding messages or judge details. The per-case entries drop `checks` and `judge` before they are written. Totals include security and eval cost and a count of model calls.

The `metrics` artifact is also the input for the optional Langfuse upload. `to-langfuse.mjs` sends a trace only when both `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` are set. Without them, it logs a message and exits successfully. Any upload error is logged as a `::warning::`, so the Langfuse step cannot fail the PR. Separately, the workflow `langfuse-pr-closed.yml` runs on `closed` events for PRs targeting `main`, `workshop-a`, or `workshop-b`. It calls `to-langfuse.mjs --pr-closed`, which adds a `merged` score (1 or 0) to the traces of that PR's skill-check runs. This score is not an input to `gate`.

## Timeouts and budgets

| Job | Timeout (min) | What happens on expiry |
|---|---|---|
| `detect` | 5 | Its result is not `success`, so `gate` fails and `report` is skipped. |
| `lint` | 5 | `security` is skipped, and `gate` fails. |
| `security` | 10 | `eval`'s model step is skipped, and `gate` fails. |
| `eval` | 30 | The upload may not finish, so `report` may have no eval results. `gate` is not affected. |
| `report` | 5 | The comment or metrics may be missing. `gate` is not affected. |
| `gate` | 2 | The required check fails or stays pending. |

The model calls have their own limits. `security-review.mjs` caps each skill review at `SECURITY_BUDGET_USD` (default `0.3` USD), with a 180-second timeout per call. `run-eval.mjs` caps each case variant at `EVAL_CASE_BUDGET_USD` (default `0.5` USD), and each judge call at `0.2` USD. It stops starting new cases once its per-process `EVAL_BUDGET_USD` total (default `2`) is spent. See [Cost and limits](cost-and-limits.md) for how these values interact with the rest of the toolkit.

## Typical failures

- **Unsafe skill path name.** `changed-skills.mjs` names the rejected paths in its error message. `detect` fails, `gate` fails, and the comment is not updated.
- **Lint block.** The lint section of the comment lists the rule ID and location. The full result is in the `lint` artifact. The rules are described in [Skill contract](../concepts/skill-contract.md).
- **Security error or block.** An `error` verdict means the model run returned no structured verdict. This happens after the 180-second timeout, after the budget cap, or when the CLI produced no result. It fails `security` just like a `block`.
- **Eval blocked by preflight.** The comment shows the reasons under `Eval zablokowany przed wywołaniem modelu`. Fix the skill and push again.
- **Eval failure for one skill.** Only a non-zero exit from `run-eval.mjs` produces the `::warning::`. The other skills still run. A case that ends with status `error` is recorded in the JSON and does not produce a warning.
- **Stale or missing comment.** The report step is skipped when `detect` fails, so the comment from an earlier run is not updated for that run.

## Operating notes

- Keep `gate` at `if: always()` and keep its `needs` list to `detect`, `lint`, and `security`. Adding `eval` or `report` to `gate` would make an opt-in-style step block every PR.
- Keep `ANTHROPIC_API_KEY` in its own step. Adding it to a job-level `env` would expose it to other steps in that job.
- Treat any change that adds or removes a fork check as a trust-boundary change. Update [Trust boundaries](../concepts/trust-boundaries.md) with it.
- Changes to scripts, prompts, or skill rules take effect only after they reach the base branch.
- Eval budgets are set through the repository variables `EVAL_BUDGET_USD` and `EVAL_CASE_BUDGET_USD`. Since `eval` runs on every PR with a passing security review, those variables are the main cost control for this job.

## Focused tests

The pipeline scripts are tested locally, not by the skill-check workflow. `test/ci-scripts.test.mjs` covers `eval-preflight`, `to-langfuse` (both the no-key path and the OTLP shape), `run-eval` (before/after and `@diff` outputs, and no secrets in git), `app-report`, and the symlink case of `lint`. `test/lint.test.mjs` covers the demo skills, the contract checks, `changed-skills` (including the rejection of unsafe names), and the `report` metrics shape. The root `npm test` runs in `toolkit-check.yml`, not in `skill-check.yml`.

## Related pages

- [Trust boundaries](../concepts/trust-boundaries.md) explains why scripts come from the base commit and why PR content is treated as data.
- [CI scripts toolchain](../architecture/ci-scripts-toolchain.md) describes each script's inputs, outputs, and exit codes.
- [Eval harness](../architecture/eval-harness.md) explains how `run-eval.mjs` scores each case.
- [Verdicts and metrics](../concepts/verdicts-and-metrics.md) defines the verdict and score values used in the comment and metrics.
- [GitHub Actions and comments](../integrations/github-actions-and-comments.md) covers the comment marker and how the report updates it.
- [Langfuse tracing](../integrations/langfuse-tracing.md) describes the traces that `to-langfuse.mjs` sends.
- [Skill contract](../concepts/skill-contract.md) lists the rules that `lint` enforces.
- [Cost and limits](cost-and-limits.md) describes the model budgets across the toolkit.
- [Change a skill](../workflows/change-a-skill.md) describes the local steps before opening a skill PR.
