# Framework audit 149 — Codex VDD parity

**Date** 2026-12-20

**Base revision:** `55488972e9b3bc829d7d9ced054021a7eabf05d5`

## Specification meta-audit

**APPROVED.** The TASK validator found R1–R5.

- Root integrity. The spec requires frozen review evidence, atomic state transitions under
  the existing lock, and a regression check for the round bound.
- Skill compatibility. Existing Tier 0 loads, sandbox settings and approval rules are retained.
- Documentation. R1 and R3 cover the two sources of dispatch guidance and the Codex reference.
  The compatibility requirements cover the system catalogs.
- Migration. Legacy state is readable. A mid-review session without an attributable checkpoint
  requires recovery of its consumed rounds before any new spawn.
- Baseline exception. The operator authorized proceeding with the existing
  `.claude/settings.json` edit. Its initial Git blob is `0e5fcc665ec651647c4945824649ab43639c7d6c`.
  It is outside the plan, reviews' diff and fallback scope.
- Archive. TASK 146 moved to `docs/tasks/task-146-prompt-audit-wording.md`. There was no PLAN.
  Link rebase and inbound retargeting rewrote zero files. The inbound pass listed the two
  historical changelog references without changing either.

## Plan meta-audit

**APPROVED** after correcting the VND-2 filename during manifest preflight. All five
requirements map to the four tasks.

- Execution order. Dispatch is agreed before the reviewer probe. The resulting
  observations are the inputs to the reference update. The checkpoint is independently testable.
- Coverage. The plan names command-level state, portability and workflow checks. Both
  reviews and the reference gate run on the resulting diff.
- Rollback. The plan names the base and exact owned paths. It preserves the initial
  settings edit by operator direction.
- Approval surface. The tracked settings allow `update_state.py`; it stays byte-identical.
  The new tools are callers of existing code. They add no hook, registration or policy override.
  Local and user Claude settings were read at planning; their SHA-256 values are
  `CA3D163BAB055381827226140568F3BEF7EAAC187CEBD76878E0B63E9E442356` and
  `396FE71ACF55881D9D8218B6D5548FC4ACBA82648021F0A96297D6C1A0D05E29`.

## WIR-13 and WIR-12 runtime verification

- Selected the Codex adapter via the confirmed active runtime in a checkout with Claude,
  Cursor and Codex markers. The operator authorized continuation after the proposed
  selection rule. `AGENTS.md`, the adapter skill and VDD now share that rule.
- Spawned a separate `critic-logic` on Codex CLI `0.171.0-alpha.13.2` with
  `fork_turns="none"` and a self-contained brief. The reviewer reported no access to the
  parent-only control token. The targeted suite supplied 39 passed and 29 subtests passed.
  The reviewer withheld approval for the snapshot because it found wiring defects and did
  not yet have the full suite.
- PowerShell before, the reviewer's quote, PowerShell after, and Git Bash all reported
  `8f9f2f6a0101` on that snapshot. The PT-2 content-mutation fixture changed the fingerprint
  without changing porcelain status. The reused helper originated in `e817100`.
- The HIGH chain finding and MEDIUM mixed-dispatch finding were corrected. Both VDD entry
  points now consume the verdict after the single-task integrity gate. Multi-critic spawn
  and prerequisites follow the selected adapter throughout the active phase.
- **VND-1.** The reviewer declined both attempts to request a harmless write to the ignored
  fixture. The fixture remained absent. The role instructions explain the refusal. Runtime
  write denial and the loading of the custom TOML remain unverified. The Codex reference
  documents inherited parent policy and keeps multi-critic validation in scaffold status.

## SS-7 verification

The Windows subprocess regression reserves round two, records its fingerprint, updates
ordinary session state in each VDD mode, reads the same checkpoint from a different process
and directory, rejects a stale result, and spends round three. It checks that the fourth
reservation fails and that a second task gets its own checkpoint. An interrupted attempt
counts as spent. Separate checks cover an idempotent verdict, malformed state and the shared
workflow gate. The original update script and its allow rule were preserved.

The focused post-fix run passed **158 tests and 104 subtests**, with six skips and
one warning from the existing closed-stderr fixture. A disposable copy increased the
limit from three to four. The targeted regression failed because the fourth
reservation incorrectly returned a started round. The tool in this worktree retained three.

## Framework gates

| Gate | Result |
|---|---|
| TASK, PLAN, workflow smoke and registry synchronization | Passed. |
| Changed skill validation and security lint | Passed. The skill validators retained advisory warnings. |
| Full Windows gate | Ran 725 tests. 38 failures, 19 errors, 17 skips. |
| Baseline control at `5548897` | Ran 717 tests. 40 failures, 22 errors, 17 skips. The only additional failing cases in the final worktree are the two allow-list checks against the existing `.claude/settings.json` edit. Two own workflow-contract failures in the initial run were fixed and disappeared. |
| Unified security scan | The Windows sandbox denied preparation of a temporary npm lockfile. Six local scan categories completed separately, with no finding on an owned path. |
| Security re-run | Offline dependency scan exited 3 and reported all three npm lockfiles unaudited. The external retry reported missing scanners and the temporary-copy failure. |

## Reference resolver

The first pass mechanically repaired four references in the WI-66, PT-2 and SS-7 records.
The PT-2 and SS-7 evidence was then pinned to the verified historical coordinates, alongside
the WIR and VND issue excerpts. WI-66 retains its two repaired coordinates. The subsequent
`--targets-changed --fix` run returned 0 errors, 45 advisory warnings and no additional
rewrites.

The mechanically repaired backlog path was
`docs/backlog/wi-66-a-committed-vendor-neutral-home-for-project-operational-knowledge-and-a-rule-that-no-vendor-s-memory-is-its-only-copy.md`.
This is a §4.5 repair. Its status and content outside the two coordinates remained as before.

## Code Review follow-up

A second fresh reviewer checked snapshot `e29418bf65fe` and rejected gaps in SS-7 routing.
The round now binds the returned task ID and round number as well as the fingerprint, so a
delayed reply has a distinct identity even when the artifacts are byte-identical. Both
terminal checkpoints route away from the Builder on direct resume. A partial finalization
with changed artifacts and no completion record pauses for reconciliation without spending
another round. Legacy recovery requires verified operator input and can only create a
missing checkpoint. The instructions support both `python` and `python3`.

Two post-review regressions failed before these edits, on missing recovery and missing
reply/entry routing. The same-fingerprint state test independently confirms that a result
carrying the original round number cannot finish a newer reservation.

The recheck at `4da382ff1742` confirmed those four fixes and found a replay path for
finalization that had already completed. The standalone approval path now returns the
existing result before Builder, merge or state writes. The focused independent review at
`9909e78584c4` confirmed the last finding resolved. **Scoped Code Review: resolved.
Full framework acceptance: pending.**

After the first follow-up, **160 tests and 104 subtests** passed, with six skips and the
existing closed-stderr warning. The full replay again ran 725 tests and produced the same
38 failures, 19 errors and 17 skips. The same two final-only failures belong to the
operator's settings edit. The final prose and contract-assertion change then passed
13 contract tests, workflow smoke and the reference gate. On Windows the `python3`
entry points also returned the expected fingerprint and checkpoint usage.

## Security Audit

**INCOMPLETE.** The local scan categories completed on the reviewed implementation,
with zero findings on owned paths. The unified and repeated dependency/external checks
were unable to audit the npm lockfiles and run the missing tools. The static review
confirmed that the change registers no hook, allow rule or tool. The checkpoint uses
the existing session location and lock, guards state paths and writes atomically.
Recovery requires verified input and cannot replace an existing checkpoint.

The local and user Claude settings hashes matched their planning readings. The
operator-owned `.claude/settings.json` matched its initial blob. VND-1 remains
related to technical enforcement of read-only reviewer access.

The four implementation tasks and the acceptance evidence stay in this worktree
for the operator. The tracked ledgers retain their open status.
