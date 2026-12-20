---
id: WI-68
type: work-item
status: open
opened_at: 2026-12-20
slug: wi-68-a-model-map-for-non-claude-roles-claude-class-to-codex-model-and-reasoning-effort-chosen-at-install-time
effort: M
value: 'reviewers and builders on Codex get the model class they get on Claude Code'
source: 'docs/reports/codex-parity-2026-12-20.md, F-10'
component: '.agent/skills/skill-parallel-orchestration'
---

# WI-68 — A model map for non-Claude roles (Claude class to Codex model and reasoning effort), chosen at install time

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-10.

**Signal.** Claude Code roles carry a model class. Codex roles carry none.

- `.claude/agents/*.md`: `model: sonnet` in 6 roles (analyst, architect, developer, product-analyst,
  solution-architect, strategic-analyst), `model: opus` in the other 10.
- `.codex/agents/*.toml`: no `model`, no `model_reasoning_effort`.

**Codex catalog, 2026-12-20** (`codex debug models`, CLI 0.171.0-alpha.13.2):

- listed models: `gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, `gpt-6.1-sol`,
  `gpt-6-astra`, `gpt-6-sol`, `gpt-6-luna`, `gpt-5.6-luna`;
- effort values: `low`, `medium`, `high`, `xhigh`, `max`, `ultra`;
- `gpt-6-luna` and `gpt-5.6-luna` stop at `max`.

Models and levels depend on the plan (learn.chatgpt.com/docs/models, read 2026-12-20).

**Proposal.** The map below is a proposal; no run has measured it.

| Claude class | Roles | Codex `model` | `model_reasoning_effort` |
|---|---|---|---|
| `opus`, review | code-reviewer, task / plan / architecture reviewers, critics, security-auditor | `gpt-6.3-astra` | `high`; `xhigh` for security-auditor |
| `opus`, planning | planner, product-director | `gpt-6.3-astra` | `high` |
| `sonnet` | developer, analyst, architect, product-analyst, solution-architect, strategic-analyst | `gpt-6.2-sol` | `medium` |

Rules:

1. The shipped TOML omits `model`. An install option writes the map.
2. No role uses `ultra`: the docs describe it as a parallel mode, not a level.
3. A role model applies only to a spawn with `fork_turns="none"` (`codex debug prompt-input`,
   `<multi_agent_role>`).
4. `doctor --runtime` checks the models of the map (WI-67).

**Related.** WI-65, VND-2.
