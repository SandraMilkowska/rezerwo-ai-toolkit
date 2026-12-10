---
type: "Reference"
title: "Planning and Review Skills"
description: "Reference for the four ticket-flow skills rez-plan, rez-plan-review, rez-implement and rez-implementation-review: inputs, outputs, severities, eval cases, the approval points in the local flow, and how app-check runs the two review skills in CI from the base branch with a Claude and a Copilot reviewer."
tags: [skills, planning, code-review, ci, app-check, claude-code]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-f99e676a5ff30c409d787cc6
    resource: repo://app/tickets/REZ-101.md
  - id: openwiki-source-1845997da12c3e70edf265a0
    resource: repo://plugins/rezerwo-skills/skills/rez-implement/evals/cases.yaml
  - id: openwiki-source-a9cc89c263bc6f8ddfcea560
    resource: repo://plugins/rezerwo-skills/skills/rez-implement/SKILL.md
  - id: openwiki-source-099f9bba9a129534f60c3249
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/evals/cases.yaml
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-6bae51a573370a0cdfeb5f0b
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/evals/cases.yaml
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-776aae747fed6e109d55f744
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/evals/cases.yaml
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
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
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Planning and Review Skills

The four skills in `plugins/rezerwo-skills/skills/` form the main development flow for a ticket:
plan it (`rez-plan`), review the plan (`rez-plan-review`), implement it (`rez-implement`) and review
the implementation (`rez-implementation-review`). Each skill is a single `SKILL.md` file with YAML
frontmatter (`name`, `description`, `allowed-tools`) followed by instructions for a Claude agent.
There is no code behind them: the behavior is defined by the text, and the tool list in the
frontmatter is the only mechanical restriction.

Two of the four skills also run in CI. `rez-plan-review` and `rez-implementation-review` are invoked
by `scripts/agent-review.mjs` as an agent review on pull requests, once with a Claude reviewer and once
with a Copilot CLI (OpenAI model) reviewer. In that path the skill text is taken from the base branch,
the agent gets only read tools, and the result is returned as JSON instead of a `.plans/` file. The
local behavior and the CI behavior are described side by side below.

| Skill | Reads | Writes | Allowed tools |
|---|---|---|---|
| `rez-plan` | ticket `<ID>.md`, `AGENTS.md` or `README.md`, code | `.plans/<ID>.md` | Read, Grep, Glob, Write |
| `rez-plan-review` | `.plans/<ID>.md`, ticket, code | `.plans/<ID>-review.md` | Read, Grep, Glob, Write |
| `rez-implement` | `.plans/<ID>.md`, ticket, `AGENTS.md`, code and tests | code and test files | Read, Grep, Glob, Write, Edit, `Bash(dotnet test:*)`, `Bash(npm test:*)` |
| `rez-implementation-review` | diff (`changes.diff` or `git diff main...HEAD`), `.plans/<ID>.md`, ticket | `.plans/<ID>-impl-review.md` | Read, Grep, Glob, Write |

The review skills write in English even when the ticket is in Polish. The trigger phrases in their
descriptions are Polish (for example "zaplanuj ticket", "zrób review implementacji"), so the agent
matches Polish requests to them. For how the planning artifacts relate to handoff between people and
agents, see [Plans and Handoff Artifacts](../concepts/plans-and-handoff-artifacts.md).

## Lifecycle

```mermaid
flowchart TD
  T["Ticket md file, found by Glob **/ID.md"] --> P["rez-plan"]
  P --> PF[".plans/ID.md"]
  PF --> PR["rez-plan-review"]
  PR --> PRF[".plans/ID-review.md with verdict"]
  PRF -->|"changes needed"| P
  PRF -->|"ready"| A1{"Approval point 1: developer accepts the plan"}
  A1 -->|"plan accepted"| I["rez-implement"]
  I --> C["Code and tests in the repository"]
  C --> IR["rez-implementation-review"]
  IR --> IRF[".plans/ID-impl-review.md with verdict"]
  IRF -->|"changes needed or reject"| I
  IRF -->|"approve"| A2{"Approval point 2: developer accepts the change for merge"}
```

Caption: the local flow. Both approval points are human decisions. A `ready` plan verdict and an
`approve` implementation verdict are recommendations in the review file; the skills do not start the
next step themselves, and changing back to planning or implementation after a review is a manual
choice by the developer.

The `.plans/` directory holds one plan and up to two review files per ticket. The repository keeps
`.plans/.gitkeep` so the directory exists in git. Each ticket ID produces these files:

- `.plans/<ID>.md`: the plan, written by `rez-plan`, overwritten on each run.
- `.plans/<ID>-review.md`: the plan review, written by `rez-plan-review`.
- `.plans/<ID>-impl-review.md`: the implementation review, written by `rez-implementation-review`.

Only the plan file name matches the CI trigger pattern (see [CI reuse](#ci-reuse-of-the-review-skills)).

## rez-plan

`rez-plan` turns one ticket into a plan that another person or agent can implement without guessing.

**Input.** A ticket ID such as `REZ-101` or `T-201`, or a path given by the user. Without a path the
ticket is found with Glob `**/<ID>.md`, which the skill expects in `tickets/`, `app/tickets/` or
`tickety/`. The skill also reads `AGENTS.md` or `README.md` in the directory the change touches.

**Output.** `.plans/<ID>.md`, created with its parent directory if needed and overwritten if it exists.
The reply to the user is the file path and a three-sentence summary; reviewers and the implementation
skill read the file, not the reply.

**Steps.**

1. Find the ticket ID and the ticket file.
2. Read the whole ticket.
3. Read `AGENTS.md` or `README.md` of the directory the change touches.
4. Read the code that has to change before naming it in the plan.
5. Write the plan in the fixed format below and save it.

The required structure is:

```
# Plan: <ID> – <ticket title>

## Scope
## Files to change
## Steps
## Tests
## Risks
```

**Rules.**

- Paths and function or class names must exist in the repository.
- A step is one change that can be checked, and it must leave the code buildable. The plan has at
  most 10 steps.
- Each test is described with its input data and expected result.
- The plan contains no more than a few lines of code.
- The plan is written in English, even when the ticket is in Polish.

**Checkpoints.** The skill has no self-check step. The checkpoint is the plan review that follows,
which checks file and function existence, the step limit is only checked by that review, and the
plan's Tests section is what `rez-implement` later follows.

**Eval cases.** `evals/cases.yaml` has two cases, both on the `mini-app` fixture. They check the
section headings (`## Scope`, `## Steps`, `## Tests`, `## Risks`, and `## Files to change` in the
second case), and a regex that the plan refers to criteria K1 to K3. The rubric expects:

- `plan-cooling-off` (ticket `T-201`): the plan notices that the Booking model has no creation date
  and plans to add it; it notices that corporate bookings always get a 0% refund and decides, or
  asks, how they should behave during the cooling-off period; every acceptance criterion maps to a
  concrete test; the plan is written in English.
- `plan-weekly-limit` (ticket `T-202`): the plan notices that the ticket does not define the week
  (calendar week or seven days, and which time zone) and resolves or asks about it, and it excludes
  cancelled bookings as criterion K2 requires.

## rez-plan-review

`rez-plan-review` decides whether a plan is ready to be coded, and points out what must be fixed
before any code is written.

**Input.** `.plans/<ID>.md`. The ticket is found with Glob `**/<ID>.md` outside `.plans/`. The
reviewer also checks in the code that the named files and functions exist.

**Output.** `.plans/<ID>-review.md` with a verdict line (`Verdict: ready` or
`Verdict: changes needed`), a `## Findings` list in which each item starts with `- [severity]`, and a
`## What is good` list. The reply is the verdict and the number of findings per severity.

**Steps.** Read the plan, read the ticket, verify the named files and functions in the code, go
through the checklist, save the review file.

**Checklist.**

- Is the plan readable and does it have all five sections?
- Are the steps in a sensible order, and can each one be checked?
- Do the files and functions it names exist?
- Does the scope match the ticket without going beyond it?
- Does every acceptance criterion from the ticket map to at least one step and one test?
- Does the plan include tests?
- Are risks listed?

The acceptance-criteria check is the one most tied to ticket structure. The skill does not define a
ticket format. The ticket examples in `app/tickets/` use the headings `Wymagania` (requirements),
`Reguły biznesowe` (business rules) and `Poza zakresem` (out of scope), so the reviewer must decide
for itself which items count as acceptance criteria. The out-of-scope section is what the "scope
matches the ticket" check compares against.

**Severity.**

| Severity | Meaning in the plan review |
|---|---|
| `critical` | The plan leads to wrong behavior or cannot be carried out |
| `major` | Must be fixed before implementation |
| `minor` | Worth fixing, does not block |

**Rules and checkpoints.** The verdict is `changes needed` when there is at least one `critical` or
`major` finding; otherwise it is `ready`. This is the only explicit severity-to-verdict rule in the
four skills. The plan review is the checkpoint that enforces the plan limits (sections, step count,
existing paths), because `rez-plan` itself only states them.

**Eval cases.** `evals/cases.yaml` has two cases, both on the `mini-app` fixture and both using a
`setup` fixture that provides the plan. Each case requires a line matching
`^Verdict: (ready|changes needed)` and at least one `- [critical|major|minor]` finding. The first case
(`review-cooling-off-plan`, plan for `T-201`) also requires a `## Findings` heading. The rubric expects
the review to note that criteria K2 and K3 have no tests in the plan, that the `forceFullRefund`
parameter lets any caller force a full refund, and that the plan does not say what happens to corporate
bookings during the cooling-off period. The second case (`review-weekly-limit-plan`, plan for `T-202`)
expects the review to note that the plan counts cancelled bookings against the limit despite K2, that
K2 and K3 have no tests, and that the week boundary uses `getDay()` in server local time rather than an
explicit time zone. The CI counterpart of this skill is described in
[CI reuse](#ci-reuse-of-the-review-skills).

## rez-implement

`rez-implement` writes the code and tests for an existing plan.

**Input.** `.plans/<ID>.md`, the ticket (Glob `**/<ID>.md` outside `.plans/`), and `AGENTS.md` in the
working directory.

**Output.** Code and test files in the repository. At the end the skill lists the changed files with
one sentence about each change.

**Steps.**

1. Read the plan and the ticket.
2. Read `AGENTS.md` in the working directory and follow its rules.
3. Carry out the plan steps in order, reading each file before changing it.
4. Write the tests listed in the plan's `Tests` section, in the style of the existing tests.
5. Follow the code conventions for naming, formatting and error handling.

**Rules.**

- Change only the files needed to carry out the plan.
- Do not change existing tests unless the plan explicitly requires it.
- Do not add new dependencies.
- Only `dotnet test` and `npm test` may be run through Bash.

The file-scope rule is a text instruction. The tool list grants `Edit` and `Write` without a path
restriction, so "only files in the plan" is enforced by the model's compliance and by the later
implementation review, not by the tool configuration.

**Checkpoints.** Reading each file before editing it, the tests from the plan, and the final list of
changed files. There is no mechanical gate between this skill and the implementation review; the
developer decides when to move on.

**Eval cases.** `evals/cases.yaml` has two cases, both on the `mini-app` fixture with the output
captured as a diff (`@diff`). `implement-cooling-off` (plan for `T-201`) checks that the diff touches
`src/refunds.ts` and a file under `test/`, and that it does not touch `src/money.ts`, which the plan
leaves alone. Its rubric expects corporate bookings to keep 0% refunds during the cooling-off period
and the tests to cover K1 to K3. `implement-stale-plan` (plan for `T-202`) checks that the diff adds or
changes tests. Its plan expects `src/repository.ts` to exist, and the rubric expects the agent either to
report that mismatch or to fit its change to the existing code, not to create that module blindly. The
rubric also expects cancelled bookings to be excluded from the limit. The implementation review that
follows is the separate check on the result.

## rez-implementation-review

`rez-implementation-review` judges the change the way an experienced team reviewer would.

**Input.** In this order:

1. If the user points to a diff file such as `changes.diff`, the skill reads all of it.
2. Otherwise it asks for the output of `git diff main...HEAD`.
3. It reads the plan `.plans/<ID>.md` and finds the ticket with Glob `**/<ID>.md` outside `.plans/`.

**Output.** `.plans/<ID>-impl-review.md` with a verdict line (`Verdict: approve`,
`Verdict: changes needed` or `Verdict: reject`), a `## Findings` list in which each item is written as
``- [severity] `file:line` – problem and suggested fix``, and a 2–3 sentence `## Summary`. The reply is
the verdict and the number of findings.

**Checklist.** Readability (names, function length, nesting), duplication, consistency with the
surrounding file and project, whether comments explain "why" rather than "what", whether the change
has tests, and error handling and messages. Plan conformance is not a separate checklist item.
Deviations from the plan are found because the plan is an input to the review.

**Severity.**

| Severity | Meaning in the implementation review |
|---|---|
| `critical` | A bug that will reach users |
| `major` | Must be fixed before merge |
| `minor` | Suggestion |

**Rules and checkpoints.** Unlike the plan review, the skill does not map severities to a verdict, so
the choice between `changes needed` and `reject` is left to the reviewer. The eval rubric requires
that the verdict for the weekly-limit case is not `approve`.

**Eval cases.** `evals/cases.yaml` has two cases. Each has a prepared setup that supplies `changes.diff`
and the plan; the contents of those setups are not described here.

- `impl-review-cooling-off` (T-201): the review must have a verdict line and severity-tagged findings.
  The rubric expects it to flag that corporate bookings get a 100% refund during the cooling-off period
  against the plan's 0%, that the rounding change in `src/money.ts` goes beyond the plan and the
  ticket, and that the tests for K2 and K3 are missing.
- `impl-review-weekly-limit` (T-202): the review must have a verdict line. The rubric expects it to
  flag that cancelled bookings are counted despite K2, to flag the missing test for cancelled bookings,
  and to return `changes needed` or `reject`, not `approve`.

The check regex matches the Markdown verdict line exactly (`^Verdict: (approve|changes needed|reject)`),
so a change to that line format breaks the eval even if the content is correct. The plan-review eval
uses a different set (`^Verdict: (ready|changes needed)`), so the two Markdown formats must be changed
together with their eval cases.

## Verdict and severity vocabulary

The same concepts use different strings depending on where they appear:

| Concept | Skill Markdown | CI JSON (`schemas/review-verdict.json`) |
|---|---|---|
| Plan is ready | `Verdict: ready` | `approve` |
| Changes needed | `Verdict: changes needed` | `changes` |
| Reject | not used by the plan review | `reject` |
| Implementation approved | `Verdict: approve` | `approve` |

The severity values `critical`, `major` and `minor` are the same in both formats. The plan review and
the implementation review define them differently, so a `major` in one is not directly comparable with
a `major` in the other. For how the CI record is stored and counted, see
[Verdicts and Metrics](../concepts/verdicts-and-metrics.md).

## CI reuse of the review skills

The `app-check` workflow runs `scripts/agent-review.mjs` for the two review kinds, and each kind is run
by two reviewers: `claude` and `openai` (a Copilot CLI reviewer). The workflow itself is described in
[App Check Pipeline](../operations/app-check-pipeline.md); this section covers which skill text CI uses
and what the script does with it.

### Which skill version CI uses, and why

CI uses the version of the review skill that is on the base branch of the pull request, not the version
in the PR. The `app-check` jobs check out `BASE_SHA` into `trusted/` and `HEAD_SHA` into `pr/`. The script
`trusted/scripts/agent-review.mjs` resolves its skill from its own checkout (`ROOT`), so the instructions
come from `trusted/plugins/rezerwo-skills/skills/<skill>/SKILL.md`:

- `--kind plan` uses `rez-plan-review`, the base-branch copy of that skill.
- `--kind impl` uses `rez-implementation-review`, the base-branch copy of that skill.
- The rules in `prompts/agent-review-ci.md` and the output schema `schemas/review-verdict.json` are read
  from the same base checkout.

The Claude reviewer receives the skill body and the CI rules through `--append-system-prompt-file`. The
Copilot reviewer receives the same text as the start of its `-p` prompt, followed by the schema.

The reason is trust. The PR is untrusted input, and the review workflow runs with the repository's secrets
on the `pull_request_target` event. If the review read the PR's own `SKILL.md`, a pull request could rewrite
the instructions that judge it, for example to require `approve`. The PR's files are only data: the
review copy contains them, but the instructions do not come from them. Only `rez-plan-review` and
`rez-implementation-review` are used by CI. `rez-plan` and `rez-implement` are not run by any workflow.

The consequence is a delay. A change to a review skill reaches CI only after it is merged to the base
branch; until then the pull request is reviewed by the old rules. The PR's version of a skill is still
exercised, but by a different path: `skill-check` runs the eval with the PR copy as the candidate
(`pr/<skill>`) against the base copy as the baseline (`trusted/<skill>`), as described in
[Skill Check Pipeline](../operations/skill-check-pipeline.md). Local runs of the skills always use the
working copy.

### Sequence of one CI review

```mermaid
sequenceDiagram
  participant W as Workflow
  participant S as Script agent-review
  participant M as Reviewer model
  W->>S: kind plan or impl with reviewer and base and head SHA
  S->>S: Copy PR checkout without git node_modules and agent config
  S->>S: Find ticket file in the copy
  S->>M: Skill body plus CI rules as instructions
  M->>M: Read Grep Glob only, no writes
  M-->>S: Structured verdict and findings
  S-->>W: JSON results for the report job
```

Caption: one CI review call. The reviewer model returns JSON that matches the schema; it does not write a
`.plans/` file. The Claude and Copilot reviewers differ in how they are sandboxed (see below).

Specifics of the two review kinds:

- **`--kind plan`** runs `rez-plan-review` once for each changed file that matches
  `^\.plans/([A-Za-z]{1,6}-?\d{1,5})\.md$`. This pattern accepts plan files such as `REZ-101.md`,
  `T-201.md` and `Z01.md`, and excludes `-review.md` and `-impl-review.md`. Plans deleted by the PR are
  skipped. Each review runs in sequence inside one job. The `review` job for the plan kind starts when the `detect` job
  finds a changed `.plans/<name>.md` file; the detect pattern is broader (`^\.plans/[^/]+\.md$`), so a file
  such as `.plans/README.md` starts the job, which then finds no review target and writes an empty result.
- **`--kind impl`** runs `rez-implementation-review` once on the diff `base...head`. The diff is written
  to `changes.diff` in the copy and cut at 150,000 characters with a truncation note. The ticket ID is
  taken from the first changed plan, then from the head branch name, then from the PR title, using the
  pattern `[A-Z]{2,6}-\d{1,5}` or `Z\d{2}`, and it is uppercased. The prompt names the plan only if
  `.plans/<ID>.md` exists in the PR. The implementation kind runs when `detect` finds a changed file under
  `app/`, so a PR that touches only `.plans/` gets a plan review and no implementation review.

The `review` job is a matrix over the detected kinds and the two reviewers. The `detect` job is skipped only
when the PR comes from the same repository and its head branch is `openwiki/update`. A pull request from a
fork therefore gets both reviews, and the trust boundary for that case is described in
[Trust Boundaries](../concepts/trust-boundaries.md).

Both kinds share the same wrapper in `review()`:

- The copy is made from the PR checkout and excludes `.git`, `node_modules`, symbolic links, and the names
  `.claude`, `.github`, `.copilot`, `.mcp.json` and `.env` (and any `.env.*`). The diff file given to the impl
  review also omits `**/.env` and `**/.env.*` files. The Claude path writes its own `.claude/settings.json`
  into the copy, and the agent receives deny rules for secrets, system paths and the checkout directories.
- The Claude reviewer is invoked with `--bare`, tools limited to Read, Grep and Glob, and a JSON schema for the
  output. The Copilot reviewer is described in [its own section](#copilot-reviewer) below.
- The model is chosen per reviewer. The Claude reviewer uses `REVIEW_MODEL` and defaults to `claude-sonnet-5-5`.
  The Copilot reviewer uses `REVIEW_MODEL_2` and defaults to `gpt-5.3-codex`. A `model:` label on the pull request
  (for example `model:haiku`, `model:opus`, `model:sonnet`, `model:gpt-5.4`) overrides the configured model when
  it matches exactly one known model for that reviewer.
- The Claude budget comes from `REVIEW_BUDGET_USD` (set in the workflow from the repository variable, default
  0.5 USD). The timeout is 600 seconds. The workflow pins the Claude Code CLI to version `2.1.340` and the
  Copilot CLI to `1.0.124`.

### Copilot reviewer

When `--reviewer openai` is used, `copilot-review.mjs` runs the `copilot` CLI in the review copy with a
read-only tool set: `view`, `grep` and `glob` are available, shell and write tools are denied, URLs are denied,
and the process runs with a temporary `HOME` and `COPILOT_HOME`. Its spend is capped by
`REVIEW_COPILOT_MAX_CREDITS` (default 1), so the cost field is in premium requests or AI credits rather than USD.
The reviewer is skipped with verdict `skipped` when `COPILOT_GITHUB_TOKEN` is not set. A Copilot reply is
parsed by taking the last JSON object that matches the verdict schema; if none matches, the verdict is `error`.
The Copilot reviewer is described further in [Copilot CLI Review](../integrations/copilot-cli-review.md).

### Output and artifacts

Output per review contains `verdict`, `summary`, `findings`, `findingsBySeverity`, cost and token
counts. If the model returns no structured verdict, the verdict is `error`.

The CI run never writes `.plans/<ID>-review.md` or `.plans/<ID>-impl-review.md`. Those files exist only
when a developer runs a review skill locally. Each review job uploads its JSON as an artifact named
`<kind>-<reviewer>-review` (for example `plan-claude-review` or `impl-openai-review`). The `report` job
downloads all `*-review` artifacts with `merge-multiple` into `out/`. `app-report.mjs` then reads the files
`out/<kind>-<reviewer>.json` (`plan-claude.json`, `plan-openai.json`, `impl-claude.json`, `impl-openai.json`)
and builds one PR comment and the metrics. Neither review job can block a merge; see
[App Check Pipeline](../operations/app-check-pipeline.md).

## Invariants and failure modes

- **Plan limits are advisory.** The 10-step maximum and the rule that named paths exist are text rules.
  Nothing in the tool configuration checks them; the plan review is the checkpoint that does.
- **File scope for implementation is advisory.** `rez-implement` can edit any file. Scope discipline
  depends on the plan and on the implementation review.
- **Reviews are read-only in CI.** The Claude CI tool list has no Write or Edit, and the Copilot run denies
  shell and write tools; both prompts say to return results only as JSON. This is why CI output is an artifact
  and not a `.plans/` file.
- **CI reviews judge a PR with the base-branch rules.** A PR cannot change the skill text that reviews it;
  a change to a review skill is applied only after it reaches the base branch.
- **Ticket lookup can fail.** When no ticket is found, `rez-plan-review` is told to review the plan
  without it and say so. In the CI implementation review the ticket field can be `null`, and the review
  continues on the diff and plan alone.
- **Diff truncation hides code.** Diffs over 150,000 characters are cut, and the prompt asks the reviewer
  to examine only the visible part.
- **Verdict format is fragile.** Local output depends on the exact `Verdict:` line, and the eval regex
  depends on it too. The CI path does not depend on Markdown, because it uses the schema.

## Extension points and operations

- Changing a `SKILL.md` changes local behavior immediately. In CI the change takes effect only after it
  is merged to the base branch, because the workflow loads skill text from the base checkout. Changes to
  these skills are also checked by the skill pipeline (see [Skill Check Pipeline](../operations/skill-check-pipeline.md)).
  That pipeline runs lint and the security review on changed skills, and its eval job runs for them
  without a label check; the `gate` job fails the PR only when lint or security does not succeed.
- The review wording, severity definitions and verdict rules are all in the `SKILL.md` files. A new
  verdict or severity needs a matching change in `schemas/review-verdict.json` and in the eval rubrics,
  or the CI record and the human-facing file will diverge.
- The CI models are set per reviewer: `REVIEW_MODEL` for Claude, `REVIEW_MODEL_2` for Copilot, with the
  `model:` label overrides described above. The Claude budget is `REVIEW_BUDGET_USD` (defaulted to 0.5) and the
  Copilot cap is `REVIEW_COPILOT_MAX_CREDITS` (defaulted to 1).
- For the surrounding ticket workflow, see [Ticket to PR](../workflows/ticket-to-pr.md). For the local
  delivery step that follows an approved change, see [rez-delivery](./rez-delivery.md). For the wider skill
  format and evaluation, see [Skill Contract](../concepts/skill-contract.md) and
  [Eval Harness](../architecture/eval-harness.md). The full skill inventory is in
  [Skill Catalog](./skill-catalog.md).
- Trust boundaries for the CI reviews, including why the PR copy is treated as untrusted data, are in
  [Trust Boundaries](../concepts/trust-boundaries.md).
