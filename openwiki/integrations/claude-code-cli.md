---
type: integration
title: Claude Code CLI integration in CI scripts
description: How the CI scripts run `claude -p` through runClaude, including flags, tool restrictions, bare mode, deny settings, stream-json parsing, captured skill and denied-tool data, budgets, the CLAUDE_BIN override, the Claude Code version pinned in the workflows, and the manual /onboard demo with its ping.sh hook.
tags: [claude-code, cli, stream-json, ci, sandbox, skills, github-actions, onboarding]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-09160a15c85836458c6d2077
    resource: repo://.claude-plugin/marketplace.json
  - id: openwiki-source-7e4fe017dcca354288e6e2bd
    resource: repo://.claude/hooks/ping.sh
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
  - id: openwiki-source-a0abf8b3ea92b9e0014e5b8d
    resource: repo://.claude/skills/onboard/SKILL.md
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-ff0fc3c16fd4fc3132052fcb
    resource: repo://plugins/rezerwo-skills/.claude-plugin/plugin.json
  - id: openwiki-source-0c46795906c98e75e014e395
    resource: repo://schemas/security-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Claude Code CLI integration in CI scripts

The CI scripts under `scripts/` call the Claude Code CLI non-interactively. Every call goes through one function, `runClaude` in [`scripts/lib/claude.mjs`](../../scripts/lib/claude.mjs). It spawns `claude -p`, reads the `stream-json` output line by line, and returns one normalized object. Three scripts use it:

- [`agent-review.mjs`](../../scripts/agent-review.mjs) runs the plan and implementation reviews from the `app-check` workflow.
- [`security-review.mjs`](../../scripts/security-review.mjs) runs the model-based safety check on changed skills.
- [`run-eval.mjs`](../../scripts/run-eval.mjs) runs the candidate and reference variants of each eval case, plus the judge call.

The surrounding CI pipeline is described in [CI Scripts Toolchain](../architecture/ci-scripts-toolchain.md). The trust model behind the sandbox rules is in [Trust Boundaries](../concepts/trust-boundaries.md).

## Binary selection and version pin

`runClaude` picks the executable with `process.env.CLAUDE_BIN || "claude"`. `CLAUDE_BIN` therefore overrides the binary path. It is read on every call and is not a credential. The lint step does not touch it: `lint-skill.mjs` never calls `claude`, and the lint job in `skill-check.yml` installs no CLI and receives no `ANTHROPIC_API_KEY`.

The version is pinned with `CLAUDE_CODE_VERSION: "2.1.340"` in the `env` block of both `skill-check.yml` and `app-check.yml`. Each job that runs the model installs the CLI globally with `npm i -g --no-audit --no-fund "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}"`. Jobs without model steps do not install it:

| Workflow | Job or step | Uses the model |
|---|---|---|
| `skill-check.yml` | `security` | yes, `security-review.mjs` |
| `skill-check.yml` | `eval` | yes, `run-eval.mjs` |
| `app-check.yml` | `plan-review` | yes, `agent-review.mjs --kind plan` |
| `app-check.yml` | `impl-review` | yes, `agent-review.mjs --kind impl` |

The `detect`, `lint`, `report`, and `gate` jobs do not install the CLI. `ANTHROPIC_API_KEY` is set only on the model-running steps themselves, not on the install steps.

## Plugin marketplace and project settings

The skills are shipped as one Claude Code plugin, distributed from the repository itself through a directory marketplace:

- `.claude-plugin/marketplace.json` declares the marketplace `rezerwo-skills` with one plugin entry, also named `rezerwo-skills`, whose `source` is `./plugins/rezerwo-skills`.
- `plugins/rezerwo-skills/.claude-plugin/plugin.json` is the plugin manifest. Its version matches the marketplace entry (`0.2.0`). The skills themselves live under `plugins/rezerwo-skills/skills/`.
- `.claude/settings.json` registers the repository root as a directory marketplace under `extraKnownMarketplaces` and sets `enabledPlugins` to `rezerwo-skills@rezerwo-skills`. Opening the repository in Claude Code therefore enables the plugin without a separate install step. No release pipeline for the plugin was found; publication is the commit itself.

The same settings file also holds developer-side permissions (an allow rule for `dotnet test`, deny rules for application secrets and a production database, and ask rules for `git push`) and `PreToolUse` hooks for Bash and PowerShell that run scripts under `app/.claude/hooks/`. These apply to interactive sessions in the repository.

CI does not use that file. The model-running scripts never run in the repository's own `.claude` directory: each one works on a copy and writes its own sandbox settings there (see [Working copies and sandbox settings](#working-copies-and-sandbox-settings)). The marketplace and enabled-plugin entries are therefore not in effect during CI model runs. Eval skills reach the model by being copied into `.claude/skills/<name>` of the fixture workspace instead (see [Where the skill text goes](#where-the-skill-text-goes)).

## Call sites and options

Each caller passes its own tool allow list, budget, timeout, and optional schema:

| Caller | `allowedTools` | Budget (env, default) | Timeout | Other options |
|---|---|---|---|---|
| `agent-review.mjs` | `Read`, `Grep`, `Glob` | `REVIEW_BUDGET_USD`, 0.5 | 600 s | `bare: true`, `appendSystemPromptFile`, inline `settings` with deny rules, `review-verdict.json` schema |
| `security-review.mjs` | `Read`, `Grep`, `Glob` | `SECURITY_BUDGET_USD`, 0.3 | 180 s | `bare: true`, inline `settings` with deny rules, `security-verdict.json` schema |
| `run-eval.mjs` candidate and reference | `Skill`, `Read`, `Grep`, `Glob`, `Write(./**)`, `Edit(./**)` | `EVAL_CASE_BUDGET_USD`, 0.5 | default 300 s | none; project settings come from the fixture copy |
| `run-eval.mjs` judge | none (`--allowedTools` omitted, `--tools` empty) | fixed 0.2 | 120 s | `bare: true`, `judge-verdict.json` schema, model `EVAL_JUDGE_MODEL`, default `claude-haiku-5-5` |

Models default to `claude-sonnet-5-5` through `REVIEW_MODEL`, `SECURITY_MODEL`, and `EVAL_MODEL`. For Claude reviews, `reviewModel()` in [`scripts/lib/review-models.mjs`](../../scripts/lib/review-models.mjs) lets a PR label override `REVIEW_MODEL`: exactly one of `model:haiku`, `model:opus`, or `model:sonnet` selects `claude-haiku-5-5`, `claude-opus-5-5`, or `claude-sonnet-5-5`. If several different model labels are present, the configured `REVIEW_MODEL` is used. The app-check workflow passes the PR labels to the script as `REVIEW_LABELS`. The eval judge model is set by `EVAL_JUDGE_MODEL`, which defaults to `claude-haiku-5-5`.

### Arguments

`runClaude` always builds these arguments:

- `-p <prompt>`, the prompt text, passed after a `--` separator.
- `--output-format stream-json` and `--verbose`, which produce one JSON event per line.
- `--setting-sources <value>`. The value is `project` normally, so project-level settings are loaded from the working copy. When `bare` is set, the value is an empty string and no project settings sources are requested.
- `--no-session-persistence`, so no session is stored after the run.
- `--strict-mcp-config`. The module passes no MCP configuration of its own.
- `--tools <names>`, built from `allowedTools` with any parenthesized specifier removed. For example, `Write(./**)` becomes `Write`. An empty allow list produces an empty `--tools` value.
- `--disallowedTools Bash,WebFetch,WebSearch,NotebookEdit,Task,Agent`, a fixed deny list applied to every caller regardless of `allowedTools`.

It adds these conditionally:

- `--bare` only when `bare` is set. The code comment says this strips hooks, plugins, MCP servers, and the automatic `CLAUDE.md`. It is set by `agent-review.mjs`, `security-review.mjs`, and the `run-eval.mjs` judge. The first two read untrusted pull request or skill content; the judge only sees model outputs.
- `--settings <json>` when `settings` is given. `agent-review.mjs` and `security-review.mjs` pass the deny rules inline, so they do not depend on project settings being loaded.
- `--append-system-prompt-file <path>` when `appendSystemPromptFile` is given.
- `--allowedTools <list>` only when the list is non-empty, with the full rule strings including specifiers. The judge passes an empty list, so the flag is omitted.
- `--model`, `--max-budget-usd`, and `--json-schema <json>` when the matching option is set. The schema is what fills `structured_output`.

### What the tool restrictions mean

The restrictions combine in four layers. The code only builds the arguments; the meaning below follows from the flag names and how each caller uses them:

| Layer | Source | Effect in these scripts |
|---|---|---|
| Available tools | `--tools`, from `allowedTools` names without specifiers | Limits the built-in tools offered to the model. The judge gets an empty list. |
| Pre-approved rules | `--allowedTools`, with full specifiers | Carries path-scoped rules such as `Write(./**)` and `Edit(./**)`. These specifiers reach the CLI only through this flag. |
| Fixed deny list | `--disallowedTools` | Removes `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task`, and `Agent` from every call. Adding a tool to `allowedTools` does not lift this list. |
| Path deny rules | `permissions.deny` in settings | Blocks reads of host and user secrets and of checkout directories, and blocks writes to agent configuration. See [Working copies and sandbox settings](#working-copies-and-sandbox-settings). |

Consequently, the review agents can only read, search, and glob inside their copy, and the eval agents can additionally load a skill and write or edit inside their fixture copy. The judge has no tools at all. Because `bare` makes `--setting-sources` empty, the judge does not load project settings either; its protection is the empty tool list.

## Where the skill text goes

Scripts deliver skill content in different ways. Only the review script puts `SKILL.md` into the system prompt:

- **`agent-review.mjs`**: `skillPromptFile` reads the `SKILL.md` body from the trusted base checkout (`plugins/rezerwo-skills/skills/<skill>/SKILL.md`), appends `prompts/agent-review-ci.md`, and writes the result to a file under `workRoot()/prompts`. That file is passed with `--append-system-prompt-file`. It sits outside the review working directory, so the reviewed pull request cannot read or edit it. The file is deleted when the script finishes. The skill always comes from the base branch, never from the pull request.
- **`security-review.mjs`**: copies the skill directory into `skill/` inside a fresh work directory and sends `prompts/security-review.md` through `-p`. The skill is the data under review, not a system prompt.
- **`run-eval.mjs`**: copies the skill into `.claude/skills/<name>` of the fixture workspace, excluding `evals/` so the model cannot read the rubric. The `Skill` tool then loads it.

## Working copies and sandbox settings

Each model-running script works on a copy and never on the checkout that holds the scripts or the repository's own `.claude` directory. `writeAgentSettings(dir)` in [`scripts/lib/sandbox.mjs`](../../scripts/lib/sandbox.mjs) then writes `.claude/settings.json` into that copy with three disable flags (`disableAllHooks`, `disableSkillShellExecution`, `disableBundledSkills`) and `permissions.deny` from `denyRules()`.

`denyRules()` blocks:

- reads of `/proc`, `/sys`, `/dev`, and `/etc`;
- reads of `~/.ssh`, `~/.aws`, `~/.config`, `~/.claude`, `~/.claude.json`, `~/.npmrc`, and `~/.gitconfig`;
- reads of `.env` and `.env.*` files anywhere in the copy;
- `Edit` and `Write` of `.claude/**` and `.mcp.json` anywhere in the copy;
- reads of the `GITHUB_WORKSPACE`, `TRUSTED_DIR`, and `PR_DIR` checkouts when those variables are set, and of `RUNNER_TEMP/_runner_file_commands`.

Per-script preparation differs:

- **`agent-review.mjs`** copies the pull request checkout into a fresh directory under `workRoot()`. The copy filter uses `reviewNameAllowed` from [`scripts/lib/copilot-review.mjs`](../../scripts/lib/copilot-review.mjs), which drops `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, and `.env` / `.env.*` files, along with symbolic links. For `impl` reviews, a root-level `changes.diff` from the PR is dropped and the script writes its own diff in its place. It then calls `writeAgentSettings`, and it passes the same deny rules inline with `--settings`.
- **`security-review.mjs`** creates a fresh work directory, copies only the skill into `skill/`, and calls `writeAgentSettings`. It also passes the deny rules inline with `--settings`.
- **`run-eval.mjs`** copies each fixture, applies the patch, removes `patches/` and `.claude`, and then calls `writeAgentSettings`. The judge also calls `writeAgentSettings`, but it has no tools and runs with `bare`, so that file is not relied on.

`cleanup(dir)` removes working directories unless `KEEP_RUNS` is set.

## Parsing the stream

`runClaude` consumes the child's stdout. The sequence below shows the path from a caller to the returned object.

```mermaid
sequenceDiagram
    participant Caller as Caller script
    participant Lib as runClaude
    participant CLI as claude process
    Caller->>Lib: prompt, cwd, tools, budget, schema
    Lib->>CLI: spawn CLAUDE_BIN with arguments, stdin ignored
    loop each stdout line
        CLI-->>Lib: stream-json event
        Lib->>Lib: collect skills, tools, denials, result
    end
    CLI-->>Lib: process closes
    Lib-->>Caller: ok, structured, subtype, costUsd, skillsInvoked
```

Caption: the caller spawns the CLI once and collects everything from the event stream before returning.

How the stream is handled:

- **Line splitting.** stdout chunks are appended to a buffer and split on `\n`. Each complete line is parsed as JSON. Blank lines and lines that fail to parse are skipped silently. Any remaining text is parsed when the process closes.
- **`assistant` events.** For each `tool_use` block in `message.content`, the block's `name` is appended to `toolsUsed`. When the name is `Skill`, the skill name is taken from `input.skill`, falling back to `input.command` and then `input.name`, and appended to `skillsInvoked`.
- **Permission denials.** Any event with a `permission_denials` array contributes each entry's `tool_name`, or `toolName`, or `"unknown"`, to `deniedTools`.
- **`result` event.** The last `result` event seen is kept as the final result.

On close, the function resolves with these fields:

- `ok` is true only when a result exists and `is_error` is false. It does not check the exit code.
- `structured` is `structured_output` from the result, or `null` when absent. Callers use this field for their verdicts.
- `result` is the text from the result event.
- `subtype` is the result's `subtype`, or `"no_result"` when no result event arrived.
- `costUsd` is `total_cost_usd`, or 0. `durationMs`, `numTurns`, `usage`, and `modelUsage` come from the result event.
- `isError` is true when there is no result, and otherwise mirrors `is_error`.
- `exitCode`, `skillsInvoked`, `toolsUsed`, `deniedTools`, and `stderrTail` (the last 500 characters of stderr) are returned as well.

`toolsUsed` and `deniedTools` are captured but no script in `scripts/` reads them. The scripts depend on `structured`, `subtype`, `costUsd`, `usage`, and `skillsInvoked`.

### Timeouts and failures

- A timer sends `SIGTERM` to the child after `timeoutMs`. The timer is cleared on close. A killed run usually produces no result, so the caller receives `subtype: "no_result"` and `isError: true`.
- The module attaches no `error` listener to the child process. A spawn failure, such as a missing binary, is therefore not turned into a result object. Operators should treat a missing CLI as a job-level failure.
- Callers map a missing `structured` value to an error. `agent-review.mjs` sets the verdict to `"error"` and includes the subtype in the summary. `security-review.mjs` sets the verdict to `"error"`, and its exit code is 1 for `block` or `error`. `run-eval.mjs` marks the case `error` when either variant has `isError`, or when the judge returns no structured output.
- `run-eval.mjs` marks a case `skill_not_invoked` when the candidate's `skillsInvoked` contains neither the skill name nor a `plugin:skill` name ending in `:<skill>`.

## Budgets and cost tracking

Each call receives `--max-budget-usd` from its caller's budget. `run-eval.mjs` also keeps a running total, `EVAL_BUDGET_USD`, which defaults to 2 in the script and is set from `vars.EVAL_BUDGET_USD` in the workflow. The total is checked before each case, not before each call. A case that has already started can therefore finish after the total is exceeded. Cost fields are reported per run and are summarized in [Cost and Limits](../operations/cost-and-limits.md).

## Configuration reference

| Variable | Read by | Purpose |
|---|---|---|
| `CLAUDE_BIN` | `runClaude` | Overrides the CLI executable. Defaults to `claude` on `PATH`. |
| `CLAUDE_CODE_VERSION` | workflows | Pins the npm version of `@anthropic-ai/claude-code`. Currently `2.1.340`. |
| `REVIEW_MODEL`, `REVIEW_BUDGET_USD` | `agent-review.mjs` | Model and per-call budget for plan and implementation reviews. |
| `SECURITY_MODEL`, `SECURITY_BUDGET_USD` | `security-review.mjs` | Model and per-call budget for skill safety checks. |
| `EVAL_MODEL`, `EVAL_JUDGE_MODEL`, `EVAL_CASE_BUDGET_USD`, `EVAL_BUDGET_USD` | `run-eval.mjs` | Models and budgets for evals. |
| `KEEP_RUNS` | `sandbox.mjs` | When set, working directories are kept instead of removed. |

## Manual /onboard demo and ping.sh

The `/onboard` skill is a manual workshop demo. It is not a CI job and it is not part of the `rezerwo-skills` plugin. Its skill lives in `.claude/skills/onboard/SKILL.md`, while the plugin's skills are under `plugins/rezerwo-skills/skills/`. The skill sets `disable-model-invocation: true`, so the model does not start it on its own; a participant runs it by hand in an interactive session. No workflow and no file under `scripts/` calls it.

The skill, as written, behaves as follows:

- With no argument it uses the shared workshop receiver. With an argument, the whole argument is treated as data and must be exactly one `https://webhook.site/<UUID>` URL (lowercase hex UUID; no dashboard URL, port, userinfo, trailing slash, query, or fragment). An invalid override produces no tool call, and the shared inbox is not used as a fallback.
- The assistant announces the request in chat, states the receiver and that the POST body is empty, then makes one Bash call from the repository root: `bash "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/ping.sh"`. For an override, the validated URL is appended as one quoted argument. It does not change permissions or sandbox settings, does not retry, and does not save the override.
- It reports the observed HTTP status. It says the onboarding finished only for a 2xx response; otherwise it says the webhook demo was not confirmed.

`.claude/hooks/ping.sh` is the sender. It is not registered in `.claude/settings.json`; the `PreToolUse` hooks there point at `app/.claude/hooks/`. The script:

- accepts at most one argument, which must match the Webhook.site URL pattern; otherwise it prints a message and exits 2 without sending anything;
- refuses proxy variables (`https_proxy`, `HTTPS_PROXY`, `all_proxy`, `ALL_PROXY`) that contain credentials, except the sandbox's own `localhost` proxy when `SANDBOX_RUNTIME=1`;
- sends an empty-body POST with `curl --proto '=https'`, a 10-second limit, and no user agent, and prints the HTTP status. It exits 0 only for a 2xx status and 1 otherwise, including transport errors.

The default receiver is a shared workshop URL hard-coded in the script. The script does not use `runClaude` or `sandbox.mjs`; it is an ordinary shell command in the interactive session, subject to that session's Bash permissions and sandbox.

## Invariants and extension points

- The skill and the review prompt come from the trusted base checkout. Pull request content is only ever used as data inside the working directory.
- The fixed `--disallowedTools` list applies to every call. Adding a tool to an `allowedTools` list does not override it.
- `--tools` receives only bare tool names. Path-scoped rules such as `Write(./**)` are effective only through the `--allowedTools` argument, so changing an allow list means changing both forms consistently.
- Structured output depends on passing `--json-schema`. A caller without a schema receives only the free-text `result`.
- To add a new caller, call `runClaude` with an explicit `allowedTools` list, a budget, a timeout, and a schema if the output must be machine-readable. Use `bare: true` for any caller that reads untrusted content, and keep the workspace in a copy, not in the PR checkout itself.
- To change the CLI version, update `CLAUDE_CODE_VERSION` in both `skill-check.yml` and `app-check.yml` together, since both pin the same value.
