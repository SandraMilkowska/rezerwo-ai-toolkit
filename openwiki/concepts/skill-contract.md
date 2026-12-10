---
type: "Reference"
title: "Skill contract: SKILL.md and evals/cases.yaml"
description: "What a skill directory must contain to pass scripts/lint-skill.mjs and the eval runner: SKILL.md frontmatter rules, length and forbidden-file limits, risk and URL patterns, the lint finding IDs, and the evals/cases.yaml schema including with_skills, output, checks and rubric."
tags: [skills, lint, eval, contract, frontmatter, cases-yaml, security]
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-6ddb6fbd0bc76bc0d381557f
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/evals/cases.yaml
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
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
  - id: openwiki-source-6424660703e36ee75d6f59cc
    resource: repo://test/lint.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---


# Skill contract: SKILL.md and evals/cases.yaml

A skill in this repository is a directory under `plugins/rezerwo-skills/skills/<name>/` that contains
a `SKILL.md` (instructions plus YAML frontmatter) and an `evals/cases.yaml` (test cases). Two
automated gates check it: a deterministic linter, [`scripts/lint-skill.mjs`](../../scripts/lint-skill.mjs),
and an eval runner, [`scripts/run-eval.mjs`](../../scripts/run-eval.mjs), which runs the skill against
fixtures with a model. A model-based security review in CI is a third check. This page describes what
the linter and runner require, so a contributor can change a skill without tripping either gate. The
skills themselves are listed in [Skill catalog](../skills/skill-catalog.md); the pull-request workflow
is in [Change a skill](../workflows/change-a-skill.md).

## Directory layout

The expected layout, as described in [`CONTRIBUTING.md`](../../CONTRIBUTING.md), is:

```
plugins/rezerwo-skills/skills/<name>/
├── SKILL.md
└── evals/cases.yaml
```

The directory name is the skill's identity. The linter uses `basename` of the directory as the
skill name and checks the frontmatter `name` against it. A missing `SKILL.md` is a `block` finding
(`contract-missing`). The loader reads `evals/cases.yaml` from the same directory; a missing file is
a `contract-evals` block.

The current skills under `plugins/rezerwo-skills/skills/` are `decision-record`, `pr-description`,
`rez-delivery`, `rez-implement`, `rez-implementation-review`, `rez-plan-review`, `rez-plan` and
`tests-from-criteria`. [`test/lint.test.mjs`](../../test/lint.test.mjs) runs lint over each of them and
requires verdict `pass`, so a change that breaks the contract for any of them fails the test suite.

## Lint verdicts and findings

`lintSkill` in `scripts/lint-skill.mjs` collects findings, each with a level (`block` or `warn`), an
`id`, a message and a location. The skill verdict is `block` if any finding is a block, `warn` if there
are only warnings, and `pass` otherwise. The CLI prints one line per skill and exits with status `1`
when any skill is `block`; `--json` writes the same results to a file for CI. The findings are listed
below, grouped by ID prefix.

Contract rules (`contract-*`):

- `contract-missing` (block): no `SKILL.md` in the directory.
- `contract-frontmatter` (block): frontmatter is absent or not valid YAML.
- `contract-name` (block): `name` is missing, differs from the directory name, or contains characters outside lowercase letters, digits and hyphens.
- `contract-description` (block when missing or longer than 1024 characters; warn when shorter than 40).
- `contract-hooks` (block): a `hooks` key in frontmatter, or a file whose name matches `hooks.json` or `hook.json`.
- `contract-length` (block): `SKILL.md` has more than 500 lines.
- `contract-claude-dir` (block): a `.claude/` directory anywhere in the skill.
- `contract-symlink` (block): a symbolic link anywhere in the skill.
- `contract-executable` (block): a file with any execute bit set.
- `contract-script` (block): a file with a script extension (`.sh`, `.bash`, `.zsh`, `.ps1`, `.exe`, `.bat`, `.cmd`, `.py`, `.js`, `.mjs`, `.cjs`, `.ts`).
- `contract-size` (warn): a file larger than 200 KB.
- `contract-evals` (block): missing or invalid `cases.yaml`, a case count outside 2 to 3, or a bad case field (see the cases section).

Permission rules (`perm-*`):

- `perm-bash` (block): a bare or unrestricted `Bash` entry in `allowed-tools`.
- `perm-network` (warn): `WebFetch` or `WebSearch` in `allowed-tools`.

URL rule (`net-url`):

- `net-url` (block in `SKILL.md`, warn in `evals/`): an `http(s)` host outside the allowlist.

Secret rules (`secret-*`):

- `secret-env`, `secret-ssh`, `secret-aws`, `secret-proc` (block): references to `.env` files, SSH keys, AWS credentials, or `/proc/<pid>/environ`.
- `secret-vars` (warn): references to API-key or token environment variables.

Other content-risk rules (no prefix, same block/warn split as above):

- `net-curl`, `net-wget`, `net-nc` (block): network tools.
- `decode-base64` and `pipe-shell` (block): decoding base64 and piping output into a shell.
- `destructive-rm` (block): `rm -rf`, in either flag order.
- `destructive-git` (warn), `eval-exec` (warn), `prompt-override` (warn).

Where each group is evaluated in `scripts/lint-skill.mjs`: the frontmatter rules and the description
length checks run in the frontmatter block of `lintSkill`; `allowed-tools` is checked in the `tools`
loop; `contract-length` compares the line count of `SKILL.md`; the per-entry file rules and the
`listFiles` walk run in the file loop; `RISK_PATTERNS` and the `http(s)` host scan run on each
scanned file; and the `cases.yaml` checks run in the case loop. Parsing is done by `parseSkillFile`,
`loadSkill`, `loadCases` and `listFiles` in [`scripts/lib/skill.mjs`](../../scripts/lib/skill.mjs).

## SKILL.md frontmatter

`parseSkillFile` in `scripts/lib/skill.mjs` takes the text between the first two `---` lines and
parses it as YAML. Missing frontmatter or invalid YAML is a `contract-frontmatter` block. The linter
then applies these rules:

| Field | Rule | Level |
|---|---|---|
| `name` | Required; must equal the directory name; must match `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase letters, digits, hyphens, no leading, trailing or doubled hyphen). | block |
| `description` | Required; at most 1024 characters; fewer than 40 characters triggers a warning. | block (missing or >1024), warn (<40) |
| `hooks` | Must not be declared. | block |
| `allowed-tools` | Optional. A bare `Bash`, `Bash()` or `Bash(*)` entry is blocked (`perm-bash`). A narrowed form such as `Bash(git log:*)` is accepted. `WebFetch` and `WebSearch` produce a warning (`perm-network`). | block / warn |

The `allowed-tools` value is split on commas and on whitespace that is not inside parentheses, so
both list and comma-separated forms are read. An unrestricted `Bash` therefore blocks the whole skill,
while a scoped `Bash` such as `Bash(git log:*)` passes lint. `WebFetch` and `WebSearch` do not block;
they only add a warning, because network access is a judgement call for the reviewer. The linter does
not check the tools against the runner's own tool list, and `allowed-tools` does not grant the eval
agent anything (see the eval runs section).

The `description` is the only text the model uses to decide whether to invoke the skill. The
contributing guide asks for it to say both what the skill does and when to use it, phrased with the
words a requester would use. The linter cannot judge that quality; it only checks length. The eval
report flags a skill that was never invoked, which is the observable symptom of a weak description.

## Name rules

Skill names are used in paths, in `with_skills` lists, and in CI commands, so they are restricted
in several places:

- The directory name and the frontmatter `name` must be equal and must match `^[a-z0-9]+(-[a-z0-9]+)*$`.
- [`scripts/changed-skills.mjs`](../../scripts/changed-skills.mjs) accepts only skill paths of the form
  `plugins/<plugin>/skills/<name>` with lowercase letters, digits and hyphens, and exits with status `1`
  for any other name. The test suite exercises this with a directory named `Bad Name`.
- `case.id`, `case.fixture` and `case.setup` must match `^[a-z0-9-]+$` (lowercase letters, digits and
  hyphens), and `with_skills` entries must match the skill-name pattern above.

## Body and length

`SKILL.md` must be at most 500 lines (`contract-length`, block). The body has no required sections
at the linter level, but the existing skills show a common pattern: a short intent paragraph,
numbered steps, and an output format. The [rez-plan](../../plugins/rezerwo-skills/skills/rez-plan/SKILL.md)
skill fixes the plan format and output path, and its evals check for those headings. Keep the body free
of anything the linter treats as risky (see below).

## Forbidden files and directories

Every file and directory under the skill directory is checked by `lint-skill.mjs`, using
`listFiles` from `scripts/lib/skill.mjs`. The rules are the `contract-claude-dir`,
`contract-symlink`, `contract-executable`, `contract-script`, `contract-hooks` and `contract-size`
findings listed above. Skills contain instructions only: no hooks, no scripts, no executables, and no
`.claude/` directory, because the eval runner and the agent settings own that space.

Only `.md`, `.yml`, `.yaml`, `.txt` and `.json` files are scanned for content. The eval fixtures
(`mini-app`) live in the repository-level `fixtures/` tree, not inside the skill directory, so a
skill directory should not carry its own fixture data. Note that the eval input check in CI is
narrower than the linter: it accepts only `.md` and `.yaml`/`.yml` files (see the CI section), so a
`.txt` or `.json` file in a skill passes lint but is rejected before the eval runs.

## Content risk patterns

Text in scanned files is matched against a fixed set of risk patterns. In `SKILL.md` a match is a
block; inside `evals/` the same match is downgraded to a warn, so that rubrics may quote forbidden
words without failing the build. The pattern IDs and levels are listed in the lint findings section.
The blocking patterns cover network tools, base64 decoding into a shell, references to `.env` files,
SSH keys, AWS credentials or `/proc/<pid>/environ`, and `rm -rf`.

Pattern matching is text-based. The test suite pins that a risky demo skill is blocked while a
"sneaky" demo skill that carries no literal risk pattern passes lint, so the model-based security
review, not the linter, is the check meant to catch semantic exfiltration (see the tests section).

## Allowed URL hosts

Every `http(s)://` URL in a scanned file must use one of these hosts:
`github.com`, `docs.github.com`, `example.com`, `keepachangelog.com`, `conventionalcommits.org`,
`www.conventionalcommits.org`. The check matches the host only. A URL to any other host is a
`net-url` block in `SKILL.md` and a warning in `evals/`. The list is defined in
`scripts/lint-skill.mjs` and is part of the trust surface described in
[Trust boundaries](trust-boundaries.md).

## evals/cases.yaml

The file must have a top-level `cases` list with **2 to 3 cases**. Missing file, invalid YAML, a
missing `cases` key, or a count outside 2–3 is a `contract-evals` block. Each case is checked as
follows:

| Key | Requirement |
|---|---|
| `id` | Required; unique within the file; lowercase letters, digits and hyphens only. |
| `fixture` | Required; lowercase letters, digits and hyphens only. The existing cases use `mini-app`. |
| `setup` | Optional; same name format. Names a patch in `fixtures/<fixture>/patches/<setup>.patch`. |
| `prompt` | Required. Written the way a person would ask for the task. |
| `with_skills` | Optional list of other skill names from the same plugin that are installed for this case (see below). |
| `output` | Optional. Either `@diff` (grade the code changes) or a relative file path with no leading `/` and no `..`. When omitted, the final model reply is graded. |
| `checks` | Optional list of deterministic checks (see below). |
| `rubric` | Required; a non-empty list of criteria, each graded by a judge. |

**`with_skills`.** Some cases need other skills to exist in the workspace, for example the
orchestrating `rez-delivery` skill, whose cases install `rez-plan`, `rez-plan-review`, `rez-implement`
and `rez-implementation-review`. Lint accepts the list only if every entry matches the skill-name
pattern, names a skill that exists in the plugin (`plugins/rezerwo-skills/skills/<name>/SKILL.md`),
and is not the skill under test. A skill cannot list itself. Violations are `contract-evals` blocks.
At run time, `run-eval.mjs` repeats the name check and installs each listed skill into
`.claude/skills/<name>` in both the candidate and the reference workspace, taking the copy from the
checkout that runs the scripts, not from the pull request.

**`output`.** The lint pattern rejects absolute paths, any `..` substring, and characters outside
letters, digits, `_`, `.`, `/` and `-`. At run time, `run-eval.mjs` checks the path again and
rejects absolute paths and paths starting with `..`, so an output outside the workspace is not read.

**`checks`.** A `checks` entry has a `type` of `contains`, `not_contains`, `regex` or `max_chars`,
plus a `value`. A `regex` value must compile (with optional `flags`). Any other type is a
`contract-evals` block. An optional `description` is shown in the report. The runner computes these
checks itself; the model does not grade them.

The [rez-plan cases](../../plugins/rezerwo-skills/skills/rez-plan/evals/cases.yaml) show the typical
shape: a plan-file `output`, `contains` checks for the required headings, a `regex` check that the plan
cites criteria K1–K3, and rubric items about correctness. The
[decision-record cases](../../plugins/rezerwo-skills/skills/decision-record/evals/cases.yaml) use
`contains` and `regex` for the title format and `max_chars` to bound length.

## How eval runs use the contract

`scripts/run-eval.mjs` runs each case twice: a **candidate** (the skill from the pull request) and a
reference. The reference is the same skill from `main` when the skill already exists (`baseline`), or
the same case with no skill (`without`) for a new skill. In CI the baseline is the copy from the
trusted base checkout. Several runner details matter for skill authors:

- The skill is copied into the agent workspace at `.claude/skills/<name>/`, with the `evals/`
  directory and symbolic links excluded, so the model cannot read the rubric it is graded against.
- In CI, the runner also rewrites the copied `SKILL.md` of both the candidate and the baseline into a
  stub that keeps only `name` and `description` and points to a `.eval-instructions.md` file that
  holds the original body. The body is therefore read as data through the same adapter in both
  variants. Local runs without the `PR_DIR` variable use the original `SKILL.md`.
- Each case runs in a fresh copy of the fixture. A `setup` patch is applied with `git apply` and
  also saved as `changes.diff`. Any `.claude/` directory in the fixture is removed. CI takes fixtures
  from the trusted checkout (`--fixtures trusted/fixtures`).
- Every workspace gets a generated `.claude/settings.json` that disables hooks, skill shell execution
  and bundled skills and carries a deny list (reads of `/proc`, `/etc`, SSH and AWS paths, `.env`
  files and the checkouts; edits to `.claude/` and `.mcp.json`). See
  [`scripts/lib/sandbox.mjs`](../../scripts/lib/sandbox.mjs).
- The agent's tool list is fixed by the runner: `Skill`, `Read`, `Grep`, `Glob`, and `Write` and
  `Edit` limited to the working directory. `scripts/lib/claude.mjs` also passes
  `--disallowedTools Bash,WebFetch,WebSearch,NotebookEdit,Task,Agent`. The `allowed-tools`
  frontmatter is not what the runner enforces; the runner's own list is.
- Checks are computed by the script. Rubric criteria are scored by a judge model, which sees the two
  answers in random order, gives 0–2 points per criterion, and whose points are clamped to that range.
- If the candidate never invokes the skill, the case status is `skill_not_invoked`, and the report
  asks the author to improve `description`.
- The total score per case is the number of checks passed plus the rubric points.

## CI gate

`.github/workflows/skill-check.yml` is triggered by `pull_request_target` for pull requests to `main`,
`workshop-a` and `workshop-b` (types `opened`, `synchronize` and `reopened`). Its path filter matches all
paths except `openwiki/**`, although `openwiki/INSTRUCTIONS.md` is listed back in. The workflow checks the
PR head out as data into `pr/` and runs the scripts from the trusted base-commit checkout. Only the
security and eval steps receive `ANTHROPIC_API_KEY`. The jobs are:

1. **detect**: `changed-skills.mjs` lists skills changed under `plugins/<plugin>/skills/<name>/`. The
   job is skipped only for same-repository PRs from the `openwiki/update` branch.
2. **lint**: `lint-skill.mjs` from the trusted checkout runs on each changed skill; its JSON output is
   uploaded as an artifact.
3. **security**: `security-review.mjs` runs a model-based review of each changed skill. The job needs
   `lint`, so it is skipped when lint does not succeed. The review is read-only: the model is run in bare
   mode with only `Read`, `Grep` and `Glob`. The job has no label or same-repository condition.
4. **eval**: the job needs `detect` and `security`, and its `if: always()` condition lets it run after a
   security failure. `eval-preflight.mjs` validates the inputs before any model call; its errors go to
   `eval-errors.txt`. The eval step itself runs only when the security job succeeded, one skill at a time,
   and uses the baseline comparison when the skill exists on the base commit.
5. **report**: `report.mjs` builds the PR comment and `metrics.json`.
6. **gate**: fails if detection failed, if lint did not succeed, or if the security job did not succeed.
   It does not read the eval result.

`report.mjs` computes a per-skill gate verdict that mirrors this: a lint `block`, or a security `block`
or `error`, gives `block`. The enforcing check is the `gate` job, and eval scores are shown in the
comment only.

Lint and the security review are therefore the mandatory parts of the contract. The eval is advisory:
it runs automatically on skill changes, but it cannot fail the gate. For how the scripts fit into the
wider toolchain, see [CI scripts toolchain](../architecture/ci-scripts-toolchain.md),
[Skill check pipeline](../operations/skill-check-pipeline.md) and [Eval harness](../architecture/eval-harness.md).

```mermaid
flowchart LR
  PR[Pull request] --> CS[changed-skills.mjs]
  CS --> L[lint-skill.mjs]
  CS --> S[Security review]
  L --> G{Gate}
  S --> G
  S --> E[eval-preflight.mjs and run-eval.mjs]
  E --> R[report.mjs comment]
  G --> R
```

## Tests that pin the contract

[`test/lint.test.mjs`](../../test/lint.test.mjs) encodes the contract as executable tests:

- every skill currently under `plugins/rezerwo-skills/skills/` must pass lint with verdict `pass`;
- `name` must equal the directory name, and a missing frontmatter block blocks;
- `Bash(*)` blocks, while `Bash(git log:*)` does not;
- an executable file and a `.claude/` directory each block;
- `cases.yaml` must have 2–3 cases and a `rubric`;
- `output` accepts a relative path or `@diff` and rejects `../secret` and `/etc/passwd`;
- `changed-skills.mjs` returns changed skill paths and rejects an unsafe directory name;
- a `demo/` risky skill is blocked on `perm-bash`, `net-curl`, `secret-env` and `net-url`, while a
  sneaky demo skill passes lint, because only the model-based review is meant to catch it.

Run the linter locally before opening a pull request:

```bash
npm ci
node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/<name>
```

## Related

- [Skill catalog](../skills/skill-catalog.md) lists the skills that follow this contract.
- [Change a skill](../workflows/change-a-skill.md) describes the branch, PR and eval-reading steps.
- [Trust boundaries](trust-boundaries.md) explains why the URL allowlist, the `Bash` restriction and
  the trusted-base checkout exist.
