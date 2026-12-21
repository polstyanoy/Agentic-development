# TASK 150 — Shared operation checks (WI-71)

<!-- contract:meta -->

## 0. Meta Information

| Field | Value |
|---|---|
| Task ID | 150 |
| Slug | shared-contract-checks |
| Type | Framework Upgrade |
| Base revision | `eee36c458061e600e16c5507ca0ce4252a5f58eb` |

<!-- contract:problem -->

## 1. General Description

In vibe_tree task 002-05, a caller review found a late authorization check after a green gate.
The second full run took 21 min 34 s.
The same task narrowed a shared wait, and ten integration cases timed out.
The test setup relied on work performed by the broader wait.
The project recorded these events as WI-77 and WI-78 at `38212c0`.

Add one shared rule to `developer-guidelines`.
Pilot evidence collection and review in `vdd-03-develop`.
Track both conditions in framework WI-71.

## 2. Use Cases

### UC-01. Verify the behavior of affected callers

**Actors.** Developer and Code Reviewer.

**Preconditions.** A task changes a shared operation's observable behavior.
This includes authorization, validation, errors, side effects, and ordering.
A single affected call at a trust boundary also qualifies.

**Main scenario.**

1. The developer inventories affected calls before editing.
2. The inventory includes indirect callers and dependent test setup.
3. For an affected trust boundary, the developer checks input validation, resource authorization and error disclosure.
4. The developer verifies affected behavior with targeted checks.
5. The developer resolves gaps and records results before the first full regression run of the change.
6. The pilot reviewer checks the calls and evidence sequence.

**Alternatives.**

- An unchanged contract leaves this condition inactive.
- A task with no full regression run supplies the evidence before hand-off.

**Postcondition.** The record identifies the checked calls and the evidence for the changed behavior.

### UC-02. Identify work removed by narrower synchronization

**Actors.** Developer and Code Reviewer.

**Preconditions.** A task narrows a wait, lock, flush, invalidation, or transaction boundary.
This condition applies with one caller and with an unchanged signature.

**Main scenario.**

1. The developer compares the old and new effects before editing.
2. The developer identifies who depends on each removed effect.
3. The record names the code or test setup that keeps each required effect.
4. The developer cites a test for each intentional behavior removal.
5. The developer records targeted results before the first full regression run of the change.

**Alternatives.**

- When UC-01 also applies, both conditions use the same call inventory.
- A task with no full regression run supplies the evidence before hand-off.

**Postcondition.** The record identifies the new owner of retained work and checks intentional removals.

### Acceptance Criteria

<!-- contract:rtm -->

| ID | Requirement |
|---|---|
| AC-1 | Both conditions are documented in the shared skill. |
| AC-2 | No project flags or caller threshold are required. |
| AC-3 | The VDD brief carries the record and first gate log. |
| AC-4 | The log identifies the preceding evidence snapshot. |
| AC-5 | Tasks without a full run provide evidence at hand-off. |
| AC-6 | The reviewer checks affected calls and chronology. |
| AC-7 | Scenario checks cover independent, combined and inactive conditions. |
| AC-8 | The guides are updated and Registry B holds one item. |

- **AC-1.** `developer-guidelines` states both conditions and their deadlines.
- **AC-2.** Review flags and the number of callers require no project-specific configuration.
- **AC-3.** The pilot hands the record and first gate log to the reviewer when applicable.
- **AC-4.** The first applicable gate log identifies an exact evidence snapshot by path and digest.
- **AC-5.** If no full run occurs, the brief states that status and carries the verification record.
- **AC-6.** The reviewer checks affected calls outside the diff and identifies unverifiable chronology.
- **AC-7.** Scenario checks cover either condition alone, both together, and an inactive case.
- **AC-8.** The two framework guides describe the rule and pilot. Registry B carries one WI-71.

## 3. Non-functional Requirements

- A single call may be recorded in one line with a test reference.
- Evidence may use an existing task artifact and gate log.
- Evidence describes outcomes and paths without recording secrets or private payloads.

## 4. Constraints and Assumptions

- Scope covers the shared skill and the single-task VDD pilot.
- The change adds prose and review evidence requirements.
- Existing hooks, permissions, runtime dispatch, retry bounds and session schemas stay as authored.
- The pilot applies to new tasks entering Builder with the updated workflow.
- Tasks already in review or finalization retain their existing evidence contract.
- The original checkout and the consuming project are read-only sources for this upgrade.

## 5. Open Questions

The pilot will measure the effort of collecting evidence in tasks with one or two call sites.
