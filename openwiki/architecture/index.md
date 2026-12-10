# Files

- [CI Scripts Toolchain](ci-scripts-toolchain.md) - Reference for the Node 22 ESM scripts in scripts/ and scripts/lib/ that run the skill-check and app-check CI workflows, covering each script's inputs, outputs, exit codes, the shared Claude, Copilot, sandbox, skill, and GitHub helpers, and the base-branch trust model.
- [Skill Eval Harness (run-eval.mjs)](eval-harness.md) - How scripts/run-eval.mjs evaluates a skill case by case against a baseline or without-skill variant, including with_skills helpers, isolated workspaces, output modes (answer, file, @diff), deterministic checks, the blind A/B judge, statuses, budget limits, and how the CI eval job invokes it.
- [Repository Overview](repository-overview.md) - Map of the rezerwo-skills repository systems (the skills plugin, CI workflows and scripts, prompts and schemas, the app/ practice application), how they connect, who approves changes to each, and which directories are out of scope.
