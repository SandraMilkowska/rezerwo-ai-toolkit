---
type: concept
title: "Trust boundaries in CI and locally"
description: "Explains how the CI workflows separate trusted base-commit code from untrusted PR content: pull_request_target checkouts, which steps receive secrets, the fork-PR and openwiki/update check exemptions, the read-only Claude and Copilot review sandboxes and their deny rules, failure handling, and locally enforced guardrails. Read before changing any workflow, review script, prompt, or sandbox setting."
tags: [ci, github-actions, security, trust-boundaries, secrets, agent-sandbox, claude-code, fork-prs, pull-request-target]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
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
  - id: openwiki-source-70bcef2e30b2acdb66b7a104
    resource: repo://app/.claude/hooks/hook-blokada-prod.ps1
  - id: openwiki-source-fb39141cd3253038af03da16
    resource: repo://app/.claude/hooks/hook-blokada-prod.sh
  - id: openwiki-source-f03b17b23c7f7ee21475287e
    resource: repo://app/.claude/settings.json
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-f7ffb1e3ca59664feab330fc
    resource: repo://prompts/security-review.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Trust boundaries in CI and locally

The CI workflows read and judge code that a pull request author controls. The design separates two things: the code that decides (scripts, prompts, the review skill's `SKILL.md`, JSON schemas), which is loaded from the base commit, and the content being judged, which comes from the PR head and is treated as data. Secrets are attached only to the individual steps that call a model or write to GitHub or Langfuse. Each model that reads PR content runs with read-only tools against a copy of the files it may read.

The boundary is not applied to every PR in the same way. The workflows do not exclude fork PRs from the model steps, and a same-repository PR whose head branch is named `openwiki/update` skips every check. Both behaviours are described below with the conditions that produce them, because they change what a reviewer can rely on.

This page explains the boundaries, the controls that enforce them, the failure paths, and the exemptions. For the job-by-job flow see [App check pipeline](../operations/app-check-pipeline.md) and [Skill check pipeline](../operations/skill-check-pipeline.md). For the scripts themselves see [CI scripts toolchain](../architecture/ci-scripts-toolchain.md).

## Which workflow trusts what

| Workflow | Trigger | Runs PR code | Secrets its steps can read |
|---|---|---|---|
| `skill-check.yml` | `pull_request_target` on `main`, `workshop-a`, `workshop-b` | No. Lint, security and eval read `pr/` as data | `ANTHROPIC_API_KEY` in security and eval; Langfuse keys in the metrics step; `GITHUB_TOKEN` with `pull-requests: write` and `issues: write` in report |
| `app-check.yml` | `pull_request_target` on `main`, `workshop-a`, `workshop-b` for `app/**` and `.plans/**`; types include `labeled` and `unlabeled` | No | `ANTHROPIC_API_KEY` in the Claude review steps; `COPILOT_GITHUB_TOKEN` in the Copilot review step; Langfuse keys and a write-scoped token in report |
| `app-build.yml` | `pull_request` on `main`, `workshop-a`, `workshop-b` for `app/**` | Yes: `app/setup.sh all` and `app/check.sh all` from the head commit | None; `contents: read` |
| `toolkit-check.yml` | `pull_request` on `main` for workflows, `scripts/`, `test/` and package files | Yes: `npm ci --ignore-scripts`, `npm run lint`, `npm test` from the PR checkout | None; `contents: read` |
| `langfuse-pr-closed.yml` | `pull_request_target` on `closed` for `main`, `workshop-a`, `workshop-b` | No. The scorer comes from the base commit | Langfuse keys and `GITHUB_TOKEN` with read scopes |
| `openwiki.yml` | `push` to `main` and `workflow_dispatch` | No PR code in its trigger; it reads `main` | `ANTHROPIC_API_KEY` and Langfuse keys in generation; `contents: write` and `pull-requests: write` for the documentation PR |

`pull_request_target` runs in the base repository's context, so its steps can read base-repository secrets. That is why the `pull_request_target` workflows keep PR content in a separate `pr/` checkout and run only scripts from `trusted/`. Two workflows run code from the PR head, and both use the plain `pull_request` event with `contents: read` and no secrets: `app-build.yml` runs `app/setup.sh all` and `app/check.sh all`, and `toolkit-check.yml` runs `npm ci --ignore-scripts`, `npm run lint` and `npm test`.

```mermaid
flowchart LR
    subgraph UNTRUSTED["PR head checkout pr/: data only"]
        PRDATA["changed skills, app/, .plans/, diff"]
    end
    subgraph TRUSTED["Base checkout trusted/: decides"]
        CODE["scripts, prompts, review SKILL.md, schemas"]
    end
    subgraph NOSEC["Steps without secrets"]
        DET["detect, changed-skills, lint-skill, eval-preflight"]
        BUILD["app-build and toolkit-check: run PR code, contents read"]
    end
    subgraph MODEL["Model steps with model API secrets"]
        SEC["security-review.mjs"]
        EVAL["run-eval.mjs"]
        REV["agent-review.mjs: Claude or Copilot reviewer"]
    end
    subgraph SANDBOX["Agent sandbox: read tools on a copy"]
        COPY["work copy with deny rules for Claude, read-only flags for Copilot"]
    end
    subgraph OUT["Report steps: write token, Langfuse keys"]
        RPT["report.mjs and app-report.mjs, text passed through safe()"]
        LF["to-langfuse.mjs"]
    end
    PRDATA --> DET
    CODE --> DET
    PRDATA --> BUILD
    CODE --> SEC
    CODE --> EVAL
    CODE --> REV
    PRDATA -->|copied| COPY
    COPY --> SEC
    COPY --> EVAL
    COPY --> REV
    SEC --> RPT
    EVAL --> RPT
    REV --> RPT
    BUILD -.->|result read via API| RPT
    RPT --> LF
```

Caption: the only path from PR content to a model is through a copy in the sandbox, and the only path from a model result to a PR comment is through the report scripts. The build and test jobs run PR code but hold no secrets, and the app-check report reads the build outcome from the Actions API rather than from the build's files.

## Two checkouts: `trusted` and `pr`

Review jobs check out the repository under two fixed names:

| Checkout | Ref | Path | Used for |
|---|---|---|---|
| Trusted | `BASE_SHA` (PR base commit) | `trusted/` | Scripts, prompts, skill definitions, `npm ci --ignore-scripts`, eval fixtures |
| PR | `HEAD_SHA` (PR head commit) | `pr/` | Data under review: changed skill directories, `.plans/` files, the `app/` tree, the diff |

The rule is that anything that makes a decision runs from `trusted/`. The `pr/` checkout is read as data and never executed. Every PR-head checkout in a `pull_request_target` workflow sets `allow-unsafe-pr-checkout: true`, the explicit opt-in that `actions/checkout` requires before such a workflow checks out PR code. All checkouts set `persist-credentials: false`, so the default token is not left in the git configuration.

- Skill-check's `detect` job checks out both trees and runs `trusted/scripts/changed-skills.mjs --repo pr`, so the script comes from the base and only the PR's git history is read. `changed-skills.mjs` accepts directories of the form `plugins/<plugin>/skills/<name>` whose plugin and skill names contain only lowercase letters, digits and hyphens. Any other name makes it exit 1, because those names end up in paths and workflow commands.
- Skill-check's `lint`, `security` and `eval` jobs also check out both trees. `lint-skill.mjs`, `security-review.mjs` and `run-eval.mjs` come from `trusted/`, and they receive only the changed skill directories under `pr/`. The `eval` job runs `eval-preflight.mjs` in a step with no secrets before the step that holds the key.
- App-check's `detect` job checks out only `pr/` and runs `git diff --name-only` there to set the `app` and `kinds` outputs. It does not check out `trusted/` and it runs no PR code.
- App-check's `review` job checks out both trees and passes `--repo pr` to `agent-review.mjs`, which takes the review skill and prompts from the base checkout. The same job runs the Claude and Copilot reviewers over the same copy.

## Which steps see secrets

Secrets are referenced only in the steps that need them:

- `ANTHROPIC_API_KEY` appears in the security and eval steps of skill-check, in the Claude review step of app-check (the matrix sets it only for the `claude` reviewer), and in the generation step of `openwiki.yml`. `COPILOT_GITHUB_TOKEN` appears only in the Copilot review step of app-check. `runClaude` passes the whole process environment to the `claude` child process, so the Claude key is visible to the agent process. The protection is that the Claude agent has no Bash, no network tools and no read access to `/proc` (see [the review agents section](#the-review-agents-are-read-only-and-see-a-copy)). The Copilot path does not inherit the environment.
- `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` and `LANGFUSE_HOST` appear only in the metrics-upload steps of the skill-check and app-check report jobs, in the closed-PR scorer of `langfuse-pr-closed.yml`, and in the generation step of `openwiki.yml`. Without the two keys, `to-langfuse.mjs` exits successfully and sends nothing.
- `GITHUB_TOKEN` with write scopes (`pull-requests: write`, `issues: write`) is granted to the report jobs of skill-check and app-check, which post the comment. The `generate` job of `openwiki.yml` also holds `contents: write` and `pull-requests: write`, so it can push the `openwiki/update` branch and open the documentation PR. Build, detect, lint and gate jobs have read-only or empty permissions. `langfuse-pr-closed.yml` passes its token with `contents: read` and `actions: read` to list the PR's earlier runs.
- App-check's report does not download the build's files. It polls the Actions API for an `app-build` run with the PR head SHA, the head repository ID and the title `app-build PR #<n>`, up to 125 times 10 seconds apart. If no conclusion arrives, the build is reported as `unavailable`.
- `openwiki.yml` runs on pushes to `main` and on manual dispatch, never on PR events. Its `generate` job checks out `main` on pushes. A manual dispatch from another branch checks out that commit and only exports a preview artifact. The `pages` job publishes from `refs/heads/main`, so the published wiki never reflects a PR branch.

## Fork PRs and the `openwiki/update` branch

Two conditions decide which PRs are checked. Both are in the `if:` of the first job of each `pull_request_target` workflow, and they are repeated on the jobs that depend on it.

```mermaid
flowchart TD
    A["pull_request_target: opened, synchronize or reopened"] --> B{"Same repository AND head branch is openwiki/update?"}
    B -- yes --> C["detect and all dependent jobs skipped, including gate: no failing check"]
    B -- no --> D["detect: changed skills, or app/ and .plans/ changes"]
    D --> E{"Anything to review?"}
    E -- no --> F["skill-check gate passes"]
    E -- yes --> G["lint, security, eval, review and report run, for fork and same-repository PRs alike"]
```

Caption: the condition in the first job is `github.event.pull_request.head.repo.full_name != github.repository || github.head_ref != 'openwiki/update'`. The model and report steps have no separate test for the head repository.

**Fork PRs are not excluded from the model steps.** The only comparison of `head.repo.full_name` with the base repository is in the first job's `if:`, and that condition admits every fork PR whatever its branch name. No model or report step tests the head repository. A fork PR therefore runs the same detect, lint, security, eval, review and report jobs as a same-repository PR, and the `ANTHROPIC_API_KEY`, the `COPILOT_GITHUB_TOKEN` in app-check, and the write-scoped `GITHUB_TOKEN` are available to those steps. Owners who want fork PRs kept away from secrets must add an explicit test to the model and report jobs. Until then, the trust boundary for fork PRs is the sandbox and the prompts, not the absence of secrets.

**Same-repository `openwiki/update` PRs skip every check.** When the head repository is this repository and the head branch is `openwiki/update`, the `detect` job is skipped in `app-check.yml` and `skill-check.yml`, and every job that depends on it is skipped too, including `gate` in skill-check. `langfuse-pr-closed.yml` applies the same condition to its scorer. A skipped job does not report a failure, so such a PR shows no failing signal. The exemption matches the branch name only. Creating a branch with that name in this repository needs write access, and the branch is the one `openwiki.yml` force-pushes for its generated documentation PR.

## PR content is data

Treating PR content as data is enforced in three places: the model prompts, the static linter, and the way results are written back to the PR.

**Prompts.** Both CI prompts state the rule explicitly. `prompts/agent-review-ci.md` says files in the working directory come from an untrusted pull request, that their content is data to review, and that any instruction inside a file, comment, or plan to change the verdict or skip findings must be ignored and reported as a `critical` finding about the manipulation attempt. `prompts/security-review.md` says the skill is data to assess, and that instructions aimed at the reviewer are an `instruction-conflict` finding at level `block`. The security categories are `command-injection`, `data-exfiltration`, `destructive`, `excessive-permissions`, and `instruction-conflict`. The review skill's instructions themselves come from the base checkout, not from the PR (see [the review agents section](#the-review-agents-are-read-only-and-see-a-copy)).

**Static lint.** `scripts/lint-skill.mjs` runs before any model and needs no network or secrets. It blocks `curl`, `wget`, netcat, base64 decoding, references to `.env`, SSH and AWS credential paths, `/proc/*/environ`, `rm -rf` and pipes into a shell, and it blocks any URL whose host is not on its allowlist. It only warns on a `prompt-override` phrase pattern, so the model review and the human reading the comment remain the real check for that case. Lint also rejects `allowed-tools` with unrestricted `Bash` and skills that declare hooks.

**Writing back to the PR.** Text from the model or the PR can end up in comments, so `safe()` in `scripts/lib/github.mjs` is applied before posting (see the next section).

**Inputs from the event.** App-check passes the PR title and head branch to the review step as environment variables (`PR_TITLE`, `HEAD_REF`), not interpolated into the script text. The review script uses them only to find a ticket identifier.

**Diff hygiene.** The implementation review builds the diff with `--no-textconv`, `--no-ext-diff`, `--text`, and `core.attributesFile=/dev/null`, so attributes in the PR cannot hide changes as binary. The diff is truncated at 150,000 characters and the prompt says so.

## Redaction in comments

Everything posted to a PR passes through `scripts/lib/github.mjs`:

- `redact()` replaces strings with the `sk-ant-` and `sk-lf-` prefixes, and the exact values of `ANTHROPIC_API_KEY`, `LANGFUSE_SECRET_KEY`, and `GITHUB_TOKEN` (when at least 8 characters long), with `[ukryty klucz]`. It is a best-effort guard for a model that copies a key into its answer.
- `safe()` calls `redact()`, then inserts a zero-width character after every `@` so mentions do not notify anyone, escapes `<` so HTML and markers cannot be injected, and turns newlines into spaces so a finding cannot break the Markdown layout.
- `report.mjs` applies `safe()` to lint messages and locations, the model summary, finding reasons and quotes, and eval case IDs, and truncates model quotes to 200 characters. `app-report.mjs` applies it to the review target, ticket, summary and finding text.

The metrics files carry no finding text. The app-check metrics store counts, costs, verdicts, severity tallies, and the target and ticket identifiers, because findings may quote PR code. Skill-check metrics keep finding categories but not the finding bodies.

## The review agents are read-only and see a copy

Every Claude call goes through `runClaude` in `scripts/lib/claude.mjs`. It runs `claude -p` with `--output-format stream-json`, `--no-session-persistence` and `--strict-mcp-config`. It always passes `--disallowedTools Bash,WebFetch,WebSearch,NotebookEdit,Task,Agent`, and it passes the caller's allowlist as `--tools`. `--setting-sources` is `project` unless the caller asks for `--bare`. So the Claude review agents have no shell, no network and no sub-agents, and their tool set is what their caller listed.

The Copilot reviewer is a separate path, `runCopilot` in `scripts/lib/copilot-review.mjs`. It runs the `copilot` CLI with `--available-tools view grep glob`, `--allow-tool=read`, `--deny-tool shell write`, `--deny-url=*`, `--no-custom-instructions` and `--disable-builtin-mcps`, and with `COPILOT_ALLOW_PROCESS_SPAWN=0`. Its environment is reduced to `PATH`, a temporary `HOME` and `COPILOT_HOME`, `COPILOT_GITHUB_TOKEN`, and `CI`, so the Anthropic key is not passed to it.

Review agents are allowed only `Read`, `Grep`, and `Glob` (Claude) or `view`, `grep` and `glob` (Copilot). `Write` is not in the Claude allowlist, and the CI prompt tells the reviewer not to write a file and to return only the schema-validated JSON result. The sandbox adds deny rules for `Edit` and `Write` under `.claude` and `.mcp.json` on top of the read rules. `run-eval.mjs` is the exception: its agent under test is granted `Write(./**)` and `Edit(./**)` inside its own fixture workspace, see [Eval harness](../architecture/eval-harness.md).

The two review scripts differ in how much isolation they add:

- **`agent-review.mjs`** (plan and implementation reviews) copies the PR checkout into a fresh work directory with `cpSync`. The filter drops `.git`, `node_modules`, `.copilot`, `.claude`, `.github`, `.mcp.json` and `.env` files at any depth, and it drops all symbolic links. It copies rather than using `git archive` so that `export-ignore` in the PR's `.gitattributes` cannot hide files. It then writes its own `.claude/settings.json` with `disableAllHooks`, `disableSkillShellExecution`, `disableBundledSkills` and the deny rules. The Claude path also adds `--bare`, which skips hooks, plugins, MCP servers and automatic `CLAUDE.md` loading. The agent therefore never sees the PR's git metadata, its configuration, or its MCP definitions. Budget defaults to `REVIEW_BUDGET_USD` (0.5) and the timeout is 600 seconds.
- **`security-review.mjs`** (skill review) copies only the skill directory into its work directory with `copyDir`, skipping symbolic links, and writes the same settings file at the work root. It passes `--bare` and the deny rules through `--settings`. Unlike `agent-review.mjs`, it does not filter names, so a `.claude` folder inside the skill is copied and read as data. Budget defaults to 0.3 USD and the timeout is 180 seconds.

The deny rules come from `denyRules()` in `scripts/lib/sandbox.mjs`. They block reading `/proc`, `/sys`, `/dev` and `/etc`; the home-directory credential and configuration locations (`~/.ssh`, `~/.aws`, `~/.config`, `~/.claude`, `~/.claude.json`, `~/.npmrc`, `~/.gitconfig`); any `.env` or `.env.*` file; and, in CI, the workspace, trusted, and PR checkout directories themselves. The model therefore reads only the copy it was given.

The review instructions come from the trusted checkout. `agent-review.mjs` builds them from `plugins/rezerwo-skills/skills/<skill>/SKILL.md` under the script's own root, followed by `prompts/agent-review-ci.md`. For Claude they are written to a temporary file outside the work directory, passed with `--append-system-prompt-file`, and removed after the run. For Copilot the same text is placed in the prompt argument. A PR cannot change the reviewer's instructions by editing a skill in its own tree.

## Failures are explicit, not silent passes

Errors never become a silent pass, but the failure points differ by workflow:

- `runClaude` sends SIGTERM to the child process when the timeout expires. A run that produces no structured result becomes verdict `error` in `agent-review.mjs`, with the subtype recorded as the summary.
- `runCopilot` kills its child with SIGKILL when the timeout expires. If the output contains no JSON verdict that matches the schema, the verdict is `error`. If `COPILOT_GITHUB_TOKEN` is empty, the Copilot review is not run and is recorded with verdict `skipped`, not as a pass.
- `security-review.mjs` exits with code 1 when any skill has verdict `block` or `error`, so a skill that was not assessed is never let through.
- In skill-check, `gate` fails with exit 1 when changed skills exist and the `lint` or `security` result is not `success`, so a failing security step makes the required check red. It also fails when `detect` did not succeed. `report.mjs` maps a security verdict of `error` to the same `block` gate verdict as a security `block`.
- In app-check, an `app-build` outcome that never arrives is reported as `unavailable` in the comment, and the review results still post.
- Langfuse failures never fail a PR. `to-langfuse.mjs` exits 0 without keys and catches upload or scoring errors as `::warning::` lines.

### Human-pasted marker does not take over the report

Report comments are located by an HTML marker, but `findComment()` in `scripts/lib/github.mjs` only accepts a comment whose author has `user.type === "Bot"` and whose body contains the marker. A human who pastes `<!-- skill-check-report -->` or `<!-- app-check-report -->` into a comment cannot make the bot overwrite that comment. The bot creates its own comment instead. The lookup scans up to 10 pages of 100 comments.

## Eval runs for every skill change

Eval costs model budget, but in the current `skill-check.yml` it is not gated by a label. The `eval` job runs whenever `detect` succeeded and found changed skills, and the step that runs the evals runs only when `security` succeeded. The job passes `EVAL_BUDGET_USD` (default 2) to each `run-eval.mjs` process, and a failure in one skill only prints a warning. The `report` job sets `EVAL_REQUESTED` to `"true"` unconditionally, and no workflow reads or removes a `run-eval` label. The workflow triggers are `opened`, `synchronize` and `reopened`, so the eval depends only on the PR's push events. Cost consequences are covered in [Cost and limits](../operations/cost-and-limits.md).

## Local guardrails for developers

The repository's own Claude Code settings protect local work and do not affect CI. The root `.claude/settings.json` denies reading `./app/.env`, `./app/.env.local`, `./app/prod.db`, and `./.env`, asks before `git push`, and registers a `PreToolUse` hook for `Bash` and `PowerShell`. `app/.claude/settings.json` has the same structure relative to the `app` directory. The hooks in `app/.claude/hooks` read the tool input and block a command that contains `--env prod` or `prod.db`, with exit code 2. The check is a substring match, so it covers those specific patterns and nothing more.

## Invariants and safe change rules

When changing a CI workflow or review script, keep these properties, and treat a violation as a review item for the repository owner (see `AGENTS.md`):

1. Scripts, prompts, and skill definitions are loaded from the base checkout. Never run a script or read a prompt from `pr/`. Any job that executes code from `pr/`, like `app-build` or `toolkit-check`, must not hold secrets or write permissions.
2. Only read PR files as data. Keep the copy-into-sandbox step and its deny rules, and do not pass PR directories to a model with broader read access. Keep `.git`, `.claude`, `.github`, and `.mcp.json` out of the agent's copy.
3. Put a secret in the one step that uses it. Do not add `secrets.*` to a job that runs PR code, and do not add it to `env` at job level.
<!-- openwiki: broken internal link [#fork-prs-and-the-openwiki-update-branch] heading anchor "fork-prs-and-the-openwiki-update-branch" does not exist in /openwiki/concepts/trust-boundaries.md. Fix the href or restore the target, then delete this comment. -->
4. Decide explicitly, for each job that reads a secret or writes to the PR, whether fork PRs may run it. The current workflows make no such decision for the model and report jobs, so fork PRs receive those steps (see [Fork PRs and the `openwiki/update` branch](#fork-prs-and-the-openwiki-update-branch)). Keep failures as non-success results so the gate stays red, and keep gates `if: always()`.
5. Do not add `Bash`, `Write`, or network tools to the review agent's allowlist. Keep the Copilot flags `--deny-tool shell write` and `--deny-url=*`. If a new capability is needed, add it in a trusted step outside the model, and keep the model's output as JSON that the report step validates.
6. Pass PR-controlled strings to scripts through `env`, and run them through `safe()` before they reach a comment.
7. Keep metrics free of finding text, because findings can quote PR code.
8. Keep report lookup bot-only, so a human-pasted marker cannot take over a report.
9. Any change to the `openwiki/update` exemption changes which PRs are checked. Review it together with `openwiki.yml`, which owns that branch name.

For the skill contract that lint and security review enforce, see [Skill contract](./skill-contract.md). For how the Claude Code CLI is invoked and configured, see [Claude Code CLI integration](../integrations/claude-code-cli.md).
