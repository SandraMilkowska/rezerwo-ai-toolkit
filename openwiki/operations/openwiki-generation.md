---
type: Reference
title: OpenWiki Generation and Publication
description: How the openwiki.yml GitHub Actions workflow classifies changes on main, generates the wiki under openwiki/ with the pinned openwiki package, proposes the result as a pull request from openwiki/update, and publishes the main-branch wiki to GitHub Pages, including mode selection, the review gate, and what the workflow does not do.
tags: [openwiki, ci, github-actions, generation, pull-request, langfuse, github-pages]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-18652bc88a7327118ebe199f
    resource: repo://.github/workflows/langfuse-pr-closed.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-dbe2b6f2079c698a9f922357
    resource: repo://scripts/openwiki/langfuse-preload.mjs
  - id: openwiki-source-94f6e774cd43fdd337a89129
    resource: repo://scripts/openwiki/node_modules/openwiki/dist/agent/prompts/code.js
  - id: openwiki-source-7ded7c949e597af0c3b329d6
    resource: repo://scripts/openwiki/node_modules/openwiki/dist/agent/utils.js
  - id: openwiki-source-df414d1da26ef6fd39f99d2b
    resource: repo://scripts/openwiki/node_modules/openwiki/dist/generation/repository-run.js
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# OpenWiki Generation and Publication

The wiki under `openwiki/` is generated, not written by hand. A single GitHub Actions workflow, `openwiki` (`.github/workflows/openwiki.yml`), runs the pinned `openwiki` package (version 0.9.0, declared in `scripts/openwiki/package.json`) against the repository. Generation never writes to `main` directly. The result is proposed as a pull request from the branch `openwiki/update`, and a human merges it. Publication to GitHub Pages is a separate job that always publishes the state of `main`, never the state of a pull request.

This page explains the path end to end: how the workflow classifies a change, which mode it selects, what the generator reads, how the pull request is built, how publication works, and what the workflow deliberately does not do.

For the other CI pipelines (skill checks and app checks) see [CI and Scripts Toolchain](../architecture/ci-scripts-toolchain.md). For the overall repository layout see [Repository Layout and Area Owners](../architecture/repository-overview.md). For the Langfuse tracing backend see [Langfuse Tracing](../integrations/langfuse-tracing.md), and for cost limits see [Cost and Limits](cost-and-limits.md). For the GitHub comment and check integrations see [GitHub Actions and Comments](../integrations/github-actions-and-comments.md).

## Triggers and change classification

The workflow runs in two situations:

- a push to `main`. The trigger has no path filter, so every push to `main` starts the workflow;
- a manual `workflow_dispatch` with a `mode` input whose choices are `update` (default) and `init`.

Path filtering happens inside the workflow, in the `changes` job. For a push, it lists the changed files between `github.event.before` and `github.sha` and sets two outputs:

| Changed path | `generate` | `publish` |
|---|---|---|
| `openwiki/INSTRUCTIONS.md` | yes | no |
| any other `openwiki/*` file (for example a generated page merged from the update pull request) | no | yes |
| any path outside `openwiki/` | yes | no |

A push can set both outputs when it changes both kinds of files. A manual dispatch sets `generate=true` and `publish=false`, so it never publishes Pages by itself.

```mermaid
flowchart TD
  T["Push to main or manual dispatch"] --> C{"changes job: classify changed paths"}
  C -->|"push touches code or INSTRUCTIONS.md"| G["generate job"]
  C -->|"push touches only other openwiki files"| P["pages job"]
  C -->|"manual dispatch"| G
  G --> M{"init requested or openwiki/index.md missing?"}
  M -->|"yes"| I["openwiki --init -p"]
  M -->|"no"| U["openwiki --update -p"]
  I --> R["delete openwiki/.run.json"]
  U --> R
  R --> B{"checked-out ref is refs/heads/main?"}
  B -->|"yes, content changed"| PR["force-push openwiki/update and open or update PR"]
  B -->|"yes, no content change"| CL["close open openwiki/update PR if any"]
  B -->|"no"| PV["export visualizer preview artifact only"]
  P --> PUB["export visualizer from main and deploy to GitHub Pages"]
```

Caption: the `openwiki` workflow. Generation is triggered by changes outside `openwiki/` or by changes to `openwiki/INSTRUCTIONS.md`. Publication is triggered by changes to other generated `openwiki/` files, and it does not wait for generation.

Because the generation trigger is broad, a push that touches only application code still starts an update. The workflow does not decide which pages are affected; the generator does that from the changed source paths and its incremental state.

## Mode selection

The generate step selects the mode with a small shell rule. The run is `init` when the manual input is `init` or when `openwiki/index.md` does not exist. Otherwise it is `update`. In practice this means:

- a push that generates runs an **update**, which rewrites only the pages whose sources changed;
- an **init** rebuilds the whole wiki. It runs when the manual input asks for it, or on a checkout where `openwiki/index.md` is missing. A normal push never rebuilds every page.

The directory `index.md` files are not planned pages. They are generated deterministically by the generator after the run, and the prompts tell the model not to create or edit them. The mode rule checks only whether `openwiki/index.md` exists.

## Generation and the documentation pull request

The `generate` job checks out `refs/heads/main` when the run is on `main`, and the triggering commit otherwise. It installs the pinned package with `npm ci --prefix scripts/openwiki`, runs the generator with `-p`, and then deletes `openwiki/.run.json`, the transient run state, so the checkpoint is never proposed for commit.

The step that opens or updates the pull request runs only when `github.ref` is `refs/heads/main`. It works in three stages:

1. **Stage.** It runs `git add -A -- openwiki ':(exclude)openwiki/INSTRUCTIONS.md'`. The scope file is never staged, and root files such as `AGENTS.md` and `CLAUDE.md` are not staged either, so changes the generator makes to them stay out of the pull request.
2. **Compare.** It checks whether the staged content differs from `HEAD`, ignoring `.last-update.json` and `.page-manifest.json`. These state files can change without any page or evidence change, so they alone never justify a pull request. If nothing differs, the step closes any open pull request from `openwiki/update` and exits without opening one.
3. **Propose.** Otherwise it commits as `github-actions[bot]` with the message `docs: update OpenWiki` on the local `main` checkout, force-pushes that commit to `refs/heads/openwiki/update`, and then either updates the title and body of the open pull request from `openwiki/update` to `main` or creates a new one. The body names the commit that triggered the run and, when `main` had moved on, the `main` commit the documentation was generated from. It lists every changed page and evidence file.

Because the force-push replaces the `openwiki/update` branch on every run, the branch holds one generated commit on top of `main`; manual edits made on that branch are overwritten by the next run. The workflow never pushes to `main`.

The `generate` job has no `if: always()` condition on the proposal step, so a failed generation skips the pull request step. An open pull request is then left as it was; it is neither refreshed nor closed.

## Preview for non-main refs

A run started from a ref other than `main` generates the wiki with the same mode rule, but it does not touch the repository. Its `Export preview` step runs `openwiki visualize openwiki --export site`, and the exported site is uploaded as a workflow artifact. This lets a reviewer inspect the generated output from a branch without a pull request or a Pages deployment.

## Publication to GitHub Pages

Publication is the separate `pages` job. It runs only when the `changes` job set `publish=true`. It does not depend on the `generate` job, so it never waits for the model. It:

1. checks out `refs/heads/main`;
2. installs the pinned package with `npm ci --prefix scripts/openwiki`;
3. runs `openwiki visualize openwiki --export site`;
4. uploads `site` as a Pages artifact and calls `actions/deploy-pages` in the `github-pages` environment.

The workflow header states that the repository's Pages source must be set to GitHub Actions. Concurrency for this job uses the group `openwiki-pages`, so a waiting run publishes whatever `main` contains when it starts.

## Review gate and the path back to main

The pull request is the review point. Wiki changes reach `main` only when someone merges it. That merge is itself a push that changes `openwiki/` files other than `INSTRUCTIONS.md`, so the `changes` job sets `publish=true` and the `pages` job publishes the merged wiki without starting another generation. The merge does not re-trigger generation, so the loop closes without a `[skip ci]` marker.

Checks are skipped for the generated pull request. The `app-check`, `skill-check`, and `langfuse-pr-closed` workflows gate their jobs with `github.event.pull_request.head.repo.full_name != github.repository || github.head_ref != 'openwiki/update'`, so a same-repository pull request from `openwiki/update` does not run them. The generated pull request therefore gets no skill or application review; the human review of the wiki content is the only gate.

## Incremental update state

Update mode is designed to rewrite only what changed. The generator keeps its state in files under `openwiki/`:

| File | Committed | Role |
|---|---|---|
| `openwiki/.last-update.json` | Yes | Records the command, model, `status` (`complete` or `interrupted`), language, `gitHead`, and timestamp of the last run. The next update diffs from its `gitHead`. |
| `openwiki/.page-manifest.json` | Yes | Per page: the `gitHead` and `sourceFingerprint` it was verified against, its `pageVersion`, and the producer and run that completed it. Update uses these entries to carry forward pages whose sources did not change. |
| `openwiki/.run.json` | No | Transient checkpoint for an interrupted run. The workflow deletes it after generation, before any staging. |

The two committed state files travel with the pull request, because the staging step adds everything under `openwiki/` except `INSTRUCTIONS.md`. Once the pull request is merged they become the baseline for the next run. They do not count toward the "content changed" decision.

The recorded status controls whether an update can be skipped. The Claims validation runs before the no-op decision, so a clean Git status cannot hide stale or unresolved grounding state. An update takes the no-op path only when the Claims check reports no issues, the page manifest covers every planned page, the recorded status is `complete`, the working tree has no meaningful changes, and any commits since the recorded `gitHead` touch only `openwiki/` or ignored paths. The no-op path makes no model calls and only refreshes the two committed state files. An explicitly requested output language that differs from the recorded one also forces real work. An interrupted record never skips, so a run that follows an interrupted run always performs real work.

When the baseline is usable, the update plans only the pages affected by the changed source paths and carries the rest forward through the page manifest. When the recorded commit is unreadable (for example after a history rewrite or in a shallow clone), the affected pages keep their checkpoint and are reviewed again rather than trusted. These rules come from the `openwiki` 0.9.0 package; the committed state files above are the observable evidence of them.

## Scope: `openwiki/INSTRUCTIONS.md`

`openwiki/INSTRUCTIONS.md` is the repository-wide instruction set the generator reads on every run. It sets what the wiki documents:

- the skill set under `plugins/rezerwo-skills/skills/`: what each skill does, its input and output, and how skills chain together from plan, to plan review, to implementation, to implementation review;
- the CI workflows in `.github/workflows/` and the scripts in `scripts/`: what the skill checks and app checks verify, where the scripts take their base pull request, and what the cost limits are;
- the `app/` area, briefly, with links to the separate application wiki under `app/openwiki/`.

It excludes `fixtures/`, `demo/`, `node_modules/`, and `test/`. The `scripts/openwiki/node_modules` directory is never described in the wiki. Editing the scope file is a generation trigger, so the next push to `main` regenerates the wiki and proposes the result in the pull request. It does not publish Pages on its own, and the scope file itself is never part of the pull request.

## Generated pages are not edited by hand

The generated pages under `openwiki/`, including this one, are overwritten by the next `init` or `update` run, and changes to them made directly in the repository are not preserved by the generator. The repository's `AGENTS.md` says the same thing: generated OpenWiki pages should not be hand-edited, and changes should go to source code or docs so OpenWiki can regenerate them. A correction to a generated page therefore belongs in the source it describes, or in `openwiki/INSTRUCTIONS.md` if it concerns scope.

`AGENTS.md` carries an OpenWiki managed block between the `OPENWIKI:START` and `OPENWIKI:END` markers, which tells agents when to consult the generated wiki. The generator maintains that block on code runs. This workflow does not commit it: the staging step is limited to `openwiki/`, so a change to the root `AGENTS.md` or `CLAUDE.md` made during a run is not part of the documentation pull request.

## Permissions

The workflow sets an empty top-level `permissions: {}` block and grants permissions per job. The `changes` job only reads contents. The `generate` job has `contents: write` and `pull-requests: write`, which cover the force-push of `openwiki/update` and the pull request API calls. The `pages` job has `contents: read`, `pages: write`, and `id-token: write`, which cover the Pages deployment.

## Configuration

Values are not reproduced here; the table lists names, where they are set, and what they control.

| Name | Kind | Set in | Effect |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | secret | `openwiki` workflow | Required model credential. |
| `OPENWIKI_PROVIDER` | fixed value `anthropic` | `openwiki` workflow | Selects the Anthropic provider. |
| `OPENWIKI_MODEL_ID` | repository variable, default `claude-haiku-5-5` | `openwiki` workflow | Model used for generation. |
| `OPENWIKI_PAGE_CONCURRENCY` | fixed value `8` | `openwiki` workflow | Number of page workers. |
| `OPENWIKI_TELEMETRY_DISABLED` | fixed value `1` | `openwiki` workflow | Turns off OpenWiki telemetry for CI runs. |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` | secrets | `openwiki` workflow | Both must be set for Langfuse tracing to start. |
| `LANGFUSE_HOST` | repository variable | `openwiki` workflow | Langfuse endpoint; the preload defaults to the Langfuse cloud host when unset. |
| `GITHUB_TOKEN` | built-in token | `openwiki` workflow | Used by the generate job to force-push `openwiki/update` and to create or update the pull request through the GitHub API. Checkouts set `persist-credentials: false`, and the push authenticates through the `gh` credential helper. |

The Langfuse preload is loaded through `NODE_OPTIONS` (`--import` of `scripts/openwiki/langfuse-preload.mjs`) in the `openwiki` workflow. It is a no-op unless both Langfuse keys are present. When active, it starts an OpenTelemetry SDK with a Langfuse span processor, adds a callback handler tagged `openwiki` to every LangChain callback manager, and groups all pages of one run into one session identified by the GitHub run ID and attempt. The source is [`scripts/openwiki/langfuse-preload.mjs`](../../scripts/openwiki/langfuse-preload.mjs), and its dependencies are declared in [`scripts/openwiki/package.json`](../../scripts/openwiki/package.json).

## Failure modes and checks

- **Generation fails.** The pull request step does not run. Nothing is committed or pushed, and an existing open pull request keeps its previous content. Fix the cause and rerun.
- **Proposal step fails** (for example the force-push or the pull request API call). The job fails after possibly updating the `openwiki/update` branch. Check the branch and the pull request, then rerun.
- **No content change.** The workflow closes any open pull request from `openwiki/update` and opens none. This is the normal way a stale proposal is withdrawn when `main` already matches the regenerated wiki.
- **Pages not configured.** The `pages` job fails when the Pages source is not GitHub Actions. The pull request step is unaffected because it does not depend on Pages.
- **Overlapping runs.** Generation runs are serialized per ref with the group `openwiki-generate-${{ github.ref }}`, and Pages runs with the group `openwiki-pages`; neither cancels a running job. Another OpenWiki workflow that could write `openwiki/` does not exist in the repository.

To verify a run, check the generate step's log for the `OpenWiki: --init` or `OpenWiki: --update` line. For a proposal, confirm that the pull request from `openwiki/update` to `main` shows the expected changed files, and that after merging, the `pages` job ran and deployed. The committed `openwiki/.last-update.json` on `main` should show `status` set to `complete` and the expected `gitHead`.

## Related pages

- [Quickstart](../quickstart.md) for the first steps with the generated wiki.
- [CI and Scripts Toolchain](../architecture/ci-scripts-toolchain.md) for the skill-check and app-check pipelines and their cost limits.
- [GitHub Actions and Comments](../integrations/github-actions-and-comments.md) for the pull request comments and checks that the other workflows post.
- [Repository Layout and Area Owners](../architecture/repository-overview.md) for the areas this scope covers.
- [Langfuse Tracing](../integrations/langfuse-tracing.md) for the tracing backend used by the preload.
- [Cost and Limits](cost-and-limits.md) for the cost limits that the scope documents.
- [Trust Boundaries](../concepts/trust-boundaries.md) for why CI checkouts and generated content are treated as data.
- [Rezerwo App](../app/rezerwo-app.md) for the application area that the scope covers briefly.
