# Task 150-01: Shared operation pilot

| Field | Value |
|---|---|
| ID | 150-01 |
| Slug | shared-operation-pilot |
| Type | Framework Upgrade |
| Depends on | Specification Audit and Plan Audit |

<!-- contract:goal -->

## Goal

Add shared operation checks and use their evidence in single-task VDD.

<!-- contract:changes -->

## Changes

- Define both checks and their evidence requirements in `developer-guidelines`.
- Wire the existing Builder and review brief in `vdd-03-develop`.
- Document the pilot and add one record for WI-71.

<!-- contract:tests -->

## Verification

| Case | Input | Expected behavior |
|---|---|---|
| A | One endpoint changes authorization order for a protected resource. | Apply the caller and trust-boundary check. |
| B | One caller narrows a wait. Test setup relied on other work. | Identify removed work, its consumers and its new owner. |
| C | A shared operation narrows a wait and changes error disclosure. | Apply both checks with one inventory. |
| D | An internal rename preserves observable behavior. | No check record is required. |
| E | An applicable change has no full run. | Hand off the evidence and record the run as absent. |
| F | The only timestamp is in a second run log. | Record that chronology remains unverified. |

Verify A and B independently. Check the combined case against both clauses.
Record the result of each walkthrough in the framework audit.

<!-- contract:acceptance -->

## Acceptance

- [x] The shared skill defines both conditions and one evidence format.
- [x] The pilot wires the first full run and review hand-off.
- [x] The guides and WI-71 describe the implemented scope.
- [x] The scenario walkthrough and workflow checks pass.
