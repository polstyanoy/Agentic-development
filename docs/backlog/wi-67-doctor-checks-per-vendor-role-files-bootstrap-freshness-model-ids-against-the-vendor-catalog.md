---
id: WI-67
type: work-item
status: open
opened_at: 2026-12-20
slug: wi-67-doctor-checks-per-vendor-role-files-bootstrap-freshness-model-ids-against-the-vendor-catalog
effort: M
value: 'a vendor parity gap shows in doctor, before the first live task'
source: 'docs/reports/codex-parity-2026-12-20.md, F-07'
component: 'System/scripts/installer'
---

# WI-67 — Doctor checks per vendor: role files, bootstrap freshness, model IDs against the vendor catalog

> Owning decision: the operator, 2026-12-20: file the findings of
> `docs/reports/codex-parity-2026-12-20.md`. This record is finding F-07.

**Signal.** No check reports a missing role, a stale bootstrap or an unknown model.

- `System/scripts/installer/cli.py:601` `if state.get("vendor") == "codex" and not (target / ".git").is_dir():`
  — the only Codex check of `install.py doctor`.
- `System/scripts/doctor.py:31` `REQUIRED_PYTHON = (3, 11)` — the script checks the Python version,
  two modules and three files.
- `System/scripts/smoke_workflows.py:30` `KEY_WORKFLOWS = [` — four key workflows.
- `System/scripts/smoke_workflows.py:38` `CALL_RE = re.compile(` — `Call /<workflow>` references.

The installer does not start without PyYAML. On 2026-12-20, `install.py doctor --target ../vibe_tree`
failed with `ModuleNotFoundError: No module named 'yaml'`, under the system Python 3.13 and under the
framework `.venv`.

**Proposal.**

1. Per-profile checks: the role files of the vendor exist (after WI-65).
2. `BOOTSTRAP_STALE`: the block hash differs from the hash of the framework source (INS-1).
3. An optional `--runtime` check: the `model` of each role file is in the vendor catalog
   (`codex debug models`).
4. A missing PyYAML is a doctor finding with the install command, not a traceback.
