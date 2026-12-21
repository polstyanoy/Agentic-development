# PLAN 151 — Windows security audit launcher

**Base revision** `4d22a656b3e83f5d8b68c5f0e3557f5a28ef6d43`

## Paths

Edit tracked paths.

- `.agent/skills/security-audit/SKILL.md`
- `.agent/skills/security-audit/scripts/audit/__init__.py`
- `.agent/skills/security-audit/scripts/audit/helpers.py`
- `.agent/skills/security-audit/scripts/audit/scanners.py`
- `.agent/skills/security-audit/scripts/audit/external.py`
- `.agent/skills/security-audit/scripts/run_audit.py`
- `tests/test_lockfile_audit.py`
- `System/Docs/SKILLS.md`
- `System/Docs/WORKFLOWS.md`
- `docs/TASK.md`
- `docs/PLAN.md`

Create paths.

- `docs/tasks/task-150-shared-contract-checks.md`
- `docs/plans/plan-150-shared-contract-checks.md`
- `docs/tasks/task-151-01-windows-audit-launcher.md`
- `docs/reviews/framework-audit-151.md`

Archive Step 8 rewrote zero inbound paths.
Record any positional reference repairs in the audit.

<!-- contract:sequence -->

## Task Execution Sequence

### 151-01 — Windows audit launcher and readiness

[Task card](tasks/task-151-01-windows-audit-launcher.md)

- [x] Pin the failed Windows launch and preserve the POSIX command. AC-1, AC-2.
- [x] Route both audit executions through the same Windows resolver. AC-1, AC-3, AC-6.
- [x] Report availability for selected slots before the scan. AC-4, AC-6.
- [x] Record results for the three renderer lockfiles on Windows. AC-5.
- [x] Update guidance and record review outcomes.

## Verification

1. Run the new regression cases against the baseline and record the missing behavior.
2. Check both npm executions with a benign Windows launcher fixture.
3. Check POSIX arguments, readiness output ordering, and missing-tool outcomes.
4. Run the Windows CLI against the renderer lockfiles with registry traffic limited to loopback.
5. Run the installed validator and the affected security audit tests.
6. Compare the Windows framework regression results against the base when needed.
7. Run the Code Reviewer and defensive Security Auditor checks on the same code.

The registry-denial case checks the dependency JSON error and the full audit summary.
The external npm tool record continues to report the tool's actual exit code.
A successful readiness check reports tool availability. The audit verdict uses execution results.

## Rollback

Use the path-scoped fallback in `framework-upgrade` §5 after operator confirmation.
Restore declared tracked paths from the base. Preserve the audit.

## Schedule

<!-- contract:schedule -->

```json
{
  "schema": "plan-schedule/v1",
  "tasks": [
    {"id": "151-01", "title": "Windows audit launcher", "stage": "Upgrade", "est": 3, "deps": [], "status": "in-progress"}
  ]
}
```

<!-- generated:plan-gantt-start -->
<!-- generated:plan-gantt-end -->

<!-- contract:coverage -->

## Use Case Coverage

| Use Case | Task |
|---|---|
| UC-01 | 151-01 |
| UC-02 | 151-01 |
