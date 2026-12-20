---
id: WIR-12
type: known-issue
status: open
opened_at: 2026-12-20
category: wiring
severity: SEV-2
slug: wir-12-vdd-03-develop-runs-the-adversarial-review-as-an-in-session-persona-against-the-fresh-context-rule-of-vdd-adversarial
component: .agent/workflows
---

# WIR-12 — `vdd-03-develop` runs the adversarial review as an in-session persona, against the fresh-context rule of `vdd-adversarial`

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-02.

**Symptom.** Two key components state different review mechanics.

- `.agent/workflows/vdd-03-develop.md:28` `You must adopt the **Sarcasmotron** persona` — the builder
  session reviews its own work.
- `.agent/skills/vdd-adversarial/SKILL.md:25` `Each adversarial review MUST use a fresh context window`
- `.agent/workflows/vdd-05-run-full-task.md:35` `` delegate to `.agent/workflows/vdd-03-develop.md` Step 3 ``
- `.agent/workflows/vdd-05-run-full-task.md:86` `On Gemini CLI / Cursor, the workflow degrades to sequential role-switching`
  — a separate agent is optional on Claude Code, and Codex is not named.

**Codex.** Codex CLI 0.171.0-alpha.13.2 adds two runtime rules (`codex debug prompt-input`,
2026-12-20):

1. `<multi_agent_mode>`: "Do not spawn sub-agents unless the user or applicable AGENTS.md/skill
   instructions explicitly ask for sub-agents, delegation, or parallel agent work."
2. `<multi_agent_role>`: with `fork_turns="all"`, the default, "the child can see the parent's
   conversation up to the fork".

No file of the framework contains `fork_turns` (repository search, 2026-12-20).

**Effect.**

- On Codex, `vdd-03-develop` runs builder and reviewer in one context.
- A child spawned on request without `fork_turns="none"` inherits the builder's conversation.
- On Claude Code a separate reviewer is allowed and not required.

**Fix path.** Step 3 of `vdd-03-develop`:

1. Where the runtime has a spawn primitive, the reviewer runs as a separate agent with an empty
   context: Claude Code `Agent`; Codex `spawn_agent` with `fork_turns="none"`.
2. The brief carries the task file, the execution evidence, the tree fingerprint and the runtime
   versions. `.agent/workflows/vdd-03-develop.md:40-52` already lists them.
3. The in-session persona stays for the sequential fallback only. The review report names that path.
4. `AGENTS.md` asks for sub-agents explicitly for this step.

The change touches key components: `/framework-upgrade` with the meta-audit.

**Related.** VND-2, PT-2.
