---
id: WI-69
type: work-item
status: open
opened_at: 2026-12-20
slug: wi-69-workflow-invocation-in-codex-an-alias-table-in-agents-md-then-command-skills-under-agents-skills
effort: S
value: 'a Codex user starts a workflow by the name a Claude Code user types'
source: 'docs/reports/codex-parity-2026-12-20.md, section 7'
component: 'AGENTS.md'
---

# WI-69 — Workflow invocation in Codex: an alias table in `AGENTS.md`, then command skills under `.agents/skills`

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is section 7 of the report.

**Signal.** Claude Code starts a workflow with a command from `.claude/commands/`, such as
`/vdd-develop`. Codex has no such command.

- `AGENTS.md:70` `**Available Workflows**` — the list names workflow files (`vdd-03-develop`), not
  command names.
- Codex custom prompts are deprecated and live only in `~/.codex/prompts/`. A repository cannot
  ship them (learn.chatgpt.com/docs/custom-prompts, read 2026-12-20).
- Codex scans `.agents/skills` and invokes a skill with `$<name>` or `/skills`
  (learn.chatgpt.com/docs/build-skills, read 2026-12-20).
- `System/scripts/vendors.yaml:79` `{ path: ".agents/skills", action: link_folder, source: ".agent/skills" }`
  — in a Codex install, `.agents/skills` links the whole `.agent/skills`.

Dynamic Dispatch works: Codex loads the `AGENTS.md` of the project (`codex debug prompt-input`,
2026-12-20).

**Proposal.**

1. Effort S: an alias table in `AGENTS.md`, command name → workflow file, built from
   `.claude/commands/`.
2. Effort M, later: command skills generated from `.claude/commands/` into a separate source
   directory and linked per item into `.agents/skills`. A command skill in `.agent/skills` would
   also show in Claude Code and Cursor.
