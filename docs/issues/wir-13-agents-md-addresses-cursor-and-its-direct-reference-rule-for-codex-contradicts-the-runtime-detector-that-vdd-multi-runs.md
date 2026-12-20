---
id: WIR-13
type: known-issue
status: open
opened_at: 2026-12-20
category: wiring
severity: SEV-4
slug: wir-13-agents-md-addresses-cursor-and-its-direct-reference-rule-for-codex-contradicts-the-runtime-detector-that-vdd-multi-runs
component: AGENTS.md
---

# WIR-13 — `AGENTS.md` addresses Cursor, and its direct reference rule for Codex contradicts the runtime detector that `vdd-multi` runs

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-09.

**Symptom.** `AGENTS.md` is the only bootstrap of Codex:
`System/scripts/vendors.yaml:73@5548897` `bootstrap_file: AGENTS.md`. Its text addresses Cursor.

- `AGENTS.md:7@5548897` `via Composer (Cmd+I)`
- `AGENTS.md:11@5548897` `` **Active Skills**: `.cursor/skills/` `` — a Codex-only install has no `.cursor/skills`.
  Codex reads `.agents/skills` (learn.chatgpt.com/docs/build-skills; skill root `r4` of
  `codex debug prompt-input` in `vibe_tree`).

Two files give different rules for the choice of the parallel-orchestration reference.

- `AGENTS.md:77@5548897` `do not run the §1.1 detector` — Codex loads `codex-cli.md` directly.
- `.agent/workflows/vdd-multi.md:20@5548897` `resolve the runtime (parent`

**Effect.** `vibe_tree` has `CLAUDE.md`, `.claude/agents/` and `.cursor/`, and no `.codex/agents/`.
The detector of `.agent/skills/skill-parallel-orchestration/SKILL.md:22-27` matches Claude Code
and Cursor. Its tie-break §1.2 falls back to `sequential-fallback.md`. A Codex run of `vdd-multi`
that follows the workflow loads another reference than the one `AGENTS.md` names.

**Fix path.**

- Vendor-neutral wording in `AGENTS.md`.
- In `SKILL.md` §1.1, a rule: an explicit reference in the bootstrap takes precedence over the
  detector.

**TASK 149.** Both review workflows now follow the same runtime-hint precedence. The WIR-12
probe took the Codex route from the mixed checkout. See the [audit](../reviews/framework-audit-149.md).
