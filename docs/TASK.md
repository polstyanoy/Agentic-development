# TASK 149 — Codex VDD parity

<!-- contract:meta -->

## 0. Meta

| Field | Value |
| :--- | :--- |
| Task ID | 149 |
| Slug | codex-vdd-parity |
| Type | Framework Upgrade |
| Base revision | `55488972e9b3bc829d7d9ced054021a7eabf05d5` |
| Archive name | `task-149-codex-vdd-parity.md` |

## 1. Scope

Make VDD select the current runtime's adapter consistently, dispatch an isolated reviewer,
document the observed Codex behavior and retain the three-round bound on resumption.
Use one plan with four tasks. PT-2 and VND-1 remain linked dependencies.
The operator excluded the existing `.claude/settings.json` change from this run.

## 2. Requirements Traceability Matrix

| ID | Requirement | Acceptance |
| :--- | :--- | :--- |
| R1 | WIR-13. Resolve the adapter using the caller's explicit current runtime first, then native tools, then repository markers. Describe installation paths without assuming Cursor. | Codex selects `codex-cli.md` in a mixed checkout; both VDD workflows use the same rule. |
| R2 | WIR-12. Dispatch one fresh reviewer where a native spawn tool is available. Supply the task, persona, execution evidence, target runtime versions and the frozen worktree fingerprint. Record sequential review as degraded where fresh spawn is unavailable. | Observe an actual Codex spawn with `fork_turns="none"`, test parent-context isolation and compare the caller's before/after fingerprints with the quoted value. A changed or unavailable fingerprint invalidates the verdict. Retain the objective convergence bar. |
| R3 | VND-2. Update the Codex reference from the WIR-12 run, including context options, available collaboration tools, observed limits and permission evidence. | Distinguish the verified single review from unverified full multi-critic review and custom-role permission probes. Report VND-1 if an effective read-only boundary is unavailable or unverified. |
| R4 | SS-7. Reserve each attempt before spawning, record the result against that attempt, and resume the current task using the persisted number and fingerprint. | Using separate processes, persist round two and resume, spend at most three rounds across both VDD entry points, and reject a fourth. Test interrupted, stale and legacy state. |
| R5 | PT-2 dependency. Use the existing reviewed fingerprint implementation in this branch, where the PT-2 commit is absent. Keep the VDD integrity gate portable. | The same Windows worktree has the same fingerprint in PowerShell and Git Bash. A content-only mutation with identical porcelain status changes the value. |

## 3. Compatibility and safety

- Preserve TIER 0 loads, existing file permissions, and the session-state lock and atomic replace.
  Legacy session files without a checkpoint remain readable. When a legacy session was already
  mid-review and has no reliable count, pause for recovery of evidence before spending another round.
- Keep approvals and sandbox settings under the parent runtime. Probe write capability only on
  an ignored, disposable fixture, with an explicit brief. Keep owned files frozen during review.
- Update the system workflow and skill catalogs. Run framework verification and both reviews
  against the declared scope. This run makes no Git commit.
