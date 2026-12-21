# Framework audit 151 — Windows security audit launcher

**Base revision** `4d22a656b3e83f5d8b68c5f0e3557f5a28ef6d43`

## Specification audit

The clean worktree started at the published TASK 150 commit.
The worktree retained the base before the TASK and PLAN archive moves.
The TASK archive needed no rebase. The PLAN archive rebased two links.
Inbound archiving changed no path and listed two inherited slot references.

- `CHANGELOG.md:4378` `docs/TASK.md`
- `CHANGELOG.ru.md:4419` `docs/TASK.md`

| Check | Result |
|---|---|
| Root integrity | Tests precede implementation. The task covers one existing CLI. |
| Skill compatibility | Existing loads and registrations remain in scope for verification. |
| Documentation | The task includes audit skill and framework index updates. |
| Migration | Output and verdict contracts remain in force. Session state needs no migration. |

The specification meets the pre-implementation checklist.

## Plan Audit

The plan declares the base and every proposed path.
It defines baseline reproduction, focused regressions, a loopback Windows run, and review.
The shared resolver and early diagnostics form one change with a path-scoped rollback.
The plan adds no command registration, external dependency, or automatic installation.

The path check passed for eleven tracked paths and four new paths.
TASK and PLAN validation covered all six acceptance criteria.
The schedule validator accepted one task and an empty chart.

## Windows verification

The host ran Python 3.13.14. Bare `npm` raised WinError 2.
The installed `npm.cmd --version` returned 11.13.0.
The Windows launcher regression initially failed in both the dependency and external paths.
It passed after the two paths shared the launcher resolver.
The fixture also confirmed that the launcher ran without the source project's `.npmrc`.

The final full-scan probe used a local registry at `127.0.0.1` that returned HTTP 403.
The preflight reported `npm.cmd` before the dependency scan started.
The local registry received six requests.

| Renderer lockfile | Dependency audit | External audit |
|---|---|---|
| v10 | HTTP 403, unaudited | npm ran, exit 1 |
| v11 | HTTP 403, unaudited | npm ran, exit 1 |
| v12 | HTTP 403, unaudited | npm ran, exit 1 |

The unified scan exited 3. Both paths reached npm.
The dependency results reported registry rejection without labeling npm missing.
The probe used a local registry fixture and provides launcher evidence.
In a separate offline probe, npm returned zero counts. The loopback run supplies the registry-error evidence.

## Verification

- The final focused suite passed 37 tests and four subtests.
- Its scope included the existing skill smoke tests and two timeout regressions.
- The first full run exposed two timeout tests whose fake PATH supplied a POSIX stub.
- The updated tests isolate process timing from Windows executable lookup.
- Workflow smoke passed. All 41 prompt references across 42 files resolved.
- The skill validator passed with existing structure and execution-policy advisories.
- The checked worktree and user settings supplied no matching allow rules for the changed audit invocation.

## Reference resolver

The reference resolver passed. It reported 30 drift warnings and three paths outside the checkout.
The repair pass made no additional changes.

## Full Windows regression

| Run | Tests | Failures | Errors | Skipped |
|---|---:|---:|---:|---:|
| Final WI-72 | 730 | 39 | 20 | 17 |
| Recorded WI-71 comparison | 725 | 39 | 20 | 17 |

All 59 failure and error entries match by test ID and multiplicity.
The full regression gate remains red.

## Code and Security Review

The code review found both intended callers of the shared npm launcher.
The internal scanner retains its JSON arguments and 60-second timeout.
The external runner retains the tool name, arguments, and recorded exit code.
Both paths use the existing isolated lockfile copy.
The readiness pass selects the existing tool slots and writes diagnostics to stderr.

The `all` and `deps` modes mark dependency registry errors as unaudited.
The `external` mode records npm's actual exit in `tool_exits`.
Its existing `--fail-on` rule gates that exit.

**Security Audit — INCOMPLETE.** A fresh reviewer confirmed the fixed argv and PATH boundary.
They repeated the full scan against an isolated loopback registry.
Both npm paths reached the registry, which denied all six requests.
The scanner exited 3. External SAST, secret scans, and Python audit tools were unavailable.
The renewed manual review found no Critical or High issue in the changed paths.
An additional repository-wide flag matched the detector label inside an ignored prior report.

| Reviewed runtime file | SHA-256 |
|---|---|
| `audit/helpers.py` | `39df30d2c47b5d8c5fcafc3c648d0e1a6eaaaf3c11d8e12a84fccf82ec90085c` |
| `audit/scanners.py` | `92444f3565f5176cbd72a66ac490bd25fec498ad8c4877bcded20fdcf3ba6d68` |
| `audit/external.py` | `6c88aac501a3574e3926a7abec2a56d84880ed35342822886315851619901669` |
| `run_audit.py` | `645a6f65483c9aae14bafb6be889acf57dfd6b7a9e47d2f8bf340c7f481d21d3` |

## Handoff

WI-72 is implemented in the `work/wi-72-windows-audit-launcher` worktree.
The fixture verifies process launch. The successful public registry path remains unverified.
The full Security Audit needs an operator decision under `security-audit` §6.2.
WI-72 stays open pending that decision.
