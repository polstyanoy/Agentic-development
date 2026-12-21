# Framework audit 150 — Shared operation checks

**Base revision** `eee36c458061e600e16c5507ca0ce4252a5f58eb`

**Worktree** `work/wi-71-shared-contract-checks`

## Specification audit — PASS

| Check | Evidence |
|---|---|
| Root integrity | UC-01 and UC-02 add checks before implementation and regression. Stub-First remains in force. |
| Skill compatibility | The existing Developer prompt loads the changed Tier 1 skill. Tier 0 loads remain in place. |
| Documentation | AC-8 names the two framework guides and one Registry B record. |
| Migration | §4 applies the pilot to new Builder entries. Existing reviews and persisted states keep their contract. |

The worktree passed the top-level, tracked workflow and clean-tree checks.
The base was persisted before archiving TASK and PLAN 149.
The TASK archive needed zero rebases. The PLAN archive rebased its review link.
Inbound archiving exited 3 with zero rewrites and two inherited slot references.

- `CHANGELOG.md:4378` `docs/TASK.md`
- `CHANGELOG.ru.md:4419` `docs/TASK.md`

The inbound records were saved in the worktree session.

## Plan audit — PASS

| Check | Evidence |
|---|---|
| Verification | The plan names the skill, workflow, reference, and regression gates. |
| Rollback | HEAD matched the base. Seven edit paths are tracked. Five creation paths are absent from HEAD and are not ignored. |
| Atomic updates | One requirement source, one pilot, two index updates and one work-item. |
| Coverage | Task 150-01 defines cases A–F. TASK and PLAN validation covered all eight acceptance criteria. |

The worktree settings file matches the base. The worktree has no local settings file.
The user settings fingerprint was captured before the implementation.
The plan changes no hook, permission, tool registration, script or dependency.
The existing skill has six advisory items and zero blocking findings in the baseline gap scan.

## Scenario walkthrough

| Case | Condition applied | Result required by the text |
|---|---|---|
| A | Changed behavior | A single affected trust boundary gets an inventory and ordered authorization evidence. |
| B | Narrower synchronization | Test setup appears in the record with the owner of the removed work. |
| C | Both | The same inventory covers error disclosure and work removed by the narrower wait. |
| D | Neither | An internal rename with the same behavior creates no record. |
| E | Applicable with no full run | The brief identifies the absent run and carries targeted results. |
| F | Only a later run log exists | The reviewer reports missing required evidence and `NOT VERIFIED` chronology. |

These are walkthroughs of the rule and pilot. They do not measure adoption on a consumer task.
The change uses a timestamp and snapshot digest in the first log.
The digest permits byte comparison with the logged snapshot.
It does not independently attest the time of the first run.

## Structural verification

- TASK validation found eight requirements. PLAN validation covered eight of eight.
- The schedule check validated one task and an empty chart region.
- Workflow smoke passed. All 41 prompt references across 42 files resolved.
- Structural checks confirmed that workflow frontmatter equals the base.
- The checks also verified the two trigger clauses, log ordering, no-full-run path, and Registry B.
- The skill validator exited 0 with existing execution-policy advisories.
- The gap detector reported six advisories and zero blocking findings, matching the baseline.
- The register scan of the new rule and workflow instructions returned 0 warnings and 0 information findings.

## Review

Manual Code Review checked the rule, workflow, guides and WI-71 against AC-1 through AC-8.
The first review identified a missing comparison between the log entry and command order.
The final prose names both the log position and the check that verifies it.
The structural checks passed on that version.

The Security Audit below is INCOMPLETE after a fresh rerun.
The fresh defensive review found no Critical or High issue introduced by the change.
The audit identifies the unavailable scans.

## Reference resolver

`check_positional_refs.py --targets-changed --fix` exited 0 and wrote no file.
It reported 25 drift warnings without resolving referents and three paths outside the checkout.
No moved, absent, or ambiguous authored referent was reported.

## Security Audit — INCOMPLETE

The first unified scan exited 1 with a Windows permission error during temporary-directory cleanup.
A fresh security reviewer reran the same scan with approved local access.
The rerun exited 3 and produced a partial report.

- Three npm lockfiles were unaudited in the dependency and external sections.
- The external runner could not launch Semgrep, TruffleHog, Gitleaks, Bandit, or pip-audit.
- `npm.cmd` is installed. The scanner invoked bare `npm` and reported it unavailable.
- The repo-wide scan reported 43 Critical or High flags across 27 paths.
- All 27 paths matched the base revision. The flags remain outside this task's change scope.

The worktree session contains the full scanner output in `wi-71-security-rerun.json`.

### Manual defensive review

- The rule checks validation before use and authorization before protected actions.
- The record excludes secrets and private payloads.
- The pilot checks existing artifacts and requires evidence when chronology is claimed.
- The digest binds snapshot bytes to the retained log.
- The log supplies the claimed time and ordering. Independent timestamp attestation requires a trusted log.
- The existing host permissions and treatment of untrusted review inputs still apply.

The fresh reviewer found no Critical or High issue attributable to WI-71.

| Reviewed artifact | SHA-256 |
|---|---|
| `.agent/skills/developer-guidelines/SKILL.md` | `99AED64971DCB62969531693BD2288BB4DE5AE27209246FF35422B7FC2DCD9FF` |
| `.agent/workflows/vdd-03-develop.md` | `18B8C3B69F32A0418C309DFC8FF7568CB170D47A32D81162B1C290D0BD121F25` |

The reference-scope test rejected the proposed `docs/audit/` directory.
The Security Audit is included here, in the framework audit used by this workflow.

## Regression result

After relocating the audit, the focused suite passed 33 tests and 33 subtests.
The suite covered workflow loops, reference-gate scope, and specification validation.

| Run | Tests | Failures | Errors | Skipped |
|---|---:|---:|---:|---:|
| Final Windows worktree | 725 | 39 | 20 | 17 |
| Clean base on the same host | 725 | 39 | 20 | 17 |

All 59 failure and error entries matched by test ID and multiplicity.
The full regression gate remains red on this host.

## Handoff

**Operator decision, 2026-12-21.**

> **принять WI-71 с зафиксированным `Security Audit: INCOMPLETE`**, а исправление запуска аудита вынести в отдельную задачу.

WI-71 and plan task 150-01 are done.
The full Windows regression result remains red against the matching baseline.
The Security Audit verdict remains `INCOMPLETE`.
The Windows launcher repair is recorded separately as [WI-72](../backlog/wi-72-fix-the-windows-security-audit-launcher.md).
The declared diff contains thirteen paths.
