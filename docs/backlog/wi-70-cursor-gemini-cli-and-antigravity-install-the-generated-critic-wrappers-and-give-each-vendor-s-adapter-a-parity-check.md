---
id: WI-70
type: work-item
status: open
opened_at: 2026-12-20
slug: wi-70-cursor-gemini-cli-and-antigravity-install-the-generated-critic-wrappers-and-give-each-vendor-s-adapter-a-parity-check
effort: M
value: 'the other three vendors get the critics that the framework already generates for them'
source: 'docs/reports/codex-parity-2026-12-20.md, section 8'
component: '.agent/skills/skill-parallel-orchestration'
---

# WI-70 — Cursor, Gemini CLI and Antigravity: install the generated critic wrappers and give each vendor's adapter a parity check

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is section 8 of the report.

**Signal.** The framework generates critic wrappers for four vendors. No vendor profile installs
them.

- The framework holds `.cursor/agents/critic-*.md`, `.gemini/agents/critic-*.md` and
  `.antigravity/agents/critic-*/agent.json`.
- `System/scripts/vendors.yaml:104` `{ path: ".cursor/skills", action: link_per_item, source: ".agent/skills" }`
  — the only component of the `cursor` profile.
- `System/scripts/vendors.yaml:91` `{ path: ".gemini/hooks",         action: copy, source: ".gemini/hooks" }`
  — with the settings file of line 92, the `gemini-cli` profile.
- `System/scripts/vendors.yaml:67` `{ path: ".agent/agents", action: link_per_item, source: ".claude/agents", optional: true }`
  — Antigravity gets the 16 Claude Code roles in the Claude format. Whether Antigravity reads that
  format is not verified.
- `System/scripts/installer/state.py:24` `has no vendor_dir, so it is not heuristically detectable here`
  — the heuristic state does not detect Antigravity.
- No vendor has a command directory: `.cursor/commands` and `.gemini/commands` do not exist.
- INS-1 applies to all three vendors: each bootstrap is a `marker_block`.

**Proposal.**

1. Install components for the generated wrappers of each vendor.
2. One parity check per vendor, as WI-67 states for Codex.
3. One validation run of each adapter on its runtime before its reference drops the SCAFFOLD
   banner.

**Related.** WI-65, WI-67, INS-1.
