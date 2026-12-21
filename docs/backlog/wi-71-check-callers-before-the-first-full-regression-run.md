---
id: WI-71
type: work-item
status: done
opened_at: 2026-12-21
slug: wi-71-check-callers-before-the-first-full-regression-run
value: 'Record caller checks and synchronization changes before the first full regression run.'
source: 'vibe_tree task 002-05 retro, WI-77 and WI-78 at 38212c0'
resolved_at: 2026-12-21
resolved_by: TASK 150
---

# WI-71 — Check callers before the first full regression run

> **Done 2026-12-21 (TASK 150).** The operator accepted the pilot with Security Audit `INCOMPLETE`.
> The audit records the decision and the checks that did not run.
> The Windows audit launcher is tracked in [WI-72](wi-72-fix-the-windows-security-audit-launcher.md).

## Signal

The first full regression run for vibe_tree task 002-05 passed.
A later caller review found a resource authorization check after a storage operation.
The second full run took 21 min 34 s.
The retro reports about 18 min for the third round of guard verification.

The same task narrowed a shared wait from all trees to one tree.
The first test setup relied on a write that the broader wait completed.
The retro records ten timeouts and a debug copy of the integration test.

## Change

Apply one check when a shared operation changes observable behavior.
Also check a single call with an affected trust boundary.
Apply a separate check when synchronization narrows.
Use one verification record for the applicable checks.

The first pilot runs in `vdd-03-develop`.
It records the evidence before the first full regression run.
The review brief carries the record and the first log.

## Acceptance

- The trigger cases exercise each condition alone and both together.
- The first full run log names the evidence snapshot and its SHA-256 before execution.
- The reviewer checks affected calls and the recorded sequence.
- A behavior-preserving edit with neither condition requires no caller record.

## Evidence

- vibe_tree `docs/reviews/verification-002-05.md`, decisions 6 and 8 and the full gate result.
- vibe_tree `docs/reviews/vdd-002-05-review-1.md`, Security.
- [Framework audit 150](../reviews/framework-audit-150.md).
