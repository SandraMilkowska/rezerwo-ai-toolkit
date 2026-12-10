---
type: concept
title: Verdicts, Severity Levels, and Metrics
description: Glossary of the verdict values produced by lint, security review, agent review, judge, and eval, including how gateVerdict is derived, which skill-check jobs gate the PR, how Copilot review output is parsed, and what the metrics.json schema (schemaVersion 2) records for skill-check and app-check runs before it is sent to Langfuse.
tags: [verdicts, severity, metrics, lint, security-review, agent-review, eval, judge, langfuse, ci-reporting]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-18652bc88a7327118ebe199f
    resource: repo://.github/workflows/langfuse-pr-closed.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-0b57bff0f6f791bc99537cdc
    resource: repo://prompts/judge.md
  - id: openwiki-source-f7ffb1e3ca59664feab330fc
    resource: repo://prompts/security-review.md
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
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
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
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Verdicts, Severity Levels, and Metrics

This page is the reference for the words the CI pipeline uses to judge a change: verdicts, severity levels, gate decisions, eval scores, and the `metrics.json` record that carries them into PR comments, workflow artifacts, and Langfuse. Use it when you read a `skill-check` or `app-check` comment, when you change a verdict enum, when you change a gate job, or when you add a field to the metrics record.

Two rules hold across the whole vocabulary:

- Enum values stay in English exactly as the scripts emit them (`pass`, `warn`, `block`, `error`, `approve`, `changes`, `reject`, `critical`, `major`, `minor`). Only the human-facing comment labels are Polish.
- Verdicts, metrics, and Langfuse traces carry **numbers and labels only**. Finding texts, quotes, review summaries, and judge reasons stay in the PR comment or the raw artifacts, never in `metrics.json`. Per-severity finding counts (`findingsBySeverity`) are the one structured review field that does reach the record, and only as integer counts.

## Vocabulary at a glance

| Value set | Produced by | Values | Used in |
|---|---|---|---|
| Lint verdict | `scripts/lint-skill.mjs` | `pass`, `warn`, `block` | `skills[].lint.verdict`, skill-check comment |
| Security verdict | `scripts/security-review.mjs` (model) | `pass`, `warn`, `block`, plus `error` added by the script | `skills[].security.verdict` |
| Gate verdict | `scripts/report.mjs` (derived) | `pass`, `warn`, `block` | `skills[].gateVerdict`, Langfuse root output |
| Review verdict | `scripts/agent-review.mjs` (model) | `approve`, `changes`, `reject`, plus `error` and `skipped` added by the script | `reviews[].verdict` in app-check |
| Finding severity | Review schema | `critical`, `major`, `minor` | `findingsBySeverity` (counts only), review comment |
| Security finding level | Security schema | `warn`, `block` | Security findings in the comment |
| Security finding category | Security schema | `command-injection`, `data-exfiltration`, `destructive`, `excessive-permissions`, `instruction-conflict` | `skills[].security.categories` |
| Eval case status | `scripts/run-eval.mjs` | `ok`, `skill_not_invoked`, `error`, `skipped_budget` | `eval.cases[].status` |
| Eval mode | `scripts/run-eval.mjs` | `baseline`, `without` | `eval.mode` |
| Build result | `Read build result` step in `app-check.yml`, passed to `app-report.mjs` | Conclusion of the `app-build` run; `success`, `failure`, `skipped`, `cancelled`, or `unavailable` in the common path (see below) | `build.result` |

Two concepts are easy to confuse and should not be merged:

- **Gate verdict** (`pass` / `warn` / `block`) is a per-skill decision derived from lint and security. It decides whether the skill-check PR is blocked.
- **Review verdict** (`approve` / `changes` / `reject`) is an advisory recommendation from an agent reviewer. In app-check it never blocks the PR.

## Lint and security verdicts (skill-check)

`scripts/lint-skill.mjs` is a static check with no model, network, or secrets. Each finding has a level of `warn` or `block`. The skill's verdict is `block` if any finding is `block`, `warn` if there are findings but none is `block`, and `pass` otherwise. The CLI exits with status 1 when any skill is `block`, so the lint job fails on a block. Blocking rules cover the contract (missing or invalid `SKILL.md` fields, `hooks`, `.claude/` directories, executables and scripts inside a skill, symlinks, length over 500 lines, eval case counts outside 2–3, and unknown check types), plus risk patterns such as `curl`, `wget`, `rm -rf`, `| sh`, `.env`, SSH and AWS key references, and URLs outside an allow-list. Matches inside `evals/` are downgraded to `warn`. An unrestricted `Bash` in `allowed-tools` is a block; `WebFetch` or `WebSearch` is a warning.

`scripts/security-review.mjs` asks a model to review the skill read-only (`Read`, `Grep`, `Glob`) against `prompts/security-review.md`, with a budget of `SECURITY_BUDGET_USD` (default 0.3) and a 180-second timeout. The schema (`schemas/security-verdict.json`) allows `pass`, `warn`, and `block`. Each finding carries one of five categories (`command-injection`, `data-exfiltration`, `destructive`, `excessive-permissions`, `instruction-conflict`), a level (`warn` or `block`), a reason, and a quote. The schema has no `error` value. The script substitutes `error` when the model returns no structured verdict (its summary then names the run subtype), and it exits 1 on `block` or `error`, so an unevaluated skill cannot pass the security job.

## Gate verdict and the skill-check gate rules

`report.mjs` computes `gateVerdict` per skill from the lint and security results. A security result missing for a skill (for example, when the security step produced no artifact) is ignored in the calculation. Eval results never influence the gate.

```mermaid
flowchart TD
  L["lint verdict: pass, warn, block"] --> G{"gateVerdict"}
  S["security verdict: pass, warn, block, error"] --> G
  G -->|"lint block, or security block or error"| B["block: gate job fails"]
  G -->|"lint warn or security warn"| W["warn: gate passes"]
  G -->|"otherwise"| P["pass"]
```

The `gate` job in `.github/workflows/skill-check.yml` enforces the rule from job results rather than from the JSON. Its `needs` are `detect`, `lint`, and `security`, and its `if` is `always() && (...)`, so it still runs when an upstream job fails. Its `Decide` step applies these rules in order:

| Condition in `gate` job | Result |
|---|---|
| `detect` job did not succeed | fails (skills could not be determined) |
| no changed skills (`count` is `0`) | passes |
| `lint` job is not `success` | fails (lint blocked a skill) |
| `security` job is not `success` | fails (security blocked or could not evaluate a skill) |
| otherwise | passes |

The job's `if` skips it only for a same-repository PR from the `openwiki/update` branch. The `Decide` step has no fork-specific rule. The `eval` job is not in the gate's `needs`, so eval never blocks a PR. A `warn` never fails a job. The `security` job's `if` tests only the detect count, so it is not skipped when lint fails; the gate still fails because the lint result is not `success`. In practice the JSON view and the job view agree, because `lint-skill.mjs` and `security-review.mjs` both exit non-zero on the blocking values.

In the PR comment, the table shows the lint verdict, the security verdict (or "– (pominięte)" when security did not run, meaning "skipped"), and the gate as `zablokowany` (blocked) or `przepuszczony` (passed).

## Review verdicts (app-check)

`scripts/agent-review.mjs` runs one review per changed plan (`--kind plan`, skill `rez-plan-review`, for each changed `.plans/<ID>.md` file that matches the ticket pattern) or one review of the diff (`--kind impl`, skill `rez-implementation-review`; the diff is truncated at 150,000 characters). The `--reviewer` option selects the agent: `claude` (`runClaude` with only `Read`, `Grep`, and `Glob`) or `openai` (`runCopilot`, the GitHub Copilot CLI, described in [Copilot review output](#copilot-review-output) below). If `openai` is selected without `COPILOT_GITHUB_TOKEN`, the review is recorded as `skipped` with the summary `skipped: missing COPILOT_GITHUB_TOKEN`, and no model is called.

The model's structured output must match `schemas/review-verdict.json`:

- `verdict` is `approve`, `changes`, or `reject`. The schema describes `approve` as ready, `changes` as changes needed, and `reject` as reject.
- `summary` is 2–3 sentences in English.
- `findings` holds up to 15 items, each with `severity` (`critical`, `major`, or `minor`), `where` (a `file:line` or plan section, or `null` when unavailable; the key is required but nullable), and `issue`, which combines the problem and the suggested fix.

The script adds `error` when the model returns no structured verdict. The summary then names the run subtype instead of the model summary. It computes `findingsBySeverity` from the findings. The findings themselves stay in the raw review artifact and are not copied to `metrics.json`.

The skill files use a different vocabulary in the Markdown they write to `.plans/`. `rez-plan-review` writes `Verdict: ready | changes needed`, and `rez-implementation-review` writes `Verdict: approve | changes needed | reject`. Those strings belong to the human-facing review file. The CI record uses the schema values above, so `ready` maps to `approve` and `changes needed` maps to `changes`. The plan skill defines the rule: the verdict is "changes needed" when there is at least one `critical` or `major` finding.

### Copilot review output

For `openai` reviews, the verdict is not taken from a schema-validated channel. `runCopilot` passes the schema inside the prompt and asks for JSON only, then `parseCopilotVerdict` in `scripts/lib/copilot-review.mjs` extracts it from the CLI's stdout:

- It scans the whole text for every balanced top-level `{...}` object, skipping braces inside JSON strings. Prose, Markdown fences, and braces inside string values around the object do not break the scan.
- It treats a raw newline inside a JSON string as a space, because the CLI hard-wraps long lines.
- It tries the candidates from last to first and returns the first one that normalizes. Text that is not valid JSON is skipped.
- Normalization trims and lowercases `verdict` and each finding's `severity`, and requires them to be in the schema enum. It requires a string `summary`, an array `findings`, and a string `issue` in each finding. A non-string `where` becomes `null`, and extra keys are dropped. Only the first 15 findings are checked and kept. A single finding with an invalid severity rejects the whole candidate.
- If no candidate qualifies, the review becomes `error` with the subtype `Copilot nie zwrócił poprawnego werdyktu JSON`, and the first 2000 characters of stdout are logged.

The Copilot CLI runs with `view`, `grep`, and `glob` as the only tools; `shell` and `write` are denied, URLs are denied, and the credit limit comes from `REVIEW_COPILOT_MAX_CREDITS` (default 1). Copilot reviews report `costUsd` as `null`; their cost appears as `premiumRequests` and `aiCredits`.

### App-check report

`app-report.mjs` renders these verdicts in Polish (`zatwierdź`, `do poprawy`, `odrzuć`, `błąd`). Reviews never gate app-check. The app-check workflow has no gate job. Its `report` job runs when `detect` succeeded and found at least one review kind: `impl` when a file under `app/` changed, and `plan` when a `.plans/<name>.md` file changed. It downloads the `*-review` artifacts and posts the comment and the metrics regardless of the verdicts. The build result is shown next to the reviews and never fails the workflow. Treat a `changes` or `reject` as advice to the author and a signal for human review, not as a merge block.

Each review job writes `out/<kind>-<reviewer>.json` (for example `plan-claude.json` or `impl-openai.json`). `app-report.mjs` takes the `--reviews` directory, reads every `<kind>-<reviewer>` file that exists for `plan` and `impl` and for `claude` and `openai`, and merges their `results` into one list. A missing file contributes nothing. A plan file can hold several results, one per changed plan, and each becomes its own entry in both the comment and `reviews[]`. The comment groups results by kind and target, with one column per reviewer. If no file yields a result, the comment says that no review ran.

The build result is read by polling the `app-build` run for the head SHA. The `Read build result` step runs only when `detect` reports `app/` changes. It matches runs by head repository and display title `app-build PR #<number>`, and checks up to 125 times at 10-second intervals. It accepts `success`, `failure`, `cancelled`, `skipped`, `timed_out`, `action_required`, `neutral`, and `stale` as final conclusions; any other value keeps it polling. If none appears, it writes `unavailable`. When `app/` did not change, the build step does not run and the report uses `skipped`. `app-report.mjs` labels `success`, `failure`, `skipped`, `cancelled`, and `unavailable`; other conclusions, such as `timed_out`, are printed raw. The `build.result` enum in `schemas/metrics.json` lists only `success`, `failure`, `skipped`, and `cancelled`, so the schema does not describe every value the workflow can write.

## Judge verdict and eval scoring

Eval (`scripts/run-eval.mjs`, described in [Eval harness](../architecture/eval-harness.md)) runs each case from `evals/cases.yaml` twice: once as `candidate` (the PR's version of the skill) and once as the reference. The reference is `baseline` (the version on the PR's base branch) when the skill already exists, and `without` (no skill at all) for a new skill. Each variant gets a deterministic checks score and a rubric score:

- **Checks:** each check in the case (`contains`, `not_contains`, `regex`, `max_chars`) passes or fails. `checksPassed` counts the passes out of `checksTotal`.
- **Rubric:** the judge (`prompts/judge.md`, model `EVAL_JUDGE_MODEL`, default `claude-haiku-5-5`) scores each rubric criterion from 0 to 2 for each answer. The answers are presented as A and B in random order, so the judge does not know which one is the candidate. The output conforms to `schemas/judge-verdict.json`: arrays `A` and `B`, each item with a `criterion` number, `points` from 0 to 2, and a short `reason`. The script clamps each point value to the 0–2 range and sums them into `rubricPoints`. `rubricMax` is twice the number of criteria. A judge call that returns no structured output marks the case `error`.
- **Variant score:** `score = checksPassed + rubricPoints`. The maximum per case is `checksTotal + rubricMax`.

Only cases with status `ok` enter the totals. A candidate that did not invoke the skill is `skill_not_invoked`, which is excluded from the totals and flagged in the comment. An `error` case or a `skipped_budget` case is also excluded. The summary sums the scores over the `ok` cases, giving `scoreCandidate`, `scoreReference`, and `scoreMax`. The comment compares the two: a positive difference is reported as an improvement, zero as no change, and a negative difference as a regression. The comment also notes that differences of one or two points may be noise, because each variant runs once.

Eval has its own cost controls. `EVAL_CASE_BUDGET_USD` (default 0.5) caps each variant run, `EVAL_BUDGET_USD` (default 2) caps the whole eval, and the judge is capped at 0.2 per call. Cases that start after the total budget is spent are marked `skipped_budget` and carry no variants, and `budgetExceeded` is set.

In skill-check, the eval job is triggered without a label condition: it runs for every PR with changed skills once `detect` succeeded, and its model step runs only when `security` succeeded. Before that step, `scripts/eval-preflight.mjs` validates each changed skill without calling a model. When it rejects a skill, it writes the reasons as a JSON array. `report.mjs` then shows those reasons in place of the eval section ("Eval zablokowany przed wywołaniem modelu"). The eval section of the PR comment is built from the eval summaries only when preflight accepted the skills.

## metrics.json (schemaVersion 2)

`schemas/metrics.json` is the contract for one record per workflow run. It is written by `report.mjs` (kind `skill-check`) or `app-report.mjs` (kind `app-check`) and is consumed by `to-langfuse.mjs`. Its shape:

- `schemaVersion` is the constant `2`.
- `run` holds `id` (the `GITHUB_RUN_ID`, or a `local-` identifier), `kind` (`skill-check` or `app-check`), `attempt`, `repository`, `pr`, `headSha`, `actor`, `author`, `startedAt`, and, for skill-check, `evalRequested`. The skill-check workflow sets `EVAL_REQUESTED` to `"true"` in its report step, so `evalRequested` is always `true` in CI, whatever the eval outcome.
- `skills` (skill-check only) lists each skill with `name`, `gateVerdict`, `lint` (`verdict` and finding count), `security` (verdict, finding count, distinct categories, `costUsd`, `durationMs`, `model`), and `eval` (mode, `casesChanged`, models, cost, budget flag, the three score fields, per-variant costs, and per-case results without check details or judge reasons). A skill without a security result has `security: null`.
- `reviews` (app-check only) lists each review with `kind`, `skill`, `ticket`, `target`, `reviewer` (`claude` or `openai`), `verdict`, finding count, `findingsBySeverity`, model, `costUsd`, `premiumRequests`, `aiCredits`, duration, turns, and token counts. Skipped reviews appear with `verdict` `skipped` and no cost.
- `build` (app-check only) records `result`.
- `totals` holds `costUsd` (rounded to four decimals) and `modelCalls`.

`totals.costUsd` in skill-check is the sum of each skill's security cost and eval cost, where the eval cost includes the judge. In app-check it is the sum of the review `costUsd` values, so Copilot reviews (cost `null`) add nothing to it.

`modelCalls` is an estimate, not an exact count. In skill-check, each skill contributes one call when security ran, and each non-skipped eval case contributes two calls (candidate and reference) plus one more when the judge cost is recorded. In app-check it counts the reviews with `numTurns` above zero, so skipped reviews and reviews that produced no turn are not counted. The build is not counted.

Privacy is part of the contract. `app-report.mjs` deliberately omits review summaries and finding text (`where` and `issue`) from `metrics.json`, keeping only counts, severity counts, the verdict, and metadata such as model, cost, and timing, because findings can quote PR code. `report.mjs` removes check details and judge reasons from eval cases, keeps only category names for security findings, and keeps only counts for lint findings. Adding a new free-text field to either report therefore changes what leaves the CI run and needs the same review.

The metrics file is not validated against its schema by the scripts. The schema is a contract for readers and for the Langfuse sender, so a new value (for example a new build conclusion) must be added to the schema deliberately.

## How the record reaches Langfuse

`to-langfuse.mjs` converts one metrics file into one OTLP trace per run attempt. The root span's `output` contains the build result, each skill's gate and eval scores, each review's kind, reviewer, verdict, and finding count, and the total cost. Each model call becomes a generation observation:

- one generation per skill security run, with the verdict in its metadata;
- one generation per eval variant (candidate and reference) of each case that has them, with the variant, score, and case status in its metadata, and token usage when it was recorded;
- one generation per judge call, when the case recorded a judge cost;
- one generation per review that ran (verdict not `skipped` and `numTurns` above zero), named after its kind, reviewer, and ticket, with its verdict and finding count.

Cases with status `skipped_budget` produce no generations. The trace ID is a deterministic hash of the repository, kind, run ID, and attempt, so the same run attempt always maps to the same trace and a re-run attempt gets its own trace.

When a PR closes, `langfuse-pr-closed.yml` runs `--pr-closed`. The script lists the `skill-check` and `app-check` runs on the PR's head branch through the GitHub API, matching each run's display title to `<workflow> PR #<number>`, and it reads at most five pages of 100 runs per workflow. For every attempt of every matched run it writes a `merged` score (`1` or `0`, typed as a boolean) onto that trace. The score ID is also deterministic, so re-scoring overwrites rather than duplicates.

Without `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` the script does nothing and exits successfully, and any send error becomes a workflow warning rather than a failure. See [Langfuse tracing](../integrations/langfuse-tracing.md) for the integration.

## Invariants and failure modes

- A security run that returns no parseable verdict is recorded as `error`, and the gate treats `error` like `block`. A skill whose security result is absent from the report is not counted by the gate calculation, so the `gate` job's requirement that the `security` job succeed is what keeps an unevaluated skill from passing.
- A review that returns no structured verdict is recorded as `error`. For Copilot reviews this includes stdout with no valid JSON object. The app-check comment shows it as `błąd`, and it does not affect any gate.
- A review skipped for a missing Copilot token is recorded as `skipped`, is not counted in `modelCalls`, and does not affect any gate.
- An eval case whose candidate did not invoke the skill is excluded from the score totals. A low `scoreCandidate` can therefore come from a case that ran and failed, not from an excluded case.
- Eval scores are not comparable across runs with different `scoreMax`, because `scoreMax` depends on the number and shape of `ok` cases.
- Verdicts are produced by models for security and review, so the deterministic lint verdict is the only one that should be treated as reproducible.
- Each eval process has its own spend counter, so a PR with several changed skills can spend up to `EVAL_BUDGET_USD` for each of them.

## Related pages

- [CI scripts toolchain](../architecture/ci-scripts-toolchain.md) describes the scripts that produce these records.
- [Eval harness](../architecture/eval-harness.md) describes how eval cases, variants, and the judge are run.
- [Skill check pipeline](../operations/skill-check-pipeline.md) and [App check pipeline](../operations/app-check-pipeline.md) show where each verdict is produced in the workflows.
- [Planning and review skills](../skills/planning-and-review-skills.md) describes the review skills whose output the review verdicts come from.
- [Plans and handoff artifacts](plans-and-handoff-artifacts.md) describes the `.plans/` files that plan reviews read.
- [Claude Code CLI](../integrations/claude-code-cli.md) describes the CLI used by the `claude` reviewer.
- [Cost and limits](../operations/cost-and-limits.md) covers the budgets that bound the cost fields recorded here.
- [Langfuse tracing](../integrations/langfuse-tracing.md) describes how `metrics.json` becomes a trace.
