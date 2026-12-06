---
review:
  intent_hash: 588ba1454224f260
  last_run: 2026-10-21
  phases:
    structure: { status: passed }
    completeness: { status: passed }
    clarity: { status: passed }
    consistency: { status: passed }
    alignment: { status: passed }
  findings:
    - id: F-001
      phase: alignment
      severity: WARNING
      section: Objective
      section_hash: bbdbd1104550a5d4
      fragment: "Profiling means task-class and role selection, not automatic optimization from price or latency measurements."
      text: "The user approved task-class and role profiling, standard-then-protected delivery, and full continuation."
      fix: "Confirm the proposed scope during intent approval, or revise the source and rerun intent validation."
      verdict: accepted
      verdict_at: 2026-10-21
workflow:
  route: chain
  continuation: full
---

# Intent: openrig-agent-environments

**Date:** 2026-10-21
**Status:** approved

## Objective

Add OpenRig routing and task profiles while preserving ihar as the vendor-neutral control and security plane for native agents.
Users need one task context that can select an appropriate agent environment and role without duplicating launch policy or task authority.
OpenRig coordinates work; ihar authorizes and launches native agents; iwiki remains the authoritative task lifecycle store.

The user requested source revalidation and proposed adoption slices in the existing topic.
The user approved this scope and the full design continuation on 2026-10-21.
Profiling means task-class and role selection, not automatic optimization from price or latency measurements.
Implementation, installation, and live agent launches remain subject to the design and implementation approval gates.

## Desired Outcomes

- O1: Before dispatch, the user can inspect the topic, subtask, role, execution class, runtime, exact model, effort, security profile, and selection reason.
- O2: Repeating a route preview with unchanged task inputs, profile revision, and capability evidence produces the same selection or refusal.
- O3: A selected Claude Code or Codex participant starts through ihar with the requested supported profile and reports its actual launch identity.
- O4: Unknown profiles, unavailable mappings, unsupported capabilities, and incompatible security requirements produce an explicit refusal before vendor execution.
- O5: An operator can resume a verified native session and follow a cross-vendor handoff without treating foreign history as a native resume.
- O6: OpenRig queue items identify their iwiki topic and subtask. The parent records dispatch, results, checks, and completion in iwiki.
- O7: After coordinator restart, the operator sees existing participants without duplicate launches or duplicate task completion events.
- O8: Existing direct ihar commands remain usable when OpenRig is absent, stopped, or disabled.
- O9: The operator can distinguish tested standard integration, tested protected integration, and unsupported combinations in diagnostics.

## Health Metrics

- Zero managed vendor launches outside the ihar launch boundary, including coordinator, restart, and auxiliary launch paths.
- Zero implicit reductions of a selected ihar security profile or silent model, effort, runtime, or permission substitutions.
- Zero unauthorized writes to published ihar runtime configuration or vendor credential stores by OpenRig.
- Zero overlapping independent Codex credential owners admitted by the integration.
- Zero stale-generation messages delivered to a replacement participant in restart and handoff checks.
- Zero duplicate task dispatch or completion records during replay checks.
- Zero transcript bodies or credentials in routing receipts, session metadata, or lifecycle diagnostics.
- Existing direct-launch, session, handoff, console, and enforced-profile regression checks retain their expected results.

## Strategic Context

- Interacts with: OpenRig profiles, runtime adapters, daemon bootstrap, kernel participants, queues, and tmux transport; ihar CLI, adapters, immutable homes, auth guardian, hooks, MCP, gateway, sessions, handoff, and console; iwiki task-ledger.
- Priority trade-off: trust and reproducibility before dispatch speed or cost optimization.
- Keep semantic execution classes separate from provider model names and from security profiles.
- Resolve exact models against a versioned available catalog. Do not assume the instruction catalog's model IDs are currently executable.
- Source baseline: ihar `fa87b33ec89bdcc3ef852463cabbca1bdfeee6b9`; OpenRig `4ee6e7a9bdea248c735bf54d50daa56e2669df89`, package version `0.6.12`.
- Revalidation found a community-harness launch seam. It does not project resources, deliver startup files, confirm identity, or support native resume/fork.
- Native ihar vendor support remains Claude and Codex. A third vendor affects CLI, JSON contracts, adapters, renderers, and console validation.

## Constraints

### Steering (behavioral guidance)

- Start with one Claude implementer and one Codex reviewer on a disposable standard-profile project.
- Prefer an existing upstream extension when measured capabilities satisfy the acceptance criteria.
- Propose an upstream change or maintained patch only for a demonstrated extension gap.
- Keep profiling deterministic in the first delivery. Treat any future measured cost or latency optimization as separate scope.
- Reuse existing session, handoff, task-ledger, and console mechanisms where their contracts fit.
- Select only the role resources needed for the task. Keep authoritative project instructions identifiable.

### Hard (architectural enforcement)

- Preserve native vendor execution and authentication. Do not add an agent loop, a model-request builder, or a transcript store to ihar.
- Keep ihar authoritative for hooks, MCP selection, gateway, sandbox, approvals, runtime homes, and credential supervision.
- Treat a route selection as a request, not authority to widen permissions or bypass launch checks.
- Keep task execution class, OpenRig role profile, native vendor profile, and ihar security profile distinct.
- Validate profile resources that can alter execution or network access through the ihar policy boundary before publishing a runtime generation.
- Keep OpenRig daemon bootstrap and kernel launches inside the same integration boundary as project participants.
- Do not treat process liveness, terminal text, or an OpenRig identity environment variable as authenticated launch identity.
- Use only declared public bridge metadata and explicitly authorized transport credentials across the environment boundary.
- Keep vendor transcripts in their existing stores. Bound and sanitize cross-agent message and handoff payloads before durable copying.
- Keep iwiki as the sole authoritative task index. OpenRig queues cannot independently approve or close the project task.
- Preserve the continuous Codex auth-owner contract. Do not promise parallel independent Codex owners or add a second credential pool.
- Keep standard explicit about its lack of security guarantees. Admit protected routing only after its required live conformance passes.
- Refuse isolated routing and unsupported vendors in this initial integration. Add either only through a separately reviewed extension.
- Preserve direct launches when routing is unused. Do not make OpenRig a mandatory dependency of existing ihar commands.

## Autonomy Zones

- Full autonomy (reversible, low risk): inspect sources, prepare draft artifacts, record proposed slices, and run documentation checks.
- Guarded (log + confidence threshold): after implementation approval, change scoped code and run isolated fixtures with recorded inputs and results.
- Proposal-first (needs approval): approve this scope, revise HLD/LLD contracts, select a maintained upstream patch, and enable protected routing after evidence.
- No autonomy (human only): reauthenticate accounts, migrate or delete credential data, weaken existing security guarantees, or authorize irreversible external actions.

## Stop Rules

- Halt if: a launch bypasses ihar, a router weakens policy, configuration ownership overlaps, or session identity cannot be verified.
- Halt if: a profile resolves to an unavailable model or environment, or OpenRig requires an unapproved kernel/vendor launch.
- Escalate if: the community-harness seam cannot carry the required route and lifecycle evidence, or Codex ownership prevents the proposed topology.
- Done when: the pilot demonstrates preview, launch, refusal, native resume, sanitized cross-vendor handoff, restart recovery, and iwiki evidence for O1 through O9.
- Done when: protected integration passes its focused live conformance and relevant regression checks without weakening any named health metric.
- Done when: unsupported combinations remain refused, direct ihar workflows retain their behavior, and user-facing docs describe measured support.

The current turn is complete when the revalidation findings and proposed slice sequence are recorded for review.
The implementation topic remains in progress until the future implementation meets the acceptance conditions above.
