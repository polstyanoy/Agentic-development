# TASK 147 — PT-2: Portable worktree fingerprint

## 0. Meta

| Field | Value |
| :--- | :--- |
| Task ID | 147 |
| Slug | pt-2-tree-fingerprint |
| Type | Framework Upgrade |
| Base revision | `55488972e9b3bc829d7d9ced054021a7eabf05d5` |
| Archive name | `task-147-pt-2-tree-fingerprint.md` |
| Source | PT-2, F-08 in the Codex parity report, operator request of 2026-12-20 |

The caller needs one worktree fingerprint command in PowerShell and Git Bash, including when
the framework tools directory is linked into a consumer repository.

## 1. Requirements (RTM)

| ID | Requirement |
| :--- | :--- |
| R1 | The canonical Python CLI prints one 12-character lowercase hexadecimal fingerprint using Git from the caller's worktree. Inputs cover HEAD, Git status, staged entries, the binary tracked diff and non-ignored untracked contents. |
| R2 | Git and file-read failures exit nonzero with no fingerprint. Handle spaces and Unicode, hash untracked symbolic link entries as stored target text, and leave the contents of nested repositories outside scope. |
| R3 | Migrate the skill and live callers to the same CLI, document PowerShell forms for the commands named in PT-2, and update the system catalogs. Recompute evidence when starting a round with the new command. |
| R4 | Adapt the existing regression tests. On one fixture, record PowerShell and Git Bash commands and matching output, then edit one untracked file and verify the new value. |
| R5 | Isolate the work in the requested branch, run the meta-audits before implementation, run Code Review and Security Audit with the workflow gates, and hand back a local diff for a separate commit decision. |

## 2. Scope

Use standard Git and Python. No hook, permission, dependency, or architecture change is needed.
Retain the existing caller and reviewer roles. The digest identifies review evidence for a
frozen tree. A review that started with the former command must start a new round with this CLI.
Keep TASK and PLAN active for the local handoff. The issue registry tracks the operator's
separate acceptance and publication decision.
