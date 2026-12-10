---
type: "Reference"
title: "GitHub Copilot CLI second reviewer"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---


# GitHub Copilot CLI second reviewer

The `app-check` workflow runs two independent AI reviewers on each pull request that changes `app/` or `.plans/`. Reviewer A is Claude, described in [Claude Code CLI integration](claude-code-cli.md). Reviewer B is the GitHub Copilot CLI, which uses an OpenAI model by default. Reviewer B is selected with `--reviewer openai` in [`scripts/agent-review.mjs`](../../scripts/agent-review.mjs). Its CLI call lives in [`scripts/lib/copilot-review.mjs`](../../scripts/lib/copilot-review.mjs), and its model choice lives in [`scripts/lib/review-models.mjs`](../../scripts/lib/review-models.mjs).

The name `openai` is the reviewer key in the code. The process that runs is always the Copilot CLI. The rest of the review flow (skill, schema, workspace, report) is shared with Claude. The surrounding pipeline is described in [App check pipeline](../operations/app-check-pipeline.md).

## Responsibilities

| Piece | Responsibility |
|---|---|
| `app-check.yml`, `review` job | Runs one matrix entry per (kind, reviewer). For `openai` it installs `@github/copilot@1.0.124` and passes `COPILOT_GITHUB_TOKEN`. |
| `agent-review.mjs` | Builds the workspace copy, the prompt, and the result artifact. Handles the missing-token skip. |
| `review-models.mjs` | Chooses the Copilot model from `REVIEW_MODEL_2` and `model:*` labels. |
| `copilot-review.mjs` | Spawns `copilot`, restricts its tools and environment, reads the usage file, and parses the verdict. |
| `schemas/review-verdict.json` | Defines the verdict contract that both reviewers must produce. |

## Flow

```mermaid
sequenceDiagram
  participant WF as app-check review job
  participant AR as agent-review.mjs
  participant RC as runCopilot
  participant CLI as copilot CLI
  participant PV as parseCopilotVerdict
  WF->>AR: kind and reviewer openai
  AR->>AR: reviewModel and token check
  alt token missing
    AR-->>WF: skipped result, no CLI call
  else token present
    AR->>RC: prompt, instructions, schema, workspace copy
    RC->>CLI: copilot -p with read-only flags
    CLI-->>RC: stdout and usage file
    RC->>PV: parse stdout
    PV-->>RC: verdict or null
    RC-->>AR: structured result, subtype, usage
    AR-->>WF: JSON artifact
  end
```

The diagram shows the reviewer B path. The Copilot CLI call is the only part that depends on Copilot. Everything else is the same code path that Claude uses.

## Invocation and tool restrictions

`runCopilot` runs `copilot` with `execFile` as a single headless call. The prompt is passed with `-p` and combines three parts: the review instructions (skill body plus the CI rules), the task prompt, and the verdict schema serialized inline with the text "Return only JSON matching this schema". Unlike Claude, Copilot does not get a separate system prompt file. The instructions are part of the prompt text.

The flags set the reviewer's capabilities:

- `--silent`, `--stream off`, and `--no-ask-user` make the run non-interactive. The verdict is read from the final stdout.
- `--available-tools view grep glob` and `--allow-tool=read` leave only file reading and search. The explicit `--deny-tool shell write` denies command execution and writes.
- `--deny-url=*` blocks all URL access. `--disable-builtin-mcps` disables built-in MCP servers. `--no-custom-instructions` ignores custom instruction files.
- `--trust-folder` trusts the workspace copy as `cwd`. `--no-auto-update` and `--sync-session=off` keep the run from updating the CLI or syncing sessions.
- `--model` gets the value from `reviewModel`, and `--max-ai-credits` gets the credit cap described below.

The child process gets a minimal environment, not the full runner environment. It contains `PATH`, a per-run `HOME` and `COPILOT_HOME` set to a temporary directory, `COPILOT_GITHUB_TOKEN`, and `CI=true`. It also sets `COPILOT_ALLOW_PROCESS_SPAWN=0` and `COPILOT_DISABLE_LOGIN_SHELL_ENV=1`. The temporary home is created under the work root with a `copilot-` prefix and deleted in the `finally` block, so the CLI state does not survive the call.

Reviewer B does not receive the Claude `denyRules` list. Its read-only limit comes from the Copilot CLI tool and permission flags above, together with the workspace copy described below. This is a difference to keep in mind when changing either reviewer.

## Workspace and inputs

Both reviewers read the same kind of workspace. `prepareWorkspace` in `agent-review.mjs` copies the PR checkout with `cpSync`, not `git archive`, so `export-ignore` in the PR's `.gitattributes` cannot hide files from the reviewer. The copy:

- skips names rejected by `reviewNameAllowed`: `..`, `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env`, and any `.env.*` file;
- skips symbolic links;
- for `impl` reviews, skips the PR's own `changes.diff`. The trusted diff is then written into the copy as `changes.diff`.

The implementation diff is generated from the trusted base and the PR head with `--text --no-textconv` and `core.attributesFile=/dev/null`, and it excludes `.env` files. It is capped at `MAX_DIFF_CHARS` (150 000 characters). A truncated diff is marked in the prompt. The ticket file is looked up in the copy, and the plan is referenced by path when `.plans/<ticket>.md` exists.

## Model selection

`reviewModel(reviewer, env)` picks the model for each reviewer:

- For `openai`, the configured model is `REVIEW_MODEL_2`, with the default `gpt-5.3-codex`.
- The label overrides for `openai` are `model:gpt-5.3-codex` and `model:gpt-5.4`. Labels for the Claude reviewer (`model:haiku`, `model:sonnet`, `model:opus`) are ignored here.
- An override applies only when exactly one distinct allowed label matches. If two different allowed labels are present, the configured model is used.
- Unknown labels such as `model:gpt-6` are ignored. Labels are read from `REVIEW_LABELS`, which the workflow builds from the PR label names.

The chosen model is written to the artifact as `model` and passed to `copilot --model`. The result is that a PR label can only pick from a fixed set of models, not an arbitrary name.

## Missing token

The Copilot reviewer is skipped when `COPILOT_GITHUB_TOKEN` is empty. In that case `agent-review.mjs` does not prepare the workspace or call `runCopilot`. It writes an artifact with `verdict: "skipped"`, the summary `skipped: missing COPILOT_GITHUB_TOKEN`, zero tokens and turns, and `costUsd: null`. The workflow passes the secret only to the `openai` matrix entry, so the Claude reviewer does not depend on it. The README says the same thing: without the token, reviewer B reports a skipped result.

## Verdict parsing

Copilot returns free text, so the verdict is extracted from stdout by `parseCopilotVerdict(text, schema)`:

1. `jsonObjects` finds every balanced top-level `{...}` in the text, aware of JSON strings and escapes. It keeps only objects that `JSON.parse` accepts. Inside JSON strings, line feeds become spaces and carriage returns are dropped, because the CLI hard-wraps long lines.
2. The candidates are checked from last to first. The last valid verdict wins, so a model that adds an example object before the final answer still gets its final answer read.
3. `normalizeVerdict` validates each candidate against `schemas/review-verdict.json`. The verdict is trimmed and lower-cased and must be one of `approve`, `changes`, or `reject`. The summary must be a string and findings must be an array. Each finding's severity is lower-cased and must be `critical`, `major`, or `minor`, and its `issue` must be a string. A non-string `where` becomes `null`. Only the first 15 findings are kept, and extra keys are dropped.

A single invalid finding inside the first 15 rejects the whole candidate. Findings beyond 15 are never checked. The tests cover a fenced JSON block, a schema-violating finding that must be rejected, prose around the JSON, mixed-case values, braces inside strings, and wrapped lines.

## Failure handling

The run result is either a verdict or an error subtype. The subtypes are set in `runCopilot`:

- Credit cap not valid: if `REVIEW_COPILOT_MAX_CREDITS` is not a positive number, the CLI is not started and the subtype is `REVIEW_COPILOT_MAX_CREDITS musi być dodatni`. The workflow sets this variable to `1` when the repository variable is empty.
- Timeout: the child is killed with `SIGKILL` after `TIMEOUT_MS` (600 000 ms, 10 minutes). The subtype becomes `limit czasu`. The `review` job has a 15-minute limit.
- Non-zero exit, a missing binary, or stdout over the 1 MB buffer: the subtype stays `błąd Copilot CLI`, and the first 2000 characters of stderr are logged.
- Stdout without a valid verdict: the subtype is `Copilot nie zwrócił poprawnego werdyktu JSON`, and the first 2000 characters of stdout are logged for debugging.

In `agent-review.mjs`, a run without a verdict becomes an artifact with `verdict: "error"` and the summary `Review nie zwróciło werdyktu (<subtype>)`. The report then shows the error and no findings. A failed reviewer does not stop the other reviewer, because the matrix uses `fail-fast: false`.

## Cost and usage metrics

Copilot does not report USD cost, so `costUsd` is always `null` for this reviewer. Usage comes from the file given by `--usage-output-file`. `runCopilot` reads it after the run:

- `premiumRequests` is `totalPremiumRequestCost`.
- `aiCredits` is `totalAiCredits`, or `totalNanoAiu / 1e9` when only the nano-unit field is present.
- `numTurns` is `1` when a usage file was read, or when the CLI was started.
- `runCopilot` returns no token counts, so the artifact's input and output token counts default to `0` for this reviewer.

`app-report.mjs` shows the Copilot column as `premium requests / AI credits`, and it leaves USD out. `to-langfuse.mjs` sends a generation for each reviewer run that was not skipped and has at least one turn. The per-run cap is set by `REVIEW_COPILOT_MAX_CREDITS` (default 1 AI credit). Claude has its own USD cap, described in [Cost and limits](../operations/cost-and-limits.md). The metric meanings are described in [Verdicts and metrics](../concepts/verdicts-and-metrics.md).

## Configuration

| Name | Where it is read | Effect |
|---|---|---|
| `COPILOT_GITHUB_TOKEN` | secret, passed to the `openai` matrix entry | Authenticates the CLI. Empty means the reviewer is skipped. |
| `REVIEW_MODEL_2` | repository variable, default `gpt-5.3-codex` | Copilot model when no valid label is present. |
| `REVIEW_LABELS` | built by the workflow from PR labels | Source of `model:*` overrides. |
| `REVIEW_COPILOT_MAX_CREDITS` | repository variable, default `1` | Passed as `--max-ai-credits`. Must be a positive number. |

The Copilot CLI version is pinned to `1.0.124` in `app-check.yml`. Changing the version affects the flags and the usage file format that `runCopilot` depends on, so update the pin and this page together.

## Tests and checks

Unit tests in [`test/ci-scripts.test.mjs`](../../test/ci-scripts.test.mjs) cover the two pure parts of this integration. One test checks `parseCopilotVerdict` against the cases listed above. Another checks `reviewModel`, including the rule that an unknown label or an ambiguous pair of labels falls back to the configured model. No test in the repository calls `runCopilot` or `agent-review.mjs` for the `openai` path, so the CLI invocation, usage parsing, and the missing-token skip are checked only by an `app-check` run on a PR.

## Operating notes

- To compare models on one PR, add one `model:*` label for the Copilot reviewer. Adding or removing a label reruns the review.
- A `skipped` result in the report means the token is missing, not that the code was not reviewed. An `error` result means the CLI ran but gave no usable verdict, so check the workflow log for the logged stdout or stderr excerpt.
- When the reviewer changes, check three things together: the read-only flags in `runCopilot`, the workspace filter in `agent-review.mjs`, and the usage fields read by `runCopilot`.
