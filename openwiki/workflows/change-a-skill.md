---
type: "Reference"
title: "Changing a skill: from branch to eval result"
description: "Step-by-step procedure for changing an existing rez-* skill or adding a new one in rezerwo-skills: branch, edit SKILL.md and evals/cases.yaml, run the free local lint, open a PR, read the skill-check gate and report, and account for the security and eval model calls that run on every push that changes a skill."
tags: [skills, workflow, pull-request, skill-check, eval, lint, ci, cost]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-1307a98427393d045f958ba3
    resource: repo://.github/CODEOWNERS
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-4c11f62f85465ffedde0662f
    resource: repo://scripts/lib/skill.mjs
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
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Changing a skill: from branch to eval result

This page walks a skill author through changing an existing skill or adding a new one in this repository. It covers the branch, the edit, the free local lint, the pull request, the `skill-check` gate, the model-based security review and eval that CI runs automatically, reading the PR comment, and the next iteration. The rules for skill files live in [Skill contract](../concepts/skill-contract.md); the eval internals live in [Skill Eval Harness (run-eval.mjs)](../architecture/eval-harness.md); the trust model behind the CI split is in [Trust boundaries in CI](../concepts/trust-boundaries.md); the pipeline as a whole is described in [Skill check pipeline](../operations/skill-check-pipeline.md). The author-facing instructions are in [CONTRIBUTING.md](../../CONTRIBUTING.md).

Two rules shape the whole loop:

- **Only lint is free.** The security review and the eval both call a model. In the current `skill-check` workflow both run automatically for every PR that changes a skill, with no label needed. Run the free lint before each push, and push deliberately.
- **Eval is information, not a gate.** The `gate` check decides on lint and the security review. A merge needs a green `gate` and the review of a repository owner. The eval result is for the author and the reviewer to read.

## The author loop

```mermaid
flowchart TD
  A["Create branch in this repository"] --> B["Edit SKILL.md or evals/cases.yaml"]
  B --> C["Run lint locally, no model calls"]
  C --> D{"Lint has a block?"}
  D -- yes --> B
  D -- no --> E["Open PR to main"]
  E --> F["skill-check: lint, security review, eval, report"]
  F --> G{"gate green?"}
  G -- no --> B
  G -- yes --> H["Read PR comment: lint, security, eval section"]
  H --> I{"Eval result acceptable?"}
  I -- no --> B
  I -- yes --> J["Owner review, then merge"]
```

Caption: the author loop. Lint and the `gate` are the hard checks; the eval section is read by a person before the owner reviews and merges.

## 1. Work from a branch

CONTRIBUTING.md asks contributors to fork `jploskonka/rezerwo-ai-toolkit`, push a branch to the fork, and open the PR against `main`. The `skill-check` workflow does not check whether the PR head is a fork. Its only repository-identity condition is a skip for a PR from this repository's own `openwiki/update` branch, so a fork PR that changes a skill goes through the same detect, lint, security, eval and report jobs as any other PR. Because the workflow runs on `pull_request_target`, the security and eval steps receive `ANTHROPIC_API_KEY` from the base repository. Whether fork PRs should reach that key is a policy question covered in [Trust boundaries in CI](../concepts/trust-boundaries.md); do not assume that paid steps are skipped for forks. Also avoid naming a branch `openwiki/update`, because a PR from that branch in this repository is skipped by the workflow.

```bash
git switch -c skill/<your-name>-<skill-name>
```

## 2. Edit the skill

A skill is a directory under `plugins/rezerwo-skills/skills/<name>/` with a `SKILL.md` and an `evals/cases.yaml`. A change to any file under that directory selects the skill for CI, provided the directory still exists in the PR head; a PR that deletes a whole skill directory selects nothing for it. Changes outside skill directories, for example to `scripts/` or `CONTRIBUTING.md`, select no skill: the skill jobs do nothing and the gate passes without checking them.

What the linter checks in `SKILL.md`:

- the frontmatter `name` must equal the directory name and use lowercase letters, digits and hyphens; `description` is required, at most 1024 characters, and warned about below 40 characters;
- `allowed-tools` must not grant unrestricted `Bash`, and the skill must not declare `hooks`;
- the file must stay within 500 lines;
- the directory must not contain `.claude/`, symbolic links, executable files, script files or hook files;
- text files in the skill must not reference URL hosts outside the allowlist in `scripts/lint-skill.mjs`.

The `description` is the only text the model uses to decide to load the skill, so write it with the words a requester would use, and say both what the skill does and when to use it.

In `evals/cases.yaml`, a skill needs 2 or 3 cases. Each case needs a unique `id`, a `fixture`, a `prompt`, and a non-empty `rubric`. `output` must be `@diff` or a relative path without `..`. Check types are limited to `contains`, `not_contains`, `regex`, and `max_chars`. The optional `setup` and `with_skills` fields are validated too; the full rules are in the [Skill contract](../concepts/skill-contract.md).

```yaml
cases:
  - id: krotka-nazwa
    fixture: mini-app            # katalog w fixtures/
    setup: refund-change         # opcjonalnie: łatka z fixtures/mini-app/patches/ – trafia do changes.diff
    with_skills: [rez-plan]      # opcjonalnie: inne skille z pluginu potrzebne w przebiegu (np. ogniwa
                                 # orkiestratora); zawsze w wersji z main, w obu wariantach
    prompt: "Polecenie tak, jak napisałby je człowiek."
    output: .plans/T-201.md      # opcjonalnie: oceniany jest ten plik (albo "@diff" – zmiany w kodzie),
                                 # domyślnie końcowa odpowiedź modelu
    checks:                      # deterministyczne, liczone skryptem
      - type: contains           # contains | not_contains | regex | max_chars
        value: "## Sekcja"
      - type: regex
        value: "^\\[[a-z]+\\] "
        flags: "m"
        description: "Opis checka do raportu"
    rubric:                      # oceniane przez sędziego, 0–2 pkt za kryterium
      - "Konkretne, sprawdzalne kryterium"
```

Eval also has its own input filter, `scripts/eval-preflight.mjs`, which runs in CI before any model call. It accepts only non-executable `.md`, `.yml` and `.yaml` files, rejects symbolic links and hidden path components, rejects Claude configuration files and dynamic-command syntax, and allows only the frontmatter fields `name`, `description` and `allowed-tools` in `SKILL.md`. A rejection stops the eval and appears in the PR comment as "Eval zablokowany przed wywołaniem modelu" with the reason. Stray hidden files such as editor metadata inside a skill directory will therefore block the eval, not the gate.

**Tip:** a model without the skill usually handles the general content well. A skill adds value where it carries knowledge the model lacks: team conventions, a required format, sections, order, or limits. The checks should test exactly those points; otherwise the eval shows "no improvement" even for a good skill.

The shared `mini-app` fixture contains a booking-room refund module, acceptance criteria, tickets, decision notes and patches. If a case needs data the fixture does not have, add it in a separate PR that needs owner review. Keep test data free of secrets, personal data and company data, as [CONTRIBUTING.md](../../CONTRIBUTING.md) requires.

## 3. Lint locally (free)

Local lint runs the same `scripts/lint-skill.mjs` that CI runs. It makes no network calls, needs no key and calls no model. Lint-only work therefore needs only dependency installation and one command:

```bash
npm ci
node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/<skill-name>
```

The exit code is 1 when any skill gets a `block` verdict. A `warn` verdict prints a line but does not fail. Add `--json out/lint.json` to keep the result. To lint every skill, run `npm run lint`, which passes every directory under `plugins/rezerwo-skills/skills/*` to the same script. Run `npm test` only when you change `scripts/` or the contract rules, because it runs the script tests.

The local run uses the lint script from your branch. In CI the lint job runs the copy from the base commit, so a PR that edits the linter is judged by the old rules. A PR therefore cannot relax the rules that judge it, but a local pass on a changed linter is not a guarantee of a CI pass.

## 4. Open the pull request and read the gate

The `skill-check` workflow runs for pull requests to `main`, `workshop-a` and `workshop-b` on `opened`, `synchronize` and `reopened` events. A PR that touches only `openwiki/**` paths (other than `openwiki/INSTRUCTIONS.md`) does not start it. A new push cancels the in-flight run for the same PR. It does not listen for `labeled` events and no job reads or removes the `run-eval` label, so the pushes alone decide whether the model steps run.

```mermaid
flowchart TD
  A["PR opened, synchronize or reopened"] --> B["detect: changed skill dirs and count"]
  B --> C["lint: trusted lint-skill.mjs on PR skill dirs"]
  C --> D["security: model review per changed skill, read-only"]
  D --> E["eval: preflight, then run-eval per changed skill"]
  B --> F["gate: needs detect, lint and security"]
  C --> F
  D --> F
  C --> G["report: one PR comment and metrics"]
  D --> G
  E --> G
  G --> H["Comment with lint, security and eval sections"]
```

Caption: the `skill-check` job graph. `gate` is the job that turns lint and security results into the PR result; `eval` and `report` never feed it.

The jobs run in this order:

1. `detect` lists the changed skill directories and writes `count`.
2. `lint` runs the linter on those directories from the PR head, using the base copy of the script. It is skipped when `count` is 0.
3. `security` runs a model-based review for each changed skill. It needs `lint`, so it is skipped when lint fails. The reviewer may only use `Read`, `Grep` and `Glob`. Its default budget is 0.3 USD per skill (`SECURITY_BUDGET_USD`) with a 180-second timeout. A verdict of `block` or `error` makes the job fail. A missing verdict is recorded as `error`, never as a pass.
4. `eval` runs for the same changed skills; see section 5. It never affects the gate.
5. `report` runs whatever the lint, security and eval results are. It posts or updates one comment on the PR, uploads `metrics.json`, and sends the metrics to Langfuse when the Langfuse secrets are set. The gate does not depend on `report`, so a Langfuse send error does not change the gate result.
6. `gate` decides the PR result. It runs with `if: always()`, so a skipped required check cannot count as green.

| Situation | Gate result |
|---|---|
| `detect` did not succeed | Fails |
| No skill directory changed | Passes, including from a fork |
| Changed skill, lint did not succeed (block) | Fails, and `security` is skipped |
| Changed skill, security returned block or error | Fails |
| Lint and security both succeed | Passes, whatever eval shows |

The gate does not check the fork state of the PR; a fork PR that changes a skill is decided on lint and security like any other.

**Cost:** every push to a PR that changes a skill runs one security review per changed skill, followed by the eval if security succeeded. Several small pushes are several sets of model calls.

## 5. Eval: runs automatically and costs model calls

The `eval` job runs whenever `detect` succeeded and at least one skill changed. It runs `eval-preflight.mjs` without secrets first. If the preflight rejects any changed skill, its step fails, the model step is skipped, and the reasons appear in the report. Otherwise the model step runs only when `security` succeeded, and then it runs one `run-eval.mjs` process per changed skill, one after another:

- If the base commit already has the skill (`trusted/<skill>/SKILL.md` exists), the run compares the PR version (candidate) with the base version (baseline). The eval columns are labelled `Przed (main)` and `Po (PR)`.
- If the skill is new, the run compares the skill with and without the skill loaded. The columns are labelled `Bez skilla` and `Ze skillem`.
- A failure in one skill prints a `::warning::` and the remaining skills still run.

Budgets, set per `run-eval.mjs` process, which means per skill:

- `EVAL_CASE_BUDGET_USD`, default 0.5 USD, caps each agent run. A case has two agent runs.
- A fixed 0.20 USD cap applies to the judge call for each case.
- `EVAL_BUDGET_USD`, default 2 USD in CI, is checked before each case. Once the process has spent it, the remaining cases of that skill are recorded as `skipped_budget`. A case that has already started can finish above the total.

One case can therefore cost up to about 1.2 USD (two agent runs of 0.5 USD plus a 0.2 USD judge). A PR with several changed skills can spend up to the total budget for each skill. There is no author-side switch: the only way to avoid the eval for a change is to keep the change out of skill directories. To run an eval by hand, see [Local paid checks](#local-paid-checks).

## 6. Read the report

The PR comment is one comment, found by a bot-written marker and updated on each run. It has three parts:

- a table with one row per changed skill: lint verdict, security verdict, and the gate outcome;
- collapsed findings for each skill, with lint findings and the security summary and quotes;
- the eval section, built only from the current run. A later run that does not evaluate a skill does not keep an older eval section. When eval produced nothing, the comment shows either the preflight rejection reasons or a note that eval was skipped because lint or security blocked the skill.

The eval section shows, for each case, the status, the reference score, the candidate score, the cost and the duration. A score is the number of deterministic checks passed plus the judge's rubric points, out of checks plus 2 points per criterion. The verdict line says whether the new version improves, does not change, or worsens the score, and it reports the cost change as a percentage.

Read the section with these rules:

- **Status `ok`** means both variants ran, the candidate loaded the skill, and the judge answered. Only `ok` cases count in the totals.
- **Status `skill_not_invoked`** means the model did not load the skill for that prompt. The comment asks you to fix `description`. Until it is fixed, the score says little about the skill's content.
- **Status `error`** means an agent run failed or the judge returned no structured output. Those cases add no points.
- **Status `skipped_budget`** means the budget of that skill's eval run was spent before the case started.
- **The `casesChanged` warning** (`⚠️ zmienione przypadki`) appears when the PR also changes `evals/cases.yaml`. Both versions were scored on the PR's cases, so a reviewer must check that the new cases are not easier.
- **One run per variant.** The footer says that differences of one or two points may be noise. Do not treat a one-point change as proof.

A rising score with a much higher cost is not automatically better. The comment shows both, so decide on the combination.

## 7. Iterate

Work through the report in this order:

1. **Lint block.** Fix the named rule. The message names the file and the line. Re-run the local lint first; it costs nothing.
2. **Security block or error.** Read the quoted finding. A real instruction-level problem (for example a command that reads secrets) needs a rewrite. A model error or a missing verdict needs only a new push.
3. **Eval flat or worse.** Check the `skill_not_invoked` and `error` statuses before judging the content. Then check whether the case checks test what the skill adds: conventions, required format, sections, order, or limits.
4. **Changed cases.** Do not make the cases easier to pass. Keep case changes in a separate, clearly described commit so the reviewer can compare.

Every push that changes a skill reruns security and eval. Batch several changes into one push where you can.

## Merge

Merging needs both of these:

- the `gate` check is green, which means lint and security passed on the latest commit;
- a repository owner has reviewed the change. [CODEOWNERS](../../.github/CODEOWNERS) assigns owner review for `.github/`, `.claude/`, `app/.claude/`, `scripts/`, `prompts/`, `schemas/`, `fixtures/`, `package.json` and `package-lock.json`.

The eval section is part of the review input, not a condition. A PR with a worse eval score can still merge if the owner accepts the reason, and a PR with a better score still needs the review.

## Local paid checks

The commands below make model calls. Run them only when the change needs them.

| Command | Model calls | Use when |
|---|---|---|
| `npm run lint` | none | Every skill change |
| `npm test` | none | Changes to `scripts/` or lint rules |
| `node scripts/security-review.mjs <skill-dir>` | one agent run per skill | Before a PR that changes instructions or permissions |
| `node scripts/run-eval.mjs <skill-dir> --baseline <base-dir>` | two agent runs and one judge per case | Only to show a behaviour change |
| `npm run test:leak` | one agent run | Only when eval isolation changes |

The security review and the eval need a logged-in Claude Code or `ANTHROPIC_API_KEY`. The scripts do not ask for confirmation before spending. See [Local verification](../operations/local-verification.md) for the full list and [Cost and limits](../operations/cost-and-limits.md) for the budgets across the pipeline.

## Related pages

- [Skill contract](../concepts/skill-contract.md) lists every lint rule for `SKILL.md` and `evals/cases.yaml`.
- [Skill Eval Harness (run-eval.mjs)](../architecture/eval-harness.md) explains how a case is run, judged, and scored.
- [Skill check pipeline](../operations/skill-check-pipeline.md) describes the CI workflow end to end.
- [Trust boundaries in CI](../concepts/trust-boundaries.md) explains which PR code the CI jobs trust and which secrets reach them.
- [Local verification](../operations/local-verification.md) lists the local commands and their costs.
