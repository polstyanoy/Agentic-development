# TASK 151 — Windows security audit launcher (WI-72)

<!-- contract:meta -->

## 0. Meta Information

| Field | Value |
|---|---|
| Task ID | 151 |
| Slug | windows-audit-launcher |
| Type | Framework Upgrade |
| Base revision | `4d22a656b3e83f5d8b68c5f0e3557f5a28ef6d43` |

<!-- contract:problem -->

## 1. General Description

On Windows, Python failed to start bare `npm` with WinError 2.
The same process started the installed `npm.cmd` and returned its version.
The dependency and external audit paths both use the bare command.
The TASK 150 audit recorded three unaudited renderer lockfiles.
It also reported missing external tools after the scan started.

Fix both npm calls in [WI-72](backlog/wi-72-fix-the-windows-security-audit-launcher.md).
Report tool availability before the requested dependency or external scans start.

## 2. Use Cases

### UC-01. Start the audit with the host's npm launcher

**Actor.** Framework operator.

**Precondition.** The requested scan selects an npm lockfile with an adjacent manifest.

**Main scenario.**

1. On Windows, resolve a supported npm launcher from absolute PATH entries.
2. Start the launcher with the existing audit arguments and isolated working directory.
3. Preserve the logical tool name and command in the report.
4. On POSIX, keep the existing invocation.

**Alternatives.** Report a missing launcher as a skipped npm check.
When npm returns a registry error, report the execution error and preserve incomplete status.

### UC-02. Check tool availability before scanning

**Actor.** Framework operator.

**Precondition.** The operator requests a dependency or external scan, or the full audit.

**Main scenario.**

1. Determine selected slots from the scan type, project types, Git context, and lockfiles.
2. Report the available tools and any missing slots on stderr before scanning.
3. Report fallbacks as alternatives within their slots.
4. Run the requested scan and derive its verdict from its actual outcomes.

<!-- contract:rtm -->

## 3. Acceptance Criteria

| ID | Requirement |
|---|---|
| AC-1 | Both Windows npm paths start the installed launcher. |
| AC-2 | The POSIX invocation and audit arguments are preserved. |
| AC-3 | A missing launcher and a registry error give distinct results. |
| AC-4 | Readiness precedes scans and identifies required tools and fallbacks. |
| AC-5 | A Windows probe records the outcome of the three renderer lockfiles. |
| AC-6 | Existing verdict semantics and isolated lockfile copies are preserved. |

## 4. Constraints and Assumptions

- Scope is the existing audit CLI, its tests and its documentation.
- Use fixed arguments. The audited project's files do not supply command arguments.
- Skip implicit current-directory and relative PATH lookups for the new Windows launch path.
- Readiness starts no tools and leaves the JSON report on stdout.
- Test with local stubs and a Windows probe that uses a loopback registry.
- External tool installation and registry access remain operator decisions.
- No hook, permission, workflow registration, or persisted state schema changes.
