---
id: WI-66
type: work-item
status: open
opened_at: 2026-12-20
slug: wi-66-a-committed-vendor-neutral-home-for-project-operational-knowledge-and-a-rule-that-no-vendor-s-memory-is-its-only-copy
effort: M
value: 'every vendor and every teammate reads the same environment rules of a project'
source: 'docs/reports/codex-parity-2026-12-20.md, F-11'
component: '.agent/skills/artifact-management'
---

# WI-66 — A committed vendor-neutral home for project operational knowledge, and a rule that no vendor's memory is its only copy

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-11.

**Signal.** The framework assigns long-term project knowledge to the memory of the platform.

- `System/Docs/SESSION_CONTEXT_GUIDE.md:95` `Project patterns, preferences, long-term knowledge` — the
  row of the platform memory layer.
- `System/Docs/SESSION_CONTEXT_GUIDE.md:100` `Session state works identically across all supported platforms (Claude Code, Gemini CLI, Cursor IDE)`
  — the list has no Codex.

No artifact of the framework holds environment rules.

- `.agent/skills/artifact-management/SKILL.md:12` `ONLY the **Developer** agent is allowed to create or update these files`
  — `.AGENTS.md` maps the code of one directory.
- `.agent/skills/skill-session-state/SKILL.md:17` `**Never committed**` — `.agent/sessions/` stays
  on one machine.
- `System/scripts/installer/cli.py:331` `_remove(sessions)` — `uninstall` deletes `.agent/sessions/`.

**Observed in `vibe_tree` (2026-12-20).** Six environment rules exist only in the Claude Code memory
of the project:

- every script runs with `PYTHONUTF8=1 PYTHONIOENCODING=utf-8`;
- Vitest runs from the project path with an upper-case drive letter;
- `python` replaces `python3`;
- Playwright runs through a copy of the config on port 4174;
- no `npm ci` while a vite process of the project runs;
- `taskkill /T /F` stops a process tree.

The Codex memory of the same machine holds other notes on the same project. Codex docs: memories
are a recall layer, "not … the only source for rules that must always apply"; team guidance stays
in `AGENTS.md` or checked-in docs (learn.chatgpt.com/docs/customization/memories, read 2026-12-20).

**Proposal.**

1. A framework artifact for operational knowledge, for example `docs/DEV_ENVIRONMENT.md`:
   environment, commands, ports, known failure conditions. The project-owned parts of `AGENTS.md`
   and `CLAUDE.md` point at it.
2. A rule in `artifact-management`: knowledge that a second vendor or a teammate needs goes into
   this file. Vendor memory is a cache.
3. The retro protocol of `run-feedback` routes environment friction into this file.
4. `SESSION_CONTEXT_GUIDE.md` §5 states the rule and names Codex.
