# Framework audit 147 — PT-2

**Date** 2026-12-20

**Base revision:** `55488972e9b3bc829d7d9ced054021a7eabf05d5`

## Specification meta-audit

**APPROVED** in round 1, before implementation.

- Root integrity. R1–R5 isolate the change, require CLI regression evidence and preserve the
  review freeze rule. The implementation starts with an executable stub and a red test.
- Skill compatibility. Existing roles retain their Tier 0 loads, tools and permissions.
  No role or workflow is introduced.
- Documentation. R3 covers the active skill and callers, the bootstrap's PowerShell guidance
  and the matching system catalogs.
- Session migration. Active reviews restart their round with a fresh fingerprint computed by
  the new command. No persisted fingerprint or session schema needs conversion.
- Mechanical TASK validation passed with all five requirements. No bypass was used.

### Archive

TASK 146 moved to `docs/tasks/task-146-prompt-audit-wording.md`. There was no PLAN.
Link rebasing exited 0 with zero rewrites and zero links needing review. The inbound pass exited 3
with zero retargeted links and two historical slot references, in `CHANGELOG.md` and
`CHANGELOG.ru.md`. The archive protocol leaves both references in place.

## Plan meta-audit

**APPROVED** in round 1, before implementation.

- Verification and coverage. The plan pairs R1–R5 with CLI and documentation tests, same-tree
  shell parity, the reference resolver and the two review passes. The PLAN validator found all
  five requirements.
- Rollback and atomicity. HEAD matched the recorded base. Git confirmed all ten declared
  edited files are tracked and all four declared new files are unignored. The plan names the
  operator-confirmed path-by-path rollback and separates the red and green CLI checks.
- Approved command surface at planning. The tracked settings and user settings had no rule or
  hook naming the new CLI or changed review artifacts, and no broad Python or tools-directory
  allow rule selecting the CLI. The worktree-local settings file was absent. The changed prose
  adds no registration or grant. No staged activation under §3.4 applies.

### Plan amendment

The reference resolver flagged two source coordinates in the PT-2 issue card. The amendment
declares the tracked card, pins both quotations to the base, and leaves the ledger status open
for operator acceptance. The plan validator and tracked-path check passed before the card edit.
Appending the bootstrap guidance kept the existing line coordinates intact.

## Execution evidence

The first CLI test failed on the stub's exit code and empty stdout as intended. On this Windows
host the test fixture needed execution outside the sandbox to create and clean its temporary
directory. The affected test run with `PYTHONUTF8=1` passed **110 tests and 39 subtests**:

```text
python -m pytest -p no:cacheprovider -q tests/test_tree_fingerprint.py tests/test_frozen_tree_contract.py tests/test_reference_gate_scope.py tests/test_spec_validator.py .agent/tools/test_archive_protocol.py tests/test_loop_contract.py
```

An earlier expanded run including `tests/test_positional_refs.py` reported 227 passed and four
failed with UTF-8 enabled. The same four tests failed when run from the base checkout at
`5548897`: `test_drift_suspect_reported_with_target_line`,
`test_json_mode_reports_scope_alongside_findings`, `test_warning_only_exits_one_under_strict`
and `test_absolute_path_is_refused`.

### Shell parity

The fixture tracked the CLI and a binary file. It also held an ignored file and an untracked
binary file whose name contained a space and Unicode. Both shells ran from the same root
with Python 3.13.14 and Git 2.47.1.windows.2. After the first pair of runs, the only change was
to the bytes of the untracked file.

| Shell | Command | Before | After |
| :--- | :--- | :--- | :--- |
| PowerShell | `python .agent/tools/tree_fingerprint.py` | `ecd3c2660e76` | `e5c09e20b798` |
| Git Bash | `python .agent/tools/tree_fingerprint.py` | `ecd3c2660e76` | `e5c09e20b798` |

The harness launched PowerShell with `-NoProfile -Command` and Git Bash with `-c`. The CLI
tests also invoked the installed path through a directory symlink in a consumer repository.

### Framework gates

| Gate | Result |
| :--- | :--- |
| TASK and PLAN meta-audits and spec validator | Approved, five requirements covered |
| `validate_skill.py .agent/skills/skill-parallel-orchestration --json` | Exit 0, five existing advisories |
| Skill enhancer gap analyzer | Exit 1 both before and after the edit. It flags the existing bracketed R3c prose as a placeholder. |
| Workflow smoke, security lint, registry contract sync | Passed |
| `check_positional_refs.py --targets-changed --fix` | Exit 0, 951 references in 56 documents, 0 errors, 36 advisory warnings. No resolver rewrites. |
| `git diff --check` | Exit 0 |

## Code Review

**APPROVED.** The review was performed inline. The worktree fingerprint before and after reading
and scanning the diff was `ea45c1accad4`. The review record and PLAN were updated afterwards.

- Compliance R1–R5. The CLI uses the caller's Git worktree. The two direct callers and §2.4.1
  show the same command. Other callers already defer to §2.4.1. The read-only role guard
  recognizes the Python command.
- Quality. HEAD, status, staged entries and the binary diff retain their byte boundaries.
  NUL-delimited Git paths and binary-mode reads preserve names and bytes. The staged entry
  listing catches an index edit even if the combined worktree diff stays identical.
- Testing. The passing CLI tests cover binary re-edits, untracked bytes, HEAD, index-only
  changes, stable repeats, Unicode and spaces, ignored files, nested repositories, symbolic
  links and Git and file-read failures. No blocking review finding remains.

## Security Audit

**INCOMPLETE.** The inline manual review completed. The changed paths have no critical or
high finding. The required full automated scan is **NOT RUN** to completion.

- The CLI invokes fixed Git argument lists without shell interpretation. Git optional locks
  and the fsmonitor hook are disabled. Diff drivers and text conversion are disabled. Git
  still uses the repository's normal configuration and tracked-file clean filters.
- Untracked paths come from Git. The CLI checks the resolved parent stays inside the
  worktree, reads symbolic link text without following the target, and rejects special files.
  A failed Git command or unreadable file produces a diagnostic on stderr and no digest.
- Local scans for secrets, patterns, configuration, IaC, MCP and SBOM all returned exit 0.
  Secrets scanned 1,299 files and patterns scanned 300. The full-tree pattern matches were
  outside the changed paths. Secrets reported 11 critical and 5 high matches, and code
  patterns reported 21 critical and 6 high matches. No regression was attributed to PT-2.
- The default `--scan-type all` command exited 1 without a report. The sandbox refused access
  to the temporary npm lockfile fixture. Automatic approval review rejected the retry because
  npm audit could send lockfile-derived metadata to an external registry. The dependency
  and external scanner portions therefore remain NOT RUN.
- Rechecked repository and user Claude settings at the reference gate. The settings
  hashes matched planning, the worktree-local settings file was absent and the command
  remained outside automatic registration.

The workflow's retro claim uses shared ignored run-feedback state in the main checkout.
No issue was filed from this run. The session state is local to the PT-2 worktree.
