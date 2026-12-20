---
id: VND-2
type: known-issue
status: open
opened_at: 2026-12-20
category: vendor-adapters
severity: SEV-3
slug: vnd-2-codex-cli-md-describes-codex-as-of-2026-06-no-fork-turns-no-peer-messaging-a-retired-model-as-the-example
component: .agent/skills/skill-parallel-orchestration
---

# VND-2 — `codex-cli.md` describes Codex as of 2026-06: no `fork_turns`, no peer messaging, a retired model as the example

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-04.

**Symptom.** The Codex reference was written from documentation fetched on 2026-06-10. No run on
Codex has checked it.

- `.agent/skills/skill-parallel-orchestration/references/codex-cli.md:3@5548897` `fetched 2026-06-10), NOT yet validated on a real runtime`
- `.agent/skills/skill-parallel-orchestration/references/codex-cli.md:17@5548897` `not documented as peer messaging`
- `.agent/skills/skill-parallel-orchestration/references/codex-cli.md:22@5548897` `` (e.g. `"gpt-5.4"`) ``

Codex CLI 0.171.0-alpha.13.2 differs on four points. Source: `codex debug prompt-input`, block
`<multi_agent_role>`, 2026-12-20.

1. Collaboration tools: `spawn_agent`, `send_message`, `followup_task`, `wait_agent`,
   `interrupt_agent`, `list_agents`.
2. `fork_turns` selects the child's context. `"all"` is the default and passes the parent's
   conversation. `"none"` passes none.
3. "There are 4 available concurrency slots, meaning that up to 4 agents can be active at once,
   including you."
4. A `model` or `reasoning_effort` override is set only on an explicit request from the user,
   `AGENTS.md` or a skill. The spawn then uses `fork_turns="none"`.

Models:

- `gpt-5.4` retired from Codex for ChatGPT sign-in on 2026-08-31 (learn.chatgpt.com/docs/models,
  read 2026-12-20).
- `codex debug models` does not list `gpt-5.4`.
- `codex.exe` holds the error text "Unknown model `…` for spawn_agent".

`codex features list`: `multi_agent` is `deprecated` and on; `multi_agent_v2` is `stable` and off.

**Effect.**

- An agent that reads the reference treats Layer B as unavailable.
- It does not set `fork_turns`, so a spawned reviewer inherits the builder's conversation.
- It does not know the slot limit.
- A wrapper that copies the example model fails to spawn.

**Fix path.** Rewrite the reference from the runtime:

1. the tool table above;
2. `fork_turns` and its default;
3. the slot limit: `vdd-multi` with three critics uses all four slots;
4. the sandbox inheritance of VND-1;
5. a pointer to `codex debug models` in place of the model example.

The SCAFFOLD banner stays until the validation run of the reference.

**Related.** VND-1, WIR-12, WI-68.

**TASK 149.** The [reference](../../.agent/skills/skill-parallel-orchestration/references/codex-cli.md)
records the WIR-12 observation. Multi-critic validation and effective reviewer permissions
remain open.
