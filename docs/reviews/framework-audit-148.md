# Framework audit 148 — VND-1

**Date** 2026-12-20

**Base revision:** `e817100c26fc5437ebbbb668eeeeb203aef32f6a`

## Specification meta-audit

**APPROVED** before implementation. The TASK validator found requirements R1–R5.

- Root integrity. The worktree isolates the update. The spec requires regression and runtime
  evidence where available, preserves the evidence contract and retains the existing freeze gate.
- Skill compatibility. Existing scope, evidence, report and Tier 0 role loads remain in effect.
  The task adds no role or workflow.
- Documentation. R1 and R5 cover the skill, reference, workflow and their system catalogs.
- Migration. Restart a review under the corrected guidance with a fresh fingerprint and a
  confirmed parent policy. No config or session schema conversion is required.

### Archive

Archived TASK and PLAN 147. The link rebaser updated the archived PLAN's audit link. The
inbound pass retargeted zero files and listed two historical changelog references.

## Plan meta-audit

**APPROVED** before implementation. The PLAN validator mapped all five requirements.

- Verification and coverage. The plan calls for a failing role regression, drift checks, a
  single-file fingerprint probe, a conditional live named-role probe and framework gates.
- Rollback and atomicity. The plan lists the archived pair, the controlled source and outputs,
  the audit and other exact paths, and uses Git at the recorded base as the recovery point.
- Approval surface. Planning checks found no matching tracked, local or user Claude allow
  rule or hook covering the changed generator or Codex role files. The worktree-local
  settings file was absent. The change registers no hook, tool or permission grant.

### Plan amendment

Review of the original wrapper bodies found two further capability claims in their shared evidence clauses.
The plan now declares the existing manifest so the generator can supply vendor-specific wording for these claims.
The other three vendors keep their original rendered instructions. The amendment changes no registration or permission.

## PT-2 base and regression evidence

The clean linked worktree starts at `e817100c26fc5437ebbbb668eeeeb203aef32f6a`.
Local `main`, `origin/main` and `fork/main` pointed to
`e42ab19781323b79964af70a752ec84a69b50728` and excluded PT-2. The [PT-2 audit](framework-audit-147.md)
records 110 passing tests, 39 passing subtests, shell parity and an INCOMPLETE Security Audit.
The accepted commit contains the callable `.agent/tools/tree_fingerprint.py`.

A disposable Git repository held one untracked `control.txt`. From its root, the committed
PT-2 command produced `85712439ad88` before the simulated round. The simulated critic quoted
that value. Replacing only the file's contents produced `a53960499bdd` while porcelain status
was identical. Applying [vdd-multi Step 1.0b](../../.agent/workflows/vdd-multi.md#phase-1--parallel-critic-spawn-layer-a)
invalidated the mock verdict. This exercises the command and the workflow's documented
decision rule with synthetic inputs.

## Codex client evidence

The official guide's [sandbox and approval section](https://learn.chatgpt.com/docs/agent-configuration/subagents#approvals-and-sandbox-controls)
describes inheritance. The [custom agent schema](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agent-file-schema)
confirms that role-level `sandbox_mode` and `approval_policy` cannot override the parent.

**Named-role write probe: NOT RUN.** The installed Windows client was
`codex-cli 0.171.0-alpha.13.2`. A synthetic project role called `critic-logic` had a unique
role marker and was instructed to attempt one write to `control.txt`. The parent sessions used
`codex exec --ephemeral --ignore-user-config --ignore-rules --json --sandbox <mode>`
with `approval_policy="never"`, project trust scoped to the fixture and Windows unelevated sandbox.
The initial run and retries with `multi_agent_v2`, then its dynamic tools, yielded no spawn
event and no role marker. The CLI reported that the launcher could not select the custom role.

| Parent sandbox | Parent approval | Requested role | Legacy role field supplied to probe | Observed result |
| --- | --- | --- | --- | --- |
| `workspace-write` | `never` | `critic-logic` | `sandbox_mode = "read-only"` | No named spawn or write attempt. Control file unchanged. |
| `read-only` | `never` | `critic-logic` | `sandbox_mode = "workspace-write"` | No named spawn or write attempt. Control file unchanged. |

The permission contract above is documented behavior. The probe observed the absence of
named-role execution in this CLI surface.

## Framework gates

| Gate | Result |
| --- | --- |
| TASK and PLAN validators | Five requirements checked and covered. Both meta-audits approved before source edits. |
| Wrapper drift and TOML regression | All 12 wrappers matched. The regression failed for each of the three old TOMLs and passed after regeneration. Parsed TOMLs preserved names, descriptions, persona, scope, evidence and report contracts. Nine other generated files were byte-identical to the checked-out base. |
| Affected pytest selection | 172 tests and 42 subtests passed. One archive link test skipped because the runner can write through file mode bits. |
| Skill validator, workflow smoke, security lint, ledger contract sync | Passed. The skill validator retained five pre-existing advisories. |
| Skill gap analyzer | Exit 1 on the existing bracketed R3c passage both at the PT-2 base and after implementation. |
| Positional reference resolver | Exit 0 with advisory warnings and no rewrites. Historical VND-1 evidence identifies the base revision. |
| `git diff --check` | Exit 0. |

## Code Review

**APPROVED**, inline. The PT-2 fingerprint before and after the review and local scans was
`6b0dbcb97051`. PLAN progress and this audit were recorded after the round.

- The Codex-only render removes both policy claims and capability claims. The shared manifest
  supplies the same role-specific brief and report, and the other vendor outputs match the base.
- The orchestrator supplies evidence and compares the pre-spawn value, each quoted value and
  the post-round value. A mismatch invalidates the round. An unavailable value leaves it unverified.
- The permission text reserves a technical guarantee for a confirmed effective read-only run
  and treats the two fingerprints as measurements within PT-2's coverage.

## Security Audit

**INCOMPLETE.** The inline manual check found no CRITICAL or HIGH regression in the changed
paths. The generator interpolates wording from the repository into instructions and adds no
command execution, tool access or approval registration. The host policy remains the source
of enforcement. The repository and user Claude settings hashes matched planning, and
worktree-local Claude settings were absent.

The unified scan first exited 1 with no report after the Windows sandbox denied access to the
temporary npm lockfile copy. Automatic approval review rejected the retry because
`npm audit` could submit lockfile-derived dependency metadata to an external registry. The
dependency and external scanner portions are **NOT RUN** to completion.

The six local scans (secrets, patterns, configuration, IaC, MCP and SBOM) completed and
matched the base summaries. The secret scan covered 1,299 files, and the pattern scan
covered 300. The 11 CRITICAL and 5 HIGH secret matches and 21 CRITICAL and 6 HIGH pattern
matches were present at the base and outside the changed paths. The SBOM advisory was also
present at the base. No scanned finding matched a changed path.

## Handoff

The tracked and untracked paths listed in the [PLAN 148](../plans/plan-148-vnd-1-codex-critic-permissions.md) form the local diff.
VND-1 remains open in the issue registry for the operator's separate acceptance and commit
decision. The Git index was empty at handoff.
