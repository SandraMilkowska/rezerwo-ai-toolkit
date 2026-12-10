---
type: Reference
title: "Helper skills: pr-description, tests-from-criteria, decision-record"
description: Reference for the three helper skills in rezerwo-skills. Covers each skill's purpose, input, output, allowed-tools and eval outline, and which of them rez-delivery calls (pr-description, as its final step) versus which are for standalone use.
tags: [skills, pr-description, tests-from-criteria, decision-record, adr, rez-delivery, rezerwo-skills]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-bcc3d03b15ffd92f6e3e6ed1
    resource: repo://plugins/rezerwo-skills/skills/decision-record/evals/cases.yaml
  - id: openwiki-source-8cbc6486def5f17683dd4b5f
    resource: repo://plugins/rezerwo-skills/skills/decision-record/SKILL.md
  - id: openwiki-source-ac746b5cfe823f1df4d99152
    resource: repo://plugins/rezerwo-skills/skills/pr-description/evals/cases.yaml
  - id: openwiki-source-d1c4b6ce804ad3297f49c1aa
    resource: repo://plugins/rezerwo-skills/skills/pr-description/SKILL.md
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-b2250b5d9764994b2a89dd78
    resource: repo://plugins/rezerwo-skills/skills/tests-from-criteria/evals/cases.yaml
  - id: openwiki-source-cf3240b7d022fae71db01578
    resource: repo://plugins/rezerwo-skills/skills/tests-from-criteria/SKILL.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T05:46:43.480Z" }
---

# Helper skills: pr-description, tests-from-criteria, decision-record

The `rezerwo-skills` plugin contains eight skills. Five of them are the `rez-*` ticket flow: `rez-plan`,
`rez-plan-review`, `rez-implement`, `rez-implementation-review`, and the orchestrator `rez-delivery`, which
runs the four steps in order. The other three are helper skills: `pr-description`, `tests-from-criteria`
and `decision-record`. This page describes the helpers: purpose, input, output, `allowed-tools`, and the
eval cases that check them. It also records the one place where a helper is part of an automated flow.
The full instructions are in each `SKILL.md`; this page does not repeat them.

| Skill | Called by | Input | Output | `allowed-tools` (frontmatter) | Main file |
|---|---|---|---|---|---|
| `pr-description` | `rez-delivery` (step 7, last); or run by hand | A diff: a named file (for example `changes.diff`) or `git diff main...HEAD` | One PR description: title line plus four fixed sections | `Read, Grep, Glob` | [SKILL.md](../../plugins/rezerwo-skills/skills/pr-description/SKILL.md) |
| `tests-from-criteria` | Standalone only | A file with numbered acceptance criteria (K1, K2, ...), optionally the code they refer to | Given/When/Then test cases, a coverage table, questions for the analyst | `Read, Grep, Glob` | [SKILL.md](../../plugins/rezerwo-skills/skills/tests-from-criteria/SKILL.md) |
| `decision-record` | Standalone only | A meeting note, a chat thread, or a written description of a decision | One ADR in the team format, returned as the reply | `Read, Grep, Glob, Write` | [SKILL.md](../../plugins/rezerwo-skills/skills/decision-record/SKILL.md) |

```mermaid
flowchart LR
  RD[rez-delivery] -->|step 7, diff from step 5| P[pr-description]
  M[changes.diff or git diff] --> P
  P --> PR[PR description]
  C[criteria file K1..Kn] --> T[tests-from-criteria]
  T --> TC[TC cases, coverage table, questions]
  N[note or thread] --> R[decision-record]
  R --> ADR[ADR-NNNN]
```

## Where the helpers sit in the workflow

- **`pr-description` is the last step of the delivery flow.** In the automated flow, `rez-delivery` runs
  `rez-plan`, `rez-plan-review`, a user approval checkpoint, `rez-implement`, and `rez-implementation-review`,
  and then runs `pr-description` as step 7. Before calling it, `rez-delivery` collects the changes itself
  (`git diff`, `git status --short`, and the full text of every untracked file) and keeps them in the
  conversation, so the helper does not need to ask the user for a diff. In the manual flow described in the
  [README](../../README.md), the same skill comes after `rez-implement`, and the user runs it by hand. That
  manual chain lists `rez-plan`, `rez-plan-review`, `rez-implement` and then the PR with `pr-description`; it
  does not list `rez-implementation-review`, which only the automated flow runs.
- **`tests-from-criteria` and `decision-record` are not called by any skill.** The README lists them as
  helper skills outside the ticket chain, and no `rez-*` skill invokes them. They are used on material the
  user already has.

### When to call a helper on its own

- **`pr-description`**: after you have a branch or diff that did not come from `rez-delivery` (for example a
  hand-written change), pass the diff, a `changes.diff` file, or `git diff main...HEAD` and paste the result into
  the pull request. The skill never commits, pushes, or opens the PR.
- **`tests-from-criteria`**: when a team has a file of numbered acceptance criteria (K1, K2, ...) and needs test
  cases before or alongside implementation. The output is a plan for tests; the skill does not write test files.
- **`decision-record`**: when a meeting note, chat thread, or written decision needs to become an ADR. Ask for a
  file only when you want one saved; otherwise the ADR is the reply.

The per-skill catalog is in [Skill Catalog](skill-catalog.md). The ticket flow as a whole is in
[Ticket to PR](../workflows/ticket-to-pr.md), and the orchestrator is described on the
[rez-delivery](rez-delivery.md) page.

## pr-description

**Purpose.** Write a pull request description a reviewer can read in a minute and know what to check.

**Input.** A diff. If the user names a file, the skill reads it in full. Otherwise it asks for
`git diff main...HEAD` or a file. For each changed file it may read the code around the change when the diff
alone does not explain what a changed function does. When `rez-delivery` calls it, the diff is the material
collected in its step 5.

**Output.** A ready-to-paste description with no preamble and no closing comment. The format is fixed: a
title line in the form `[area] imperative summary`, at most 72 characters, where the area is the module or
directory most of the change touches. It is followed by four sections in this order: `## Co się zmienia`
(one bullet per behavior change, with concrete before and after values), `## Dlaczego` (one to three
sentences), `## Jak sprawdzić` (checkboxes `- [ ]`, each a step a reviewer can run), and `## Ryzyka`. The
whole text is capped at 2500 characters.

**Rules that matter.**

- It describes only what is in the diff. If the reason for a change is not in code or comments, the text
  says `Powód: do uzupełnienia przez autora` instead of inventing one.
- Risks always consider data and records created before the change, API clients, and communication with
  users. If there is no risk, the section says `Brak zidentyfikowanych ryzyk` and explains why.
- Test changes are described only when they change the expected behavior.

**Eval outline.** Both cases use the `mini-app` fixture. The first applies the `refund-change` setup and
checks the title pattern, the sections, checkboxes and the 2500-character limit, with rubric items for the
threshold change (24 h to 12 h, refund share 50% to 70%) and for a risk to existing bookings. The second
applies the `money-rounding` setup and checks that the text explains the change from rounding down to
rounding to the nearest grosz, and that it does not present an invented business reason as fact.

## tests-from-criteria

**Purpose.** Turn acceptance criteria into test cases a tester or developer can implement directly, and show
with a coverage table that no criterion was skipped.

**Input.** A criteria file whose items are numbered; the skill uses the numbers as they appear in the file
(K1, K2, ...). If the repository has code that the criteria refer to, the skill reads it so that names and
values in the cases match the code. It must not modify code.

**Output.** A list of cases, a coverage table, and a questions section. Each case has a heading
`### TC-<criterion>.<number> [type] short name`, where `type` is `[pozytywny]`, `[brzegowy]` or `[negatywny]`
(for example `TC-3.2` is the second case for K3), and three bullets: `Given:` (initial state with concrete
values), `When:` (one action) and `Then:` (a checkable result). The output ends with `## Pokrycie` (a table
with columns `Kryterium` and `Przypadki`) and `## Pytania do analityka`, which lists ambiguities or says
`Brak`.

**Rules that matter.**

- Every criterion gets at least one positive case. A criterion with a number, threshold or limit also gets
  boundary cases, exactly at the limit and just beyond it. A criterion that forbids something gets a negative
  case.
- One case checks one thing.
- Anything not stated in the criteria goes to the questions section, not into a case.

**Eval outline.** Both cases use the `mini-app` fixture and a refund-related criteria file
(`kryteria/refund.md`) about rescheduling. The first checks the `TC-x.y [typ]` heading pattern, the
`## Pokrycie` and `## Pytania do analityka` sections, a row for K7, and a `[brzegowy]` case. Its rubric expects
boundary cases around the 12-hour threshold, cases for the two-reschedule limit including a third attempt,
and a question about an open point. The second case focuses on surcharges and refunds of the price
difference and checks the heading pattern, the Given/When/Then keywords and the coverage section; its rubric
expects concrete amounts and no requirements invented beyond the criteria.

## decision-record

**Purpose.** Write an architecture decision record (ADR) that lets a newcomer see what was chosen, among what
options, and what would have to change for the decision to be revisited.

**Input.** A note, a thread, or a description of a decision, given as a file path or in the prompt. The skill
extracts the problem, the options with their arguments, the chosen option, and the conditions for
reconsidering it.

**Output.** One ADR, returned as the reply. The skill writes a file only when the user asks for one; this is
why `Write` is in its `allowed-tools`. The structure is: a title `# ADR-NNNN: <decision as an affirmative
sentence>` (it states what was decided, not the topic); a metadata list with `Status:` (fixed to
`Zaakceptowana`), `Data:` and `Uczestnicy:`; and the sections `## Kontekst`, `## Rozważane opcje` (one
`### Opcja N: name` block per option, rejected ones included, each with `Za:` and `Przeciw:`), `## Decyzja`,
`## Konsekwencje` (positive, negative, and concrete follow-up tasks) and `## Kiedy wrócić do decyzji` (a
measurable trigger).

**Numbering.** The skill looks for `docs/adr/` or `adr/`, takes the last number and uses the next one. If
neither directory exists it uses `0001`. This repository has neither directory, so the default applies.

**Rules that matter.**

- Anything the format requires but the source lacks is written as `Nie ustalono`. The skill does not guess a
  date or participants; participants are recorded by role when names are absent.
- It does not add options or arguments that are not in the source.
- The ADR is capped at 4000 characters.

**Eval outline.** Both cases use the `mini-app` fixture. One turns a meeting note about a notification queue
into an ADR and checks the title pattern, `Status: Zaakceptowana`, the options section and the revisit section.
Its rubric expects the three options with arguments, a revisit condition tied to a volume of about 50 thousand
messages a day, and a consequence about showing messages not sent after three attempts. The other turns a chat
thread about API date formats into an ADR and checks the title, `## Konsekwencje` and the revisit section. Its
rubric expects the rejected header-versioning option to be kept, removal of old fields after two releases with
notice to the partner, and no invented date or participants.

## Eval runs and `allowed-tools`

The `allowed-tools` frontmatter is documentation for the model; it is not what the eval runner enforces. The
runner passes its own fixed tool list, `Skill`, `Read`, `Grep`, `Glob`, `Write(./**)` and `Edit(./**)`, to every
eval run. So `pr-description` and `tests-from-criteria` can write during evals even though their frontmatter
lists only the read tools. The linter does enforce a part of the frontmatter: an unrestricted `Bash` in
`allowed-tools` blocks the skill, and `WebFetch` or `WebSearch` produce a warning.

## Shared contract

All three skills follow the common skill contract: a `SKILL.md` with frontmatter, and `evals/cases.yaml` with
two cases, each with checks and a rubric. The contract, the linter and the eval runner are described in
[Skill contract](../concepts/skill-contract.md). `npm run lint` checks the contract of every skill in the plugin, so these three must pass it like the other
five `rez-*` skills and `rez-delivery`.

## Changing these skills

When you change a helper skill, keep its output format and its eval checks in step. The eval `regex` and
`contains` checks encode the mandatory headings and title pattern, so a renamed section breaks the check even
when the content is correct. The format items the checks pin down are:

- `pr-description`: the title pattern, the four section headings, and the `- [ ]` checkbox.
- `tests-from-criteria`: the `TC-x.y [typ]` heading, `## Pokrycie`, and `## Pytania do analityka`.
- `decision-record`: the `# ADR-NNNN:` title, `## Konsekwencje`, `## Kiedy wrócić do decyzji`, and
  `Status: Zaakceptowana`.

Because `rez-delivery` invokes `pr-description` by name at step 7, renaming that skill or changing what it
expects as input breaks the automated flow as well as its evals. Keep the `description` frontmatter specific:
the model decides whether to invoke a skill from that text alone. For the general change process, see the
[Skill contract](../concepts/skill-contract.md) page and the [change-a-skill](../workflows/change-a-skill.md) workflow.
