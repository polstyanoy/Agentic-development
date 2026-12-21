# Task 151-01: Windows audit launcher and readiness

| Field | Value |
|---|---|
| ID | 151-01 |
| Slug | windows-audit-launcher |
| Type | Framework Upgrade |

<!-- contract:goal -->

## Goal

Start the audit's existing npm commands on Windows and report tool availability early.

<!-- contract:changes -->

## Changes

Share one Windows npm resolver across dependency and external checks.
Resolve launchers only from absolute PATH entries. Preserve the logical command in the output.
Use the external scanner's slot definitions for readiness, including fallback names.

<!-- contract:tests -->

## Verification

- Windows fixture with `npm.cmd` in PATH exercises both call sites.
- A relative PATH entry cannot supply the Windows launcher.
- POSIX retains the original npm argument vector.
- An unavailable npm launcher differs from a process that returns a registry error.
- Readiness lists missing tools and available fallbacks before scanning.
- Run the actual Windows npm launcher for the three renderer lockfiles against loopback.

<!-- contract:acceptance -->

## Acceptance

- [x] Both paths start npm on Windows and preserve the POSIX invocation.
- [x] Readiness and verdict checks pass.
- [x] The Windows verification records three outcomes.
- [x] Framework review records the validation result.
