---
id: PT-2
type: known-issue
status: open
opened_at: 2026-12-20
category: portability
severity: SEV-2
slug: pt-2-the-tree-fingerprint-formula-and-the-documented-commands-are-posix-only-and-codex-on-windows-runs-powershell
component: .agent/skills/skill-parallel-orchestration
---

# PT-2 — The tree-fingerprint formula and the documented commands are POSIX-only, and Codex on Windows runs PowerShell

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-08.

**Symptom.** The fingerprint is defined as one `sh` pipeline.

- `.agent/skills/skill-parallel-orchestration/SKILL.md:146@5548897` `| shasum -a 256 | cut -c1-12` — the
  pipeline uses a `{ …; }` group, `xargs -0 -r`, `shasum` and `cut`.

Framework commands use `python3` and the `VAR=value command` form.

- `AGENTS.md:47@5548897` `python3 .agent/tools/task_id_tool.py <slug>`
- `AGENTS.md:64@5548897` `python3 .agent/skills/skill-session-state/scripts/update_state.py`
- `.agent/workflows/vdd-03-develop.md:17@5548897` `python3 .agent/skills/run-feedback/scripts/run_feedback.py claim`
- `.agent/workflows/vdd-03-develop.md:72@5548897` `python3 .agent/skills/documentation-standards/scripts/check_positional_refs.py`
- `.agent/workflows/03-develop-single-task.md:14@5548897` `python3 .agent/skills/run-feedback/scripts/run_feedback.py claim`

Codex CLI 0.171.0-alpha.13.2 runs commands in PowerShell in `vibe_tree`:
`codex debug prompt-input` shows `<shell>powershell</shell>` (2026-12-20).

**Effect.**

1. PowerShell has no `shasum`, no `xargs` and no `{ …; }` group. Codex rewrites the pipeline or the
   command fails.
2. A rewritten pipeline yields another value. A Claude Code value from Git Bash and a Codex value
   then differ on the same tree.
3. The round comparison of `SKILL.md` §2.4.1 and a hand-over between vendors lose their reference
   value.

**Workaround.** Run the formula through Git Bash: `bash -c '<formula>'`. Not verified inside the
Codex sandbox.

**Fix path.**

- `.agent/tools/tree_fingerprint.py`: one Python implementation of the §2.4.1 formula, with one
  output in any shell.
- §2.4.1 and the workflows cite the script.
- `AGENTS.md` states a form of the framework-script commands that runs in PowerShell.

**Related.** WIR-12, SS-7.

**TASK 149.** The portable helper from the PT-2 branch was reused for the Windows
review. PowerShell and Git Bash agreed on the frozen snapshot. The rest of this defect
remains in its own upgrade scope. See the [audit](../reviews/framework-audit-149.md).
