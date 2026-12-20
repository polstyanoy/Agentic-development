---
id: WI-65
type: work-item
status: open
opened_at: 2026-12-20
slug: wi-65-a-codex-role-set-beyond-the-three-critics-generated-from-the-manifest-and-installed-into-codex-agents
effort: M
value: 'a Codex project gets a named reviewer and developer, as a Claude Code project does'
source: 'docs/reports/codex-parity-2026-12-20.md, F-01'
component: '.agent/skills/skill-parallel-orchestration'
---

# WI-65 — A Codex role set beyond the three critics, generated from the manifest and installed into `.codex/agents`

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-01.

**Signal.** Claude Code has 16 roles in `.claude/agents/`. Codex has three critics in
`.codex/agents/`, and no vendor profile installs them.

- `System/scripts/vendors.yaml:79` `{ path: ".agents/skills", action: link_folder, source: ".agent/skills" }`
  — with the `mkdir .codex` of line 80, the whole `codex` profile.
- `.agent/skills/skill-parallel-orchestration/scripts/wrappers_manifest.json` lists
  `critic-logic`, `critic-security`, `critic-performance` only.
- `vibe_tree/.codex/` holds `.gitkeep` only (2026-12-20).

**Runtime facts.** Codex CLI 0.171.0-alpha.13.2:

- reads role files from `.codex/agents` (path string in `codex.exe`);
- requires a non-empty `name` and `developer_instructions` in a role file (error strings in
  `codex.exe`).

Codex docs: project roles live in `.codex/agents/`, personal roles in `~/.codex/agents/`. Codex
identifies a role by `name`, not by file name (learn.chatgpt.com/docs/agent-configuration/subagents,
read 2026-12-20).

**Proposal.**

1. Extend the manifest with `code-reviewer`, `developer`, `task-reviewer`,
   `architecture-reviewer`, `plan-reviewer`, `security-auditor`. Each body points at its
   `System/Agents/0X_*.md`, as the Claude Code wrapper does.
2. `generate_wrappers.py` emits the TOML files.
3. The `codex` profile gains `{ path: ".codex/agents", action: link_per_item, source: ".codex/agents" }`.

**Open.** Whether Codex loads a role file through a symlink on Windows is not verified. If it does
not, the component uses `copy`.

**Related.** VND-1 (read-only claim of the TOML roles), WI-68 (models of the roles).
