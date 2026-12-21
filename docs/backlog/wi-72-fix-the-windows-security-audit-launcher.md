---
id: WI-72
type: work-item
status: open
opened_at: 2026-12-21
slug: wi-72-fix-the-windows-security-audit-launcher
value: 'Run npm audits on Windows and report missing audit prerequisites before scanning.'
source: 'TASK 150 operator decision following the WI-71 security audit'
---

# WI-72 — Fix the Windows security audit launcher

## Signal

PowerShell resolved `npm.cmd` on the Windows host used for TASK 150.
Both npm audit paths invoked bare `npm` and reported the launcher missing.
Three renderer lockfiles remained unaudited in both scan sections.
The audit also reported missing external scanners.
[Framework audit 150](../reviews/framework-audit-150.md#security-audit--incomplete).

## Scope

- Resolve the installed npm launcher on Windows in both audit paths.
- Preserve the npm invocation on supported POSIX environments.
- Report unresolved tools and other launch prerequisites before starting the full scan.
- Preserve `INCOMPLETE` for unfinished scans and the existing audit verdict rules.

Review the [dependency audit](../../.agent/skills/security-audit/scripts/audit/scanners.py)
and the [external audit](../../.agent/skills/security-audit/scripts/audit/external.py).
Use a fixed argument list and preserve the existing lockfile isolation.
Keep tool installation and registry access under the operator's control.

## Acceptance

1. A Windows regression with `npm.cmd` available reaches the npm process from both audit paths.
2. A POSIX regression reaches npm with the existing audit arguments.
3. An unavailable launcher and a denied registry produce distinct incomplete results.
4. Readiness output identifies the required tools and applicable fallbacks.
5. A Windows verification run records the outcomes for all three renderer lockfiles.

## Related

- [WI-42](wi-42-security-audit-scans-hide-what-did-not-run.md) defines how incomplete scans are reported.
- [WI-57](wi-57-the-scanner-audits-the-environment-of-pip-audit-instead-of-the-project.md) covers which Python dependencies are audited.
