# PLAN 147 — PT-2: Portable worktree fingerprint

Base revision `55488972e9b3bc829d7d9ced054021a7eabf05d5`. Work solely in the linked worktree
on `fix/pt-2-tree-fingerprint`. The operator decides whether to commit and publish.

## Paths

Edit tracked files:

- `docs/TASK.md`
- `AGENTS.md`
- `.agent/skills/skill-parallel-orchestration/SKILL.md`
- `.agent/workflows/vdd-multi.md`
- `.claude/agents/security-auditor.md`
- `System/Docs/ORCHESTRATOR.md`
- `System/Docs/SKILLS.md`
- `System/Docs/WORKFLOWS.md`
- `docs/issues/pt-2-the-tree-fingerprint-formula-and-the-documented-commands-are-posix-only-and-codex-on-windows-runs-powershell.md`
- `tests/test_tree_fingerprint.py`
- `tests/test_frozen_tree_contract.py`

Create:

- `docs/PLAN.md`
- `docs/tasks/task-146-prompt-audit-wording.md`
- `docs/reviews/framework-audit-147.md`
- `.agent/tools/tree_fingerprint.py`

## Steps

- [x] R1, R2, R4 — Add the CLI stub and adapt the existing tests to execute it. Observe a
  failing behavior test, then implement the Git and file inputs and rerun. Resolve the worktree
  from the caller's directory. Keep Git outputs as bytes, read zero-delimited paths, and hash
  regular files in binary mode. Test the staged index, linked consumer and failure behavior.
- [x] R3 — Update §2.4.1, the command in each direct caller, the bootstrap and its companion
  system documentation. Keep indirect callers on §2.4.1 and extend the read-only role guard
  to recognize the new command. Pin the issue card's historical evidence to the base revision.
- [x] R4, R5 — Run the affected tests, TASK and PLAN validators, the skill validator, the
  documentation reference resolver with `--targets-changed --fix` and `git diff --check`.
  Run the canonical command in PowerShell and Git Bash against the same temporary fixture,
  before and after changing an untracked file. Record commands, outputs and skipped checks.
- [x] R5 — Freeze the implementation for Code Review and Security Audit. Check the approved
  command surface against repository, local and user settings at planning and the reference
  gate. Record the audited fingerprint and findings in the framework audit. Leave the diff
  and the active TASK and PLAN for the operator.

Code Review approved the diff. Security Audit remains INCOMPLETE. See the
[framework audit](../reviews/framework-audit-147.md) for the scan limitation and test results.

## Rollback

The base is the Git recovery point. With operator confirmation, apply `framework-upgrade` §5:
verify HEAD, match each status entry with the exact paths above or the audit's resolver list,
remove only the named new files besides the audit, restore only the named tracked files from the
base, then verify the audit is the only remaining change. The ignored session and retro state
  sit outside the rollback path list. The session state is local to this worktree. The retro
  claim is shared with the main worktree through run-feedback.
