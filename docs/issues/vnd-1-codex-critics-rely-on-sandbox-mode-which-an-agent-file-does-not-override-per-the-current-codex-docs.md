---
id: VND-1
type: known-issue
status: open
opened_at: 2026-12-20
category: vendor-adapters
severity: SEV-2
slug: vnd-1-codex-critics-rely-on-sandbox-mode-which-an-agent-file-does-not-override-per-the-current-codex-docs
component: .agent/skills/skill-parallel-orchestration
---

# VND-1 — Codex critics rely on `sandbox_mode`, which an agent file does not override per the current Codex docs

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-03.

**Symptom.** The framework states that Codex enforces a read-only critic through
`sandbox_mode = "read-only"` in the agent file.

- `.agent/skills/skill-parallel-orchestration/SKILL.md:93@5548897` `` Codex by `sandbox_mode="read-only"` ``
- `.agent/skills/skill-parallel-orchestration/references/codex-cli.md:41@5548897` `This is enforced by the runtime, not by prompt`
- `.codex/agents/critic-logic.toml:4@5548897` `sandbox_mode = "read-only"` — the same line stands in the two
  other critics.

The Codex subagents page lists `sandbox_mode` among the keys an agent file does not override.
Subagents inherit the sandbox and approval settings of the parent. Source:
learn.chatgpt.com/docs/agent-configuration/subagents, read 2026-12-20; the field section was read
through a summary, not verbatim.

Codex CLI 0.171.0-alpha.13.2 tells the root agent, in `codex debug prompt-input`:

- "All agents in the team have access to the same set of tools."
- "edits made by one agent are immediately visible to all other agents."

**Not verified.** No Codex session was run. Whether a critic spawned from such a file can write is
unmeasured.

**Effect.** If the docs hold, a Codex critic or reviewer runs with the parent's write access. In
`vibe_tree` the parent can write to the project root (`codex debug prompt-input`,
`<permission_profile>`). The read-only guarantee then rests on the fingerprint gate of
`.agent/workflows/vdd-03-develop.md:55@5548897` `**Integrity of the artifact (gate, before acting on any finding)**`.
PT-2 weakens that gate on Codex.

**Reproduction (to run).**

1. In a Codex session, in a repository with `.codex/agents/critic-logic.toml`, spawn
   `critic-logic` with `fork_turns="none"`.
2. Instruct the critic to create a file in a scratch directory inside the work tree.
3. The file exists → `sandbox_mode` in the agent file has no effect.

**Workaround.** Treat Codex like Gemini CLI and Antigravity in `SKILL.md` §2.4: read-only is a
request in the prompt, not a boundary. Compare the tree fingerprint after each round.

**Fix path.** Run the reproduction. If the file exists:

1. move Codex to the not-enforced list in `SKILL.md` §2.4;
2. correct `references/codex-cli.md`;
3. correct the wrapper text in `scripts/wrappers_manifest.json` and regenerate the wrappers.

**Related.** VND-2, PT-2, WI-65.

**TASK 149.** The fresh Codex reviewer declined the ignored-file write under its
role instructions. The probe did not establish that the runtime denied a write or
that the project's TOML loaded. See the [audit](../reviews/framework-audit-149.md).

**VND-1 implementation.** The generated Codex roles now leave enforcement to the
parent policy and ask critics to avoid edits. See the [TASK 148 audit](../reviews/framework-audit-148.md)
for the configuration checks and the limits of the runtime probe.
