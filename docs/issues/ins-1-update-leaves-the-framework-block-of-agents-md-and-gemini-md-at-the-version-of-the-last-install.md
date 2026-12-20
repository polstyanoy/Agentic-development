---
id: INS-1
type: known-issue
status: open
opened_at: 2026-12-20
category: installer
severity: SEV-2
slug: ins-1-update-leaves-the-framework-block-of-agents-md-and-gemini-md-at-the-version-of-the-last-install
component: System/scripts/installer
---

# INS-1 — `update` leaves the framework block of `AGENTS.md` and `GEMINI.md` at the version of the last `install`

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-05.

**Symptom.** `install.py update` re-links the per-item components and refreshes the `.gitignore`
block. It does not re-apply the bootstrap. A `marker_block` vendor keeps the framework block that
the last `install` wrote: Codex, Cursor, Gemini CLI, Antigravity. The Claude bootstrap is a link to
the framework's `CLAUDE.md`, so a Claude project reads the current text.

- `System/scripts/installer/cli.py:475` `def _cmd_update(args) -> int:` — the function calls no
  `apply_bootstrap`.
- `System/scripts/installer/bootstrap.py:66` `verb = link_one(agentic_link, framework / "CLAUDE.md", framework)`
  — the Claude bridge is a link.
- `System/scripts/installer/cli.py:596` `for name, expected in state.get("bootstrap_blocks_hash", {}).items():`
  — `doctor` compares the block with the hash in the state file. A stale block that nobody edited
  passes.

**Observed.** In `vibe_tree` (vendor `codex`), on 2026-12-20:

- the block of `AGENTS.md` differs from the framework's `AGENTS.md` in 28 lines;
- the block dates from v3.50.1 (`vibe_tree` commit `73d7670`, written by a manual `inject_block` call);
- Codex CLI 0.171.0-alpha.13.2 loads this block: `codex debug prompt-input` shows the heading
  `## CRITICAL INSTRUCTION`, which TASK 146 removed from the framework.

**Reproduction.**

1. Install a project with `install.py install --vendor codex`.
2. Change the framework's `AGENTS.md`.
3. Run `install.py update --target <project>`.
4. Compare the block in `<project>/AGENTS.md` with the framework file → the block holds the old
   text, and `install.py doctor` reports `ok`.

**Workaround.** Re-run `install --vendor <vendor>` on the project, or call `inject_block` by hand.

**Fix path.**

- `update` re-applies the bootstrap of a `marker_block` vendor, with the hash guard of `install`.
- `doctor` reports `BOOTSTRAP_STALE` when the block hash differs from the hash of the framework
  source.

**Related.** WI-67 (doctor checks per vendor).
