# PLAN 150 — Shared operation checks (WI-71)

**Base revision** `eee36c458061e600e16c5507ca0ce4252a5f58eb`

## Paths

Edit existing tracked paths.

- `.agent/skills/developer-guidelines/SKILL.md`
- `.agent/workflows/vdd-03-develop.md`
- `System/Docs/SKILLS.md`
- `System/Docs/WORKFLOWS.md`
- `docs/BACKLOG.md`
- `docs/TASK.md`
- `docs/PLAN.md`

Create paths.

- `docs/tasks/task-149-codex-vdd-parity.md`
- `docs/plans/plan-149-codex-vdd-parity.md`
- `docs/tasks/task-150-01-shared-operation-pilot.md`
- `docs/reviews/framework-audit-150.md`
- `docs/backlog/wi-71-check-callers-before-the-first-full-regression-run.md`
- `docs/backlog/wi-72-fix-the-windows-security-audit-launcher.md`

Record resolver repairs in the framework audit under `framework-upgrade` §4.5.
Step 8 changed zero inbound paths.

<!-- contract:sequence -->

## Task Execution Sequence

### 150-01 — Shared operation pilot

Read [task 150-01](../tasks/task-150-01-shared-operation-pilot.md).

- [x] Add independent conditions and one evidence record. AC-1, AC-2, AC-5.
- [x] Connect Builder and its reviewer brief to the rule. AC-3, AC-4, AC-6.
- [x] Update the guides and file WI-71. AC-8.
- [x] Verify the scenario matrix and structural checks. AC-7.

### Execution and verification

1. Pin four trigger scenarios, including the combined case and the inactive case.
2. Add the prose rule and connect the existing workflow steps.
3. Update the documentation and Registry B.
4. Walk the scenarios through the skill and pilot. Include a single consumer and a missing first-run record.
5. Run workflow smoke, prompt reference, skill and register validation.
6. Run the framework regression suite and report any baseline differences.
7. Run Code Review and the defensive Security Audit on the same reviewed tree.
8. Resolve or record reference findings in the framework audit.

Validation commands:

- `python -B System/scripts/smoke_workflows.py --root .`
- `python -B System/scripts/check_prompt_references.py --root .`
- `python -B .agent/skills/skill-creator/scripts/validate_skill.py .agent/skills/developer-guidelines`
- `python -B .agent/skills/skill-spec-validator/scripts/validate.py --mode plan docs/PLAN.md docs/TASK.md`
- `python -B tests/run_tests.py`
- `python -B .agent/skills/documentation-standards/scripts/check_positional_refs.py --targets-changed --fix`

## Rollback

Before commit, use the path-scoped fallback in `framework-upgrade` §5 with operator confirmation.
Restore the declared tracked paths from the base revision.
Remove only declared created files and retain the framework audit.
The operator commits the upgrade after the gates.

## Schedule

<!-- contract:schedule -->

```json
{
  "schema": "plan-schedule/v1",
  "tasks": [
    {"id": "150-01", "title": "Shared operation pilot", "stage": "Upgrade", "est": 3, "deps": [], "status": "done"}
  ]
}
```

<!-- generated:plan-gantt-start -->
<!-- generated:plan-gantt-end -->

<!-- contract:coverage -->

## Use Case Coverage

| Use Case | Task |
|---|---|
| UC-01 | 150-01 |
| UC-02 | 150-01 |

## Follow-up

The operator accepted the pilot with Security Audit `INCOMPLETE`.
The audit launcher is deferred to [WI-72](../backlog/wi-72-fix-the-windows-security-audit-launcher.md).
