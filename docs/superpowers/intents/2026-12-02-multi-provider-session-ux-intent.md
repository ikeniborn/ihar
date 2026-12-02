---
review:
  intent_hash: 4fb31d9ab05fe7a3
  last_run: 2026-12-02
  phases:
    structure: { status: passed }
    completeness: { status: passed }
    clarity: { status: passed }
    consistency: { status: passed }
    alignment: { status: passed }
  findings: []
workflow:
  route: chain
  continuation: execute
result_check:
  verdict: OK
  source: intent
  intent_hash: 4fb31d9ab05fe7a3
  last_run: 2026-12-02
  reviewed: true
  docs_checked: true
---
# Intent: multi-provider-session-ux

**Date:** 2026-12-02
**Status:** approved

## Objective

Prevent supported credential patterns from crossing agent boundaries in handoff payloads under the standard profile. Acceptance reproduced an unmodified synthetic credential in a package marked as masked.

## Desired Outcomes

- A Codex-to-Claude handoff removes supported credential patterns from the initial prompt and any optional transcript export.
- Both terminal and console handoffs apply at least the `secrets` masking level. A stricter effective level still applies.
- The package reports the masking level that ran. A failure to sanitise the required package prevents the target launch.

## Health Metrics

- The handoff package remains within the existing 8 KiB budget.
- The default history mode remains `summary`. The optional export keeps its existing 256 KiB default budget.
- Source and target sessions remain linked. Gateway and OpenRig launch behaviour remain unchanged.

## Strategic Context

- Interacts with: the existing handoff builder, masking engine, native session adapters, console switch and session index.
- Priority trade-off: trust. Apply the handoff minimum independently of model gateway policy.

## Constraints

### Steering

- Reuse the current masking rules and handoff contract.
- Verify with synthetic credential markers. Cover the initial prompt, summary package and optional transcript.

### Hard

- Preserve the stricter level when it is already active. Preserve the existing failure handling for optional transcript export.
- Keep the implementation in ihar's handoff path. Preserve the managed-session work on the OpenRig branch.
- Leave the gateway off when the selected profile has no gateway.

## Autonomy Zones

- Full autonomy: focused test fixtures and internal implementation details.
- Guarded: document the measured regression and effective masking level in the LLD.
- Proposal-first: changes to masking policy or declared contracts.
- No autonomy: weaken an enforced profile or modify OpenRig's dirty checkout.

## Stop Rules

- Halt if the chosen implementation requires a gateway under the standard profile.
- Escalate if a change to the package schema or profile guarantees is required.
- Done when: tests show the synthetic secret is absent from both handoff modes and both entry points retain linked history.
