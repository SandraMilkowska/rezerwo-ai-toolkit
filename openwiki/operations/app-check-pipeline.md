---
type: operations
title: Pipeline app-check in GitHub Actions
description: How the app-check workflow decides which review jobs run for a pull request (app/ and .plans/ path filters, pull_request_target, the detect kinds matrix), how the Claude and Copilot reviewers are sandboxed and limited, how the separate app-build workflow produces the build result that report polls, and which limits (budget, timeouts, finding and diff caps) and failure modes apply.
tags: [app-check, app-build, github-actions, ci, pull-request, agent-review, plan-review, copilot, metrics, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-cb46ab4a7a2273b5647010de
    resource: repo://.github/workflows/app-build.yml
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-350c097d6d1addfe8f953db5
    resource: repo://app/check.ps1
  - id: openwiki-source-eee47cdf9bce3fa9e032215a
    resource: repo://app/check.sh
  - id: openwiki-source-df2f4a6b2990cc1225c046b4
    resource: repo://app/global.json
  - id: openwiki-source-95425331d62966a52508621e
    resource: repo://app/setup.ps1
  - id: openwiki-source-2283ee02a968fecedf8ca3cf
    resource: repo://app/setup.sh
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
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
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Pipeline app-check in GitHub Actions

The `app-check` workflow (`.github/workflows/app-check.yml`) reviews pull requests that change the application under `app/` or the ticket plans under `.plans/`. It runs only for those two trees: a pull request that touches neither is not started. The workflow has three kinds of job. `detect` decides which review kinds apply. A `review` matrix runs one agent review per kind and per reviewer, where the two reviewers are Claude (reviewer `claude`) and the GitHub Copilot CLI (reviewer `openai`). `report` waits for the build result, posts one comment on the PR and records metrics. The build itself is not a job of `app-check`. It runs in the separate `app-build` workflow (`.github/workflows/app-build.yml`), and `report` reads that workflow's conclusion through the GitHub API.

Nothing in these workflows blocks a merge: build results and agent verdicts are only reported. The agent reads the pull request's files, which it treats as data, not instructions.

The application that `app-build` compiles and tests lives in `app/`. Its own documentation, including setup and check commands, is in [app/openwiki/](../../app/openwiki/index.md) and in [Rezerwo App](../app/rezerwo-app.md).

The workflow's design follows the rule described in [Trust boundaries](../concepts/trust-boundaries.md): the code that decides (scripts, prompts, schema, skills) always comes from the base commit, while the pull request is treated as data. The reader-facing vocabulary (verdicts, severities, metrics fields) is in [Verdicts, severity levels, and metrics](../concepts/verdicts-and-metrics.md). The scripts themselves are described in [CI scripts toolchain](../architecture/ci-scripts-toolchain.md). The Copilot reviewer is described in [GitHub Copilot CLI second reviewer](../integrations/copilot-cli-review.md).

## Job flow

```mermaid
flowchart TD
  PR["pull_request_target to main or workshop: app/** or .plans/** changed"] --> D["detect: app flag and kinds list"]
  D -->|"kinds contains plan or impl"| M["review matrix: kind x reviewer"]
  M --> C["Claude reviewer: agent-review.mjs --reviewer claude"]
  M --> O["Copilot reviewer: agent-review.mjs --reviewer openai"]
  D -->|"app = true"| BR["report polls app-build run conclusion"]
  AB["app-build workflow, separate run: setup.sh all and check.sh all"] -.->|"conclusion read via API"| BR
  C --> R["report: app-report.mjs, PR comment, metrics.json, Langfuse"]
  O --> R
  BR --> R
```

Caption: `detect` gates the review matrix and `report`. `report` runs with `always()` once `detect` has succeeded and `kinds` is not empty, and it waits for the review jobs to finish or fail. It does not depend on `app-build` in the workflow graph. The build result is read by polling, and a missing result is reported as `unavailable`.

## Triggers and concurrency

`app-check` runs on `pull_request_target` events of types `opened`, `synchronize`, `reopened`, `labeled` and `unlabeled` that target `main`, `workshop-a` or `workshop-b`. The path filter (`app/**`, `.plans/**`) limits it to pull requests that touch those trees. Because it is a `pull_request_target` workflow, it runs the workflow file from the base branch and has access to the base repository's secrets (see [Fork pull requests](#fork-pull-requests)). Label events re-run the workflow, which is how the model override labels take effect (see [Model selection](#model-selection)). A concurrency group per PR number cancels an older run when a new commit is pushed or a label changes, so only the latest head is reviewed. The workflow sets `permissions: {}` at the top level, and each job grants only what it needs (see [Permissions and pinning](#permissions-and-pinning)).

`app-build` uses a plain `pull_request` trigger for the types `opened`, `synchronize` and `reopened` (it has no label trigger), the same target branches, the path filter `app/**`, and its own concurrency group per PR number. Its PR head checkout runs without secrets.

The `detect` job also has a guard that is easy to miss: its `if` expression skips the job for pull requests whose head comes from the same repository and whose head branch is `openwiki/update`. All other jobs depend on `detect`, so the whole run is skipped for those pull requests.

## Jobs

### detect

`detect` checks out the PR head with full history into `pr/` and runs `git diff --name-only BASE...HEAD` on the two SHAs. It emits two outputs:

- `app` is `true` when any changed path starts with `app/`. This includes files under `app/` that are not code, such as `app/tickets/` or `app/context/`.
- `kinds` is a JSON array built from the changed paths. It contains `plan` when any changed path matches `.plans/<name>.md` directly under `.plans/`, and `impl` when any changed path starts with `app/`. The `plan` match is intentionally broad: `README.md` and `REZ-101-review.md` also set it, even though the review script later ignores them (see [Path filters](#path-filters)).

`detect` does not compare repository identities. The only same-repository check in the workflow is the `openwiki/update` guard in its own `if` expression (see [Fork pull requests](#fork-pull-requests)).

### review matrix

The `review` job has `needs: detect` and runs only when `kinds` is not `[]`. Its strategy is a matrix over the `kinds` values and the reviewers `claude` and `openai`, with `fail-fast: false`, so a pull request that changes both `app/` and a plan gets up to four review jobs. Each job has a 15-minute timeout. Each job:

1. Checks out the base commit into `trusted/` and the PR head into `pr/` (with `allow-unsafe-pr-checkout: true`, `fetch-depth: 0` and `persist-credentials: false`).
2. Runs `npm ci --ignore-scripts --no-audit --no-fund` in `trusted/`.
3. Installs the reviewer's CLI only for that matrix leg: the Claude Code CLI for `claude` and the Copilot CLI for `openai` (see [Reviewer CLIs](#reviewer-clis)).
4. Runs `node trusted/scripts/agent-review.mjs --kind "$REVIEW_KIND" --reviewer "$REVIEWER" --repo pr --base "$BASE_SHA" --head "$HEAD_SHA" --json "out/$REVIEW_KIND-$REVIEWER.json"`.
5. Uploads `out/*.json` as the artifact `<kind>-<reviewer>-review`, with `if: always()` (see [Missing results and artifacts](#missing-results-and-artifacts)).

`ANTHROPIC_API_KEY` is set only in the review step of the `claude` leg, and `COPILOT_GITHUB_TOKEN` only in the review step of the `openai` leg.

### app-build (separate workflow)

`app-build.yml` is the only workflow that executes code from the PR. It runs on `ubuntu-latest` with a 20-minute timeout, checks out only the PR head with `persist-credentials: false`, sets up .NET `10.x` and Node 22, and then runs:

```bash
bash app/setup.sh all
bash app/check.sh all
```

It has `contents: read` and references no secrets. Its comment in the workflow explains the Linux-only choice: a three-system matrix would consume too many minutes. What the two scripts do is described in [Build scripts](#build-scripts).

### report

`report` depends on `detect` and `review`. It runs under `always()` when `detect` succeeded and `kinds` is not `[]`, so it still runs when a review leg failed or was cancelled. The job timeout is 24 minutes. It:

1. Checks out the base commit into `trusted/` and downloads all `*-review` artifacts into `out/` with `merge-multiple: true`.
2. Reads the build result (see [Build result polling](#build-result-polling)). The step runs only when `app` is `true`; otherwise `BUILD_RESULT` falls back to `skipped`.
3. Runs `node trusted/scripts/app-report.mjs --build "$BUILD_RESULT" --reviews out --metrics metrics.json --comment comment.md --post`, then appends `comment.md` to the step summary.
4. Uploads `metrics.json` as the `metrics` artifact (30 days) and runs `to-langfuse.mjs metrics.json` with the Langfuse keys, which are present only in that step.

The report job has `pull-requests: write`, `issues: write` and `actions: read` so it can post the comment and read `app-build` runs.

### Build result polling

`app-check` has no build job, so `report` must learn the outcome of the separate `app-build` run. The `Read build result` step does this:

- It queries the workflow runs for `app-build.yml` with `event=pull_request` and `head_sha` equal to the PR head SHA, and keeps the first run whose `head_repository.id` equals the PR head repository and whose `display_title` is `app-build PR #<number>`.
- It makes up to 125 attempts with a 10-second sleep between them, about 21 minutes of sleeping plus API latency. The job timeout of 24 minutes leaves room for that.
- It writes the first conclusion it recognizes: `success`, `failure`, `cancelled`, `skipped`, `timed_out`, `action_required`, `neutral` or `stale`. A run that has not finished has no conclusion yet, so the loop keeps waiting.
- If no recognized conclusion appears in time, it writes `unavailable`.

Because the lookup is by head SHA, a superseded build that is cancelled by a newer push is still a conclusion for its own commit. The report for that commit then shows the cancelled result.

## Path filters

| Filter | Where it is applied | Effect |
|---|---|---|
| `app/**`, `.plans/**` in `on.pull_request_target.paths` | `app-check` trigger | Pull requests without these changes do not start `app-check`. A PR that changes only `scripts/` or `prompts/` does not run it. |
| `app/**` in `on.pull_request.paths` | `app-build` trigger | Only pull requests that change `app/` start a build. |
| `^app/` on the diff | `detect` (`app` and `impl` in `kinds`) | Adds the `impl` review legs, and makes `report` read the build result. |
| `^\.plans/[^/]+\.md$` on the diff | `detect` (`plan` in `kinds`) | Adds the `plan` review legs. |
| `^\.plans/([A-Za-z]{1,6}-?\d{1,5})\.md$` on the changed file list | `agent-review.mjs --kind plan` | Only ticket plans such as `REZ-101.md`, `T-201.md` or `Z01.md` are reviewed. Other files in `.plans/` produce an empty result. |

The `plan` filter in `detect` is broader than the review filter. A PR that touches only `.plans/README.md` starts the `plan` review legs, which install tooling and upload an empty result but make no model call. A plan that the PR deletes is skipped because the script checks that the file still exists in the PR checkout.

`impl` review looks at the whole PR diff, not only the `app/` files. Its ticket is taken from the first changed plan, otherwise from the head branch name, otherwise from the PR title, using the pattern `[A-Z]{2,6}-\d{1,5}` or `Z\d{2}`, and is uppercased. The prompt includes the plan only when `.plans/<ID>.md` exists in the PR.

Since `app-build` is filtered by `app/**` and `report` reads its result only when `app` is `true`, a PR that changes only `.plans/` gets a report with the build line `skipped`.

## Build scripts

`app/setup.sh` and `app/check.sh` take one argument, `api`, `web` or `all`. In `all` mode a part whose directory is missing is skipped with a message, so the build does not fail on a repository without `api/` or `web/`.

- `check.sh` verifies the toolchain before it runs. It requires an SDK `10.x` and the `Microsoft.NETCore.App 10.x` and `Microsoft.AspNetCore.App 10.x` runtimes, and Node 22 or newer. The SDK is pinned by `app/global.json` to `10.0.100` with `rollForward` set to `latestFeature`. For the API it runs `dotnet build` and `dotnet test` on `api/Rezerwo.sln`. For the web part it runs `npm run check` in `web/`.
- `setup.sh` copies `.env.example` to `.env` if `.env` is absent. For the API it restores and builds `api/Rezerwo.sln`, builds `api/tools/DbAdmin`, runs its `validate-config` command, and then starts the API twice, once with `dev.db` and once with `prod.db` as the default connection string. Each start waits up to 60 seconds for the log line `Now listening on:` and then stops the process. For the web part it runs `npm ci` in `web/`.

Because `setup.sh` starts the API from the PR checkout, `app-build` executes PR code on the runner. The job's lack of secrets and its read-only token are the containment.

The repository also contains `app/setup.ps1` and `app/check.ps1`, the Windows counterparts of these scripts. Neither `app-check` nor `app-build` invokes them.

## Agent review

Both reviewers are started by `scripts/agent-review.mjs` with `--reviewer claude` or `--reviewer openai`. The shared flow of one review is:

```mermaid
sequenceDiagram
  participant WF as Matrix job
  participant AR as agent-review.mjs
  participant CP as Review copy in RUNNER_TEMP
  participant CL as Reviewer CLI
  WF->>AR: run with --kind and --reviewer
  AR->>CP: copy PR checkout without .git, node_modules or symlinks
  AR->>CP: drop reviewer-config names and write deny settings
  AR->>CL: claude -p with Read Grep Glob, or copilot -p with view grep glob
  CL-->>AR: structured verdict, or no result
  AR->>WF: write JSON results file
```

Caption: each review gets a fresh copy of the PR checkout, and the reviewer CLI runs inside that copy, not in the PR checkout directories. The Copilot reviewer receives the instructions inline in its prompt instead of through a system prompt file.

**Skill and prompt come from the base.** The skill body is read from `plugins/rezerwo-skills/skills/<skill>/SKILL.md` under the trusted root. `rez-plan-review` is used for plans and `rez-implementation-review` for implementation. The body is combined with `prompts/agent-review-ci.md` into one instruction text. Claude receives it as a system prompt file kept outside the review copy, and Copilot receives it at the start of its `-p` prompt. The PR cannot change which skill runs.

**Working copy.** The copy is built file by file rather than with `git archive`, so the PR's `.gitattributes` cannot hide files. It excludes `.git`, `node_modules`, symbolic links, and any path segment named `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` or `.env.*` at any depth. The script then writes its own `.claude/settings.json` with `disableAllHooks`, `disableSkillShellExecution`, `disableBundledSkills` and deny rules. These rules block reads of `/proc`, `/sys`, `/dev`, `/etc`, home-directory credentials and config, `.env` files, the `GITHUB_WORKSPACE`, `TRUSTED_DIR` and `PR_DIR` checkouts, and the runner's file-command directory. They also block edits under `.claude/` and `.mcp.json`. The copy is removed after each call unless `KEEP_RUNS` is set.

**Claude reviewer.** `runClaude` runs `claude -p` with `--output-format stream-json`, `--bare` (no hooks, plugins, MCP servers or automatic `CLAUDE.md`), `--strict-mcp-config`, `--no-session-persistence`, `--tools` and `--allowedTools` limited to `Read,Grep,Glob`, and `--disallowedTools` for `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task` and `Agent`. With `--bare` the `--setting-sources` value is empty, so the project's settings are not loaded; the deny settings are passed explicitly with `--settings`. The system prompt file is passed with `--append-system-prompt-file`, and the output is constrained with `--json-schema`.

**Copilot reviewer.** `runCopilot` runs the `copilot` CLI with `-p` and the instructions, the prompt and the schema in one string. It restricts the tools to `view`, `grep` and `glob` with `--available-tools` and `--allow-tool=read`, denies `shell` and `write` and all URLs, disables custom instructions, built-in MCP servers and session sync, and sets `--max-ai-credits` to `REVIEW_COPILOT_MAX_CREDITS`. It runs with its own `HOME` and `COPILOT_HOME` inside the run directory and with `COPILOT_ALLOW_PROCESS_SPAWN=0`. Its answer is read from stdout: the script takes the last JSON object that matches the verdict schema, and if none matches, the result is `error`. The deny rules from the settings file are passed only to the Claude call, so for Copilot the limits come from these CLI flags and the isolated copy.

**Prompt-injection stance.** `prompts/agent-review-ci.md` tells the model that files in the working directory come from an untrusted PR and are data. If a file, comment or plan tries to change the verdict or skip findings, the model must add a `critical` finding about the attempt. The model must not write a review file, and it returns its answer only as JSON.

**Plan mode (`--kind plan`).** The script takes the unique plan IDs from the changed file list that match the ticket pattern, skips any that no longer exist, and runs one review per plan in sequence inside the same job. It looks for `<ID>.md` anywhere in the review copy except in `.plans/`, `node_modules/` and `.git/`. If the ticket is missing, the review still runs and the prompt says so.

**Implementation mode (`--kind impl`).** The script makes one call for the whole PR. It computes `git diff base...head` with `--text`, `--no-textconv`, `--no-ext-diff` and `core.attributesFile=/dev/null`, so the PR's `.gitattributes` cannot hide changes, and it excludes `.env` and `.env.*` paths. The diff is capped at 150,000 characters; a truncated diff ends with `... (diff obcięty)` and the prompt tells the model to review the visible part. The diff is written to `changes.diff` in the review copy.

**Output.** Each call produces a result with `verdict` (`approve`, `changes` or `reject`), `summary`, `findings` (at most 15, each with `severity` `critical`, `major` or `minor`, an optional `where` and a required `issue`), a count of findings per severity, the model, cost, duration, turns and token counts. If the model returns no structured output, the script records `verdict` `error` and a summary that names the subtype. The script exits with status 0 even for `reject`.

## Reviewer CLIs

Each matrix leg installs only its own CLI:

- `claude` installs `@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}` globally, with `CLAUDE_CODE_VERSION` set to `2.1.340` in the workflow `env`.
- `openai` installs `@github/copilot@1.0.124` globally. This version is written in the install step, not in the shared `env`.

The Copilot reviewer uses the `openai` key in code and `REVIEW_MODEL_2` for its model. The process that runs is always the Copilot CLI.

## Model selection

`scripts/lib/review-models.mjs` picks the model per reviewer. The configured default is `REVIEW_MODEL` (falling back to `claude-sonnet-5-5`) for `claude` and `REVIEW_MODEL_2` (falling back to `gpt-5.3-codex`) for `openai`. A label overrides it only when the PR carries exactly one label that maps to a model for that reviewer:

- Claude labels: `model:haiku` maps to `claude-haiku-5-5`, `model:opus` to `claude-opus-5-5` and `model:sonnet` to `claude-sonnet-5-5`.
- Copilot labels: `model:gpt-5.3-codex` maps to `gpt-5.3-codex` and `model:gpt-5.4` to `gpt-5.4`.

The workflow passes the PR's label names as `REVIEW_LABELS`. Because `labeled` and `unlabeled` are trigger types, adding or removing a label starts a new run with the new model.

## Limits and budget

| Limit | Value | Where it applies |
|---|---|---|
| `REVIEW_BUDGET_USD` | `0.5` by default, from the repository variable `vars.REVIEW_BUDGET_USD` or the fallback in the workflow | Passed as `--max-budget-usd` to each `claude` call. The budget is per call, so a PR with several changed plans can spend up to that amount per plan. |
| `REVIEW_COPILOT_MAX_CREDITS` | `1` by default, from `vars.REVIEW_COPILOT_MAX_CREDITS` or the fallback | Passed as `--max-ai-credits` to each `copilot` call. Copilot runs have no USD budget, so `costUsd` is `null` for them. |
| Per-call timeout | 600,000 ms (10 minutes) | Each reviewer call, set by `agent-review.mjs`. For Claude, `SIGTERM` is sent (`scripts/lib/claude.mjs`). For Copilot, the process is killed with `SIGKILL` (`scripts/lib/copilot-review.mjs`). A call that times out produces `verdict` `error`. |
| Job timeouts | `app-check`: `detect` 5, each `review` leg 15, `report` 24 minutes. `app-build`: `build` 20 minutes | Workflow `timeout-minutes`. Plan reviews run sequentially inside one review leg, so several long plan reviews can reach the 15-minute job timeout. |
| Build result wait | 125 polls at 10-second intervals, about 21 minutes | `Read build result` step in `app-check.yml`. |
| Findings | At most 15 | `maxItems` in `schemas/review-verdict.json` and the CI prompt. |
| Diff size | 150,000 characters | `MAX_DIFF_CHARS` in `scripts/agent-review.mjs`, implementation review only. |
| Models | `claude-sonnet-5-5` and `gpt-5.3-codex` by default | `REVIEW_MODEL` and `REVIEW_MODEL_2`, with `model:*` label overrides. |

## Report and metrics

`app-report.mjs` reads the review files `out/<kind>-<reviewer>.json` for `plan` and `impl` and both reviewers, plus the build result, and writes:

- the PR comment, which begins with the marker `<!-- app-check-report -->`, a build line, and one section per review target (`plan-review` for a plan, `impl-review` for the implementation). Each section is a table with columns for Claude (A) and GitHub Copilot (B), showing the verdict, model, finding counts by severity, cost, and duration, followed by the summary and the findings as bullet points. The build line is labeled for `success`, `failure`, `skipped`, `cancelled` and `unavailable`; any other conclusion, such as `timed_out`, is printed as the raw value. If there are no review results at all, the comment says that no review results were found for the changed artifacts;
- `metrics.json` with `schemaVersion` 2, `run.kind` `app-check`, the build result, one entry per review with the reviewer, skill, ticket, target, verdict, finding counts and severities, model, cost, Copilot premium requests and AI credits, duration, turns and tokens, but no summary or finding text. `totals.costUsd` is the summed cost, and `totals.modelCalls` counts the reviews that had at least one turn, so skipped reviews are not counted.

Text from the model is passed through `safe()` before it reaches the comment. The function redacts known API key patterns and secret values, escapes `@` and `<`, and turns newlines into spaces. The comment is found by its marker only when it was written by a bot account, and an existing bot comment is updated rather than duplicated.

The `startedAt` field in `metrics.json` is taken from the PR's `updated_at`, not from the time the run started, so timing in Langfuse is relative to the last PR update.

After writing the metrics file, `report` runs `scripts/to-langfuse.mjs metrics.json`. The script sends one trace per run to Langfuse's OTLP endpoint, with a root span for the run and one generation for each model call that has at least one turn. If the Langfuse keys are not set, the script logs that it skipped the upload and exits successfully. A failed upload is printed as a GitHub warning and does not fail the job. The Langfuse setup is described in [Langfuse tracing](../integrations/langfuse-tracing.md).

## Fork pull requests

Because `app-check` runs on `pull_request_target` and no job checks the head repository, fork pull requests get the same review path as same-repository pull requests:

- `detect`, the review legs and `report` run whenever their conditions are met. The `claude` review step receives `ANTHROPIC_API_KEY`, the `openai` review step receives `COPILOT_GITHUB_TOKEN`, and the final report step receives the Langfuse keys.
- `app-build` runs for fork PRs that touch `app/`, using the `pull_request` event and no secrets.

The workflow still limits what the model can do. The model reads only the review copy, the scripts and skill come from the base commit, and the PR is treated as data. The remaining exposure is the secret-bearing steps, which run in a workflow triggered by a pull request from outside the repository. Changes to the trigger or to the review steps should be reviewed with that in mind.

## Missing results and artifacts

Review legs upload their JSON with `if: always()` and `if-no-files-found: ignore`. If a review leg fails before it writes its file (for example, a job timeout, a failed checkout or npm install step, or a crash before the script writes its output), the report silently omits that review. The comment says that no review results were found only when there are no review results at all. The Actions job status is the only signal in the mixed case.

Artifacts have these retention periods: `<kind>-<reviewer>-review` 7 days, `metrics` 30 days.

## Permissions and pinning

- Top-level `permissions: {}`. `detect` and the `review` legs have `contents: read`. `report` adds `actions: read`, `pull-requests: write` and `issues: write`. `app-build` has `contents: read`.
- Every checkout and action is pinned to a full commit SHA with a version comment.
- Checkouts use `persist-credentials: false`.
- `ANTHROPIC_API_KEY` is set only in the `claude` review step, and `COPILOT_GITHUB_TOKEN` only in the `openai` review step. `LANGFUSE_*` secrets are set only in the final `report` step.

## Configuration

| Setting | Source | Default | Notes |
|---|---|---|---|
| `REVIEW_BUDGET_USD` | Repository variable | `0.5` | Read by `agent-review.mjs` as `Number(...)`. Applies to Claude calls. |
| `REVIEW_MODEL` | Repository variable | `claude-sonnet-5-5` | Passed by the workflow as `vars.REVIEW_MODEL`; an empty value uses the fallback. |
| `REVIEW_MODEL_2` | Repository variable | `gpt-5.3-codex` | Model for the Copilot reviewer. |
| `REVIEW_COPILOT_MAX_CREDITS` | Repository variable | `1` | Passed as `--max-ai-credits`. Must be positive. |
| `REVIEW_LABELS` | Workflow `env` from the PR labels | none | Carries the `model:*` labels that override the model. |
| `LANGFUSE_HOST` | Repository variable | none | Used only by the final report step. |
| `ANTHROPIC_API_KEY` | Secret | none | Required for the `claude` review leg. |
| `COPILOT_GITHUB_TOKEN` | Secret | none | Required for the `openai` review leg. Without it the leg records `skipped`. |
| `CLAUDE_CODE_VERSION` | Workflow `env` | `2.1.340` | Keep in step with the other workflows that run the CLI. |
| `KEEP_RUNS` | Environment | unset | If set, review copies are kept under `RUNNER_TEMP/skill-runs` for debugging. |

## Operational notes

- A PR with several changed plans runs several reviews in one review leg. Watch the leg's 15-minute limit as well as the per-call budget.
- Changing a review skill or prompt changes the behavior of every future run without a workflow change, because the skill is read from the base commit. A change to `prompts/agent-review-ci.md` or to a skill takes effect after the PR that carries it is merged.
- Changing the Copilot or Claude CLI pin, or a model default, changes every future run. These pins live in the workflow file, so they are reviewed like any other workflow change.
- Changing `app/setup.sh` or `app/check.sh` changes the build for every PR that touches `app/`, and a broken `setup.sh` fails the `app-build` run before any check runs. `report` then shows the build as `failure`.
- If the `app-build` run does not finish within the polling window, the comment shows the build as unavailable even though the build may still complete later.
- Review verdicts are advice. `changes` or `reject` do not stop a merge, so a reviewer must read the comment.
- The repository has no unit tests for `agent-review.mjs`, `app-report.mjs` or `to-langfuse.mjs`; they are checked by running the workflow on a PR.

## Related pages

- [Trust boundaries](../concepts/trust-boundaries.md) explains why the scripts come from the base, the PR is data, and secrets are scoped to single steps.
- [Verdicts, severity levels, and metrics](../concepts/verdicts-and-metrics.md) lists the verdict values and the `metrics.json` schema.
- [CI scripts toolchain](../architecture/ci-scripts-toolchain.md) describes `agent-review.mjs`, `app-report.mjs` and `lib/` helpers in detail.
- [Claude Code CLI integration](../integrations/claude-code-cli.md) covers the pinned CLI and the flags used for review calls.
- [GitHub Copilot CLI second reviewer](../integrations/copilot-cli-review.md) covers the Copilot reviewer, its flags and its model choice.
- [Langfuse tracing](../integrations/langfuse-tracing.md) covers the trace format and the closed-PR scoring.
- [Plans and handoff artifacts](../concepts/plans-and-handoff-artifacts.md) describes the `.plans/` files that the plan review reads.
- [Skill check pipeline](skill-check-pipeline.md) covers the sibling workflow for skill changes.
- [Ticket to PR](../workflows/ticket-to-pr.md) describes the delivery flow that produces the PRs this pipeline reviews.
- [Rezerwo app](../app/rezerwo-app.md) describes the application that `app-build` compiles and tests.
- [Repository overview](../architecture/repository-overview.md) places `app-check` and `app-build` among the other workflows.
- [Cost and limits](cost-and-limits.md) describes the budgets that apply across the CI pipelines.
