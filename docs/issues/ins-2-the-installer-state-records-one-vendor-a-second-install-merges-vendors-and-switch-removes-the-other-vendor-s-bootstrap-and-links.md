---
id: INS-2
type: known-issue
status: open
opened_at: 2026-12-20
category: installer
severity: SEV-2
slug: ins-2-the-installer-state-records-one-vendor-a-second-install-merges-vendors-and-switch-removes-the-other-vendor-s-bootstrap-and-links
component: System/scripts/installer
---

# INS-2 — The installer state records one vendor: a second `install` merges vendors, and `switch` removes the other vendor's bootstrap and links

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-06.

**Symptom.** The state file holds one `vendor`. `install` loads an existing state instead of a new
one. It overwrites `vendor` and records every framework link on disk in `managed_paths`. The scan
does not depend on the vendor. A second `install` with another vendor yields two vendors'
components under a state that names one.

- `System/scripts/installer/cli.py:213` `state = state_mod.load_state(target) or state_mod.new_state(`
- `System/scripts/installer/cli.py:235` `state["vendor"] = vendor`
- `System/scripts/installer/cli.py:239` `state["managed_paths"] = state_mod.collect_managed_symlinks(target)`
- `System/scripts/installer/state.py:36` `_SCAN_DIRS = (` — the scan list includes `.claude/*` and
  `.cursor/skills`.

**Consequences.**

1. `update` re-links only the `link_per_item` components of the recorded vendor.
   `System/scripts/installer/cli.py:492` `if comp["action"] != "link_per_item":`. A new item of
   another installed vendor gets no link. `--prune` leaves that vendor's stale links.
2. `switch` removes every framework link, recorded or on disk, and strips the blocks of
   `AGENTS.md` and `GEMINI.md`. `System/scripts/installer/cli.py:278` `for rel in sorted(recorded | on_disk):`;
   `System/scripts/installer/cli.py:323` `strip_block(target / name, MARKDOWN_MARKERS)`. A switch of
   a Claude+Codex project to `claude` removes `.agents/skills` and the Codex bootstrap block.
3. `switch` to the recorded vendor does nothing.
   `System/scripts/installer/cli.py:367` `print(f"vendor is already '{new_vendor}' — nothing to switch.")`

**Observed.** `vibe_tree` on 2026-10-06 (+08:00), by directory modification times:

- `.cursor` at 00:15;
- `.claude/agents`, `.claude/commands`, `.claude/skills` at 00:22;
- `.codex` and `.agents` at 00:25.

Its state names `vendor: codex` and keeps `installed_at` `2026-10-05T16:15:46+00:00` from the first
run. `managed_paths` lists 16 `.claude/agents/*` links and 23 `.claude/commands/*` links. The
sequence is a reconstruction from modification times and code; no install log exists.

**Reproduction.** Steps 1–2 follow from the code above; step 3 was not run.

1. `install --vendor claude --target <p>`, then `install --vendor codex --target <p>`.
2. Read `<p>/.agentic-installer-state.json` → `vendor: codex`; `managed_paths` holds `.claude/...`.
3. `switch --vendor claude --target <p>` → `<p>/.agents/skills` is gone, and the block of
   `<p>/AGENTS.md` is stripped.

**Workaround.** Do not run `switch` on a project that uses two vendors. Re-run `install` for the
second vendor after a framework update that adds items to its profile.

**Fix path.** A state with a list of vendors:

- `install --add-vendor` adds one vendor;
- `update` walks every installed vendor;
- `switch` removes one vendor's components and keeps the shared ones.

Effort L: the change wants its own TASK.
