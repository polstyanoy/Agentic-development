# PLAN 148 — VND-1: Codex critic permissions

Base revision `e817100c26fc5437ebbbb668eeeeb203aef32f6a`. Work in the linked worktree on
`fix/vnd-1-codex-critic-permissions`. The operator decides whether to commit and publish.

## Paths

Edit tracked files

- `docs/TASK.md`
- `docs/PLAN.md`
- `.agent/skills/skill-parallel-orchestration/SKILL.md`
- `.agent/skills/skill-parallel-orchestration/references/codex-cli.md`
- `.agent/skills/skill-parallel-orchestration/scripts/generate_wrappers.py`
- `.agent/skills/skill-parallel-orchestration/scripts/wrappers_manifest.json`
- `.codex/agents/critic-logic.toml`
- `.codex/agents/critic-security.toml`
- `.codex/agents/critic-performance.toml`
- `.agent/workflows/vdd-multi.md`
- `System/Docs/SKILLS.md`
- `System/Docs/WORKFLOWS.md`
- `docs/issues/vnd-1-codex-critics-rely-on-sandbox-mode-which-an-agent-file-does-not-override-per-the-current-codex-docs.md`
- `tests/test_frozen_tree_contract.py`

Create

- `docs/tasks/task-147-pt-2-tree-fingerprint.md`
- `docs/plans/plan-147-pt-2-tree-fingerprint.md`
- `docs/reviews/framework-audit-148.md`

## Steps

- [x] R1, R2 — Add a regression assertion for the Codex role fields and instructions. Observe it
  fail on the original wrappers. Correct the Codex emitter, regenerate all wrappers, and check
  the schema, preserved evidence and report blocks, and byte identity outside the three TOMLs.
- [x] R1, R3 — Align the skill, adapter, and live workflow permission statements. Require a
  confirmed effective read-only policy for a technical guarantee. Use the existing PT-2
  command to compare before, quoted and after values. Prove a control-file edit invalidates
  the verdict under the workflow rule. Identify the original VND-1 excerpts as historical.
- [x] R4 — Record Codex version and official references. Attempt a named-role probe with two
  parent permission configurations in a temporary synthetic repository. Record the command,
  observed role and outcome, or the specific reason that the probe could not run.
- [x] R5 — Synchronize the relevant System/Docs catalogs. Run TASK and PLAN validators, affected
  tests, wrapper check, skill validation, workflow smoke, security lint, registry contract
  sync, resolver with `--targets-changed --fix`, and `git diff --check`.
- [x] R5 — Review the same frozen diff in Code Review and Security Audit. Check the permission
  surface at planning and finalization, and record the reviewed fingerprint and any audit
  limits. Retain the diff, TASK, PLAN and audit for the commit decision.

Code Review approved the frozen diff. Security Audit is **INCOMPLETE** and the named-role
probe is **NOT RUN**. See the [framework audit](../reviews/framework-audit-148.md).

## Rollback

Use the confirmed base and the exact path list above, plus any resolver or inbound rewrites
recorded in the framework audit. With operator confirmation follow framework-upgrade §5.
Verify HEAD and path ownership, remove only the listed newly created files other than the
audit, restore the named Git paths from the base, and verify that only the audit remains.
Ignored session and retro state sit outside this rollback.
