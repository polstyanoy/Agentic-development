# PLAN 149 — Codex VDD parity

Base revision `55488972e9b3bc829d7d9ced054021a7eabf05d5`.

## Paths

Edit existing tracked paths

- `AGENTS.md`
- `.agent/skills/skill-parallel-orchestration/SKILL.md`
- `.agent/skills/skill-parallel-orchestration/references/codex-cli.md`
- `.agent/skills/skill-session-state/SKILL.md`
- `.agent/workflows/vdd-03-develop.md`
- `.agent/workflows/vdd-05-run-full-task.md`
- `.agent/workflows/vdd-multi.md`
- `.claude/agents/security-auditor.md`
- `System/Docs/ORCHESTRATOR.md`
- `System/Docs/SESSION_CONTEXT_GUIDE.md`
- `System/Docs/SKILLS.md`
- `System/Docs/WORKFLOWS.md`
- `docs/ARCHITECTURE.md`
- `docs/TASK.md`
- `tests/test_tree_fingerprint.py`
- `tests/test_frozen_tree_contract.py`
- `tests/test_session_state_contract.py`
- `docs/issues/wir-13-agents-md-addresses-cursor-and-its-direct-reference-rule-for-codex-contradicts-the-runtime-detector-that-vdd-multi-runs.md`
- `docs/issues/wir-12-vdd-03-develop-runs-the-adversarial-review-as-an-in-session-persona-against-the-fresh-context-rule-of-vdd-adversarial.md`
- `docs/issues/vnd-2-codex-cli-md-describes-codex-as-of-2026-06-no-fork-turns-no-peer-messaging-a-retired-model-as-the-example.md`
- `docs/issues/ss-7-session-state-keeps-no-vdd-round-number-and-no-last-fingerprint-a-resumed-task-restarts-the-round-bound.md`
- `docs/issues/pt-2-the-tree-fingerprint-formula-and-the-documented-commands-are-posix-only-and-codex-on-windows-runs-powershell.md`
- `docs/issues/vnd-1-codex-critics-rely-on-sandbox-mode-which-an-agent-file-does-not-override-per-the-current-codex-docs.md`

Create

- `.agent/tools/tree_fingerprint.py`
- `.agent/tools/vdd_review_state.py`
- `docs/PLAN.md`
- `docs/reviews/framework-audit-149.md`
- `docs/tasks/task-146-prompt-audit-wording.md`

## Tasks

### Task 149.1 — WIR-13 (R1)

- [x] Give a valid current-runtime hint priority over tool and checkout evidence. Use this
  rule in the Codex bootstrap and both review entry points. Check the mixed checkout and
  retain a documented degraded path if independent dispatch cannot run.

### Task 149.2 — WIR-12 (R2, R5)

- [x] Reuse the PT-2 tool and regression coverage from `e817100`, without merging the full
  PT-2 task. Check same-tree Windows shell parity and a content-only mutation fixture.
- [x] Pin one reviewed fingerprint and send a bounded brief with evidence, task, persona and
  versions using a fresh reviewer. Keep the parent-only control value out of the brief.
  Check the returned quote, parent/child context isolation and effective write capability
  on an ignored fixture. Keep VND-1 linked if the role boundary remains unverified.

### Task 149.3 — VND-2 (R3)

- [x] Record the WIR-12 result, current tools and context options. Mark multi-critic and
  named-role behavior separately when no corresponding observation was collected.

### Task 149.4 — SS-7 (R4)

- [x] Add subprocess regressions before implementing the checkpoint. Use one JSON sidecar
  in the worktree's ignored session directory, keyed by stable task name and serialized
  under the existing session lock. Use the existing state path, entry guard and atomic
  replace. A reserved round survives interruption, and completing it requires its number
  and fingerprint. Cover stale verdicts, interrupted attempts and incompatible state.
- [x] Use the same checkpoint in single-task and chain VDD. Exercise two separate processes
  around a pause, verify that the reloaded fingerprint matches, and reject round four
  after three spent rounds. Verify isolation across tasks and legacy sessions.

## Verification and rollback

The [framework audit](../reviews/framework-audit-149.md) records the fresh review probe,
Windows baseline comparison and security scan coverage. Full acceptance awaits those gates.

- [x] Run the TASK and PLAN validators, affected pytest selections, skill validation, workflow
  smoke, registry synchronization, positional reference gate and `git diff --check`.
- [x] Run Code Review and Security Audit on one frozen diff and record results. Prior settings
  and their allow rules are baseline evidence. The existing allowed updater is unmodified
  and does not import the new tool. Any newly matched allow rule or hook requires §3.4 review
  before acceptance.
- With operator confirmation, use framework-upgrade §5 and the base above. Limit any
  rollback to the named paths and any recorded reference repairs, keeping the audit and the
  operator's pre-existing `.claude/settings.json` edit. Ignored session state is outside
  rollback. Verify status against the initial operator edit plus the retained audit.
