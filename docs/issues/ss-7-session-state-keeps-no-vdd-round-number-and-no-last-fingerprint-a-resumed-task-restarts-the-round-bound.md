---
id: SS-7
type: known-issue
status: open
opened_at: 2026-12-20
category: session-state
severity: SEV-3
slug: ss-7-session-state-keeps-no-vdd-round-number-and-no-last-fingerprint-a-resumed-task-restarts-the-round-bound
component: skill-session-state
---

# SS-7 — Session state keeps no VDD round number and no last fingerprint: a resumed task restarts the round bound

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-12.

**Symptom.** The VDD loop bounds the roast→fix rounds at three.

- `.agent/workflows/vdd-03-develop.md:62@5548897` `**Bound: max 3 roast→fix rounds.**`

`update_state.py` has no argument for a round number or a fingerprint.

- `.agent/skills/skill-session-state/scripts/update_state.py:409@5548897` `parser.add_argument("--mode", required=True`
  — lines 409–417 define `--mode`, `--task`, `--status`, `--summary`, `--predicted_steps`,
  `--add_decision`, `--add_blocker`, `--clear_blockers`, `--add_completed_task`.

Resumption restarts the task at its first step.

- `.agent/workflows/vdd-05-run-full-task.md:81@5548897` `resumes from Step 2 (Step A) for that task`

**Effect.**

- A session reset inside the loop starts the count from one.
- A hand-over from Claude Code to Codex in the middle of a task is such a reset.
- The bound of three rounds then admits up to three more rounds.
- The fingerprint of the previous round is lost.

**Fix path.**

- `update_state.py` gains `--round <n>` and `--fingerprint <value>`, or each round is recorded
  under `docs/reviews/`.
- The resume rule of `vdd-05-run-full-task` continues from the recorded round, not from Step A.

**Related.** PT-2.

**TASK 149.** The single-task and chain entry points use a shared, worktree-local review
checkpoint. Separate-process regression tests reload round two and its fingerprint, spend the
third round, and reject a fourth. The [audit](../reviews/framework-audit-149.md) records
Windows coverage and the linked PT-2 dependency.
