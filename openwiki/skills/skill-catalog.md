---
type: reference
title: Skill catalog for rezerwo-skills
description: Catalog of the eight skills in the rezerwo-skills Claude Code plugin, covering purpose, input, output file, allowed-tools, the SDLC order (plan, plan review, implement, implementation review) orchestrated by rez-delivery, helper skills, the rez- prefix, and the three installation paths with the project settings.
tags: [skills, claude-code, plugin, sdlc, catalog, installation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-09160a15c85836458c6d2077
    resource: repo://.claude-plugin/marketplace.json
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-fb39141cd3253038af03da16
    resource: repo://app/.claude/hooks/hook-blokada-prod.sh
  - id: openwiki-source-ff0fc3c16fd4fc3132052fcb
    resource: repo://plugins/rezerwo-skills/.claude-plugin/plugin.json
  - id: openwiki-source-8cbc6486def5f17683dd4b5f
    resource: repo://plugins/rezerwo-skills/skills/decision-record/SKILL.md
  - id: openwiki-source-d1c4b6ce804ad3297f49c1aa
    resource: repo://plugins/rezerwo-skills/skills/pr-description/SKILL.md
  - id: openwiki-source-6ddb6fbd0bc76bc0d381557f
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/evals/cases.yaml
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-a9cc89c263bc6f8ddfcea560
    resource: repo://plugins/rezerwo-skills/skills/rez-implement/SKILL.md
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-776aae747fed6e109d55f744
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/evals/cases.yaml
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-cf3240b7d022fae71db01578
    resource: repo://plugins/rezerwo-skills/skills/tests-from-criteria/SKILL.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Skill catalog for rezerwo-skills

The `rezerwo-skills` repository ships one Claude Code plugin, named `rezerwo-skills`, from
`plugins/rezerwo-skills/`. The plugin is owned by Rezerwo: the root marketplace lists `Rezerwo` as the
owner, and the plugin's `plugin.json` names `Rezerwo` as the author. The plugin contains eight skills under
`skills/`. One of them, `rez-delivery`, is an orchestrator that runs the four SDLC skills in order. Three
more are helpers for pull requests, test cases, and architecture decision records. This page is the index.
Each skill's behavior lives in its own `SKILL.md`; this page does not reproduce those files. For the
contract every skill must meet, see [Skill contract](../concepts/skill-contract.md).

## The eight skills

The table lists each skill with its purpose, the input it expects, the output it produces, and the
`allowed-tools` declared in its frontmatter. The output column gives the file path when the skill writes
one. Otherwise it says where the result goes.

| Skill | Purpose | Input | Output (file path) | allowed-tools |
|---|---|---|---|---|
| [rez-delivery](../../plugins/rezerwo-skills/skills/rez-delivery/SKILL.md) | Run the whole flow for one ticket: plan, plan review, stop for approval, implementation, collect changes, implementation review, PR description | Ticket ID such as `REZ-101` or `T-201`, found under `**/<ID>.md` outside `.plans/` | Files in `.plans/` from the sub-skills; summary of both verdicts and the PR description in chat | Skill, Read, Grep, Glob, Write, Edit, Bash(dotnet test:*), Bash(npm test:*), Bash(git diff:*), Bash(git status:*) |
| [rez-plan](../../plugins/rezerwo-skills/skills/rez-plan/SKILL.md) | Plan a ticket: scope, files, steps, tests, risks | Ticket ID such as `REZ-101` or `T-201`, found under `**/<ID>.md` | `.plans/<ID>.md` | Read, Grep, Glob, Write |
| [rez-plan-review](../../plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md) | Judge whether a plan is ready before coding starts | `.plans/<ID>.md` plus the ticket | `.plans/<ID>-review.md` | Read, Grep, Glob, Write |
| [rez-implement](../../plugins/rezerwo-skills/skills/rez-implement/SKILL.md) | Write code and tests step by step from the plan | `.plans/<ID>.md` plus the ticket | Changes in the repository; reply lists changed files (no fixed file) | Read, Grep, Glob, Write, Edit, Bash(dotnet test:*), Bash(npm test:*) |
| [rez-implementation-review](../../plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md) | Review the implementation against the diff, plan, and ticket | Diff file if given, otherwise the output of `git diff main...HEAD` supplied by the user (in CI the diff is written to `changes.diff`); plus the plan and ticket | `.plans/<ID>-impl-review.md` | Read, Grep, Glob, Write |
| [pr-description](../../plugins/rezerwo-skills/skills/pr-description/SKILL.md) | Write a pull request description in the team format | Diff (file or `git diff main...HEAD`) | Chat reply only; no file | Read, Grep, Glob |
| [tests-from-criteria](../../plugins/rezerwo-skills/skills/tests-from-criteria/SKILL.md) | Turn acceptance criteria into Given/When/Then test cases with a coverage table | File with acceptance criteria | Chat reply only; no file | Read, Grep, Glob |
| [decision-record](../../plugins/rezerwo-skills/skills/decision-record/SKILL.md) | Turn a note, chat thread, or decision description into an ADR | Source material named by the user | Chat reply; the skill writes a file only when the user asks, with the number taken from an existing ADR directory | Read, Grep, Glob, Write |

Details in the table that matter in practice:

- Only `rez-implement` and `rez-delivery` can edit existing files, and only they declare scoped `Bash`
  entries (`dotnet test` and `npm test`). `rez-delivery` also has `Bash(git diff:*)` and
  `Bash(git status:*)` for reading changes; it has no commit, push, or branch commands. The planning and
  review skills that write to `.plans/` have `Write` but no `Edit` or `Bash`.
- `rez-delivery` is the only skill that declares `Skill`, because it invokes the other skills.
- `decision-record` declares `Write`, but its instructions tell it to save a file only on request. The
  file name and number follow the ADR numbering rule in that skill.

## The SDLC path and its orchestrator

The four SDLC skills are meant to run in order: plan, plan review, implementation, implementation review.
Each step hands its result to the next. The plan and both reviews are files in `.plans/`, and the
repository README says they are part of the pull request. `rez-implement` writes no file in `.plans/`: it
changes code and tests in the repository, and `rez-delivery` collects those changes for the implementation review. `rez-delivery` drives this order for one ticket,
passing files between the steps and reporting to the user. The flow is also used in the team's workshop
exercise described in the [ticket-to-PR workflow](../workflows/ticket-to-pr.md).

```mermaid
flowchart TD
  A["Ticket REZ-101 in tickets folder"] --> B["rez-plan writes .plans/ID.md"]
  B --> C["rez-plan-review writes ID-review.md"]
  C --> D{"Verdict ready?"}
  D -- "changes needed" --> B
  D -- "ready" --> H{"User approves plan?"}
  H -- "no, changes requested" --> B
  H -- "yes" --> E["rez-implement changes code and tests"]
  E --> F["rez-delivery collects git diff and new files"]
  F --> G["rez-implementation-review writes ID-impl-review.md"]
  G --> I["pr-description shows PR text"]
```

Caption: the SDLC path from ticket to implementation review, as run by `rez-delivery`. The loop back to
the plan follows the "changes needed" verdict and the user's answer at the approval checkpoint; the
individual skills do not define the loop themselves.

Order of operations in `rez-delivery`:

1. Locate the ticket and inspect `.plans/`. A missing ticket stops the flow. An existing `<ID>.md` that the
   user has not approved restarts at the plan review; an approved one restarts at implementation.
2. Run `rez-plan`, then `rez-plan-review`.
3. Stop at the approval checkpoint. The user receives the plan path, a short summary, the review verdict,
   and the finding counts per severity. The flow does not continue in the same turn.
4. After approval, run `rez-implement`.
5. Read the changes with `git diff` and `git status --short`, plus every untracked file. These are passed to
   the next step, so the user is not asked for the diff again.
6. Run `rez-implementation-review`.
7. Run `pr-description` and show the result. Committing, pushing, switching branches, and opening the pull
   request remain the user's job.

Each stage has rules that a change to the skill must keep:

- **Delivery (`rez-delivery`)**: it does not do a step's work itself when a skill exists for that step. It
  uses git only for reading. Its final output lists the files created or changed per step and both review
  verdicts.
- **Plan (`rez-plan`)**: the plan is written in English, has the sections Scope, Files to change, Steps,
  Tests, and Risks, and contains at most 10 steps. It must name real files and functions. The skill
  overwrites an existing `.plans/<ID>.md`.
- **Plan review (`rez-plan-review`)**: the verdict is `ready` or `changes needed`. It is `changes needed`
  when at least one finding is `critical` or `major`. The checklist requires every acceptance criterion
  to map to at least one step and one test.
- **Implementation (`rez-implement`)**: it follows the plan steps in order, reads each file before
  changing it, and must not change existing tests unless the plan requires it. It must not add new
  dependencies.
- **Implementation review (`rez-implementation-review`)**: the verdict is `approve`, `changes needed`, or
  `reject`. Findings use the severities `critical`, `major`, and `minor`, and point to `file:line`.

## Helper skills

The three helpers are independent of the SDLC chain: their instructions do not reference `.plans/`, and
their `allowed-tools` do not include `Bash`. Their formats are fixed by their instructions:

- `pr-description` produces a title in the form `[area] imperative summary` of at most 72 characters,
  followed by four sections: what changes, why, how to check (checkbox items), and risks. It describes
  only what is in the diff.
- `tests-from-criteria` numbers each test case by criterion and type (`[pozytywny]`, `[brzegowy]`,
  `[negatywny]` in the skill's own wording), and ends with a coverage table and a list of open questions for
  the analyst.
- `decision-record` produces an ADR with status, context, considered options, decision, consequences, and
  a measurable condition for revisiting the decision.

## The rez- prefix

The `rez-` prefix separates the team's planning, implementation, and orchestration skills from Claude Code's
built-in commands. The README names `/plan`, `/review`, and `/security-review` as the built-in commands that
the prefix keeps apart. The lint script requires that the `name` field match the directory name
(see [Skill contract](../concepts/skill-contract.md)).

## Discovery and triggering

Each skill's `description` is the text Claude uses to decide when to load it. The descriptions of the
SDLC skills include trigger phrases in Polish, such as "zaplanuj ticket" for `rez-plan` and "zrób review
planu" for `rez-plan-review`. `rez-delivery` triggers on requests to take a ticket through the whole flow,
such as "przeprowadź REZ-101 przez cały przepływ", "deliver REZ-101", or "/rez-delivery REZ-101", and its
description says it is not for a single step. Changing a description therefore changes when the skill runs,
not only how it is documented. The lint script limits `description` to 1024 characters and warns when it is
shorter than 40.

## Installation

The plugin can be installed in three ways. Each one loads the same `skills/` directory, so all eight skills
come along.

1. **Marketplace in this repository.** The root `.claude/settings.json` declares
   `extraKnownMarketplaces` with a directory source at `"."` and sets
   `enabledPlugins` to `rezerwo-skills@rezerwo-skills`. The root `.claude-plugin/marketplace.json` lists
   one plugin with source `./plugins/rezerwo-skills` and version `0.2.0`, which matches
   `plugins/rezerwo-skills/.claude-plugin/plugin.json`. Project settings apply only after the directory is
   trusted. If Claude does not see the plugin, the README gives the manual commands
   `/plugin marketplace add ./` and `/plugin install rezerwo-skills@rezerwo-skills`.
2. **`--plugin-dir` for tests and headless runs.** Running `claude --plugin-dir ./plugins/rezerwo-skills`
   loads the plugin from the working tree without a marketplace. The README recommends it for `claude -p`
   and for trying a changed skill quickly.
3. **`npx skills`.** `npx skills add <org>/<repo> -a claude-code` copies the skills into the project's
   repository, where they can be edited locally. The README contrasts this with the plugin route: plugin
   installs update together with the plugin, while copied skills do not.

The plugin route in another project uses `/plugin marketplace add <org>/<repo>` followed by
`/plugin install rezerwo-skills@rezerwo-skills`.

### Project settings in .claude/settings.json

The root `.claude/settings.json` also carries project-level safety settings that apply to every session
in this repository:

- `permissions.allow` permits `Bash(dotnet test *)`.
- `permissions.deny` blocks reads of `./app/.env`, `./app/.env.local`, `./app/prod.db`, and `./.env`.
- `permissions.ask` asks before `Bash(git push *)` and `PowerShell(git push *)`.
- `hooks.PreToolUse` runs `app/.claude/hooks/hook-blokada-prod.sh` for `Bash` and
  `hook-blokada-prod.ps1` through `powershell.exe` for `PowerShell`. These hooks belong to the application
  and are not part of the plugin.

These settings are declared in a separate file from each skill's `allowed-tools` frontmatter, so a reader
checking tool access should look at both.

## Quality checks that touch every skill

The `skill-check` workflow runs on pull requests to `main` that touch files other than the OpenWiki output under
`openwiki/`. Its `detect` job runs `scripts/changed-skills.mjs`, which lists the skill directories a pull request
touches, matching paths under `plugins/<plugin>/skills/<skill>/`. Its `lint` job passes only those directories
to `scripts/lint-skill.mjs`. Each skill directory carries an `evals/cases.yaml` next to its `SKILL.md`. The lint
script blocks a skill when:

- `SKILL.md` is missing, or `name` does not equal the directory name;
- `allowed-tools` contains an unrestricted `Bash`;
- the skill declares `hooks`, contains a `.claude/` directory, or contains a script, executable, or hooks file;
- `SKILL.md` exceeds 500 lines;
- `evals/cases.yaml` does not contain 2 to 3 cases, or a case lacks an `id`, `fixture`, `prompt`, or `rubric`.

The lint script also flags risky patterns such as `curl`, references to `.env` files, and `rm -rf`, and
flags any URL whose host is not on its allowlist. The [`app-check`](../../.github/workflows/app-check.yml) workflow runs the two review agents only for the
matching changes: the plan review for changed `.plans/<ID>.md` files, and the implementation review when `app/`
changes. Both run `scripts/agent-review.mjs` from the base-branch checkout (`trusted/`), and that script loads
`rez-plan-review` or `rez-implementation-review` from its own checkout, never from the pull request. A pull
request therefore cannot change the instructions that review it. The
[Skill contract](../concepts/skill-contract.md) page covers the full contract, and
[Trust boundaries](../concepts/trust-boundaries.md) covers the CI isolation model.

## Related pages

- [Planning and review skills](planning-and-review-skills.md) describes the SDLC skills in more depth.
- [Helper skills](helper-skills.md) describes `pr-description`, `tests-from-criteria`, and `decision-record`.
- [Skill contract](../concepts/skill-contract.md) defines what a skill must provide to pass lint.
- [Ticket to PR](../workflows/ticket-to-pr.md) walks through the workflow that uses these skills.
- [Trust boundaries](../concepts/trust-boundaries.md) explains how CI isolates skills from pull requests.
