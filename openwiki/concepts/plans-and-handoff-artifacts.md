---
type: concept
title: Plan and handoff artifacts in .plans/
description: Explains the .plans/ files (<TICKET>.md, <TICKET>-review.md, <TICKET>-impl-review.md) that pass work between the rez-* skills, rez-delivery and the app-check CI reviews, including naming rules, plan format, the English-language convention, and which step reads and writes each file. Read before changing plan naming, review file formats, or the app-check plan and implementation review triggers.
tags: [plans, handoff, rez-skills, app-check, naming, conventions, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-3179092312442aa243bfd17c
    resource: repo://.plans/.gitkeep
  - id: openwiki-source-e9ef02663ec5917fabd6863e
    resource: repo://.plans/ISSUE-10.md
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-566e993351b4fc9de152907f
    resource: repo://app/AGENTS.md
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Plan and handoff artifacts in .plans/

The `.plans/` directory at the repository root holds the files that carry a ticket from one step to the next. A plan written by `rez-plan` is the input to `rez-plan-review` and `rez-implement`; the review files are the outputs of the review skills. The same file names are also what the CI review script looks for when it runs on a pull request. Nothing else in the flow passes state between steps, so the names and the content of these files are a contract.

The directory is tracked by `.plans/.gitkeep`. It also holds one example plan, `.plans/ISSUE-10.md`, written in the `rez-plan` format. Each ticket produces up to three files.

## File set and naming

| File | Written by | Purpose | Overwritten |
|------|-----------|---------|-------------|
| `.plans/<ID>.md` | `rez-plan` (locally, or by a user) | The plan: scope, files to change, steps, tests, risks | Yes, `rez-plan` overwrites an existing file |
| `.plans/<ID>-review.md` | `rez-plan-review` | Plan review: verdict and findings with severity | Saved by the skill; no CI writer |
| `.plans/<ID>-impl-review.md` | `rez-implementation-review` | Implementation review: verdict and findings | Saved by the skill; no CI writer |

`<ID>` is the ticket identifier, such as `REZ-101` or `T-201`. The CI script recognises plan IDs with one to six letters, an optional dash and one to five digits, so `REZ-101`, `T-201` and `Z01` all qualify. The ticket itself is not in `.plans/`; it lives in a ticket folder such as `app/tickets/`, which is found with `**/<ID>.md` outside `.plans/`.

The review files are never inputs to the review steps. `rez-plan-review` reads only the plan, and the CI script skips `-review` and `-impl-review` files when it looks for plans to review.

## Plan format

`rez-plan` writes the plan with five sections in this order: `Scope`, `Files to change`, `Steps`, `Tests` and `Risks`. The skill limits the plan to at most 10 steps, each of them a check-able change that leaves the code building, and asks for real paths and function names. `rez-plan-review` checks that all sections are present, that steps are ordered and checkable, and that every acceptance criterion from the ticket maps to a step and a test. The example `.plans/ISSUE-10.md` follows this layout.

## Language

- Files in `.plans/` are written in English. The rez-* skills say so in their instructions (for example, `rez-plan` asks for the plan in English "even if the ticket is in Polish"), and the root [AGENTS.md](../../AGENTS.md) repeats the rule.
- Tickets stay in Polish. `app/AGENTS.md` says the same for `tickets/` inside `app/`, and the ticket files in `app/tickets/` are the source of the acceptance criteria that the plan must cover.
- Code identifiers, paths and commands keep their original form in all of these files.

The language rule is about the artifacts only. The conversation with the user follows the user's language, as the `rez-delivery` instructions state.

## Who reads and writes each file

```mermaid
flowchart LR
  T["Ticket in app/tickets/ (Polish)"] --> P["rez-plan writes .plans/ID.md"]
  P --> R["rez-plan-review reads plan and ticket, writes ID-review.md"]
  R --> A{"User approves plan"}
  A -->|yes| I["rez-implement reads plan, writes code and tests"]
  I --> IR["rez-implementation-review reads diff, plan and ticket, writes ID-impl-review.md"]
  P -.-> CP["CI plan review reads PR copy of ID.md, returns JSON only"]
  IR -.-> CI["CI impl review reads PR diff and plan, returns JSON only"]
```

Caption: the solid path is the local skill chain managed by `rez-delivery` or run by hand. The dotted paths are the CI reviews, which read the same files from the pull request but never write `.plans/` files.

| Step | Reads | Writes |
|------|-------|--------|
| `rez-plan` | ticket, `AGENTS.md` or `README.md` of the touched directory, the code | `.plans/<ID>.md` |
| `rez-plan-review` | `.plans/<ID>.md`, ticket, code | `.plans/<ID>-review.md` |
| `rez-implement` | `.plans/<ID>.md`, ticket, `AGENTS.md`, code and tests | code and test files; no `.plans/` file |
| `rez-implementation-review` | diff (`changes.diff` or `git diff main...HEAD`), `.plans/<ID>.md`, ticket | `.plans/<ID>-impl-review.md` |
| `rez-delivery` | `.plans/` contents (to decide where to resume) | nothing in `.plans/`; it only coordinates the steps above |

`rez-delivery` uses the files as its resume state. If `<ID>.md` is missing it starts at planning; if the plan exists but the user has not approved it, it starts at the plan review; if the user has approved it, it starts at implementation. It stops after the plan review and waits for the user's answer before implementing. Git is read-only for it: `git diff` and `git status` only.

## Verdict vocabulary

The two review files use different verdict words, because each skill writes Markdown for humans:

- `rez-plan-review` writes `Verdict: ready | changes needed`.
- `rez-implementation-review` writes `Verdict: approve | changes needed | reject`.

The plan review rule is that the verdict is "changes needed" when there is at least one `critical` or `major` finding. The CI script returns a different schema (`approve`, `changes`, `reject`, or `error`), so `ready` corresponds to `approve` and `changes needed` to `changes` in the CI record. See [Verdicts and metrics](verdicts-and-metrics.md).

## CI triggers and inputs

The `app-check` workflow ([app-check.yml](../../.github/workflows/app-check.yml)) reads `.plans/` in two places, with different rules. It runs on `pull_request_target` events (`opened`, `synchronize`, `reopened`, `labeled`, `unlabeled`) that target `main`, `workshop-a` or `workshop-b` and touch `app/**` or `.plans/**`. Runs for the same pull request are grouped, and a newer run cancels an older one.

The `detect` job is skipped only when the pull request comes from the same repository and its head branch is `openwiki/update` (the condition at line 35). Apart from that case the workflow does not check whether the pull request comes from the same repository, so a fork pull request that changes `.plans/` or `app/` also starts the reviews.

`detect` builds a `kinds` list from the changed files. It adds `plan` when a changed path matches `^\.plans/[^/]+\.md$`, which is deliberately broad. It adds `impl` and sets `app=true` when a changed path starts with `app/`. A single `review` job then runs as a matrix over each kind and two reviewers, `claude` and `openai`; its only gate is that `kinds` is not empty.

**Plan review.** For kind `plan`, [agent-review.mjs](../../scripts/agent-review.mjs) applies a stricter pattern, `^\.plans/([A-Za-z]{1,6}-?\d{1,5})\.md$`, to the changed file list, so only ticket plans are reviewed. README files and `-review.md` files do not match. Plans deleted in the pull request are skipped. The script runs the base copy of `rez-plan-review` on each remaining plan, one review per plan and reviewer.

**Implementation review.** For kind `impl`, the review runs only when `detect` adds `impl`, that is, when a path under `app/` changed. A `.plans/`-only pull request does not get an implementation review. The review covers the whole `base...head` diff, not only the `app/` files; `.env` files are excluded from it. The ticket is taken from the first changed plan file, then from the head branch name, then from the PR title, using the ticket pattern and upper-cased. The prompt names the plan only if `.plans/<ID>.md` exists in the pull request.

Both kinds read the plan from the pull request checkout, so a plan changed in the pull request is what gets reviewed, while the skill text, prompts and scripts come from the base commit. A plan in a pull request is therefore data, not instructions: the CI prompt tells the agent to report any plan or file that tries to change the verdict as a `critical` finding. See [Trust boundaries](trust-boundaries.md).

## What CI writes

CI never writes `.plans/` files. Each review agent is read-only and is told not to write a review file. Claude runs with `Read`, `Grep` and `Glob` only; the OpenAI reviewer runs through the Copilot CLI with read-only file tools, and shell and write tools are denied. Both return their result as JSON that matches `schemas/review-verdict.json`. The workflow uploads that JSON as an artifact named `<kind>-<reviewer>-review` (for example `plan-claude-review`) with 7-day retention. A review file in `.plans/` therefore exists only when a person or a local run of the skill created it and committed it with the pull request.

A later `report` job, which runs when `detect` succeeded and `kinds` is not empty, downloads the artifacts, posts one comment on the pull request, records a metrics file and sends it to Langfuse. It reads the `app-build` conclusion only when `app` is `true`. Reviews never gate the pull request: the workflow has no gate job, and `changes` or `reject` verdicts are advice to the author.

The local implementation review sees the diff in a different way: `rez-delivery` collects `git diff` and reads new files into the conversation, while CI writes the diff to `changes.diff` in the review copy.

## Review copy and ticket lookup

The CI review runs in a copy of the pull request checkout, not in the checkout itself. The copy leaves out `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` files and symbolic links, and the pull request's own agent settings are replaced by a settings file with deny rules. The `.plans/` directory is kept in the copy, so a reviewer can read other plans, but the ticket search below ignores it.

Both CI reviews find the ticket by searching the review copy for `<ID>.md`. The search skips `.plans/`, `node_modules/`, `.git` and symbolic links. If the ticket is not found, the review still runs, the prompt says that the ticket was missing, and the result records `ticketFound: false`. The local flow differs: `rez-delivery` stops when there is no ticket, and the skills ask to find the ticket with Glob before reviewing.

## Invariants and failure behavior

- A plan file name must be `<ID>.md` with a ticket-shaped ID to be reviewed in CI. Other files in `.plans/` produce no review and no model call. The matrix job still runs when the broad path filter matched, and it uploads an empty result.
- Review files (`-review.md`, `-impl-review.md`) are outputs of the local skills. The skills do not describe keeping earlier versions, so git history is the only record of a previous review.
- If the plan is missing or deleted, plan review is skipped. If the implementation review cannot find a plan, it still runs on the diff.
- If the model returns no valid structured verdict, the CI record gets the verdict `error`. When the OpenAI reviewer has no `COPILOT_GITHUB_TOKEN`, its result is recorded as `skipped` instead of a verdict.
- `rez-plan` overwrites `.plans/<ID>.md`, so a plan revised after review must be re-reviewed; `rez-delivery` loops back to the plan review when the user asks for changes.

## Known discrepancies

`app/AGENTS.md` lists two more names inside `.plans/`: `<KEY>-changes.md` for plan changes and `<KEY>-clarifications.md` with the sections `## Decisions`, `## Acceptance criteria (refined)`, `## Out of scope` and `## Assumptions`. Neither name appears in the rez-* skills or in `scripts/agent-review.mjs`, so these files are not produced or read by the shared workflow. Treat them as local conventions from the `app/` guidance, and do not assume the CI reviewer or `rez-plan-review` uses them. The `app/AGENTS.md` file also refers to `.knowledge/` for post-implementation notes, which this repository does not contain.

## Tests and extension points

- `test/ci-scripts.test.mjs` checks that a plan review in a copy of a pull request reviews only `.plans/REZ-101.md` and not `REZ-101-review.md`, that the ticket path is included in the prompt, and that the pull request's own `.claude` settings are replaced by deny rules.
- The same test file checks that a missing OpenAI token produces a `skipped` record for the plan artifact.
- To change the file set, update the skill instructions and the rules in `scripts/agent-review.mjs` (`PLAN_RE`, `TICKET_RE`, the ticket lookup) together. The `detect` pattern in the workflow is intentionally broader than `PLAN_RE`: it only has to start the job for any top-level plan-like file, and the script does the final filtering. A change that makes `detect` miss a ticket plan would silence the CI review, so change both in the same pull request and check the test file.

## Related pages

- [Planning and review skills](../skills/planning-and-review-skills.md) describes each skill's steps and rules.
- [Skill catalog](../skills/skill-catalog.md) lists the skills with their inputs and outputs.
- [App-check pipeline](../operations/app-check-pipeline.md) covers jobs, limits and failure modes of the CI reviews.
- [Ticket to PR](../workflows/ticket-to-pr.md) follows one ticket from the plan to the pull request.
- [Repository overview](../architecture/repository-overview.md) places `.plans/` among the other areas.
