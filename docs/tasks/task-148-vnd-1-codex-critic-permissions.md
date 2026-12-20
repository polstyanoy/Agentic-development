# TASK 148 — VND-1: Codex critic permissions

## 0. Meta

| Field | Value |
| --- | --- |
| Task ID | 148 |
| Slug | vnd-1-codex-critic-permissions |
| Type | Framework Upgrade |
| Base revision | `e817100c26fc5437ebbbb668eeeeb203aef32f6a` |
| Archive name | `task-148-vnd-1-codex-critic-permissions.md` |
| Source | VND-1, F-03 in the [Codex parity report](../reports/codex-parity-2026-12-20.md), operator request of 2026-12-20 |

## 1. Requirements (RTM)

| ID | Requirement |
| --- | --- |
| R1 | Make §2.4, the Codex reference and the workflow brief agree that named Codex critics inherit the parent sandbox and approval policy. Instruct them to report findings and avoid edits. Require a confirmed effective read-only execution mode for a technical guarantee. |
| R2 | Remove the ineffective role setting and the read-only promise from the Codex generator and regenerate three TOMLs. Preserve each role's identity, scope, evidence brief, and report contract. Verify the nine generated wrappers for other vendors match the base. |
| R3 | Apply the PT-2 fingerprint before and after a round and invalidate the verdict when it changes. Demonstrate the mismatch with a single control file in an isolated Git repository. |
| R4 | Compare the official Codex subagent guide with the available CLI. Where a named role can be run, probe workspace-write and read-only parent sessions with the same synthetic control file and record the version, parent policies, named role and evidence. Report NOT RUN with the reason if the named role cannot run. |
| R5 | Update the corresponding System/Docs entries, execute the framework-upgrade meta-audits, validation gates, Code Review and Security Audit. Deliver the reviewed local diff in the requested worktree. |

## 2. Scope

VND-1 covers permission claims, Codex critic generation, and the existing frozen-round rule.
VND-2 owns the broader adapter update. Existing settings, grants, tools, dependencies and
architecture require no migration. Restart an active review under the corrected guidance with a
fresh fingerprint and the effective parent policy checked before spawn.
The operator owns the separate commit and publication decision.
